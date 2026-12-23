## 📂 프로젝트 & 포트폴리오

| SafePet (팀 프로젝트) | 개인 음악 라이브러리 관리 시스템 |
| :---: | :---: |
| <img src="SAFEPEТ_THUMBNAIL_URL" width="380" alt="SafePet 대표 이미지" /> | <img src="MUSIC_LIB_THUMBNAIL_URL" width="380" alt="개인 음악 라이브러리 관리 시스템 대표 이미지" /> |
| 알레르기 맞춤 반려동물 쇼핑몰 | Django·MySQL 기반 음악 정보 관리 |
| [GitHub](SAFEPEТ_GITHUB_URL) · [Notion](SAFEPEТ_NOTION_URL) | [GitHub](MUSIC_LIB_GITHUB_URL) · [Notion](MUSIC_LIB_NOTION_URL) |

<details>
<summary><b>상세 보기: SafePet (2026.10.30 ~ 2026.12.07 · 4명)</b></summary>

- **스택**: Java 25, Spring Boot 4, Spring MVC, Spring Data JPA, Thymeleaf, Lombok, Validation, MySQL, Git/GitHub
- **담당 역할**: 회원 파트(`member` 브랜치) — 회원가입·로그인·로그아웃·마이페이지·회원탈퇴, 반려동물 관리, 관리자 회원 관리 및 DB ERD(`members`, `pets`) 설계
- **주요 구현 & 트러블슈팅**
  - `PasswordEncoder(BCrypt)`로 비밀번호 단방향 암호화 저장 및 `matches()` 검증, 비로그인/관리자(`ADMIN`) 권한 접근 제어
  - 회원 탈퇴 시 외래키 충돌 방지를 위해 **반려동물 선삭제 후 회원 삭제** 순서로 `MemberService.deleteMember()` 구성, 관리자 강제 탈퇴에 재사용 및 관리자 계정 탈퇴 차단
  - 회원정보 수정 후 `findByUsername()` 재조회 및 `HttpSession`(`loginUser`) 갱신으로 화면 데이터 불일치 해결
  - 반려동물 CRUD 및 알레르기 성분 다중 체크박스 선택, `@ManyToOne(LAZY)` 연관관계 매핑

</details>

<details>
<summary><b>상세 보기: 개인 음악 라이브러리 관리 시스템 (2026.09.21 ~ 2026.09.29 · 개인)</b></summary>

- **스택**: Python, Django, HTML5, MySQL, MySQL Workbench, VS Code
- **주요 구현**: 음악 테이블 10개 컬럼 설계(기본키, 별점 기본값 0, 등록·수정일 등) 및 `home` · `list` · `create` · `read` · `update` 화면 구성, 삭제 확인 창 포함 CRUD 웹 기능 구현

</details>
