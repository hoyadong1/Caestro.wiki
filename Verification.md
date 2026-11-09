# 빌드·테스트와 검증 범위

## 소스 빌드와 테스트

- Android Studio, Android SDK API 37의 `android.car.jar`, JDK 17 이상이 필요합니다. 최소 실행 API는 28입니다.
- `local.properties`에 `sdk.dir`을 지정하거나 `ANDROID_SDK_ROOT`를 설정합니다.
- Pleos Vehicle SDK 2.3.2는 [`settings.gradle`](https://github.com/hoyadong1/DriveSoundtrack/blob/master/settings.gradle)에 등록된 Pleos Maven 저장소에서 가져옵니다.

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest
```

macOS/Linux에서는 `./gradlew`를 사용합니다. 단위 테스트는 기기 없이 합성 엔진을 검사합니다. `SoundModelCheckTest`는 신호별 상태와 값 범위를, `InstrumentAudioCheckTest`는 각 악기 입력이 실제 PCM 출력을 바꾸는지, `HarmonyCheckTest`는 세 모드의 화음과 1~6개 악기 합주, 긴 속도 시나리오를, `ClickFreeTest`는 저속에서 음이 바뀔 때 클릭이 없는지, `SteeringResponseTest`는 핸들 방향으로 소리가 기우는지 검사합니다.

제출용 release APK를 다시 빌드하려면 저장소에 포함되지 않은 `signing.properties`와 서명키가 필요합니다. 제공된 APK는 서명 검증을 마쳤으며 서명키·비밀번호는 저장소에 없습니다.

## 검증 범위와 남은 항목

0.7.4 디버그·릴리스 빌드와 단위 테스트, 릴리스 APK 서명 검증을 마쳤습니다. Pleos 에뮬레이터에서 Virtual Console의 D단 속도가 앱에 전달되고, 속도에 따라 악기가 더해지며, 주행 중에도 화면과 재생이 유지되는 것을 확인했습니다. 콘솔의 앞 와이퍼 켜기·끄기가 앱의 와이퍼 콜백으로 전달되는 것도 확인했습니다. 정차 시나리오 재생 중 실제 차량이 5 km/h 이상으로 움직이면 음악을 멈추지 않고 실제 속도로 이어받습니다. 실제 차량 센서 시험은 아닙니다. 청취자가 모든 속도에서 편곡을 선호하는지, 소리만으로 속도대를 알아맞히는지는 아직 평가하지 않았습니다.

Pleos v2.1 AVD에는 `android.car.permission.READ_CAR_PEDALS` 권한이 없어 **실제 가속 페달값은 검증되지 않았습니다**. 스피커 출력 오디오의 루프백 녹음, Pleos `DrivingMode` 변경, 실제 차량 주행, 차량 서비스 재연결도 아직 검증되지 않았습니다.
