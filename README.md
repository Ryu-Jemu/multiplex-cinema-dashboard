# Cinema Dashboard · 국내 영화관 분석

국내 영화관과 지하철역의 위치를 지도에서 함께 보고, 연도별 개봉 편수·관객·매출과 소비지출·점유율의 관계를 살펴보는 데이터 분석 프로젝트입니다. 표, 그래프, 지도와 키워드 결과를 하나의 HTML 대시보드로 모읍니다.

![극장과 지하철역을 함께 표시한 실제 지도 화면](docs/images/theaters-and-stations.jpg)

*프로젝트가 생성한 극장·역 지도 화면입니다. 지도 데이터 표시는 화면의 출처를 따릅니다.*

## 기술 스택

| 영역 | 기술 | 역할 |
|---|---|---|
| 데이터 처리 | Python, pandas, openpyxl, NumPy | 영화관·역 Excel과 지표 CSV 로딩 및 정리 |
| 지도 | Folium, Leaflet, Kakao 주소 검색 | 시설 위치 표시와 주소 좌표 변환 |
| 분석 | SciPy, scikit-learn, Matplotlib | 연도별 추세와 소비지출·점유율 비교 |
| 텍스트 | NAVER 블로그 검색, KoNLPy, WordCloud | 검색 결과 키워드 추출과 빈도 시각화 |

## 아키텍처

```mermaid
flowchart LR
    Files["영화관·역 Excel / 영화 지표 CSV"] --> Charts["지표·추세·상관 분석"]
    Files --> Maps["Folium 극장·역 / 쇼핑몰 지도"]
    Kakao["Kakao 주소 검색"] -.-> Maps
    Naver["NAVER 블로그 검색"] --> Keywords["명사 빈도·워드클라우드"]
    Charts --> HTML["outputs/dashboard.html"]
    Maps --> HTML
    Keywords --> HTML
```

`pipeline.py`는 `config.yaml`에 따라 단계를 실행합니다. PNG, 지도 HTML과 키워드 미리보기를 최종 파일에 포함하고 중간 산출물을 정리합니다. 단계별 성공·실패·건너뜀은 대시보드의 실행 요약에서 확인할 수 있습니다.

## 분석 결과

| 화면 | 읽는 방법 |
|---|---|
| 영화 지표 | 개봉 편수·관객·매출의 연도별 흐름을 비교합니다. |
| 극장 입지 | 극장과 지하철역의 위치 및 쇼핑몰 인접 사례를 지도에서 확인합니다. |
| 3D·상관 분석 | 소비지출과 점유율의 관계 및 추세를 탐색합니다. |
| 검색 키워드 | 지정한 검색어의 블로그 검색 결과에서 명사 빈도와 워드클라우드를 확인합니다. |

![블로그 검색 결과로 생성한 실제 키워드 워드클라우드](docs/images/keyword-wordcloud.jpg)

지도는 거리·접근성의 탐색용입니다. 상관은 인과관계를 설명하지 않으며, 키워드 빈도는 해당 검색어와 수집 시점의 검색 표본을 반영합니다.

## 실행 방법

### 저장된 결과 보기

저장소를 내려받아 [`outputs/dashboard.html`](outputs/dashboard.html)을 브라우저에서 엽니다. 저장소의 결과로 차트를 확인할 수 있으며, 지도 타일과 Leaflet 리소스를 불러오려면 네트워크가 필요할 수 있습니다.

### 결과 다시 생성하기

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
bash run.sh
```

- 지도 단계는 `KAKAO_REST_API_KEY`를 사용합니다. 텍스트 단계는 `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET`을 사용합니다. KoNLPy·JVM을 사용할 수 없으면 정규식으로 대체하며, 워드클라우드에는 한글 글꼴이 필요합니다.
- API 없이 파일 기반 차트만 다시 만들려면 [`config.yaml`](config.yaml)의 `pipeline.run_maps`와 `pipeline.run_text_analysis`를 `false`로 설정합니다.
- 기본 출력 경로에서 재생성하면 저장소에 포함된 대시보드를 덮어씁니다. 기존 결과를 함께 보려면 설정의 `paths.output_dir`로 다른 디렉터리를 지정합니다.

## 프로젝트 구성

| 경로 | 내용 |
|---|---|
| [`pipeline.py`](pipeline.py) · [`run.sh`](run.sh) | 분석 단계 실행과 최종 HTML 조립 |
| [`config.yaml`](config.yaml) · [`.env.example`](.env.example) | 입력·출력 경로, 실행 단계와 선택 API 설정 |
| [`Visualization.py`](Visualization.py) · [`Graph3D.py`](Graph3D.py) · [`Consumtion_Share_Analysis.py`](Consumtion_Share_Analysis.py) | 지표·3D·소비지출 분석 |
| [`Integrate_stations.py`](Integrate_stations.py) · [`Spot.py`](Spot.py) · [`text_analysis.py`](text_analysis.py) | 지도와 텍스트 분석 |
