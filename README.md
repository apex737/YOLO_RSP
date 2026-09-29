# YOLO 가위바위보 에지 배포

## v1 — `RSP_v1/` (종료)

YOLO26n 한 모델로 손 탐지와 가위·바위·보 분류를 한 번에 하는 방식. Raspberry Pi 현장 성능이 목표에 못 미쳐 종료했다.
단계별 설명은 [`RSP_v1/README.md`](RSP_v1/README.md).

### 빈 폴더에서 재현하기

**PC (학습·변환)**

```bash
git clone https://github.com/apex737/YOLO_RSP.git && cd YOLO_RSP
uv venv --python 3.12 && source .venv/bin/activate
uv pip install -r requirements.txt
cp .env.example .env            # Kaggle 키를 채운다
nbstripout --install --attributes .gitattributes   # 커밋할 때 노트북 출력을 지운다
```

VS Code에서 노트북을 열면 노트북이 있는 폴더(`RSP_v1/`)가 작업 폴더가 된다 (`.vscode/settings.json`).

| 순서 | 노트북 | 장치 | 입력 | 만드는 것 |
|---|---|---|---|---|
| 1 | `01_파인튜닝` | GPU PC | Kaggle 공개 데이터 | `rock-paper-scissors-yolo/`, `runs/…/best.pt` |
| 2 | `02_경량화_성능검증` | PC | best.pt | `artifacts/` NCNN 모델, manifest |
| 3 | `03_라즈베리파이_배포_성능검증` | Pi | artifacts | `reports/pi/` 측정 CSV |
| 4 | `04_ROI_성능비교` | Pi | artifacts | `reports/pi/` (기각된 실험) |
| 5 | `05_데이터_수집` | Pi | 카메라 | `dataset_pi/` — **저장소에 포함** |
| 6 | `06_초벌_라벨_생성` | PC | best.pt, dataset_pi | 라벨 — **검수를 마친 결과가 저장소에 포함** |
| 7 | `07_파이캠_추가학습` | GPU PC | best.pt, dataset_pi, 공개 데이터 | best_pi.pt, NCNN, manifest |

5·6의 결과물(Pi 사진 177장, 검수한 라벨, 촬영 메타데이터)은 다시 만들 수 없으므로 저장소에 들어 있다. 나머지는 노트북을 실행하면 다시 생긴다.

**Raspberry Pi (03·04·05)**: [`requirements-pi.txt`](requirements-pi.txt) 머리말대로 설치하고, PC에서 만든 `RSP_v1/artifacts/`를 Pi의 같은 위치로 복사한다.

### 재현해도 수치는 같지 않다

학습은 GPU 비결정성 때문에 매번 조금씩 다른 가중치를 만든다. v1의 결론을 떠받치는 측정값(CSV)과 분석 리포트는 저장소에 없고 로컬에만 있다.
