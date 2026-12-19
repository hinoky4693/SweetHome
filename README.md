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

## 커뮤니티별 게시글 조회

1. [BoardController](https://github.com/hinoky4693/SweetHome/blob/main/spring_team_prj/src/main/java/com/sweetHome/ctl/BoardController.java#L38-L52)에서 선택한 커뮤니티의 게시글 수와 현재 페이지를 기준으로 조회 범위를 계산합니다.
2. [MyBatis 매퍼](https://github.com/hinoky4693/SweetHome/blob/main/spring_team_prj/src/main/resources/mapper/board-map.xml#L45-L56)에서 게시글에 작성자와 커뮤니티를 조인하고 선택한 커뮤니티의 글만 남깁니다.
3. Oracle의 `ROW_NUMBER()`로 게시글 번호가 큰 순서대로 순번을 부여한 뒤 요청한 구간을 조회합니다.

예를 들어 게시글 번호가 28, 16, 9로 떨어져 있어도 조회 순번은 1, 2, 3입니다. 페이지 범위는 이 순번을 기준으로 정합니다.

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

지도 기반 지역 추천, 회원가입 및 로그인, 마이페이지와 커뮤니티로 구성됩니다. 이 중 커뮤니티와 게시판, 관리자 기능을 담당했습니다.

## Project Notes

초기 Spring MVC 학습 프로젝트로, 이후 Spring Boot 기반 백엔드 개발을 위한 기초가 되었습니다. 실행에는 Oracle DB 및 외부 API 설정이 필요합니다.

[프로젝트 협업 규칙](docs/team-conventions.md)
