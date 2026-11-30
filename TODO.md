# TODO

목표: Swift/SwiftUI로 RN 앱(`../futureETP_ReactNative/apps/mobile`)과 같은 기능의 앱 만들기(iOS, 개인용, D-011)
지침: 남은 항목만 둔다. 최상위 항목이 하위 항목까지 모두 끝나면 블록째 `docs/history.md`의 같은 절 끝으로 옮긴다. 새 단계·항목은 여기에 추가한다
원본 변경 따라가기: `../futureETP_ReactNative`에서 API·shared 스키마·화면 동작이 바뀌면 그쪽에서 이 파일의 "원본 변경 반영"에 항목을 적는다

## 원본 변경 반영
마지막 대조: futureETP `d1dfcb8`(2026-11-30). 적힌 항목 밖에 빠진 것이 있는지는 `git -C ../futureETP_ReactNative log --oneline d1dfcb8..HEAD -- apps/mobile packages/shared docs/wireframes`로 그 뒤 커밋만 이 저장소 구현과 맞춰 본다. 다 보면 이 줄의 커밋을 그 HEAD로 바꾼다

## 0. 환경
- [ ] Apple Developer 가입 전에는 시뮬레이터와 개인 무료 서명(7일) 실기기만 가능. APNs는 가입 뒤 (D-039, futureETP TODO 5-10)

## 1. 스택 확정
- [x] 차트는 SwiftUI `Canvas` 직접 구현 (IOS-008, 2026-11-24)

## 2. 스캐폴딩

## 3. 공통 기반

## 4. 화면 수직 슬라이스 (RN 순서)
- [ ] (선택, 2026-11-25 보류) C-a 끌기·핀치 프레임 수 더 올리기. 눈으로 끊김이 보이면 진행한다. RN 87~107fps는 `perf:collect` UI 스레드 fps라 Animation Hitches 프레임 수와 바로 비교하지 않는다. 측정 기록은 `docs/history.md` 4절 C-a 차트 스파이크
  - 14P dev 빌드 스파이크 화면(`-chartSpike`, 자동 시나리오)을 Animation Hitches로 재서 Canvas 자체 비용과 C-a 화면 상태 갱신 비용을 가른다. 스파이크가 120fps 가까이면 C-a 화면에서 제스처 상태를 읽는 범위를 좁히고, 거기서도 낮으면 그리기 범위 나누기를 검토한다
  - `CanvasCandleChart.drawLabels`(27%)·`drawExtremeTags`(11%)가 매 프레임 글자를 다시 만드는 부분 줄이기
  - 측정 방법: `xcrun devicectl device info ddiServices --device <UDID>`로 기기를 xctrace에 올린 뒤 `xcrun xctrace record --template 'Animation Hitches'`(또는 `'Time Profiler'`) `--device <UDID> --time-limit 120s --launch -- <bundle ID>`. 실행 중인 앱에 붙이는 것과 결과가 달라 같은 방식끼리만 비교한다

## 5. 푸시
- [ ] APNs 기기 토큰 등록(Apple 가입 뒤), 가입 전에는 등록하지 않음
- [ ] `PUT /v1/devices`(토큰·플랫폼·`appVersion` `ios-<버전>`), 알림 탭으로 해당 C 화면 이동, 앱 사용 중 알림 표시 (D-037, D-120)
