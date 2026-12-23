## 📂 프로젝트 & 포트폴리오

| SafePet (팀 프로젝트 · 4명) | 개인 음악 라이브러리 관리 시스템 (개인 · 5일) |
| :---: | :---: |
| <img src="SAFEPET_THUMBNAIL_URL" width="380" alt="SafePet 대표 이미지" /> | <img src="MUSIC_LIB_THUMBNAIL_URL" width="380" alt="개인 음악 라이브러리 관리 시스템 대표 이미지" /> |
| `2026.10.30 ~ 2026.12.07` · 회원/반려동물 파트 | `2026.09.21 ~ 2026.09.29` · 풀스택 CRUD |
| 알레르기 맞춤 반려동물 쇼핑몰 | Django·MySQL 음악 정보 관리 |
| [GitHub](SAFEPET_GITHUB_URL) · [Notion](SAFEPET_NOTION_URL) | [GitHub](MUSIC_LIB_GITHUB_URL) · [Notion](MUSIC_LIB_NOTION_URL) |

### 1. SafePet — 반려동물 알레르기 맞춤 쇼핑몰
- **스택**: Java 25, Spring Boot 4, Spring MVC, Spring Data JPA, Thymeleaf, Lombok, Validation, MySQL, Git/GitHub
- **담당 & 성과**: `member` 브랜치 기반 회원·반려동물 기능 및 `members`, `pets` ERD 설계
- <details>
  <summary><b>구현 상세 & 트러블슈팅 펼치기</b></summary>

  - `PasswordEncoder(BCrypt)` 비밀번호 암호화 및 `matches()` 검증, 비로그인/관리자(`ADMIN`) 접근 제어
  - 회원 탈퇴 시 외래키 충돌 방지를 위해 **반려동물 선삭제 후 회원 삭제** 순서로 `MemberService.deleteMember()` 구성, 관리자 강제 탈퇴 재사용 및 관리자 계정 탈퇴 차단
  - 회원정보 수정 후 `findByUsername()` 재조회 및 `HttpSession`(`loginUser`) 갱신으로 화면 불일치 해결
  - 반려동물 CRUD 및 알레르기 성분 다중 체크박스 선택, `@ManyToOne(LAZY)` 연관관계 매핑

</details>

### 2. 개인 음악 라이브러리 관리 시스템
- **스택**: Python, Django, HTML5, MySQL, MySQL Workbench, VS Code
- **담당 & 성과**: 음악 테이블 10개 컬럼 설계(기본키, 별점 기본값 0, 등록·수정일 등) 및 `home` · `list` · `create` · `read` · `update` 화면·CRUD 구현
- <details>
  <summary><b>구현 상세 펼치기</b></summary>

  - 삭제 확인 창 포함 CRUD 웹 기능 구현 및 개별 템플릿 구성으로 화면별 역할 분리

</details>
