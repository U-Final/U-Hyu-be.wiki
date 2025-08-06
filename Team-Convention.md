## 1. 코드 컨벤션

### 공통

- 파일 마지막줄 개행문자 포함
- 클래스/메서드 시작 후, `return`문 전에 개행

### 변수명, 클래스명

- repository save 결과 받을 때, saved + 엔티티 ex) `savedUser`
- repository 복수 건 조회 시, s 붙여서 받기 ex) `users`
- 전체조회 결과 받을 때는 all + 엔티티 ex) `allUser`
- **Lombok 사용**
    - DTO에는 가급적 `@Getter`, `@Setter` 사용
    - Entity에는 `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor` 명시

### 메서드 네이밍 컨벤션

- **컨트롤러, 서비스**
    - 생성할 때 : create
    - 조회할 때 : 컨트롤러에서는 get, 서비스는 find
    - 단건 조회 : get + 목적어 + by + 필드
    - 여러건 조회 : get + 목적어s + by + 필드
    - 전체 조회 : getAll + 목적어
    - 수정할 때 : update
    - 삭제할 때 : delete
    - 엔티티 변경감지 관련 메소드는 set 말고 행위 명시, ex) updateName(String name)

### **DTO**

- 컨트롤러 ↔ 서비스 계층 데이터 전달 시 사용
    - Record 클래스
    - 네이밍 → 동사 + 목적어 + Req or Res, ex) CreateMemberReq
- Req, Res 패키지 나누기

```java
@Service
@Transactional
public class OrderService{
	public **SaveOrderRes** order(**SaveOrderReq** request){
		
	}
}
```

- from 메서드로 생성하기 (생성자)

```jsx
@Schema(description = "유저 정보 조회 응답")
public record GetUserInfoRes(
        String userName,
        String email,
        int age,
        Gender gender,
        Grade grade
) {
    public static GetUserInfoRes from(User user){
        return new GetUserInfoRes(
                user.getUserName(),
                user.getEmail(),
                user.getAge(),
                user.getGender(),
                user.getGrade()
        );
    }
}
```

### **API 네이밍**

- 동사 들어가지 않기
- 언더 바(_) 안쓰기
- 계층 구분하기 (/)
- 소문자로 작성

---

## **2. Swagger 컨벤션**

- **Controller**
    
    ```java
        
        @Operation(summary = "즐겨찾기 생성 또는 수정", description = "즐겨찾기 생성 또는 수정: 로그인 필요")
        @PostMapping
        public CommonResponse<CreateBookmarkRes> createCategory(
            @AuthenticationPrincipal UserDetailsImpl userDetail,
            @RequestBody CreateBookmarkReq req) {
            return CommonResponse.success(bookmarkService.createBookmark(userDetail.getUser().getUserId(), req));
        }
    ```
    
    - `@Operation` 을 이용해서 summary와 desription을 명시
- **DTO**
    - swagger 아래 schemas에서 확인 가능한 정보들 (req 예시에서도 확인 가능)
    - **`ResponseDTO`**
        
        ```java
        
        @Schema(description = "DTO 설명 여기")
        public record UpdatePlaceNicknamesResponse {
            @Schema(description = "장소 id", example = "1")
        		private Long PlaceId;
        }
        ```
        
    - **`RequestDTO`**
        
        ```java
        @Schema(description = "DTO 설명 여기")
        public record cModifyPlaceRequest {
        		// example : 
            @Schema(description = "장소 detail", example = "CU")
            private String detail;
        }
        ```
        

---

## 3. 예외처리 방식

### BaseException

```java
package com.ixi_U.common.exception;

import org.springframework.http.HttpStatus;

public interface BaseException {

    String getExceptionName();
    HttpStatus getHttpStatus();
    String getMessage();
}
```

### GeneralException

```java
package com.ixi_U.common.exception;

import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;

@RequiredArgsConstructor
public class GeneralException extends RuntimeException {

    private final BaseException exception;

    public String getExceptionName() {

        return exception.getExceptionName();
    }

    public HttpStatus getHttpStatus() {

        return exception.getHttpStatus();
    }

    public String getMessage() {

        return exception.getMessage();
    }
}
```

### 도메인 별 예외 예시 - UserException

```java
package com.ixi_U.user.exception;

import com.ixi_U.common.exception.BaseException;
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;

@Getter
@RequiredArgsConstructor
public enum UserException implements BaseException {

    USER_NOT_FOUND(HttpStatus.NOT_FOUND, "사용자를 찾을 수 없습니다.");

	    private final HttpStatus httpStatus;
	    private final String message;
	
	    @Override
	    public String getExceptionName() {
	
	        return this.name();
	    }
}
```

### 커스텀 예외 사용

```java
User user = userRepository.findById(userId)
	.orElseThrow(new GeneralException(UserException.USER_NOT_FOUND));
```

### ExceptionResponse

```java
package com.ixi_U.common.exception;

/**
 * 공통 예외 응답 DTO
 * @param name 발생한 예외 ENUM의 이름(ex. USER_NOT_FOUND)
 * @param message 발생한 예외 메시지
 */
public record ExceptionRes(String name, String message) {

}
```

### 예외 핸들링

```dart
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(GeneralException.class)
    public ResponseEntity<ExceptionRes> handleGeneralException(GeneralException e) {

        return ResponseEntity.status(e.getHttpStatus())
                .body(new ExceptionRes(e.getExceptionName(), e.getMessage()));
    }
}

```

---

## 4. 테스트 코드

```java
src
 └── test
     └── java
         └── com.example.user.service
             └── UserServiceTest.java
```

- 테스트 폴더 구조는 프로덕션 코드 구조와 동일하게 맞추기

```java
class UserServiceTest {

    @Nested
    class WhenUserExists {

        @Test
        void shouldReturnUser() { ... }
    }

    @Nested
    class WhenUserDoesNotExist {

        @Test
        void shouldThrowException() { ... }
    }
}
```

- `@Nested` 어노테이션 적극 활용하여 메서드마다 해피 케이스/예외 케이스 묶을 것 → 관리 용이

```java
@Test
void givenValidUserId_whenFindById_thenReturnsUser() {

    // given
    User user = new User("alice", "alice@example.com");
    userRepository.save(user);

    // when
    User result = userService.findById(user.getId());

    // then
    assertThat(result.getName()).isEqualTo("alice");
}
```

- 테스트 구조 컨벤션은 BDD 스타일로 작성