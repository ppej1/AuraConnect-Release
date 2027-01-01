# AuraConnect v1.0.0 Release Notes

## Highlights (주요 변경 사항)
- **공간 멀티모니터 PC 리모트 (Remote Workspace):**
  - 무-UAC `MttVDD` 가상 모니터 자동 생성/소멸(홈 최대 5대 / 공간 최대 6대), 원스텝 목표 해상도 생성, 물리 모니터 축소 미러 & 공존 토글, 비정상 종료 시 자동 원복 Watchdog & `Ctrl+Alt+Shift+R` 긴급 복구.
  - `WgcMonitorCapturer` D3D11 GPU 제로카피 캡처 + `D3D11ZeroCopyVideoEncoder` 하드웨어 MFT Zero-Copy HEVC 인코딩(더미 `FD_NUT` 패딩 제거, Peak-Constrained VBR) + 2-슬롯 비동기 Ping-Pong 폴백.
  - 하드웨어 무관 단일 GPU / 듀얼 GPU 자동 부하 분산(단일 4GB dGPU 시 `280x280` 적응형 ViT 그리드, 듀얼 dGPU 시 `392x392` 풀 해상도 분산).
- **Aura Playground (공간 시네마 · 웹 · 게이밍 놀이터):**
  - `AuraPlex` -> **`Aura Playground`** UI 리브랜딩 및 설정 내 **오픈소스 라이선스 및 출처 시트**(`OpenSourceLicensesSheet`) 추가.
  - 3D 공간 테마 5종(394석 3D 극장, 16K 지구, 토성 우주, 심해 오로라, 암전), RCAS/Anime4K/OST 블랙 리프트/HDR 톤매핑, 4D 공간 음향 DSP.
  - PC GPU 실시간 AI 2D→3D + 4K 업스케일(NAS · 웹앱 · PC 앱 통합), 최신 시청 회차 자동 매칭 이어보기, BYOK 메타데이터 허브(TMDB/AniList/TheTVDB/OMDb), PC 게임 원격 실행(`PcAppWindowRouter`) & 무선 게임패드(`ViGEmBus`).
- **PC USB-C 유선 안경 직결 (`DirectGlasses`):**
  - 0ms 지연 스왑체인 직출력, Full-SBS(`3840x1080`) HPD 전환 후 MttVDD 자동 재부착 & WGC-GPU 즉시 폴백, 단일 dGPU DirectML 라우팅 수정.
- **보안 강화:**
  - `C:\ProgramData\AuraConnectHost` `SYSTEM` 예약 작업 디렉터리 SID ACL 잠금, CSPRNG 6자리 PIN + 5회 실패 60초 잠금 + 상수 시간 비교, 사설 LAN 전용 ISO UNC 가드, Android Keystore AES-256-GCM 평문 무중단 암호화 마이그레이션(`allowBackup="false"`).
