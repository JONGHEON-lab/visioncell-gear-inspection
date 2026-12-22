# VisionCell — 제품 자동 측정 계측 장비 제어 시스템

비전 기반 **기어 검사·이송 자동화 라인**입니다. 카메라로 기어의 외관과 높이를 검사하고, 결과에 따라 정상/불량을 분류한 뒤 로봇팔 적재와 AGV 운반까지 연결합니다. 검사·운반 이력은 중앙 서버에 기록해 품질 추적이 가능하도록 했습니다.

- 과정: 2026 AI 머신비전 제어SW 과정 최종 프로젝트 (4팀, 7명)
- 기간: 2026.11.09 ~ 2026.12.17
- 기술: C# / WPF (.NET 8), OpenCvSharp4, Python, Raspberry Pi 5, Arduino Uno·Mega, ESP 기반 AGV, Wi-Fi·HTTP·TCP·USB 시리얼 통신, Ollama(Qwen3 4B) AI 도우미

## 시연영상

[![시연영상 보기](https://img.youtube.com/vi/NdTe2JOzWw4/hqdefault.jpg)](https://youtu.be/NdTe2JOzWw4)

▶ [YouTube에서 시연영상 보기](https://youtu.be/NdTe2JOzWw4)

## 내 담당 (노종헌) — CAM2 검사부

| 담당 | 내용 | 주요 파일 |
|---|---|---|
| 기어 상단 검출 | OpenCvSharp 기반 상단 외관 검사: 기어 윤곽·구멍 직경 측정, 색상 비교, QR 판독(제품 ID) | `소스/VisionCell.Cam2Inspection/Upper*.cs` |
| 기어 측면 검출 | 측면 카메라로 기어 높이 측정: 벨트 접촉선·에지 쌍 검출, 캘리브레이션 | `소스/VisionCell.Cam2Inspection/Side*.cs`, `BeltContactLine.cs`, `Inspection/` (보정값) |
| 비상정지 버튼 | Raspberry Pi 5 GPIO18 NC 비상정지 입력 감시, PC로 `ESTOP`/`ESTOP_CLEAR` 전달 | `장비/CAM2/cam2_reject_pi.py`, `소스/VisionCell.Wpf/RejectPiConnection.cs` |
| 검출화면 UI | 상단·측면 검사 사진, 판정 결과, 불량 사유를 보여주는 CAM2 검출 화면 | `소스/VisionCell.Cam2Inspection/InspectionPage.html`, `소스/VisionCell.Wpf/Cam2Screen.xaml(.cs)`, `소스/VisionCell.Wpf/InspectionAdmin/` |

## 팀 구성 및 담당

| 이름 | 역할 |
|---|---|
| 정원형 (팀장) | 불량품 운반 AGV, AGV 화면 UI, iOS 앱, 시스템 통합 |
| 박지수 (부팀장) | 공급부 로봇팔 제어, 기어 인식 카메라(CAM1), 공급 상세 UI, AI 도우미(LLM) |
| 김채연 | 정상품 운반 AGV, WPF 상세 모니터링 및 설정 UI |
| **노종헌** | **기어 상·측면 검출, 비상정지 버튼, 검출화면 UI** |
| 문성찬 | 적재 로봇팔 제어, 적외선 센서, CAM3 적재 인식, 적재 상세 UI, AI 도우미(LLM) |
| 장서진 | 통신 서버 구축, DB 설계·구현, 하드웨어 제어, 중앙 서버 UI, Android 앱 |
| 홍석민 | 하드웨어 제어, 작업자 메인 UI, WPF GUI |

## 시스템 흐름

```
CAM1 공급부 (로봇팔이 기어 집어 투입)
  → 컨베이어 → CAM2 검사부 (상단 외관 + 측면 높이 검사, 불량은 서보로 분류)
  → CAM3 적재부 (로봇팔이 파렛트 빈 칸에 적재)
  → AGV 운반 (정상품 / 불량품)
작업자 PC(WPF) ↔ 중앙 서버(DB) ↔ 관리자 PC · 모바일 앱
```

## 폴더 구조

```
소스/
  VisionCell.Wpf/            작업자 PC 메인 프로그램 (WPF, VisionCell.sln)
    InspectionAdmin/         검사 화면/관리 UI 라이브러리
    Assistant/               AI 도우미 (Ollama)
    PalletArm/, SupplyArm/   적재·공급 로봇팔 연동
  VisionCell.Cam2Inspection/ CAM2 상단·측면 검사 (OpenCvSharp)
  VisionCell.Supply/         CAM1 공급부 비전·모션
  Teaching.Core/             로봇팔 티칭·자세 보간
장비/
  CAM1/  공급부 Raspberry Pi relay + Arduino Uno 펌웨어
  CAM2/  불량 분류 서보 + 비상정지 (Raspberry Pi 5)
  CAM3/  적재 로봇팔 Wi-Fi 브리지
  AGV1/  정상품 AGV (Wi-Fi 펌웨어)
  AGV2/  불량품 AGV 브리지
Inspection/   CAM2 검사 보정값 (카메라·게이지·색상 기준)
저장데이터/   파렛트 영역·자세 데이터
teaching-arm-v1.json   로봇팔 티칭 데이터
```

## 빌드 및 실행

1. Visual Studio 2022 + .NET 8 SDK 설치
2. `소스/VisionCell.Wpf/VisionCell.sln` 열고 빌드 (NuGet 패키지 자동 복원)
3. 배포 실행 시 `Windows-x64_CAM3_ServerEvents/` 폴더에 게시(publish)한 뒤 `Start_VisionCell.cmd` 실행
4. 장비 쪽 접속 키는 코드에 넣지 않고 환경변수로 받습니다: `CAM2_REJECT_KEY`, `ARM_TOKEN`, `TEACHING_TOKEN`
5. AGV1 펌웨어의 `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD`는 사용하는 Wi-Fi로 바꿔야 합니다.

## 참고

- 중앙 서버와 모바일 앱(Android/iOS) 코드는 이 저장소에 포함되어 있지 않습니다.
- 빌드 결과물(exe)과 발표자료는 용량 문제로 제외했습니다.
- `장비/로컬보관코드_실장비일치미확인/`은 실제 장비에 올라간 버전과 일치 여부를 확인하지 못한 백업 코드입니다.
