# codex_dashboard

Wine 데이터셋 분류 결과를 바탕으로 발표용 HTML 대시보드를 생성하는 프로젝트입니다.

## 실행 흐름

1. `train.py` 실행
2. `results.json` 생성
3. `dashboard.html` 생성 및 확인

## 파일 설명

- `train.py`: 모델 학습 및 평가 수행
- `results.json`: 모델 성능 결과 저장
- `dashboard.html`: 발표용 단일 페이지 대시보드

## 실행 방법

```bash
python train.py
```

실행 후 `results.json`이 생성되며, 이를 기반으로 `dashboard.html`에서 성능을 시각화합니다.

## 모델 정보

- Dataset: Wine
- Model: LogisticRegression + StandardScaler
- 주요 지표: 교차검증 정확도, 테스트 정확도, classification report, confusion matrix
