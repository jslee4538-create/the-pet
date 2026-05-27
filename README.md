# 더펫 (The Pet)

부산 반려동물 동반 가능 관광지 · 숙소 · 식당 인터랙티브 지도

## 미리보기

114개 반려동물 동반 가능 스팟을 Leaflet 기반 인터랙티브 지도로 제공합니다.

- 카테고리별 필터 (관광지, 숙박, 음식점, 문화시설, 레포츠, 쇼핑, 축제/행사)
- 지역별 필터 (부산 / 전국)
- 마커 클러스터링
- 팝업 카드 (이미지, 주소, 전화번호, 홈페이지 링크)
- 부산 스팟 골드 하이라이트

## 사용법

### 1. 지도 바로 보기

`busan_pet_tour_map.html`을 브라우저에서 열면 됩니다.

### 2. 데이터 직접 수집하기

```bash
# .env 파일에 공공데이터포털 API 키 설정
cp .env.example .env
# .env 파일 편집 후 API 키 입력

# 데이터 수집
python fetch_pet_tour.py

# 지도 생성
python build_pet_map.py
```

## 파일 구조

```
the-pet/
├── fetch_pet_tour.py        # Tour API 데이터 수집 스크립트
├── build_pet_map.py         # Leaflet 인터랙티브 지도 생성
├── pet_tour_data.json       # 수집된 114개 스팟 데이터
├── pet_stays_busan.json     # 부산 숙박 홈페이지 정보
├── busan_pet_tour_map.html  # 완성된 인터랙티브 지도
└── .env.example             # API 키 설정 템플릿
```

## 데이터 출처

- [한국관광공사 TourAPI v2](https://api.visitkorea.or.kr/) (공공누리 1유형)
- `searchKeyword2`, `detailIntro2`, `detailCommon2` 엔드포인트 활용

## 라이선스

MIT
