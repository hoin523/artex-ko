<div align="center">

<img src="web/public/logo.svg" width="84" alt="ARTEX logo" />

# ARTEX

**확실한 증거를 남기는 자율 침투 테스트 플랫폼.**

셀프 호스팅 멀티 에이전트 공격적 보안 플랫폼입니다. 플래너가 탐색 방향을 정하고, 워커가 실제 보안 도구를 실행하며, 모든 취약점 발견(finding)은 이를 입증하는 자산 및 HTTP 트래픽에 연결되어 유지됩니다.

[![Release](https://badgen.net/github/release/BaaRai/ARTEX?label=release&color=6b34db)](https://github.com/BaaRai/ARTEX/releases)
[![Downloads](https://img.shields.io/github/downloads/BaaRai/ARTEX/total?color=6b34db)](https://github.com/BaaRai/ARTEX/releases)
[![License](https://img.shields.io/github/license/BaaRai/ARTEX?color=6b34db)](LICENSE)
[![X](web/public/x-badge.svg)](https://x.com/racem_m3lm)
[![CI](https://github.com/BaaRai/ARTEX/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/BaaRai/ARTEX/actions/workflows/ci.yml)
[![Go](https://img.shields.io/github/go-mod/go-version/BaaRai/ARTEX?color=6b34db)](go.mod)
[![Discord](https://img.shields.io/badge/Discord-join%20the%20server-5865F2?logo=discord&logoColor=white)](https://discord.gg/VKyvMTcgXh)

[빠른 시작](#빠른-시작) · [설치 가이드](INSTALL.md) · [스크린샷](#스크린샷) · [작동 방식](#작동-방식) · [설치](#설치) · [설정](#설정) · [보안](SECURITY.md)

[![Join us on Discord](https://img.shields.io/badge/JOIN%20US%20ON-DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/VKyvMTcgXh) [![Follow me on X](web/public/x-badge-big.svg)](https://x.com/racem_m3lm)

[한국어](README.md) · [English](README.en.md) · [Bahasa Indonesia](README.id.md)

<sub>이 저장소(`hoin523/artex-ko`)는 [`BaaRai/ARTEX`](https://github.com/BaaRai/ARTEX)를 기반으로 한국어 UI 및 문서를 제공하는 에디션입니다.</sub>

</div>

---

ARTEX는 LLM 기반의 셀프 호스팅 침투 테스트 플랫폼입니다. 단순히 스캐너에 채팅 인터페이스를 씌운 도구가 아닙니다. 플래너가 목표를 여러 의도(intent)로 분할하면 워커가 실제 도구로 이를 실행하고, 결과는 **서로 연결된 두 개의 그래프**(대상에 대해 파악된 정보 그래프와 테스트 진행 상태 그래프)에 다시 기록됩니다. 모든 취약점 발견에는 이를 증명하는 캡처된 요청과 응답을 첨부할 수 있으며, 모든 자율 실행은 범위(scope) 규칙, 승인 게이트, 예산 제한을 거칩니다.

- **채팅이 아닌 능동적 탐색.** 목표 분해, 의도 디스패치, 워커 실행, 결과 역기록이 하나의 닫힌 루프를 이루어 목표가 입증될 때까지 계속 전진합니다.
- **두 개의 그래프, 하나의 감사 추적.** 공유 자산 그래프는 *무엇이 존재하는지*를 나타내고, 작업별 탐색 그래프는 *무엇을 시도했고 무엇이 나왔으며 왜 그렇게 진행했는지*를 나타냅니다. 앵커(anchor)가 두 그래프를 연결합니다.
- **증거 기반의 취약점 발견.** 기록용 MITM 프록시와 브라우저 확장 프로그램이 실제 트래픽을 캡처하며, 취약점 발견, 원문 증거 인용, 재테스트 모두 정확한 요청/응답에 바인딩됩니다.
- **제동 장치가 있는 자율성.** Human-in-the-loop 승인, argv 접두사 규칙, 범위/거부 게이트, 토큰 및 턴 예산, 대상 노이즈 조절기(noise governor), 도구 출력에 대한 프롬프트 인젝션 격리 프레이밍을 제공합니다.
- **셀프 호스팅 및 모델 독립성.** Next.js UI가 내장된 단일 Go 바이너리와 PostgreSQL만으로 동작하며, 직접 호스팅한 Anthropic/OpenAI 호환 엔드포인트 또는 로컬 Ollama를 사용할 수 있습니다.

---

> **ARTEX를 처음 설치하시나요?** [INSTALL.md](INSTALL.md)에서 3줄 명령으로 끝나는 Docker 설정, 설정 토큰(setup token)을 사용한 첫 로그인, 자주 발생하는 설치 오류 해결 방법을 확인할 수 있습니다.

## 빠른 시작

```bash
git clone https://github.com/hoin523/artex-ko.git
cd artex-ko
cp .env.example .env            # POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN (및 선택적으로 LLM 키) 설정
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d            # PostgreSQL, 패널 및 러너 시작
```

`artex-worker`와 `artex-egress-proxy` 이미지는 빌드 전용(build-only) 서비스입니다. 러너가 Docker 소켓을 통해 작업마다 이 이미지들로 컨테이너를 생성하므로, 일반 `docker compose up -d --build` 명령만으로는 빌드되지 않습니다. 이를 생략하면 새로 설치한 환경에서 첫 번째 작업을 실행할 때 `No such image: artex-egress-proxy:local` 오류(#900)로 실패하게 됩니다.

**http://localhost:8787**에 접속하세요. 처음 방문하면 `/setup` 페이지에서 시작 시 출력된 일회용 설정 토큰을 입력하도록 요청합니다:

```bash
docker compose logs artex | grep "Setup token"
```

> **Windows 또는 macOS의 Docker Desktop을 사용하는 경우**, 에이전트 격리가 정상 작동하도록 Desktop 오버레이를 추가하세요. 위의 두 빌드 명령을 실행한 뒤 `docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d`로 시작해야 합니다. 이 설정이 없으면 `artex` 컨테이너가 격리 자가 테스트에서 계속 재시작(crash-loop)합니다. 자세한 내용은 [Windows 및 macOS의 Docker Desktop](#windows-및-macos의-docker-desktop)을 참고하세요.

> 멀티 아키텍처 릴리스 이미지(`linux/amd64`, `linux/arm64`)는 GitHub Container Registry의 `ghcr.io/baarai/artex`에 게시되며, `0.7.1` 이상 버전부터는 익명 풀(pull)이 가능합니다. 사전 빌드된 이미지 풀 및 기타 모든 설치 경로(스크립트, 바이너리, 소스 빌드, 릴리스 아카이브)는 [설치](#설치) 섹션을 확인하세요.

---

## 멀티 프로바이더 워커

**시스템(System) → LLM**에서 사용할 프로필을 구성하세요. 작업을 시작하기 전에 **시스템(System) → 설정(Settings)**에서 동시 워커 수를 최소 **2** 이상으로 설정합니다(이 설정은 이후에 시작되는 작업부터 적용됩니다). **시스템(System) → 에이전트(Agents) → Worker**에서는 모델을 작업 설정을 따르도록 그대로 두세요. 워커에 고정 모델이 지정되어 있으면 로테이션보다 우선 적용됩니다.

작업을 생성할 때 **LLM 구성 체인(LLM config chain)**에서 두 프로필을 모두 선택하고 순서를 배치한 뒤 **멀티 LLM 워커 로테이션 활성화(Enable multi-LLM worker rotation)**를 켜세요. 기존 작업의 경우 해당 작업의 LLM 구성 컨트롤을 열어 스위치나 프로필 순서를 변경하고 저장하면 됩니다.

로테이션은 완료 순서와 관계없이 연속된 워커 의도에 A, B, A, B 순서로 프로바이더를 배정합니다. 서로 다른 의도는 각기 다른 프로바이더에서 동시에 실행될 수 있으며, 각 의도는 장애 조치(failover)가 발생하지 않는 한 선택된 프로바이더를 계속 유지합니다. 플래너 및 별도 바인딩이 없는 기타 역할은 작업의 현재 프로필을 계속 사용합니다. 로테이션을 끄면 순서 기반의 작업 단위 장애 조치로 복원됩니다. 제외된(excluded) 프로바이더는 건너뛰므로, 소진된 프로필에 고정된 의도는 해당 프로필을 재시도하는 대신 작업의 현재 프로필로 폴백합니다. 로테이션은 전체 목록을 계속 순환하며 중단된 프로바이더를 제외하고 재균형(rebalance)하지는 않습니다. 체인을 저장하면 실패 상태가 초기화됩니다. 변경 사항은 현재 진행 중인 호출을 중단하지 않습니다. 서버를 재시작하면 로테이션 커서는 처음부터 다시 시작되며, 체인을 저장하더라도 커서는 초기화되지 않고 프로필 순서와 스위치 상태는 유지됩니다.

작업 생성 API와 `PUT /api/tasks/{id}/llm` API는 정렬된 `llm_profile_ids`와 함께 `llm_rotate: true`를 지원합니다. 업데이트 시 `llm_rotate`를 생략하면 기존 값이 유지됩니다.

## 스크린샷

| 작업 목록 | 취약점 발견 목록 |
| :---: | :---: |
| ![작업 목록](screenshots/tasks.png) | ![취약점 발견 목록](screenshots/findings.png) |

| 작업 실행: 세션 및 도구 호출 | 탐색 그래프 |
| :---: | :---: |
| ![작업 실행](screenshots/sessions.png) | ![탐색 그래프](screenshots/graph.png) |

| 자산 커버리지 그래프 | 트래픽 기록 |
| :---: | :---: |
| ![자산 커버리지 그래프](screenshots/assets_test.png) | ![트래픽 기록](screenshots/traffic.png) |

| Human-in-the-loop 채팅 | 인터셉트 승인 |
| :---: | :---: |
| ![채팅](screenshots/chat.png) | ![인터셉트 승인](screenshots/intercept.png) |

<details>
<summary>추가 스크린샷 (자산, 에이전트, LLM, 로그)</summary>

| 자산 관리 | 에이전트 관리 |
| :---: | :---: |
| ![자산 관리](screenshots/assets.png) | ![에이전트 관리](screenshots/agents.png) |

| LLM 구성 | 백엔드 로그 |
| :---: | :---: |
| ![LLM 구성](screenshots/llm.png) | ![백엔드 로그](screenshots/logs.png) |

</details>

---

## 작동 방식

### 이중 그래프 아키텍처: 탐색 그래프 + 자산 그래프

ARTEX는 *목표가 무엇인지*와 *테스트가 어디까지 진행되었는지*를 앵커로 연결된 두 개의 독립적인 그래프로 분리합니다:

- **자산 그래프 (작업 간 공유).** 회사(company) 단위로 소유되는 `root_domain / subdomain / ip / service / app / endpoint`의 단일 진실 공급원(single source of truth)입니다. 부모-자식 관계와 중복 제거 키는 프로그램이 계산하며, 에이전트는 원시 관측 데이터만 제출합니다.
- **탐색 그래프 (작업별 관리).** 작업의 추론 및 진행 상태를 나타냅니다. `goal / intent / fact / finding / hint` 노드가 `spawns / derived_from / yields / proves` 엣지로 연결되어 계보(lineage) 체인을 형성합니다.
- **두 그래프를 잇는 앵커.** `exploration_anchors(node_id, asset_id)`는 의도, 사실, 취약점 발견을 구체적인 자산에 연결합니다. 이를 통해 특정 탐색 방향이 어떤 자산을 건드렸는지, 특정 자산을 어떤 의도가 테스트했는지 파악할 수 있으며, **자산 테스트 커버리지**와 커버리지 그래프의 기반이 됩니다.

```mermaid
flowchart LR
  subgraph EG["탐색 그래프 (작업별 · 진행 체인)"]
    direction TB
    G["goal (목표)"]
    I1["intent A (의도 A)"]
    F1["fact (사실)"]
    I2["intent B (의도 B)"]
    FD["finding (취약점)"]
    G -->|spawns| I1
    I1 -->|yields| F1
    F1 -->|derived_from| I2
    I2 -->|proves| FD
  end
  subgraph AG["자산 그래프 (전역 공유 · 단일 진실 공급원)"]
    direction TB
    RD["root_domain"]
    SD["subdomain"]
    SV["service"]
    EP["endpoint"]
    RD --> SD --> SV --> EP
  end
  I1 -. anchor .-> SD
  F1 -. anchor .-> SV
  I2 -. anchor .-> EP
  FD -. anchor .-> EP
```

**플래너(planner)**는 탐색 그래프를 읽고 목표를 평가한 뒤 아직 다루어지지 않은 방향이 있을 때만 의도를 디스패치합니다. **워커(worker)**는 의도 하나를 선점해 실행하고, 발견한 자산/사실/취약점을 두 그래프에 다시 기록한 뒤 종료됩니다.

### 엔진 루프

엔진은 이벤트 기반으로 동작합니다. 그래프 변경이 발생하면 플래너가 깨어나고, 워커가 의도를 가져가 실행하며, 역기록 결과가 다음 라운드를 트리거하는 과정이 `prove_goal`이 작업을 종료할 때까지 반복됩니다.

```mermaid
sequenceDiagram
  autonumber
  participant EV as 그래프 변경 디바운스
  participant P as 플래너
  participant FR as 프론티어 의도 큐
  participant W as 워커
  participant PX as 기록 프록시
  participant DB as 이중 그래프 및 활동 기록

  EV-->>P: 깨우기
  P->>DB: 상황 읽기 (graph_overview 프리페치 + 커버리지/범위)
  P->>FR: 0..N개의 의도 디스패치 (asset_ids 포함)
  Note over P,FR: 대부분의 웨이크업은 0개를 디스패치함 (새 방향이 없으면 완료)
  W->>FR: claimNext로 의도 1개 선점
  W->>DB: 의도의 asset_ids에 해당하는 원시 자산 조회
  W->>PX: 실제 도구 실행 (Kali / Bash / HTTP)
  PX-->>W: 응답 (전체 추적 + CA 검증)
  W->>DB: 사실 / 자산 / 취약점 발견 + 단계별 활동 기록 저장
  DB-->>EV: 그래프 변경
  EV-->>P: 다시 깨우기 (닫힌 루프)
```

### 지속 가능한 공격 체인과 공유 워커 메모리

실제 공격 체인은 다단계이며 순서가 중요합니다(예: 인젝션 취약점 발견 → 자격 증명 탈취 → 내부 측면 이동). 플래너는 **웨이크업 간에도 작업별로 유지되는 할 일 목록(todolist)**을 관리합니다. 체인을 한 번 기록해 둔 뒤, 선행 조건이 사실(fact)로 충족될 때만 다음 단계를 디스패치합니다.

또한 워커들은 **서로의 실행 추적(trace)을 검색할 수 있습니다**(`search_all_worker_traces`, `list_worker_traces`, `get_worker_trace`). 공식적인 사실(fact)로 승격되지 않은 관측 정보(오류 메시지, 응답 스니펫, 숨겨진 파라미터 등)도 다음 워커가 재활용할 수 있으며, 동시에 각 워커는 자신이 선점한 의도의 범위 내로만 제한됩니다.

---

## 주요 기능

### 채팅 로그가 아닌 실제 증거

- **기록용 MITM 프록시** (`:8788`) 및 자동 생성 CA: 모든 Bash/HTTP 도구 호출이 추적되며, 요청/응답 증거를 취약점 발견에 바인딩할 수 있습니다. 샌드박스 모드에서는 워커의 프록시 경유 HTTP(S) 트래픽도 함께 기록됩니다. 작업의 이그레스(egress) 프록시가 각 요청을 작업 범위에 대조해 검사한 뒤 기록 프록시로 전달합니다([docs/SANDBOX.md](docs/SANDBOX.md#traffic-capture-of-worker-commands)).
- **브라우저 확장 프로그램** (`extension/`): 인증이 필요한 대상에서 직접 로그인(캡차, 이메일 OTP, 2FA 포함)해 세션을 캡처하면 해당 요청/응답이 동일한 트래픽 저장소에 저장됩니다.

  <details>
  <summary>트래픽 캡처 확장 프로그램 사용하기</summary>

  - `extension/`에서 압축 해제된 확장 프로그램을 로드합니다(Chrome/Edge: 개발자 모드 → 압축 해제된 확장 프로그램을 로드합니다).
  - 팝업에서 ARTEX URL과 토큰을 설정한 다음 탐색 중인 탭에서 **Start capture**를 누릅니다.
  - 사이트를 평소처럼 이용하면 텍스트 기반 요청/응답이 구성된 ARTEX 서버의 `POST /api/traffic/ingest`로 배치 전송됩니다(인증됨). 이미지나 폰트 같은 바이너리 본문은 건너뛰며, 본문은 256 KiB에서 잘리고 배치는 최대 50개 항목으로 제한됩니다.
  - 캡처된 요청에는 세션 데이터가 포함될 수 있습니다. 의도한 탭만 캡처하고 완료되면 시스템 설정에서 트래픽 캡처가 꺼져 있더라도 **Stop**을 누르세요.

  </details>
- **실시간 보기 및 제어권 인수가 가능한 옵트인 공유 브라우저** (Function → Browser): 기본값은 비활성화(각 에이전트 실행 시 자체 비공개 헤드리스 브라우저 실행)입니다. `-shared-browser` 또는 `ARTEX_SHARED_BROWSER=true`로 활성화하면 브라우저 화면을 실시간으로 보면서 캡차, 이메일/SMS 인증 코드, 2FA 또는 로그인 과정에 직접 개입할 수 있습니다. 안티 봇 스텔스 플래그(`AutomationControlled` 또는 `HeadlessChrome` User-Agent 변조)는 적용되지 않습니다. 사람 확인 챌린지가 나타나면 조작 도구가 거부되고 에이전트가 `ask_operator`를 통해 제어권을 넘깁니다. 이때 **Take over**를 눌러 화면에서 작업을 완료한 뒤 **Hand back**을 누르면 에이전트가 같은 탭에서 작업을 이어갑니다(유휴 상태의 운영자 잠금 또는 `ask_operator` 보류는 `-shared-browser-lock-timeout` / `ARTEX_SHARED_BROWSER_LOCK_TIMEOUT` 이후 자동 만료되며 기본값은 `15m`입니다). 기본적으로 공유 브라우저는 헤드리스로 실행됩니다. 운영자가 실제 브라우저 창이 필요한 대화형 로그인(MFA, SSO, WebAuthn, 자동화 방지 위젯)을 완료해야 하는 경우 `-shared-browser-headed` 또는 `ARTEX_BROWSER_HEADED=true`로 ARTEX를 시작하고 서버 호스트에 `DISPLAY`를 제공하세요(X 소켓 마운트 또는 Xvfb + VNC/noVNC 사이드카). Headed 모드에서 `DISPLAY`가 비어 있으면 헤드리스로 폴백하지 않고 시작 시 즉시 실패합니다. 네이티브 창은 ARTEX의 Take over 보류 제어 범위 밖에 있으므로 해당 창에서의 입력은 보류 시간을 연장하지 않으며, Hand back을 눌러도 창이 닫히지 않습니다. 네이티브 상호작용 중에 에이전트가 계속 일시 중지 상태여야 한다면 웹의 Take over 컨트롤을 사용하세요. 프로필은 `<data>/browser-profiles/<scope>` 아래에 작업 또는 채팅 세션별로 격리되며, CDP는 에이전트 `Bash`가 Chromium을 직접 제어할 수 없도록 실행별 토큰 인증 서버 프록시 뒤의 `--remote-debugging-pipe`(Unix)로 격리됩니다. 트래픽 캡처는 인증서 검증을 비활성화하는 대신 ARTEX의 기록 CA SPKI 핀만 신뢰합니다. 잔여 위험(Residual risk): Playwright MCP가 에이전트 `Bash`와 동일한 실행자 UID로 실행되므로, 실행이 활성화된 동안 같은 UID의 에이전트 프로세스가 Playwright MCP의 `--cdp-endpoint` argv에 있는 실행별 토큰을 읽을 수 있습니다. 해당 토큰은 실행이 종료되면 즉시 폐기되며, Chromium은 Unix 환경에서 TCP 포트를 바인딩하지 않고, 서버 CDP 프록시가 모든 HTTP 요청 및 WebSocket 메시지에 대해 운영자 보류 상태와 활성 리스(lease)를 강제하므로 운영자 제어권 인수를 우회할 수 없습니다. 알려진 제한 사항: Linux에서 공유 브라우저는 Playwright MCP 및 `playwright-cli`와 마찬가지로 `--no-sandbox` 옵션으로 Chromium을 실행합니다. 이미지에는 setuid 샌드박스 헬퍼가 없으며(setuid 비트는 제거되어 있고 패널은 `no-new-privileges`로 실행됨), Docker의 기본 seccomp 프로필은 실행자에게 사용자 네임스페이스를 제공하지 않습니다. 따라서 렌더러 취약점 익스플로잇은 컨테이너와 실행자 UID 수준으로만 격리되며, 이 UID는 모든 작업의 트랜스크립트와 워크스페이스를 읽을 수 있으므로 해당 위험을 감수할 수 있는 페이지만 열고 Chromium 보안 릴리스에 맞춰 이미지를 최신 상태로 유지하세요.
- **검증된 취약점 발견(Verified findings)**: 취약점 발견에는 POE 수준, 검증 상태 및 메모가 포함됩니다. 바인딩된 증거/응답과 원문 증거 인용문이 뒷받침될 때만 `verified` 상태가 됩니다. 인용문 검사 전 gzip/deflate 본문은 디코딩됩니다. 발견 목록 테이블은 일괄 상태 업데이트를 지원하며, 보고서와 내보내기 파일에는 상태 옆에 각 발견의 증명 강도가 표시됩니다.
- **트래픽 재전송(Traffic replay)**: 캡처된 트래픽 교환을 열고 트래픽 상세 화면에서 기록된 요청(메서드, URL, 헤더 및 저장된 본문)을 다시 전송할 수 있습니다. 본문 미리보기만 로드된 상태에서는 재전송이 비활성화됩니다.
- **취약점 재테스트 루프**: 전용 `retester` 에이전트가 선택적 수정 버전/조건과 함께 발견된 취약점을 다시 실행하여 `Still reproducible / Fixed / Cannot confirm`을 기록하고, 필요 시 발견 상태를 자동으로 `Fixed`로 전환합니다. 기존 증거와 보고서는 그대로 보존됩니다.
- **보고서 및 내보내기**: 취약점 발견, 증거, 작업 아카이브를 생성하며 트래픽 스냅샷은 저장 시 암호화됩니다.

### 속도를 늦추지 않는 제어

- **인터셉트 게이트(Interception gate)**: 모든 도구 호출에 대해 사람의 승인을 요구할 수 있으며, `string`, `regex` 또는 **argv 접두사(argv prefix)**로 규칙을 지정할 수 있습니다. argv 규칙은 1~8개 토큰으로 구성된 JSON 배열이며(Bash 전용, 예: `["git","push"]`), 파싱된 접두사가 패턴과 정확히 일치하는 단일 단순 명령에만 매칭됩니다. 파이프, 명령 목록, 리다이렉션, 접두사 변수 할당, 서브셸, 백그라운드 작업, 래퍼 프로그램 및 명령/파라미터 치환에는 매칭되지 않으며, 구조상 플래그는 무시됩니다(`["git","push"]`는 `git push --force`를 포함하지만 `git -C /repo push`는 매칭되지 않습니다). 각 승인에는 결정 주체(`human`, `rule`, `model`, `system` 또는 `turbo`)가 기록됩니다.
- **범위 및 대상 게이트(Scope and target gate)**: 범위(scope) 행은 커버리지 분모를 정의하며, 선언된 범위 밖의 자산은 탐색하지 않습니다. 대상 게이트(연결된 회사나 자산 규칙이 있는 작업에서는 기본적으로 켜짐, 그 외에는 꺼짐; 작업 생성 시 또는 작업 개요에서 설정)는 승인되지 않은 선언 대상에 대한 호출을 거부할 수 있습니다. 이 게이트는 도구 호출이 선언한 대상을 제어하며, 샌드박스 워커의 소켓은 샌드박스 이그레스 목록이 결정합니다. 게이트 설정을 전환할 때마다 작업의 활동 기록에 운영자, 클라이언트 주소, 이전 설정 및 새 설정이 남습니다.
- **터보 모드(Turbo mode)**: 작업 생성 시 또는 작업 개요에서 설정하는 작업별 스위치입니다. 웹 UI나 `POST /api/tasks`로 생성한 작업에서는 기본적으로 켜져 있습니다. 요청을 직접 검토하려면 생성 폼에서 끄거나 `"turbo": false`를 전달하세요. 번들된 MCP 서버의 `artex_create_task`는 예외로, 호출 시 `turbo: true`를 넘기지 않는 한 꺼진 상태로 생성됩니다.
  터보 모드가 켜져 있는 동안 해당 작업의 승인 요청(대상 승인 및 인터셉트 승인)은 운영자의 대기를 거치지 않고 자동으로 수락됩니다. 각 요청은 운영자가 클릭했을 때와 동일한 결정 경로를 거쳐 `decided_by: turbo`로 기록되며, 대상 승인은 클릭 시와 마찬가지로 작업에 대한 주소를 고정(pin)할 뿐 별도의 규칙이나 예외를 생성하지는 않습니다. 터보 모드는 대상 게이트 스위치가 아닙니다. 게이트는 켜진 상태로 유지되며, 차단(block) 또는 거부(deny) 규칙에 의해 거부되는 대상이나 호출은 계속 거부되고 샌드박스 이그레스, 플랫폼 예외 및 기타 모든 네트워크 제어는 변경되지 않습니다.
  터보 모드는 Task Scope 항목이 운영자가 승인한 범위(승인된 도메인의 서브도메인, 승인된 대역 내의 주소 또는 범위, 운영자가 허용한 회사) 내에 속할 때만 승인합니다. 에이전트가 대상이 제어하는 콘텐츠를 읽다가 임의로 점검 범위를 넓히는 것을 방지하기 위해, 그 외의 대상 요청은 운영자의 승인을 기다립니다.
  또한 거부 규칙과 일치하거나 일치할 가능성이 있는 명령의 승인 요청(질의가 거부 규칙을 대신하거나 우선함)과 영구 변경 사항(커스텀 도구, MCP 서버, 스킬)에 대한 내장 승인은 여전히 운영자의 승인을 기다립니다.
  터보 모드를 끄면 이후의 자동 결정이 중단되며, 이미 기록된 승인 내역과 고정된 주소는 취소할 때까지 유지됩니다. 모든 전환 내역은 게이트 전환과 마찬가지로 작업의 활동 기록에 남습니다.
- **예산(Budgets)**: `ARTEX_TASK_BUDGET_TOKENS` / `ARTEX_TASK_BUDGET_TURNS`는 전체 작업(플래너와 워커 합산)의 상한을 제한하고, `ARTEX_INTENT_BUDGET_TOKENS` / `ARTEX_INTENT_BUDGET_TURNS`는 단일 워커 실행의 상한을 제한합니다. 한도에 근접하면 작업은 강제 마무리(wrap-up) 단계로 들어가며, 남은 예산으로 감당할 수 없으면 새 워커를 시작하지 않습니다. 일반 플래너 라운드는 남은 예산이 플래너 추정치와 다음 워커 실행을 감당할 수 있을 때만 시작되며, 작업 예산과 예비분(reserve)을 초과하면 최종 목표 판단도 건너뛰어 예산 초과 작업이 비용을 더 쓰지 않도록 합니다. `llm_usage`에 이미 기록된 사용량은 재시작 후에도 복원됩니다. 이미 마무리 예비분 범위 안에 들어간 작업은 그 예비분만 남아 있으므로, 재개된 실행은 다른 워커를 시작하지 않고 마무리합니다. 워커당 비용 추정치는 현재 프로세스에서 워커가 하나 완료될 때까지 기본값(50,000 토큰 및 10턴)에서 다시 시작합니다.
- **노이즈 조절기(Noise governor)**: `ARTEX_NOISE_PROFILE=quiet|balanced|aggressive`는 ARTEX가 대상에 보내는 요청 속도를 조절합니다(호스트별 속도, 버스트, 동시 진행 제한, 지터, 429/503 응답 시 백오프, 짧은 GET 캐싱). 프로필을 설정하면 설치된 스캐너에도 저속·저부하(low-and-slow) 플래그가 전달됩니다.
- **신뢰할 수 없는 출력 경계(Untrusted-output boundary, 기본 활성화)**: 도구 실행 결과를 논스(nonce) 태그가 포함된 마커 사이에 감싸 모델이 이를 지시사항이 아닌 데이터로 취급하게 합니다. 비활성화하려면 `ARTEX_UNTRUSTED_BOUNDARY=0`을 설정하세요.

### 자산과 커버리지

- **커버리지 원장 및 포스 다이렉티드(force-directed) 커버리지 그래프**: 범위 내 자산이 테스트됨 또는 미테스트 상태로 강조 표시되며, 노드별로 연결된 의도, 사실, 취약점 발견을 확인할 수 있습니다.
- **회사 범위 자산 그래프**: 작업 간에 공유되며 프로그램이 중복을 제거하고, 도메인 → 서브도메인 → 서비스 → 엔드포인트 포함 관계를 관리합니다.
- **ScopeSentry 동기화**: 프로젝트 또는 작업 단위로 [ScopeSentry](https://github.com/Autumn-27/ScopeSentry) 인스턴스에서 자산 데이터를 가져와 회사 범위별로 자산 그래프에 병합하여 에이전트가 탐색할 수 있게 합니다.

  <details>
  <summary>ScopeSentry에서 동기화하기</summary>

  - **자산 동기화(Asset Sync)** 페이지에서 ScopeSentry 주소와 API 키를 입력합니다.
  - **프로젝트** 또는 **작업**별로 대상과 자산 유형(도메인 / 서브도메인 / IP / 포트 / 사이트 / 엔드포인트 등)을 선택합니다.
  - 가져오기를 실행하면 각 행이 회사 자산 범위별로 병합되어 자산 그래프의 일부가 됩니다.

  </details>
- **작업 카테고리, 템플릿, 관계 및 아카이브**: 반복적인 보안 점검 업무를 체계적으로 관리할 수 있습니다.

### 플랫폼

- **장애 조치를 지원하는 LLM 프로필**: Anthropic, OpenAI, OpenAI 호환 릴레이 및 키가 필요 없는 Ollama를 지원하며, 작업당 여러 프로필을 등록해 자동 장애 조치를 구성할 수 있습니다.
- **토큰 회계**: 작업별 및 세션별 사용량, 캐시 읽기/쓰기량, 모든 호출에 대한 LLM 기록 보기를 제공합니다.
- **MCP 서버, 스킬, 메모리 및 워크스페이스**: 원격 도구와 재사용 가능한 프롬프트/플레이북 자료로 에이전트를 확장할 수 있습니다.
- **선택적 Ghidra 정적 분석**: 셀프 호스팅 사이드카를 통해 에이전트에게 `ghidra_*` 도구를 제공하여 네이티브 바이너리의 함수를 디컴파일하고 문자열을 추출하며 공격 표면 순위를 매길 수 있습니다. 자세한 내용은 [`docs/ghidra.md`](docs/ghidra.md)를 참고하세요.
- **웹 검색**: 에이전트의 검색 도구는 Brave, Tavily 또는 옵트인 Keenable 백엔드를 사용하며, **시스템(System) → 설정(Settings)**에서 키를 암호화해 저장 및 구성합니다. 검색은 자체 프록시를 통해 이그레스할 수도 있습니다.
- **단일 바이너리**: Next.js UI가 `go:embed`로 내장되어 있어 외부 의존성은 PostgreSQL뿐입니다.

---

## 설치

> **PostgreSQL**이 필요하며, 탐색을 실행하려면 **LLM**(`ANTHROPIC_API_KEY` 또는 `OPENAI_API_KEY`, UI에서도 설정 가능)이 필요합니다.

### 방법 1: 원클릭 설치 스크립트 (권장)

```bash
git clone https://github.com/hoin523/artex-ko.git
cd artex-ko
./install.sh
```

이 스크립트는 Docker를 감지하거나 설치한 뒤 **① 전체 Docker 실행**( `.env` 생성, 패널·러너·샌드박스 이미지 빌드, 스택 시작) 또는 **② 로컬 빌드 및 실행**(`config.json` 생성, 내장 바이너리 빌드, 실행) 옵션을 제공합니다.

**http://localhost:8787**에 접속하면 `/setup` 페이지에서 시작 시 출력된 일회용 설정 토큰(`docker compose logs artex | grep "Setup token"`)을 입력하게 됩니다.

UI는 기본적으로 `127.0.0.1`에서 수신 대기합니다. 다른 머신(또는 WSL 내부에서 ARTEX를 실행할 때 Windows)에서 접속하려면 `.env`에 `ARTEX_BIND_ADDR=0.0.0.0`을 설정하거나(최초 실행 시 설정 토큰이 여전히 계정을 보호함), 루프백을 유지한 채 리버스 프록시 또는 SSH 터널을 사용하세요.

### 방법 2: Docker (Compose 소스 빌드 또는 사전 빌드된 GHCR 이미지)

Docker Compose로 체크아웃한 소스에서 빌드하기:

```bash
git clone https://github.com/hoin523/artex-ko.git
cd artex-ko
cp .env.example .env            # POSTGRES_PASSWORD 설정, 선택적으로 ANTHROPIC_API_KEY 설정
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
# → http://localhost:8787
```

두 빌드 명령은 모두 필수입니다. `artex-worker`와 `artex-egress-proxy`는 러너가 작업마다 인스턴스화하는 빌드 전용 서비스이므로, 일반 `docker compose up -d --build`만 실행하면 이 이미지들이 건너뛰어져 첫 작업이 `No such image: artex-egress-proxy:local` 오류(#900)로 실패합니다.

체크아웃 소스 빌드를 위해서는 Docker **buildx** 플러그인(BuildKit)이 필요합니다. Docker Desktop과 `get.docker.com` 설치 스크립트에는 포함되어 있지만, 배포판 패키지나 Homebrew의 docker CLI(Colima)에는 빠져 있을 수 있습니다. `docker buildx version` 실행이 실패하면 `docker-buildx-plugin`이나 `docker-buildx`를 설치하거나 macOS에서는 `brew install docker-buildx`를 실행하세요. buildx가 없으면 빌드가 첫 단계에서 `failed to parse platform` 오류로 중단됩니다.

릴리스 워크플로는 각 `v*` 태그마다 멀티 아키텍처 이미지(`linux/amd64`, `linux/arm64`)를 GitHub Container Registry에 `:latest`, `:v<version>`, `:<version>` 태그로 게시합니다. `0.7.1` 버전이 게시되어 있어 아래의 `docker pull` 명령은 GHCR 자격 증명 없이도 동작합니다. 릴리스 워크플로는 게시된 모든 이미지가 익명으로 풀되는지 검증하며, 그렇지 않으면 작업을 실패 처리합니다.

단독 컨테이너를 실행하려면 컨테이너에서 접근 가능한 기존 PostgreSQL 데이터베이스가 필요합니다. 아래의 `ARTEX_PG_*` 변수를 설정하세요. 아래 예시는 호스트의 PostgreSQL에 접근하기 위해 Docker Desktop의 `host.docker.internal`을 사용합니다. 네이티브 Linux Docker Engine에서 호스트 데이터베이스를 사용하려면 `docker run`에 `--add-host=host.docker.internal:host-gateway`를 추가하거나 데이터베이스 서버의 접근 가능한 호스트 이름을 지정하세요.

```bash
docker pull ghcr.io/baarai/artex:latest

mkdir -p data keys
docker run -d --name artex \
  --security-opt no-new-privileges:true \
  -p 127.0.0.1:8787:8787 \
  -p 127.0.0.1:8788:8788 \
  -e ARTEX_PG_HOST=host.docker.internal \
  -e ARTEX_PG_PORT=5432 \
  -e ARTEX_PG_USER=artex \
  -e ARTEX_PG_PASSWORD='yourpass' \
  -e ARTEX_PG_DBNAME=artex \
  -e ARTEX_PG_SSLMODE=disable \
  -e ARTEX_JWT_KEY_DIR=/app/keys \
  -v "$PWD/data:/app/data" \
  -v "$PWD/keys:/app/keys" \
  ghcr.io/baarai/artex:latest
# → http://localhost:8787  (docker logs artex | grep "Setup token")
```

`docker-compose.yml`과 `docker-compose.ghcr.yml`에서는 `POSTGRES_PASSWORD`가 별도 변수로 ARTEX에 전달됩니다. 서버가 이를 연결 URL에 퍼센트 인코딩하므로 비밀번호에 `/`, `?`, `%`, `@`, `:` 또는 공백을 포함할 수 있습니다. `.env` 파일에서는 `#`이 포함된 값을 따옴표로 감싸고, 리터럴 `$`는 `$$`로 작성하세요. `ARTEX_PG_*` 변수는 비밀번호를 가공 없이 그대로 받으므로 셸에서 따옴표로 감싸야 합니다.

이미지에는 스캐너 도구 모음(`nmap`, `nuclei`, `httpx`, `katana`, `ffuf`, `dalfox`, `sqlmap`, `ripgrep`, `curl`, `npm` 등), 내장 nuclei 템플릿(`$NUCLEI_TEMPLATES_DIR=/opt/nuclei-templates`), 번들된 ffuf 워드리스트(`$WORDLISTS_DIR=/opt/wordlists`: `common.txt`, `api.txt`, `subdomains.txt`, `params.txt` — `wordlists/README.md` 참고; 더 큰 업스트림 세트는 `wordlists/fetch-seclists.sh`로 다운로드 가능) 및 내장 `/app/skills`가 포함되어 있습니다. 아래의 GHCR Compose 파일은 `./keys`와 `./data`를 영구 보존하며 호스트의 `skills/` 디렉터리는 마운트하지 않으므로 이미지 내장 스킬이 사용됩니다.

#### 사전 빌드 이미지 기반 Compose 스택

`docker-compose.ghcr.yml`은 체크아웃 빌드 없이 릴리스된 이미지로 동일한 ARTEX + PostgreSQL 스택을 실행합니다. `ARTEX_IMAGE_TAG`로 재정의하지 않는 한 `0.7.2` 버전으로 고정됩니다. 초기 설치를 위해 해당 파일과 `.env.example`을 다운로드하세요:

```bash
curl -fsSLO https://raw.githubusercontent.com/BaaRai/ARTEX/main/docker-compose.ghcr.yml
curl -fsSLO https://raw.githubusercontent.com/BaaRai/ARTEX/main/.env.example
cp .env.example .env            # POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN (openssl rand -hex 32) 설정
docker compose -f docker-compose.ghcr.yml --profile build-only pull
# --profile build-only는 artex-worker와 artex-egress-proxy도 함께 pull합니다. 러너가
# 작업마다 이를 시작하므로, 이 이미지들이 없으면 스택이 정상처럼 보여도 첫 작업이 실패합니다.
docker compose -f docker-compose.ghcr.yml up -d
# → http://localhost:8787  (docker compose -f docker-compose.ghcr.yml logs artex | grep "Setup token")
```

이미지를 업그레이드하기 전, 대상 릴리스의 `docker-compose.ghcr.yml` 변경 사항을 로컬 사본에 병합하세요. `.env` 파일과 로컬 재정의 설정은 유지하세요. Landlock을 사용하려면 `artex-runner` 환경 변수에 `ARTEX_LANDLOCK: ${ARTEX_LANDLOCK:-enforce}`가 필요합니다. 이미지만 pull하면 기존 Compose 파일은 변경되지 않은 상태로 남습니다. 러너의 시작 로그에 설정된 모드가 표시됩니다. 워커가 성능 저하된 적용 상태(degraded enforcement)를 보고하면 [대화형 결과(Interactive results)](docs/LANDLOCK.md#interactive-sessions)에 `landlock_warning`이 포함됩니다. 워커가 Landlock 없이는 실행을 거부하도록 하려면 `ARTEX_LANDLOCK=required`로 설정하세요.

모드를 변경하면 각 작업의 다음 명령 시점에 기존 워커가 교체됩니다. 즉시 적용하려면 업그레이드 중에 영향을 받는 워커를 중지하고 제거하세요. 그렇지 않으면 해당 백그라운드 프로세스와 대화형 세션은 이전 정책을 유지합니다. [Landlock 업그레이드 단계](docs/LANDLOCK.md#upgrading)를 참조하세요.

```bash
docker compose -f docker-compose.ghcr.yml --profile build-only pull
# --profile build-only는 러너가 작업마다 시작하는 artex-worker와 artex-egress-proxy도
# 함께 업데이트합니다. 일반 pull만 실행하면 이전 샌드박스 이미지가 그대로 남습니다.
docker compose -f docker-compose.ghcr.yml up -d
```

`docker-compose.ghcr.yml`에서 `ARTEX_IMAGE_TAG`의 기본값은 `0.7.2`입니다. 명시적으로 고정하려면 게시된 태그(예: `ARTEX_IMAGE_TAG=0.7.2`)로 설정하고, 최신 버전을 추적하려면 `latest`로 설정하세요. 커스텀 스킬을 사용하려면 호스트 디렉터리에 복사한 뒤 `artex` 볼륨에 `- ./skills:/app/skills`를 추가하여 내장 `/app/skills`를 재정의하고, 샌드박스 명령이 동일한 스킬을 읽을 수 있도록 `artex-runner` 볼륨에 `- ./skills:/app/skills:ro`를 추가하세요.

#### Windows 및 macOS의 Docker Desktop

Docker Desktop은 Linux VM 내부에서 컨테이너를 실행하며, 프로젝트의 `./data`, `./keys` 및 `./skills` 호스트 디렉터리를 서버가 잠글 수 없는 바인드 마운트로 컨테이너에 제공합니다. 그러면 에이전트 격리 자가 테스트(fail-closed 권한 축소)가 시작을 거부하므로, `artex` 컨테이너가 시작 시 `self-test failed ... Bash can create files in /app/data` 오류와 함께 크래시 루프(crash-loop)에 빠집니다. 시작 시 서버는 root로 실행되어 해당 경로에 `chown`/`chmod`를 수행함으로써 uid-10001 에이전트 실행기가 해당 경로에 쓸 수 없도록 만듭니다. 그러나 Docker Desktop에서는 이것이 불가능합니다. Windows/WSL은 바인드 마운트를 전체 쓰기 가능(`0777`)으로 강제하고 `chown`/`chmod`를 무시하며, macOS는 이를 컨테이너 내부에 `root:root 0755`로 보고하지만 실제로 강제하지는 않는 `fakeowner` 파일시스템으로 제공하므로 uid 10001이 여전히 파일을 생성할 수 있습니다. (이것이 `chmod -R go-w` 해결 방법이 WSL에서는 효과가 있지만 Mac에서는 아무런 효과가 없는 이유이기도 합니다.)

기본 파일 위에 `docker-compose.desktop.yml`을 레이어링하여 해당 3개의 호스트 바인드 마운트를 Docker 관리 명명 볼륨(named volumes)으로 교체하세요. 명명 볼륨은 VM 자체 파일시스템 내부에 위치하므로 서버의 권한 강화가 정상 적용되어 격리가 **활성화** 상태로 유지됩니다(`-dev-insecure-no-isolation` 불필요):

Postgres 데이터베이스에 이미 암호화된 시크릿이 저장되어 있는 **기존 바인드 마운트 배포환경**을 마이그레이션하는 경우, **첫 `up` 실행 전에** 명명된 `keys` 및 `data` 볼륨에 초기 데이터를 채우세요(또는 `ARTEX_SECRET_KEY` 설정). 그렇지 않으면 ARTEX는 봉인된(sealed) 시크릿이 있는 데이터베이스와 비어 있는 `keys` 볼륨 조합에서 시작을 거부합니다:

```bash
docker compose -f docker-compose.yml -f docker-compose.desktop.yml create artex
docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp ./keys/. artex:/app/keys
docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp ./data/. artex:/app/data
```

그런 다음 스택을 시작합니다:

```bash
# 현재 체크아웃에서 실행 — build-only 샌드박스 이미지는 명시적 빌드가 필요합니다(#900):
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
# 또는 사전 빌드 이미지에서 실행(위 마이그레이션 명령에도 -f docker-compose.ghcr.yml 사용):
docker compose -f docker-compose.ghcr.yml -f docker-compose.desktop.yml up -d
```

이후의 모든 `docker compose` 명령(`logs`, `up -d artex`, `down`, `cp`)에서도 동일한 `-f` 쌍을 유지하세요. 로컬 빌드에는 `-f docker-compose.yml -f docker-compose.desktop.yml`을, 사전 빌드된 GHCR 이미지를 실행할 때는 `-f docker-compose.ghcr.yml -f docker-compose.desktop.yml`을 사용합니다. 명명 볼륨은 재빌드 후에도 유지되지만 `data`와 `keys`는 더 이상 프로젝트 경로에서 직접 탐색할 수 없습니다. `docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp artex:/app/data ./data`로 확인하거나 백업하세요(`/app/keys`도 동일하며, GHCR의 경우 `-f docker-compose.ghcr.yml`로 대체). `/app/skills`는 볼륨이 처음 생성될 때 이미지에 내장된 스킬로 초기화됩니다. 로컬 체크아웃이 있는 경우 `docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp ./skills/. artex:/app/skills`로 갱신할 수 있으며, 체크아웃이 없는 GHCR 전용 설치에서는 스택을 중지(`down`)하고 `skills` 볼륨을 제거하여 다음 시작 시 새 이미지의 내장 스킬로 다시 초기화되도록 하거나, 커스텀 스킬이 들어 있는 호스트 디렉터리를 바인드 마운트할 수 있습니다. **Linux 파일시스템의 네이티브 Linux 설치에서는 이 오버레이가 필요하지 않습니다.** 해당 환경에서는 호스트 바인드 마운트가 POSIX 소유권과 모드를 강제하므로 기본 `docker-compose.yml`만으로도 이미 자가 테스트를 통과하며 `./data`, `./keys`, `./skills`를 호스트에 유지합니다. (참고: 저장소가 `/mnt/c` 아래에 있는 WSL2 내부의 Docker Engine은 Docker Desktop과 동일한 `0777` 바인드 마운트 제한에 걸립니다. 이 오버레이를 사용하거나 저장소를 WSL2의 네이티브 Linux ext4 파일시스템으로 옮기세요.)

원격 MCP의 경우 시스템 설정에서 `http`(Streamable HTTP) 또는 `sse`(레거시 SSE)를 선택할 수 있습니다. 레거시 SSE 서버는 보통 `GET /sse`로 이벤트 스트림을 수립하고 `/message?sessionId=...`를 통해 JSON-RPC를 수신합니다. URL을 `/sse`로 구성하고 `Authorization: Bearer <token>`을 전송하세요.

### 선택 사항: Ghidra 정적 바이너리 분석

선택적 사이드카를 사용하면 내장 `ghidra_*` 도구와 `ghidra` 스킬 뒤에서 Ghidra의 `analyzeHeadless`를 사용할 수 있습니다. 실행 디렉터리에서 바이너리를 업로드하고 분석 상태를 폴링한 다음, 함수를 디컴파일하고 문자열을 나열하며 공격 표면(attack surface)의 순위를 매길 수 있습니다. 바이너리는 분석만 수행되며 절대 실행되지 않습니다.

```bash
docker compose -f docker-compose.yml -f docker-compose.ghidra.yml up -d
```

이 옵트인 오버레이는 다이제스트가 고정된 `ghidra-headless-rest` 이미지를 격리된 `internal: true` Compose 네트워크(호스트 포트 없음, 아웃바운드 이그레스 없음, `read_only`, `cap_drop: ALL`, `no-new-privileges`, `pids_limit`/`mem_limit`/`cpus`)에서 시작하고, `artex`를 `default` 및 `ghidra-internal` 네트워크 모두에 연결합니다(`ARTEX_GHIDRA_URL=http://ghidra:9090`). 오버레이를 사용하지 않으면 아무것도 변경되지 않으며 어떤 에이전트에게도 이 도구들이 제공되지 않습니다. 신뢰 경계, 도구 목록, 리소스 사용량 및 문제 해결에 대해서는 [`docs/ghidra.md`](docs/ghidra.md)를 참조하세요.

### 옵션 3: 사전 빌드 바이너리 (Releases)

[Releases](https://github.com/BaaRai/ARTEX/releases)에서 플랫폼에 맞는 zip 파일을 다운로드하세요. 여기에는 `artex`, `start.sh`(Windows에서는 `start.bat`), `skills/` 및 `config.example.json`이 포함되어 있습니다:

```bash
cp config.example.json config.json   # 데이터베이스 연결 정보 입력
./start.sh                           # → http://localhost:8787
```

`./artex` 대신 `start.sh` / `start.bat`으로 시작하세요. 이는 백오프(backoff) 후 프로세스를 재시작하는 데몬 스크립트입니다. 백그라운드로 유지하려면 `nohup ./start.sh >artex.log 2>&1 &`를 실행하세요.

#### 릴리스 검증

각 릴리스에는 zip 파일과 함께 `SHA256SUMS` 및 CycloneDX SBOM인 `artex-<tag>.cdx.json`(linux/amd64 바이너리의 Go 모듈, 프론트엔드 `package-lock.json`, `go.mod`/`go.sum`)이 첨부됩니다. zip 파일에는 GitHub 빌드 출처 증명(build provenance attestation)도 포함됩니다. 이 기능이 추가되기 전에 게시된 릴리스에는 둘 다 없습니다.

```bash
sha256sum -c SHA256SUMS                           # 일부 zip만 다운로드한 경우 --ignore-missing 추가
gh attestation verify <zip> --repo BaaRai/ARTEX   # 이 저장소의 릴리스 워크플로에서 빌드되었는지 검증
```

Windows에서 검사할 수 있는 릴리스 ZIP의 경우, ZIP과 `SHA256SUMS`가 있는 디렉터리에서 PowerShell을 여세요:

```powershell
$zip = 'artex-<version>-windows-amd64.zip' # 다운로드한 정확한 에셋 파일명으로 교체
Get-FileHash -LiteralPath $zip -Algorithm SHA256
Get-Content -LiteralPath 'SHA256SUMS'
```

`Hash` 값을 `SHA256SUMS`에서 해당 정확한 파일명 옆에 있는 체크섬과 비교하세요(16진수 대소문자는 무관). 항목이 누락되었거나, 해시가 다르거나, 증명(attestation) 검증에 실패하면 조사가 완료될 때까지 해당 아카이브를 검증되지 않은 것으로 간주하세요.

[릴리스 워크플로](.github/workflows/release.yml)가 생성하는 체크섬과 증명은 해당 워크플로가 빌드한 ZIP 에셋을 대상으로 합니다. GitHub는 `ARTEX-main.zip` 및 릴리스 페이지의 "Source code (zip)", "Source code (tar.gz)"와 같은 소스 아카이브를 별도로 생성합니다. 브랜치 스냅샷은 브랜치가 진행됨에 따라 변경되며, 고정된 커밋의 아카이브라도 시간이 지남에 따라 압축된 바이트가 달라질 수 있습니다. [GitHub의 소스 아카이브 안내](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives)를 참조하세요.

**백신 소프트웨어가 다운로드 파일을 탐지(flag)한 경우**, 탐지된 파일 사용을 중단하고 격리되거나 제거된 파일을 그대로 두며 백신 보호 기능을 계속 활성화해 두세요. 체크섬 비교는 게시된 매니페스트와 아카이브를 대조하며, 검증된 증명은 빌드 출처를 입증합니다. 그럼에도 해당 탐지에 대해서는 별도의 평가가 필요합니다. Windows에서는 [보호 기록(Protection History)](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app) 페이지에서 경고 세부 정보를 확인할 수 있습니다. 침해가 의심되는 경우 [SECURITY.md](SECURITY.md#reporting-a-vulnerability)를 통해 비공개로 보고하세요. 정확한 다운로드 URL, 릴리스 태그 또는 커밋(알고 있는 경우), 탐지명, 시각, 보안 소프트웨어 및 시그니처 버전, 그리고 파일을 복원하지 않고도 이미 확보한 경우 SHA-256을 포함하세요. 보고하기 전에 민감한 정보는 가린(redact) 뒤 제출하세요.

### 옵션 4: 소스에서 단일 바이너리 빌드

Node.js >= 20.9(Node 22 LTS 권장, 프론트엔드는 Next.js 16 사용) 및 Go가 필요합니다. `./build.sh`가 사전에 Node 버전을 확인합니다.

```bash
cd web && npm ci && npm run build:static && cd ..
rm -rf server/webui/dist && mkdir -p server/webui && cp -r web/out server/webui/dist
CGO_ENABLED=0 go build -tags embedui -o artex ./cmd/artex
./start.sh
```

`-tags embedui`를 지정한 경우에만 프론트엔드가 바이너리에 내장됩니다.

### 옵션 5: 크로스 플랫폼 릴리스 아카이브

`build.sh`는 프론트엔드를 빌드하여 내장하고, 디버그 정보를 제거(strip)하며, 기본적으로 Linux amd64/arm64, macOS amd64/arm64 및 Windows amd64용 zip 파일을 생성합니다:

```bash
./build.sh --release
# 출력: dist/artex-<version>-*.zip

ARTEX_TARGETS=linux/amd64,windows/amd64 ./build.sh --release
./build.sh --target linux/amd64 --upx
```

UPX는 기본적으로 비활성화되어 있습니다. 자체 압축 해제 바이너리는 일부 커널, 가상화 환경 또는 보안 정책과 호환되지 않을 수 있습니다. 대상 런타임이 이를 지원하는지 확인한 후에만 `--upx`를 전달하세요.

---

## 설정

**데이터베이스** (`config.json`, `ARTEX_PG_DSN` 또는 `ARTEX_PG_*` 환경 변수 — [외부 PostgreSQL](#external-postgresql) 참조):

```json
{
  "database": {
    "host": "127.0.0.1", "port": 5432,
    "user": "artex", "password": "yourpass",
    "dbname": "artex", "sslmode": "disable"
  }
}
```

**LLM**: `export ANTHROPIC_API_KEY=sk-...`(또는 `OPENAI_API_KEY`)를 설정하거나, UI의 "LLM Configuration" 페이지에서 구성하세요. 이 페이지에서는 로컬 Ollama 서버를 키 없는 프로바이더(형식 "Ollama", 기본 Base URL `http://127.0.0.1:11434/v1`)로 추가할 수도 있습니다. 선택 사항: `ARTEX_LLM_PROVIDER` (`anthropic | openai | openai-responses | ollama | bedrock-gateway`), `ARTEX_LLM_MODEL`, `ARTEX_LLM_BASE_URL`, `ARTEX_LLM_PROXY`. 모델 목록 조회와 연결 테스트는 기본적으로 공인 주소에만 연결됩니다. 로컬 서버를 테스트하려면 정확한 `host:port`를 `ARTEX_LLM_PRIVATE_ENDPOINTS`에 추가하세요(쉼표로 구분, 예: `host.docker.internal:11434`). 자체 호스팅 모델에서 작업이 증명(proof)을 통해 완료될 수 있는지를 결정하는 4가지 설정에 대해서는 [docs/local-models.md](docs/local-models.md)를 참조하세요.

ARTEX가 저장하는 데이터와 이를 제거하는 방법에 대해서는 [LLM 데이터 보존](docs/llm-data-retention.md)을 참조하세요.

**Base URL 주의사항**: Anthropic 형식의 경우 호스트를 `/v1` **없이** 입력하세요(예: `https://api.anthropic.com`). ARTEX가 `/v1/messages`를 자동으로 붙입니다. OpenAI 형식 프로바이더는 `/chat/completions`(또는 `openai-responses`의 경우 `/responses`)를 붙이므로 Base URL이 `/v1`로 **끝나야** 합니다(예: `https://api.openai.com/v1`).

**Responses 추가 인자(Extra arguments)**: **OpenAI (Responses API)** 프로필의 경우 **Extra arguments (JSON)**에 JSON 객체를 입력하여 각 요청에 최상위 필드를 추가할 수 있습니다. ARTEX는 `store` 및 `prompt_cache_key`를 포함해 자신이 이미 제어하는 필드는 거부합니다. 예를 들어 `gpt-5.6-sol`을 사용하는 승인된 [Daybreak Blue](https://developers.openai.com/api/docs/guides/daybreak) 프로젝트는 `{"access_programs":{"cyber":"daybreak_blue"}}`를 입력할 수 있습니다. 연결된 가이드에서 모델과 access-program 값을 선택하세요. UI는 모델 이름으로부터 프로그램을 추론하지 않습니다. 프로필을 사용하기 전에 연결 테스트를 진행하세요.

**OpenAI 호환 게이트웨이**: OpenAI 스타일의 `/v1/chat/completions` 엔드포인트를 제공하는 모든 프로바이더는 별도의 전용 형식 없이 **OpenAI** 형식을 통해 작동합니다. **OpenAI** 형식으로 프로필을 생성하고, **Base URL**을 게이트웨이의 `/v1` 루트로 설정한 뒤, 키를 붙여넣고 *Model* 옆의 **↻** 버튼을 클릭하여 프로바이더의 카탈로그(`GET /v1/models`)를 불러와 모델을 선택하세요. 프로바이더가 나중에 추가하는 모델은 다음 새로고침 시 나타납니다. 예를 들어 `https://api.example.com/v1`의 게이트웨이는 해당 콘솔에서 발급받은 API 키를 사용합니다.

**Bedrock 게이트웨이**: Bedrock `InvokeModel` 및 `InvokeModelWithResponseStream` 경로를 노출하고 Bearer 토큰 인증을 수락하는 게이트웨이의 경우 System → LLM에서 **Bedrock gateway**를 선택하세요. 게이트웨이의 Base URL(예: `https://gateway.example.com/bedrock`), 전체 Bedrock 모델 ID, 그리고 **Bearer token**에 토큰을 입력하세요. 필요한 경우 **Custom gateway headers**에 한 줄에 하나씩 `Name: Value` 형식으로 정적 헤더를 입력하세요. ARTEX는 `/model/{model}/invoke`(또는 `/invoke-with-response-stream`)를 추가하고 `anthropic_version: bedrock-2023-05-31`을 전송하며 Bedrock의 바이너리 이벤트 스트림을 디코딩합니다. InvokeModel은 Anthropic 메시지 또는 OpenAI 채팅 완료(`choices[].message.content`, 추론 내용은 `message.reasoning`에 포함) 중 하나를 반환할 수 있습니다. ARTEX는 `chat.completion.chunk` 프레임으로 도착하는 경우를 포함하여 채팅 완료 응답을 동일한 메시지 형태로 변환합니다. 게이트웨이가 HTTP 400으로 Anthropic 요청 본문을 거부하면 ARTEX는 OpenAI 채팅 완료 본문으로 한 번 재시도하고 이후 요청에도 해당 형식을 유지합니다. 모델 ID는 수동으로 입력하세요. 이 게이트웨이 형식에는 모델 목록 조회 기능이 없습니다. 토큰과 커스텀 헤더 값은 데이터베이스에 암호화되어 저장되며 UI에서는 쓰기 전용(write-only)입니다. 게이트웨이 URL을 편집할 때는 저장된 자격 증명이 URL 변경만으로 다른 호스트로 전송되지 않도록 토큰을 다시 입력해야 합니다. 이 형식은 Bearer 인증 게이트웨이용이며, SigV4 자격 증명을 사용하는 직접 AWS Bedrock 연결은 지원되지 않습니다.

환경 변수 기반 설정을 위해서는 `ARTEX_LLM_PROVIDER=bedrock-gateway`, `ARTEX_LLM_BASE_URL`, `ARTEX_LLM_MODEL` 및 `ARTEX_LLM_API_KEY`를 설정하세요. 선택 사항인 `ARTEX_LLM_CUSTOM_HEADERS`는 동일한 줄바꿈 구분 `Name: Value` 형식을 사용합니다.

**작업 아카이브 스토리지**: 기본값은 로컬 디스크입니다. 콜드 작업 패키지를 S3 호환 버킷에 저장하고 검증 후 로컬 패키지 공간을 해제하려면 `ARTEX_ARCHIVE_STORAGE=s3`로 설정하세요. 기존 로컬 아카이브는 계속 사용할 수 있습니다. 구성, 권한, 무결성 검사, 임시 디스크 요구 사항 및 복구에 대해서는 [작업 아카이브 스토리지](docs/task-archive-storage.md)를 참조하세요.

**동시성(Concurrency)**: 작업당 워커 에이전트 수로, "System Settings"에서 설정합니다(기본값 3).

**신뢰할 수 없는 출력 경계(Untrusted-output boundary, 기본 활성화)**: 모델이 도구 결과를 지침이 아닌 데이터로 취급하도록 워커, 플래너, 채팅 및 메인 에이전트의 도구 결과가 논스(nonce) 태그가 붙은 마커 사이에 감싸집니다. 설정되지 않았거나 비어 있으면 경계가 활성화되며, 비활성화하려면 `ARTEX_UNTRUSTED_BOUNDARY=0`(또는 `false` / `off` / `no`)으로 설정하세요. 비용은 도구 결과당 약 154바이트와 시스템 노트 1건입니다.

**폴링 및 실패 루프**: 워커가 호출 사이에 대기를 두고 동일한 읽기 전용 Bash 또는 WebFetch 호출을 반복하면서 동일한 응답을 받으면 운영자 입력을 기다리며 일시 중지됩니다. 동일한 보호 장치는 `ExecuteExtraTool`(모든 지연 로드 커스텀 도구 및 모든 MCP 도구)과 직접 `mcp__…` 호출에도 적용됩니다. 시그니처는 도구 이름과 매개변수의 정규(canonical) JSON 지문(fingerprint)이므로 키 순서나 공백이 달라도 반복을 숨길 수 없으며, 래핑된 Bash 또는 WebFetch 호출은 해당 도구의 기존 규칙을 유지합니다. 기본적으로 응답이 변경되면 브라우저 읽기의 경우에도 새로운 연속 카운트가 시작됩니다. 자동 분류는 대기와 쓰기를 인식하기 위해 `mcp__<server>__<tool>`의 도구 부분만 사용합니다. `__`가 추가로 포함되면 경계가 모호해져 연속 카운트가 초기화됩니다. 쓰기(`click`, `type`, `fill`, `submit` 또는 HTTP `POST` / `PUT` / `PATCH` / `DELETE` 등)는 연속 카운트를 끊습니다. `SearchExtraTools`, `ask_operator`, `record_fact` 및 기타 플랫폼 도구도 연속 카운트를 계속 초기화합니다. 기본 반복 횟수는 3회입니다(`ARTEX_ANTIPOLL_REPEAT`, 정수 2–100; 미설정 또는 유효하지 않으면 3 유지).
응답 해시 없이 호출 시그니처만으로 추가 도구 읽기를 카운트하려면 `ARTEX_ANTIPOLL_EXTRA_RESPONSE_HASH=0`(또는 `false` / `off` / `no`)으로 설정하세요. 그렇지 않으면 응답이 일치해야 합니다.
`ARTEX_ANTIPOLL_EXTRA_TOOLS`는 `ExecuteExtraTool` 및 `mcp__…` 외부에서 실행되는 도구에 대해 `*`로 끝나는 접두사(`browser_*`) 또는 정확한 도구 이름을 쉼표로 구분해 나열하는 목록입니다.
자동 분류를 재정의하려면 전체 도구 이름을 쉼표로 구분하여 나열하세요. 이 목록들은 기본적으로 비어 있으며 대소문자를 구분하지 않고 와일드카드를 허용하지 않습니다. 직접 호출과 `ExecuteExtraTool` 내부의 도구 모두에 동일한 이름을 사용하세요. 별도의 `ARTEX_ANTIPOLL_EXTRA_TOOLS` 항목은 필요하지 않습니다.

```dotenv
ARTEX_ANTIPOLL_READ_TOOLS=mcp__foo__get_status
ARTEX_ANTIPOLL_WAIT_TOOLS=mcp__foo__wait
ARTEX_ANTIPOLL_MUTATE_TOOLS=mcp__foo__custom_action
```

읽기는 일반 응답 검사를 사용합니다. 대기는 `Sleep`과 같이 동작하여 `OK`나 빈 문자열을 포함한 결과라도 이전 읽기를 대체하지 않습니다. 쓰기는 연속 카운트를 초기화합니다. 하나의 이름이 여러 목록에 나타나면 쓰기가 대기보다 우선하고, 대기가 읽기보다 우선합니다. `Bash`, `WebFetch`, `Sleep` 및 `record_fact`, `knowledge_lookup` 같은 예약된 이름에 대한 고정 규칙은 여전히 적용됩니다.

별도의 실패 루프는 동일한 호출이 동일한 오류로 3회 실패하면 워커를 일시 중지하며(`ARTEX_FAILLOOP_REPEAT`, 동일한 기본값 및 범위), `ExecuteExtraTool` 또는 MCP 실패는 내부 도구 이름으로 카운트됩니다. 어느 설정도 Bash 또는 WebFetch 매칭 방식은 변경하지 않습니다.

**노이즈 프로필(Noise profile, 기본 비활성화)**: `ARTEX_NOISE_PROFILE`은 ARTEX가 대상(target)으로 보내는 요청(WebFetch, HTTP 커스텀 도구, 보강 프로브(enrich probe))의 속도를 조절합니다. 미설정 또는 `off`이면 기존 동작(제한 없음, 캐시 없음)을 유지합니다. `quiet` = 호스트당 2 req/s(버스트 4, 동시 진행 1), `balanced` = 5 req/s(버스트 10, 동시 진행 2), `aggressive` = 20 req/s(버스트 40, 동시 진행 4)입니다. 프로필을 설정하면 지터(jitter)를 추가하고, 429/503 응답 시 백오프하며(`Retry-After` 준수, 제한된 재시도, GET/HEAD/OPTIONS 전용), 진행 중인 동일한 GET 요청을 중복 제거하고 짧게 캐시하며(60/30/10초; POST/PUT/PATCH/DELETE는 캐시 안 함), 매분 호스트별 노이즈 로그 라인을 기록합니다. `ARTEX_TARGET_USER_AGENT`는 User-Agent가 없는 대상 요청에 User-Agent를 설정합니다. 트래픽 캡처가 켜져 있으면 프록시를 사용하는 Bash 명령(curl, wget, python-requests)도 동일한 속도와 지터로 호스트별 속도 조절을 받으며 동일한 호스트별 라인에 집계됩니다. 동시 진행 상한, 재시도 및 캐시는 ARTEX 자체 요청에만 적용됩니다. 이는 보안 경계가 아닌 최선 노력(best effort) 방식입니다. nmap과 같은 로우 스캐너나 프록시를 우회하는 명령(`--noproxy`, 프록시 변수 제거)은 속도 조절을 받지 않습니다. 캡처가 꺼져 있으면 Bash에서 실행된 어떤 명령도 속도 조절을 받지 않습니다. 저속 탐색(low-and-slow) 프롬프트 블록은 모든 경우에 속도 플래그를 제공합니다.
System settings의 **Target noise** 카드에서 재시작 없이 런타임에 프로필을 설정하고 호스트별 카운터를 확인할 수 있습니다. 한 번 저장되면 해당 설정이 `ARTEX_NOISE_PROFILE`보다 우선합니다.

**대상 백오프 및 무의미한 스윕(sterile sweeps) 차단(트래픽 캡처 시 기본 활성화)**: 노이즈 프로필과 무관하게, 프록시된 요청에 속도 제한(429, `Retry-After`가 포함된 503, 봇 차단)으로 응답하는 호스트에는 일시 중지(`Retry-After`, 최대 30초)가 적용된 후 한 번에 하나의 요청만 전송되며, 정상 응답이 돌아오면 다시 전체 속도로 복귀합니다. `ARTEX_TARGET_BACKOFF=off`로 이 기능을 끌 수 있습니다. 워커가 한 호스트의 다양한 경로에서 새로운 라우트 하나 없이 연속으로 400회 "not found" 응답을 받으면 Bash 결과에 해당 내용이 표시되며, 1600회에 도달하면 명령이 중지됩니다. 새로운 라우트가 발견되면 카운트가 다시 시작됩니다. 알 수 없는 모든 경로에 동일한 페이지로 응답하는 호스트도 "not found"로 간주됩니다. `ARTEX_NOT_FOUND_STORM`으로 400 임계값을 변경할 수 있으며, `off`로 설정하면 탐지가 꺼집니다.

**CTF / 랩 모드(작업별 옵트인)**: `"task_mode": "ctf"` 또는 작업 폼의 **CTF / lab**을 선택하면 사용자가 소유한 격리된 대상에 대한 단일 작업에 한해 프로덕션 대상용 속도 조절 규칙이 꺼집니다. 범위(Scope), 네트워크 정책, 자격 증명 처리 및 샌드박스는 그대로 유지됩니다. [docs/ctf-mode.md](docs/ctf-mode.md)를 참조하세요.

**도구 힌트(트래픽 캡처 시 기본 활성화)**: 워커가 Bash에서 컴파일된 도구가 정확히 수행하는 작업을 수동으로 실행하면 명령 결과에 해당 도구 이름이 안내됩니다. 하나의 엔드포인트에서 WAF가 3개의 서로 다른 요청을 거부하면(403/406) RawHTTP `waf_differential`을 안내하고, 하나의 변경되는 요청을 병렬로 여러 개 보내거나 `/redeem`, `/transfer` 같은 라우트로 3개의 변경되는 요청을 보내면 RaceHTTP를 안내하며, 하나의 요청에 수동으로 충돌하는 프레이밍(`Transfer-Encoding`과 `Content-Length`를 함께 사용하거나 둘 중 하나를 두 번 사용)을 작성하면 RawHTTP `desync_probe`를 안내합니다. 각 힌트는 의도당 한 번씩(WAF의 경우 엔드포인트당 한 번씩) 제공되며 명령을 중지시키지 않습니다. `ARTEX_BASH_PREEMPT_REPEAT=off`로 설정하면 루프 탐지와 함께 힌트가 꺼집니다.

**DNS 보강 이그레스(독자적 경계)**: 비동기 보강 엔진(enrichment engine)은 녹화 프록시를 거치지 않고 DNS에 직접 질의하므로, 구성된 HTTP 프록시가 이러한 조회를 전달하거나 숨기지 않습니다. `ARTEX_DNS_RESOLVERS`로 리졸버를 선택합니다. 미설정 시 배포 환경의 `/etc/resolv.conf`를 사용하고, `off`로 설정하면 DNS 보강을 비활성화하며, `IP`, `IP:port` 또는 `host:port` 항목을 쉼표로 구분해 나열하면 해당 리졸버로만 제한됩니다. 사용 가능한 리졸버가 없으면 공용 리졸버로 폴백하지 않고 보강이 비활성화된 상태로 유지됩니다.

**스캐너 User-Agent(작업별 옵트인)**는 방어자가 승인된 평가 작업과 요청을 연관 지어 식별할 수 있도록 지원되는 대상 요청에 일관된 ARTEX User-Agent를 추가합니다. [구성 및 WAF 트리아지 가이드](docs/scanner-user-agent.md)를 참조하세요.

**저속 탐색(Low-and-slow) 에이전트 가이드(기본 비활성화)**: 노이즈 프로필이 설정되면 플래너, 워커, 메인 에이전트 및 채팅 에이전트는 프로필의 호스트별 제한과 설치된 스캐너에 대한 정확한 속도/지연 플래그가 담긴 코드 소유 프롬프트 블록을 받습니다. 이 블록은 한 번에 하나의 호스트만 테스트하고, 429/503 시 백오프하며, 마감 시간을 맞추기 위해 속도를 높이지 않도록 지시합니다.

**실행 예산(Run budgets, 기본 비활성화)**: `ARTEX_TASK_BUDGET_TOKENS` / `ARTEX_TASK_BUDGET_TURNS`는 작업의 총 소비량(플래너 라운드 및 워커)을 제한하며, `ARTEX_INTENT_BUDGET_TOKENS` / `ARTEX_INTENT_BUDGET_TURNS`는 단일 워커 실행을 제한합니다. 미설정 또는 `0`은 무제한을 의미합니다. 남은 작업 예산이 예상 비용(완료된 워커들의 평균, 없으면 50,000 토큰 및 10 턴)을 충당할 수 없으면 워커가 시작되지 않습니다. 마무리 예비분(wrap-up reserve, 5%와 20,000 토큰 중 큰 값 및 2 턴)에 가까워지면 작업은 강제 마무리 단계에 진입합니다. 플래너가 요약과 최종 목표 판정을 작성하고, 워커는 결과 보고 작성만 수행할 수 있습니다. 이후 목표가 달성되었으면 `done`, 그렇지 않으면 `timeout`으로 종료됩니다. 일반 플래너 라운드는 남은 예산이 플래너 예상 비용과 다음 워커의 예상 비용을 모두 충당할 때만 시작됩니다. 소비량이 작업 예산과 예비분의 합을 초과하면 최종 플래너 라운드가 생략되고 작업은 최종 목표 판정 없이 종료됩니다(`timeout`).
실질적 하한선: 50,000 토큰 미만에서는 워커가 전혀 시작되지 않으며, 50,000~70,000 토큰에서는 보통 워커 1회 실행 후 마무리됩니다. 본격적인 탐색을 위해서는 70,000보다 훨씬 큰 값을 선택하세요. `llm_usage`의 planner, worker, judge 및 compactor 행은 재시작 후나 재개된 실행이 원장(ledger)을 드롭한 이후에도 원장이 생성될 때 상한에 다시 합산됩니다. 이미 마무리 예비분 범위 내에 있는 복원된 작업에는 추가 워커가 할당되지 않으며, 해당 예비분만 남은 상태로 실행이 마무리됩니다.
에이전트 도구(`set_goals`, `add_intent`)를 통한 자동 재개는 타임아웃됨(timed-out), 정리 중(settling) 및 예산 소진(budget-exhausted) 작업을 거부합니다. 실행 예산이 소진되지 않은 상태라면 콘솔이나 채팅에서 운영자가 수동으로 재개하는 것은 계속 작동합니다.
채팅, 목표 분해 및 부수적인 질문은 동일한 작업에 저장되지만 예산에는 산입되지 않습니다.
워커당 평균값은 복원되지 않으므로(사용량 행에 실행 경계가 없음), 이 프로세스에서 워커가 하나 완료될 때까지는 기본값으로 추정이 시작됩니다.

**월드 모델 사이드카(기본 비활성화)**: `ARTEX_JEPA_MODE`(`off | shadow | active`)를 사용하면 패널이 선택적 `artex-jepa` 사이드카에 요청하여 작업의 녹화 프록시가 캡처한 트래픽을 시크릿이 제거된 구조적 설명을 기반으로 점수화할 수 있습니다. 이는 절대 범위를 넓히거나 요청을 차단하지 않으며, 사이드카가 느리거나 응답이 없어도 작업을 차단하지 않습니다. 모델은 학습되지 않은 상태로 시작하므로 먼저 `ARTEX_JEPA_RECORD=true`로 전이(transitions)를 기록하여 학습시키거나 게시된 체크포인트를 다운로드하세요. `docker-compose.jepa.yml` 오버레이(또는 Helm의 `jepa.enabled`)로 시작할 수 있으며, [docs/jepa.md](docs/jepa.md)를 참조하세요.

**공통 플래그**: `./start.sh -addr :8787 -proxy :8788` (`-addr` 프론트엔드/API, `-proxy` 트래픽 녹화 프록시).

### 외부 PostgreSQL

ARTEX는 이미 외부 PostgreSQL 16+ 인스턴스를 지원하며, `docker-compose.yml`의 `postgres` 서비스는 기본 번들일 뿐입니다. 데이터베이스는 시작 시점의 구성이자 시스템의 단일 진실 공급원(single source of truth)이므로 UI에 런타임 데이터베이스 전환기가 없습니다. 다른 인스턴스를 가리키려면 환경 변수를 변경하고 서버를 재시작하세요.

전체 연결 문자열 또는 개별 항목 중 하나로 연결을 구성하세요:

- **`ARTEX_PG_DSN`**: 전체 PostgreSQL 연결 URL(예: `postgres://artex:pass@db.example.internal:5432/artex?sslmode=require`). 설정하면 `ARTEX_PG_*` 변수보다 우선하며, 사용자 이름이나 비밀번호에 포함된 URL 특수 문자를 퍼센트 인코딩할 책임은 사용자에게 있습니다.
- **`ARTEX_PG_*` 개별 항목** (비밀번호에 `/`, `?`, `%`, `@`, `:` 또는 공백이 포함된 경우 권장 — ARTEX가 사용자와 비밀번호를 퍼센트 인코딩하고 시작 시 환경에서 `ARTEX_PG_PASSWORD`를 제거합니다):
  - `ARTEX_PG_HOST` — PostgreSQL 호스트
  - `ARTEX_PG_PORT` — PostgreSQL 포트(기본값 `5432`)
  - `ARTEX_PG_USER` — 데이터베이스 사용자
  - `ARTEX_PG_PASSWORD` — 데이터베이스 비밀번호(URL 인코딩되지 않은 원본 값)
  - `ARTEX_PG_DBNAME` — 데이터베이스 이름
  - `ARTEX_PG_SSLMODE` — TLS 모드(`disable`, `require`, `verify-ca`, `verify-full`)

#### 번들 `postgres` 서비스 없이 Compose 사용

Docker Compose로 외부 PostgreSQL 서버에 연결해 ARTEX를 실행하려면 `docker-compose.yml`에서 `postgres` 서비스, `depends_on` 블록 및 `pgdata` 볼륨을 제거하고 `artex`가 해당 데이터베이스를 가리키도록 설정하세요:

```yaml
services:
  artex:
    image: ghcr.io/baarai/artex:latest
    security_opt:
      - "no-new-privileges:true"
    environment:
      # 옵션 A: 개별 항목 (권장; 특수 문자를 퍼센트 인코딩함)
      ARTEX_PG_HOST: ${ARTEX_PG_HOST:?Set ARTEX_PG_HOST in .env}
      ARTEX_PG_PORT: ${ARTEX_PG_PORT:-5432}
      ARTEX_PG_USER: ${ARTEX_PG_USER:-artex}
      ARTEX_PG_PASSWORD: ${ARTEX_PG_PASSWORD:?Set ARTEX_PG_PASSWORD in .env}
      ARTEX_PG_DBNAME: ${ARTEX_PG_DBNAME:-artex}
      ARTEX_PG_SSLMODE: ${ARTEX_PG_SSLMODE:-require}
      # 옵션 B: 전체 DSN (설정 시 ARTEX_PG_*를 재정의함)
      # ARTEX_PG_DSN: ${ARTEX_PG_DSN}
      ARTEX_JWT_KEY_DIR: /app/keys
    ports:
      - "${ARTEX_BIND_ADDR:-127.0.0.1}:8787:8787"
      - "127.0.0.1:8788:8788"
    volumes:
      - ./data:/app/data
      - ./keys:/app/keys
    restart: unless-stopped
```

#### 로컬 디스크 사용량 (`data/`)

PostgreSQL을 외부 호스트로 옮기더라도 런타임 `data/` 디렉터리가 로컬 디스크에서 벗어나는 것은 **아닙니다**. `data/`는 여전히 디스크로 스필(spill)된 HTTP/TCP 트래픽 블롭(`data/traffic/_blobs`), LLM 트랜스크립트, 작업용 파일 및 로컬 작업 아카이브를 저장하므로, `data/`가 작은 볼륨에 있으면 부하가 큰 워크로드가 호스트 디스크를 가득 채울 수 있습니다. `data/`를 충분한 크기의 볼륨에 마운트하고, 콜드 작업 아카이브를 오브젝트 스토리지로 오프로드하려면 `ARTEX_ARCHIVE_STORAGE=s3`([작업 아카이브 스토리지](docs/task-archive-storage.md) 참조) 설정을 고려하세요.

### 리버스 프록시 배포 (HTTPS / 443 포트만 노출)

프론트엔드, API, SSE 스트림은 모두 8787 포트를 공유하며(바이너리는 기본적으로 `127.0.0.1:8787`에서 수신 대기하고, Docker 컨테이너는 `127.0.0.1`에 게시됨), 액티비티 스트림은 기본적으로 동일 출처(same-origin)이므로 **`NEXT_PUBLIC_SSE_BASE`가 필요하지 않습니다**. 443 포트만 노출하고 8787 포트는 내부에만 유지하세요.

SSE는 지속적인 푸시가 이루어지는 장기 연결을 유지하므로, 프록시에서 **반드시 버퍼링을 비활성화**해야 합니다. 그렇지 않으면 브라우저가 연결되더라도 이벤트를 수신하지 못합니다.

먼저 일반 HTTP를 리다이렉트하여 북마크된 `http://` URL이 암호화되지 않은 상태로 앱에 도달하지 않도록 합니다:

```nginx
server {
    listen 80;
    server_name your.domain.com;
    return 301 https://$host$request_uri;
}
```

다음으로 TLS 서버를 설정합니다:

```nginx
server {
    listen 443 ssl;
    server_name your.domain.com;
    # ssl_certificate / ssl_certificate_key ...

    location / {
        # 512 MiB combined file limit plus 1 MiB of multipart metadata.
        client_max_body_size 513m;
        proxy_request_buffering off;

        proxy_pass http://127.0.0.1:8787;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # SSE essentials: buffering off, long timeouts, HTTP/1.1
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

**프록시 뒤에서의 로그인 속도 제한(Rate Limit)**: 로그인은 클라이언트 IP당 분당 10회 시도를 허용합니다. 프록시 뒤에서는 모든 요청이 프록시의 주소에서 오기 때문에 추가 설정이 없으면 모든 사용자가 하나의 허용량을 공유하게 되며, 공격자가 로그인을 10회 실패하면 관리자를 포함한 모든 사용자가 최대 15분 동안 차단됩니다. `X-Forwarded-For` 설정을 유지하고, `ARTEX_TRUSTED_PROXIES`(쉼표로 구분된 CIDR 목록, 기본값은 비어 있음)를 ARTEX가 프록시 연결을 수신하는 주소로 설정하세요:

- **nginx와 ARTEX가 모두 호스트에 있는 경우**(바이너리, `./start.sh`): 피어(peer) 주소는 `127.0.0.1`이므로 `ARTEX_TRUSTED_PROXIES=127.0.0.1/32`로 ARTEX를 시작하세요.
- **nginx는 호스트에 있고 ARTEX는 Docker에 있는 경우**(`docker-compose.yml`): 연결은 `127.0.0.1`이 아니라 Docker 브리지 게이트웨이(`172.x` 주소)에서 컨테이너로 들어옵니다. `docker network inspect artex_default --format '{{(index .IPAM.Config 0).Gateway}}'`(네트워크 이름은 `<프로젝트 디렉터리>_default`)로 주소를 확인한 뒤 `.env`에 `ARTEX_TRUSTED_PROXIES=<gateway>/32`를 추가하고 `docker compose up -d`를 실행하세요.

해당 목록에 있는 피어의 경우, ARTEX는 `X-Forwarded-For`를 오른쪽부터 읽어 신뢰할 수 있는 프록시가 아닌 첫 번째 주소를 클라이언트 주소로 사용하며, 목록에 없는 피어에서 온 헤더는 무시합니다. 직접 운영하는 프록시만 신뢰하세요. 신뢰된 피어는 어떤 클라이언트 주소든 주장할 수 있습니다.

**보안 헤더**: 모든 응답에는 `X-Content-Type-Options: nosniff`, 동일 출처 리퍼러 정책(same-origin referrer policy), `frame-ancestors 'self'` CSP가 포함되며, 콘솔 문서에는 추가로 `Permissions-Policy` 및 COOP/CORP 헤더가 부여됩니다. `Strict-Transport-Security`는 요청이 HTTPS임이 확인된 경우(TLS를 통한 직접 연결 또는 신뢰된 프록시로부터 전달된 `X-Forwarded-Proto: https`)에만 전송됩니다. 위와 동일한 목록이 이를 활성화하므로, 앞에 nginx를 둔 경우 `ARTEX_TRUSTED_PROXIES`를 설정하면 443 서버가 HSTS 헤더와 함께 응답합니다.

**콘솔 임베딩**: 컨트롤 플레인이 iframe 안에 콘솔을 표시할 수 있도록 하려면 `ARTEX_FRAME_ANCESTORS`를 쉼표로 구분된 HTTPS 상위 출처 목록(예: `https://console.example.com`)으로 설정하세요. 목록이 비어 있지 않으면 CSP `frame-ancestors`에 해당 출처들이 포함되고 `X-Frame-Options`는 생략됩니다. 비어 있는 경우(기본값)에는 `frame-ancestors 'self'`와 `X-Frame-Options: SAMEORIGIN`이 유지됩니다. 반드시 직접 제어하는 출처만 나열하세요. 나열된 출처의 페이지는 로그인된 운영자의 세션으로 콘솔을 프레이밍할 수 있습니다. 일반 HTTP는 허용되지 않습니다(CSP가 HTTPS 업그레이드도 함께 매칭하기 때문).

> 페이지와 다른 출처(예: 전용 서브도메인)에서 SSE를 사용해야 하는 경우에만 **빌드 시점**에 `NEXT_PUBLIC_SSE_BASE`를 설정하세요(`next build` 시 정적 번들에 구워지므로 컨테이너 런타임에 설정해도 적용되지 않습니다).

---

## 운영

### 빈 도구 호출(empty tool call) 문제 해결

작업의 세션 트랜스크립트에서 문제가 발생한 도구 호출을 펼친 뒤 **Command**와 **Output**을 비교하세요. `UNTRUSTED_OUTPUT` 마커는 도구 출력의 경계를 식별하기 위한 것으로 정상 동작이며, 문제 해결 중에도 활성 상태로 유지해야 합니다.

- **Command가 `{}`로 표시되는 경우:** 기록된 도구 입력이 빈 JSON 객체입니다. 명령어가 필요한 도구의 경우 명령어 인자가 누락되었음을 의미합니다. 어떤 모델과 버전이 해당 호출을 생성했는지 확인하세요.
- **Command가 `(empty)` 또는 `(failed to load)`로 표시되는 경우:** 트랜스크립트에 표시할 입력 세부 정보가 없거나 불러오지 못한 것입니다. 세션 레코드에 명령어가 포함되어 있다면 보고 시 해당 불일치를 함께 포함하세요.
- **Output이 `[]`로 표시되는 경우:** 기록된 결과 본문입니다. 실제로 무엇이 실행되었는지 결론을 내리기 전에 해당 행의 성공/실패 표시와 입력을 별도로 확인하세요.

반복적으로 발생하는 문제의 경우 ARTEX 버전 또는 커밋, 모델과 버전, 그리고 문제가 된 입력 및 결과의 민감 정보가 제거된 발췌본을 공유해 주세요. 공유하기 전에 자격 증명, 대상 데이터 및 기타 민감한 내용을 반드시 제거하세요.

### 공개된 보안 권고 검토

CVE 및 GHSA 검토 워크플로는 [공개된 보안 권고 검토](docs/operator-advisory-review.md)를 참조하세요.

### 백업

`scripts/backup.sh`는 타임스탬프가 포함된 출력 및 보관 주기 관리(rotation)와 함께 Postgres 데이터베이스(및 선택적으로 데이터 디렉터리)를 덤프합니다:

```bash
scripts/backup.sh --with-data          # db dump + host data/ archive, keep 14
scripts/backup.sh --keep 7             # db only, keep 7
```

> **`docker-compose.desktop.yml`(네임드 볼륨) 사용 시:** `--with-data`는 Docker가 관리하는 `data` 볼륨이 아니라 호스트의 `./data` 디렉터리를 아카이브합니다. `docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp artex:/app/data ./data`(GHCR의 경우 `-f docker-compose.ghcr.yml -f docker-compose.desktop.yml` 사용)를 통해 네임드 볼륨을 직접 백업하거나, `docker run --rm -v <project>_data:/from:ro -v "$PWD/backups":/to alpine tar -czf /to/artex-data.tar.gz -C /from .` 명령으로 아카이브하세요(여기서 `<project>_data`는 Compose 프로젝트의 `data` 볼륨이며, `docker compose -f docker-compose.yml -f docker-compose.desktop.yml config --volumes` 및 `docker volume ls`로 볼륨 이름을 확인하고, 프로젝트의 `keys` 볼륨도 동일한 방식으로 백업하세요).

`postgres` 서비스가 실행 중이고 대상 데이터베이스가 비어 있는 상태에서 덤프를 복원합니다:

```bash
gunzip -c backups/artex-db-<timestamp>.sql.gz | docker compose exec -T postgres \
  sh -c 'exec psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

저장된 비밀 정보(LLM API 키, 프록시 및 게이트웨이 커스텀 헤더, MCP 환경 변수, 작업 자격 증명, 알림 채널 설정, 채팅 봇 토큰, Brave/Tavily 검색 키, 웹 검색 및 전역 프록시, 커스텀 도구의 실행 명세, 캡처 프록시 재작성 규칙)는 최초 시작 시 `jwt.key` 옆에 생성되는 `keys/secret.key`(권한 모드 0600)의 키를 사용하여 데이터베이스에 암호화되어 저장됩니다. **해당 키가 없는 데이터베이스 백업만으로는 이러한 비밀 정보를 복원할 수 없으므로**, 덤프와 함께 `keys/`도 별도로 백업하세요. 영구 디스크가 없는 배포 환경에서는 `ARTEX_SECRET_KEY`(32바이트, base64 또는 hex, 예: `openssl rand -base64 32`)를 설정하세요. 데이터베이스에 암호화된 비밀 정보가 있는데 사용할 수 있는 키가 없으면 ARTEX는 시작을 거부합니다.

일일 cron 예시 (03:20, 운영자 crontab):

```
20 3 * * * cd /path/to/ARTEX && scripts/backup.sh --with-data >> backups/backup.log 2>&1
```

### 업데이트 및 업그레이드

> 업그레이드는 프로그램만 교체하며 데이터는 전혀 건드리지 않습니다. Postgres 볼륨 `pgdata`, `./data`(트래픽 인덱스, 작업 파일, 트랜스크립트), `./keys`(`jwt.key`, `secret.key`), `./skills`는 모두 보존됩니다. **수동 데이터베이스 작업은 필요하지 않습니다.** 매 시작 시 ARTEX는 내장된 `schema.sql` 베이스라인을 적용한 다음 [대기 중인 마이그레이션](docs/ARCHITECTURE.md#database-migrations)을 의존성 순서대로 각각의 트랜잭션 안에서 실행합니다. 새 바이너리를 재시작하는 것이 곧 업그레이드입니다. 업그레이드 전에 `./data`, `keys/` 및 데이터베이스를 백업하세요.

> **[Docker Desktop 오버레이](#docker-desktop-on-windows-and-macos)(Windows/macOS)**에서는 `data`, `keys`, `skills`가 호스트 디렉터리가 아닌 네임드 볼륨입니다. `data`와 `keys`는 업그레이드 시 동일하게 유지되지만, `skills` 볼륨은 처음 생성될 때만 이미지에서 시딩(seed)되므로 새 이미지의 업데이트된 내장 스킬이 기존 볼륨에 반영되지 않습니다. 업그레이드 후에는 로컬 체크아웃에서 `docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp ./skills/. artex:/app/skills`로 갱신하거나, 체크아웃이 없는 GHCR 설치 환경에서는 먼저 스택을 중지(`docker compose -f docker-compose.ghcr.yml -f docker-compose.desktop.yml down`, 로컬 빌드의 경우 `-f docker-compose.yml`)한 뒤 볼륨을 제거(`docker volume rm <project>_skills`, `docker compose ... config --volumes` / `docker volume ls`로 프로젝트 볼륨 이름 확인)하여 다음 시작 시 새 이미지의 내장 스킬이 다시 시딩되도록 하세요(또는 커스텀 스킬용 호스트 디렉터리를 바인드 마운트할 수도 있습니다).

**업데이트 배너 (선택적 활성화, 기본값 비활성화)**: `ARTEX_UPDATE_CHECK=1`로 ARTEX를 시작하면 공개 GitHub Releases API에 최신 태그를 최대 24시간에 한 번씩 조회합니다(메모리에 캐시되며, 실패한 확인은 해당 시간 창 내에서 재시도하지 않습니다). 새 릴리스가 있으면 웹 UI에 Releases로 연결되는 닫기 가능한 배너가 표시됩니다. 요청에는 `User-Agent: artex-update-check`만 전송됩니다. 설정하지 않으면 ARTEX는 업데이트 요청을 보내지 않고 배너도 표시하지 않습니다.

#### 2026-10-23 이전에 생성한 클론에서 업그레이드하기

커밋 메타데이터에서 개인 이메일 주소를 제거하기 위해 해당 날짜에 저장소 히스토리가 재작성되었습니다. 그 이전에 생성된 클론은 fast-forward 병합이 불가능하며, 이제 `./update.sh`는 오래된 코드를 조용히 다시 빌드하는 대신 중단됩니다. 한 번 복구한 후에는 정상적으로 업그레이드할 수 있습니다:

```bash
git stash                 # only if you have local changes
git fetch origin
git reset --hard origin/main
git stash pop             # only if you stashed
```

데이터는 영향을 받지 않습니다. `./data`, `pgdata` 볼륨 및 `./skills`는 git 히스토리에 포함되지 않습니다.

#### 방법 1: 원클릭 업데이트 스크립트

```bash
cd ARTEX
./update.sh
```

이 스크립트는 선택적으로 `git pull`을 실행한 뒤, **① Docker 업데이트**(패널, 러너 및 샌드박스 이미지를 다시 빌드한 다음 `artex` 및 `artex-runner` 재생성) 또는 **② 로컬 빌드 업데이트**(프론트엔드 정적 에셋을 다시 빌드한 다음 `./artex` 재컴파일; 적용하려면 프로세스를 재시작해야 함) 중 하나를 제공합니다.

#### 방법 2: Docker (Compose 또는 GHCR 이미지)

```bash
cd ARTEX
git pull
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d artex artex-runner
docker image prune -f            # optional
```

`--profile build-only` 빌드는 `./update.sh`와 마찬가지로 작업별 샌드박스 이미지를 체크아웃과 최신 상태로 유지합니다. 이를 생략하면 `Dockerfile.worker` 또는 `Dockerfile.egress-proxy`가 변경된 pull 이후에도 실행 중인 스택이 이전 이미지를 사용하게 됩니다(#900).

사전 빌드된 `ghcr.io/baarai/artex` 컨테이너를 직접 실행 중인 경우 새 태그(`docker pull ghcr.io/baarai/artex:latest` 또는 고정된 `:v<version>`)를 pull하고 동일한 `/app/data` 및 `/app/keys` 마운트로 컨테이너를 재생성하세요. 사전 빌드된 Compose 스택을 실행 중인 경우 업데이트 방법은 다음과 같습니다:

```bash
docker compose -f docker-compose.ghcr.yml --profile build-only pull
docker compose -f docker-compose.ghcr.yml up -d
```

#### 방법 3: 사전 빌드된 바이너리

새 zip 파일을 다운로드하고 기존 프로세스를 중지한 뒤 `artex`와 `skills/`를 덮어쓰고(`config.json` 및 `data/`는 유지), 재시작합니다:

```bash
cp -r <extracted dir>/skills ./ && cp <extracted dir>/artex ./
./start.sh
```

#### 방법 4: 소스에서 빌드

```bash
git pull
cd web && npm ci && npm run build:static && cd ..
rm -rf server/webui/dist && mkdir -p server/webui && cp -r web/out server/webui/dist
CGO_ENABLED=0 go build -tags embedui -o artex ./cmd/artex
# restart ./start.sh
```

---

## 개발

```bash
./dev.sh    # backend(:8787) + traffic proxy(:8788) + frontend next dev(:5173) → http://localhost:5173
```

- 백엔드: `go run ./cmd/artex` (`-tags embedui` 없이는 프론트엔드가 내장되지 않음)
- 프론트엔드: `cd web && npm run dev` (`/api`는 백엔드로 리버스 프록시되며 핫 리로드 지원)
- 테스트: `go test ./...`
- 로컬에서 빠른 CI 검사 재현: `./scripts/verify.sh` (`-race` 및 정적 웹 빌드를 포함하려면 `--full` 추가, `govulncheck`를 실행하려면 `--security` 추가)
- 보안 스캔: `govulncheck`를 설치하고 `./scripts/verify.sh --security` 실행 (CI는 모든 push 및 pull request마다 이를 실행함)
- 목업 미리보기(백엔드 불필요): `cd web && NEXT_PUBLIC_MOCK=1 npm run dev`

---

## 아키텍처

ARTEX는 **LLM 멀티 에이전트 기반 자율 침투 테스트 시스템**으로, Go 모놀리식 백엔드(Next.js UI 내장)와 PostgreSQL로 구성됩니다. 에이전트 기능은 [`norma`](https://github.com/Autumn-27/norma) SDK(`agentcore` / `tool` / `permission` / `harness` / `memory` / `transcript`)에서 제공됩니다. 핵심에는 **이중 그래프 아키텍처(dual-graph architecture)**가 있으며, **워커 간 프로세스 수준 정보 교환**과 **플래너의 다중 라운드 공유 할 일 목록(shared todolist)**이라는 두 가지 자율성 메커니즘을 결합합니다.

```mermaid
flowchart TB
  subgraph FE["프론트엔드 Next.js (go:embed 내장 단일 바이너리)"]
    UI["대시보드 · 작업 · 자산 · 커버리지 그래프 · 트래픽 · 워크스페이스 · 시스템 설정"]
  end
  subgraph SRV["server (Go net/http)"]
    API["REST /api/*  JWT 인증  SSE"]
    ENG["engine 스케줄링 루프"]
    MGR["Manager  작업/엔진/스토어 라이프사이클"]
  end
  subgraph AG["agent (norma SDK)"]
    GO["goals  목표 분해 + 범위 추출"]
    PL["planner  플래너 (단일 인텐트 생성기)"]
    WK["worker  실행기 ×N"]
    MA["mainagent  휴먼 인 더 루프"]
  end
  subgraph DB["PostgreSQL"]
    AGRAPH["자산 그래프  assets / companies / task_scope"]
    EGRAPH["탐색 그래프  exploration_nodes / anchors / activity"]
  end
  subgraph SUB["지원 하위 시스템"]
    PROXY["트래픽 기록 프록시  MITM + CA 추적"]
    GUARD["guard / intercept  도구 승인 게이트"]
    ENR["enrich  DNS / HTTP 비동기 보강"]
    EXT["MCP · skills · memory · report"]
  end

  UI -->|HTTP| API
  API --> MGR --> ENG
  ENG --> PL
  ENG --> WK
  API --> MA
  API --> GO
  PL --> DB
  WK --> DB
  MA --> DB
  GO --> DB
  WK -->|"Bash / HTTP 전체 추적"| PROXY
  WK --> GUARD
  WK --> ENR
  PL -.-> EXT
  WK -.-> EXT
  MA -.-> EXT
```

| 계층 | 역할 |
| --- | --- |
| **Frontend** | `go:embed`로 내장된 Next.js 정적 내보내기; 작업, 자산, 탐색 및 커버리지 그래프, 트래픽, 휴먼 인 더 루프(human-in-the-loop) 채팅 |
| **server** | `net/http` 라우팅, JWT 인증, SSE; `Manager`가 작업, 엔진 및 DB 스토어를 소유 |
| **engine** | 작업당 1개의 `plannerLoop` + N개의 워커 고루틴; 인텐트 점유(intent claiming), 타임아웃/일시 중지/드레인(drain) |
| **agent** | goals / planner / worker / mainagent; `ToolSet`이 이중 그래프를 LLM 도구로 노출 |
| **db** | PostgreSQL 영속성 (`pgx`); 시작 시 내장 스키마 및 마이그레이션 적용 |
| **Supporting** | 기록용 MITM 프록시, 승인 게이트, 비동기 보강(enrichment), MCP/skills/memory/report |

코드 수준의 상세 맵(실행 흐름, 신뢰 경계, 설계 결정)은 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)를, 시작 절차, 설정 우선순위, 백업 및 키 로테이션은 [docs/OPS.md](docs/OPS.md)를 참조하세요.

---

## 보안

취약점은 GitHub Security Advisories를 통해 비공개로 제보해 주세요. 자세한 내용은 [SECURITY.md](SECURITY.md)를 참조하세요.

운영 보안 특성:

- **저장 데이터 암호화(Secrets at rest)**: LLM 키/프록시/게이트웨이 헤더, MCP 환경 변수, 작업 자격 증명, 알림 설정, 채팅 봇 토큰, 검색 키, 프록시, 커스텀 도구 실행 명세, 캡처 프록시 재작성 규칙 및 트래픽 증거 스냅샷은 `keys/secret.key`(또는 `ARTEX_SECRET_KEY`)를 사용하여 AES-256-GCM으로 암호화됩니다. 암호화된 데이터가 존재하는데 사용 가능한 키가 없으면 ARTEX는 시작을 거부합니다.
- **최초 실행 소유권 확인(First-run claim)**: `/setup`은 시작 시 출력되는 일회성 토큰이 필요하며, UI는 기본적으로 `127.0.0.1`에 바인딩됩니다.
- **로그인 보호**: 클라이언트 IP당 분당 10회 시도로 제한되며, 리버스 프록시 뒤에서 정확한 클라이언트 식별을 위해 `ARTEX_TRUSTED_PROXIES`를 지원합니다.
- **신뢰할 수 없는 도구 출력**: 기본적으로 모든 에이전트에게 데이터로 프레이밍됩니다(프롬프트 인젝션 경계).
- **릴리스 무결성**: 릴리스 아카이브에 대해 SHA-256 체크섬, CycloneDX SBOM 및 GitHub 빌드 출처 증명(provenance attestations)을 제공합니다.

---

## 프로젝트 소개

이 저장소는 원래 [Autumn-27](https://github.com/Autumn-27)이 만든 ARTEX의 활발히 유지보수되는 커뮤니티 후속 프로젝트입니다. 동일한 AGPL-3.0 라이선스 하에 독자적인 기능과 수정 사항을 추가하며 원본에서 분기되어 개발되고 있으며, 변경 내역은 [CHANGELOG.md](CHANGELOG.md)에 기록됩니다. 원본 저장소는 더 이상 공개되지 않으므로 위 링크는 원작자 프로필로 연결됩니다.

---

---

## 방어 · 탐지 팩 (Defense & Detection Pack)

블루팀/방어·모니터링 학습을 위해 [`jiwoochris/artex-global`](https://github.com/jiwoochris/artex-global) (AGPL-3.0)에서 추출·이식한 방어 전용 탐지 규칙과 한국어 문서입니다.

* **[방어 · 탐지 가이드 (`docs/defense-ko.md`)](docs/defense-ko.md)** ([English](docs/defense-en.md)) — ARTEX 실행 흔적 식별, SIEM 상관 탐지 전략, 방어 체크리스트
* **[탐지 규칙 팩 (`detections/README.ko.md`)](detections/README.ko.md)** — Sigma 원자/상관 규칙 9종(`detections/sigma/`), Suricata IDS 규칙(`detections/suricata/artex.rules`), MITRE ATT&CK Navigator 레이어(`detections/attack/`), IoC 지표 CSV/MISP(`detections/indicators/`), 호스트 포렌식 트리아지 스크립트(`detections/triage/artex_host_triage.py`)
* **[취약점 트래픽 증거 가이드 (`docs/finding-traffic-evidence-ko.md`)](docs/finding-traffic-evidence-ko.md)** ([English](docs/finding-traffic-evidence-en.md))

## 참고 자료 및 선행 프로젝트

- [Cairn](https://github.com/oritera/Cairn)
- 승인 세부 정보 UI는 [AegisHook](https://github.com/RuoJi6/AegisHook)에서 영감을 받았습니다.

---

## 라이선스 및 면책 조항

### 오픈 소스 라이선스

이 프로젝트는 **GNU Affero General Public License v3.0 (AGPL-3.0)**에 따라 라이선스가 부여됩니다. 전체 약관은 [LICENSE](LICENSE) 파일을 참조하세요.

누구나 이 프로젝트를 사용, 수정 및 배포할 수 있지만, **파생 저작물 역시 반드시 AGPL-3.0으로 오픈 소스로 공개해야 합니다**. 특히 **이 프로젝트를 수정하여 네트워크를 통해 사용자에게 제공하는 경우(예: 온라인 서비스 형태), 해당 전체 소스 코드를 그 사용자들에게도 제공해야 합니다**.

> **중요**: 오픈 소스 라이선스는 소프트웨어의 사용 방식을 제한하지 않습니다. 아래의 사용 제한 및 면책 조항은 메인테이너가 추가로 정한 약관입니다.

**ARTEX는 공격적 보안(offensive-security) 도구입니다. 직접 소유한 시스템 또는 명시적으로 테스트를 허가받은 시스템(자체 연구실, 소속 조직의 자산, 또는 버그 바운티/취약점 공개 프로그램의 공개된 범위 및 교전 규칙 내 대상)에 대해서만 사용하세요. 허가 없는 모든 사용은 본 약관을 위반하는 것입니다.**

### 허용된 사용

- 이 프로젝트의 소스 코드를 읽고, 학습하며, 연구하는 행위;
- 직접 소유한 시스템이나 격리된 연구실 환경에서 실행하는 행위;
- 허가된 버그 바운티 / 취약점 공개 대상에 대해 공개된 범위 및 교전 규칙 내에서 실행하는 행위;
- 학술 연구 및 코드 리뷰.

### 금지된 행위

- 소유자의 명시적인 허가 없이 웹사이트, 온라인 서비스 또는 네트워크 시스템을 스캔, 프로빙, 익스플로잇 또는 공격하는 행위;
- 프로그램의 공개된 범위를 벗어나거나 교전 규칙을 위반하여 테스트하는 행위;
- 불법 침입, 데이터 절취, 갈취, 서비스 거부(DoS) 또는 기타 파괴적이거나 범죄적인 활동;
- 거주 국가 또는 지역의 법률 및 규정을 위반하는 모든 사용.

### 준법 책임

사용자는 사이버 보안, 데이터 보호 및 컴퓨터 범죄와 관련하여 거주 국가 또는 지역의 모든 법률과 규정을 준수해야 합니다. **이 도구의 사용으로 인해 발생하는 모든 법적 책임과 결과는 사용자가 부담합니다.**

### 면책 조항

이 프로젝트는 어떠한 명시적 또는 묵시적 보증 없이 "있는 그대로(as is)" 제공됩니다. 작성자 및 기여자는 이 도구의 사용(올바른 사용 여부와 무관함)으로 인해 발생한 직접적 또는 간접적 손실, 데이터 손실, 시스템 손상 또는 법적 분쟁에 대해 책임을 지지 않습니다. **이 프로젝트를 다운로드, 설치 또는 사용하는 것은 위의 모든 약관을 읽고 이해했으며 이에 동의했음을 의미합니다.**

## 컨테이너 샌드박스 (`ARTEX_SANDBOX=required` 기본값)

> **호환성이 깨지는 변경(Breaking change):** `ARTEX_SANDBOX`의 기본값은 `required`입니다. 에이전트 명령어(`Bash`, 셸, 커스텀 명령어/스크립트 도구)는 패널 컨테이너가 아니라 `artex-runner`를 통해 작업별 일회용 `artex-worker` 컨테이너 내부에서 실행됩니다. `artex-runner`를 사용할 수 없는 경우 ARTEX는 작업 시작을 거부하고 실행 중인 작업을 로컬 폴백 없이 일시 중지합니다. 로컬 개발을 위해 명시적으로 비활성화하려면 `ARTEX_SANDBOX=off`로 설정하세요(시작 시 눈에 띄는 경고 배너를 로깅하고 각 작업의 이벤트 로그에 `sandbox=off`를 기록합니다).

러너(runner), 워커(worker) 및 프록시 서비스는 `docker-compose.yml`과 GHCR Compose 파일에 포함되어 있습니다. `install.sh` 및 `update.sh`가 `ARTEX_RUNNER_TOKEN`을 생성하고 세 가지 이미지를 빌드합니다:

```bash
./install.sh          # first install
./update.sh           # existing checkout
```

소스 체크아웃에서 수동으로 설정하는 경우:

```bash
# Set ARTEX_RUNNER_TOKEN in .env once: paste after ARTEX_RUNNER_TOKEN= what the
# next command prints. Compose runs no command it finds in .env.
openssl rand -hex 32
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
```

`.env` 파일에 `ARTEX_RUNNER_TOKEN=$(openssl rand -hex 32)`와 같이 작성하면 해당 문자 그대로가 토큰 값이 되어 모든 설치 환경에서 동일한 토큰이 됩니다. 패널과 `artex-runner`는 `$(` 또는 `${`가 포함된 토큰으로는 시작을 거부합니다.

게시된 이미지에서 실행하는 경우:

```bash
# ARTEX_RUNNER_TOKEN must be set in .env.
docker compose -f docker-compose.ghcr.yml --profile build-only pull
docker compose -f docker-compose.ghcr.yml up -d
```

`docker-compose.sandbox.yml`은 기존 명령어와의 호환성 오버레이로 남아 있으며, 더 이상 필수는 아닙니다.

러너 API, 작업별 내부 네트워크, HTTP/SOCKS5 이그레스 허용 목록(allowlist) 프록시 및 보안 경계에 대해서는 [`docs/SANDBOX.md`](docs/SANDBOX.md)를 참조하세요.
