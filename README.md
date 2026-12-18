# multiplex-cinema-dashboard

> 국내 영화관 입지·역세권 POI와 박스오피스 매출·소비지출을 비교하는 분석 대시보드

- **수행 시기 / 형태**: `2025.01 – 2026.02` · 개인 파이프라인 확장 (2024-2 비즈니스애널리틱스개론 6인 팀 입지 분석을 자동 빌드 대시보드로 재구축)
- **핵심 스택**: `Python` · `pandas` · `Folium`

![극장 및 지하철역 분포 지도](docs/images/theaters-and-stations.jpg)

## 핵심 기능
- **다원천 입지·실적 통합 파이프라인(`pipeline.py`)**: 2004~2021 박스오피스 추이, 8개 권역 소비지출·점유율 상관, Kakao 지오코딩 기반 영화관·지하철역·쇼핑몰 인접 지도, 네이버 블로그 키워드 빈도를 단일 실행(`run.sh`)으로 처리
- **단일 인라인 HTML 대시보드 조립**: 차트 PNG·Folium 지도·CSV 미리보기를 외부 서버 의존 없는 단일 `outputs/dashboard.html`로 패키징 및 단계별 성공/건너뜀 상태 기록

## 아키텍처
```mermaid
flowchart LR
    Files["극장·역 Excel / 박스오피스 CSV"] --> Charts["매출 추세 · 권역 상관 분석"]
    Files --> Maps["Kakao 좌표 변환 · Folium 입지 지도"]
    Naver["NAVER 검색 API"] --> Keywords["키워드 빈도 · 워드클라우드"]
    Charts --> HTML["outputs/dashboard.html 단일 패키징"]
    Maps --> HTML
    Keywords --> HTML
```

## 핵심 트러블슈팅 및 검증
- **웹 마크업 변경에 취약한 크롤러 중단 및 JVM 형태소 의존성 실패 대응**
  - **원인**: 정적 HTML 스크래핑 수집기가 포털 DOM 변경 시마다 깨지고, 로컬 환경별 JVM/KoNLPy 미설치 시 파이프라인 전체가 중단되는 문제 발생
  - **해결**: 공식 Kakao 로컬·Naver 검색 REST API 수집기로 전면 교체하고, KoNLPy 미가용 시 정규식 토크나이저 폴백 및 `config.yaml` 무키(No-API) 차트 단독 빌드 토글을 분리해 재현성 확보
- **분석 가설 검증**: 단순 지점 수 확대와 권역 점유율 간 비유의 구간을 확인하여 입지 적합성(역세권·복합몰 인접성) 중심 해석으로 전환(상관과 인과관계 경계 명시)

## 빠른 실행
```sh
# 생성 완료된 대시보드 즉시 열람: outputs/dashboard.html
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env && bash run.sh
```

## 디렉터리 구조
```text
├── pipeline.py · run.sh          # 단계별 분석 오케스트레이션 및 인라인 HTML 빌더
├── config.yaml · .env.example    # 실행 단계 토글 및 API 키 설정
├── Integrate_stations.py · Spot.py # 극장·역세권·쇼핑몰 공간 매핑
├── Consumtion_Share_Analysis.py  # 소비지출·점유율 상관 및 시계열 분석
└── outputs/dashboard.html        # 단일 파일 통합 분석 대시보드 산출물
```
