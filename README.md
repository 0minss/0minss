# 👋 Hi, I'm 0minss

**AI · Healthcare · Data Science**

**평균혈당이 비슷해도 혈당이 오르내리는 폭은 얼마나 다를까요?**  
연속혈당 연구에서 비저혈당군과 저혈당 Level 2군의 평균혈당 차이는 3.30 mg/dL였습니다. 두 그룹의 혈당 변동계수는 각각 **26.08%와 35.14%**로, 9.06%p 차이가 났습니다.

혈당과 진동 신호에서 평균만으로는 놓치기 쉬운 변화를 찾습니다. 병원과 자격증을 추천할 때는 사용자가 선택 기준을 직접 비교할 수 있게 설계합니다.

## 🔬 연구와 예측 모델

| 프로젝트 | 분석 방법 | 결과와 자료 |
| :--- | :--- | :--- |
| [CGM 저혈당<br>패턴 분석](https://github.com/0minss/CGM-Hypoglycemia-Analysis) | 387명의 연속혈당 기록에서 혈당 변동성과 저혈당 지속 시간, 발생 시각을 비교했습니다. | **새벽 2–5시** 저혈당 발생률 상승<br>[학회 발표](https://github.com/0minss/CGM-Hypoglycemia-Analysis/blob/main/materials/presentation.pdf) |
| [hERG<br>저해율 예측](https://github.com/0minss/hERG-Inhibition-Prediction) | RDKit, Morgan 지문, ChemBERTa 등 12개 특징 조합을 비교하고 부스팅 모델의 예측을 결합했습니다. | 2026 MixUp AI Hackathon Track 2<br>**팀 최종 4위** · [실험 설계](https://github.com/0minss/hERG-Inhibition-Prediction/blob/main/docs/experiments.md) |
| [베어링<br>잔여수명 예측](https://github.com/0minss/Bearing-RUL-Prediction) | 4채널 진동 신호에서 시간·주파수 특징을 추출하고 열화 경로를 비교해 남은 운전 시간을 추정했습니다. | 2026 KSPHM–KIMM 기계 데이터 챌린지<br>**예선 48팀 중 17위** · [기술 보고서](https://github.com/0minss/Bearing-RUL-Prediction/blob/main/docs/technical-report.pdf) |

## 🛠️ 데이터로 만든 서비스

| 프로젝트 | 사용자가 할 수 있는 일 | 구현 방식 |
| :--- | :--- | :--- |
| [어디아파?](https://github.com/0minss/Medilux-TAVE-Hospital-Finder) | 증상을 검색한 뒤 거리와 리뷰로 주변 병원을 비교합니다. | Python으로 리뷰 수에 따라 평점 보정<br>[52초 시연](https://github.com/0minss/Medilux-TAVE-Hospital-Finder/blob/main/materials/demo.mp4) |
| [청년 맞춤형<br>자격증 로드맵](https://github.com/0minss/Vulnerable_Groups_RAG) | 설문 응답과 희망 직무에 맞는 자격증을 찾고, 준비 순서와 시험 일정을 확인합니다. | HyDE 검색, Q-Net·Work24 API 연동<br>[RAG 설계](https://github.com/0minss/Vulnerable_Groups_RAG/blob/main/RAG_PIPELINE.md) |
| [안전한<br>자취방 구하기](https://github.com/0minss/safe_house) | 서울의 동별 안전도와 매물 반경 500m 안의 CCTV·가로등을 반영한 안전 점수를 지도에서 비교합니다. | K-means 군집화, 다중회귀 분석<br>[주소 검색 코드](https://github.com/0minss/safe_house/blob/main/address.html) |
