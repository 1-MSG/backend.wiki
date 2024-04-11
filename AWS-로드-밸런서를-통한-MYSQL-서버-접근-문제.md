## 1. 문제 정의

- 현재 인스턴스가 2개가 돌아가고 있음

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/a74110b5-68b1-4af4-b8f4-36a6ff415c08/Untitled.png?id=d687f1f3-523e-4c5b-baa5-2d6f2d5fd68e&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=laiOwojAkVHKN7l-mBs1lgNTJstA2A5NHLrwx6vx-zU&downloadName=Untitled.png)

1. 본 서버 인스턴스
2. MYSQL 서버 인스턴스
- 이를 같은 VPC 상에 두고, AWS 로드 밸런서를 통해 분기하여 MYSQL 서버에 접근시킬 생각이었음
- 3306 포트로 분기해봐도 되지 않았음

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/3ab84ce2-18ea-4b3d-8fa4-5c415711cba7/Untitled.png?id=d1b02545-b612-440e-9a75-2ff2711cb4e3&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=dXy0nDo_avPBoitnSzhINC2ElYqV5PkQaKd-IcOepXQ&downloadName=Untitled.png)

---

## 2. 사실 수집

### Curl을 통한 포트 날라가는지 확인

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/2b84c3a4-8ba4-4cf6-a163-de9a29297327/Untitled.png?id=c6b393c0-5a66-40b8-8f40-ae4c8f5ef4c2&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=qU9_2pqzaBte1lczdWjJR9rvpnrx6NMf24r_m9N81iQ&downloadName=Untitled.png)

- HTTP를 통해 제대로 3306번 포트로 돌아가는 것을 확인할 수 있다.
- 이로써 로드 밸런서 설정 자체는 문제가 없는 것을 확인할 수 있다.

### 보안 설정 확인

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/93252861-9054-45db-a648-3750eb307d37/Untitled.png?id=ef92e5bf-c1a4-4e0e-b873-127e43bb587c&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=U-7pUuqBvaTkw_0P5CdPsq3QkTOhO8qQTEppj9XkohA&downloadName=Untitled.png)

- 인바운드 규칙도 정상적으로 확인할 수 있다.

---

## 3. 원인

- 결과적으로 데이터베이스 서버는 HTTPS, HTTP로 접근하는 것이 아니라,
**TCP를 통해 접근해야 한다.
→** 그렇기 때문에 HTTP를 통한 로드밸런싱이 실패하는 것이 당연했다.
- **그렇다면 3306 포트로 쏘아진 TCP 프로토콜을 인식하는 로드 밸런서를 추가하면 된다!
→ 사실 이게 불가능했다.**

---

## 4. 문제점

### 로드 밸런서 유형이 따로 존재

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/3b5437c9-7fff-4c4a-b89e-241b7eaf458e/Untitled.png?id=7d7a05d3-5f1c-4c47-ab28-89cf29ee7b7c&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=Ej0HltfG61LRr67yf2yJTk5RCIk6SKatcj1zrTOP-bE&downloadName=Untitled.png)

- 로드 밸런서를 생성할때, HTTP 정보를 인식하는 것과 TCP/UDP를 분리하는 것이 따로 존재
    - **현재 우리 프로젝트에서는 이 2가지 로드 밸런서 유형이 모두 필요로 하는 상황**
    - 그럼 그냥 2개 다 만들면 되지않을까?

### 한 도메인에 대해 로드 밸런서는 중복 등록이 안됨..

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/128d1e57-dae3-4891-970a-743cb8bc92ef/Untitled.png?id=0dd0218a-87be-486a-a655-9c2ccdec93f7&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=bejvtLv9Qm9dV6pVRQi8D1RzS-qYmVbIE_YRG05APg8&downloadName=Untitled.png)

- 로드 밸런서를 등록하려면 A 레코드에 등록해줘야 하는데, 
A레코드는 도메인당 하나밖에 등록이 안된다.

## 해결법 - 서브 도메인을 활용하자.

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/bb76f615-30de-4f0f-88a4-8ac228ab00a4/Untitled.png?id=f9898f0d-5f58-4a9c-982d-23a927a6081f&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=jqu813hs8Nu_1l2faWkTpRxRsdHR8nIwWAPEvd0Zukg&downloadName=Untitled.png)

- 이를 해결하는 방법으로 서브 도메인을 사용할 수 있다고 한다.
- 서브 도메인은 “아무 이름.(원래의 도메인)” 이런 식으로 지어줘야 한다.

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/fb2e25e4-6d08-4bd6-9872-c58e971a3dcc/Untitled.png?id=060600ac-f5c4-4b83-97e7-fd102f5ee0e0&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=SXp40q0-llqEIO-sc5qw0Pq2V8PxCcuKc60c3AcJAxc&downloadName=Untitled.png)

그리고 생성한 서브도메인의 NS를 복사해서 메인 도메인에 복사한다.

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/ae003673-c74c-46db-8231-32c9e4f9d1a6/Untitled.png?id=0408bdac-1c16-41bd-9cc9-fcb5bfe0ad55&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=YiaH5UTYg-4jN7O0sJCF1rPgot8vime8yJU-8nN0mVg&downloadName=Untitled.png)

이렇게 하면 끝이다

이제 sssg.shop으로 들어오는 트래픽 중 db.sssg.shop으로 들어오는 트래픽은 서브도메인으로 매핑된다.

서브 도메인은 개별적인 도메인임으로 새로운 로드 밸런서를 적용할 수 있다.

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/f4641da1-247b-49ff-a0cc-07e440dd7130/Untitled.png?id=b5f0227f-c9b4-4db4-986c-a8cfd7804774&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=VbHYwtdv3Q1whf7_TmLo27OGxgJKgDNNcBMTgaTRu_o&downloadName=Untitled.png)

이제 서브도메인에 A 레코드를 등록하여, TCP 로드밸런서를 등록해주면 끝이다.

---

## 5. 결과

![Untitled](https://file.notion.so/f/f/495b0510-50aa-41fc-bf5b-523c9bc74476/a07fd833-91b8-481e-b07a-6b3bd5f01f44/Untitled.png?id=ecd8eafd-3ead-41d5-b4a9-705f995af373&table=block&spaceId=495b0510-50aa-41fc-bf5b-523c9bc74476&expirationTimestamp=1712966400000&signature=5LN7edeQICcI0XIuRBYbxOBd2thLZ0TiV2ZZvYVMEPQ&downloadName=Untitled.png)

이제 정상적으로 연결이 된다!