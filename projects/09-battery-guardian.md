# 배터리 지킴이

[최신 사용법과 AI 활용 기록](https://github.com/sukwon2000k/battery-guardian/blob/main/README.md)

**밤새 방전돼 아침 알람을 놓친 뒤**

자기 전에 영상을 보다가 잠들어도 다음 날 아침에는 알람을 들을 수 있어야 했습니다.

개인 앱 · 기획, 사용 흐름 설계, 테스트와 디자인 검수 · 코드 작성 AI

[← 전체 프로젝트](../README.md)　·　[Google Play](https://play.google.com/store/apps/details?id=com.sukwon.batteryguardian)　·　[소스 코드](https://github.com/sukwon2000k/battery-guardian)

| 보호 시간과 잔량 설정 | 야간 보호 화면 |
|:---:|:---:|
| <img src="../screens/bat1.webp" width="215" alt="보호 시간과 잔량 설정"> | <img src="../screens/bat2.webp" width="215" alt="야간 보호 화면"> |

## 사용 순서

1. 앱에서 보호 시간과 배터리 잔량 기준을 고릅니다. 사용할 기능에 필요한 권한을 설정합니다.
2. 미디어 일시정지, 홈 이동, 화면 잠금 중 원하는 동작을 고릅니다. 충전 중이나 통화 중인 경우에는 보호 동작을 건너뛰거나 보류합니다.
3. 아침에 보호 기록을 열어 실제로 실행된 동작을 확인합니다.

## 잔량 외에 살핀 조건

잠들기 전 유튜브를 보거나 게임을 하다 그대로 잠들었습니다. 아침에 보니 휴대폰이 방전돼 알람이 울리지 않았고, 그날 지각했습니다.

잔량만 보면 통화 중에도 화면이 잠길 수 있었습니다. 보호 시간, 충전 여부와 통화 상황을 함께 보도록 정했습니다. 배포한 앱을 제 휴대폰에서 사용하고 있습니다.

### 아침에 확인할 것

보호 기록에서 어떤 동작이 실행됐는지 확인합니다. 충전 중에는 자동 보호가 실행되지 않으며, 통화와 알람 때문에 보호를 보류한 경우는 실패로 세지 않습니다.

## 사용 기술

| 구분 | 도구와 기술 | 어디에 썼는지 |
| --- | --- | --- |
| 앱 화면 | Kotlin · Jetpack Compose | 보호할 시간과 잔량, 실행할 동작을 정합니다. |
| 기기 제어 | Android 접근성 서비스 · 미디어 제어 | 재생을 멈추거나 홈으로 이동하고 화면을 잠급니다. 통화 중에는 보류합니다. |
| 기기 저장 | AndroidX DataStore | 설정과 실행 기록을 휴대폰에서 관리합니다. 별도 서버 없이 동작합니다. |
| 빌드와 검증 | Android Studio · Gradle · JUnit | 보호 조건을 테스트하고 실제 기기에서 권한과 동작을 점검했습니다. |
| 배포 | Google Play Console | 테스트와 배포를 거쳐 직접 사용하고 있습니다. |

## 코드와 자료

[보호 조건](https://github.com/sukwon2000k/battery-guardian/blob/main/app/src/main/java/com/sukwon/batteryguardian/ProtectionEvaluator.kt) · [설정 저장](https://github.com/sukwon2000k/battery-guardian/blob/main/app/src/main/java/com/sukwon/batteryguardian/SettingsRepository.kt) · [검증](https://github.com/sukwon2000k/battery-guardian/blob/main/TESTING.md)

---

[전체 프로젝트](../README.md)　·　[다음 프로젝트 · 조달로 살아남기](https://github.com/sukwon2000k/jodalsurvival/blob/main/README.md)
