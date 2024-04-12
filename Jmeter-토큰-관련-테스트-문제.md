## 1. 문제 정의

현재 Jmeter를 통해서 성능 테스트를 진행중입니다.
문제는 Token이 필요한 테스트, 이를 어떻게 해결할지에 대해서 계속 찾아봤습니다.

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/19f66b4a-cf17-4c92-807c-d262e7a900e1/Untitled.png?id=849701a3-bae8-4631-8dea-1b09212e621d&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=ZtZj7uDIB77nuzoKemley8GfVxjKjgPdUvl4KTMNnLI&downloadName=Untitled.png)

## 2. 해결 방법

### 1. Login API를 통한 Token 발급

일단 만들어둔 API를 통해 AccessToken을 받아오는 것부터 먼저 시작했습니다.

LoginAPI로 요청할 시, 저희는 반환값으로 아래와 같이 “accessToken”으로 값이 담겨오도록 했습니다.

```json
{
  "isSuccess": true,
  "status": "USER204",
  "data": {
    "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaFRva2VuIiwic3ViIjoiMzZmOWRkZGItYjhlNi00YzU3LTliY2QtNDVhMmZlMWNmOWUyIiwiaWF0IjoxNzEyODAzMDkyLCJleHAiOjE3MTI4MTE3MzJ9.yWCg04K1HD54QvNMe9CT3XUxM5ZqjzApsgSQmaUNtl8",
    "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzVG9rZW4iLCJzdWIiOiIzNmY5ZGRkYi1iOGU2LTRjNTctOWJjZC00NWEyZmUxY2Y5ZTIiLCJpYXQiOjE3MTI4MDMwOTIsImV4cCI6MTcxMjgwNjA5Mn0.iagyMk8ajufDtq1KuziPu18xQ2iUsn6r-BLDIhUQ-xI",
    "userId": 5,
    "name": "User1",
    "email": "user1@naver.com",
    "uuid": "36f9dddb-b8e6-4c57-9bcd-45a2fe1cf9e2"
  },
  "message": "통합 로그인 성공"
}
```

Login API의 response Data를 파싱하는 방법을 사용하자는게 해결책이었습니다.

### 2. Jmeter에서 LoginAPI 실행하고, “accessToken” 추출하기

먼저 Sampler를 통해 Login API를 실행시켜줘야 합니다.

이를 위해선 먼저 Header에 Content-type을 applicaiton/json으로 해줘야하므로
Header 설정을 추가해줍시다.

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/a444477d-47c2-45a5-b264-f54c4a502cae/Untitled.png?id=fe89fddc-c603-4dbb-8104-85839ad9a212&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=4Q8dkMGRslrDEr_g73ocBPZXsz1MxOd4Lxuc5A4_AOo&downloadName=Untitled.png)

Add > Config Element > HTTP Header Manager

에서 Content-type : application/json으로 설정해줍니다.

그리고 아래와 같이 Sampler를 만든 후, 
Login API를 실행시켜 token이 포함된 response data를 반환시켜 줍시다.

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/c6aa112d-df26-4148-a250-1612b35d949e/Untitled.png?id=da75877a-bb74-4b04-9275-6e288df808fb&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=keRWyUWl0xCegpoDbl6jIlc59IPihw2FdnT1Pwwxsj0&downloadName=Untitled.png)

이후 핵심은 **JSON Extractor**을 통해 Json 메시지에서 “accessToken”을 파싱하는 것입니다.

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/31b982cb-e023-4c43-a49c-3353807da488/Untitled.png?id=530d0782-c583-4917-ad15-f56b9e4f34d5&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=63f0iYX-qVm15VxAyKo-XFByD7NquCL-zJVz-ujjc7E&downloadName=Untitled.png)

Add > Post Processors > JSON Extractor에서 파싱을 진행해줍니다.

여기서 문법적 핵심은 다음과 같습니다.

$는 루트 객체를 나타내고

`.`  : 현재 객체의 속성에 접근할 때 사용합니다.

- 여기서는 data 속성에 접근했으므로 `.data`  의 형태로 사용습니다.

`..`  : 이는 재귀적으로 탐색해서 속성을 탐색한다는 뜻인데, 이는 예시로 보는 것이 더 쉽습니다.

- data..accessToken은 accessToken이라는 속성이 data 객체 어디에 있든 찾겠다는 의미입니다.

`Names of created variables`  : 여기는 자신이 사용할 변수 이름을 적으면 됩니다.

- 즉 저는 이름을 token으로 했습니다. 자신이 원하는 이름으로 하셔도 무방합니다.

이를 통해서 accessToken을 파싱해낼 수 있습니다.

### accessToken 파싱 결과 확인하기

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/f0a1aa0d-66c8-4117-95df-23fc8e0350b9/Untitled.png?id=3013b9ad-848f-42b7-906d-e7006258cf63&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=u4LCy39mt-PR8Ilr0wbhw8eVuNeq3aFTZ3_ELtEmcu0&downloadName=Untitled.png)

결과를 확인하기 위해 View Results Tree와 `Debug Sampler` 를 추가합시다.

Debug Sampler를 꼭 넣어주셔야 합니다.

Debug Sampler는 ADD > Sampler > Debug Sampler로 찾을 수 있습니다.

이후 해당 Test 쓰레드를 실행시킨 후, View Results Tree에서 결과를 확인해보면..

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/5d24e60a-fc5e-465c-9c1b-19c0d8275c86/Untitled.png?id=62928ccd-3b76-4e71-9623-531da3bc7140&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=KmbVQIBp297JGaMZNQnVGb-_P7m7SEKzWwznlUqU9Zc&downloadName=Untitled.png)

Debug Sampler에서 정상적으로 파싱된 것을 확인할 수 있습니다.

## 3. 추출한 토큰을 Header에 추가하여 API 테스트 진행하기

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/dc416517-e6a9-4069-8b08-a4f4e33b63db/Untitled.png?id=26b5b9a2-95eb-4b89-b703-ff4191f9a760&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=PefyBJ2E2L3wkRKbCSm8ukn3t3aeo49fqW2gvlfEOc0&downloadName=Untitled.png)

이제 모든 설정이 끝났습니다.

토큰을 사용할 API에 대한 Sampler를 만들고, 그 아래에 HTTP Header Manager를 둡니다.

그리고 위 그림과 같이  설정해주세요!

핵심은 `Bear ${JSON Extractor 에서 설정한 변수 이름}`을 하셔야 합니다.

이제 테스트를 실행시켜보면

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/b76a3223-b7e5-423e-94b0-dfcf1a14829e/Untitled.png?id=0cd40829-7d25-4a2f-b192-55aa3a53229a&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712973600000&signature=eqZi_m7TGny0c22XBriXsmigqzk0jmSI85_xnFshdWg&downloadName=Untitled.png)

테스트할 API가 정상적으로 성공하고,

Request Headers를 보면 Authorization 헤더에 토큰이 들어간 것을 확인할 수 있습니다!

## 추후 개선할 점

위와 같은 방식의 단점은 모든 쓰레드마다 Get Token에 대한 Sampler를 넣어줘야 한다는 것입니다.

그리고 Thread가 100이라면 Get Token이 100번 실행된다는 점..

나중에는 이 방식을 개선하는 법을 찾아야 합니다.