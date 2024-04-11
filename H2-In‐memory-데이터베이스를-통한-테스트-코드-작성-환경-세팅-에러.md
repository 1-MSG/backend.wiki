# 개요

CRUD 관련 테스트를 위해 테스트 코드를 작성하고,
이걸 Git Action에 올렸을 때, 매번 테스트하려고 한다.

근데 모든 팀원들의 데이터베이스 세팅 환경이 다르기 때문에
H2 데이터베이스의 In-memory 시스템을 이용하려고 한다.

이를 이용하면 H2 서버가 켜져있지 않아도, 데이터베이스 테스트가 가능하다.



그래서 위와  같이 test 폴더 안에 추가적인 application.yml 파일을 생성하여
아래와 같이 H2 데이터베이스 설정을 해줬다.

```
yaml
spring:
  datasource:
    url: jdbc:h2:mem:test
    username: sa
    password:

  jpa:
    hibernate:
      ddl-auto: create-drop
    properties:
      hibernate:
        format_sql: true
    database-platform: org.hibernate.dialect.H2Dialect

logging:
  level:
    org.hibernate.type: debug
    p6spy: info

```

# 문제 상황

```java
@SpringBootTest
class OrderServiceTest {

    @Autowired
    OrderService orderService;

    @Test
    @DisplayName("uuid를 찾을 수 없다면 OrderException이 발생한다.")
    void OrderServiceTest() {
        //given
        OrderDto orderDto = new OrderDto();
        Assertions.assertThatThrownBy(
                () -> orderService.saveOrder(List.of(orderDto), "test"))
            .isInstanceOf(OrderException.class);
        //when
        //then
    }
}
```

- 평소와 같이 데이터베이스를 써야하니까, 
@SpringBootTest를 통해 웹 서버와 연동되는 테스트 환경을 만들어 준 후 테스트를 진행시켜줬다.

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/acb0a5d9-cc29-4838-9427-3b10c66bc595/Untitled.png?id=c51f133f-bc9c-45cd-8a45-874514bcba5d&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=NqLH-V-mGrEy3pTTPXmGeTgd9BeSjs_gqfmgzhnUC3U&downloadName=Untitled.png)

- 에러가 뜬다. 쉽게 말해서 데이터베이스 서버와 연동되어 있지 않다는 뜻.
- H2 데이터베이스를 켜서 테스트를 실행해보니 정상적으로 테스트가 통과한다.
→ 이는, test-application.yml의 설정 파일을 이용하고 있지 않다는 뜻
→ 의도대로 되고 있지 않다는 뜻이다.
- 이를 해결하기 위해 다양한 방법을 사용했다.

# 해결 시도

## 시도 1(실패) : @DataJpaTest 어노테이션 활용

@DataJpaTest라는 어노테이션을 활용하면, jpa를 통한 테스트를 좀 더 편하게 할 수 있다고 한다.
그래서 이를 통해서 해결하려고 했다.

```java
@DataJpaTest
class OrderServiceTest {

    @Autowired
    OrderService orderService;

    @Test
    @DisplayName("uuid를 찾을 수 없다면 OrderException이 발생한다.")
    void 예외_발생_테스트() {
        //given
        OrderDto orderDto = new OrderDto();
        Assertions.assertThatThrownBy(
                () -> orderService.saveOrder(List.of(orderDto), "s"))
            .isInstanceOf(OrderException.class);
        //when
        //then
    }
}
```

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/541fbf2b-a936-43ec-b03e-d01f9cd18e09/Untitled.png?id=4ac890d0-ae22-4f37-873f-98ecf05dd794&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=a7q_hnwK5DHDo_FiUBD0flFvvNc3Vqav-GlSYsbxtdg&downloadName=Untitled.png)

- 이번에는 OrderService Bean을 찾을 수 없다는 에러가 뜬다.
- 이유를 찾아보니, @DataJpaTest는 DataBase관련된 세팅,
즉 Entity와 Respository 관련만 Bean 등록을 해준다고 한다.
→ **Service는 빈 등록을 해주지 않았기 때문에, 당연히 @Autowired 할 수 없었던 것**
- 이제 여기서 orderService 빈을 가져올 수 있는 방법이 없을까?

## 시도2(성공) : @Import를 통해 클래스 가져오기

```java
@DataJpaTest
@Import(OrderService.class)
class OrderServiceTest {

    @Autowired
    OrderService orderService;

    @Test
    @DisplayName("uuid를 찾을 수 없다면 OrderException이 발생한다.")
    void 예외_발생_테스트() {
        //given
        OrderDto orderDto = new OrderDto();
        //when,then
        Assertions.assertThatThrownBy(
                () -> orderService.saveOrder(List.of(orderDto), "s"))
            .isInstanceOf(OrderException.class);
    }
}
```

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/a5b98ae0-fc62-406b-af90-1f75a4a8d666/Untitled.png?id=2ba725bf-4346-45c7-8f76-bebe403c71f3&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=Yx7p7DGizYQjETWc835m_srDm63WcERd2t9ve9qsrC4&downloadName=Untitled.png)

이렇게 하니 성공적으로 테스트가 통과하였다!

# 배운점

여기서 신기한 점을 배웠다.

@DataJpaTest를 사용하면 h2 in-memory를 만들 필요가 없다.
**스스로 만들어준다.**

즉 이용만 해주면 된다. → 한마디로 그냥 사용만 해주면 된다는 뜻

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/616154d6-7b74-4aa5-998e-35c60e5be07f/Untitled.png?id=7b0a1267-fe37-430e-a3f6-fac79b5ff380&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=G4mTexjjUYmd2n_DOUjROHdomMlMDrNzCjoi-6S0xcY&downloadName=Untitled.png)

기존에 만들었던 test-application.yml을 삭제하고 테스트 코드를 실행해보자.

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/d7315732-bf87-4daf-88b5-499d13be0823/Untitled.png?id=665bf723-2955-45a8-8402-1f60c6d792a9&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=PGOsIyi1thlegQGsbgyoQ_o9RTB5lRE1uaCePmm7DcQ&downloadName=Untitled.png)

오 그래도 완전히 성공한다!

이제 따로 테스트용 application.yml 파일을 만들 수고를 덜었다.