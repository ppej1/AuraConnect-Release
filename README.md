# AuraConnect v1.0.0 — AuraDex 궁극의 진화: 나만의 꿈의 놀이터, 일과 놀이를 한곳에서

> **The Ultimate Evolution of AuraDex — Your Personal Dream Playground, Work and Play in One Space**

[![Version](https://img.shields.io/badge/version-v1.0.0-00C2FF?style=flat-square)](https://github.com/ppej1/AuraConnect-Release/releases/tag/v1.0.0)
[![Platform](https://img.shields.io/badge/XREAL%20AURA-Android%20XR-7C4DFF?style=flat-square)]()
[![Host](https://img.shields.io/badge/Windows%20Host-Win10%2F11%20x64-0078D4?style=flat-square)]()
[![License](https://img.shields.io/badge/Distribution-Private%20Source%20%2F%20Free%20Binary-2EA043?style=flat-square)]()

```mermaid
flowchart LR
    A["XREAL AURA (Android XR)\nRemote Workspace · Aura Playground · DeX"]
    B["Windows PC Host (AuraConnectHost.exe)\nWGC D3D11 · MFT Zero-Copy HEVC · DirectML 3D · MttVDD"]
    A <-->|"TCP 19400/19403 · UDP 19401/19402/19404 (mTLS/AES-GCM)"| B
    A <-->|"USB-C DisplayPort Alt-Mode (0ms DirectGlasses SwapChain)"| B
```

---

## ⬇️ 다운로드 (Download — v1.0.0)

| 산출물 | 대상 | 용량 | SHA-256 | 다운로드 |
|---|---|---:|---|---|
| **AuraConnect-v1.0.0.apk** | Android XR / XREAL AURA | 283.2 MB | `503A587296E8056AD0FC9FEAFF061F72D04BE3F02DD98BE7B45CF2F52DA948E2` | [직접 다운로드](https://github.com/ppej1/AuraConnect-Release/releases/download/v1.0.0/AuraConnect-v1.0.0.apk) |
| **AuraConnectHost-v1.0.0-Setup.exe** | Windows 10/11 (x64) 표준 설치 (권장) | 150.9 MB | `B978868B4FA6CD0C0601870293171240A4312DC068B92FA069D38A2FCA8A2DE8` | [직접 다운로드](https://github.com/ppej1/AuraConnect-Release/releases/download/v1.0.0/AuraConnectHost-v1.0.0-Setup.exe) |
| **AuraConnectHost-v1.0.0-win64.zip** | Windows 10/11 (x64) 포터블 | 150.6 MB | `D4CA76F3E63617DDD315A43900779BCA0C7E419BB38AA33552627DEFA0D9F1E3` | [직접 다운로드](https://github.com/ppej1/AuraConnect-Release/releases/download/v1.0.0/AuraConnectHost-v1.0.0-win64.zip) |

- 릴리즈 페이지: https://github.com/ppej1/AuraConnect-Release/releases/tag/v1.0.0
- Android XR 파일 관리자 동반 앱 (**AuraFiles v0.9.0**): https://github.com/ppej1/AuraFiles-Release/releases/tag/v0.9.0

---

## ⚠️ 시스템 요구 사양 (System Requirements)

> 노트북용 GPU/CPU와 데스크톱용 GPU/CPU는 동일 모델명이라도 성능 체급이 다르므로 아래 표에 **노트북 기준**과 **데스크톱 기준**을 분리 병기합니다.

| 구분 | 최소 사양 (Minimum — 단일 GPU 실시간 3D · 업스케일 전 기능 구동 확인 기준) | 권장 사양 (Recommended — 4K 업스케일 + 실시간 AI 3D 60fps 여유 구동) |
| :--- | :--- | :--- |
| **OS** | Windows 10 (64-bit, 20H1+) / Windows 11 (64-bit), .NET Framework 4.8 | Windows 11 64-bit (22H2+) |
| **GPU (노트북 기준)** | NVIDIA GeForce **RTX 3050 / RTX 3050 Ti Laptop GPU (VRAM 4GB)** 급 이상 *(하드웨어 HEVC 인코더 및 DirectX 11 / DirectML 지원 외장 GPU 필수)* | NVIDIA GeForce **RTX 4060 Laptop GPU (VRAM 8GB)** 이상, 또는 **노트북 외장 GPU(RTX 3050 Ti+) + USB4/OCuLink eGPU(AMD RX 7600M XT 8GB 등) 듀얼 GPU 구성** *(업스케일·인코딩과 AI 3D 추론 자동 분산)* |
| **GPU (데스크톱 기준)** | NVIDIA GeForce **GTX 1660 Super / RTX 2060 / RTX 3050 Desktop (VRAM 6GB+)** 또는 AMD Radeon **RX 6600 (VRAM 8GB)** 급 이상 *(※ 노트북 RTX 3050 Ti 4GB ≈ 데스크톱 GTX 1650 Super ~ RTX 3050 체급)* | NVIDIA GeForce **RTX 3060 Ti / RTX 4060 (VRAM 8GB)** 또는 AMD Radeon **RX 7600 / RX 6700 XT (8GB~12GB)** 이상 |
| **CPU (노트북 기준)** | Intel Core **i5-11400H / i7-11800H** (6코어급) 또는 AMD **Ryzen 5 5600H** 이상 | Intel Core **i7-12700H / i7-13700H** 또는 AMD **Ryzen 7 6800H / 7840HS** 이상 |
| **CPU (데스크톱 기준)** | Intel Core **i5-10400 / i5-12400** 또는 AMD **Ryzen 5 3600 / 5600** (6코어 12스레드급) 이상 | Intel Core **i5-12600K / i7-12700** 또는 AMD **Ryzen 7 5700X / 7700** 이상 |
| **RAM / 네트워크 / 기기** | RAM **16GB** 이상 / 5GHz Wi-Fi (PC 유선 LAN 권장) / **XREAL AURA (Android XR)** | RAM **16GB ~ 32GB** / PC 기가비트 유선 LAN + Wi-Fi 6 / 6E 공유기 |

> **⚠️ 호환성 및 개인 개발 환경 한계 주의문 (Compatibility Disclaimer)**
>
> 이 앱은 **개발자의 개인용 노트북(`RTX 3050 Ti Laptop 4GB` + 선택적 `RX 7600M XT 8GB` eGPU) 단 한 대만을 기준으로 개발·테스트**되었으며 다른 컴퓨터에서는 시험해 본 적이 없습니다. 따라서 사용자의 NVIDIA / AMD / Intel GPU 조합, 그래픽 드라이버 버전, 노트북 화면 출력 배선(Optimus/MUX), Windows 환경에 따라 버그나 호환성 문제가 발생할 수 있습니다. 재현 및 수정이 가능한 범위에서는 도와서 고치겠지만, **개인 개발자가 보유하지 않은 수많은 컴퓨터 사양과 상황에 맞춰 모든 호환성 문제를 해결해 드리는 것은 불가능함**을 반드시 참고해 주시기 바랍니다.
>
> *This software was developed and verified solely on a single personal laptop (`RTX 3050 Ti Laptop 4GB` + optional `RX 7600M XT 8GB` eGPU) and has never been tested on other machines. Compatibility issues may occur depending on your GPU vendor, driver version, Optimus/MUX wiring, or Windows setup. While reproducible issues may be investigated on a best-effort basis, it is impossible for an independent developer to guarantee compatibility across all hardware configurations.*

---

## ✨ 주요 기능 (Full Feature Catalog)

### ① 공간 멀티모니터 PC 리모트 (Remote Workspace)
- **무-UAC 가상 모니터 (`MttVDD`) 자동 관리:** 홈 최대 5대 / 공간 최대 6대 가상 모니터 원스텝 목표 해상도 생성·소멸, 가상 우선 통합 모드, 물리 모니터 축소 미러 & 공존 토글, 홈/공간별 해상도 독립 기억.
- **안전 복구 가드:** 비정상 종료 시 기존 디스플레이 배치를 즉시 원복하는 Atomic Watchdog 및 `Ctrl+Alt+Shift+R` 긴급 복구.
- **초저지연 GPU 제로카피 스트리밍:** `WgcMonitorCapturer` D3D11 GPU 캡처 + 하드웨어 MFT Zero-Copy HEVC 인코딩(더미 패딩 제거 VBR), 단일/듀얼 GPU 자동 부하 분산, 멀티커서·키보드·클립보드 양방향 입력 브리지.

### ② 무선 DeX · 무선 화면공유 · Shizuku 공간 입력 제어
- 무선 DeX / 미라캐스트 화면 수신 및 Shizuku 기반 공간 포인터·키보드 제어 통합.

### ③ Aura Playground (올인원 공간 시네마 · 웹 · 게이밍 놀이터)
- **3D 가상 공간 테마 5종:** 394석 3D 시네마 극장, 16K 실시간 지구, 토성 우주, 심해 오로라, 100% 암전(OST 최적화).
- **화질 · 음향 엔진:** 평면/곡면/스피어 돔(VR 180°/360° · 3D SBS/TB), AMD FSR RCAS · Anime4K · A/B 비교 · OST 블랙 리프트 · HDR 톤매핑 · 앰비라이트, 4D 공간 음향 DSP & 다채널(AC-3/E-AC-3/DTS/TrueHD) 스테레오 다운믹스.
- **PC GPU 실시간 AI 2D→3D + 4K 업스케일:** `Depth Anything V2 ViT-Small` FP16 DirectML(단일 4GB GPU `280x280` / 듀얼 GPU `392x392` 적응형) + `K=4` 다중 평면 & 4단계 GPU Push-Pull + HLSL FSR 1.0 / RTX VSR.
- **통합 미디어 허브 & PC 게이밍:** 로컬/USB/NAS(SMBv2/v3) 통합 스트리밍, 최신 시청 회차 자동 매칭 이어보기, **TMDB / AniList / TheTVDB / OMDb BYOK(개인 API 키 직접 입력)**, 내장 웹앱·유튜브 4K 대형 스크린 & PC AI 실시간 번역 이중 자막, PC 게임/런처 원격 실행 & 가상 모니터 자동 창 이동(`PcAppWindowRouter`) + 무선 게임패드(`ViGEmBus`) 브리지.
- **⚠️ 블루레이 / DVD ISO 재생 (미검증 실험 기능):**
  > 블루레이 디스크(CD/BD)는 보유하고 있으나 ISO 추출을 하지 못했고 테스트용 `.iso` 파일도 가지고 있지 않아, **실제 동작 검증은 해 보지 못하고 추천을 받아 기능만 구현해 넣어둔 미검증 기능**입니다. (암호화/DRM이 없는 비보호 ISO 전용이며 AACS/BD+/CSS 복호화는 지원하지 않습니다.) 따라서 문제가 발생하더라도 개발자에게 테스트할 ISO 파일이 없어 수정이 불가능합니다.

### ④ PC USB-C 유선 안경 직결 모드 (`DirectGlasses`)
- 네트워크 없이 XREAL AURA를 PC USB-C(DP Alt-Mode)에 직결해 지연 0ms 스왑체인으로 실시간 AI 2D→3D (Full-SBS `3840x1080` / Half-SBS) + 4K 업스케일 + 입체 커서 + 오디오 자동 전환 + HPD 자동 복구 제공.

---

## 📦 설치 및 사용 가이드 (Installation & Usage)

### 1. XREAL AURA (Android XR) 설치 및 Shizuku 설정
1. `AuraConnect-v1.0.0.apk` 설치 (기존 디버그/이전 버전 위에서 데이터 유지 덮어쓰기 가능).
2. `Shizuku` 앱 설치 후 `개발자 옵션 → 무선 디버깅`으로 Shizuku 페어링 및 **시작(Start)** 실행.
3. `AuraConnect` 첫 실행 시 Shizuku 권한 및 `모든 파일 접근 권한` 허용.

### 2. Windows PC 호스트 설치 2가지 & 가상 디스플레이(`MttVDD`) · 게임패드(`ViGEmBus`) 드라이버
- **방식 1 (`AuraConnectHost-v1.0.0-Setup.exe`, 권장):** 가상 모니터 드라이버(`MttVDD`) · 무선 패드용 가상 게임패드 드라이버(`ViGEmBus v1.22.0`) · AI 런타임(DirectML/ONNX) · 3D 깊이 모델 · LGPLv3 `ffmpeg.exe`가 모두 내장되어 있어 실행 시 UAC 1회 승인으로 프로그램 + `MttVDD` + `ViGEmBus v1.22.0`(미설치 시 자동 무음 설치) + 무-UAC 전원 예약 작업 + Windows 방화벽 규칙까지 한 번에 자동 설치됩니다. *(Both virtual display driver MttVDD and wireless gamepad driver ViGEmBus v1.22.0 are bundled and installed automatically.)*
- **방식 2 (`AuraConnectHost-v1.0.0-win64.zip`, 포터블):** 압축 해제 후 `AuraConnectHost.exe` 실행. 폴더 내 `drivers\mttvdd\` 및 `drivers\vigembus\`에 두 드라이버가 모두 포함되어 있어 안경에서 가상모니터 또는 무선 게임패드를 처음 사용할 때 UAC 1회로 자동 설치됩니다(`Install-Driver-And-Firewall.bat` / `Uninstall-Driver.bat` 수동 스크립트 동봉).
- **운영 참고 사항:**
  - 관리자 권한으로 실행되는 게임(몬스터 헌터 등)을 가상모니터로 자동 이동·조작하려면 Windows UIPI 보안 정책상 `AuraConnectHost.exe`도 관리자 권한 실행이 필요합니다.
  - 가상 모니터 드라이버(`MttVDD`) 및 무선 패드용 가상 게임패드 드라이버(`ViGEmBus v1.22.0`) 모두 `Setup.exe` / `.zip` 패키지에 내장되어 자동 설치되므로 별도 다운로드가 필요 없습니다. *(Both MttVDD and ViGEmBus v1.22.0 are bundled — no separate driver download required.)*

---

## 📜 저작권 · 오픈소스 라이선스 (Copyright & Licenses)
- 본 프로젝트의 소스 코드는 **비공개(Private)**이며, 공식 릴리즈 바이너리는 개인 무료 배포용으로 제공됩니다.
- 포함된 오픈소스 라이브러리·드라이버·AI 모델·셰이더·텍스처 출처 전문은 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 및 앱 내 **`설정 → 오픈소스 라이선스`**에서 확인할 수 있습니다.
- *This product uses the TMDB API but is not endorsed or certified by TMDB.*

---


