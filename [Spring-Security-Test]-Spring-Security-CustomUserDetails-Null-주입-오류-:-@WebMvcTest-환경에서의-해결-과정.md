## 1. 문제 상황

`@WebMvcTest`를 사용하여 컨트롤러 계층을 테스트하던 중, `@AuthenticationPrincipal`로 `CustomUserDetails` 객체를 주입받는 API의 응답 body가 비어 있는 현상이 발생했습니다.

**컨트롤러 코드**
```java
@GetMapping("/condition")  
public Slice<ProductWithDistanceResponse> searchProductsByCondition(  
        @AuthenticationPrincipal CustomUserDetails userDetails,  
        ProductSearchCondition condition,  
        Pageable pageable) {  
    return service.searchProductsByCondition(userDetails, condition, pageable);  
}
```

**초기 테스트 코드**
```java
@WebMvcTest(ProductController.class)  
@WithMockUser(username = "test", roles = "SELLER")  
class ProductControllerTest {
    @Test  
    @DisplayName("조회 조건에 따라 해당하는 모든 상품 조회 웹 테스트")  
    void searchProductsByCondition() throws Exception {  
        CustomUserDetails userDetails = mock(CustomUserDetails.class);  
        when(userDetails.getUsername()).thenReturn("test@example.com");
  
        ProductResponse productResponse1 = new ProductResponse(  
                1L,  
                "가게A",  
                "음식",  
                "비빔밥",  
                10000,  
                8000,  
                4,  
                LocalDateTime.now().plusHours(3),  
                LocalDateTime.now().plusHours(6)  
        );  
        ProductResponse productResponse2 = new ProductResponse(  
                2L,  
                "가게B",  
                "베이커리",  
                "랜덤빵박스",  
                25000,  
                20000,  
                2,  
                LocalDateTime.now().plusHours(1),  
                LocalDateTime.now().plusHours(9)  
        );  
  
        ProductSearchCondition condition = new ProductSearchCondition(null, null, null, null);  
  
        // 거리 정보 포함 응답 DTO 생성  
        ProductWithDistanceResponse response1 = new ProductWithDistanceResponse(  
                productResponse1,  
                BigDecimal.valueOf(2.5)  
        );  
  
        ProductWithDistanceResponse response2 = new ProductWithDistanceResponse(  
                productResponse2,  
                BigDecimal.valueOf(2.75)  
        );  
  
        List<ProductWithDistanceResponse> content = List.of(response1, response2);  
        Pageable pageable = PageRequest.of(0, 2);  
        Slice<ProductWithDistanceResponse> slice = new SliceImpl<>(content, pageable, true);  
  
        given(productService.searchProductsByCondition(
	                any(CustomUserDetails.class),  
                    any(ProductSearchCondition.class),  
                    any(Pageable.class)))  
                .willReturn(slice);  
  
        mockMvc.perform(get("/products/condition")  
                        .content(objectMapper.writeValueAsString(condition))  
                        .contentType(MediaType.APPLICATION_JSON))  
                .andExpect(status().isOk())  
                .andDo(print());
  
        verify(productService).searchProductsByCondition(any(), any(), any());  
    }
}
```

**문제 상황**

<img width="836" height="171" alt="image" src="https://github.com/user-attachments/assets/889daa8f-d506-4c32-b3fc-163e9a7fb32a" />

분명히 `andDo(print())`로 응답 body의 값을 확인하려고 했는데 아무것도 담겨 있지 않습니다.

**정상적인 테스트 결과(다른 테스트)**

<img width="840" height="219" alt="image" src="https://github.com/user-attachments/assets/08c5527d-ac16-4b60-a08b-e5ea794f5777" />

정상적인 상황이라면 이런 식으로 body에 어떤 값이 담겨있는지를 볼 수 있습니다.


***


## 2. 시나리오별 분석
### @WithMockUser
우선 사용했던 `@WithMockUser`애노테이션 먼저 분석해 보았습니다.
```java
@Target({ ElementType.METHOD, ElementType.TYPE })  
@Retention(RetentionPolicy.RUNTIME)  
@Inherited  
@Documented  
@WithSecurityContext(factory = WithMockUserSecurityContextFactory.class)  
public @interface WithMockUser {  

    String value() default "user";  

    String username() default "";  

    String[] roles() default { "USER" };  

    String[] authorities() default {};  

    String password() default "password";  
    
    @AliasFor(annotation = WithSecurityContext.class)  
    TestExecutionEvent setupBefore() default TestExecutionEvent.TEST_METHOD;  
}
```

`@WithMockUser`는 스프링이 제공하는 가장 간단하고 쉽게 인증된 모의 사용자를 모킹하여 테스트하는 방법입니다. MockMvc와 함께 작동하기 위해 사용되는 `SecurityContext`는 다음과 같은 속성을 갖습니다.
- `SecurityContext`는 `SecurityContextHolder.createEmptyContext()`로 생성됩니다.
- `value()`나 `username()`으로 username을 지정하고, `roles()`로 지정된 GrantedAuthority, `password()`로 지정된 비밀번호를 사용하는 `UsernamePasswordAuthenticationToken`으로 구성됩니다.

테스트 코드에서 작성했던 코드를 살펴보면,
```java
@WithMockUser(username = "test", roles = "SELLER")  
```
username을 test로 지정하고, roles 로는 ROLE_SELLER를 사용했습니다.

또한, 테스트 메소드 안에는 `CustomUserDetails`를 모킹하는 코드가 있습니다.
```java
CustomUserDetails userDetails = mock(CustomUserDetails.class);  
when(userDetails.getUsername()).thenReturn("test@example.com");
```


### 시나리오 1. @WithMockUser는 주석 처리 및 CustomUserDetails 수동 모킹

초기 테스트 코드에는 테스트 클래스 레벨에 `@WithMockUser`와 함께 테스트 코드 안에 `CustomUserDetails`를 수동으로 모킹하는 코드가 아래와 같이 있었습니다.
```java
CustomUserDetails userDetails = mock(CustomUserDetails.class);  
when(userDetails.getUsername()).thenReturn("test@example.com");
```

여기서, `@WithMockUser`는 주석 처리하고 위 코드만 사용해 보았습니다. 

#### 결과
테스트가 아예 통과하지 못한 것을 확인할 수 있습니다.

<img width="843" height="172" alt="image" src="https://github.com/user-attachments/assets/284f864b-3df1-42c5-b711-f584f663a872" />

```
java.lang.AssertionError: Status expected:<200> but was<4010>
Expected :200
Actual   :401
```
예상과는 다르게 401 Unauthorized 에러가 발생했습니다.

#### 분석
`@WithMockUser`를 주석 처리하고 `CustomUserDetails`를 수동으로 모킹했을 때, 401 Unauthorized 에러가 발생했습니다. 이는 `SecurityContextHolder`에 유효한 `Authentication` 객체가 설정되지 않았기 때문입니다. Spring Security의 필터 체인은 요청이 들어올 때 `SecurityContextHolder`를 확인하여 인증 정보를 검증합니다. `CustomUserDetails`를 테스트 코드에서 모킹했지만, 이를 `SecurityContextHolder`에 설정하지 않았으므로 필터 체인에서 인증되지 않은 요청으로 간주한 것입니다.



### 시나리오 2. @WithMockUser만 사용

이제, 테스트 코드 안에 있던 코드를 삭제하고 `@WithMockUser`만 사용한 채로 테스트를 돌려보았습니다.

#### 결과

<img width="840" height="135" alt="image" src="https://github.com/user-attachments/assets/4a4739e4-4cca-4dfd-86c4-261c938f9f98" />

그 결과 테스트는 통과했지만, 여전히 `Body` 응답 값에 아무것도 나타나지 않는 것을 볼 수 있습니다.

#### 분석
```java
given(productService.searchProductsByCondition(  
            any(CustomUserDetails.class), //이 부분을 nullable로
            any(ProductSearchCondition.class),  
            any(Pageable.class)))  
        .willReturn(slice);
```
하지만, 여기서 `any(CustomUserDetails.class)`를 `nullable(CustomUserDetails.class)`로 바꾸면, 제가 원했던 `Body` 값이 나옵니다.

<img width="836" height="191" alt="image" src="https://github.com/user-attachments/assets/43dfa4fb-189a-4b18-8cf5-a7e753083452" />

`nullable(Class<T> clazz)`는 Mockito의 `ArgumentMatcher`로, 메서드 호출 시 인자가 `null`이거나 지정된 타입(`clazz`)인 경우 매칭되도록 설정합니다.

컨트롤러에서 서비스 메소드를 호출하는 부분에 디버깅 포인트를 걸어 놓으면, `userDetails`에 `null`이 들어있는 것을 확인할 수 있습니다.

<img width="832" height="103" alt="image" src="https://github.com/user-attachments/assets/ee7a2a2f-8363-4c4a-9b48-1c193228a676" />

`@WithMockUser`는 `SecurityContextHolder.createEmptyContext()`를 통해 `SecurityContext`를 생성하고, `UsernamePasswordAuthenticationToken`을 설정합니다. 이 토큰의 `principal`은 기본적으로 `org.springframework.security.core.userdetails.User` 객체입니다. `@AuthenticationPrincipal CustomUserDetails userDetails`는 `SecurityContextHolder`에서 `Authentication.getPrincipal()`을 호출하여 `principal`을 가져오지만, **이 `principal`이 `CustomUserDetails` 타입이 아닌 `User` 타입이므로 Spring의 `AuthenticationPrincipalArgumentResolver`가 이를 `CustomUserDetails`로 주입하지 못해 `userDetails`가 `null`이 됩니다.**

이에 따라 `productService.searchProductsByCondition(userDetails, ...)` 호출 시 첫 번째 인자로 `null`이 전달되었고, `given(productService.searchProductsByCondition(any(CustomUserDetails.class), ...))` 스텁이 매칭되지 않았습니다. `any(CustomUserDetails.class)`는 `null`이 아닌 `CustomUserDetails` 타입의 객체를 기대하기 때문입니다. 스텁이 매칭되지 않으면 Mockito는 해당 메서드 호출 시 기본값(`null` 또는 타입의 기본값)을 반환하므로, 컨트롤러의 응답 `body`가 비어 있게 된 것입니다.

```java
// 테스트 메서드 내에서 SecurityContextHolder를 직접 확인  
Authentication authentication = SecurityContextHolder.getContext().getAuthentication();  
assertNotNull(authentication);  
assertEquals("test", authentication.getName());  
assertTrue(authentication.getAuthorities().stream()  
        .anyMatch(grantedAuthority -> grantedAuthority.getAuthority().equals("ROLE_SELLER")));
```


***


## 3. 해결

`@AuthenticationPrincipal`로 `null`이 아닌 `CustomUserDetails` 객체를 주입받기 위한 해결 방안으로 `@WithUserDetails` 애노테이션을 사용했습니다. `@WithUserDetails`는 `@WithMockUser`보다 더 구체적으로 `UserDetails` 객체를 `SecurityContext`에 주입할 때 사용됩니다. 이를 위해서는 `UserDetailsService` 인터페이스를 구현한 `UnifiedUserDetailsService` 클래스를 MockBean으로 만들고, `@WithUserDetails`가 이 MockBean을 사용하도록 설정해야 합니다.

```java
@MockBean(name = "unifiedUserDetailsService")  
private UnifiedUserDetailsService unifiedUserDetailsService;
```

`@WithUserDetails`는 `userDetailsServiceBeanName` 속성을 통해 사용할 `UserDetailsService` 빈의 이름을 명시해야 합니다. 이를 지정하지 않으면 `NoSuchBeanDefinitionException: No bean named 'unifiedUserDetailsService' available` 에러가 발생합니다.

그리고서, `@BeforeEach`에서 `@WithUserDetails` 애노테이션이 트리거 하는 `unifiedUserDetailsService.loadUserByUsername("test@test.com")` 호출을 스텁합니다. 이때 반환되는 `CustomUserDetails` 객체가 `@AuthenticationPrincipal`로 주입됩니다.
```java
@BeforeEach  
void setUp() {  
    CustomUserDetails mockUserDetails = new CustomUserDetails(  
            "test@test.com",  //@WithUserDetails의 value와 동일해야 합니다.
            "password123@",  
            Set.of(new SimpleGrantedAuthority("ROLE_USER"))  
    );  
  
    given(unifiedUserDetailsService.loadUserByUsername("test@test.com"))  
            .willReturn(mockUserDetails);  
}
```

`@WithUserDetails`는 `unifiedUserDetailsService`라는 이름의 `UserDetailsService` 빈을 찾습니다. `value` 속성은 `loadUserByName()` 메소드에 전달될 사용자 이름입니다.
```java
@WithUserDetails(  
        value = "test@test.com",  
        userDetailsServiceBeanName = "unifiedUserDetailsService"
)
```

#### "principal" is null 예외 발생
위와 같이 설정하고 나서, 테스트 코드를 돌려보면 다음과 같이 테스트가 실패합니다.

<img width="839" height="254" alt="image" src="https://github.com/user-attachments/assets/d8270e00-f7bb-42eb-ae57-7ea20cee443c" />

```
java.lang.IllegalStateException: Unable to create SecurityContext using @org.springframework.security.test.context.support.WithUserDetails(setupBefore=TEST_METHOD, userDetailsServiceBeanName="unifiedUserDetailsService", value="test@test.com")
	
	at org.springframework.security.test.context.support.WithSecurityContextTestExecutionListener.lambda$createTestSecurityContext$1(WithSecurityContextTestExecutionListener.java:143)
	...
Caused by: java.lang.NullPointerException: Cannot invoke "org.springframework.security.core.userdetails.UserDetails.getPassword()" because "principal" is null
	...
```
`principal`이 null이라서 `getPassword()`를 호출하지 못했다는데, 제가 구현한 `CustomUserDetails`는 아래와 같이 구현한 상태였습니다.
```java
public class CustomUserDetails implements UserDetails {  
  
    private final String username;  
    private final String password;  
    private final Set<SimpleGrantedAuthority> grantedAuthority;  
  
    public CustomUserDetails(String username, String password, Set<SimpleGrantedAuthority> grantedAuthority) {  
        this.username = username;  
        this.password = password;  
        this.grantedAuthority = grantedAuthority;  
    }  
  
    @Override  
    public Collection<? extends GrantedAuthority> getAuthorities() {  
        return grantedAuthority;  
    }  
  
    @Override  
    public String getPassword() {  
        return password;  
    }  
  
    @Override  
    public String getUsername() {  
        return username;  
    }  
}
```
`UserDetails`의 `isAccountNonExpired(), isAccountNonLocked(), isCredentialsNonExpired(), isEnabled()` 메소드는 default 메소드로 true를 리턴하도록 설정되었기 때문에 따로 오버라이딩 하지는 않았습니다.

원인은, `@BeforeEach`에서 Mockito 스텁이 설정되기 전에 `@WithUserDetails`가 `loadByUsername()`을 호출하는 **타이밍 문제** 때문이라고 판단했습니다. Mockito는 스텁이 설정되지 않은 메서드 호출에 대해 `null`을 반환하기 때문입니다.

##### 해결
`@WithUserDetails`의 `setupBefore` 속성을 다음과 같이 변경하여, `SecurityContext` 설정 시점을 `@BeforeEach`보다 더 일찍, 테스트 클래스 로딩 시점에 한 번만 실행되도록 변경했습니다.
```java
@WithUserDetails(  
        value = "test@test.com",  
        userDetailsServiceBeanName = "unifiedUserDetailsService",
        setupBefore = TestExecutionEvent.TEST_EXECUTION
)
```

`setupBefore` 속성의 default 값은 `TestExecutionEvent.TEST_METHOD`입니다. `TEST_METHOD`는 `setUp()` 메서드 실행 전에 수행되며, `TEST_EXECUTION`은 테스트 메서드 실행 전에 수행이 됩니다. 따라서, `setUp()` 메서드 후에 실행을 시키고자 `TEST_EXECUTION`으로 변경하고 테스트가 정상 작동되는 것을 확인할 수 있습니다.

<img width="835" height="109" alt="image" src="https://github.com/user-attachments/assets/1a5673f4-0829-48ce-8467-b652261e49fe" />


***


## 4. 회고

- 무심코 사용했던 `@WithMockUser`, `@WithuserDetails`, `@AuthenticationPrincipal`과 같은 애노테이션이 각각 어떻게 역할하고, 서로 어떻게 상호작용을 하는지 깊이 있게 파악했습니다.
- `any()`와 `nullable()`의 차이가 스텁 매칭에 어떤 영향을 미치는지 이해하고, 상황에 맞는 매처 선택의 중요성을 깨달았습니다.
- 테스트가 통과한다고 해서, 그 테스트가 성공적인 것은 아니라는 것을 깨달았습니다. 테스트가 통과하지만, 원하는 결과가 나오지 않는 것은 곧 테스트가 실패한 것이나 다름이 없었습니다.
- 앞으로 Spring Security 관련 테스트 시 `@WithMockUser`의 한계를 인지하고, 지금과 같이 `@WithUserDetails`를 적극 활용하거나, `@WithSecurityContext`를 사용해볼 것입니다.
- 이와는 별개로, 현재 테스트 코드 안에 작성한 로직들이 과연 필요하였는지에 대해 생각해 보게 된 계기가 되었습니다.