# ARTEX 설치

[한국어](INSTALL.md) · [English](INSTALL.en.md) · [Bahasa Indonesia](INSTALL.id.md) · [日本語](INSTALL.ja.md) · [Русский](INSTALL.ru.md)

ARTEX는 셀프 호스팅(self-hosted) 방식입니다. 공식 지원되는 설치 방식은 ARTEX와 PostgreSQL을 함께 시작하는
Docker Compose입니다. 탐색(exploration) 기능을 사용하려면 LLM API 키가 필요하지만, 콘솔은 키 없이도
시작되며 나중에 UI에서 추가할 수 있습니다.

| 설치 경로 | 필요 사항 | 사용 권장 상황 |
| --- | --- | --- |
| 원클릭 스크립트 | Compose v2가 포함된 Docker, 또는 Go 1.26 및 Node 22 | 스크립트가 Docker 또는 로컬 빌드를 자동으로 선택하게 하려는 경우 |
| Docker Compose | Docker Engine 28+ 또는 Docker Desktop, Compose v2, buildx | 모든 단계를 직접 확인하고 제어하려는 경우 |
| 사전 빌드된 바이너리 또는 소스 빌드 | Go 1.26, Node 22, 기존 PostgreSQL, root로 시작하는 Linux | Docker를 실행할 수 없거나 단일 바이너리를 원하는 경우 |

## 요구 사항

- Compose v2 플러그인 및 buildx 플러그인이 포함된 Docker Engine. Docker Desktop에는 두 가지가 모두 포함되어 있습니다.
  buildx가 누락된 경우 체크아웃 빌드가 `failed to parse platform`에서 중단됩니다.
- API 소켓에 Unix 소켓으로 연결할 수 있는 경우 루트리스(Rootless) Podman도 컨테이너 엔진으로 동작합니다.
  러너는 컨테이너 내부에서 항상 `/var/run/docker.sock`에 연결하며, Compose는 `ARTEX_DOCKER_SOCK`에서 호스트 측 소켓을
  마운트합니다. `install.sh` 및 `update.sh`는 루트리스 Podman 소켓(`podman info`)을 찾아 검증한 뒤 `.env`에
  기록합니다. 다른 엔진 경로를 사용하는 경우 `ARTEX_DOCKER_SOCK`을 직접 설정하세요. 루트리스 Podman 환경에서의
  태스크 네트워킹, cgroup 제한 및 포트 게시는 아직 검증되지 않았으므로(#742), 스크립트는 완전 지원을 명시하는 대신
  경고 메시지를 출력합니다.
- PostgreSQL 16은 Compose 파일에 의해 시작됩니다. 로컬 바이너리나 독립 실행형 컨테이너를 사용하는 경우 기존
  데이터베이스가 필요합니다.
- 탐색 기능을 위한 Anthropic 또는 OpenAI 호환 API 키. `.env`에 설정하거나 나중에 **System, LLM**에서 설정할 수
  있습니다.
- 호스트에서 8787(콘솔) 및 8788(레코딩 프록시) 포트가 사용 가능해야 합니다.

## 옵션 1: 원클릭 스크립트 (권장)

```bash
git clone https://github.com/hoin523/artex-ko.git
cd artex-ko
./install.sh
```

**1) all-Docker**를 선택하세요. 스크립트가 `.env`를 생성하고 스택을 시작한 뒤 URL을 출력합니다. 지원되는 Linux
배포판에서는 Docker 설치도 진행할 수 있습니다.

<http://localhost:8787>을 엽니다. 첫 방문 시 `/setup` 페이지에서 시작 시 출력된 일회성 설정 토큰(setup token)을
입력하라고 요청합니다:

```bash
docker compose logs artex | grep "Setup token"
```

## 옵션 2: Docker Compose 수동 설치

```bash
git clone https://github.com/hoin523/artex-ko.git
cd artex-ko
[ -f .env ] || cp .env.example .env   # set POSTGRES_PASSWORD, optionally an LLM key
# set ARTEX_RUNNER_TOKEN too: Compose refuses to start while it is empty
# (openssl rand -hex 32)
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
docker compose logs artex | grep "Setup token"
```

`.env.example`에서 `ARTEX_RUNNER_TOKEN`은 의도적으로 비워져 있습니다. 이는 패널과 러너가 공유하는 시크릿이므로
각 설치마다 고유한 값을 설정해야 합니다. 첫 `docker compose` 명령을 실행하기 전에 `openssl rand -hex 32`가 출력하는
값을 `ARTEX_RUNNER_TOKEN=` 뒤에 붙여 넣으세요. `cp`와 `openssl`이 없을 수 있는 PowerShell에서는 동일한 두 단계를
다음과 같이 실행합니다:

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }   # keeps an existing .env
$b = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
-join ($b | ForEach-Object { $_.ToString('x2') })   # paste the output after ARTEX_RUNNER_TOKEN=
```

두 빌드 명령이 모두 필요합니다. `artex-worker`와 `artex-egress-proxy`는 러너가 태스크별로 인스턴스화하는
빌드 전용(build-only) 서비스이므로, 일반적인 `docker compose up -d --build`만 실행하면 이들을 건너뛰게 됩니다
(이 경우 첫 태스크가 `No such image: artex-egress-proxy:local` 오류로 실패함, #900).

<http://localhost:8787>을 열고 설정 토큰을 붙여 넣은 다음 콘솔 비밀번호를 지정하세요.

스택 상태를 확인합니다:

```bash
docker compose ps
docker compose port artex 8787
curl -sS http://127.0.0.1:8787/api/health
```

`/api/health`는 세션 없이도 `{"ok":true}`를 반환합니다. `docker compose port`는 `127.0.0.1:8787`을
표시해야 합니다.

### Windows 및 macOS의 Docker Desktop

Docker Desktop은 에이전트 격리 자가 테스트(self-test)를 통과하지 못하는 방식으로 호스트 바인드 마운트를 제공하므로,
`artex` 컨테이너가 `self-test failed` 오류와 함께 무한 재시작될 수 있습니다. 네임드 볼륨(named-volume) 설정
파일을 레이어링하세요:

```bash
# From this checkout — the build-only sandbox images need an explicit build (#900):
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
```

이후 명령(`logs`, `up -d artex`, `down`)에도 동일한 `-f` 쌍을 사용하세요. Windows에서는 `./install.sh`(Git Bash)가
`.env`에 `COMPOSE_FILE`을 설정하여 오버레이를 직접 적용하므로 이후의 `docker compose` 명령과 `./update.sh`가
이를 자동으로 인식합니다. `./keys`에 이미 바인드 마운트 배포의 키가 들어 있는 경우에는 `COMPOSE_FILE`을 설정하지
않은 채로 두며, 이 경우 아래 README 섹션의 설명대로 볼륨을 시드(seed)한 다음 설정해야 합니다. 저장소가 `/mnt/c`
아래에 있는 WSL2 내부의 Docker Engine에서도 동일한 문제가 발생하므로, 오버레이를 사용하거나 체크아웃을 WSL2 네이티브
파일시스템으로 옮기세요. 기존 `keys` 및 `data` 디렉터리 마이그레이션 방법은 README의
[Docker Desktop on Windows and macOS](README.md#docker-desktop-on-windows-and-macos) 섹션을 참고하세요.

### 다른 머신에서 접속하기

콘솔은 기본적으로 `127.0.0.1`에 바인딩됩니다. ARTEX가 WSL에서 실행 중일 때 Windows에서 접속하거나, 원격 서버
또는 다른 호스트에서 접속하려면 루프백 바인딩을 유지한 채 터널을 사용하거나:

```bash
ssh -L 8787:127.0.0.1:8787 user@server
```

이후 사용 중인 머신에서 <http://localhost:8787>을 열거나, 의도적으로 외부에 노출할 수 있습니다:

```bash
# .env
ARTEX_BIND_ADDR=0.0.0.0
```

```bash
docker compose up -d artex
```

반드시 방화벽이나 리버스 프록시 뒤에서만 노출하세요. 설정 토큰은 최초 실행 시의 소유권 등록(claim)만 보호하며,
이후 콘솔 접근을 보호하지는 않습니다.

## 기타 설치 경로

- 사전 빌드된 바이너리 및 릴리스 아카이브: [Installation](README.md#installation)의 옵션 3과 5를 참고하세요.
- 소스에서 바이너리 빌드: 같은 섹션의 옵션 4를 참고하세요.
- 사전 빌드된 GHCR 이미지: `0.7.1` 이상 버전이 공개되어 있으며 인증 없이 풀(pull)할 수 있습니다.
  [Compose stack from the prebuilt image](README.md#compose-stack-from-the-prebuilt-image)를 참고하세요.
- Kubernetes: [`deploy/helm/artex`](deploy/helm/artex/README.md)의 Helm 차트는 패널, PostgreSQL 및
  Kubernetes 백엔드를 사용하는 샌드박스 러너를 실행합니다. 각 태스크는 자체 파드(pod)에서 실행되며 컨테이너
  런타임 소켓은 마운트되지 않습니다. Kubernetes 1.31 이상, NetworkPolicy를 적용하는 CNI 및 0.7.2 이상 버전의
  이미지가 필요합니다.

## 문제 해결

### `required variable ARTEX_RUNNER_TOKEN is missing a value`

`.env` 파일이 없거나 `ARTEX_RUNNER_TOKEN=` 줄이 비어 있기 때문에 Compose가 빌드나 시작 전에 중단됩니다.
`.env.example`에는 토큰이 포함되어 있지 않으며, `install.sh`와 `update.sh`만 토큰을 생성합니다. 체크아웃
디렉터리에서 Compose를 실행하고, `.env`가 없다면 생성한 뒤 Windows용 PowerShell 명령도 포함된
[옵션 2](#옵션-2-docker-compose-수동-설치)의 안내에 따라 토큰을 설정하세요. 출력된 값 자체를 붙여 넣어야 합니다.
Compose는 `.env` 내의 명령을 실행하지 않으므로 `ARTEX_RUNNER_TOKEN=$(openssl rand -hex 32)`와 같은 줄은
시작 시 거부됩니다.

`.env`에 토큰이 들어 있는데도 이 메시지가 계속 표시된다면, 현재 셸 환경에 비어 있는 `ARTEX_RUNNER_TOKEN` 변수가
설정되어 있어 Compose가 `.env`보다 셸 환경을 먼저 읽었기 때문입니다. `unset ARTEX_RUNNER_TOKEN` 또는
PowerShell에서 `Remove-Item Env:ARTEX_RUNNER_TOKEN`을 실행해 제거하세요.

### `http://localhost:8787`에 응답이 없는 경우

1. `docker compose ps`에서 `postgres`와 `artex`가 재시작(restarting) 상태가 아니라 실행 중(running)으로 표시되어야 합니다.
2. `docker compose port artex 8787`에 포트 매핑이 표시되어야 합니다. 아무것도 출력되지 않으면 잘못된 Compose
   파일로 시작했거나 오버라이드 설정에서 포트가 제거된 것입니다.
3. Docker 호스트에서 `curl -sS http://127.0.0.1:8787/api/health`를 실행합니다. `{"ok":true}`가 반환되면
   ARTEX는 정상 실행 중이며 문제는 네트워크 또는 브라우저 쪽에 있습니다.
4. 시작 로그를 확인합니다: `docker compose logs --tail=120 artex`. 이때 설정 토큰을 외부에 공유하지 마세요.
5. 브라우저가 Docker 호스트와 다른 머신에 있다면 [다른 머신에서 접속하기](#다른-머신에서-접속하기)를 참고하세요.

### `artex` 컨테이너가 계속 재시작되는 경우

로그에서 `self-test failed` 또는 `crash`를 확인하세요. Docker Desktop을 사용하거나 WSL2 내부의 `/mnt/c`에서
Docker Engine을 사용하는 경우 [Desktop 오버레이](#windows-및-macos의-docker-desktop)를 사용하세요. 네이티브
Linux에서는 `./data`, `./keys` 및 `./skills`가 Windows나 9p 마운트가 아닌 POSIX 소유권(ownership)을 적용하는
파일시스템 위에 있는지 확인하세요.

### SELinux가 `./data`, `./keys` 또는 `./skills` 접근을 거부하는 경우

SELinux가 enforcing 모드로 동작하는 Fedora, RHEL, Rocky 또는 Alma에서는 바인드 마운트에 레이블이 필요합니다.
선택적(opt-in) 오버레이를 레이어링하면 `./data`와 `./keys`에는 ARTEX 컨테이너만 키를 읽을 수 있도록 비공개
`:Z` 레이블이 적용되고, 샌드박스 워커도 읽어야 하는 `./skills`에는 공유 `:z` 레이블이 적용됩니다:

```bash
docker compose -f docker-compose.yml -f docker-compose.selinux.yml up -d
```

`./data`나 `./keys`에는 `:z`를 추가하지 마세요. 공유 레이블을 사용하면 호스트의 다른 컨테이너도 암호화 키를 읽을 수
있게 됩니다. 같은 이유로 `./skills`에는 시크릿을 두지 마세요. 또한 공유 레이블을 사용하면 다른 컨테이너의 프로세스도
파일 권한이 허용하는 범위 내에서 `./skills`에 쓸 수 있습니다.

그래도 `./skills` 내의 파일에 샌드박스 워커가 읽을 수 없는 레이블이 붙는 경우가 있습니다. 패널에서 생성된 스킬
(새 스킬이나 스킬 내 새 파일)에는 패널 컨테이너의 비공개 레이블이 부여될 수 있으며, 호스트에서 `./skills`로 이동한
파일은 기존 레이블을 그대로 유지합니다(`mv`와 `cp -a`는 기존 레이블을 유지하며, 기존 파일 위에 덮어쓰기 복사하는
경우도 마찬가지입니다. 새로 생성되거나 새로 복사된 파일만 공유 레이블을 받습니다). 컨테이너를 재시작해도 이 문제가
안정적으로 해결되지는 않습니다. Podman은 이미 레이블을 다시 지정한 볼륨에 대해 재레이블링을 건너뛰기 때문입니다.
호스트에서 디렉터리 트리의 레이블을 다시 지정한 뒤(`-H`는 `./skills`가 심볼릭 링크인 경우 이를 따라감), 파일에
`container_file_t:s0`가 표시되는지 확인하세요:

```bash
sudo chcon -R -H -t container_file_t -l s0 ./skills
ls -RZ ./skills/
```

### `docker buildx version`이 실패하는 경우

buildx 플러그인을 설치하세요:

- Debian/Ubuntu: `sudo apt-get install docker-buildx-plugin`
- Fedora: `sudo dnf install docker-buildx-plugin`
- Colima를 사용하는 macOS: `brew install docker-buildx`

### 로컬 빌드가 `agent isolation self-test failed`로 중단되는 경우

Docker 외부에서 실행된 바이너리(`./install.sh` 옵션 2, `./start.sh`, `./artex`)는 에이전트 프로세스를 비특권
실행자(uid 10001)로 실행하며, 해당 격리를 검증할 수 없으면 안전하게 중단(fail-closed)됩니다:

- `the server is not root` 또는 `the privilege drop is off`: 예를 들어 `sudo ./start.sh`처럼 ARTEX를
  root로 시작하세요.
- `the probe did not run through the Bash shim: exit status 126 ... Permission denied`: 키 디렉터리가
  `artex` 바이너리가 위치한 디렉터리로 되어 있으며 서버가 이 디렉터리를 0700으로 설정해 실행자가 바이너리를
  실행하지 못하는 상태입니다. 현재 체크아웃에서 빌드한 경우 기본값은 바이너리 옆의 `keys/`를 사용합니다.
  이전 빌드를 사용하는 경우 기존 `jwt.key`와 `secret.key`를 `keys/`로 옮긴 뒤(`secret.key`가 없으면 저장된
  시크릿을 복호화할 수 없음), `ARTEX_JWT_KEY_DIR="$PWD/keys"`를 지정해 시작하고 바이너리가 있는 디렉터리의
  권한을 한 번 `chmod 755`로 변경하세요.

### `fork/exec /usr/bin/bash: no such file or directory`

에이전트 Bash 도구가 명령을 실행하기 전에 `bash`를 먼저 시작하므로 사용자의 명령이 아예 실행되지 않은 것입니다.
이는 명령 오류가 아니라 호스트 또는 이미지 문제입니다. 컨테이너 내부 또는 호스트에서 다음을 확인하세요:

```bash
ls -l /usr/bin/bash /bin/bash /bin/sh
file /usr/bin/bash
ldd /usr/bin/bash
```

bash가 없다면 설치하세요(Debian/Ubuntu에서는 `apt-get install -y bash`, Alpine에서는 `apk add bash`).
`/bin/bash`만 존재한다면 root 권한으로 `ln -s /bin/bash /usr/bin/bash`를 실행해 예상 경로를 생성하거나,
bash가 포함된 공식 Docker 이미지를 사용하세요. 수정 후에는 ARTEX를 재시작하세요.

### 우측 상단에 `dev`라고 표시되는 경우

`dev`는 다른 브랜치라는 뜻이 아니라 빌드에 버전 스탬프가 포함되지 않았음을 의미합니다. 최신 main에서
`install.sh` 또는 `update.sh`를 통해 빌드된 체크아웃은 `git describe`에서 `ARTEX_VERSION`을,
`git rev-parse HEAD`에서 `ARTEX_REVISION`을 기록합니다. 이전 로컬 빌드를 식별하려면 해당 빌드가 수행된
체크아웃에서 `git describe --tags --always --dirty` 또는 `git rev-parse HEAD`를 실행하세요. 체크아웃이
삭제된 경우에는 이미지 ID와 빌드 날짜만 식별자로 남습니다.

### 8787 또는 8788 포트가 이미 할당되어 있는 경우

해당 포트를 사용 중인 프로세스를 중지하거나(`ss -ltnp | grep 8787`) `docker-compose.yml`에서 매핑의
호스트 측 포트를 변경하세요. 컨테이너 측 포트는 8787로 유지됩니다.

### 설정 토큰을 분실한 경우

토큰은 시작 시 출력됩니다. 현재 컨테이너 로그에서 다시 확인하세요:

```bash
docker compose logs artex | grep -i "setup token"
```

최초 실행 설정이 이미 완료되었다면 대신 콘솔 비밀번호를 사용하세요. 스택을 재시작해도 기존 비밀번호는 초기화되지
않습니다.

### GHCR 이미지를 풀(pull)할 수 없는 경우

`ghcr.io/baarai/artex:0.7.2`는 GHCR 자격 증명 없이도 풀할 수 있습니다. `denied` 오류는 태그 철자가 틀렸거나
최초 배포 이전 태그임을 의미합니다. `ARTEX_IMAGE_TAG`를 공개된 태그(`0.7.2` 또는 `latest`)로 설정하거나
[옵션 2](#옵션-2-docker-compose-수동-설치)의 체크아웃 빌드를 사용하세요.

## 업데이트 및 백업

체크아웃 빌드를 업데이트하려면 `./update.sh`를 실행하거나, `git pull` 이후 [옵션 2](#옵션-2-docker-compose-수동-설치)에
있는 두 개의 `docker compose … build` 명령으로 이미지를 다시 빌드한 뒤(`--profile build-only` 명령은 태스크별
샌드박스 이미지도 함께 다시 빌드함) `docker compose up -d`를 실행하세요. PostgreSQL, `./data` 및 `./keys`를
백업하세요. 자세한 내용은 [Backups](README.md#backups)를 참고하세요. `keys/secret.key`가 없는 데이터베이스
덤프로는 암호화된 시크릿을 복원할 수 없습니다.

## 도움 받기

OS, Docker 설정, 설치 방법, `docker compose ps` 결과, 정확한 오류 메시지 및 마지막 120줄의 로그를 포함하여
설치 이슈를 등록하세요. 등록하기 전에 설정 토큰, 비밀번호, API 키 및 대상 데이터는 먼저 제거하세요. 이슈 양식에서
이러한 항목들을 요청합니다.
