# 약품발주 (웹앱)

👉 https://hermeseo.github.io/med-order/

- 약품 재고·사용량 엑셀(`.xlsx` / `.xls` / `.csv`)을 브라우저 안에서만 읽어 발주량을 계산하는 정적 웹앱입니다.
- 내장된 약품 데이터는 0건이며, 첨부한 파일은 외부 서버로 전송되지 않고 기기 브라우저의 `localStorage`에만 저장됩니다.
- 검색엔진 노출을 막았습니다 (`noindex` 메타 태그, `robots.txt`).
- PWA(안드로이드·PC 설치)를 지원합니다 (`manifest.json`, `sw.js`, 마음자리 브랜드 그린 `#7AA361` 아이콘).
- 엑셀 파싱에는 SheetJS CE 0.18.5 (Apache-2.0)를 `vendor/xlsx.full.min.js`로 포함해 오프라인에서도 동작합니다.
