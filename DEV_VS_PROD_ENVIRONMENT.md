# Dev Container 환경과 배포 환경 비교 분석

이 문서는 Dev Container를 사용한 개발 환경의 구성 및 실행 흐름을 분석하고, 실제 서비스가 운영되는 배포(Production) 환경과의 차이점을 설명합니다.

### **1. Dev Container 실행 흐름 분석**

Dev Container를 사용하면 다음과 같은 순서로 환경이 구성되고 애플리케이션이 실행됩니다.

**1단계: Docker Compose 실행**
*   사용자가 VS Code에서 "Dev Container에서 다시 열기"를 실행하면, `.devcontainer/devcontainer.json` 파일이 `docker-compose.yml`을 읽어들입니다.
*   Docker Compose는 `app`과 `db` 두 개의 서비스(컨테이너)를 정의에 따라 생성하고 실행합니다.

**2단계: `db` 서비스 생성**
*   `image: postgres:17` 설정에 따라 공식 PostgreSQL 17 이미지를 다운로드하여 컨테이너를 실행합니다.
*   `environment` 설정에 따라 `hackerspub`라는 데이터베이스를 생성하고, 사용자(postgres)와 비밀번호(password)를 설정합니다.

**3단계: `app` 서비스 생성 및 빌드**
*   `build` 설정에 따라 `Dockerfile.dev` 파일을 사용하여 `app` 서비스의 도커 이미지를 빌드합니다.
    *   `Dockerfile.dev`는 `denoland/deno` 이미지를 기반으로 `nodejs` 등 개발에 필요한 추가 도구들을 설치합니다.
*   **핵심:** `volumes: - .:/app` 설정이 현재 프로젝트의 모든 파일을 컨테이너 내부의 `/app` 디렉토리로 **마운트(연결)**합니다.
    *   이는 개발자가 로컬에서 코드를 수정하면, 별도의 빌드나 복사 과정 없이 즉시 컨테이너 내부에 변경사항이 반영된다는 의미입니다. 개발 생산성을 위한 핵심 설정입니다.

**4단계: `app` 서비스 명령어 실행**
*   `app` 서비스의 이미지가 준비되면, `command: deno task dev` 설정에 따라 컨테이너 안에서 `deno task dev` 명령어가 실행됩니다.
*   이 명령어가 바로 이전에 분석했던 메인 애플리케이션 서버를 실행하는 주체입니다. 서버는 8000번 포트에서 실행 대기 상태가 됩니다.

**5단계: 컨테이너 생성 후 작업**
*   서버가 실행된 후, `.devcontainer/devcontainer.json`에 정의된 `postCreateCommand: "deno install && deno task migrate"`가 실행됩니다.
*   `app` 컨테이너 안에서 `deno install`과 `deno task migrate`가 차례로 실행되어, `db` 컨테이너에 준비된 데이터베이스에 필요한 스키마를 적용합니다.

**최종 상태**
모든 과정이 끝나면, 개발자는 `http://localhost:8000`으로 접속하여 실행 중인 애플리케이션을 확인할 수 있습니다. 코드를 수정하면 `deno task dev`의 Hot Reload 기능 덕분에 변경사항이 자동으로 반영됩니다.

---

### **2. Dev Container와 실제 배포 환경의 차이**

**결론부터 말하면, Dev Container 환경은 실제 배포(Production) 환경에서 절대 사용하지 않습니다.** 두 환경은 목적 자체가 다릅니다.

| 구분 | **개발 환경 (Dev Container)** | **배포 환경 (Production)** |
| :--- | :--- | :--- |
| **목적** | 개발 생산성, 편의성, 통일된 개발 환경 | 안정성, 성능, 보안, 작은 용량 |
| **Dockerfile** | `Dockerfile.dev` | `Dockerfile` |
| **코드 관리** | 소스 코드를 **볼륨으로 마운트** (`- .:/app`) | 소스 코드를 이미지 안으로 **복사** (`COPY . /app`) |
| **실행 명령어** | `deno task dev` (Hot Reload 등 개발 기능 포함) | `deno task start` (최적화된 실행 명령어) |
| **포함된 도구** | `git` 등 개발에만 필요한 도구 다수 포함 | 실행에 필요한 최소한의 도구만 포함 |
| **이미지 크기** | 상대적으로 큼 | 최대한 작게 최적화 (Multi-stage 빌드 사용) |

이 프로젝트는 이러한 원칙을 매우 잘 따르고 있습니다.

*   **`Dockerfile.dev`**는 개발에 필요한 모든 것을 갖추고 소스 코드를 마운트하여 개발 속도를 높이는 데 집중합니다.
*   **`Dockerfile`**은 실제 배포될 이미지를 만들기 위한 파일입니다. 코드를 이미지에 직접 복사하고, 빌드 과정(`deno task build`)을 포함하며, 최종적으로 최적화된 `deno task start` 명령어로 서버를 실행합니다. 이렇게 만들어진 이미지는 소스 코드 없이 독립적으로 실행될 수 있습니다.

이처럼 Dev Container는 모든 개발자가 동일하고 편리한 환경에서 빠르게 개발할 수 있도록 돕는 도구이며, 실제 서비스가 운영되는 배포 환경은 성능과 안정성을 위해 별도로 최적화하여 구성하는 것이 일반적입니다.
