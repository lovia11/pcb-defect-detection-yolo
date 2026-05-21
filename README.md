# PCB Defect Detection with YOLO

本仓库是神经网络课程实验：PCB 板瑕疵检测。

## 1. 实验任务

基于老师提供的 PCB 板瑕疵训练集和测试集，完成目标检测实验，主要包括：

- 训练 PCB 瑕疵检测模型；
- 在测试集上计算 mAP@IoU=0.5；
- 输出单类别 AP；
- 可视化展示 GT 与检测结果的对比。

## 2. 缺陷类别

| class_id | class_name | 简写 |
|---:|---|---|
| 0 | mouse_bite | M |
| 1 | open_circuit | O |
| 2 | short | S |
| 3 | spur | Sp |
| 4 | spurious_copper | SC |

## 3. 方法概述

本实验使用 Ultralytics YOLO 进行 PCB 缺陷检测。主要流程如下：

1. 解析老师提供的数据集；
2. 将 VOC XML 和 YOLO txt 标注统一转换为 YOLO 格式；
3. 固定五类 PCB 缺陷的类别映射；
4. 使用预训练 YOLO 模型进行迁移学习；
5. 使用较高输入分辨率 imgsz=1280，以缓解小目标检测困难；
6. 在测试集上计算 mAP50 和单类别 AP；
7. 生成 GT 与 Prediction 的可视化对比图。

## 4. 当前测试集结果

测试集 AP 结果见：

    results/ap/test_ap_summary.csv

当前独立测试集整体 mAP50 约为 0.0054。

其中 mouse_bite 类别有少量检测效果，其余类别 AP 接近 0。该结果较低，主要原因包括：

- PCB 瑕疵目标极小；
- 训练集与测试集存在分布差异；
- 普通整图 YOLO 检测容易漏检小缺陷；
- 不同类别瑕疵在局部纹理上容易混淆。

该现象与课程实验说明中“默认或普通 YOLO 在该任务上 mAP 较低”的预期基本一致。

## 5. 仓库结构

    .
    ├── README.md
    ├── requirements.txt
    ├── .gitignore
    ├── configs/
    │   └── data.yaml
    ├── weights/
    │   └── best_yolo11s_1280.pt
    └── results/
        ├── ap/
        │   └── test_ap_summary.csv
        └── visualizations/
            └── *_compare.jpg

## 6. 重要说明

原始训练集、测试集压缩包以及完整转换后的图片数据集没有上传到 GitHub 仓库。

原因是这些文件体积较大，不适合直接纳入 Git 历史。仓库中主要保留：

- 实验说明；
- 配置文件；
- 训练得到的模型权重；
- 测试集 AP 结果；
- 少量 GT 与 Prediction 对比图。

如需复现实验，请将老师提供的原始数据集放入本地或 Google Drive 后，再运行数据转换与训练流程。

## 7. 环境依赖

主要依赖：

- Python 3
- Ultralytics YOLO
- PyTorch
- OpenCV
- Pillow
- pandas
- numpy
- matplotlib

安装依赖：

    pip install -r requirements.txt

## 8. 结果解释

训练集内部验证集上的 mAP50 较高，说明数据格式转换和训练流程基本正确。

但在独立测试集上 mAP50 较低，说明模型泛化能力不足。该实验体现了普通 YOLO 在工业小目标缺陷检测任务上的局限性。后续若要提升效果，可以考虑：

- 图像切片训练与切片推理；
- 更高分辨率输入；
- 针对小目标的数据增强；
- 更精细的标注检查；
- 使用面向小目标检测的模型结构或特征金字塔改进。
