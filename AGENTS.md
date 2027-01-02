# AGENTS.md

모햄(moham) 앱의 백엔드 레포입니다. Java 21 + Spring Boot 4.2.1 + Gradle + MySQL 8.4 + Flyway를 쓰고, AWS에 배포합니다.

## 폴더 구조

```
src/main/java/com/mohamteam/server/
  domain/       기능별 코드. 기능 하나당 폴더 하나 (예: domain/auth/, domain/report/)
  global/       여러 기능에서 같이 쓰는 코드 (보안 설정, 예외 처리, 시간 계산 등)
src/main/resources/
  db/migration/ Flyway SQL 파일
```

- 기능 폴더 안은 Controller(주소) → Service(처리) → Repository(DB) 순서로 부른다.
- Controller는 짧게 유지한다. 요청을 받고 결과를 돌려주기만 한다.
- Entity를 응답으로 바로 내보내지 않고 DTO로 바꾼다.
- 한 기능에서만 쓰는 코드는 그 기능 폴더 안에 둔다. 두 곳 이상에서 쓰면 `global/`로 옮긴다.

## 실행과 확인

- 실행: `./gradlew bootRun` (로컬 MySQL이 켜져 있어야 한다)
- 확인: `localhost:8080/health`에서 `ok`가 나온다.
- 작업을 끝내기 전에 `./gradlew build`(빌드 + 테스트)를 통과시킨다.

## DB 규칙

- 표는 Flyway 파일로만 바꾼다. DB에서 직접 고치지 않는다.
- 파일 이름은 `V1__create_tables.sql` 형식이다(밑줄 두 개). 합친 파일은 고치지 않고 새 번호로 추가한다.
- 표와 칸 이름은 기기 DB(SQLite)와 똑같이 쓴다. 바꾸기 전에 기기 DB 담당자와 맞춘다.
- 기록 ID는 기기에서 만든 UUID를 그대로 쓴다.

## 시간 규칙

- 시각(DATETIME)은 UTC로 저장한다.
- 날짜(DATE)와 알림 시각(TIME)은 한국 시간 기준이다.
- 「오늘」은 한국 날짜(`Asia/Seoul`)로 먼저 정하고, 그 시작과 끝을 UTC로 바꿔 조회한다.
- 날짜를 다루는 코드는 한국 시간 자정과 오전 9시 앞뒤를 테스트한다.

## 보안과 개인정보

- 이 레포는 공개 레포다. 비밀번호, API 키, `.env`, `.pem`, `.p8`, `.p12`, 서버와 DB 주소를 커밋하지 않는다.
- 환경 변수는 `.env`에 두고 `.env.example`에 이름만 적는다.
- `/health`처럼 공개할 주소만 열고, 나머지는 로그인해야 쓸 수 있게 막는다.
- 계정 번호는 앱이 보낸 값이 아니라 로그인 토큰에서 꺼낸다.
- 이름과 이메일은 저장하지 않는다. 신고는 계정이나 기기 정보와 연결하지 않는다.
- 토큰, 금액, 신고 내용을 로그에 남기지 않는다.

## 개발 규칙

- Spring Boot는 버전마다 설정과 API가 바뀐다. 기억에 의존하지 말고 4.2 공식 문서를 확인한다.
- 라이브러리는 꼭 필요할 때만 추가하고, PR에 이유를 적는다.

## 깃 규칙

- [docs/git-convention.md](docs/git-convention.md)를 따른다.
- 브랜치: dev에서 `feat/이슈번호-기능`, `fix/이슈번호-내용`으로 만든다.
- 커밋 메시지: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`로 시작한다.
- PR은 dev로 올리고 [PR 템플릿](.github/pull_request_template.md)을 채운다. main, dev에 직접 push하지 않는다.