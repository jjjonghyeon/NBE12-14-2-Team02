# MOIM · 모임 일정 · 투표 · 정산 관리 서비스

> 프로그래머스 데브코스 백엔드 2차 프로젝트 · 2026.09 (약 4주) · 백엔드 5인
> 원본 저장소: [prgrms-be-devcourse/NBE12-14-2-Team02](https://github.com/prgrms-be-devcourse/NBE12-14-2-Team02)
> 이 프로젝트는 3차에서 Kotlin으로 옮기며 고도화했습니다. 3차 저장소: [NBE12-14-3-Team02](https://github.com/jjjonghyeon/NBE12-14-3-Team02)
> 이 저장소는 제가 맡은 부분을 정리하려고 포크한 저장소입니다. 코드는 원본과 같습니다.

모임장이 모임을 만들고 초대 코드로 멤버를 모으면, 멤버들은 일정 투표로 날짜를 정하고 콘텐츠 투표(3 · 2 · 1점 집계)로 후보 중 하나를 고릅니다. 지출을 등록하면 멤버별 분담 금액을 계산해 정산합니다. 투표는 마감 시각이 지나면 스케줄러가 자동으로 닫고, 마감과 정산 확정은 알림으로 알려 줍니다.

<br>

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| Backend | Java, Spring Boot, Spring Data JPA, MySQL |
| Frontend | Next.js |
| 배포 | Railway (Backend), Vercel (Frontend) |

<br>

## 내가 맡은 일

- **콘텐츠 투표 API**: 후보 등록, 투표 생성 · 응답 · 마감, 3 · 2 · 1점 집계
- **마감 스케줄러**: 30초마다 마감 시각이 지난 투표를 자동으로 닫음
- **알림**: 알림 조회 · 읽음 API
- **화면**: 콘텐츠 투표 화면(Next.js), 투표 중에는 결과 조회를 막고 표가 없으면 결과 보기를 숨김
- **규칙**: 후보 수정 · 삭제는 등록한 사람만, 표가 하나도 없을 때만 허용. 같은 투표 안에서 후보 이름 중복 금지

관련 코드: [`ContentPollService`](backend/src/main/java/com/prgms/backend/domain/content/service/ContentPollService.java) · [`ContentVoteService`](backend/src/main/java/com/prgms/backend/domain/content/service/ContentVoteService.java) · [`ContentPollCloseScheduler`](backend/src/main/java/com/prgms/backend/domain/content/service/ContentPollCloseScheduler.java) · [`NotificationService`](backend/src/main/java/com/prgms/backend/domain/notification/service/NotificationService.java)

<br>

## 해결한 문제

### 모임원 목록 조회의 N+1

콘텐츠 투표에서 모임원 목록을 가져올 때, 모임원 행만 먼저 조회하고 닉네임이 필요한 순간 모임원마다 사용자를 따로 조회하고 있었습니다. 모임원 조회에 `@EntityGraph(attributePaths = "user")`를 붙여 사용자까지 한 번에 가져오게 바꿨습니다.

관련 코드: [`MeetingMemberRepository`](backend/src/main/java/com/prgms/backend/domain/meeting/repository/MeetingMemberRepository.java)

<br>

## 회고에서 남긴 문제와 3차에서의 수정

알림 저장이 투표 마감과 같은 트랜잭션에 있어서, 알림이 실패하면 마감까지 롤백되는 구조였습니다. 2차 회고에 정리해 두고, 3차에서 투표별 트랜잭션과 커밋 후 알림으로 나눠 고쳤습니다. 자세한 내용은 [3차 저장소](https://github.com/jjjonghyeon/NBE12-14-3-Team02)에 있습니다.

<br>

## 실행

원본 저장소의 실행 방법은 [ORIGINAL_README.md](ORIGINAL_README.md)에 그대로 두었습니다.
