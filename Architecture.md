# 아키텍처


```mermaid
flowchart LR
    subgraph CAR["🚗 차량"]
        direction TB
        CARAPI["Android Car API<br/>속도 · 가속 페달"]
        PLEOS["Pleos Vehicle SDK<br/>제동 · 조향 · 방향지시등<br/>와이퍼 · 주행 모드"]
        UX["UX 제한<br/>주행 중 조작 제한"]
    end

    subgraph VEH["vehicle/"]
        direction TB
        SPD["CarSpeedReader"]
        PED["CarPedalReader"]
        BAND["PleosBandReader"]
        MODE["PleosDriveModeReader"]
        RES["DriveRestrictionsReader"]
    end

    subgraph AUD["audio/"]
        direction TB
        MODEL["SoundModel<br/>신호 → 음악 상태<br/>악기 합류 결정"]
        REND["SoundRenderer<br/>앨범 재생 · 6단계 믹스<br/>PCM 합성"]
        PIECE["PieceEngine<br/>클래식 악보 × 나만의 악단"]
        SAMP[("SampleBank<br/>실제 악기 158음")]
        ENG["SynthEngine<br/>재생 스레드"]
    end

    SVC{{"SoundtrackService<br/>MediaBrowserService<br/>재생 · 오디오 포커스 · MediaSession"}}

    subgraph UI["ui/ (Jetpack Compose)"]
        direction TB
        ACT["MainActivity"]
        SCREEN["MainScreen"]
        STAGE["InstrumentStage<br/>악기별 그림 · 1~6칸 무대"]
    end

    SPK(["🔊 스피커"])
    BTN(["🎛️ 핸들 미디어 버튼"])

    CARAPI --> SPD & PED
    PLEOS --> BAND & MODE
    UX --> RES
    SPD & PED & BAND & MODE --> MODEL
    RES --> SVC
    SVC --> MODEL
    MODEL --> REND --> ENG -->|AudioTrack| SPK
    PIECE --> REND
    SAMP --> PIECE
    SVC --> ENG
    BTN --> SVC
    SVC -->|STATUS 브로드캐스트| ACT --> SCREEN --> STAGE
    ACT -->|PLAY · PRESET · 악기 · 시나리오| SVC

    classDef car fill:#fff4e5,stroke:#f0a040,color:#222
    classDef veh fill:#e8f4ff,stroke:#4a90d9,color:#222
    classDef aud fill:#eafaf0,stroke:#3aa76d,color:#222
    classDef ui fill:#f3ecff,stroke:#8a63d2,color:#222
    classDef svc fill:#1f3b52,stroke:#66c9ff,color:#fff
    class CARAPI,PLEOS,UX car
    class SPD,PED,BAND,MODE,RES veh
    class MODEL,REND,ENG,PIECE,SAMP aud
    class ACT,SCREEN,STAGE ui
    class SVC svc
    style CAR fill:#fffaf2,stroke:#f0a040
    style VEH fill:#f5faff,stroke:#4a90d9
    style AUD fill:#f4fcf7,stroke:#3aa76d
    style UI fill:#faf7ff,stroke:#8a63d2
```

### 동작 흐름: 속도가 바뀌면

```mermaid
﻿sequenceDiagram
    autonumber
    participant Car as 🚗 차량 (Car API)
    participant R as CarSpeedReader
    participant S as SoundtrackService
    participant M as SoundModel
    participant E as SynthEngine / SoundRenderer
    participant UI as MainScreen
    Car->>R: PERF_VEHICLE_SPEED 60 km/h
    R->>S: onSpeed(60)
    S->>M: setSpeed(60)
    loop 매 오디오 버퍼 (약 23 ms)
        E->>M: tick() · 현재 상태 읽기
        M-->>E: 속도 보간값, 활성 악기 (58 km/h 넘어 분산음 합류)
        E->>E: 다음 박자에서 0.7초 동안 섞어 넣기
        Note over E: AudioTrack → 🔊 스피커
    end
    S-)UI: STATUS 브로드캐스트 (속도, 템포, 레이어 4/6)
    UI->>UI: 악기 무대 4칸, 속도 사다리 4번째 지점까지 점등
```

### 계층별 역할

| 계층 | 파일 | 역할 |
|---|---|---|
| 서비스 | `SoundtrackService.kt` | 앱의 중심. 차량 리더를 시작하고, 신호를 `SoundModel`에 넣고, `SynthEngine`으로 재생합니다. `MediaSession`으로 차량 미디어 버튼(재생·이전·다음)과 연결하고, 오디오 포커스를 잃으면 멈춥니다. 앨범·내 앨범·나만의 악단·곡별 편성을 저장하고(SharedPreferences) 각 곡에 적용합니다. 상태를 `STATUS` 브로드캐스트로 화면에 보냅니다. 정차 시연 시나리오도 여기서 켜고 끕니다(정지하면 시연도 끝남). 멈춘 상태의 악단 미리 듣기(짧은 오디오 포커스, 약 3.5초 뒤 페이드 아웃)도 맡습니다. |
| 화면 | `MainActivity.kt` | 서비스 상태를 받아 Compose 화면에 넘기고, 화면의 조작을 서비스 인텐트로 바꿉니다. 차량 속도 권한 요청도 담당합니다. |
| | `ui/MainScreen.kt` | 왼쪽 메뉴와 네 탭. 지금 재생(제목, 속도 사다리, 악기 무대, 이전·재생·다음), 앨범(곡 목록, 내 앨범), 악단(단계 슬롯, 악기 카드 기본 2열, 빠른 편성, 단계·악기 미리 듣기), 클라우드(내려받기). 버튼·탭·카드가 받아들인 누름마다 버튼 소리를 냅니다(맨 바깥에서 한 번에 감지). 주행 중에는 지금 재생만 보이고 나머지를 잠급니다. |
| | `ui/InstrumentStage.kt` | 활성 악기 수에 따라 1~6칸으로 나뉘는 악기 무대를 Canvas로 그립니다. 클래식 곡은 칸마다 고른 악기의 모양과 색(`InstrumentLooks`)으로, 오리지널 곡은 단계별 그림으로 그립니다. 악단 탭의 작은 악기 그림(`InstrumentLook`)도 같은 코드를 씁니다. |
| | `ui/SoundscapeGlyph.kt`, `ui/Theme.kt`, `ui/PlayerStatus.kt` | 곡 아이콘, 색상, 서비스 상태 데이터와 화면 액션 인터페이스. |
| 음악 | `audio/SoundModel.kt` | 차량 신호를 음악 제어값으로 바꿉니다. 값을 부드럽게 보간하고, 모르는 신호는 "모름"으로 유지합니다. 화면에 보이는 속도로 악기 합류(18·38·58·82·105 km/h)와 이탈(15·35·55·79·102 km/h)을 결정합니다. |
| 클라우드 | `library/CloudLibrary.kt` | 스튜디오 플랫폼(Supabase)의 승인된 목록(`car_catalog`)과 파일 저장소에서 정차 중에 내려받아 앨범의 ‘클라우드 곡’과 악단에 더합니다. 빌드에 플랫폼 주소가 없으면 GitHub Pages의 예시 클라우드를 씁니다(`Source`). 차에서는 만들거나 올리지 않고, 재생할 수 없는 팩은 설치하지 않습니다. 팩 형식은 `tools/cloud/README.md`, 서버 설정은 `tools/platform/README.md`. |
| | `audio/SoundRenderer.kt` | Pulse의 여섯 악기(공용 악기)를 합성하고, 다른 곡은 각 엔진(Coast·Neon·클래식)의 출력을 받아 16비트 스테레오 PCM을 만듭니다. 마디 단위로 단계를 섞어 넣고 빼고, 핸들 현악과 좌우 기울기를 더합니다. 앨범의 다음 곡으로 넘어가는 것과 단계 미리 듣기(audition)도 여기서 처리합니다. |
| | `audio/SynthEngine.kt` | 오디오 우선순위 스레드에서 `SoundRenderer`를 돌려 `AudioTrack`(약 0.25초 버퍼)에 씁니다. 디버그 빌드에서는 같은 PCM을 WAV로 저장할 수 있습니다(시연 영상 녹음용). 미리 듣기를 위해 소리를 서서히 키워 시작하고, 서서히 줄인 뒤 스스로 멈출 수 있습니다. |
| | `audio/TapSound.kt` | 버튼을 누를 때의 짧은 '톡' 소리. UI 효과음으로 내서 시스템 터치음 설정을 따르고 음악의 오디오 포커스를 가져가지 않습니다. |
| | `audio/DebugTimeline.kt` | 디버그 빌드 전용. 음악·미리 듣기·버튼 소리를 실제 시각에 맞춘 녹음 하나로 모읍니다(멈춘 구간 포함, 시연 영상용). |
| | `audio/Soundscapes.kt` | 여덟 곡의 템포·화성·색과 `Albums`(오리지널·클래식 드라이브·내 앨범). |
| | `audio/Pieces.kt` | 클래식 다섯 곡의 악보(음표·화음 기호 텍스트)와 그 파서. 마디·화음·선율·베이스 조회, 곡별 추천 편성. |
| | `audio/PieceEngine.kt` | 클래식 곡을 단계별 악기로 연주. 베이스·박자·화음·분산음·선율·고음(종/돌림노래/옥타브)을 악보에서 뽑아 각 단계 악기에 보내고, 악기 교체 시 이전 악기를 짧게 페이드. 작은 공간 잔향. |
| | `audio/Instruments.kt` | 악기 목록(단계별 선택지, 음역, 음량 보정, 빠른 편성, 기본 악단)과 합성 악기(현, 리드, 플루트, 피아노, FM 전자 피아노, 칼림바, 신스 등)·리듬 세트. |
| | `audio/Samples.kt` | 실제 악기 녹음: `SampleBank`(assets/samples 읽기), `SampleVoice`(가까운 녹음 음을 음높이에 맞춰 재생, 지속음 루프), `SampleKit`(오케스트라·라틴 타악기). |
| | `audio/CoastEngine.kt` | Coast 전용 악기: 속도에 따라 밝아지는 FM 전자 피아노, 부드러운 킥·사이드스틱·스윙 셰이커, 칼림바, 플루트, 유리 패드. C장조 90 BPM |
| | `audio/NeonEngine.kt` | Neon 전용 악기: 필터가 속도에 따라 열리는 톱니·사각파 신스, 부드러운 4박 킥, 은은한 사이드체인. Neon일 때 `SoundRenderer`가 이 엔진의 출력을 씀 |
| | `audio/Dsp.kt` | 합성 도구: 앨리어싱 없는 톱니·사각파(PolyBLEP), 상태변수 필터, 노이즈. 이후 모드들도 공유 |
| 차량 | `vehicle/CarSpeedReader.kt` | Android `PERF_VEHICLE_SPEED`. 차량 서비스가 재시작되면 다시 연결합니다. |
| | `vehicle/CarPedalReader.kt` | 가속 페달 값(지원 기기만). 없으면 "없음"으로 보고합니다. |
| | `vehicle/PleosBandReader.kt` | Pleos SDK의 제동·조향각·방향지시등·와이퍼. 신호마다 독립적으로 실패해도 나머지는 동작합니다. |
| | `vehicle/PleosDriveModeReader.kt` | Pleos 주행 모드. |
| | `vehicle/DriveRestrictionsReader.kt` | 차량 UX 제한(주행 중 조작 제한) 상태. |

### 설계 원칙

- **파워트레인 중립:** 모든 차에 있는 신호만 핵심 악기에 씁니다. 엔진 RPM이나 배터리 흐름처럼 특정 차종에만 있는 신호는 쓰지 않습니다. ([제품 근거](Product-Rationale))
- **모르는 값은 지어내지 않음:** 신호가 없으면 "모름"으로 두고 소리는 중립으로 돌아갑니다. 가속 페달이 없으면 속도 변화로 추정하고, 실제 값과 구분합니다.
- **안전 우선:** 실내 미디어 재생만 합니다. 내비 안내·통화·경고음이 오면 양보합니다(오디오 포커스). 주행 중에는 화면 조작을 잠급니다.
- **오프라인:** 네트워크와 음원 파일을 쓰지 않습니다. 차량 데이터를 저장하거나 보내지 않습니다.

### 주요 서비스 액션

화면과 녹화 스크립트는 `SoundtrackService`에 인텐트 액션으로 명령합니다.

| 액션 | 의미 | 빌드 |
|---|---|---|
| `PLAY`, `PAUSE` | 재생·일시정지 | 모두 |
| `PRESET` | 곡·앨범 변경(주행 중에는 무시) | 모두 |
| `SKIP` | 앨범의 이전·다음 곡 | 모두 |
| `INSTRUMENT`, `INSTRUMENT_SET`, `RESET_INSTRUMENTS` | 한 단계·여섯 단계(빠른 편성)의 악기 변경, 되돌리기. `band`가 참이면 나만의 악단, 아니면 재생 중인 곡만 | 모두 |
| `AUDITION` | 재생 중에 악단 탭에서 고르는 단계를 함께 연주(-1이면 해제) | 모두 |
| `PREVIEW` | 멈춘 상태에서 한 단계(0이면 베이스)의 악기를 약 3.5초 연주하고 사라짐 | 모두 |
| `MY_ALBUM_TOGGLE` | 곡을 내 앨범에 담기·빼기 | 모두 |
| `SCENARIO_TOGGLE` | 정차 시연 시나리오(0→130→0 km/h) 시작·종료. Pleos 에뮬레이터에서만 동작 | 모두 |
| `DEMO_SPEED`, `DEMO_BAND` | 차량 신호가 없을 때의 시연 조작 | 모두 |
| `ARM_DEBUG_CAPTURE` | 다음 재생의 PCM을 `files/live-demo.wav`로 저장 | 디버그 전용 |
| `DEBUG_TIMELINE_START`, `DEBUG_TIMELINE_FINISH` | 그 사이 앱이 낸 모든 소리(버튼 소리·미리 듣기 포함)를 `files/timeline.wav`로 저장 | 디버그 전용 |
| `DEBUG_*` | 베이스 솔로, 속도 고정 등 실험용 | 디버그 전용 |

### 저장소 구조

| 경로 | 설명 |
|---|---|
| `README.md` | 앱 소개, 실행 방법, 테스트 환경, 위키 링크 (공모전 GitHub 요건) |
| `app/build.gradle` | 버전, Compose, Pleos SDK, 서명 설정 |
| `app/src/main/AndroidManifest.xml` | 권한, `distractionOptimized`(주행 중 화면 표시) |
| `app/src/main/kotlin/…/app/` | 앱 소스. 위 "계층별 역할" 참고 |
| `app/src/main/assets/samples/` | 실제 악기 녹음(VSCO 2 CE, CC0) 158음과 `bank.txt`, `CREDITS.txt` |
| `app/src/test/kotlin/…/` | JUnit 테스트(화음·클릭·조향·신호·모델·악보·악기 음량·앨범·악기 구별·서비스 교체·합주·작은 스피커·클라우드·화면), 미리듣기·스튜디오 녹음 도구(`PreviewRouteTest`, `BandPreviewExport`, `StudioBankExport`) |
| `tools/samples/` | 샘플 묶음을 만드는 스크립트(고르기·내려받기·다듬기) |
| `apk/홍원택_Caestro_release.apk` | 서명된 제출용 APK (공모전 이름 규칙) |
| `docs/index.html` | GitHub Pages 쇼케이스 페이지 |
| `docs/studio/` | 웹 [카에스트로 스튜디오](https://hoyadong1.github.io/Caestro/studio/): 자동 작곡·악보 편집(`core.js`), 화면과 플랫폼 연결(`app.js`), 앱 소리로 녹음한 기본 악기(`bank/`), 서버 주소(`config.js`) |
| `docs/cloud/` | 서버 없이 쓰던 예시 클라우드(라르고·트롬본·핸드팬). 플랫폼의 예시 작품도 이 파일을 가리킴 |
| `tools/platform/` | 스튜디오 플랫폼 서버(Supabase) 설정 `schema.sql`과 안내 |
| `tools/cloud/`, `tools/studio/` | 클라우드 팩 형식·예시 생성, 스튜디오 검사(`check.mjs`)와 기본 악기 녹음 압축(`bank.py`) |
| `docs/*.mp4`, `*.png` | 시연 영상 5개(정차 시연, D단 콘솔 주행, 핸들, 클라우드, 스튜디오에서 차까지)와 포스터. 페이지가 직접 참조하므로 위치를 바꾸지 않음 |
| `docs/readme-thumbnail.png` | README 맨 위 썸네일 |
| `docs/wiki/` | 위키에 쓰는 현재 앱 스크린샷 |
| `demo/start-interactive.ps1` | Pleos 에뮬레이터 실행 + 최신 APK 설치 |
| `demo/start-live-drive.ps1` | 일반 재생 시작 (콘솔로 실제 속도 시험) |
| `demo/stop-interactive.ps1` | 정리 후 에뮬레이터 종료 |
| `demo/console-drive/` | D단 콘솔 주행 녹화 도구 |
| `demo/archive/` | 0.4~0.6 시절 녹화·분석 스크립트 (참고용) |
| `build.gradle`, `settings.gradle`, `gradle/`, `gradlew*` | Gradle 설정 (Pleos Maven 저장소 포함) |
| (저장소에 없음) `local.properties`, `signing.properties`, `release/` | SDK 경로와 서명키. 개인 보관 |
