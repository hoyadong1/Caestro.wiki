# Drive Soundtrack 위키

차량의 주행 신호가 여섯 악기를 연주하는 Android Automotive 음악 앱의 설계·개발 문서입니다. 앱 소개와 실행 방법은 [README](https://github.com/hoyadong1/DriveSoundtrack), 시연은 [쇼케이스 페이지](https://hoyadong1.github.io/DriveSoundtrack/)를 보세요.

- **무엇:** 차량의 주행 신호(속도·가속·제동·조향·방향지시등·와이퍼)가 여섯 악기를 연주하는 Android Automotive 음악 앱. 음원 파일 없이 실시간 합성합니다.
- **어디서:** Pleos Connect(Android Automotive 기반) 차량과 에뮬레이터. 파워트레인과 관계없이 동작합니다.
- **기술:** Kotlin, Jetpack Compose, Android Car API, Pleos Vehicle SDK 2.3.2, AudioTrack, MediaBrowserService/MediaSession.
- **현재 버전:** 0.8.0 (versionCode 23)

## 사용

- [[Features]]: 기능 전체 목록과 시연 영상
- [[Running-on-Pleos]]: 기기 설치, 에뮬레이터에서 정차 시나리오·D단 실제 속도로 비교하기
- [[Verification]]: 빌드·단위 테스트, 검증한 것과 남은 것

## 개발 문서

- [[Architecture]]: 계층 구조, 파일별 역할, 설계 원칙, 서비스 액션
- [[Project-Structure]]: 저장소의 폴더와 파일이 각각 무엇인지
- [[Development-Workflow]]: 빌드·테스트·에뮬레이터 검증·시연 영상 제작
- [[Version-History]]: 0.1부터 현재까지의 변화와 실험 기록

## 설계 문서

- [[Product-Rationale]]: 제품 근거, 파워트레인 중립 설계, 전기차 시대의 기회
- [[Driving-Score-Algorithm]]: 차량 신호별 음악 매핑 상세
- [[Instrument-Stage-Concept]]: 악기 중심 화면 기획
- [[Journey-Score-Plan]]: 초기 Journey Score 기획 (악기 중심 기획으로 개정됨)

## 산출물

| 산출물 | 위치 |
|---|---|
| 서명된 release APK | [`apk/`](https://github.com/hoyadong1/DriveSoundtrack/tree/master/apk) |
| 쇼케이스 페이지 | https://hoyadong1.github.io/DriveSoundtrack/ |
| D단 콘솔 주행 영상 (앱 화면 포함) | [`docs/console-d-drive-app.mp4`](https://hoyadong1.github.io/DriveSoundtrack/console-d-drive-app.mp4) |
| 정차 시나리오 영상 | [`docs/pulse-harmony-live-demo.mp4`](https://hoyadong1.github.io/DriveSoundtrack/pulse-harmony-live-demo.mp4) |
| 이전 실험 영상 | `docs/bass-*.mp4`, `docs/speed-pitch-journey.mp4`, `docs/musical-speed-journey.mp4` |
| 사운드 샘플 | `docs/*.mp3` |
| 기획·알고리즘 문서 | 이 위키의 [설계 문서](#설계-문서) |
| 녹화 도구 | [`demo/console-drive/`](https://github.com/hoyadong1/DriveSoundtrack/tree/master/demo/console-drive) |


## 알려진 한계

- 실제 차량 주행은 검증하지 않았습니다. 모든 검증은 Pleos Connect v2.1 에뮬레이터 기준입니다.
- 이 에뮬레이터에는 가속 페달 권한이 없어 실제 페달 값은 검증하지 못했습니다(속도 변화로 추정).
- 제동·조향·방향지시등 콜백의 에뮬레이터 개별 검증, Pleos 주행 모드 변경, 차량 서비스 재연결은 아직 확인하지 않았습니다.
- 주행 중 화면 표시가 실제 차량·스토어 심사에서 허용되는지는 Pleos 심사 결과에 따릅니다.
