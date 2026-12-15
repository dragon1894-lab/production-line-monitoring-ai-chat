# 📱 생산라인 모니터링 AI 상담 채팅 프로그램 — 서버 · DB · 통합 · YOLO 재학습

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/ASP.NET%20Core%208-512BD4?style=flat&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/WinForms-0078D4?style=flat&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/YOLO-111F68?style=flat&logo=yolo&logoColor=white"/>
  <img src="https://img.shields.io/badge/ONNX-005CED?style=flat&logo=onnx&logoColor=white"/>
</p>

<p align="center">
  컨베이어 위 휴대폰을 YOLO로 검사하고, 설비 문제는 AI 상담과 관리자 채팅으로 대응하는 생산라인 모니터링 시스템에서<br/>
  <b>API 서버 · DB · 앱–서버 통신 · 5명 코드 통합</b>을 맡았고, 후반에는 <b>YOLO 모델 재학습</b>까지 맡았습니다.
</p>

<p align="center">
  모블평생교육원 2차 프로젝트 · 2026.10.16 ~ 10.27 · 5명
</p>

---

## 📌 프로젝트 개요

컨베이어로 이동하는 휴대폰을 카메라와 YOLO로 검출해 기종·파손을 판정하고, 설비 문제가 생기면 작업자가 AI 상담과 관리자 채팅으로 대응하는 시스템입니다.

저는 **ASP.NET Core API 서버와 DB, 앱–서버 통신, 팀 코드 통합**을 맡았습니다. 후반에 컨베이어 위에서 기종 인식이 안 되자, 사진을 직접 찍고 라벨링해 **기종별로 나뉘어 있던 YOLO 모델 14개를 통합 모델 하나로 다시 학습**시켰습니다(v1 → v5). 코드는 AI 코딩 도구와 함께 작성했고, 기능 결정·조원 코드 통합·시험과 검증을 직접 했습니다.

이 저장소에는 **제가 맡은 서버 · 공용 코드만** 있습니다. 관리자 앱, 작업자 앱, 영상처리 앱 코드, AI 상담, 아두이노 펌웨어는 팀원 담당이라 설명만 남겼습니다.

<p align="center">
  <img src="docs/images/architecture.jpg" width="90%"/><br/>
  <sub>프로그램 구성도</sub>
</p>

## 🎥 시연 영상

[![시연 영상](https://img.youtube.com/vi/vsyKdfVnQmM/0.jpg)](https://youtu.be/vsyKdfVnQmM)

▶ [시연 영상 보러가기](https://youtu.be/vsyKdfVnQmM)

---

## ⚙️ 주요 기능 (내 담당)

### 서버 · DB · 통신 (C#)

| 구분 | 한 일 |
|---|---|
| API 서버 | C# ASP.NET Core 8 서버, 기능별 API 28개. 요청마다 로그인 토큰과 라인 접근 권한 확인 (401·403) |
| DB | SQLite + EF Core, 표 9개. 마이그레이션으로 표 구조 자동 갱신 |
| 통신 | 관리자·작업자 앱과 HTTP REST/JSON (TCP 5050). 요청·응답 형식은 공용 DTO(`00_Shared`) 하나로 공유 |
| 서버 탐색 | 관리자 앱 [서버 켜고 접속], 작업자 앱은 UDP 5051 브로드캐스트로 같은 네트워크의 서버를 자동으로 찾음 |
| 기록 | 센서·벨트 상태 10초마다 + 상태 변경 시 저장(7일 보관), 요청 번호로 같은 검사 중복 저장 방지, 통신 기록 7일 후 CSV 백업 |
| 보고서 | 로그인부터 종료까지의 기록을 보고서 CSV로 저장 (관리자 [보고서 저장] + 앱 종료 시 자동 저장) |
| 통합 | 5명의 코드를 한 솔루션으로 합치고 빌드·병합 규칙 관리 |
| 학습 데이터 | 컨베이어 환경 사진 568장 촬영·라벨링 → YOLO 재학습 데이터 제공 |

<p align="center">
  <img src="docs/images/server_architecture.jpg" width="85%"/><br/>
  <sub>서버 구성도</sub>
</p>

<p align="center">
  <img src="docs/images/server_connect.jpg" width="70%"/><br/>
  <sub>관리자 앱 [서버 켜고 접속]과 작업자 앱 서버 자동 탐색</sub>
</p>

### 코드 통합 (팀원 코드에 반영한 것)

이 저장소에는 서버·공용 코드만 남겼지만, 5명의 코드를 한 솔루션으로 합치면서 팀원 코드에 직접 반영한 내용입니다.

| 대상 | 반영한 것 |
|---|---|
| 공용 (`00_Shared`) | 앱·서버가 함께 쓰는 DTO 관리, 단체 채팅 형식·API 클라이언트, 두 앱이 같이 쓰는 채팅 화면·서버 연결 창 추가. 형식 변경은 팀 합의 후 통합 담당이 반영 |
| 관리자 앱 | 단체 채팅 버튼과 안 읽은 메시지 수 표시, 화면 배율 175%에서 글자 잘림 수정, 사용자 추가 시 아이디 규칙·중복 안내 팝업 |
| 작업자 앱 | 메뉴에 단체 채팅 추가, AI 상담 대기 시간 35초로 변경, 팀 결정에 따라 AI 대화 PC 저장 제거, 화면 배율 수정 |
| AI 상담 | AI 모듈 병합, 서버에 AI 설정·키 저장·단체 채팅 등록 |
| 영상처리 | 검사 결과 저장 칸(기종·신뢰도·사진 여부) 추가와 같은 검사 중복 저장 방지 |
| 병합 규칙 | 각자 자기 폴더만 수정, 공용 형식은 합의 후 변경, `main`에는 빌드되는 코드만 하루 한 번 병합 |

통합 후 확인: 빌드 경고 0 · 오류 0, 서버 시험 48개, 실제 앱 화면 시험 17개 통과 (10/20).

### YOLO 재학습 (후반 투입)

YOLO는 팀원 담당이었지만, 후반에 컨베이어 위 폰을 다른 기종으로 판정하는 문제가 생겨 제가 사진을 찍고 라벨링하며 모델을 다시 만들었습니다. 학습은 학습 PC에서 AI 도구로 돌리고, 결과를 컨베이어에서 확인하며 고쳤습니다.

| 버전 | 바꾼 것 | 결과 |
|------|---------|------|
| 이전 | 기종·파손별 모델 **14개를 동시에** 실행 | 1장 판정 **약 960ms**, 컨베이어 정상 폰 8장이 **모두 불량** |
| v1 · v2 | 기종 5종을 `yolo26n` 기반 **통합 모델 하나**로 학습 (v2에서 중복 사진 61장 제거) | 1장 **약 60~70ms**, 같은 8장에서 정상 → 불량 **0장** |
| v3 | 우드락으로 덮은 컨베이어에서 사진 **568장 직접 촬영 · 라벨링** 추가 | 컨베이어 시험 사진 **21/74 → 74/74** |
| v4 | 15 Pro를 12 Pro 실버로 착각 → 15 Pro 사진 50장을 새로 찍어 추가 (35장 학습, 15장 시험) | 15 Pro 시험 **4/15 → 15/15** |
| **v5 (최종)** | 불량을 깨진 아이폰 8 / 깨진 12 Pro Max 두 클래스로 나눔 (6클래스) | 학습에 안 쓴 사진 **153/155**, 검증 P · R 0.993, mAP50 0.991 |

<p align="center">
  <img src="docs/images/yolo_v5_metrics.png" width="85%"/><br/>
  <sub>v5 학습 중 성능 변화 (검증 사진 228장, 178회째 모델 사용)</sub>
</p>

> 시험 사진은 학습 사진과 같은 날 · 같은 환경에서 찍어 점수가 실제보다 높게 나올 수 있습니다.

---

## 🧩 문제 해결

| 문제 | 원인 | 해결 | 결과 |
|------|------|------|------|
| **서버가 두 대 켜짐** | 두 PC가 각자 서버를 켜서(앱 기본 주소 127.0.0.1) 단체 채팅이 서로 안 보임 | 관리자 앱에서만 서버를 켜고, 작업자 앱은 UDP 브로드캐스트로 서버 IPv4를 찾아 접속 | 같은 네트워크에서 서버 한 대로 통일 |
| **단체 채팅 저장 실패** | 20명 동시 전송 시험 15번 중 2번 실패 (백신·색인이 방금 쓴 파일을 잠시 잠금) | 실패하면 잠시 기다렸다가 최대 10번 다시 저장 | 30번 모두 저장 |
| **컨베이어 위 기종 오인식** | 모델 14개를 동시에 돌리고, 학습 사진에 컨베이어 환경이 없었음 | 통합 모델 하나로 바꾸고, 우드락 컨베이어 사진 568장을 찍어 재학습 | 960ms → 60~70ms, 21/74 → 74/74 |

---

## 🔄 시스템 구조 (팀 전체)

- **검사:** 카메라 영상에서 YOLO26n(ONNX)으로 휴대폰 기종 4종과 파손 2종을 연속 검출. 벨트는 멈추지 않고 제품마다 결과와 사진을 한 번 저장
- **문제 처리:** 작업자 발생 → 확인 → 조치 중 → 완료 요청 → 관리자 종결(또는 반려). 문제별 1:1 관리자 채팅
- **AI 상담:** Gemini 기반 상담, 키가 없거나 실패하면 매뉴얼(`Manuals.json`) 답변으로 전환
- **단체 채팅:** 활성 계정 전원 참여
- **관리자:** 전체 라인 현황, 사용자·라인 권한 관리, 원격 정지, 검사 이력·통계, 보고서 CSV
- **장비:** Arduino Mega 2560이 컨베이어(PUL/DIR), 회전 분류판 서보, 온습도·가스 센서, LED, 긴급 정지 제어

| 하드웨어 | 보고서 화면 (예시 데이터) |
|---|---|
| ![하드웨어 구성](docs/images/hardware.jpg) | ![보고서 화면](docs/images/report_example.jpg) |

---

## 📊 시험 결과

| 시험 | 결과 |
|---|---|
| 솔루션 빌드 | 경고 0 · 오류 0 |
| 서버 API 시험 / 실제 앱 화면 시험 | 48개 통과 / 17개 통과 (10/20) |
| 단체 채팅 20명 동시 전송 | 재시도 적용 후 30회 모두 저장 |
| 통합 시험 (컨베이어 PC) | 156개 통과 (10/23) |
| 컨베이어 시험 사진 74장 기종 판정 | 기존 모델 21/74(28.4%) → 568장 추가 재학습 후 74/74 |
| YOLO v5 (학습에 안 쓴 사진) | 153/155 |

---

## 📁 프로젝트 구조

```
production-line-monitoring-ai-chat/
├── 03_Server/ProductionLine.Server/   # ASP.NET Core 8 API 서버 + SQLite DB
│   ├── Program.cs                     # 서버 생성, 포트 5050, DB 연결, 서비스·API 등록
│   ├── Infrastructure/                # 인증, 저장·조회, 기록, 보고서, 서버 탐색, 단체 채팅
│   ├── Persistence/                   # DB 표 정의
│   └── Migrations/                    # EF Core 마이그레이션
├── 00_Shared/
│   ├── ProductionLine.Shared/         # 앱과 서버가 함께 쓰는 DTO · API 클라이언트 · 서버 탐색
│   ├── ProductionLine.ConnectUI/      # 서버 연결 창
│   └── ProductionLine.ChatUI/         # 단체 채팅 화면
└── docs/images/                       # 구성도, 화면, YOLO 성능 그래프
```

| 파일 | 하는 일 |
|---|---|
| `Program.cs` | 서버 생성, 포트 5050, DB 연결, 서비스 등록, API 등록 |
| `Infrastructure/AuthService.cs` | 로그인 토큰 발급·확인, 역할·라인 권한 검사 |
| `Infrastructure/AppStore.cs` | 계정·검사·문제·이력 저장과 조회, 중복 검사 저장 방지 |
| `Infrastructure/LineHardwareStore.cs` | 센서·벨트 상태 기록 (10초마다 + 상태 변경 시, 7일 보관) |
| `Infrastructure/LineReportService.cs` | 보고서 CSV 생성 |
| `Infrastructure/RequestLogService.cs` | 통신 기록 저장, 7일 후 CSV 백업 |
| `Infrastructure/ServerDiscoveryResponder.cs` | UDP 5051 서버 탐색 응답 |
| `Infrastructure/GroupChatStore.cs` | 단체 채팅 저장 (실패 시 재시도) |
| `Persistence/`, `Migrations/` | DB 표 정의와 마이그레이션 |

> 서버는 팀원이 만든 영상처리(`04_Vision`)·AI 상담(`05_AiAssistant`) 모듈을 참조하기 때문에 이 저장소만으로는 빌드되지 않습니다. 코드 구조와 구현 내용을 보여 주기 위한 정리본입니다.

---

## 🛠️ 기술 스택

| 분류 | 기술 |
|------|------|
| **서버** | C#, ASP.NET Core 8, REST/JSON (TCP 5050) |
| **DB** | SQLite, EF Core (마이그레이션) |
| **통신** | HTTP REST, UDP 5051 브로드캐스트 서버 탐색 |
| **앱 (팀)** | C# WinForms (관리자 · 작업자 앱) |
| **영상처리** | YOLO26n, ONNX (C# 앱에서 실행) |
| **AI 상담 (팀)** | Gemini API |
| **장비 (팀)** | Arduino Mega 2560 |

---

## 👥 팀 구성

| 이름 | 역할 | 담당 |
|------|------|------|
| 문성찬 | 팀장 | 학습 데이터 구축, YOLO 학습, ONNX 변환, 실시간 카메라 검출 |
| 장서진 | 부팀장 | C# WinForms 작업자 앱, 아두이노 시리얼 연동 |
| 공도현 | 팀원 | Gemini API 기반 AI 상담, 단체 채팅 |
| **김하균** | **팀원** | **ASP.NET Core API 서버 · DB, 앱 · AI 상담 연동, 5명 코드 통합, 후반 YOLO 재학습 (568장 촬영 · 라벨링, v1 → v5)** |
| 조영준 | 팀원 | C# WinForms 관리자 앱, 사용자 · 권한 관리, 원격 장비 제어 |

---

## 📝 한계

- 실제 컨베이어에서 깨진 폰 불량 분류는 끝까지 검증하지 못했습니다.
- 아이폰 8 · 12 Pro Max가 아닌 다른 기종의 파손은 약 69%만 불량으로 잡습니다 (학습 데이터에 없음).
- 로그인 토큰이 서버 메모리에만 있어서 서버를 다시 켜면 모두 다시 로그인해야 합니다.
