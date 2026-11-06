# Pleos에서 실행하기

## 실제 차량·기기에 설치

1. [`apk/홍원택_DriveSoundtrack_release.apk`](https://github.com/hoyadong1/DriveSoundtrack/blob/master/apk/홍원택_DriveSoundtrack_release.apk)를 Pleos Connect 또는 호환 Android Automotive 기기에 설치합니다.
2. 실제 차량에서는 앱을 열어 프리셋을 고르고 차량 미디어 제어로 재생합니다. 차량 속도 권한 요청이 보이면 허용해야 실제 속도 신호를 읽을 수 있습니다. 가속 페달 권한은 지원하는 시스템에서만 요청합니다. 앱 내부의 시나리오 버튼은 Pleos 개발용 에뮬레이터에서만 나타납니다.
3. 차량 속도 연결이 불가능한 환경에서는 **시연 속도·가속 페달** 슬라이더와 세 가지 신호 버튼을 사용합니다. 차량 신호가 연결되면 시연 조작은 숨겨집니다.

차량 속도 권한은 시스템에서 위치 정보로 표시될 수 있습니다. 앱은 GPS 위치를 읽지 않으며 속도 값을 저장하거나 전송하지 않습니다.

## 에뮬레이터에서 직접 비교하기 (Windows)

PowerShell에서 저장소 폴더로 이동한 뒤 아래 명령을 실행합니다. 스크립트는 Pleos Connect 2.1 에뮬레이터를 호스트 GPU 모드로 열고 최신 APK를 설치합니다.

```powershell
.\demo\start-interactive.ps1
```

**정차 시나리오:** 앱 상단의 **주행 시나리오 시작**을 누르면 0 → 30 → 50 → 70 → 95 → 130 → 0 km/h의 약 100초 음악 시나리오가 시작됩니다. 오른쪽의 Pulse, Night, Coast, Horizon, Circuit 카드를 누르면 재생 중에도 모드를 비교할 수 있습니다. 이 속도는 앱의 합성 엔진에 주입되는 시연 값으로, 실제 차량이나 Pleos 계기판 속도를 바꾸지 않습니다. 시나리오 버튼은 Pleos 에뮬레이터가 정지 상태일 때만 표시됩니다.

**D단 실제 속도:** 시나리오 버튼을 누르지 않고 아래 명령으로 일반 재생을 시작한 뒤, Pleos Virtual Console(`http://127.0.0.1:8088/`)에서 D를 선택하고 ACCEL/BRAKE로 주행합니다. 앱은 차량 속도 신호에 맞춰 악기를 더하고 빼며, 주행 중에도 앱 화면이 표시됩니다. 디버그 APK에서는 `adb logcat -s DriveSoundtrack:I`로 수신 속도를 확인할 수 있습니다.

```powershell
.\demo\start-live-drive.ps1
```

테스트가 끝나면 `.\demo\stop-interactive.ps1`로 에뮬레이터를 닫습니다. 기본 명령의 `-gpu host`는 PC GPU 드라이버를 사용합니다. 호환성 문제가 있으면 `-Gpu auto`로 실행할 수 있습니다.

**주의:** 주행 중 화면 표시는 `distractionOptimized` 선언으로 Pleos 에뮬레이터에서 확인했습니다. 실제 차량과 스토어 배포에서 이 선언이 허용되는지는 Pleos 심사 결과에 따릅니다. 주행 중 애니메이션은 차량 앱 품질 지침과 충돌할 수 있습니다. 참고: [Pleos 주행 제한 정책](https://document.pleos.ai/en/docs/pleos-only/vehicle-app-planning-guide/driving-restiction-policy).

에뮬레이터 설치와 녹화 방법은 [[Development-Workflow]]를 보세요.
