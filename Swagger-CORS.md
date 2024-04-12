## 1. 문제 정의

- 배포 서버에서 Swagger를 통한 테스트에서 자꾸 CORS 에러가 발생하는 문제..

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/a0d867be-3250-4a1c-839d-4103b682242b/Untitled.png?id=d2e21b26-4471-4d1f-93ee-202b83ba9660&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=2ReyPygnDvi16rEFPIOwrwm2k6OelIWAEfpST4wROSg&downloadName=Untitled.png)

## 2. 사실 확인

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/4c7fe154-5bf8-4356-bf04-0116b8913698/Untitled.png?id=3ed3e9a6-d301-4ca5-bd6a-c7c425ac09e0&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=DmHmFaIrpXQYU7DcvnHfjur6ACJTbO_8Dkw0TajJq1k&downloadName=Untitled.png)

분명 위와 같이 Spring Security에서는 CORS 문제를 해결해줬다고 생각했음

여러가지 방식을 확인함.

### 1. setAllowOriginPattern 설정

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/c9f09fe1-d099-4652-b00e-c9716282f609/Untitled.png?id=1d48e05e-1692-48c6-95df-b47cbd298a09&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=xWmSIP2HB8LjUfD8gtuA4AZsLw7XkRId3vfm5f8ROoo&downloadName=Untitled.png)

Crendential을 사용하면 Origin을 * 처리하면 안된다고 해서, 이와 관련된 OriginPattern를 명시해줌

## 결과는?

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/a0d867be-3250-4a1c-839d-4103b682242b/Untitled.png?id=01781fe0-392f-4232-b266-6acc0f5645c6&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=eFYCMX-ZTsX6vHgoaw9t8EkCMu5CNfUeMsZM6jt-yDo&downloadName=Untitled.png)

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/f9615573-abba-4ad4-94f7-e5251bbd3b02/Untitled.png?id=fb67c237-4cd2-4bb1-9694-8f5e60f62c10&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=rrQEM4AQrYgCF4eHV2hsG8gcnZqzKgPoFDcBI-dUI30&downloadName=Untitled.png)

안된다.

결국 여러가지 서칭 끝에, 시큐리티 상의 문제는 아닌 것이 판별됐다.

### 2. (성공) Swagger 기본 서버 URL 설정

```yaml
@EnableJpaAuditing
@SpringBootApplication
//
@OpenAPIDefinition(
    servers = {
        @Server(url = "https://sssg.shop", description = "Default Server URL")
    }
)
//
public class MsgApplication {

    public static void main(String[] args) {
        SpringApplication.run(MsgApplication.class, args);
    }

}
```