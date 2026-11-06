# 작업 방식


### 개발 순환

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

1. 코드 수정
2. `.\gradlew.bat :app:testDebugUnitTest`로 합성 엔진 검사
3. `.\gradlew.bat :app:assembleDebug`로 빌드해 Pleos 에뮬레이터(사용자 10)에 설치
4. Virtual Console(`http://127.0.0.1:8088`, `adb forward tcp:8088 tcp:8088`)에서 기어·속도·와이퍼 등을 바꾸며 확인
5. 버전을 올리고 `assembleRelease`로 서명 APK를 만든 뒤 `apk/`의 파일을 교체
6. 커밋·푸시. `docs/`가 바뀌면 GitHub Pages가 자동 배포됩니다.

### 에뮬레이터 주의점

- 앱은 Pleos의 **사용자 10**에 설치·실행합니다(`--user 10`).
- 에뮬레이터는 창 없이(`-no-window`) 실행할 수 있습니다. 녹화는 호스트 측 `adb emu screenrecord`를 써야 앱 오디오가 느려지지 않습니다.
- Virtual Console 페이지는 자체 물리 엔진으로 속도를 계속 덮어씁니다. 속도를 정밀하게 제어하려면 페이지의 페달을 조작해야 합니다(`demo/console-drive/driver.js`).
- 에뮬레이터는 오디오를 실시간보다 느리게(약 0.8배) 만들기 때문에, 시연 영상은 소리를 기준으로 화면을 맞춥니다.

### 시연 영상 만드는 법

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

`demo/console-drive/README.md`를 보세요. 디버그 APK로 앱 PCM을 받고, 에뮬레이터 화면과 콘솔 화면을 나란히 합성합니다.


### 빌드와 테스트 명령

```powershell
.\gradlew.bat :app:testDebugUnitTest   # 합성 엔진 JUnit 검사 4종
.\gradlew.bat :app:assembleDebug       # 디버그 APK
.\gradlew.bat :app:assembleRelease     # 서명 APK (signing.properties와 서명키 필요)
```
