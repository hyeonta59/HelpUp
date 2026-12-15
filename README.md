# 🚨 HelpUp (헬프업)

## 📌 Overview
<img width="952" height="516" alt="image" src="https://github.com/user-attachments/assets/64cf6472-69b4-4cfe-a917-8dbc22fefa4f" />

응급 상황 시 사용자가 신속하고 직관적으로 구조 요청과 위치 정보를 전송하고, 상황별 응급 처치 안내를 받을 수 있도록 설계된 안드로이드 기반 긴급 대응 애플리케이션입니다.

일상 또는 예기치 못한 응급 상황에서 사용자의 상태와 주변 환경에 맞춰 다양한 방식으로 도움을 요청하고 대응할 수 있도록 긴급 호출, 연락처·메시지·위치 전달, 센서 및 환자 모드, 응급 처치 안내 기능을 통합했습니다.

- **개발 기간:** 2024.08.27 – 2024.12.16
- **개발 인원:** 팀 프로젝트
- **담당 역할:** CM, UI/UX 설계 및 화면 구현, SOS 호출 및 주요 기능 개발
- **주요 기능:** SOS 긴급 호출, 비상 연락처 관리, 긴급 메시지 전송, 위치 정보 전달, 사용자 설정, 센서 및 환자 모드 관리, 응급 처치 안내

---

## 🛠️ Tech Stack

| 구분 | 기술 |
| --- | --- |
| **Language** | Java |
| **Platform & IDE** | Android, Android Studio |
| **Frameworks & APIs** | Android View, Android Sensors Framework, TTS API, SMS API, Location Services |
| **Build System** | Gradle (Kotlin DSL) |

---

## 💡 Contribution

프로젝트에서 **CM 및 안드로이드 애플리케이션 UI/UX 설계·개발과 SOS 호출 등 주요 기능 구현**을 담당했습니다. 응급 상황에서 사용자가 필요한 기능을 빠르게 찾고 실행할 수 있도록 화면 흐름을 구성하고, 센서·타이머·일정·메시지 설정과 긴급 호출·메시지·위치 전송 기능을 구현했습니다.

- **프로젝트 관리 (CM):** 팀 내 진행 상황 및 작업 일정 조율, 프로젝트 산출물 관리
- **SOS 호출 기능:** 버튼 및 설정 조건에 따른 긴급 호출 흐름 설계·구현
- **사용자 설정 기능:** 센서 민감도, 타이머, 일정 및 메시지 등 사용자 맞춤형 설정 화면과 기능 구현
- **긴급 메시지 및 위치 전송:** 비상 연락처 관리와 긴급 메시지 발송, 위치 정보 전달 기능 연동
- **UI/UX 설계 및 구현:** 주요 기능별 화면 구성과 사용자 조작 흐름 설계 및 안드로이드 UI 구현

---

## 🏗️ Architecture

<img width="2007" height="986" alt="image" src="https://github.com/user-attachments/assets/6c77bf4f-e89f-41ec-9e4a-728fc4f9e139" />

Service Layer, Middleware Layer, Library Layer로 구성된 계층형 아키텍처를 기반으로 긴급 호출부터 센서·위치 정보 처리, 응급 처치 안내까지 각 기능을 모듈화한 구조입니다.

- **Service Layer:** 긴급 호출, 연락처 관리, 사용자 설정, 위치 정보, 응급 처치 안내 등 사용자에게 제공되는 주요 서비스
- **Middleware Layer:** 연락처 관리, 메시지 전송, 센서 관리, 위치 정보, 환자 모드 관리, 데이터 관리 모듈
- **Library Layer:** Android View, Android Sensors Framework, TTS API 등 안드로이드 플랫폼 기반 기능 활용

---

## 🖼️ UI & Visualization

사용자가 응급 상황에서 필요한 기능을 직관적으로 선택하고 실행할 수 있도록 주요 기능별 화면을 구성했습니다.

<img width="526" height="472" alt="image" src="https://github.com/user-attachments/assets/e83f276c-fe5a-4df1-bf91-50c6bee083bf" />


- **SOS 긴급 호출:** 긴급 상황에서 구조 요청을 실행할 수 있는 메인 화면
- **연락처 및 메시지 관리:** 보호자와 비상 연락처 등록 및 긴급 메시지 관련 설정 화면
- **사용자 설정:** 센서 민감도, 타이머, 일정 및 메시지 설정 화면
- **위치 정보:** 현재 위치 확인 및 긴급 상황 시 위치 전달 기능 화면
- **응급 처치 안내:** 환자 모드에 따른 호흡·심장 관련 응급 처치 정보 제공 화면

---

## 💡 Motivation & Expected Impact

응급 상황에서는 사용자의 신체 상태와 주변 환경에 따라 신속한 도움 요청과 적절한 초기 대응이 중요합니다. 이에 누구나 직관적으로 조작할 수 있는 긴급 대응 애플리케이션을 구현하고자 했습니다.

- **맞춤형 긴급 대응:** 사용자 설정과 환자 모드를 통해 다양한 상황에 대응할 수 있는 환경 제공
- **신속한 구조 요청:** 긴급 호출과 연락처·위치 정보 전달을 통한 초기 대응 지원
- **응급 정보 접근성:** 상황별 응급 처치 안내를 제공해 위급 상황에서 필요한 정보에 쉽게 접근할 수 있도록 지원

---

## 📂 Structure

```text
HelpUp-SOS-Application/
├── .idea/
├── app/
├── gradle/
├── .gitignore
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── README.md
└── settings.gradle.kts
