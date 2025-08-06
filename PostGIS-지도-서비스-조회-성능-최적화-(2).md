<br></br>
앞의 내용에서 이어지는 내용입니다.

➡️ **이전 글 보기**: [PostGIS 지도 서비스 조회 성능 최적화 (1)](https://github.com/U-Final/U-Hyu-be/wiki/PostGIS-%EC%A7%80%EB%8F%84-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%A1%B0%ED%9A%8C-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94-(1))

<br></br>

# 1. 배경

앞의 (1)번 포스팅에서 조회 성능을 향상시킨 저는 전체 쿼리, 즉 U-HYU의 서비스 로직에서의 성능의 향상을 확인해 보고자 전체 쿼리에 대한 Execution Time을 측정하였습니다.

이때 다음과 같은 문제가 발생하였습니다.

<br></br>   

> 😡 **20km 반경에 대한 전체 조회에서 기존의 `ST_DistanceSphere` 을 사용한 방식이 예상과 다르게, 성능이 개선된 `ST_DWithin`을 사용하는 방식에 비해 Execution Time이 짧음.**

<br></br>   


지도에서 제휴처 위치를 조회하는 기능은 U-HYU에서 빈번하게 일어나는 만큼 이번 성능 최적화는 중요하였고, 유의미한 결과를 얻을 수 있었습니다.

<br></br>  

> ⭐️ 앞선 (1)번 포스팅을 적용하지 않은 초기 상태 쿼리와 로직의 Execution Time에 비해 (평균 301ms -> 평균 41ms) 으로 7.5배 감소하였습니다.**

<br></br>  

# 2. 문제 상황
<br></br>  
## 2-1. 현재 로직 및 쿼리

```java
@Repository
@RequiredArgsConstructor
public class StoreRepositoryCustomImpl implements StoreRepositoryCustom {

    private final JPAQueryFactory queryFactory;

    private final QStore store = QStore.store;
    private final QBrand brand = QBrand.brand;
    private final QCategory category = QCategory.category;
    private final QBenefit benefit = QBenefit.benefit;

    private Predicate withinRadius(double lat, double lon, double radius) {
        return Expressions.booleanTemplate(
                "cast(ST_DWithin(" +
                        "ST_Transform({0}, 3857), " +
                        "ST_Transform(ST_SetSRID(ST_MakePoint({1}, {2}), 4326), 3857), " +
                        "{3}) as boolean)",
                store.geom, lon, lat, radius
        );
    }

    private JPAQuery<Store> baseStoreQuery() {
        return queryFactory
                .selectFrom(store)
                .leftJoin(store.brand, brand).fetchJoin()
                .leftJoin(brand.category, category).fetchJoin()
                .leftJoin(brand.benefits, benefit).fetchJoin()
                .distinct();
    }

    @Override
    public List<Store> findStoresByFilters(Double lat, Double lon, Double radius, String categoryName, String brandName) {
        BooleanBuilder builder = new BooleanBuilder();

        builder.and(withinRadius(lat, lon, radius));

        if (categoryName != null && !categoryName.isBlank()) {
            builder.and(category.categoryName.containsIgnoreCase(categoryName));
        }

        if (brandName != null && !brandName.isBlank()) {
            builder.and(brand.brandName.containsIgnoreCase(brandName));
        }

        return baseStoreQuery()
                .where(builder)
                .fetch();
    }
```

```sql
SELECT DISTINCT s.*
FROM store s
         LEFT JOIN brands b ON s.brand_id = b.id
         LEFT JOIN categories c ON b.category_id = c.id
         LEFT JOIN benefit be ON be.brand_id = b.id
WHERE ST_DWithin(ST_Transform(geom, 3857),
                 ST_Transform(ST_SetSRID(ST_MakePoint(126.96945514525835, 37.55389287645591), 4326), 3857),
                 20000);
```

- 현재 store, brands, categorie, benefit 테이블을 전부 JOIN해서 

<img width="1357" height="649" alt="image" src="https://github.com/user-attachments/assets/807b7577-593d-40b3-8fce-cf972f057e0a" />



