# 4WAY

YOLO 기반 교차로 차량·보행자 혼잡도 및 근접 위험 모니터링 시스템

## 프로젝트 정보
- 기간: 2025.04.03 ~ 2025.04.18
- 우리인재개발원 심화 AI 교육과정, 4인 팀 프로젝트
- 이보라: 팀장, 기획·일정 관리, 이미지 수집, 라벨링, 모델 학습·평가 참여, 영상 분석 및 대시보드 구현, 코드 통합, 중간 발표
- 중간 발표: 4월 11일 / 최종 발표: 4월 18일
- 모델 테스트 및 학습의 일정표상 주담당은 다른 팀원이며, 공동 개발 결과를 보존한 포트폴리오입니다.

## 기술 환경
Python 3.9.21(원본 기록), Ultralytics YOLO11, OpenCV, ByteTrack, Roboflow, Streamlit, Pandas, Plotly, Schedule

## 주요 기능
- CCTV 이미지 10초 간격 자동 수집 및 라벨링 데이터 구축
- YOLO 모델 학습 및 추가 학습, 평가 결과 비교
- 640×480 영상 프레임 객체 탐지 및 ByteTrack 추적
- 차량·보행자별 객체 수 집계: 0~4 원활, 5~9 보통, 10~14 혼잡, 15 이상 매우 혼잡
- 바운딩 박스 중심점 간 유클리드 픽셀 거리: 차량 간 50px 미만, 차량·보행자 간 60px 미만 경고
- Streamlit 대시보드 및 5초 간격 혼잡도 추이 그래프

## 실행 방법
Python 3.9 환경을 권장합니다. Git Bash 예시:

```bash
python -m venv .venv
source .venv/Scripts/activate # Windows Git Bash (Linux/macOS: source .venv/bin/activate)
pip install -r team_project/requirements.txt
export VIDEO_SOURCE="/path/to/authorized/video.mp4"
streamlit run team_project/app.py
```

허가된 영상 또는 스트림만 사용하세요. 기본 모델은 원본 app.py가 참조한 train2/best.pt입니다. MODEL_PATH 환경변수로 변경할 수 있으나 클래스 ID 매핑을 확인해야 합니다. 신뢰할 수 있는 모델 파일만 로드하세요. 이미지 수집은 동일한 VIDEO_SOURCE 설정 후 `python team_project/collect_img.py`로 실행합니다(Ctrl+C로 종료). .env.example은 설정 예시이며 자동 로드되지 않습니다.

## 학습 결과
`team_project/runs/detect/`에 원본의 학습 결과 CSV 및 평가 그래프를 보존했습니다. 학습별 데이터 구성 및 조건이 다를 수 있어 단순 성능 비교에는 주의가 필요합니다. 전체 데이터셋은 포함하지 않습니다.

## 공개용 정리 및 한계
- 원본 CCTV 주소와 절대 경로를 환경변수 및 상대 경로로 변경했습니다.
- 원본 실행 모델 하나만 포함하고 나머지 가중치, 원본 영상 이미지, 학습 배치 이미지, 발표 PDF, 내부 Notion 자료, 이벤트 로그 및 절대 경로가 포함된 학습 설정은 제외했습니다.
- 의존성 목록은 실제 import 기준으로 보완했으며 설치 및 실행은 검증되지 않았습니다.
- 픽셀 거리와 객체 수는 실험용 기준이며 실제 물리적 거리, 사고 예측 또는 검증된 교통 안전 지표가 아닙니다.
- 원본 코드의 클래스 ID 및 분석 로직을 유지했습니다. 원본의 OpenMP 충돌 우회 설정도 남아 있어 환경별 검토가 필요합니다.
- 팀 공개 동의와 별도로 모델 및 데이터의 제3자 라이선스 조건을 확인해야 합니다. Ultralytics 라이선스: https://www.ultralytics.com/license

## 배운 점
데이터 수집부터 모델 학습·평가, 영상 처리 및 분석 결과 시각화까지 AI 응용 서비스 개발 흐름을 경험했습니다.
