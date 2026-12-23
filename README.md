<img src="https://capsule-render.vercel.app/api?type=waving&color=0:a8edea,100:fed6e3&height=200&section=header&text=System.out.println%28%22Hello%2C%20Hayeon%27s%20GitHub%21%22%29%3B&fontSize=30&fontColor=334155&fontAlignY=40" width="100%" alt="header" />

### 👋 소개
안녕하세요! **웹(앱) 개발자**를 목표로 성장 중인 **민하연**입니다.  
**숫자를 끝까지 확인하던 습관으로, 믿고 맡길 수 있는 코드를 만들겠습니다.**

8년 7개월 동안 회계·세무 실무를 하며 맡은 일을 끝까지 마무리하는 끈기와, 작은 부분도 놓치지 않고 확인하는 습관을 길렀습니다. 이제는 대학에서 전공한 정보통신을 바탕으로 웹(앱) 개발의 기초부터 차근차근 다져가고 있습니다.

---

### 🛠 기술 스택

**Frontend**
<br>
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=html,css,js,react,flutter&theme=light" />
</a>

**Backend**
<br>
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=java,spring,python,django,nodejs&theme=light" />
</a>

**Database & Tools**
<br>
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=mysql,sqlite,git,github,idea,vscode,gradle&theme=light" />
</a>

- **AI 활용 도구:** ChatGPT (개발 질문) · Gemini (에러 분석) · Claude (문서 정리) · GitHub Copilot (VS Code 코드 보조)

---

### 📂 프로젝트 & 포트폴리오

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/noeyhm/SafePet">
        <img src="https://raw.githubusercontent.com/noeyhm/noeyhm/main/assets/team.png" width="100%" alt="SafePet"/>
        <br />
        <sub><b>SafePet (팀 프로젝트)</b></sub>
      </a>
      <br />
      <span>알레르기 맞춤 반려동물 쇼핑몰</span>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/noeyhm/my-music-library">
        <img src="https://raw.githubusercontent.com/noeyhm/noeyhm/main/assets/personal.png" width="100%" alt="개인 음악 라이브러리 관리 시스템"/>
        <br />
        <sub><b>개인 음악 라이브러리 관리 시스템</b></sub>
      </a>
      <br />
      <span>Django와 MySQL을 활용한 음악 정보 관리 프로그램</span>
    </td>
  </tr>
</table>

<details>
<summary><b>1. SafePet — 반려동물 알러지 맞춤 쇼핑몰 (팀 프로젝트 · 4명)</b></summary>

- **기간:** 2026.10.30 ~ 2026.12.07
- **스택:** Java 25, Spring Boot 4, Spring MVC, Spring Data JPA, Thymeleaf, Lombok, Validation, MySQL, Git/GitHub
- **담당 역할:** 회원 파트(`member` 브랜치) — 회원가입·로그인·로그아웃·마이페이지·회원탈퇴, 반려동물 관리, 관리자 회원 관리 및 DB ERD(`members`, `pets`) 설계
- **주요 구현 & 트러블슈팅:**
  - `PasswordEncoder(BCrypt)`로 비밀번호 단방향 암호화 저장 및 `matches()` 로그인 검증, 비로그인/관리자(ADMIN) 권한 접근 제어
  - 회원 탈퇴 시 외래키 충돌 방지를 위해 **반려동물 선삭제 후 회원 삭제** 순서로 `MemberService.deleteMember()` 구성, 관리자 강제 탈퇴에 재사용 및 관리자 계정 탈퇴 차단
  - 회원정보 수정 후 `findByUsername()` 재조회 및 `HttpSession`(`loginUser`) 갱신으로 화면 데이터 불일치 해결
  - 반려동물 CRUD 및 알레르기 성분 다중 체크박스 선택, `@ManyToOne(LAZY)` 연관관계 매핑
- **링크:** [GitHub 저장소](https://github.com/noeyhm/SafePet) | [상세 문서 (Notion)](https://sudsy-dry-863.notion.site/2-SafePet-a6a62e1e388e83d4b93b01361454c257?pvs=143)

</details>

<details>
<summary><b>2. 개인 음악 라이브러리 관리 시스템 (개인 프로젝트 · 작업일 5일)</b></summary>

- **기간:** 2026.09.21 ~ 2026.09.29
- **스택:** Python, Django, HTML5, MySQL, MySQL Workbench, VS Code
- **주요 구현:** 음악 테이블 10개 컬럼 설계(기본키, 별점 기본값 0, 등록·수정일 등) 및 `home` · `list` · `create` · `read` · `update` 화면 구성, 삭제 확인 창 포함 CRUD 웹 기능 구현
- **링크:** [GitHub 저장소](https://github.com/noeyhm/my-music-library) | [상세 문서 (Notion)](https://sudsy-dry-863.notion.site/AI-43162e1e388e802e9b10e3d5039b22c1?pvs=143)

</details>

---

### 🎓 교육 · 경력 · 자격증
- **교육:** [취업기업확대] AI활용 풀스택(프론트엔드, 백엔드) 부트캠프 (자바, 파이썬, 플러터) — 더조은컴퓨터아카데미 (2026.07.27 ~ 2027.02.05)
  - **Backend & DB:** Java, Spring Boot, MyBatis, JSP/Servlet, Django, Node.js(Express), MySQL
  - **Frontend & Mobile:** HTML5, CSS3, JavaScript, jQuery, React, Flutter(Dart)
  - **DevOps & Tools:** Git, Jira, Linux, 클라우드 배포, CI/CD 개념, GPT 활용
- **학력:** 나사렛대학교 정보통신학과 졸업
- **경력:** (주)세줄 경리·세무 실무 (2017.06 ~ 2025.12, 8년 7개월) — 더존 Smart A·위하고 전표 처리, 매입·매출, 거래처·부가세, 자금·증빙 관리
- **자격증:** 컴퓨터활용능력 2급, ITQ 아래한글/엑셀/파워포인트 A등급 | **정보처리기사** 필기 준비 중

---

### 📫 Contact
- **Email:** [mhy0315@naver.com](mailto:mhy0315@naver.com)
- **Notion:** [포트폴리오 바로가기](https://sudsy-dry-863.notion.site/AI-43162e1e388e802e9b10e3d5039b22c1?pvs=143)
