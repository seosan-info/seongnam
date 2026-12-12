# 성남시 생활정보 — `seongnam`

경기도 성남시(수정구·중원구·분당구) 생활정보를 한 장에 모은 정적 사이트입니다.
`seosan-info` 지역 생활정보 사이트 공통 구조(9개 탭 · 2026-12-12 슬림화 UI)를 그대로 따릅니다.

- 주소(개통 후): `https://seosan-info.github.io/seongnam/`
- 상단 허브: `/gyeonggi/?me=1` (경기도 통합생활정보)
- 맨 위 띠배너: `https://seosan-info.github.io/hotdeal/` (`data-hotdeal-topbar="1"`)

## 탭과 수록량 (2026-12-12 기준)

| 탭 | 수량 | 출처 |
|---|---|---|
| 🏥 병의원·약국 | 2,507곳 (약국 554 · 치과 522 · 한의원·한방 409 …) | 카카오맵 성남시 3개 구 전수 + 건강보험심사평가원·E-Gen 진료시간 교차 |
| 🛒 마트·편의 | 1,284곳 (대형마트 54 · 전통시장 21 · 편의점 827 …) | 카카오맵 |
| 💪 운동·체육 | 1,735곳 | 카카오맵 |
| 🛝 놀이터·키즈 | 338곳 | 카카오맵 |
| 🚗 나들이 | 1,079곳 (1시간 783 · 1~2시간 233 · 2~3시간 63) | 카카오맵 여행 카테고리 + OSRM 실제 도로 소요시간(성남시청 출발) |
| 🎉 축제·공연 | 50건 (공연 44 · 축제·행사 3 · 전시 3) | 성남문화재단(성남아트센터·아트리움·물빛정원) 공식 일정 + 성남시 문화관광 ‘이달의 행사’ |
| 🎁 내주변할인 | 66개 브랜드 · 1,159개 지점 | 브랜드 공식 2026년 12월 이벤트 + 카카오맵 매장 |
| 🚌 버스노선표 | 80개 노선 · 5,463개 정류장 | 국토교통부 TAGO(성남시 `31020`) 노선 + 경기버스정보 공개자료(정류장 순서·좌표) |
| 🔥 실시간핫딜 | 12카드 | `hotdeal/deals.json` 실시간 연동 |

## 파일

- `index.html` — 빌드 산출물(데이터 내장, 3.6MB)
- `index.template.html` — 템플릿(`const DATA = __DATA__;` 자리 표시자)
- `data-clinic.js` — 병의원·약국 분리 데이터(`window.SEONGNAM_CLINIC`)
- `routes.json` — 노선·정류장(노선도 모달)
- `guide/` — 구·동 정적 SEO 페이지 51개(동·읍·면 41곳), `sitemap.xml`(52 URL), `robots.txt`
- `banner.jpg` · `og.jpg` — 분당중앙공원·남한산성 수채화풍 일러스트(생성 이미지)
- `sw.js` · `manifest.json` · 아이콘 — 홈 화면 추가용
- `tools/gen_guide.py` — `index.html`의 `DATA`를 읽어 `guide/`와 `sitemap.xml`을 다시 만든다

## 빌드 (로컬 작업 폴더 `/workspace/sn`)

```bash
python3 build/clinic_harvest.py 0 84 40     # 병의원·약국 수집(카카오 검색 캐시)
python3 build/panel_fetch.py                # 진료시간 패널(심평원·E-Gen)
python3 build/clinic_build.py               # → seongnam/data-clinic.js
python3 build/cat_harvest.py mart big,market,life all
python3 build/cat_harvest.py fit public,gym,yoga all
python3 build/cat_harvest.py park play all
python3 build/tour_harvest.py 0 73          # 나들이 후보
python3 build/kids_build.py                 # OSRM 3시간 이내 선별
python3 build/kids_curate.py 0 55           # 대표 명소 보강
python3 build/events_harvest.py             # 성남시文化관광 이달의 행사
python3 build/events_build.py               # → raw/events_final.json
python3 build/deals_harvest.py 0 66         # 할인 브랜드 매장
python3 build/routes_gbis.py                # → seongnam/routes.json
python3 build/data_build.py                 # → seongnam/index.html
cd seongnam && python3 tools/gen_guide.py   # → guide/ · sitemap.xml
```

## 원칙

- 개인 휴대전화(010)·개인 이메일·API 키는 페이지에 넣지 않는다(빌드 단계에서 제거).
- 나들이 탭에는 `무료주차` 필터·태그·문구를 넣지 않는다(확인되지 않은 정보 금지).
- 대형마트 의무휴업은 성남시 조례(매월 둘째·넷째 일요일) 기준으로 표기한다.
- 지난 일정은 자동으로 숨긴다(종료일 < 오늘). 3개월 창(종료일 2027-03-01 이후)을 넘는 일정은 싣지 않는다.
- `DATA.places`의 `jibun`(법정동)은 카카오 원본 지번주소(`address_disp`)에서 채운다 — 동별 가이드 페이지 4개 분류가 모두 채워진다.
