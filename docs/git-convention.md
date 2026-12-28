# 깃 컨벤션

## 브랜치
- main: 배포용
- dev: 작업을 합치는 곳
- feat/이슈번호-기능 (예: feat/12-login)
- fix/이슈번호-내용

## 합치는 순서
1. dev에서 feat 또는 fix 브랜치를 만든다
2. 작업이 끝나면 dev로 PR을 올린다
3. 배포할 때 dev에서 main으로 PR을 올린다

## 커밋 메시지
- feat: 새 기능
- fix: 버그 수정
- refactor: 동작은 그대로, 코드만 정리
- docs: 문서
- chore: 설정, 기타

예: feat: 로그인 추가

## PR
- dev로 올리고 1명 승인 후 머지
- main, dev에 직접 push 금지
- 머지한 브랜치는 삭제

## 주의
- 비밀번호, API 키는 커밋 금지

## Flyway
- 파일 이름: V1__create_user.sql (밑줄 두 개)
- 머지된 파일은 수정하지 않고 새 번호로 추가
- PR 전에 번호가 겹치는지 확인
