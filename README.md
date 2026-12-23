# wafer-map-analysis
# 반도체 CVD 공정 데이터 분석 & Z-score 등고선 웨이퍼 맵 시각화

Excel 1차 전처리/통계 검증을 통해 도출한 계측 데이터를 기반으로, Python을 활용해 웨이퍼 면내 공간 편차를 시각화하고 설비 고유 취약 지점을 규명한 프로젝트입니다.

## 📌 주요 분석 내용
- **데이터 전처리:** Tracking(100장)과 계측(50장) 데이터를 `LOT_WF` 키로 매칭하고, 계측 신뢰도 지표(`GOF_1`) 이상치(`AAA.1_5`)를 제외하여 유효 49장 모수 확보
- **표준화(Z-score) 적용:** 절대 스펙 이탈 건수 집계 시 발생하는 레시피별 두께 편차 왜곡을 제거하기 위해, 웨이퍼 내부 평균·표준편차 기준 Z-score 표준화 수행
- **공간 보간 및 시각화:** SciPy `griddata` 보간법을 활용해 등고선 웨이퍼 맵 3종을 생성하고, 설비 고유 취약 지점 **37번(0, -80, 평균 Z = +2.37)** 규명

## 🛠 사용 기술
- **Python:** `Pandas`, `NumPy`, `Matplotlib`, `SciPy`, `OpenPyXL`
- **Excel:** `VLOOKUP`, `AVERAGEIF`, `±3σ` 관리선, 콤보 차트

## 📊 시각화 결과
![Z-score Wafer Map](./3rd_wafer_map_zscore_contour.png)

## 📂 파일 구성
- `wafer_visualization.ipynb`: 데이터 전처리 및 등고선 웨이퍼 맵 시각화 전체 코드 (실행 결과 포함)
- `3rd_wafer_map_zscore_contour.png`: 웨이퍼 맵 3종 비교 결과 이미지