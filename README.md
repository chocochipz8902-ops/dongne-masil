# 동네마실

인천 송도 캠퍼스타운역 둘레를 미니어처 3D 지도로 걸어 다니는 웹앱이야.

- 동네마실: https://chocochipz8902-ops.github.io/dongne-masil/
- 송도 3D (하늘을 나는 버전): https://chocochipz8902-ops.github.io/dongne-masil/songdo-3d/

## 친구 기능

깃허브 링크와 안드로이드 앱에서는 Firebase 실시간 데이터베이스로 같은 지도를 연 사람끼리 자리와 말을 주고받아.

- 처음 켤 때 약속(이용 규칙)에 동의해야 켜져.
- 로그인 없이 익명 번호만 써. 이름, 연락처, 실제 위치는 모으지 않아.
- 보낸 말은 다음 말을 하거나 나가면 지워져. 신고할 때만 그 사람의 최근 말 몇 개가 운영자에게 저장돼.
- 사람을 눌러 가리기·신고를 할 수 있어. 욕은 별표로 가리고, 전화번호처럼 보이는 말은 보내지 않아.
- 데이터베이스 보안 규칙: `database.rules.json`

## 출처와 라이선스

- 지도 데이터(건물, 길, 장소): © OpenStreetMap 기여자, ODbL
- 송도 3D
  - 엔진: [flyaroundbkk](https://github.com/pk-code-pk/flyaroundbkk) (pk-code-pk, MIT) — `songdo-3d/LICENSE.txt`
  - 건물·도로·물·장소 이름: Overture Maps Foundation, OpenStreetMap 기여자 (ODbL)
  - 바닥 색: Copernicus Sentinel-2 데이터를 가공해서 씀
  - 나무 높이: Meta, World Resources Institute (CC BY 4.0)
- 날씨: [기상청 단기예보 조회서비스](https://www.data.go.kr/data/15084084/openapi.do) (공공데이터포털, 공공누리 제1유형 출처표시). 기상청에 못 닿을 때는 [Open-Meteo](https://open-meteo.com/) 예보 모델 값 (CC BY 4.0).
- 실시간 버스: 인천광역시 버스노선 조회서비스·버스위치정보 조회서비스 (공공데이터포털). 한국 밖에서는 받아 오지 못할 수 있고, 못 받아 오면 시간표로 계산한 위치를 보여 줘. 주소 끝에 `?busdebug`를 붙이면 받아 온 상태를 볼 수 있어.
- 친구 기능: [Firebase JavaScript SDK](https://github.com/firebase/firebase-js-sdk) (Google, Apache License 2.0) — `fb.lib.js`
- 카페 음악: 인터넷 아카이브에 퍼블릭 도메인(CC0)으로 올라온 쇼팽 피아노 녹음
- 배경 음악, 캐릭터, 아이콘: 이 프로젝트에서 새로 만든 것

건물 겉모습, 차, 사람, 간판은 프로그램이 만들어 낸 거라 실제와 달라. 가게 정보는 바뀌었을 수 있어.
