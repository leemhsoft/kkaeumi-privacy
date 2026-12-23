# 깨우미 (Kkaeumi)

버스나 지하철에서 내릴 곳에 가까워지면 진동과 한국어 음성으로 알려 주는 Android 앱입니다. 목적지를 저장하고 목록에서 한 번 누르면 알람 대기가 시작됩니다.

**[설치용 APK 다운로드](./kkaeumi.apk?raw=true)** · **[사용 설명서 바로 읽기](./사용설명서.md)** · **[버튼으로 연습하는 HTML 설명서](./사용설명서.html)**

GitHub에서 HTML 파일을 선택하고 **Download raw file**로 저장한 뒤 브라우저에서 열면 알람을 연습할 수 있습니다. 설명서의 APK 다운로드 버튼을 사용하려면 HTML과 APK를 같은 폴더에 두세요.

Android 8.0 이상과 Google Play 서비스가 필요합니다. 이 저장소에 포함된 APK의 버전은 1.0.1입니다.

## 처음 사용하기

1. 휴대전화에서 APK를 열어 설치하고 깨우미를 실행합니다.
2. 정확한 위치와 알림을 허용하고 기기의 위치 서비스를 켭니다.
3. **목적지 추가**에서 역 이름이나 주소를 검색해 저장합니다. Google 지도에서 장소를 선택하고 **공유 → 깨우미**로 보내도 됩니다.
4. **저장한 목적지**에서 내릴 곳을 누릅니다. 화면 상단에 목적지와 남은 거리가 표시되면 알람 대기 중입니다.

목적지 오른쪽 **⋮ → 즐겨찾기에 넣기**로 두 곳 이상 등록하면 **자주 가는 곳**에서 별표 항목을 길게 눌러 좌우로 옮길 수 있습니다. 짧게 누르면 알람 대기가 시작됩니다.

기본 설정에서는 목적지까지 직선거리 5km 부근에서 한 번 안내하고, 2km 부근에서 반복 알람을 울립니다. **알림 설정**에서 거리를 바꿀 수 있습니다. 음성 안내는 이어폰이 감지되고 미디어 볼륨이 켜져 있을 때 작동합니다.

## 소스에서 빌드하기

JDK 17과 Android SDK Platform 36을 준비합니다. Android Studio에서 저장소 루트를 열거나, 터미널에서 `JAVA_HOME`과 `ANDROID_HOME`을 설정한 뒤 Gradle Wrapper를 실행합니다.

| 작업 | Windows PowerShell | macOS 또는 Linux |
| --- | --- | --- |
| 테스트 및 린트 | `.\gradlew.bat :app:testDebugUnitTest :app:lintRelease` | `sh gradlew :app:testDebugUnitTest :app:lintRelease` |
| 개발용 APK | `.\gradlew.bat :app:assembleDebug` | `sh gradlew :app:assembleDebug` |
| 릴리즈 APK | `.\gradlew.bat :app:assembleRelease` | `sh gradlew :app:assembleRelease` |

개발용 APK는 `app/build/outputs/apk/debug/app-debug.apk`에 생성됩니다. 공개 소스의 릴리즈 빌드 결과는 `app/build/outputs/apk/release/app-release-unsigned.apk`입니다. 직접 배포할 때는 Android Studio의 **Generate Signed Bundle / APK**에서 본인의 서명키를 사용하세요.

앱은 Kotlin 2.3.21과 Jetpack Compose로 작성했으며 Gradle 8.14.9와 Android Gradle Plugin 8.13.2를 사용합니다. [앱 소스](./app/src/main/java/leemh/kkaeumi/aab/)와 [단위 테스트](./app/src/test/java/leemh/kkaeumi/aab/)를 확인할 수 있습니다.

## 위치와 저장 데이터

목적지와 알림 설정은 기기에 저장됩니다. 장소 검색과 Google 지도 단축 링크 해석에는 외부 서비스가 사용됩니다. [개인정보처리방침](https://leemhsoft.github.io/kkaeumi-privacy/privacy-policy.html)
