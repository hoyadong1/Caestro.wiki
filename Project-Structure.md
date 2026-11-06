# 폴더와 파일


```
drive-soundtrack/
├─ README.md                  앱 소개, 실행 방법, 검증 범위 (공모전 GitHub 요건), 위키 링크
├─ app/
│  ├─ build.gradle            버전, Compose, Pleos SDK, 서명 설정
│  └─ src/
│     ├─ main/AndroidManifest.xml   권한, distractionOptimized(주행 중 화면 표시)
│     ├─ main/kotlin/.../app/       위 2장의 소스
│     └─ test/kotlin/.../audio/     합성 엔진 JUnit 테스트 4종 + PreviewWav(미리듣기 WAV 생성 도구)
├─ apk/홍원택_DriveSoundtrack_release.apk   서명된 제출용 APK (공모전 이름 규칙)
├─ docs/                      GitHub Pages 쇼케이스 (https://hoyadong1.github.io/DriveSoundtrack/)
│  ├─ index.html              쇼케이스 페이지
│  ├─ *.mp4, *.mp3, *.png     시연 영상·음원·포스터 (페이지가 직접 참조하므로 위치를 바꾸지 않음)
│  ├─ readme-thumbnail.png    README 맨 위 썸네일
│  └─ design/                 설계 문서에 쓰는 이미지 (시각 콘셉트, 초기 신호 시험 화면)
├─ demo/
│  ├─ start-interactive.ps1   Pleos 에뮬레이터 실행 + 최신 APK 설치
│  ├─ start-live-drive.ps1    일반 재생 시작 (콘솔로 실제 속도 시험)
│  ├─ stop-interactive.ps1    정리 후 에뮬레이터 종료
│  ├─ console-drive/          D단 콘솔 주행 녹화 도구 (README 포함)
│  └─ archive/                0.4~0.6 시절 녹화·분석 스크립트 (참고용)
├─ build.gradle, settings.gradle, gradle/, gradlew*   Gradle 설정 (Pleos Maven 저장소 포함)
└─ (저장소에 없음) local.properties, signing.properties, release/   SDK 경로와 서명키. 개인 보관
```

설계·개발 문서는 저장소가 아니라 이 위키에 있습니다. 목록은 [[Home]]을 보세요.
