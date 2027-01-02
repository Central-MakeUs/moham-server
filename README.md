# moham-server
CMC 20기 moham의 백엔드 (Java + Spring Boot) 레포
- [깃 컨벤션](docs/git-convention.md)

## 실행 방법

준비: Java 21, MySQL 8.4

1. MySQL에 `moham` DB와 사용자를 만든다.
2. 프로젝트 맨 위 폴더에 `.env`를 만든다. (깃에 올리지 않기)

```
DB_URL=jdbc:mysql://localhost:3306/moham
DB_USERNAME=사용자이름
DB_PASSWORD=비밀번호
```

3. `./gradlew bootRun`으로 실행한다.
4. http://localhost:8080/health 에서 `ok`가 나오면 성공이다.
