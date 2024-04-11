## 1. 문제 정의

- 현재 Redis와 Spring 컨테이너 2대가 Docker를 통해 돌아가고 있는 상황

### 배포가 되는 과정

1. Dockerfile을 통해 커스텀한 Redis와 Spring 이미지를 생성합니다.
2. 생성한 이미지를 Docker Hub에 업로드
3. ssh 환경에서 해당 이미지를 다운로드 받아 docker-compose를 통해서 실행

### 개선안

- 이렇게하면 매번 커밋이 일어날때마다 Redis와 Spring 이미지를 생성하고, 
업로드하고, 이미지를 다운로드 받고 docker-compose를 통해 실행시키는 작업을 반복해야 합니다.
→ 매번 이렇게 하기에는 배포작업이 너무 오래걸림..
- 이전 커밋과 현재 커밋을 비교해서, 특정 파일이 변했을 때만 특정 yml을 실행하도록 변경했습니다!

```yaml
if git diff --name-only ${{ github.event.before }} ${{ github.sha }} \
| grep '타겟 위치'

```

이런 식으로 이전 커밋과 현재 커밋을 비교하려고 했는데.. 

```yaml
fatal: ambiguous argument 'origin/master': unknown revision or path not in the working tree.
```

위 오류만 뜨면서 잘 안된다..

## 2. 문제 해결

이유를 알아보니 fetch-depth를 설정하지 않았기 때문에, commit History를 불러오지 않아서 이다.
그래서 아래와 같이 checkout을 할때 아래의 설정을 추가해줬다.

```yaml
 - uses: actions/checkout@v4
    with:
      fetch-depth: 0
```

위처럼 fetch-depth를 0으로 설정함으로써 모든 localHistory의 로그를 불러왔다.

---

## 3. 개선점

fetch-depth를 0으로 설정하니까, 모든 localHistory를 다 불러온다.

그러니까 commit이 많아질수록 부하가 심해진다는 뜻..

가장 최신의 커밋만 가져올 수 있는 방법을 찾아야겠다.