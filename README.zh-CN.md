# 工地安全检测 · YOLO11n

[English](README.md) | **简体中文**

本次 YOLO11n 训练只保留了原始数据集中的 **安全锥、反光背心、工程机械** 三类，训练前已移除其余所有标注类别。最佳权重在 114 张验证图上的 **mAP50 为 0.893，mAP50–95 为 0.543**。工程机械为通用类别，本次训练未区分车辆型号，也未训练未穿戴防护装备的类别。

## 快速试跑

克隆仓库或下载 ZIP，把待测照片命名为 `sample.jpg` 放在仓库根目录。在该目录用 Python 3.12 运行以下命令。示例使用 CPU 和仓库内的 [weights/best.pt](weights/best.pt)。

```bash
python -m pip install "ultralytics==8.4.224"
```

将以下代码保存为 `predict.py`，然后运行 `python predict.py`。

```python
from pathlib import Path
from ultralytics import YOLO

model = YOLO("weights/best.pt")
model.predict(source="sample.jpg", device="cpu", imgsz=640, conf=0.25,
              save=True, project=str(Path("runs").resolve()), name="construction-site-safety")
```

首次运行的带框图片保存在 `runs/construction-site-safety/sample.jpg`。把 `source` 改为图片目录即可批量试跑。示例置信度阈值为 0.25。 [Ultralytics 推理文档](https://docs.ultralytics.com/modes/predict/)

## 类别

| ID | 模型标签 | 中文名称 |
| --- | --- | --- |
| 0 | `Safety Cone` | 安全锥 |
| 1 | `Safety Vest` | 反光背心 |
| 2 | `machinery` | 工程机械 |

[类别表](classes.txt) 保留了权重中的标签拼写和顺序。

## 训练报告

### 数据与配置

| 项目 | 本次配置 |
| --- | --- |
| 训练任务 | Vision Train `27b7f6ddb430` |
| 基础模型 | Ultralytics YOLO11n，初始权重 `yolo11n.pt` |
| 数据来源 | Roboflow Universe Projects 的 Construction Site Safety v27，YOLO 格式标注 |
| 实际数据划分 | 训练 2,609 张，验证 114 张，测试 82 张 |
| 训练轮数 | 100 |
| 输入尺寸与批次 | 640 × 640，batch 16 |
| 优化器与随机种子 | `optimizer=auto` 自动选择 AdamW，seed 0 |
| 训练环境 | Python 3.12.16、Ultralytics 8.4.224、PyTorch 2.9.1+cu126 |

在 Vision Train 中仅保留上面三类并重新编号。图像数量以本机训练数据副本为准。上游 v27 页面列出 2,605 张训练图，重新下载 v27 后，训练集可能与本次实际使用的集合存在差异。完整数据集请从原项目下载，仓库中的带标注图片是本次训练生成的预览。 [Roboflow v27 数据集](https://universe.roboflow.com/roboflow-universe-projects/construction-site-safety/dataset/27) · [数据来源署名](docs/dataset-attribution.md)

### 验证结果

以下结果来自训练结束后对 `best.pt` 的最终验证，114 张验证图共包含 140 个标注框。原数据有测试集划分，下表为验证集结果。

| 类别 | 目标数 | Precision | Recall | mAP50 | mAP50–95 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 全部 | 140 | 0.956 | 0.848 | 0.893 | 0.543 |
| Safety Cone | 44 | 0.950 | 0.858 | 0.873 | 0.506 |
| Safety Vest | 41 | 0.917 | 0.829 | 0.857 | 0.521 |
| machinery | 55 | 1.000 | 0.856 | 0.950 | 0.603 |

工程机械在这套验证数据上得分最高。更换工地或相机后，宜用目标现场的独立样图复测。

### 统计图

![训练损失和验证指标随轮数变化](docs/figures/results.png)

![最佳权重的逐类准确率与召回率曲线](docs/figures/BoxPR_curve.png)

![归一化混淆矩阵](docs/figures/confusion_matrix_normalized.png)

### 产出与复现

| 文件 | 用途 |
| --- | --- |
| [best.pt](weights/best.pt) · [last.pt](weights/last.pt) | 最佳验证权重和最后一轮权重 |
| [results.csv](training/results.csv) · [results.png](docs/figures/results.png) | 100 轮训练指标与曲线 |
| [混淆矩阵](docs/figures/confusion_matrix.png) · [归一化混淆矩阵](docs/figures/confusion_matrix_normalized.png) | 查看漏检、误报和类别混淆 |
| [PR 曲线](docs/figures/BoxPR_curve.png) · [F1 曲线](docs/figures/BoxF1_curve.png) · [Precision 曲线](docs/figures/BoxP_curve.png) · [Recall 曲线](docs/figures/BoxR_curve.png) | 对比类别表现和置信度阈值 |
| [类别分布](docs/figures/labels.jpg) · [训练与验证样图](training/samples) | 查看训练批次并对照验证图的标注和预测 |
| [dataset.yaml](training/dataset.yaml) · [args.yaml](training/args.yaml) · [training_config.json](training/training_config.json) · [training-worker.log](training/training-worker.log) | 数据划分、类别映射、训练参数与运行日志 |
| [SHA256SUMS](SHA256SUMS) | 校验仓库内两份权重 |

归档时把服务器绝对路径改成相对路径。两份归档权重在同一张图上用 CPU 试跑，预测结果与各自的原权重一致。推理优先使用 `best.pt`。需要恢复优化器状态时，应使用保留了该状态的检查点。

复训时，从源项目获取数据，在各划分中保留上述三类并按表中顺序重新编号。将 [dataset.yaml](training/dataset.yaml) 放在数据集根目录，再用 `yolo11n.pt` 和上表参数训练。

## BM1684

本仓库整理并验证了 PyTorch 权重的 CPU 推理。本报告未涵盖 AIBOX 上板测试与性能数据。

## 许可

Roboflow 将源数据集标注为 CC BY 4.0。YOLO11 权重适用 Ultralytics 的许可条款。 [数据来源署名](docs/dataset-attribution.md) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [YOLO11 许可说明](https://docs.ultralytics.com/models/yolo11)
