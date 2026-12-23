# AuraConnect (for Android XR / XREAL Aura & Windows 11)

<p align="center">
  <strong>Android XR (XREAL Aura) 전용 올인원 무선 연결 허브 · 120Hz PC 리모트 · 최대 6대 가상 곡면 멀티모니터 · 무선 DeX · Win+K 화면공유</strong><br>
  <em>All-in-One Spatial Wireless Connectivity Hub for Android XR (XREAL Aura) & Windows 11 — 120Hz PC Remote, up to 6 Curved Virtual Monitors, Samsung Wireless DeX, and Windows Wireless Display.</em>
</p>

<p align="center">
  <a href="https://github.com/ppej1/AuraConnect-Release/releases/latest/download/AuraConnect-v0.1.0.apk">
    <img src="https://img.shields.io/badge/Download%20Aura-v0.1.0%20APK-0A84FF?style=for-the-badge&logo=android&logoColor=white" alt="Download AuraConnect APK">
  </a>
  <a href="https://github.com/ppej1/AuraConnect-Release/releases/latest/download/AuraConnectHost-v0.1.0-win64.zip">
    <img src="https://img.shields.io/badge/Download%20PC%20Host-v0.1.0%20Win64-34C759?style=for-the-badge&logo=windows11&logoColor=white" alt="Download Windows Host">
  </a>
  <img src="https://img.shields.io/badge/Android%20XR-API%2033%2B-8E8DFF?style=for-the-badge" alt="Android XR">
  <a href="https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api">
    <img src="https://img.shields.io/badge/Powered%20by-Shizuku-FF9F0A?style=for-the-badge" alt="Shizuku">
  </a>
</p>

---

![AuraConnect Lobby Screen](media/lobby_home.png)

## 💡 개요 / Overview

**AuraConnect**는 기존 **[AuraDex](https://github.com/ppej1/AuraDex-Release)**의 무선 DeX·무선 화면공유(`Win + K`) 엔진을 계승하면서, **XREAL Aura (Android XR)와 Windows 11 PC를 로컬 5GHz LAN으로 초저지연 연결하는 120Hz PC 리모트 및 공간 멀티모니터(최대 6대) 기능**을 하나로 통합한 앱입니다.

- **단일 제어 플레인(Single Control Plane)**: Windows PC에는 가벼운 미니멀 트레이 호스트(`AuraConnect Host`)만 상주하며, 화질·프리셋·해상도·6대 가상 모니터 배치·양방향 입력 등 모든 제어는 **XREAL Aura 앱 내부에서 원격으로 즉시 제어**합니다.
- **3대 모드 물리 격리 아키텍처**: `무선 DeX` · `무선 화면공유(Win+K)` · `PC 리모트` 네트워크 파이프라인이 물리적으로 완전 분리되어 서로 간섭 없이 안정적으로 동작합니다.

---

## ✨ 주요 기능 & 화면 미리보기 / Key Features & Screenshots

### 1. 3-in-1 통합 로비 & 5GHz LAN 자동 탐색 · TLS 1.3 보안 페어링
- **무선 DeX (`DeX 시작`)**: 5.2GHz SCC Listen 모드 + 순정 Generic UIBC(키보드·마우스·터치·한/영 전환)로 삼성 갤럭시 스마트폰과 즉시 연결합니다.
- **무선 화면공유 (`Win + K · 5GHz`)**: Windows 11 기본 무선 디스플레이 + HIDC 터치/키보드 + 선택적 호스트 하이브리드 연동(최대 6대 가상모니터·양방향 입력)을 지원합니다.
- **PC 리모트 (`120fps · TLS 1.3`)**: 5GHz 로컬 LAN에서 `AuraConnect Host`를 자동 탐색하고, **6자리 PIN / QR 코드**로 1회 보안 페어링(mTLS 세션키) 후에는 로비 카드 원터치로 바로 재접속합니다.

![PC Discovery and TLS 1.3 Pairing](media/pc_discovery_pairing.png)

---

### 2. 최대 6대 가상 모니터 & 무베젤 단일 연속 3D 곡면 공간모드 (`Full Space`)
- **Jetpack XR SceneCore 기반 진짜 3D 물리 곡면**: 평면(0%)부터 강곡률(800R)까지 슬라이더로 자유 조절하며, 여러 대의 모니터를 좌우/상하 2단으로 배치해도 **무베젤(`0.000m`) 단일 연속 원통 곡면**으로 매끄럽게 이어집니다.
- **시각적 레이아웃 패턴 1-클릭 배치**: 2대(`[1][2]`, `[2]/[1]`), 4대(`[3][1][2][4]`, `[3 4]/[1 2]`), 6대(`[5][3][1][2][4][6]`, `[5 4 6]/[2 1 3]`), 울트라와이드 단일 가상 메인 등 선택 시 필요한 가상 모니터를 자동 생성/정리하고 **Windows 디스플레이 좌표를 1:1 원자 동기화**합니다.
- **모드별 `"내 배치"` & 마지막 공간 상태 자동 복원**: `DeX` · `화면공유` · `PC 리모트` 모드별로 저장한 배치와 마지막 곡률·크기·거리·해상도를 독립 저장·복원합니다.
- **안전한 자동 정리**: 연결 해제·앱 종료·타임아웃·호스트 종료 시 생성된 Windows 가상 모니터를 100% 자동 회수합니다.

---

### 3. 저지연 3-Lane 영상 파이프라인 & 전용 입력 패스트레인 · 양방향 입력
- **적응형 VFR(`ddagrab dup_frames=0`) & 3-Lane 병렬 VideoTCP**: 정지 화면에서는 대역폭·CPU를 최소화(`0.1~3.1 Mbps`)하고, 게임·영상 모션 시 즉각 `90+ Mbps`로 확장되며, 6모니터 동시 구동 시에도 Dual-dGPU(NVENC/AMF) 자동 분산과 Zero-Copy `SurfaceEntity` 직결로 끊김을 최소화합니다.
- **전용 저지연 입력 레인 (`UDP 19404 · DSCP EF`)**: 마우스·키보드·터치·듀얼센스 패킷을 영상 전송 큐와 물리적으로 분리해 고비트레이트 스트리밍 중에도 입력 밀림을 차단합니다.
- **양방향 입력 & 오디오 브리지**: `AURA → PC` (키보드·마우스·터치·듀얼센스·마이크)와 `PC → AURA` (경계 이탈 / `Ctrl+Alt+S` 역방향 마우스·키보드 확장, PC 사운드 → 아우라 스피커)를 지원합니다.

![AuraConnect Settings](media/settings_pc_remote.png)

---

### 4. 가벼운 Windows 11 미니멀 트레이 호스트 (`AuraConnect Host`)
- **로컬 LAN 전용 보안 설계**: UPnP/포트포워딩을 사용하지 않으며, TLS 1.3 제어 채널과 AES-128-GCM 미디어/입력 암호화만 허용합니다.
- **미니멀 트레이 UI**: 연결 상태, 자동 감지된 GPU 인코더(`NVENC` / `AMF` / `QuickSync`), 6자리 PIN + QR, 등록 기기별 mTLS 1-클릭 해제, 트레이 우클릭 긴급 복구(`가상 모니터 강제 전체 해제`, `VDD 드라이버 메모리 초기화`, `방화벽 허용`)를 제공합니다.

<p align="center">
  <img src="media/host_windows_tray.png" alt="AuraConnect Windows Host" width="380">
</p>

---

## 📥 다운로드 및 설치 가이드 / Download & Quick Start

### 사전 준비 (Requirements)
1. **XREAL Aura (Android XR / API 33+)** + **[Shizuku](https://shizuku.rikka.app/)** (무선 디버깅 실행)
2. **Windows 11 64-bit PC** (유선 LAN 또는 5GHz Wi-Fi 권장; 가상 멀티모니터 기능 사용 시 Cherry Virtual Display Driver 및 FFmpeg 자동 연동)

### 설치 순서
1. **XREAL Aura 설치**: **[AuraConnect-v0.1.0.apk](https://github.com/ppej1/AuraConnect-Release/releases/latest/download/AuraConnect-v0.1.0.apk)** 다운로드 후 기기에 설치하고 Shizuku 권한을 허용합니다.
2. **Windows PC 설치**: **[AuraConnectHost-v0.1.0-win64.zip](https://github.com/ppej1/AuraConnect-Release/releases/latest/download/AuraConnectHost-v0.1.0-win64.zip)** 압축을 해제하고 `AuraConnectHost.exe`를 실행합니다.
   - *(최초 실행 시 Windows 방화벽 경고가 뜨면 `개인 네트워크`를 허용하거나, 트레이 우클릭 → `로컬 LAN 방화벽 허용`을 선택하세요.)*
3. **최초 1회 보안 페어링**: AuraConnect 로비에서 **`PC 리모트 (새 PC 탐색)`**을 눌러 발견된 PC를 선택하고, PC 호스트 창에 표시된 **6자리 PIN** 또는 **QR**로 페어링합니다. 이후에는 로비에 생성된 PC 카드를 눌러 바로 연결할 수 있습니다.

---

## ⚠️ v0.1.0 프리뷰 안내
- 본 `v0.1.0`은 최초 공개 릴리즈입니다.
- 오픈소스 라이선스 고지는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)를 참고해 주세요.
