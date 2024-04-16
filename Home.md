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

[컨벤션 세부 사항](https://github.com/1-MSG/backend/wiki/%EC%BB%A8%EB%B2%A4%EC%85%98-%7C-%EC%84%B8%EB%B6%80-%EC%82%AC%ED%95%AD)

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

- [Spring Security CORS 오류](https://github.com/1-MSG/backend/wiki/Spring-Security-CORS-%EC%98%A4%EB%A5%98)
***
## 03 스크럼 및 회고
<details>
<summary>📝 1주차 회고</summary>
<div markdown="1">
<ul>
<li><a href = "https://insidious-case-eb8.notion.site/318120e89f0c4e71a6125d5409b01a6f">2/27 회고</a>
<li><a href = "https://insidious-case-eb8.notion.site/e40586587bfb4ae88f8b1ca5a64fe608">2/28 회고</a>
<li><a href = "https://insidious-case-eb8.notion.site/2245385ba51345c899bca397eaa42d64">2/29 회고</a></li>
</ul>
</div>
</details>

<details>
<summary>📝 2주차 회고</summary>
<div markdown="1">
<ul>
<li><a href = "https://insidious-case-eb8.notion.site/880a545f087e4504b8537163920fc66e">3/4 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/56efc02950ce4b849c69d52ab8666a2d">3/5 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/cfb3f20c147e45ea8686a5cc03c55853">3/6 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/305658338f654ca6ae74b3da543a9ff5">3/7 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/d71dc90e96964aab845cc94ca3d06367">3/8 회고</a></li>
</ul>
</div>
</details>

<details>
<summary>📝 3주차 회고</summary>
<div markdown="1">
<ul>
<li><a href = "https://insidious-case-eb8.notion.site/5b9aae91d29247128a76f48ce9fc6ed2">3/12 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/17321014b8a9486592ffc882e4f50744">3/13 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/c0fc636e98cb488aba5507e57adec85a">3/14 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/48a78e31b5a0463396eb63c4950d75a8">3/15 회고</a></li>
</ul>
</div>
</details>

<details>
<summary>📝 4주차 회고</summary>
<div markdown="1">
<ul>
<li><a href = "https://insidious-case-eb8.notion.site/babc1ad001f7484181aaef24a1547680">3/18 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/f6d745cbd9d8482fb4202d55c29a8d57">3/19 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/501db25ad5c64a4298aba212db9480ab">3/20 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/9c4383c5ad554547974d8df17cf86b71">3/21 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/92402599994349c4b10ae11f92d34e96">3/22 회고</a></li>
</ul>

</div>
</details>

<details>
<summary>📝 5주차 회고</summary>
<div markdown="1">
<ul>
<li><a href = "https://insidious-case-eb8.notion.site/9353b3629b91462f82f9e562ba4f2ce8">3/25 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/2426e6593d7644d1ab63f3d4ad3cb959">3/26 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/c3e82dccbf104a2c9830c8dbd2e4032a">3/27 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/8dc56b32d93b4dba98c7d6a9ae82b0f7">3/28 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/9858abe81e5a434eb360c24e88d3e8fb">3/29 회고</a></li>
</ul>

</div>
</details>

<details>
<summary>📝 6주차 회고</summary>
<div markdown="1">
<ul>
<li><a href = "https://insidious-case-eb8.notion.site/950457ed737943bb903aa736d031308d">4/1 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/e5fa094dec5a4ac2953eccb23abeaba7">4/2 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/09f1cbcdd5b748f1a69b2e113ffce03c">4/3 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/423a09fe43f1430ebcb481af7376b9a8">4/4 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/87bc7dfc39ee4e73a08e53dced4c3780">4/5 회고</a></li>
</ul>

</div>
</details>
<details>
<summary>📝 7주차 회고</summary>
<div markdown="1">
<ul>
<li><a href = "https://insidious-case-eb8.notion.site/8d74965966a14241b9dbe7b98671233b">4/8 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/a1ea505c591044ed809af80d01da843b">4/9 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/c964dd4553ce467ab81e2902dbf5ad79">4/11 회고</a></li>
<li><a href = "https://insidious-case-eb8.notion.site/e39b791d1cd84bd5985b18019b0f6a44">4/12 회고</a></li>
</ul>

</div>
</details>