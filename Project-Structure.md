# 폴더와 파일


```mermaid
flowchart TB
    ROOT["📁 DriveSoundtrack"]
    ROOT --> APP["📁 app"] & DOCS["📁 docs<br/>GitHub Pages 쇼케이스"] & DEMO["📁 demo<br/>에뮬레이터 · 녹화 스크립트"] & APK["📁 apk<br/>서명된 제출용 APK"] & RD["📄 README.md"]
    APP --> MAIN["📁 src/main/kotlin/…/app"] & TEST["📁 src/test<br/>JUnit 4종"]
    MAIN --> SVC["📄 SoundtrackService.kt<br/>재생의 중심"] & ACT["📄 MainActivity.kt"] & AUD["📁 audio<br/>음악 모델 · 합성"] & VEH["📁 vehicle<br/>차량 신호 읽기"] & UI["📁 ui<br/>Compose 화면"]
    DOCS --> IDX["📄 index.html"] & MED["🎬 영상 · 🎵 음원 · 🖼️ 포스터"] & DES["📁 design<br/>설계 문서 이미지"]
    DEMO --> ST["📄 start-interactive.ps1<br/>start-live-drive.ps1<br/>stop-interactive.ps1"] & CD["📁 console-drive<br/>콘솔 주행 녹화 도구"] & AR["📁 archive<br/>이전 버전 스크립트"]
    classDef dir fill:#e8f4ff,stroke:#4a90d9,color:#222
    classDef file fill:#fff,stroke:#999,color:#222
    class APP,DOCS,DEMO,APK,MAIN,TEST,AUD,VEH,UI,DES,CD,AR dir
    class RD,SVC,ACT,IDX,MED,ST file
    style ROOT fill:#1f3b52,stroke:#66c9ff,color:#fff
```

| 경로 | 설명 |
|---|---|
| `README.md` | 앱 소개, 실행 방법, 테스트 환경, 위키 링크 (공모전 GitHub 요건) |
| `app/build.gradle` | 버전, Compose, Pleos SDK, 서명 설정 |
| `app/src/main/AndroidManifest.xml` | 권한, `distractionOptimized`(주행 중 화면 표시) |
| `app/src/main/kotlin/…/app/` | 앱 소스. 구조는 [[Architecture]] 참고 |
| `app/src/test/kotlin/…/audio/` | 합성 엔진 JUnit 테스트 4종, `PreviewWav`(미리듣기 WAV 생성 도구) |
| `apk/홍원택_DriveSoundtrack_release.apk` | 서명된 제출용 APK (공모전 이름 규칙) |
| `docs/index.html` | GitHub Pages 쇼케이스 페이지 |
| `docs/*.mp4`, `*.mp3`, `*.png` | 시연 영상·음원·포스터. 페이지가 직접 참조하므로 위치를 바꾸지 않음 |
| `docs/readme-thumbnail.png` | README 맨 위 썸네일 |
| `docs/design/` | 설계 문서용 이미지 (시각 콘셉트, 초기 신호 시험 화면) |
| `docs/wiki/` | 위키에 쓰는 현재 앱 스크린샷 |
| `demo/start-interactive.ps1` | Pleos 에뮬레이터 실행 + 최신 APK 설치 |
| `demo/start-live-drive.ps1` | 일반 재생 시작 (콘솔로 실제 속도 시험) |
| `demo/stop-interactive.ps1` | 정리 후 에뮬레이터 종료 |
| `demo/console-drive/` | D단 콘솔 주행 녹화 도구 |
| `demo/archive/` | 0.4~0.6 시절 녹화·분석 스크립트 (참고용) |
| `build.gradle`, `settings.gradle`, `gradle/`, `gradlew*` | Gradle 설정 (Pleos Maven 저장소 포함) |
| (저장소에 없음) `local.properties`, `signing.properties`, `release/` | SDK 경로와 서명키. 개인 보관 |

설계·개발 문서는 저장소가 아니라 이 위키에 있습니다. 목록은 [[Home]]을 보세요.
