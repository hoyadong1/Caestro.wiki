# 개발과 실행

## 빌드와 테스트

- Android Studio, Android SDK API 37의 `android.car.jar`, JDK 17 이상이 필요합니다. 최소 실행 API는 28입니다.
- `local.properties`에 `sdk.dir`을 지정하거나 `ANDROID_SDK_ROOT`를 설정합니다.
- Pleos Vehicle SDK 2.3.2는 [`settings.gradle`](https://github.com/hoyadong1/Caestro/blob/master/settings.gradle)에 등록된 Pleos Maven 저장소에서 가져옵니다.

```powershell
.\gradlew.bat :app:testDebugUnitTest   # 음악 엔진 JUnit 검사
.\gradlew.bat :app:assembleDebug       # 디버그 APK
.\gradlew.bat :app:assembleRelease     # 서명 APK (저장소에 없는 signing.properties와 서명키 필요)
```

macOS/Linux에서는 `./gradlew`를 사용합니다. 단위 테스트는 기기 없이 합성 엔진을 검사합니다. `SoundModelCheckTest`는 신호별 상태와 값 범위를, `InstrumentAudioCheckTest`는 각 악기 입력이 실제 PCM 출력을 바꾸는지, `HarmonyCheckTest`는 세 모드의 화음과 1~6개 악기 합주, 긴 속도 시나리오를, `ClickFreeTest`는 저속에서 음이 바뀔 때 클릭이 없는지, `SteeringResponseTest`는 핸들 방향으로 소리가 기우는지, `PieceCheckTest`는 클래식 악보의 정합성, 모든 악기가 자기 단계에서 소리를 내는지와 음량, 앨범의 다음 곡 전환, 오리지널과의 음량 차이를 검사합니다. 실제 악기 테스트는 `src/main/assets/samples`를 직접 읽습니다.

미리듣기: `PREVIEW_PRESET=<0 Pulse · 1 Coast · 2 Neon · 3 캐논 · 4 전주곡 · 5 짐노페디 · 6 환희의 송가 · 7 산왕의 궁전> PREVIEW_TAG=<이름> .\gradlew.bat :app:testDebugUnitTest --tests '*PreviewRoute*' --rerun` → `app/build/preview/route-<번호>-<이름>.wav` (구간마다 20초 이상 머무는 약 3분 47초 경로)

## 실행

### 기기
1. [`apk/홍원택_Caestro_release.apk`](https://github.com/hoyadong1/Caestro/blob/master/apk/홍원택_Caestro_release.apk)를 Pleos Connect 또는 호환 Android Automotive 기기에 설치합니다.
2. 실제 차량에서는 앱을 열어 프리셋을 고르고 차량 미디어 제어로 재생합니다. 차량 속도 권한 요청이 보이면 허용해야 실제 속도 신호를 읽을 수 있습니다. 가속 페달 권한은 지원하는 시스템에서만 요청합니다. 앱 내부의 시나리오 버튼은 Pleos 개발용 에뮬레이터에서만 나타납니다.
3. 차량 속도 연결이 불가능한 환경에서는 **시연 속도·가속 페달** 슬라이더와 세 가지 신호 버튼을 사용합니다. 차량 신호가 연결되면 시연 조작은 숨겨집니다.

차량 속도 권한은 시스템에서 위치 정보로 표시될 수 있습니다. 앱은 GPS 위치를 읽지 않으며 속도 값을 저장하거나 전송하지 않습니다.

### 에뮬레이터 (Windows)
PowerShell에서 저장소 폴더로 이동한 뒤 아래 명령을 실행합니다. 스크립트는 Pleos Connect 2.1 에뮬레이터를 호스트 GPU 모드로 열고 최신 APK를 설치합니다.

```powershell
.\demo\start-interactive.ps1
```

**정차 시연:** 지금 재생 화면 오른쪽 아래의 **시연 주행 0→130 km/h** 버튼을 누르면 0 → 30 → 50 → 70 → 95 → 130 → 0 km/h의 약 100초 시연이 시작됩니다. 같은 자리의 **시연 끝내기**나 정지 버튼으로 끝냅니다. 이 속도는 앱의 합성 엔진에 주입되는 시연 값으로, 실제 차량이나 Pleos 계기판 속도를 바꾸지 않습니다. 시나리오 버튼은 Pleos 에뮬레이터가 정지 상태일 때만 표시됩니다.

**D단 실제 속도:** 앱을 열면 바로 재생됩니다(또는 아래 명령). 그다음, Pleos Virtual Console(`http://127.0.0.1:8088/`)에서 D를 선택하고 ACCEL/BRAKE로 주행합니다. 앱은 차량 속도 신호에 맞춰 악기를 더하고 빼며, 주행 중에도 앱 화면이 표시됩니다. 디버그 APK에서는 `adb logcat -s Caestro:I`로 수신 속도를 확인할 수 있습니다.

```powershell
.\demo\start-live-drive.ps1
```

테스트가 끝나면 `.\demo\stop-interactive.ps1`로 에뮬레이터를 닫습니다. 기본 명령의 `-gpu host`는 PC GPU 드라이버를 사용합니다. 호환성 문제가 있으면 `-Gpu auto`로 실행할 수 있습니다.

**주의:** 주행 중 화면 표시는 `distractionOptimized` 선언으로 Pleos 에뮬레이터에서 확인했습니다. 실제 차량과 스토어 배포에서 이 선언이 허용되는지는 Pleos 심사 결과에 따릅니다. 주행 중 애니메이션은 차량 앱 품질 지침과 충돌할 수 있습니다. 참고: [Pleos 주행 제한 정책](https://document.pleos.ai/en/docs/pleos-only/vehicle-app-planning-guide/driving-restiction-policy).

## 개발 순환

```mermaid
flowchart LR
    A["✏️ 코드 수정"] --> B["🧪 단위 테스트<br/>testDebugUnitTest"]
    B --> C["📦 디버그 빌드<br/>assembleDebug"]
    C --> D["📱 Pleos 에뮬레이터 설치<br/>(사용자 10)"]
    D --> E["🎛️ Virtual Console 검증<br/>기어 · 속도 · 와이퍼"]
    E -->|문제 있음| A
    E -->|통과| F["🔏 릴리스 빌드·서명<br/>apk/ 교체"]
    F --> G["⬆️ 커밋 · 푸시"]
    G --> H["🌐 GitHub Pages 자동 배포"]
    style E fill:#fff4e5,stroke:#f0a040
    style F fill:#eafaf0,stroke:#3aa76d
```

### 에뮬레이터 주의점
- 앱은 Pleos의 **사용자 10**에 설치·실행합니다(`--user 10`).
- 에뮬레이터는 창 없이(`-no-window`) 실행할 수 있습니다. 녹화는 호스트 측 `adb emu screenrecord`를 써야 앱 오디오가 느려지지 않습니다.
- Virtual Console 페이지는 자체 물리 엔진으로 속도를 계속 덮어씁니다. 속도를 정밀하게 제어하려면 페이지의 페달을 조작해야 합니다(`demo/console-drive/driver.js`).
- 에뮬레이터는 오디오를 실시간보다 느리게(약 0.8배) 만들기 때문에, 시연 영상은 소리를 기준으로 화면을 맞춥니다.

## 시연 영상 녹화

```mermaid
flowchart TB
    subgraph PC["호스트 PC"]
        CH["헤드리스 Chrome<br/>Virtual Console 페이지"]
        DRV["driver.js<br/>ACCEL/BRAKE 페달로<br/>속도 곡선 추종"]
        CAP["capture-screencast.ps1<br/>콘솔 화면 프레임"]
        REC["adb emu screenrecord<br/>에뮬레이터 화면 30fps"]
        SMP["sample-pcm.ps1<br/>PCM 크기 ↔ 실제 시각"]
        CMP["compose.py<br/>오디오 기준 시계로 합성"]
    end
    subgraph EMU["Pleos 에뮬레이터"]
        APP["디버그 앱<br/>ARM_DEBUG_CAPTURE → live-demo.wav"]
    end
    DRV --> CH -->|속도| APP
    CH --> CAP --> CMP
    APP --> REC --> CMP
    APP -->|PCM| SMP --> CMP
    APP -->|WAV| CMP
    CMP --> OUT(["🎬 1920×608 · 30fps MP4"])
```

클라우드와 스튜디오 영상은 버튼 소리와 미리 듣기까지 담으려고 `DEBUG_TIMELINE_START`/`FINISH`로 앱의 모든 소리를 한 녹음으로 받고, 스튜디오 화면은 헤드리스 Chrome의 화면 프레임과 페이지 소리(WebAudio)를 녹화해 이어 붙입니다(시험 계정은 녹화 뒤 삭제). D단 주행, 정차 시연, 핸들 영상의 녹화·합성 명령은 [`demo/console-drive/README.md`](https://github.com/hoyadong1/Caestro/blob/master/demo/console-drive/README.md)에 있습니다. 영상은 H.264 Main, B프레임 없음, AAC 48 kHz로 만듭니다(Windows 기본 플레이어 호환).

## 검증 범위와 한계

0.14.1은 단위 테스트와 Pleos 에뮬레이터 확인(정차 시연 중 정지 후 한 번에 다시 시작, 멈춘 상태의 악단 미리 듣기, 버튼 소리)을 마쳤고, 시연 영상 5개를 0.14 앱으로 다시 녹화했습니다(클라우드·스튜디오 영상은 0.14.1). 0.13.0은 단위 테스트(악기 구별·교체 즉시 적용, 서비스 명령에서 소리까지, 합주 박자·음정·화음, 작은 스피커 음량 포함)와 스튜디오 플랫폼 시험(서버 보안 규칙 18가지, 실제 사이트에서 로그인·올리기·승인·좋아요·가져와 고치기, 실제 서버에서 차가 목록과 파일을 받아 설치 `LIVE_PLATFORM=1`)을 마쳤습니다. 0.12.1 화면으로 시연 영상 4개를 Pleos 에뮬레이터에서 다시 녹화했습니다. 0.12.0은 단위 테스트와 Pleos 에뮬레이터 확인(악단 탭, 클라우드 탭의 실제 내려받기, Virtual Console D단 주행)을 마쳤습니다. 에뮬레이터는 CPU 4코어로 실행합니다(2코어에서는 화면 프레임의 절반 이상이 늦었습니다). 0.9.0에서는 디버그·릴리스 빌드와 단위 테스트, 릴리스 APK 서명 검증을 마쳤습니다. Pleos 에뮬레이터에서 Virtual Console의 D단 속도가 앱에 전달되고, 속도에 따라 악기가 더해지며, 주행 중에도 화면과 재생이 유지되는 것을 확인했습니다. 콘솔의 앞 와이퍼 켜기·끄기가 앱의 와이퍼 콜백으로 전달되는 것도 확인했습니다. 정차 시나리오 재생 중 실제 차량이 5 km/h 이상으로 움직이면 음악을 멈추지 않고 실제 속도로 이어받습니다. 실제 차량 센서 시험은 아닙니다. 청취자가 모든 속도에서 편곡을 선호하는지, 소리만으로 속도대를 알아맞히는지는 아직 평가하지 않았습니다.

Pleos v2.1 AVD에는 `android.car.permission.READ_CAR_PEDALS` 권한이 없어 **실제 가속 페달값은 검증되지 않았습니다**. 스피커 출력 오디오의 루프백 녹음, Pleos `DrivingMode` 변경, 실제 차량 주행, 차량 서비스 재연결도 아직 검증되지 않았습니다.

- 모든 검증은 Pleos Connect v2.1 에뮬레이터 기준이며 실제 차량 주행은 아닙니다.
- 주행 중 화면 표시가 실제 차량·스토어 심사에서 허용되는지는 Pleos 심사 결과에 따릅니다.

## Windows 에뮬레이터의 소리

Windows의 Android 에뮬레이터는 스피커로 내보내는 단계에서 원래 지직거릴 수 있습니다. 앱 출력 자체는 `ARM_DEBUG_CAPTURE`로 저장한 PCM과 `dumpsys media.audio_flinger`의 앱 트랙 언더런 0으로 확인합니다. 녹음 파일을 꺼낼 때는 `adb exec-out`을 쓰세요(`adb shell`은 바이너리를 깨뜨립니다). scrcpy의 오디오 전달은 Pleos(차량용) 에뮬레이터에서 소리를 받지 못하고 에뮬레이터를 종료시킨 적이 있어 쓰지 않습니다. 기어 P↔D 때 들리는 짧은 소리는 Pleos의 안전 알림음입니다.
