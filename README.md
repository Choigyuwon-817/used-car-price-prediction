Used Car Price Prediction

프로젝트 개요

중고차의 연식, 주행거리, 연료 종류 등의 정보를 사용하여 판매 가격을 예측하는 머신러닝 모델을 개발하였다.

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

Repository 다운로드

Google Colab 실행

used_car_prediction.ipynb 업로드

모든 셀을 순서대로 실행

결측치 처리 방법

결측치를 의미 있는 범주('Unknown')로 유지

최빈값(Mode)로 대체

모델

RandomForestRegressor

LightGBMRegressor

평가 지표

MAE R² Score
