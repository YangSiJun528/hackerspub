# Dev Container와 Docker를 활용한 BE/FE 개발 및 배포 환경 구축 가이드

이 문서는 최신 웹 애플리케이션에서 흔히 사용되는 분리된 백엔드(BE)와 프론트엔드(FE) 아키텍처를 위해, Docker와 Dev Container를 사용하여 어떻게 효율적인 개발 환경과 안정적인 배포 환경을 구축할 수 있는지 설명합니다.

## 1. 서론: 왜 '개발 환경의 코드화'가 필요한가?

전통적인 로컬 개발 환경 설정은 많은 문제점을 가집니다.

*   **설치의 어려움:** 개발자마다 각자의 컴퓨터에 특정 버전의 Java, Node.js, 데이터베이스 등을 설치하고 환경 변수를 설정해야 합니다.
*   **비일관성:** 개발자마다 사용하는 OS나 도구 버전이 달라 "제 컴퓨터에서는 되는데..."라는 문제가 빈번하게 발생합니다.
*   **개발 경험의 파편화:** 팀원마다 다른 IDE 설정, 확장 프로그램을 사용하여 코드 스타일이 달라지거나 특정 기능(예: 디버깅)을 제대로 사용하지 못하는 경우가 생깁니다.

이 가이드에서 소개할 접근 방식은 **실행 환경뿐만 아니라 '개발 경험' 자체를 코드화**함으로써 이러한 문제들을 해결합니다.

## 2. 핵심 도구와 개념: 목적에 따른 역할 이해

성공적인 환경 구축을 위해 각 도구의 명확한 역할을 이해하는 것이 중요합니다.

### 2.1. Docker: 격리된 '실행 환경'의 기반
*   **목적:** 애플리케이션과 그 의존성을 **이미지(Image)**라는 패키지로 만들어, 어디서든 동일하게 실행될 수 있는 **격리된 컨테이너(Container)**를 제공하는 것입니다.
*   **역할:** `Dockerfile`을 통해 OS, 런타임, 라이브러리 등을 설치하여 애플리케이션이 동작할 수 있는 최소한의 '실행 환경'을 정의합니다.

### 2.2. Docker Compose: 다중 컨테이너 오케스트레이션
*   **목적:** 여러 개의 컨테이너(예: 백엔드, 프론트엔드, 데이터베이스)로 구성된 애플리케이션을 **하나의 단위로 쉽게 관리하고 실행**하는 것입니다.
*   **역할:** `docker-compose.yml` 파일을 통해 각 서비스가 어떤 이미지를 사용하고, 어떻게 네트워킹하며, 어떤 포트를 열고, 어떤 볼륨을 사용할지 등을 정의합니다. `docker-compose up` 명령어 하나로 전체 애플리케이션 스택을 실행시킵니다.

### 2.3. Dev Container: 통합된 '개발 경험'의 완성
*   **목적:** `docker-compose`로 구성된 실행 환경 위에, **IDE를 완벽하게 통합하여 최상의 '개발 경험'을 제공**하는 것입니다.
*   **역할:** `devcontainer.json` 파일을 통해 IDE가 컨테이너에 직접 연결되도록 합니다. 이를 통해 컨테이너 내부를 기준으로 한 완벽한 자동완성/디버깅, 터미널 자동 접속, 팀 전체의 IDE 확장 프로그램 및 설정 통일 등을 자동화합니다.

| 기능 | `docker-compose up` 단독 사용 | Dev Container (IDE 통합) |
| :--- | :--- | :--- |
| **핵심 목적** | 다중 컨테이너 **실행 및 네트워킹** | 실행 환경 위에서 **IDE 경험 통합** |
| **IDE 통합** | **없음** (IDE는 컨테이너를 인식 못 함) | **완벽한 통합** (IDE가 컨테이너 안에서 동작) |
| **개발자 경험** | "컨테이너를 띄우고, 그 안에 접속해서 작업" | "프로젝트를 여니, 바로 완벽한 개발 환경" |

`docker-compose`가 **엔진**이라면, Dev Container는 그 엔진을 기반으로 IDE 통합, 자동화 등 모든 편의기능을 갖춘 **완성차**입니다.

## 3. 구축 예시: BE/FE 개발 환경

위 개념들을 바탕으로 실제 개발 환경을 구축하는 예시입니다.

### 3.1. `docker-compose.yml` 예시
```yaml
version: "3.8"
services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile.dev
    command: ./mvnw spring-boot:run
    volumes: ["./backend:/app"]
    ports: ["8080:8080"]
    depends_on: [db]
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.dev
    command: npm run dev
    volumes: ["./frontend:/app"]
    ports: ["3000:3000"]
    depends_on: [backend]
  db:
    image: postgres:17
    environment: { POSTGRES_DB: mydatabase }
```

### 3.2. 핫 리로드 설정
*   **백엔드:** `spring-boot-devtools` 의존성을 추가하여 **"빠른 재시작(Fast Restart)"**을 활성화합니다.
*   **프론트엔드:** Vite/Webpack 개발 서버의 **핫 모듈 교체(HMR)** 기능을 사용합니다.

### 3.3. `.devcontainer/json` 예시
```json
{
  "name": "My Project Dev Environment",
  "dockerComposeFile": "../docker-compose.yml",
  "service": "backend",
  "workspaceFolder": "/app",
  "customizations": {
    "vscode": {
      "extensions": ["vscjava.vscode-java-pack", "esbenp.prettier-vscode"]
    }
  }
}
```

## 4. Dockerfile 작성 예시: Dev vs. Prod

`Dockerfile`은 목적에 따라 완전히 다르게 작성해야 합니다. 개발용은 **유연성과 개발 속도**에, 배포용은 **효율성과 보안, 작은 용량**에 초점을 맞춥니다.

#### 백엔드 (Spring Boot) 예시

**`backend/Dockerfile.dev` (개발용)**

*   **목적:** 소스 코드를 실시간으로 컨테이너에 반영하고, 핫 리로드를 지원하는 개발 환경 제공.
*   **특징:** 빌드 도구(Maven)와 런타임(JDK)이 모두 포함된 이미지를 사용. 의존성을 미리 받아두어 시작 속도를 높임.

```dockerfile
# JDK와 Maven이 모두 포함된 이미지를 사용하여 유연성을 확보
FROM maven:3.8-openjdk-17

WORKDIR /app

# (최적화) pom.xml을 먼저 복사하여 의존성 레이어를 캐시
COPY pom.xml .
RUN mvn dependency:go-offline

# 소스 코드를 복사 (docker-compose의 volume 마운트에 의해 덮어쓰여짐)
COPY src ./src

CMD ["./mvnw", "spring-boot:run"]
```

**`backend/Dockerfile` (배포용)**

*   **목적:** 빌드된 실행 파일(`.jar`)만 포함하는 작고 안전한 최종 이미지 생성.
*   **특징:** Multi-stage 빌드를 사용하여 빌드 환경과 실행 환경을 분리.

```dockerfile
# --- 1. 빌드 스테이지 ---
FROM maven:3.8-openjdk-17 AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn package -DskipTests

# --- 2. 최종 스테이지 ---
FROM openjdk:17-slim
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

#### 프론트엔드 (React/Node.js) 예시

**`frontend/Dockerfile.dev` (개발용)**

*   **목적:** HMR(핫 모듈 교체)을 지원하는 개발 서버 실행 환경 제공.
*   **특징:** `npm install`을 통해 `node_modules`를 컨테이너 내부에 유지하여 호스트 OS 오염 방지.

```dockerfile
FROM node:18
WORKDIR /app

# (최적화) package.json을 먼저 복사하여 의존성 레이어를 캐시
COPY package*.json ./
RUN npm install

COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]
```

**`frontend/Dockerfile` (배포용)**

*   **목적:** 빌드된 정적 파일(HTML, CSS, JS)을 서빙하는 가벼운 웹 서버 이미지 생성.
*   **특징:** Multi-stage 빌드를 사용하여 최종 이미지에는 Node.js나 `node_modules` 없이 오직 정적 파일과 Nginx 웹 서버만 포함.

```dockerfile
# --- 1. 빌드 스테이지 ---
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# --- 2. 최종 스테이지 ---
FROM nginx:stable-alpine
COPY --from=builder /app/build /usr/share/nginx/html
# COPY nginx.conf /etc/nginx/conf.d/default.conf # (선택적) Nginx 커스텀 설정
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## 5. 배포 환경: 개발 환경과의 분리

**개발 환경은 실제 배포(Production) 환경에서 절대 사용하지 않습니다.** 위 예시처럼, `Dockerfile.dev` 대신 Multi-stage 빌드를 사용한 프로덕션용 `Dockerfile`로 작고 안전한 이미지를 만들어 배포해야 합니다.

## 6. 심화: 다른 도구와의 비교 (Dev Container vs. Nix)

'재현 가능한 환경'을 목표로 하는 또 다른 강력한 도구인 Nix와는 철학과 접근 방식이 다릅니다.

| 구분 | **Nix** | **Dev Container** |
| :--- | :--- | :--- |
| **관리 범위** | **OS 전체.** 시스템 라이브러리부터 애플리케이션까지. | **프로젝트 단위.** 격리된 컨테이너 환경. |
| **핵심 철학** | **순수 함수형, 극단적 재현성.** | **실용성, 생태계 활용, IDE 통합.** |
| **격리 수준** | **패키지 수준.** (의존성 지옥 원천 차단) | **OS 수준.** (컨테이너를 통한 격리) |
| **학습 곡선** | **높음.** (Nix 언어 학습 필요) | **낮음.** (Docker 기본 지식으로 시작 가능) |

*   **Nix:** 시스템 레벨까지 완벽한 재현성이 필요하고 네이티브 의존성이 복잡한 경우에 강력합니다.
*   **Dev Container:** IDE와 통합된 최상의 개발 경험과 빠른 팀 온보딩이 우선순위인 일반적인 웹 개발에 매우 효율적입니다.

## 7. 결론: 이상적인 워크플로우

이 접근 방식을 통해 개발자는 Dev Container로 생산성을 극대화하고, CI/CD 파이프라인은 프로덕션용 Dockerfile로 안정적인 배포를 수행하는 이상적인 워크플로우를 구축할 수 있습니다. 개발과 배포 환경을 명확히 분리하고 각 목적에 맞게 최적화함으로써, 개발팀의 생산성과 서비스의 안정성을 모두 높일 수 있습니다.
