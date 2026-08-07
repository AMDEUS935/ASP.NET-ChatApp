# ASP.NET ChatApp

PHP 폴링 기반의 1:1 채팅을 **ASP.NET Core + SignalR** 실시간 채팅으로 이식한 개인 프로젝트입니다.

클라이언트가 주기적으로 새 메시지를 조회하던 구조를 서버가 **즉시 Push** 하는 구조로 바꾸고, 데이터베이스를 **SQLite에서 MySQL**로 전환했습니다. 서버와 DB는 **Docker Compose**로 함께 실행합니다.

**기술 스택**: C# / .NET 9, ASP.NET Core, SignalR, EF Core 9, MySQL 8.0, Docker Compose

---

## 핵심 포인트

| 주제 | 해결하려는 문제 | 적용한 방식 |
|:---|:---|:---|
| **실시간 전송** | 새 메시지가 없어도 반복되는 조회 요청 | SignalR로 서버가 새 메시지를 Push |
| **메시지 유실 방지** | 상대방이 채팅 화면에 없으면 전송만으로는 메시지가 남지 않음 | DB에 **저장한 뒤 전송**하고, 화면 진입 시 이전 대화 조회 |
| **발신자 위조 방지** | 클라이언트가 보낸 발신자 정보는 조작될 수 있음 | 발신자를 요청값이 아닌 **서버의 로그인 정보**에서 확인 |
| **대화 접근 제한** | 다른 사람의 대화를 조회하거나 수신할 위험 | 그룹 이름과 조회 조건에 **로그인한 사용자를 항상 포함** |
| **1:1 그룹 식별** | A→B와 B→A가 서로 다른 방이 될 수 있음 | 두 이메일을 정렬해 **항상 같은 그룹 이름** 생성 |

---

## 작업 범위

- **직접 수행**: 기능 요구사항 정리 및 실시간 구조 전환, Docker 실행 중 DB 연결 문제 해결, 두 계정으로 채팅 테스트, MySQL Workbench에서 SQL로 저장 데이터 검증
- **AI(Claude) 활용**: ASP.NET Core + SignalR 이식 코드 작성, MySQL 전환, ERD 작성

---

## 주요 기능 및 화면

### 1. 인증 및 프로필

|          회원가입          |          로그인          |
| :------------------------: | :----------------------: |
| ![SignUp](docs/SignUp.PNG) | ![Login](docs/Login.PNG) |

- **회원가입/로그인**: ASP.NET Core Identity 기반의 쿠키 인증
- **입력값 검증**: 회원가입 시 이름, 이메일, 비밀번호 검증
- **프로필 이미지**: 확장자와 크기(2MB)를 검사하고, 삭제 시 기본 이미지로 복귀

### 2. 유저 목록과 1:1 채팅

|         유저 목록          |          1:1 채팅          |
| :------------------------: | :------------------------: |
| ![UserList](docs/User.PNG) | ![Chatting](docs/Chat.PNG) |

- **유저 목록/검색**: 사용자 목록 조회, 이름과 이메일로 검색
- **접속 상태 표시**: SignalR 연결/해제 시 접속 정보를 DB에 기록하고, **유저 목록을 조회할 때** 온라인/오프라인으로 표시
- **실시간 1:1 채팅**: 두 사용자의 이메일을 정렬해 같은 그룹 이름을 만들고, 채팅 화면에 들어온 연결을 **1:1 그룹**에 추가해 메시지를 전송
- **메시지 저장과 히스토리**: 메시지를 DB에 저장하고, 채팅 화면에 들어올 때 이전 대화를 조회

---

## Polling에서 SignalR로 전환한 이유

| | 기존 (PHP + JS Polling) | 이식 후 (ASP.NET Core + SignalR) |
|:---|:---|:---|
| **메시지 수신** | 클라이언트가 주기적으로 서버에 조회 | 서버가 새 메시지를 즉시 Push |
| **반복 요청** | 새 메시지가 없어도 계속 발생 | 새 메시지 확인을 위한 주기적 요청이 없음 |
| **표시 시점** | 다음 조회 주기까지 늦어질 수 있음 | 메시지 저장 후 바로 전송 |

---

## 메시지 처리 흐름

**사용자 A(Sender)** 가 **사용자 B(Receiver)** 에게 메시지를 보낼 때의 처리 과정입니다.

```mermaid
flowchart TD
    classDef actor fill:#f9f,stroke:#333,stroke-width:2px;
    classDef server fill:#ececff,stroke:#9370db,stroke-width:2px;
    classDef db fill:#fff5ad,stroke:#d4aa00,stroke-width:2px;

    UserA([Sender]) -->|1. SendDm| Hub

    subgraph Web_Container [Web Container]
        Hub[ChatHub]
        Push[1:1 그룹에 전송]
        HistAPI[History API]
    end

    subgraph DB_Container [DB Container]
        Save[(MySQL Server)]
    end

    Hub -->|2. 메시지 저장| Save
    Hub -->|3. 저장 완료 후| Push
    Push -->|그룹에 참여 중인 연결| UserA
    Push -->|그룹에 참여 중인 연결| UserB([Receiver])
    UserB -->|채팅 화면 진입 시| HistAPI
    HistAPI -.->|기록 조회| Save

    class UserA,UserB actor;
    class Hub,Push,HistAPI server;
    class Save db;
```

메시지를 먼저 저장한 뒤 전송하므로, 상대방이 채팅 화면에 없어도 다음에 들어올 때 이전 대화로 확인할 수 있습니다.

---

## 데이터베이스

### 테이블 구조

사용자, 메시지, 접속 정보를 나누어 저장합니다.

![ERD](docs/ERD.png)

- `AspNetUsers`와 `ChattingMsg`는 1:N 관계(보낸 사람, 받는 사람)
- 관계선은 논리적 관계이며, `ChattingMsg`와 `UserConnections`에는 아직 DB 외래키 제약이 없습니다

---

## 동작 검증

### 1. 실시간 송수신

두 계정으로 각각 로그인해 메시지를 주고받으며, 양쪽 화면에 메시지가 표시되는 것을 확인했습니다. (위의 1:1 채팅 화면)

### 2. 저장 데이터

채팅으로 보낸 메시지가 DB에 저장되었는지 MySQL Workbench에서 SQL로 확인했습니다. 메시지와 사용자 테이블을 `JOIN`해 특정 사용자가 보낸 메시지 **12건**을 최신순으로 조회했습니다.

```sql
-- 보낸 사람의 UserName(이메일)과 채팅 내용을 함께 조회하는 JOIN 쿼리
SELECT u.UserName, m.MessageText, m.Timestamp
FROM ChattingMsg m
JOIN AspNetUsers u ON m.SenderId = u.Id
WHERE u.UserName = 'test@gmail.com'
ORDER BY m.Timestamp DESC;
```

![Scenario](docs/DB_TestScenario.PNG)

---

## 개선 과제

**데이터베이스**
- **인덱스**: 대화 내역 조회를 위한 인덱스 추가
- **외래키 제약**: 메시지와 접속 정보 테이블에 사용자 외래키 적용

**실시간 통신**
- **접속 상태 실시간 전송**: 현재는 목록 조회 시에만 반영되므로, 상태 변경을 서버에서 Push하도록 개선
- **접속 정보 정리**: 서버 비정상 종료 시 남는 접속 정보를 정리

**입력 검증**
- **메시지 검증**: 메시지 길이 제한 등 서버 측 검증 추가
- **Rate Limiting**: 과도한 요청이나 스팸 채팅을 막기 위한 전송 제한

---

## 기술 스택 상세

| 구분 | 기술 | 용도 |
|:---|:---|:---|
| **서버** | C# / .NET 9 | 서버 개발 |
| | ASP.NET Core Minimal API | 유저 목록, 채팅 히스토리, 프로필 이미지 API |
| | ASP.NET Core Identity (Razor Pages) | 회원가입, 로그인 |
| | SignalR | 실시간 메시지 전송, 1:1 그룹 관리 |
| **데이터** | Entity Framework Core 9 | 데이터 모델 정의, 마이그레이션, 조회 및 저장 |
| | MySQL 8.0 | 사용자, 메시지, 접속 정보 저장 |
| **도구** | Docker Compose | 서버와 DB 컨테이너 실행 |
| | MySQL Workbench | 저장 데이터 조회 및 확인 |
| | Visual Studio 2022, Git / GitHub | 개발 환경, 버전 관리 |

---

## 실행 방법

Docker가 설치되어 있으면 서버와 DB를 함께 실행할 수 있습니다.

1. Docker 설치 및 실행
2. 프로젝트 루트의 `.env.example` 파일을 복사해 `.env` 파일 생성
3. `.env` 파일에서 원하는 DB 비밀번호 설정
4. 프로젝트 루트에서 아래 명령어 실행

```bash
docker-compose up --build
```

| 구분 | 주소 |
|:---|:---|
| **Web Client** | `http://localhost:5000` |
| **MySQL DB** | `localhost:3306` |
