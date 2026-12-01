# 동대문구 무료 공간 지도

**[지도 열기](https://gklx2.github.io/MAP/)**

공부하거나 쉬거나, 약속 전 잠깐 머물 곳을 찾을 수 있는 동대문구 지도입니다. 도서관·독서실, 청년공간, 공원, 문화시설 등 **29곳**의 위치와 이용 정보를 담았습니다. 일부 시설과 프로그램은 유료이며, 무료로 이용할 수 있는 구역과 별도 요금이 있는 구역은 상세 정보에서 확인할 수 있습니다.

## 지도 이용하기

1. 장소 이름이나 주소를 검색하거나, **공부·휴식·모임** 같은 이용 목적을 골라보세요.
2. **무료**, **예약 필요 없음**, **Wi-Fi**, **콘센트**, **취식 가능**, **휠체어 접근** 등 필요한 조건을 선택하세요.
3. 지도 핀이나 목록에서 장소를 고르면 운영시간과 시설을 확인할 수 있습니다. **상세보기**를 열면 층별 이용 조건과 공식 안내 링크가 나옵니다. 모바일에서는 지도 왼쪽의 버튼으로 검색 메뉴를 열 수 있습니다.

일부 구역에서만 조건을 충족하는 장소도 검색 결과에 표시됩니다. 예를 들어 라운지는 예약 없이 이용할 수 있고 회의실은 예약이 필요한 경우, **예약 필요 없음**으로 검색한 뒤 상세보기에서 구역별 조건을 확인할 수 있습니다.

## 데이터와 출처

장소별 상세 정보에 출처, 공식 안내 링크, 마지막 확인일을 표시합니다. 장소 정보에는 [서울시 공공도서관 현황정보](https://data.seoul.go.kr/dataList/OA-15480/S/1/datasetView.do), [서울시 주요 공원현황](https://data.seoul.go.kr/dataList/OA-394/S/1/datasetView.do?tab=A), [동대문구 공공와이파이 서비스 위치 정보](https://data.seoul.go.kr/dataList/OA-20894/S/1/datasetView.do) 등을 참고했습니다.

- **배경지도** — [OpenFreeMap](https://openfreemap.org/), [OpenMapTiles](https://openmaptiles.org/), [OpenStreetMap 기여자](https://www.openstreetmap.org/copyright)
- **행정경계** — [국가공간정보포털](https://www.kgeop.go.kr/), [공공데이터포털](https://www.data.go.kr/), [kr-admin-geojson](https://github.com/KnellBalm/kr-admin-geojson)

<details>
<summary>개발 및 데이터 관리</summary>

로컬에서 실행하려면 프로젝트 폴더에서 `npm ci`를 실행한 뒤 `npm run dev`로 개발 서버를 엽니다.

장소는 [places.ts](src/data/places.ts), 데이터 형식은 [place.ts](src/types/place.ts)에서 관리합니다. 필터에 사용하는 값과 구역별 이용 설명(`conditionDetails`)을 각각 기록합니다. 확인되지 않은 조건은 비워 둡니다.

`main`에 푸시하면 [GitHub Actions](.github/workflows/deploy.yml)가 테스트와 빌드를 거쳐 GitHub Pages에 배포합니다.

</details>
