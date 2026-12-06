Used Car Price Prediction

프로젝트 개요

중고차의 연식, 주행거리, 연료 종류 등의 정보를 사용하여 판매 가격을 예측하는 머신 러닝 모델(RandomForestRegressor,lightgbm)을 학습하고
결측치 처리 방식에 따라 머신 러닝 모델의 성능이 어떻게 달라지는 알아보도록 하자

데이터

Kaggle Used Car Dataset

개발환경

Google Colab

사용 라이브러리

pandas

numpy

train_test_split

LabelEncoder

RandomForestRegressor

lightgbm

mean_absolute_error

r2_score

폴더 구조

used-car-price-prediction

├── used_car_prediction.ipynb

└── data

└── used_cars.csv

실행 방법

1. Repository를 다운로드한다.

2. Google Colab을 실행한다.

3. used_car_price_prediction.ipynb 파일을 연다.

4. used_cars.csv 파일을 Colab 작업 폴더에 업로드한다.

5. 모든 셀을 순서대로 실행한다.

6. 중고차 가격 예측 결과와 모델 성능을 확인한다

결측치 처리 방법

결측치를 의미 있는 범주('Unknown')로 유지

최빈값(Mode)로 대체

모델

RandomForestRegressor

LightGBMRegressor

평가 지표

MAE R² Score
