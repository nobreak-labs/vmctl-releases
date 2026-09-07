# vmctl-releases

![Release](https://img.shields.io/github/v/release/nobreak-labs/vmctl-releases?label=release)
![Downloads](https://img.shields.io/github/downloads/nobreak-labs/vmctl-releases/total?color=blue)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-blue)
![Provider](https://img.shields.io/badge/provider-VMware-5C9A16?logo=vmware&logoColor=white)

`vmctl` 바이너리 배포 전용 저장소입니다. 이 저장소에는 빌드된 바이너리와 설치 스크립트만 미러링됩니다.

## 설치

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/nobreak-labs/vmctl-releases/main/install.ps1 | iex
```

**macOS / Linux:**

```bash
curl -fsSL https://raw.githubusercontent.com/nobreak-labs/vmctl-releases/main/install.sh | bash
```

버전/설치 경로를 바꾸려면 각 스크립트 상단의 사용법 주석을 참고하세요.

## 사용법

명령과 플래그 요약은 [CHEATSHEET.md](CHEATSHEET.md)를 참고하세요.

## 릴리스

실행파일은 [릴리스](https://github.com/nobreak-labs/vmctl-releases/releases) 탭에서 직접 받을 수도 있습니다:

- `vmctl-<version>-windows-amd64.exe`
- `vmctl-<version>-macos-amd64`
- `vmctl-<version>-macos-arm64`
- `vmctl-<version>-linux-amd64`
