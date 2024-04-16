## 1. 문제 정의

- 일부 API만 CORS 에러 발생
- 동일 브라우저, 같은 APP의 다른 API 호출 시, CORS 오류 뜨거나 안뜨거나 하는 증상 발생

---

## 2. 사실 수집

- Spring Security *`CorsConfigurationSource` 사용하여 CORS Setting*
- 중간에 자꾸 CORS 에러가 발생하여, `WebMvcConfigurer` MVC Config 추가 하여 Cors 추가 처리

---

## 3. 원인추론

- Allow Origin을 (”*”)로 모두 풀어 줬는데, 적용이 안되는 것 같다.
- 중간에 문제가 있어 추가 등록한 webConfig와 corsConfig가 충돌 된다.
- Security Version에 따른 설정 오류

---

## 4. 원인

- 결론 적인 원인은 Version에 따른 Cors 설정이 조금 바뀌어야 된다.
- 사용 중인 Security Version : 6.1.7
- 참고한 코드 Security Version : 6.2.*

공식문서에 6.2* 버전으로 업데이트 되며 추가된 내용이 있었다.

![](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/872cfdc4-5d0b-4803-b86a-343564193663/Untitled.png?id=eea53454-c8d4-43bb-8b6b-0347c21ab016&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1713319200000&signature=KxuORR6CjMJk-m9iFddcu6Nna6LNu_SxXXa1Gc549Ug&downloadName=Untitled.png)

해당 내용은, 6.2 버젼부터, *`CorsConfigurationSource` 이 Bean에 등록되어 있으면, 자동으로 cors 설정은 enable 시킨다는 내용이다.*

즉, 사용중인 6.1* 버젼에서는 filter에서 cors 설정을 따로 enable 처리 해줘야 한다는 뜻이다.

사용한 코드는 다음과 같다.

```java
수정 전 Version

@Bean
    public CorsConfigurationSource corsConfigurationSource () {
        return request -> {
            var cors= new org.springframework.web.cors.CorsConfiguration();
            cors.setAllowedOriginPatterns(List.of("*"));
            cors.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
            cors.setAllowedHeaders(List.of("*"));
            return cors;
        };
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {

        http
                .csrf(CsrfConfigurer::disable)
```

```java
수정 후 Version

@Bean
    public CorsConfigurationSource corsConfigurationSource () {
        return request -> {
            CorsConfiguration config = new CorsConfiguration();
            config.setAllowedHeaders(Collections.singletonList("*"));
            config.setAllowedMethods(Collections.singletonList("*"));
            config.setAllowedOriginPatterns(Arrays.asList(
                    "http://localhost:3000",
                    "https://ssgcom-app.vercel.app/",
                    "https://admin.sssg.shop/"
            ));
            config.setAllowCredentials(true);
            config.addExposedHeader("*");
            return config;
        };
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                .csrf(CsrfConfigurer::disable)
                .cors(corsConfigurer -> corsConfigurer.configurationSource(corsConfigurationSource())) //add
```

---

## 5. 결과

해결하기 위해서 추가했던 MVC Config는 삭제 처리가 되었고,

securityFilter에, cors 설정에 대한 부분을 명시적으로 변경 해주었더니, 정상적으로 작동 되었다.

데이터 패칭 작업이 늦어지면서, 정상적으로 CORS 처리가 되고 있는지 확인이 늦게 된 것 같다.

또한, 임시방편으로 추가한 MVC Config가 일부? 부분적? 으로 동작되며 상황 자체가 꼬여 버린 것 같다…

느낀점은, 공식문서를 좀 잘 보고 하자…

> https://docs.spring.io/spring-security/reference/whats-new.html#_configuration
>