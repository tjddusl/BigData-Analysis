# Streaming Algorithms

## 프로젝트 소개

MovieLens 1M 데이터셋을 활용하여 Bloom Filter와 Count-Min Sketch를 구현하고, 스트리밍 환경에서 알고리즘의 정확도, 메모리 사용량 및 처리 시간의 차이를 비교하고 분석하는 프로젝트이다.

## 사용 데이터셋

- MovieLens 1M Dataset
- 데이터 샘플: 1,000,209개
- 데이터 구성: UserID, MovieID, Rating, Timestamp
- 데이터 출처: https://grouplens.org/datasets/movielens/1m/

## 주요 실험 내용

- 대용량 데이터 스트리밍 처리
- Bloom Filter 직접 구현
- Count-Min Sketch 직접 구현
- Set 및 Dictionary 기반 Ground Truth 계산
- Bloom Filter의 오탐률 및 미탐률 분석
- Count-Min Sketch의 빈도 추정 정확도 및 상대오차 분석
- 비트 배열 크기 및 해시 함수 개수에 따른 성능 비교
- Width 및 Depth에 따른 성능 비교
- 메모리 사용량 및 메모리 절감률 비교
- 데이터 처리 시간 및 초당 처리량 비교
- 정확도와 메모리 사이의 트레이드오프 분석

## 개발 환경

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib

## 실행 방법

Streaming_Algorithms.ipynb 파일을 Google Colab에서 열고 코드 셀을 순서대로 실행한다. 데이터셋은 코드 실행 시 자동으로 다운로드되며, 실험 완료 후 성능 비교 결과와 그래프를 ZIP 파일로 다운로드할 수 있다.
