# 기능

## 실제 앱 화면 (0.7.1, D단)

속도가 오르면 악기 무대가 1칸에서 6칸으로 나뉩니다. 왼쪽은 Pleos 계기판, 오른쪽이 앱입니다.

| 0 km/h · 베이스 1개 | 45 km/h · 3개 | 130 km/h · 6개 |
|---|---|---|
| ![0 km/h에서 베이스 하나만 연주되는 앱 화면](https://raw.githubusercontent.com/hoyadong1/DriveSoundtrack/master/docs/wiki/app-0-kmh.png) | ![45 km/h에서 베이스·드럼·화음이 연주되는 앱 화면](https://raw.githubusercontent.com/hoyadong1/DriveSoundtrack/master/docs/wiki/app-45-kmh.png) | ![130 km/h에서 여섯 악기가 모두 연주되는 앱 화면](https://raw.githubusercontent.com/hoyadong1/DriveSoundtrack/master/docs/wiki/app-130-kmh.png) |

## 한눈에 보기

```mermaid
gantt
    title 속도에 따라 합류하는 악기 (km/h)
    dateFormat X
    axisFormat %s
    section 항상
    베이스            :active, 0, 130
    section 18 km/h~
    드럼              :d1, 18, 130
    section 38 km/h~
    화음              :d2, 38, 130
    section 58 km/h~
    아르페지오        :d3, 58, 130
    section 82 km/h~
    선율              :d4, 82, 130
    section 105 km/h~
    고역 질감         :crit, 105, 130
```

```mermaid
flowchart LR
    S1["🚗 속도"] -->|"악기 수 1→6<br/>베이스 음색"| I0
    S2["⚡ 가속 페달<br/>(없으면 속도 변화로 추정)"] -->|"강약 · 추진 질감"| I1["🎸 베이스"]
    S3["🛑 제동"] -->|"잦아듦"| I2["🎹 화음"]
    S4["🎡 조향각"] -->|"좌우 기울기 · 커브 현악"| I3["🎻 커브 현악"]
    S5["↔️ 방향지시등"] -->|"좌·우 반대 방향 2음"| I4["🔔 응답음"]
    S6["🌧️ 와이퍼"] -->|"리듬 질감"| I5["🥁 드럼"]
    I0(("🎶 여섯 악기 편곡"))
    I1 & I2 & I3 & I4 & I5 --> I0
    classDef sig fill:#fff4e5,stroke:#f0a040,color:#222
    classDef ins fill:#eafaf0,stroke:#3aa76d,color:#222
    class S1,S2,S3,S4,S5,S6 sig
    class I1,I2,I3,I4,I5 ins
    style I0 fill:#1f3b52,stroke:#66c9ff,color:#fff
```

## 기능 목록

- Pulse(일렉트로), Night(퓨처 개러지), Coast(앰비언트 하우스), Horizon(시네마틱), Circuit(멜로딕 드라이브), Neon(차분한 나이트 일렉트로)의 여섯 사운드스케이프
- 베이스는 항상 유지하고 드럼 18, 화음 38, 아르페지오 58, 선율 82, 고역 질감 105 km/h에서 차례로 합류. 감속 시 각각 12·31·50·73·94 km/h에서 빠지고 마디 시작에서 전환해 1.15초 동안 소리를 섞음
- 각 모드의 16단계 리듬 패턴, 4마디 화성 순환, 선율 변화와 스테레오 딜레이. 속도의 BPM 영향은 최대 6 BPM으로 제한
- 속도는 Circuit에서 화성에 맞춘 베이스의 기본음·옥타브 비율과 리듬 층, 가속은 베이스와 추진 질감, 제동은 화음 감쇠, 조향각은 좌우 선율·연속 음높이, 좌·우 방향지시등은 서로 반대 방향의 2음 응답에 연결. [수치·조합·제약 상세 설명](https://github.com/hoyadong1/DriveSoundtrack/wiki/Driving-Score-Algorithm)
- Android Automotive `PERF_VEHICLE_SPEED`, 선택적 `ACCELERATOR_PEDAL_COMPRESSION_PERCENTAGE`, Pleos Vehicle SDK Brake·SteeringWheel·TurnSignal·Wiper·DrivingMode 읽기 전용 입력
- 가속 페달 속성이 없는 기기에서는 **속도 변화로 추정한 추진감**을 베이스에 사용하며 실제 페달값과 구분. 차량 속도 입력이 없으면 정차 중 속도·가속·제동·조향·방향지시등·와이퍼 시연 조작 제공
- 정차 시 베이스 한 화면에서 시작해 활성 악기 수에 따라 2~6개 화면으로 부드럽게 분할되는 악기 무대
- `MediaBrowserService`와 `MediaSession`을 통한 재생·일시정지·프리셋 제어, 백그라운드 재생 및 오디오 포커스 처리
- `MainActivity`에 `distractionOptimized`를 선언해 주행 중에도 앱 화면을 표시. 차량 UX 제한이 활성화되거나 실제 차량 속도가 5 km/h 이상이면 사운드스케이프 선택·시연 조작을 잠그고 악기 무대 애니메이션을 멈춤
- 차량 서비스가 재시작되면 속도·UX 제한 구독을 정리하고 재연결을 시도

## 시연 영상

[**쇼케이스 페이지**](https://hoyadong1.github.io/DriveSoundtrack/) · [서명된 APK](https://github.com/hoyadong1/DriveSoundtrack/blob/master/apk/홍원택_DriveSoundtrack_release.apk)

- [**D단 실제 속도 주행 (앱 화면 포함)**](https://hoyadong1.github.io/DriveSoundtrack/console-d-drive-app.mp4): Pleos Virtual Console의 ACCEL/BRAKE 페달로 0 → 30 → 50 → 70 → 95 → 130 → 0 km/h를 주행했습니다. 앱은 시나리오 없이 일반 차량 속도 신호를 받아 악기를 1개에서 6개까지 더하고 뺍니다. 왼쪽은 Pleos 화면, 오른쪽은 콘솔입니다. 녹화 방법은 [`demo/console-drive`](https://github.com/hoyadong1/DriveSoundtrack/blob/master/demo/console-drive/README.md)에 있습니다.
- [정차 중 앱 내부 시나리오](https://hoyadong1.github.io/DriveSoundtrack/pulse-harmony-live-demo.mp4): 같은 속도 곡선을 앱 내부 시연 입력으로 재생한 영상입니다.

두 영상 모두 소리는 녹화 중 앱이 `AudioTrack.write()`에 전달한 PCM입니다. 에뮬레이터가 오디오를 실시간보다 느리게 만들기 때문에 화면 프레임을 소리에 맞춰 정렬했습니다. 실제 차량 주행 영상은 아닙니다.

신호별 수치와 조합 규칙은 [[Driving-Score-Algorithm]], 설계 이유는 [[Product-Rationale]]을 보세요.
