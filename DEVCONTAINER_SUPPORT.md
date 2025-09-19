# Dev Container 지원 도구 및 플랫폼

Dev Container는 VS Code 전용 기능으로 시작했지만, 현재는 **오픈 스펙(Open Standard)으로 발전하여 다른 도구에서도 지원이 확대되고 있습니다.**

### **Dev Container 명세 (Development Container Specification)**

초기에 VS Code의 "Remote - Containers" 확장 프로그램을 위해 만들어졌던 이 기능의 핵심(`devcontainer.json` 파일 형식 등)은 이제 **"Development Container Specification"** 이라는 개방형 표준으로 자리 잡았습니다.

이 표준의 목표는 특정 도구에 종속되지 않고, 컨테이너 기반의 개발 환경을 코드로 정의하는 일관된 방법을 제공하는 것입니다. 따라서 어떤 IDE나 도구든 이 명세를 구현하면 `devcontainer.json` 파일을 읽어 동일한 개발 환경을 구성할 수 있습니다.

### **지원하는 주요 도구 및 플랫폼**

VS Code 외에도 다음과 같은 주요 도구와 플랫폼들이 Dev Container를 지원합니다.

1.  **GitHub Codespaces:**
    *   가장 대표적인 예시입니다. GitHub Codespaces는 클라우드 개발 환경을 구성하는 핵심 설정 파일로 `devcontainer.json`을 사용합니다. 사실상 Dev Container의 표준 구현 중 하나입니다.

2.  **JetBrains IDEs (IntelliJ, PyCharm, WebStorm 등):**
    *   JetBrains는 최신 버전부터 Dev Container를 공식적으로 지원합니다. 이제 IntelliJ나 PyCharm 사용자도 VS Code 사용자와 동일한 `devcontainer.json` 파일을 사용하여 일관된 개발 환경을 구축할 수 있습니다.

3.  **Dev Container CLI:**
    *   IDE에 의존하지 않고, 커맨드 라인에서 직접 Dev Container를 빌드하고 실행할 수 있는 공식 명령줄 도구(`devcontainer`)도 제공됩니다. CI/CD 파이프라인에서 개발 환경과 동일한 환경을 테스트용으로 구성할 때 유용하게 사용할 수 있습니다.

4.  **Gitpod:**
    *   GitHub Codespaces와 유사한 클라우드 기반 개발 환경 서비스인 Gitpod 역시 `devcontainer.json` 파일을 지원하여 기존 설정을 재사용할 수 있도록 합니다.

### **결론**

비록 VS Code에서 가장 먼저 시작되어 가장 성숙한 통합 경험을 제공하지만, Dev Container는 더 이상 VS Code만의 전유물이 아닙니다. 점차 **"개발 환경을 코드로 정의하는(Environment-as-Code)"** 업계 표준으로 자리매김하고 있으며, 앞으로 더 많은 도구에서 지원이 확대될 것으로 예상됩니다.
