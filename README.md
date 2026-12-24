# 👋 Hi, I'm 0minss

**AI · Healthcare · Data Science**

**평균혈당이 비슷해도 혈당이 오르내리는 폭은 얼마나 다를까요?**  
연속혈당 연구에서 비저혈당군과 저혈당 Level 2군의 평균혈당 차이는 3.30 mg/dL였고, 혈당 변동계수는 9.06%p 차이가 났습니다.

이처럼 평균만으로는 놓치기 쉬운 변화를 시계열에서 찾습니다. 병원과 자격증을 추천하는 서비스에서는 사용자가 추천 근거를 직접 비교할 수 있도록 설계합니다.

## 🔬 연구와 예측 모델

| 프로젝트 | 분석 방법 | 결과와 자료 |
| :--- | :--- | :--- |
| [CGM 저혈당 패턴 분석](https://github.com/0minss/CGM-Hypoglycemia-Analysis) | 387명의 연속혈당 기록에서 변동계수와 저혈당 지속 시간, 발생 시각을 비교했습니다. | 저혈당 발생률이 **새벽 2–5시**에 높아졌습니다. [학회 발표](https://github.com/0minss/CGM-Hypoglycemia-Analysis/blob/main/materials/presentation.pdf) |
| [hERG 저해율 예측](https://github.com/0minss/hERG-Inhibition-Prediction) | RDKit, Morgan 지문, ChemBERTa 등 12개 특징 조합을 같은 검증 조건에서 비교하고 XGBoost와 LightGBM의 예측을 결합했습니다. | 2026 MixUp AI Hackathon Track 2 **팀 최종 4위** · [실험 설계](https://github.com/0minss/hERG-Inhibition-Prediction/blob/main/docs/experiments.md) |
| [베어링 잔여수명 예측](https://github.com/0minss/Bearing-RUL-Prediction) | 4채널 진동 신호에서 시간·주파수 특징을 추출하고 열화 경로를 비교해 남은 운전 시간을 추정했습니다. | 2026 KSPHM–KIMM 기계 데이터 챌린지 **예선 48팀 중 17위** · [기술 보고서](https://github.com/0minss/Bearing-RUL-Prediction/blob/main/docs/technical-report.pdf) |

## 🛠️ 데이터로 만든 서비스

| 프로젝트 | 사용자가 할 수 있는 일 | 구현 방식 |
| :--- | :--- | :--- |
| [어디아파?](https://github.com/0minss/Medilux-TAVE-Hospital-Finder) | 증상을 검색하고, 거리와 리뷰를 기준으로 주변 병원을 비교합니다. | Python 기반 평점 보정과 거리 가중치 적용 · [52초 시연](https://github.com/0minss/Medilux-TAVE-Hospital-Finder/blob/main/materials/demo.mp4) |
| [청년 맞춤형 자격증 로드맵](https://github.com/0minss/Vulnerable_Groups_RAG) | 설문 응답과 희망 직무에 맞는 자격증을 찾고, 준비 순서와 시험 일정을 확인합니다. | 문서 검색과 추천 근거 생성, Q-Net·Work24 API 연동 · [RAG 설계](https://github.com/0minss/Vulnerable_Groups_RAG/blob/main/RAG_PIPELINE.md) |
| [안전한 자취방 구하기](https://github.com/0minss/safe_house) | 서울의 동별 안전도와 매물 반경 500m 안의 CCTV·가로등 등 주변 환경을 지도에서 비교합니다. | K-means 군집화와 다중회귀 분석 · [주소 검색 코드](https://github.com/0minss/safe_house/blob/main/address.html) |
