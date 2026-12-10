# Construction Site Safety Detection · YOLO11n

**English** | [简体中文](README.zh-CN.md)

This YOLO11n model was trained on only three classes from the original dataset: **safety cones, safety vests, and construction machinery**. All other label categories were removed before training. The best checkpoint achieved **0.893 mAP50** and **0.543 mAP50–95** on 114 validation images. The machinery label covers a general category. This run does not distinguish equipment types or detect missing safety gear.

## Quick start

Clone or download the repository. Save a photo as `sample.jpg` in the repository root and run the following from that directory with Python 3.12. The example runs on a CPU and uses the included [weights/best.pt](weights/best.pt).

```bash
python -m pip install "ultralytics==8.4.224"
```

Save this as `predict.py` and run `python predict.py`.

```python
from pathlib import Path
from ultralytics import YOLO

model = YOLO("weights/best.pt")
model.predict(source="sample.jpg", device="cpu", imgsz=640, conf=0.25,
              save=True, project=str(Path("runs").resolve()), name="construction-site-safety")
```

The first run saves the annotated image to `runs/construction-site-safety/sample.jpg`. Set `source` to an image directory for batch inference. The example confidence threshold is 0.25. [Ultralytics prediction docs](https://docs.ultralytics.com/modes/predict/)

## Classes

| ID | Model label | Meaning |
| --- | --- | --- |
| 0 | `Safety Cone` | Safety cone |
| 1 | `Safety Vest` | High-visibility safety vest |
| 2 | `machinery` | Construction machinery |

The [class list](classes.txt) preserves the checkpoint's spelling and class order.

## Training report

### Data and configuration

| Item | Configuration |
| --- | --- |
| Training run | Vision Train task `27b7f6ddb430` |
| Base model | Ultralytics YOLO11n initialized from `yolo11n.pt` |
| Dataset source | Roboflow Universe Projects, Construction Site Safety v27, YOLO-format annotations |
| Actual data split | 2,609 training images, 114 validation images, 82 test images |
| Epochs | 100 |
| Input size and batch size | 640 × 640, batch 16 |
| Optimizer and seed | `optimizer=auto` selected AdamW, seed 0 |
| Training environment | Python 3.12.16, Ultralytics 8.4.224, PyTorch 2.9.1+cu126 |

Vision Train retained the three classes above and remapped their IDs. The image counts are from the local training copy. The upstream v27 page lists 2,605 training images, so downloading v27 alone may not reproduce the exact training set. The full dataset is available from its original source. Annotated samples in this repository are generated training previews. [Roboflow dataset v27](https://universe.roboflow.com/roboflow-universe-projects/construction-site-safety/dataset/27) · [Dataset attribution](docs/dataset-attribution.md)

### Validation results

These metrics come from the final evaluation of `best.pt` on 114 validation images with 140 annotated objects. The test split is present in the dataset. The metrics below are for validation.

| Class | Objects | Precision | Recall | mAP50 | mAP50–95 |
| --- | ---: | ---: | ---: | ---: | ---: |
| All | 140 | 0.956 | 0.848 | 0.893 | 0.543 |
| Safety Cone | 44 | 0.950 | 0.858 | 0.873 | 0.506 |
| Safety Vest | 41 | 0.917 | 0.829 | 0.857 | 0.521 |
| machinery | 55 | 1.000 | 0.856 | 0.950 | 0.603 |

The machinery class scored highest on this validation set. Test on images from the target site before using the model in a new camera setup.

### Plots

![Training losses and validation metrics by epoch](docs/figures/results.png)

![Per-class precision–recall curves for the best checkpoint](docs/figures/BoxPR_curve.png)

![Normalized confusion matrix](docs/figures/confusion_matrix_normalized.png)

### Artifacts and reproducibility

| File | Purpose |
| --- | --- |
| [best.pt](weights/best.pt) · [last.pt](weights/last.pt) | Best validation weights and final epoch weights |
| [results.csv](training/results.csv) · [results.png](docs/figures/results.png) | Metrics and curves for all 100 epochs |
| [Confusion matrix](docs/figures/confusion_matrix.png) · [Normalized confusion matrix](docs/figures/confusion_matrix_normalized.png) | Inspect missed detections, false positives, and class confusion |
| [PR curve](docs/figures/BoxPR_curve.png) · [F1 curve](docs/figures/BoxF1_curve.png) · [Precision curve](docs/figures/BoxP_curve.png) · [Recall curve](docs/figures/BoxR_curve.png) | Compare class performance and confidence thresholds |
| [Label distribution](docs/figures/labels.jpg) · [Training and validation samples](training/samples) | Inspect training batches and compare validation annotations with predictions |
| [dataset.yaml](training/dataset.yaml) · [args.yaml](training/args.yaml) · [training_config.json](training/training_config.json) · [training-worker.log](training/training-worker.log) | Split layout, class mapping, training settings, and run log |
| [SHA256SUMS](SHA256SUMS) | Verify the included weight files |

Both checkpoints were tested on the same image on CPU. They produced the same predictions as their respective original checkpoints after absolute server paths were replaced with relative paths. Use `best.pt` for inference and deployment. Resuming with optimizer state requires a checkpoint that retains it.

To retrain, obtain the dataset, retain the three classes in the documented order across all splits, and place [dataset.yaml](training/dataset.yaml) in the dataset root. Start from `yolo11n.pt` and use the settings above.

## BM1684

This repository packages and verifies the PyTorch weights for CPU inference. AIBOX deployment and on-device metrics are outside this report.

## License

Roboflow lists the source dataset under CC BY 4.0. The YOLO11 weights are subject to Ultralytics' licensing terms. [Dataset attribution](docs/dataset-attribution.md) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [YOLO11 licensing information](https://docs.ultralytics.com/models/yolo11)
