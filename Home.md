# 📂 MSG Wiki

## 01 컨벤션

<html>
<body>
<!--StartFragment--><p><strong>공통</strong></p>
<ul>
<li>커밋 컨벤션</li>
</ul>

타입 | 설명
-- | --
feat | 코드에 새로운 기능(feature) 추가
fix | 버그 수정
BREAKING CHANGE | 이전 버젼과 호환되지 않는 변경 내역으로, !로 표시할 수 있음 (예: feat!:)
docs | 개발 문서 변경
style | 들여쓰기, 따옴표, 세미콜론 등 코드 형식 및 스타일 변경
ci | CI/CD 관련 코드 변경
refactor | 중복된 코드 제거, 변수명 변경, 코드 단순화 등 리팩터링 관련
test | 테스트 관련 코드 변경
build | 빌드 시스템 관련 코드 변경
perf | 성능 개선  관련 코드 변경
chore | 기타 코드 변경


<pre><code class="language-bash">타입[클래스명]: 설명 (#이슈번호)

본문

타입별 label 등록

// 예시
feat: 회원가입 기능 구현#4

유효성 검사 로직 추가
아이디 중복확인 로직 추가

</code></pre>
<ul>
<li>기능 단위로 커밋</li>
<li>merge 주기 : 하루에 한 번</li>
</ul>
<p><strong>🧑‍💻 협업 컨벤션</strong></p>
<ul>
<li>존중을 기반으로 의사소통한다.</li>
<li>서로를 질타하는 말을 하지 말 것.</li>
<li>적극적인 코드 리뷰로, 모두의 성장을 도모한다.</li>
</ul> 

[세부 사항]()

***
## 02 트러블 슈팅
- [Filter 내부 ExceptionHandling 호출 불가 문제](https://github.com/1-MSG/backend/wiki/Filter-%EB%82%B4%EB%B6%80-Exception-Handling-%ED%98%B8%EC%B6%9C-%EB%B6%88%EA%B0%80-%EB%AC%B8%EC%A0%9C)

- [포스트맨 로그인 상황에서의 테스트 편의성 개선](https://github.com/1-MSG/backend/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%7C-%ED%8F%AC%EC%8A%A4%ED%8A%B8%EB%A7%A8-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%83%81%ED%99%A9%EC%97%90%EC%84%9C%EC%9D%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%8E%B8%EC%9D%98%EC%84%B1-%EA%B0%9C%EC%84%A0)

- [양방향 관계 Mapping) Builder 패턴과 NullPointException](https://github.com/1-MSG/backend/wiki/%EC%96%91%EB%B0%A9%ED%96%A5-%EA%B4%80%EA%B3%84-Mapping%29-Builder-%ED%8C%A8%ED%84%B4%EA%B3%BC-NullPointException)


- [H2 In‐memory 데이터베이스를 통한 테스트 코드 작성 환경 세팅 에러](https://github.com/1-MSG/backend/wiki/H2-In%E2%80%90memory-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4%EB%A5%BC-%ED%86%B5%ED%95%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C-%EC%9E%91%EC%84%B1-%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85-%EC%97%90%EB%9F%AC)

- [Swagger를 통한 API 테스트 시 JWT 토큰 관련 문제](https://github.com/1-MSG/backend/wiki/Swagger%EB%A5%BC-%ED%86%B5%ED%95%9C-API-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C-JWT-%ED%86%A0%ED%81%B0-%EA%B4%80%EB%A0%A8-%EB%AC%B8%EC%A0%9C)

- [AWS 로드 밸런서를 통한 MYSQL 서버 접근 문제](https://github.com/1-MSG/backend/wiki/AWS-%EB%A1%9C%EB%93%9C-%EB%B0%B8%EB%9F%B0%EC%84%9C%EB%A5%BC-%ED%86%B5%ED%95%9C-MYSQL-%EC%84%9C%EB%B2%84-%EC%A0%91%EA%B7%BC-%EB%AC%B8%EC%A0%9C)

- [Git Action 커밋을 통한 변경 감지 오류](https://github.com/1-MSG/backend/wiki/Git-Action-%EC%BB%A4%EB%B0%8B%EC%9D%84-%ED%86%B5%ED%95%9C-%EB%B3%80%EA%B2%BD-%EA%B0%90%EC%A7%80-%EC%98%A4%EB%A5%98)

- [Swagger CORS](https://github.com/1-MSG/backend/wiki/Swagger-CORS)

- [Jmeter 토큰 관련 테스트 문제](https://github.com/1-MSG/backend/wiki/Jmeter-%ED%86%A0%ED%81%B0-%EA%B4%80%EB%A0%A8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%AC%B8%EC%A0%9C)
***
## 03 스크럼 및 회고
![스크럼 달력](https://github.com/1-MSG/backend/assets/81681883/41f6083e-2d7f-487c-88b2-cf94563ebb2a)