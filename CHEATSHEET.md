# vmctl 치트시트

VMware Fusion / Workstation 위에서 VM을 YAML 선언형으로 관리하는 `vmctl`의 명령 요약입니다.
기준 버전은 **0.4.2**이며, 각 명령의 최신 사용법은 `vmctl <명령> --help`로 확인할 수 있습니다.

설치와 릴리스: [nobreak-labs/vmctl-releases](https://github.com/nobreak-labs/vmctl-releases)

---

## 전역 플래그

모든 명령에 공통으로 적용됩니다.

| 플래그 | 기본값 | 설명 |
|---|---|---|
| `--file`, `-f` | `vmfile.yaml` | vmfile.yaml 경로 지정 |
| `--debug` | `false` | VMware CLI 명령(`vmrun` 등) 전체 출력 |
| `--quiet` | `false` | 에러만 출력 |
| `--help`, `-h` | — | 해당 명령의 도움말 |

`doctor`, `project`, `network`, `image`, `version`, `completion`은 vmfile.yaml 없이도
동작합니다. 나머지 명령은 현재 디렉토리(또는 `-f`로 지정한 경로)의 vmfile.yaml을 읽습니다.

---

## VM 라이프사이클

```bash
vmctl init                    # 현재 디렉토리에 최소 vmfile.yaml 생성
vmctl up [name...]            # 생성 + 기동 (이미지 다운로드 → import → SSH 설정 → provision)
vmctl create [name...]        # 생성만, 기동하지 않음
vmctl down [name...]          # SSH를 통한 정상 종료
vmctl restart [name...]       # 종료 후 재기동
vmctl destroy [name...]       # VM과 관련 리소스 삭제
```

이름을 생략하면 vmfile.yaml에 정의된 **모든 VM**이 대상입니다. 이름을 여러 개 나열하면
해당 VM만 처리합니다.

| 명령 | 플래그 | 설명 |
|---|---|---|
| `up` | `--gui` | VMware GUI로 기동. vmfile.yaml 최상위 `gui: true`로도 켤 수 있으며, 둘 중 하나만 켜져 있어도 GUI로 동작 |
| `down` | `--force` | 정상 종료를 건너뛰고 강제 전원 차단 |
| `restart` | `--force` | 재기동 전 강제 전원 차단 |
| `destroy` | `--yes`, `-y` | 확인 프롬프트만 건너뜀 |
| `destroy` | `--force` | 확인 프롬프트를 건너뛰고 **삭제 실패도 무시**, 상태 항목까지 강제 제거 |

`destroy`의 `--yes`와 `--force`는 다릅니다. `--yes`는 물어보지 않을 뿐 삭제에 실패하면
해당 VM을 건너뛰고 상태에 남겨 둡니다. `--force`는 삭제가 실패해도 남은 파일을 무시하고
상태에서 지웁니다 — VM 파일이 이미 손상됐거나 수동으로 지운 뒤 정리할 때 씁니다.

`init`은 기존 파일을 덮어쓰지 않습니다. vmfile.yaml이 이미 있으면 에러로 중단합니다.

---

## 조회

```bash
vmctl list                    # 현재 프로젝트의 VM 목록 (별칭: vmctl ls)
vmctl show [name...]          # VM 상세 정보 (설정 + 상태 + SSH + 디스크)
```

`show`는 이름을 생략하면 프로젝트의 모든 VM을 출력합니다.

---

## 프로젝트 관리

`vmctl`은 `vmfile.yaml`이 있는 디렉토리를 프로젝트 단위로 기억합니다. 아래 명령은
vmfile.yaml 없이 어디서든 실행할 수 있습니다.

```bash
vmctl project list            # 등록된 전체 프로젝트와 각 프로젝트의 VM 목록 (별칭: ls)
vmctl project prune           # vmfile.yaml이 사라진 프로젝트의 상태 항목 정리
```

| 플래그 | 대상 | 설명 |
|---|---|---|
| `--yes`, `-y` | `prune` | 확인 프롬프트 건너뜀 |
| `--force` | `prune` | VM이 아직 남아 있는 항목까지 제거 (**VM 자체는 호스트에 그대로 남습니다**) |

---

## SSH / 파일 전송

```bash
vmctl ssh [name]                     # 인터랙티브 SSH (세션 자동 로깅)
vmctl ssh [name] --no-log            # 로깅 없이 접속
vmctl ssh-config [name]              # ~/.ssh/config 에 붙여 넣을 블록 출력
vmctl exec <name> -- <cmd> [args...] # 단일 명령 실행
vmctl cp <src> <dest>                # 파일 업로드 / 다운로드
```

- `ssh`와 `ssh-config`는 **VM이 하나만 정의돼 있으면 이름을 생략**할 수 있습니다.
- `exec`는 VM 이름 뒤에 `--`를 넣어 vmctl 플래그와 원격 명령의 플래그를 구분합니다.
- `cp`의 VM 경로는 `name:path` 형식입니다. 원격 경로는 홈 디렉토리 기준 상대 경로이며,
  절대 경로도 쓸 수 있습니다.

```bash
vmctl cp ./config.yaml myvm:/etc/app/config.yaml   # 업로드
vmctl cp myvm:/var/log/app.log ./app.log           # 다운로드
```

---

## Provision

```bash
vmctl provision [name...]          # provision 재실행 (별칭 없음)
vmctl provision --name <step>      # 이름이 일치하는 스텝만 실행
vmctl provision list [name...]     # 정의된 스텝 목록 (별칭: ls)
```

`vmctl up`은 provision을 **최초 1회만** 자동 실행하고, 이미 실행한 VM은 건너뜁니다.
이 명령은 그 VM에 provision을 **다시** 돌릴 때 씁니다.

---

## 세션 로그

`vmctl ssh` 접속 시 터미널 I/O가 프로젝트 디렉토리의
`logs/{YYYY-MM-DD}/{vmname}/{HH-MM-SS}.log`에 자동 기록됩니다.

```bash
vmctl log list [name]              # 세션 목록 (날짜 > VM > ID/시각/소요시간, 별칭: ls)
vmctl log show <id>                # 세션 내용 출력 (ID는 log list의 첫 열)
vmctl log compress [name]          # 완료된 세션을 {vmname}-{date}.zip으로 압축
vmctl log prune [name]             # 로그와 zip 삭제
```

| 플래그 | 대상 | 설명 |
|---|---|---|
| `--before <YYYY-MM-DD>` | `prune` | 해당 날짜 이전 로그만 삭제 |
| `--yes`, `-y` | `prune` | 확인 프롬프트 건너뜀 |

`compress`는 오늘 날짜를 포함한 모든 날짜를 압축하되 **진행 중인 세션은 건너뜁니다.**
원본 `.log` 파일은 남으므로, 지우려면 `vmctl log prune`을 따로 실행합니다.

---

## 이미지 캐시

```bash
vmctl image list                           # 로컬 캐시 목록 (별칭: ls)
vmctl image pull <name>[:<version>]        # 이미지 다운로드
vmctl image add <path> <name>[:<version>]  # 로컬 .box 파일을 캐시에 추가
vmctl image remove [name[:version]]        # 캐시된 이미지 삭제 (별칭: rm)
vmctl image prune                          # 어떤 VM도 참조하지 않는 이미지 삭제
vmctl image update                         # 캐시된 이미지의 최신 버전 확인 및 갱신
```

| 플래그 | 대상 | 설명 |
|---|---|---|
| `--all` | `remove` | 캐시된 모든 이미지 삭제 |
| `--yes`, `-y` | `remove`, `prune`, `update` | 확인 프롬프트 건너뜀 |

같은 이미지의 버전이 여러 개 있으면 `remove`는 `name:version`으로 버전을 특정해야 합니다.

---

## 네트워크

네트워크는 호스트 전체에서 공유되므로 vmfile.yaml 없이 어디서든 실행할 수 있습니다.

```bash
vmctl network list              # 네트워크 목록 + VM 사용 현황 (별칭: ls)
vmctl network prune             # 어떤 VM도 쓰지 않는 vmctl 관리 네트워크 삭제
```

| 플래그 | 대상 | 설명 |
|---|---|---|
| `--yes`, `-y` | `prune` | 확인 프롬프트 건너뜀 |

`prune`은 **vmctl이 만든 네트워크만** 대상으로 합니다. VMware 기본 네트워크(vmnet1/vmnet8)나
사용자가 직접 만든 네트워크는 건드리지 않습니다.

---

## 진단 및 기타

```bash
vmctl doctor              # 호스트 환경 진단
vmctl validate            # vmfile.yaml 문법과 설정 검증
vmctl version             # 버전 / 커밋 / 빌드 시각
vmctl completion <shell>  # 자동완성 스크립트 출력 (bash/zsh/fish/powershell)
```

`doctor`는 VMware 바이너리, VM 디렉토리, DHCP lease 접근, 디스크 여유 공간, 이미지 캐시,
네트워크 연결을 한 번에 점검합니다. 호스트 진단이므로 프로젝트 디렉토리 밖에서도 그대로
실행할 수 있습니다. 출력은 두 부분입니다.

- `Environment` — vmctl이 사용하는 경로와 버전 (VM 저장 위치, 캐시 위치 등)
- `Checks` — ✅/⚠️/❌ 판정과 집계. ⚠️ 항목은 바로 아래 줄에 해결 방법이 함께 나옵니다

❌가 하나라도 있으면 exit code 1로 종료하므로 스크립트에서 사전 점검용으로 쓸 수 있습니다.

---

## 셸 자동완성

`vmctl completion <shell> --help`에 셸별 설치 안내가 내장돼 있습니다. 요약하면:

```bash
# bash
vmctl completion bash > $(brew --prefix)/etc/bash_completion.d/vmctl   # macOS
vmctl completion bash > /etc/bash_completion.d/vmctl                   # Linux

# zsh
vmctl completion zsh > $(brew --prefix)/share/zsh/site-functions/_vmctl  # macOS
vmctl completion zsh > "${fpath[1]}/_vmctl"                             # Linux

# fish
vmctl completion fish > ~/.config/fish/completions/vmctl.fish
```

```powershell
# PowerShell
if (!(Test-Path -Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }
vmctl completion powershell >> $PROFILE

# 기본 실행 정책(Restricted)에서는 $PROFILE 스크립트 자체가 실행되지 않아
# 위 설정을 해도 자동완성이 동작하지 않습니다. CurrentUser 범위에서 한 번만 허용해주세요.
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

설치 후 새 셸을 열어야 적용됩니다. VM 이름을 인자로 받는 명령
(`up`/`create`/`down`/`restart`/`destroy`/`show`/`ssh`/`ssh-config`/`exec`/`provision`/`log`)은
vmfile.yaml에 정의된 VM 이름을 Tab으로 자동완성합니다.
