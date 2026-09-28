# weights/

**실제로 배포에 쓰는 가중치 한 개만** 둡니다.

`runs/`는 학습할 때마다 `rps_gesture`, `rps_gesture2`, `rps_gesture3`... 로 계속 늘어나고
그 안에는 `best.pt`와 `last.pt`가 쌍으로 쌓입니다. 이 폴더 전체를 Git에 올리면
재학습할 때마다 저장소가 10 MB씩 불어나고, 반대로 통째로 제외하면
**정작 배포한 가중치가 버전 관리 밖으로 사라집니다.** 2026-09-28 사고가 정확히 후자였습니다.

그래서 `runs/`는 전부 제외하고, 학습 결과 중 **배포하기로 결정한 것만** 이 폴더로 승격시킵니다.

```bash
cp runs/detect/finetune/rps_gesture/weights/best.pt RSP/weights/best.pt
git add -f RSP/weights/best.pt && git commit -m "weights: rps_gesture 학습 결과 배포본으로 승격"
```

`git log RSP/weights/best.pt` 하나로 "언제 어떤 가중치를 배포했는지"가 남습니다.

| 파일 | 출처 | 검증 기준 |
|---|---|---|
| `best.pt` | `finetune/rps_gesture` (2026-09-22 학습, YOLO26n, 30 epochs, imgsz 640) | val mAP50 0.9775 / test mAP50 0.9341 (`artifacts/deployment_manifest_320.json`) |
| `best_pi.pt` | 07 노트북 — `best.pt`에서 이어서 Pi 사진 추가학습 (판정 통과 시에만 생성) | Pi 검증 판 정답률·공개 test mAP50 (`artifacts/deployment_manifest_pi_320.json`) |

두 파일을 나란히 두는 동안은 **Pi 실측으로 어느 쪽을 쓸지 정하는 기간**입니다. 결정이 나면 쓰지 않는 쪽을 지우고 커밋하세요. Git 이력에는 남습니다.
