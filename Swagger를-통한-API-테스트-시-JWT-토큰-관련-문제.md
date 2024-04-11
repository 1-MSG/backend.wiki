# 개요

우리 팀은 Swagger를 통해 API 테스트를 자주하는데,
API 호출에 토큰 인증 절차가 포함되어 있는 경우가 있다.

그래서 매번 JWT 토큰 값을 알아와서 붙여넣고 하고 했었는데..
이게 너무 불편했다.. 그래서 이걸 좀 편하게 할 수 없을까?

해결법은 이거다.

로그인할때 발급된 토큰으로,
**딱 한번만 인증을 하면 나머지 API 테스트할때는 더이상 인증하지 않아도 되도록!**

# 해결법

## Swagger Config 값 추가

스웨거 설정 코드에 아래와 같이 추가해줬다.

```java
@Configuration
public class SwaggerConfig {

    private static final String BEARER_TOKEN = "Bearer ";
    private static final String BEARER_SCHEME = "bearer";
    private static final String BEARER_FORMAT = "JWT";

    @Bean
    public OpenAPI openAPI() {
        return new OpenAPI()
		        // -------- 추가해준 곳
            .components(new Components())
            .addSecurityItem(new SecurityRequirement().addList(BEARER_TOKEN))
            .components(new io.swagger.v3.oas.models.Components()
                .addSecuritySchemes(BEARER_TOKEN, new SecurityScheme()
                    .name(BEARER_TOKEN)
                    .type(Type.HTTP)
                    .scheme(BEARER_SCHEME)
                    .bearerFormat(BEARER_FORMAT)))
            // ---------------------------
            .info(apiInfo());
    }

    private Info apiInfo() {
        return new Info()
            .title("MSG조 Springdoc 테스트")
            .description("Springdoc을 사용한 Swagger UI 테스트")
            .version("1.0.0");
    }
}
```

그냥 쉽게 말해서 Swagger-ui에 Authorize 버튼을 세팅해주는 것이다.
그리고 인증 타입을 bear 방식으로 설정해준다.

딱 이정도만 이해하면 될 것이다.

# 사용법

## 1. 로그인 API 실행해서 토큰 얻기

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/6b296465-6beb-4f13-bbcc-5617177b6bb1/Untitled.png?id=de47b857-2301-4354-80f3-760f23e26107&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=1G3XCzEUKansenZ3njqk2rdbNieR6jdxy4P8J1cdrno&downloadName=Untitled.png)

애석하게도 그래도 한번은 로그인 API를 실행해야 한다..

그리고 Header에서 토큰을 얻어주자

### 주의점

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/3e2b6b8f-7b36-4683-8b43-36258be6f162/Untitled.png?id=3c0a428b-02f1-434d-b533-6f2564d03882&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=ojdvljvuutFh4oeHCqMu6Z1xnwqLU55xslPB569qQ1M&downloadName=Untitled.png)

여기서 중요한 점은 Bearer 부분은 복사하면 안된다.

Bearer 부분을 제외한 그 뒤에 부분만 복사하자.

## Authorize 가서 복사

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/e67067f4-dec9-4110-8c6b-e1c1b7774dea/Untitled.png?id=6ee657ec-8e7d-46ce-8288-f1ee4837fcec&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=XEBHYOibh4nf-phGDdNDrsz4q3xsgbCgzzLDH4zwzz0&downloadName=Untitled.png)

이제 복사하자

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/8450027f-cfa5-4f31-aa37-3de28f142bbe/Untitled.png?id=1ae73bdc-8d8a-4949-b83b-a1a4c4ed8152&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=sn8PcebA0tQrg1yGU0cnV9bSjKUnMiRy_LUKyQztapw&downloadName=Untitled.png)

이렇게 나오면 성공이다.

만약 JWT 인증 상태를 풀고 싶다면 Logout을 누르면 된다.

## 3. API 테스트하기

여기서는 좋아요 관련 API를 테스트했다.

### 상태 확인

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/8d8f7a00-cf17-49d7-9193-0a706e2c9253/Untitled.png?id=a1178250-0b4d-4f5f-b7ce-8c9e9b34eb34&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=e8Oo-I0HOv5E8QHrqk_19flTn9dc4Kgx9dUtNKdErjI&downloadName=Untitled.png)

오른쪽을 보면 이제 모든 API에 락이 걸려있는 것을 볼 수 있다.

만약 logout을 했다면, 저 락이 풀려있다.

### like 테스트

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/a4529b53-98f9-4764-b835-6c338ae0f11f/Untitled.png?id=d277c59b-1ba9-483b-b166-b574b099f6db&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=JpPTKbdJ0VXzx9LrlA2JHiUFvRkPFjdrCNbdo2lEdAo&downloadName=Untitled.png)

header에 자동적으로 bear 토큰을 날리고 정상적으로 응답이 도착하는 것을 확인할 수 있다.

- H2 데이터베이스를 켜서 테스트를 실행해보니 정상적으로 테스트가 통과한다.
→ 이는, test-application.yml의 설정 파일을 이용하고 있지 않다는 뜻
→ 의도대로 되고 있지 않다는 뜻이다.
- 이를 해결하기 위해 다양한 방법을 사용했다.

# 배운점

여태까지는 한번도 swagger를 써볼 기회가 없었는데, 팀원분들 덕분에 써보게 됐다.

덕분에 여러가지 기능을 익히게 됐는데, 유용하게 쓸 수 있을 것 같다.