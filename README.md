# Web Board

Spring Boot와 React를 활용하여 게시판 서비스의 백엔드와 프론트엔드 연동을 학습한 프로젝트입니다. 현재 운영 중인 서비스가 아닌 과거 개인 웹 개발 실습 기록입니다.

## 기술 구성

| 구분 | 기술 |
| --- | --- |
| Backend | Java 17, Spring Boot 3.2, Spring Security, Spring Data JPA, Gradle |
| Frontend | React 18, TypeScript, Axios, React Router |
| Database | MySQL |
| Authentication | JWT (JJWT) |

## 폴더

- `board-back/`: Spring Boot API 및 데이터 접근 로직
- `board-front/`: React UI 및 API 연동

## 로컬 실행 참고

Java 17, Node.js/npm, MySQL이 필요합니다. 먼저 로컬 MySQL 데이터베이스를 마련하고 애플리케이션에 맞는 테이블을 준비합니다. 이 저장소의 설정 파일을 확인한 뒤 본인 환경에 맞는 주소와 파일 저장 경로를 설정하세요.

백엔드 실행 전 다음 환경변수를 본인 환경에 맞게 지정합니다. 실제 값은 GitHub에 커밋하지 않습니다.

| 변수 | 의미 |
| --- | --- |
| `DB_URL` | JDBC MySQL 연결 주소 |
| `DB_USER` | DB 사용자 |
| `DB_PASSWORD` | DB 비밀번호 |
| `JWT_SECRET` | 개인 환경에 맞는 무작위 비밀키 (HS256, UTF-8 기준 32바이트 이상) |

백엔드:

```bash
cd board-back
./gradlew bootRun
```

Windows PowerShell에서는 `./gradlew.bat bootRun`을 사용할 수 있습니다.

별도 터미널에서 프론트엔드:

```bash
cd board-front
npm ci
npm start
```

## 참고

- 과거 실습 당시의 코드와 의존성 버전을 보존하고 있으며, 전체 실행 및 최신 환경 호환성은 별도 확인이 필요합니다.
- 데이터베이스와 JWT 관련 비밀값은 환경변수로 분리했습니다. 이전에 공개된 값은 다시 사용하지 않는 것을 권장합니다.
- 저장소 이름은 초기 학습 당시의 이름을 유지하지만, 현재 백엔드는 Node.js가 아니라 Spring Boot입니다.
