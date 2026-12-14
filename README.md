# SweetHome | 지역 추천 및 커뮤니티

서울에서 독립 생활을 준비하는 사용자를 위한 지역 추천 웹 서비스입니다. 지도 기반 지역 추천과 커뮤니티를 함께 제공하는 3인 교육 팀 프로젝트입니다.

| 구분 | 내용 |
| --- | --- |
| 설계 | 2024.07.08 ~ 07.14 |
| 개발 | 2024.07.15 ~ 07.22 |
| 기술 | Java 8 기준, Spring MVC 4, MyBatis, Oracle, Maven |
| 개인 담당 | 커뮤니티, 게시판, 관리자 페이지 |

## My Contributions

- 게시판별 게시글 조회, 작성, 수정, 삭제
- 게시글 검색 및 페이징
- 댓글 조회 및 삭제
- 관리자 페이지의 게시글 조회 및 삭제 기능

## Architecture

```mermaid
flowchart LR
    U[Web Client] --> C[Spring MVC Controller]
    C --> S[Service]
    S --> M[MyBatis Mapper]
    M --> D[(Oracle)]
```

## Code Guide

- [BoardController](spring_team_prj/src/main/java/com/sweetHome/ctl/BoardController.java)
- [BoardServiceImpl](spring_team_prj/src/main/java/com/sweetHome/svc/BoardServiceImpl.java)
- [PagingUtil](spring_team_prj/src/main/java/com/sweetHome/common/PagingUtil.java)
- [AdminController](spring_team_prj/src/main/java/com/sweetHome/ctl/AdminController.java)

## Team Features

지도 기반 지역 추천, 회원가입 및 로그인, 마이페이지와 커뮤니티로 구성됩니다. 지도와 인증 기능은 팀 전체 구현이며 개인 단독 기여로 표기하지 않습니다.

## Project Notes

초기 Spring MVC 학습 프로젝트로, 이후 Spring Boot 기반 백엔드 개발을 위한 기초가 되었습니다. 실행에는 Oracle DB 및 외부 API 설정이 필요합니다.

<details>
<summary>기존 프로젝트 협업 규칙</summary>

### Git컨벤션
제목과 본문을 빈 행으로 구분한다. -> git bash기준 (git commit -m “제목” -m “본문내용”)
제목의 첫 글자는 대문자로 작성한다.
제목 끝에는 마침표를 넣지 않는다.
제목은 명령문으로 사용하며 과거형을 사용하지 않는다.
어떻게 보다는 무엇과 왜를 설명한다.

Feat	새로운 기능에 대한 커밋
Fix	버그 수정에 대한 커밋
Build	빌드 관련 파일 수정 / 모듈 설치 또는 삭제에 대한 커밋
Chore	그 외 자잘한 수정에 대한 커밋
Ci	ci 관련 설정 수정에 대한 커밋
Docs	문서 수정에 대한 커밋
Style	코드 스타일 혹은 포맷 등에 관한 커밋
Refactor	코드 리팩토링에 대한 커밋
Test	테스트 코드 수정에 대한 커밋
Perf	성능 개선에 대한 커밋

내용은 한글로 작성할것.
ex)_ 행동 : 제목 (내용) -> 괄호안 내용은 내용 파트에 작성 <- 제목파트에 작성하지말것

Fix : 로그인 에러 수정 (수정내용)
Refactor : OO페이지 성능 최적화 (최적화에 대한 내용 자세하게)
Feat : 로그인 기능 추가 (상세내용)

최고 주의사항 : 퇴근커밋 절대금지. 몰아서 커밋하지말고 한가지 작업이 끝나면 반드시 커밋할것.
이유 : 나중에 특정 상태로 되돌리거나 변경사항 확인하는데 작업분류가 명확하지 않으면 보기 힘들기 때문입니다.

### 브랜치 명명 규칙
main : 배포 가능한 상태의 코드가 있는 브랜치.
develop: 개발 중인 코드가 있는 브랜치.
feature/: 새로운 기능을 개발할 때 사용.
hotfix/: 배포된 코드에서 발생한 긴급한 버그를 수정할 때 사용.
bugfix/: 개발 중인 코드에서 발견된 버그를 수정할 때 사용.

브랜치명은 소문자와 하이픈(-)을 사용하여 단어를 구분한다.
브랜치의 목적과 내용을 명확하게 알 수 있도록 한다.
브랜치명은 영어로 작성하는 것을 권장합니다.
브랜치명은 가능한 한 짧고 명확하게 작성합니다.
브랜치명에 특수문자(공백, 언더바, 콜론 등)는 사용하지 않습니다.

예시 : 
feature/user-login (유저 로그인 기능 추가)
hotfix/profile-update (프로필 업데이트 기능 긴급 버그 수정)
bugfix/board-redesign (게시글 디자인 버그 수정)


</details>
