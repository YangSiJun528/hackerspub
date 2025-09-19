# Hackers' Pub 아키텍처 분석

이 프로젝트는 하나의 레포지토리 안에 프론트엔드와 백엔드 코드가 모두 포함된 **모노레포(Monorepo) 아키텍처**로 구성되어 있습니다.

### 핵심 실행 주체: `web/` 디렉토리

`deno.json`의 `tasks` 섹션을 보면, 핵심 명령어들이 모두 `web/` 디렉토리 내부의 명령어를 실행하도록 되어 있습니다.

```json
  "tasks": {
    // ...
    "dev": "cd web && deno task dev",
    "build": "cd web && deno task build",
    "start": "cd web && deno task start",
    // ...
  }
```

*   `deno task dev` 명령을 실행하면, 실제로는 `web` 디렉토리로 이동한 뒤 그곳의 `deno task dev`를 실행합니다.
*   이는 **`web/` 디렉토리에 있는 Fresh 프레임워크 기반의 애플리케이션이 메인 서버 역할을 한다는 것을 의미합니다.**

### 전체 아키텍처 요약

이 정보를 바탕으로 전체 아키텍처를 그려보면 다음과 같습니다.

1.  **메인 서버 (`web/`):**
    *   Fresh 프레임워크 기반의 웹 서버입니다.
    *   사용자에게 보여지는 UI(레거시 스택)를 렌더링하고 서빙합니다.
    *   API 요청을 처리하기 위해 `graphql/` 모듈을 호출합니다.

2.  **GraphQL API 서버 (`graphql/`):**
    *   Pothos와 Yoga 라이브러리를 사용하여 GraphQL API를 구축합니다.
    *   메인 서버(`web/`)로부터 요청을 받아 데이터베이스 작업을 처리하고 결과를 반환합니다.
    *   실제 데이터베이스 로직은 `models/` 모듈을 사용합니다.

3.  **데이터 모델 및 DB 로직 (`models/`):**
    *   Drizzle ORM을 사용하여 데이터베이스 스키마와 쿼리를 정의합니다.
    *   `graphql/` 서버나 다른 모듈에서 재사용되는 공통 데이터 로직을 담고 있습니다.

4.  **ActivityPub 연동 서버 (`federation/`):**
    *   Fedify 라이브러리를 사용하여 구현되어 있습니다.
    *   Mastodon과 같은 다른 연합 서버와 통신(포스트 수신, 사용자 정보 교환 등)하는 역할을 합니다.
    *   메인 서버(`web/`)의 일부로 통합되어 함께 실행될 가능성이 높습니다.

5.  **신규 프론트엔드 (`web-next/`):**
    *   SolidStart 기반의 차세대 프론트엔드 프로젝트입니다.
    *   현재는 개발 단계에 있으며, 개발 서버(`vite`)를 별도로 실행하여 `graphql/`의 API 서버와 통신하는 방식으로 개발이 진행될 것입니다.
    *   마이그레이션이 완료되면, `web/`을 대체하여 메인 애플리케이션의 역할을 맡게 될 것입니다.

### 다이어그램으로 표현

```
[User] <--> [Browser]
             |
             | (HTTP Request)
             v
+---------------------------------+
|   Main Server (web/ - Fresh)    |
| - Serves UI (Preact)            |
| - Handles Routes                |
|                                 |
|  +---------------------------+  |
|  | Federation (federation/)  |  | <--> [Other ActivityPub Servers]
|  | - Handles ActivityPub     |  | 
|  +---------------------------+  |
|                                 |
|  +---------------------------+  |
|  | GraphQL API (graphql/)    |  |
|  | - Resolves API queries    |  |
|  |                           |  |
|  |   +-------------------+   |  |
|  |   | Models (models/)  |   |  |
|  |   | - DB Logic        |   |  |
|  |   +-------------------+   |  |
|  |             |             |  |
|  +-------------|-------------+  |
|                v                |
|      [Database (Postgres)]      |
+---------------------------------+

[Developer] <--> [web-next/ Dev Server] --(API)---> [GraphQL API]
 (During migration)
```

요약하자면, **Fresh 기반의 `web/`이 현재의 메인 서버 역할을 하며, 내부에 GraphQL, Federation 등의 모듈을 포함하는 통합된 구조**입니다. `web-next/`는 미래에 이를 대체할 독립적인 프론트엔드 프로젝트로 개발되고 있습니다.


=====================

FE/BE가 한 프로세스에서 동작함.
