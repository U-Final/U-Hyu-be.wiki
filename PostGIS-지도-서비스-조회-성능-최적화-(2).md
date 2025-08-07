<br></br>
앞의 내용에서 이어지는 내용입니다.

➡️ **이전 글 보기**: [PostGIS 지도 서비스 조회 성능 최적화 (1)](https://github.com/U-Final/U-Hyu-be/wiki/PostGIS-%EC%A7%80%EB%8F%84-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%A1%B0%ED%9A%8C-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94-(1))

<br></br>

# 1. 배경


(1)번 포스팅 이후에 다음과 같은 문제가 발생하였습니다.

<br></br>   

> 😡 **20km 반경에 대한 전체 조회에서 기존의 `ST_DistanceSphere` 을 사용한 방식이 예상과 다르게, 성능이 개선된 `ST_DWithin`을 사용하는 방식에 비해 Execution Time이 짧음.**

<br></br>   


지도에서 제휴처 위치를 조회하는 기능은 U-HYU에서 빈번하게 일어나는 만큼 이번 성능 최적화는 중요하였고, 유의미한 결과를 얻을 수 있었습니다.

<br></br>  

### ⭐️ 결과
> 앞선 (1)번 포스팅을 적용하지 않은 초기 상태 쿼리와 로직의 Execution Time에 비해 (평균 301ms -> 평균 41ms) 으로 7.5배 감소하였습니다.**

<br></br>  

# 2. 문제 상황

## 2-1. 기존 쿼리(ST_DWithin+ST_Transfrom 방식)

```java
// 최종 쿼리 예시(서울역, 20KM)
SELECT DISTINCT s.*
FROM store s
         LEFT JOIN brands b ON s.brand_id = b.id
         LEFT JOIN categories c ON b.category_id = c.id
         LEFT JOIN benefit be ON be.brand_id = b.id
WHERE ST_DWithin(ST_Transform(geom, 3857),
                 ST_Transform(ST_SetSRID(ST_MakePoint(126.96945514525835, 37.55389287645591), 4326), 3857),
                 20000);
```

<br></br>  

### 📊 EXPLAIN ANALYZE 결과
<img width="1299" height="568" alt="image" src="https://github.com/user-attachments/assets/ee8e78ad-7513-4231-b76b-5a8f4ddfe047" />


<br></br>  

**🔥 1. 조인 구조의 문제**
- store ↔ brands, brands ↔ categories 는 각각 1:1 관계로 조인 시 row 수가 증가하지 않음.

- 그러나 brand ↔ benefit 은 1:N 관계로, 하나의 브랜드에 3개의 혜택이 매핑되어 있음.

- 이로 인해서 Rows Removed by Join Filter의 값이 242304, 12714480와 같이 JOIN연산에서 엄청나게 많은 ROW가 만들어지고 필터링 되고 있음을 볼 수 있음.

<br></br>  

**🔥 2. DISTINCT로 인한 성능 비용**
- 중복된 row를 제거하고 Store하나만 반환하기 위해서 위해 DISTINCT 연산이 필요함.

- PostgreSQL은 이를 위해 정렬(Sort) 을 수행하며, 이 경우 Incremental Sort가 선택됨.

- 정렬은 메모리를 소모하고, 추가적인 계산 비용이 발생함.

<br></br>  

**🔥 3. Store를 반환하기 때문에 MapRes.from()에서의 추가연산**
```java 
public static MapRes from(Store store, @Nullable User user) {
        Brand brand = store.getBrand();
        Category category = brand.getCategory();

        Grade grade = (user != null) ? user.getGrade() : Grade.GOOD;
        String benefit = brand.getBenefitDescriptionByGradeOrDefault(grade);

        return new MapRes(
                store.getId(),
                store.getName(),
                category.getCategoryName(),
                store.getAddrDetail(),
                benefit,
                brand.getLogoImage(),
                brand.getBrandName(),
                brand.getId(),
                store.getGeom().getY(),
                store.getGeom().getX()
        );
}
```
- 위와 같이 from() 메서드에서 추가적으로 brands와 categories, benefit 테이블을 참조함

- 전부 한번의 쿼리로 해결할 수 있음!

<br></br>  


### 2-2. 앞선 최적화 적용버전(ST_DWithin+degree변환 방식)

```sql
EXPLAIN ANALYZE
SELECT DISTINCT s.*
FROM store s
         LEFT JOIN brands b ON s.brand_id = b.id
         LEFT JOIN categories c ON b.category_id = c.id
         LEFT JOIN benefit be ON be.brand_id = b.id
WHERE CAST(ST_DWithin(s.geom, ST_SetSRID(ST_MakePoint(126.96945514525835, 37.55389287645591), 4326),0.22664545135626585) AS boolean);
```

<br></br>  

### 📊 EXPLAIN ANALYZE 결과
<img width="1356" height="675" alt="image" src="https://github.com/user-attachments/assets/92dc6665-a5e2-43e5-8633-88b20733780c" />

<br></br>  

- 앞서 언급한 JOIN 문제와 인덱스를 타지 않는 문제로 굉장히 성능이 안좋은 것을 확인할 수 있음.


<br></br>  
<br></br>  

> 💡 따라서 benefits 테이블에 대한 JOIN 전략을 수정하고, 인덱스를 탈 수 있도록 수정하면 성능이 개선될 것이라고 확신했습니다.

<br></br>  

# 3. 성능 최적화

## ✅ 방법1. Store 반환 → MapRes DTO 직접 매핑
### 🔍 문제

- 기존에는 store 엔티티를 그대로 반환한 후, 서비스 계층에서 MapRes.from(store)를 호출하며

- 내부적으로 brand, category, benefit 등 연관 객체에 계속 접근함 (Lazy Loading or N+1 발생 가능).

<br></br>
### 💡 해결 전략

- 애초에 쿼리 결과를 MapRes 형태로 필요한 필드만 직접 조회하면, 불필요한 로딩과 자바단 연산이 줄어듦.

```java
@Override
    public List<MapRes> findStoresByFilters(Double lat, Double lon, Double radius, String categoryName, String brandName) {
        ...

        // 💡 DTO로 바로 Projection
        return queryFactory
                .select(constructor(MapRes.class,
                        store.id,
                        store.name,
                        category.categoryName,
                        store.addrDetail,
                        benefitSubQuery,
                        brand.logoImage,
                        brand.brandName,
                        brand.id,
                        Expressions.numberTemplate(Double.class, "ST_Y({0})", store.geom),
                        Expressions.numberTemplate(Double.class, "ST_X({0})", store.geom)
                ))
                .from(store)
                .leftJoin(store.brand, brand)
                .leftJoin(brand.category, category)
                .where(builder)
                .fetch();
    }
```

<br></br>

## ✅ 방법2. benefit 테이블 LEFT JOIN → 서브쿼리로 대체
### 🔍 문제
- 기존에는 benefit 테이블을 LEFT JOIN하여 모든 혜택을 가져왔기 때문에, 브랜드별 혜택이 여러 개면 조인 시 Row 수가 폭증하고,

- 그로 인해 불필요한 메모리 사용과 정렬, 중복 제거(DISTINCT) 연산이 뒤따름.

<br></br>
### 💡 해결 전략
- MapRes.from()에서 사용하는 등급별 혜택(예: GOOD 등급)은 brand_id + grade 조건으로 단일 값을 조회하므로,

- JOIN 대신 서브쿼리로 처리하면 불필요한 Row 폭증 없이 필요한 값만 조회 가능.

### 적용 쿼리 예시
```java
SELECT
    s.id,
    s.name,
    s.addr_detail,
    s.geom,
    b.id AS brand_id,
    b.brand_name,
    b.logo_image,
    c.category_name,
    (
        SELECT be.description
        FROM benefit be
        WHERE be.brand_id = b.id
          AND be.grade = 'GOOD'
        LIMIT 1
    ) AS benefit_description
FROM store s
         LEFT JOIN brands b ON s.brand_id = b.id
         LEFT JOIN categories c ON b.category_id = c.id
WHERE ST_DWithin(
          s.geom,
          ST_SetSRID(ST_MakePoint(126.96945514525835, 37.55389287645591), 4326),
          0.22664545135626585
      );
```
<br></br>

## ✅ 방법2. 복합 인덱스 생성
### 🔍 문제
- 서브쿼리에서 brand_id, grade 조건을 통해 혜택을 조회할 때, 인덱스가 없으면 benefit 테이블을 전체 순회(Seq Scan) 해야 함.

- 서브쿼리는 store 수만큼 반복되므로 (ex. 6,000회 이상), 순회 비용이 급증.

<br></br>
### 💡 해결 전략
```sql
CREATE INDEX idx_benefit_brand_grade ON benefit(brand_id, grade);
```

- benefit(brand_id, grade) 복합 인덱스를 생성하면 Index Scan으로 빠르게 조회 가능

<br></br>

# 4. 최종 성능 비교 요약
## 4-1. 최종 성능
### 📊 EXPLAIN ANALYZE 결과
<img width="1207" height="483" alt="image" src="https://github.com/user-attachments/assets/3baf8749-c550-426f-9cc7-c9f07b6c6f14" />

<br></br> 

- store.geom에 대해 PostGIS ST_DWithin + idx_store_geom (GiST) 인덱스 사용

- benefit는 서브쿼리 + (brand_id, grade) 인덱스 활용 → Index Scan

- Nested Loop 방식 유지하지만, 불필요한 조인 Row 폭발 없음 😀

- DISTINCT, Sort, Rows Removed by Join Filter 없음(benefit 테이블은 JOIN하지 않고, 서브쿼리로 단일 조회하기 때문에)



<br></br> 
## 4-2. 결과 요약

항목 | 최적화 전 | 최적화 후
-- | -- | --
평균 실행 시간(서울역, 20km반경) | 약 301ms | 약 41ms
Rows Removed by Join Filter | 127만건 이상 | 0건(서브쿼리로 처리)
정렬 비용 | 메모리 3924KB 사용 | 대부분 제거(중복이 없기 때문에 정렬이 없음)
전체 스캔/필터링 | Full JOIN 후 Filter | 인덱스 기반 선별 조회
서비스 계층 연산 | .from() 호출 내부에서 연산 | DB단에서 DTO 완성

<br></br> 

> 😅 이번 (1), (2)의 성능 최적화 과정을 통해서 깨달은 바는 다음 세가지 입니다. 
> 1. 데이터 베이스 초기 설계의 중요성 
> 2. 인덱스의 중요성 
> 3. 외부 모듈이 제공하는 sql 함수 선택의 중요성
>
> 지금까지는 값이 잘 넘어오기만 하면 안심했던 저를 반성하게 되면서, 많은 사용자를 대비해서 쿼리 성능을 앞으로는 신경써야겠다는 생각을 하였습니다!

<br></br> 
<br></br> 

