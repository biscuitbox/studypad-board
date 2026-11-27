# 스터디패드 만들기

2.8인치 ESP32 터치 보드(E32R28T)로 지뢰찾기·영어 단어·상식 퀴즈·날씨 탁상시계가 들어간 공부 단말기를 만드는 메이커 동아리 자료입니다.
같은 코드가 교탁 도우미 보드 **ES3C28P**(ESP32-S3)에서도 돌아갑니다 — 도구 → 보드에서 `ESP32S3 Dev Module`, Partition Scheme `Huge APP`.

- 사이트: https://biscuitbox.github.io/studypad-board/
- 보드 코드: [downloads/StudyPad.zip](downloads/StudyPad.zip)
- 케이스(단색 STL): [downloads/StudyPad_case.zip](downloads/StudyPad_case.zip) — 교탁 도우미(ES3C28P) 케이스와 같은 파일

| 페이지 | 내용 |
| --- | --- |
| `index.html` | 홈 — 소개, 만드는 순서, 앱 미리 보기, 준비물 |
| `setup.html` | 설치·업로드 가이드 — 아두이노 IDE, 보드 매니저, 라이브러리 매니저, 업로드, 안 될 때 |
| `slides.html` | 설치·업로드 가이드 슬라이드 (36장) — 교실 TV용. ← → 키, 스와이프, 아래 막대의 단계 바로 가기 |
| `apps.html` | 앱 사용법 — 탁상시계(날씨·미세먼지), 와이파이 설정 포함 |
| `mods.html` | 코드 고쳐 보기 미션 |

`shots/`의 `ide_*.png` 그림은 이해를 돕기 위해 다시 그린 IDE 화면입니다. 실제 캡처로 바꾸려면 같은 파일 이름으로 덮어쓰면 됩니다.

## 컴파일 확인한 조합 (2026-11-27)

| 보드 매니저 esp32 | LovyanGFX | 결과 |
| --- | --- | --- |
| **3.3.13** | 1.3.0 | ✅ 컴파일 성공 (2.52MB / 3MB, Huge APP) |
| 4.0.0 | 1.3.0 | ❌ `Panel_CVBS.inl: dac_ll_... was not declared` |
| 4.0.0 | develop 브랜치 (11/25) | ✅ — LovyanGFX 새 버전이 나오면 4.0.0도 가능 |
| **3.3.13** · ESP32S3 Dev Module (ES3C28P) | 1.3.0 | ✅ 컴파일 성공 (2.53MB / 3MB, Huge APP) |

날씨·미세먼지: [Open-Meteo](https://open-meteo.com/) (CC BY 4.0) · 위치: [beaconDB](https://beacondb.net/), [ip-api.com](https://ip-api.com/)
