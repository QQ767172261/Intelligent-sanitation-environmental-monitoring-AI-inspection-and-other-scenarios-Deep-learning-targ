智慧环卫、环保监测、AI巡检等场景 深度学习目标检测算法YOLOV11如何训练无人机垃圾检测数据集 无人机道路垃圾识别中的塑料瓶 习惯 塑料等
@[toc]

无人机视角详细垃圾类别检测数据集yolo和voc两种标注方式
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f8299edf66e14420a222a3a4a13bf6c0.png)

标签数：6240
框数: 9770

含64个类别以及框数：
Spread tub (9), Tissues (42), Plastic film (451), Clear plastic bottle (1711), Plastic bottle cap (209), Other plastic (259), Cigarette (667), Unlabeled litter (516), Other plastic bottle (281), Styrofoam piece (112), Corrugated carton (65), Normal paper (82), Paper cup (67), Disposable plastic cup (104), Other plastic container (50), Squeezable tube (7), Drink can (229), Plastic utensils (37), Green glass (308), Rope - strings (29), Plastic straw (1284), Wrapping paper (12), Single-use carrier bag (61), Meal carton (30), Metal bottle cap (80), Disposable food container (38), Other carton (93), Clear glass (474), Magazine paper (12), Pop tab (99), Other plastic cup (6), json (62), Crisp packet (39), Garbage bag (31), Food Can (34), Glass cup (12), Plastic lid (77), Broken glass (143), Paper straw (4), Paper bag (27), Six pack rings (5), Pizza box (3), Brown glass (162), Drink carton (45), Scrap metal (20), Foam food container (15), Plastic glooves (4), Foam cup (13), Food waste (8), Shoe (7), Other plastic wrapper (2), Aluminium blister pack (6), Egg carton (11), Aerosol (10), Battery (2), Toilet tube (5), Polypropylene bag (3), Tupperware (4), Metal lid (10), Carded blister pack (1), Glass jar (107), Dark sort glass (457), Colored plastic jug (839), Clear plastic jug (178)



### **无人机视角垃圾检测数据集总览**

| **项目** | **详情** |
| :--- | :--- |
| **数据集格式** | YOLO (.txt), VOC (.xml) — 两种标注格式均提供 |
| **总标签数（图像数）** | 6,240 张 |
| **总边界框数（目标实例数）** | 9,770 个 |
| **类别总数** | 64 类 |
| **视角特点** | 无人机航拍视角（Top-down / Oblique aerial view） |
| **应用场景** | 城市环卫管理、环境监测、智能垃圾分类、无人巡检系统 |

---

### **按类别统计的详细标注信息**

| **类别名称（英文）** | **中文名称** | **边界框数量** | **占比（约）** |
| :--- | :--- | :--- | :--- |
| Clear plastic bottle | 透明塑料瓶 | 1,711 | 17.51% |
| Colored plastic jug | 彩色塑料壶 | 839 | 8.59% |
| Plastic straw | 塑料吸管 | 1,284 | 13.14% |
| Cigarette | 烟头 | 667 | 6.83% |
| Unlabeled litter | 未标记垃圾 | 516 | 5.28% |
| Dark sort glass | 深色碎玻璃 | 457 | 4.68% |
| Plastic film | 塑料薄膜 | 451 | 4.61% |
| Clear glass | 透明玻璃 | 474 | 4.85% |
| Green glass | 绿色玻璃 | 308 | 3.15% |
| Brown glass | 棕色玻璃 | 162 | 1.66% |
| Drink can | 饮料罐 | 229 | 2.34% |
| Food Can | 食品罐头 | 34 | 0.35% |
| Metal bottle cap | 金属瓶盖 | 80 | 0.82% |
| Plastic bottle cap | 塑料瓶盖 | 209 | 2.14% |
| Plastic lid | 塑料盖子 | 77 | 0.79% |
| Metal lid | 金属盖子 | 10 | 0.10% |
| Other plastic | 其他塑料 | 259 | 2.65% |
| Other plastic bottle | 其他塑料瓶 | 281 | 2.87% |
| Other plastic container | 其他塑料容器 | 50 | 0.51% |
| Other plastic cup | 其他塑料杯 | 6 | <0.1% |
| Other plastic wrapper | 其他塑料包装 | 2 | <0.1% |
| Disposable plastic cup | 一次性塑料杯 | 104 | 1.06% |
| Foam cup | 泡沫杯 | 13 | <0.1% |
| Disposable food container | 一次性食品盒 | 38 | 0.39% |
| Foam food container | 泡沫食品盒 | 15 | 0.15% |
| Meal carton | 餐盒 | 30 | 0.31% |
| Squeezable tube | 挤压管 | 7 | <0.1% |
| Tupperware | 保鲜盒 | 4 | <0.1% |
| Corrugated carton | 瓦楞纸箱 | 65 | 0.67% |
| Other carton | 其他纸箱 | 93 | 0.95% |
| Drink carton | 饮料纸盒 | 45 | 0.46% |
| Egg carton | 蛋托 | 11 | 0.11% |
| Wrapping paper | 包装纸 | 12 | 0.12% |
| Magazine paper | 杂志纸 | 12 | 0.12% |
| Normal paper | 普通纸张 | 82 | 0.84% |
| Paper cup | 纸杯 | 67 | 0.69% |
| Paper straw | 纸吸管 | 4 | <0.1% |
| Paper bag | 纸袋 | 27 | 0.28% |
| Single-use carrier bag | 一次性购物袋 | 61 | 0.62% |
| Polypropylene bag | 聚丙烯袋 | 3 | <0.1% |
| Garbage bag | 垃圾袋 | 31 | 0.32% |
| Rope - strings | 绳子/线状物 | 29 | 0.30% |
| Six pack rings | 六连环 | 5 | <0.1% |
| Aerosol | 喷雾罐 | 10 | 0.10% |
| Battery | 电池 | 2 | <0.1% |
| Scrap metal | 废金属 | 20 | 0.21% |
| Shoe | 鞋子 | 7 | <0.1% |
| Plastic utensils | 塑料餐具 | 37 | 0.38% |
| Plastic gloves | 塑料手套 | 4 | <0.1% |
| Styrofoam piece | 泡沫碎片 | 112 | 1.15% |
| Crisp packet | 薯片袋 | 39 | 0.40% |
| Pizza box | 披萨盒 | 3 | <0.1% |
| Toilet tube | 卫生纸筒 | 5 | <0.1% |
| Aluminium blister pack | 铝塑泡罩 | 6 | <0.1% |
| Carded blister pack | 带卡泡罩 | 1 | <0.1% |
| json | JSON文件（疑似标注错误或异常项） | 62 | 0.63% |
| Spread tub | 广口容器（如酸奶杯） | 9 | <0.1% |
| Tissues | 纸巾 | 42 | 0.43% |
| Food waste | 食物残渣 | 8 | <0.1% |
| Broken glass | 破碎玻璃 | 143 | 1.46% |
| Glass cup | 玻璃杯 | 12 | 0.12% |
| Glass jar | 玻璃罐 | 107 | 1.10% |
| Pop tab | 易拉罐拉环 | 99 | 1.01% |
| **总计** | — | **9,770** | **~100%** |

---

### **关键说明与观察**

1. **主导类别**：
   - `Clear plastic bottle`（透明塑料瓶）是数量最多的类别，占总数的 **17.5%**。
   - `Plastic straw`（塑料吸管）和 `Colored plastic jug`（彩色塑料壶）也属于高频目标。



4. **应用价值**：
   - 适用于开发 **无人机自动巡检系统**，用于城市街道、公园、海滩等场景的垃圾识别与分类统计。
   - 支持垃圾分类政策评估、环卫路线优化、环保教育数据支持等。

5. **模型训练建议**：
   - 推荐使用 **YOLOv8 / YOLOv10** 等轻量级模型，适配无人机边缘计算设备。
   - 利用 VOC 和 YOLO 双格式，可兼容多种训练框架（如 Ultralytics, MMDetection, Detectron2）。

---

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/83ecde5bec5f4a7788cff0596f5994d8.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/cbee1aafd10f44f683db8788bcdecf54.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/41b2b4f8c5b64ff297beb561cb273c21.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/87a09ed79f5e43b19e866517b4c35e17.png)
感谢您提供的详细信息！这是一个高质量、高复杂度的 **无人机视角垃圾检测数据集（64类）**，适用于智慧环卫、环保监测、AI巡检等场景。

以下是针对该数据集的完整训练与推理方案，包含：

- 数据集结构说明  
- `data.yaml` 配置文件（支持 64 类）  
- **YOLOv8 完整训练代码（支持 YOLO/VOC 格式）**  
- **验证、推理、模型导出代码**  
- 多类别优化建议  

---

## 🗑️ 垃圾检测数据集概览

| 项目 | 说明 |
| :--- | :--- |
| **任务类型** | 多类别目标检测（细粒度垃圾分类） |
| **图像总数** | 6,240 张（无人机俯视视角） |
| **标注框总数** | 9,770 个（平均每图约 1.5 个对象） |
| **标注格式** | 提供 **YOLO `.txt`** 和 **Pascal VOC `.xml`** |
| **类别数量** | **64 类**（涵盖塑料、玻璃、金属、纸张、有机物等） |
| **应用场景** | 智慧城市、环保监管、无人机巡检、垃圾分类 AI |

---

## 📂 推荐目录结构

```bash
litter_dataset/
│
├── images/
│   ├── train/          # 训练图像
│   ├── val/            # 验证图像
│   └── test/           # 测试图像
│
├── labels/
│   ├── train/          # YOLO .txt 文件
│   ├── val/
│   └── test/
│
├── annotations/        # VOC XML 文件（可选）
│
├── data.yaml           # 配置文件
└── README.md
```

> ✅ 若已有划分，请确保 `train.txt`, `val.txt` 等路径正确。

---

## 🔄 VOC → YOLO 转换脚本（如需）

```python
# voc_to_yolo_litter.py
import os
import xml.etree.ElementTree as ET
from pathlib import Path

class_names = [
    'Spread tub', 'Tissues', 'Plastic film', 'Clear plastic bottle',
    'Plastic bottle cap', 'Other plastic', 'Cigarette', 'Unlabeled litter',
    'Other plastic bottle', 'Styrofoam piece', 'Corrugated carton', 'Normal paper',
    'Paper cup', 'Disposable plastic cup', 'Other plastic container', 'Squeezable tube',
    'Drink can', 'Plastic utensils', 'Green glass', 'Rope - strings',
    'Plastic straw', 'Wrapping paper', 'Single-use carrier bag', 'Meal carton',
    'Metal bottle cap', 'Disposable food container', 'Other carton', 'Clear glass',
    'Magazine paper', 'Pop tab', 'Other plastic cup', 'json',
    'Crisp packet', 'Garbage bag', 'Food Can', 'Glass cup',
    'Plastic lid', 'Broken glass', 'Paper straw', 'Paper bag',
    'Six pack rings', 'Pizza box', 'Brown glass', 'Drink carton',
    'Scrap metal', 'Foam food container', 'Plastic glooves', 'Foam cup',
    'Food waste', 'Shoe', 'Other plastic wrapper', 'Aluminium blister pack',
    'Egg carton', 'Aerosol', 'Battery', 'Toilet tube',
    'Polypropylene bag', 'Tupperware', 'Metal lid', 'Carded blister pack',
    'Glass jar', 'Dark sort glass', 'Colored plastic jug', 'Clear plastic jug'
]

class_to_id = {name: i for i, name in enumerate(class_names)}

voc_dir = "litter_dataset/annotations"
yolo_label_dir = "litter_dataset/labels/train"
img_width = 640
img_height = 640

os.makedirs(yolo_label_dir, exist_ok=True)

def convert_xml_to_yolo(xml_file):
    tree = ET.parse(xml_file)
    root = tree.getroot()
    yolo_lines = []

    for obj in root.findall('object'):
        cls_name = obj.find('name').text.strip()
        if cls_name not in class_to_id:
            print(f"⚠️ 忽略未知类别: {cls_name}")
            continue

        cls_id = class_to_id[cls_name]
        bbox = obj.find('bndbox')
        xmin = float(bbox.find('xmin').text)
        ymin = float(bbox.find('ymin').text)
        xmax = float(bbox.find('xmax').text)
        ymax = float(bbox.find('ymax').text)

        x_center = ((xmin + xmax) / 2) / img_width
        y_center = ((ymin + ymax) / 2) / img_height
        w = (xmax - xmin) / img_width
        h = (ymax - ymin) / img_height

        yolo_lines.append(f"{cls_id} {x_center:.6f} {y_center:.6f} {w:.6f} {h:.6f}")

    txt_file = Path(yolo_label_dir) / (Path(xml_file).stem + ".txt")
    with open(txt_file, "w") as f:
        f.write("\n".join(yolo_lines))

for xml_file in Path(voc_dir).glob("*.xml"):
    convert_xml_to_yolo(xml_file)

print("✅ VOC → YOLO 转换完成！")
```

---

## 📄 `data.yaml` 配置文件（64类）

```yaml
# data.yaml
train: ./litter_dataset/images/train
val: ./litter_dataset/images/val
test: ./litter_dataset/images/test

nc: 64

names: 
  - Spread tub
  - Tissues
  - Plastic film
  - Clear plastic bottle
  - Plastic bottle cap
  - Other plastic
  - Cigarette
  - Unlabeled litter
  - Other plastic bottle
  - Styrofoam piece
  - Corrugated carton
  - Normal paper
  - Paper cup
  - Disposable plastic cup
  - Other plastic container
  - Squeezable tube
  - Drink can
  - Plastic utensils
  - Green glass
  - Rope - strings
  - Plastic straw
  - Wrapping paper
  - Single-use carrier bag
  - Meal carton
  - Metal bottle cap
  - Disposable food container
  - Other carton
  - Clear glass
  - Magazine paper
  - Pop tab
  - Other plastic cup
  - json
  - Crisp packet
  - Garbage bag
  - Food Can
  - Glass cup
  - Plastic lid
  - Broken glass
  - Paper straw
  - Paper bag
  - Six pack rings
  - Pizza box
  - Brown glass
  - Drink carton
  - Scrap metal
  - Foam food container
  - Plastic glooves
  - Foam cup
  - Food waste
  - Shoe
  - Other plastic wrapper
  - Aluminium blister pack
  - Egg carton
  - Aerosol
  - Battery
  - Toilet tube
  - Polypropylene bag
  - Tupperware
  - Metal lid
  - Carded blister pack
  - Glass jar
  - Dark sort glass
  - Colored plastic jug
  - Clear plastic jug
```

---

## 🚀 YOLOv8 训练代码（64类垃圾检测）

```python
# train_litter.py
from ultralytics import YOLO
import torch
import os

# ==================== 配置参数 ====================
MODEL_TYPE = 'yolov8m.pt'           # 推荐：yolov8m（精度高），yolov8s（轻量）
DATA_CONFIG = 'litter_dataset/data.yaml'
EPOCHS = 150                         # 64类需更多轮次收敛
BATCH_SIZE = 32                      # 根据 GPU 显存调整
IMG_SIZE = 640                       # 输入尺寸
PROJECT_NAME = 'litter_detection_64class'
EXPERIMENT_NAME = 'yolov8m_640_litter'

os.makedirs(f"runs/train/{EXPERIMENT_NAME}", exist_ok=True)

# ==================== 设备检查 ====================
DEVICE = '0' if torch.cuda.is_available() else 'cpu'
print(f"✅ 使用设备: {DEVICE}")

# ==================== 加载模型 ====================
model = YOLO(MODEL_TYPE)

# ==================== 开始训练 ====================
results = model.train(
    data=DATA_CONFIG,
    epochs=EPOCHS,
    batch=BATCH_SIZE,
    imgsz=IMG_SIZE,
    project=PROJECT_NAME,
    name=EXPERIMENT_NAME,
    save=True,
    save_period=10,
    device=DEVICE,
    workers=4,
    optimizer='AdamW',
    lr0=1e-3,
    lrf=1e-2,
    momentum=0.937,
    weight_decay=1e-4,
    warmup_epochs=3.0,
    box=7.5,
    cls=0.5,
    dfl=1.5,
    close_mosaic=10,
    augment=True,
    hsv_h=0.015,
    hsv_s=0.7,
    hsv_v=0.4,
    degrees=15.0,
    translate=0.3,
    scale=0.7,
    shear=2.0,
    flipud=0.5,
    fliplr=0.5,
    mosaic=1.0,
    mixup=0.1,
    copy_paste=0.1,
    patience=30,            # 早停
)
```

---

## 🔍 模型验证与评估

```python
# validate.py
from ultralytics import YOLO

model = YOLO(f'runs/train/{EXPERIMENT_NAME}/weights/best.pt')
metrics = model.val(
    data=DATA_CONFIG,
    split='val',
    imgsz=IMG_SIZE,
    conf=0.001,
    iou=0.5,
    device=DEVICE,
    save_json=True,
)

print(f"📊 mAP@0.5: {metrics.box.map:.4f}")
print(f"📊 mAP@0.5:0.95: {metrics.box.map50:.4f}")
print(f"📊 Precision: {metrics.box.p:.4f}")
print(f"📊 Recall: {metrics.box.r:.4f}")

# 输出各类别 AP（可保存为 CSV）
for i, name in enumerate(metrics.names):
    print(f"  ├─ {name}: AP@0.5 = {metrics.box.ap[i]:.4f}")
```

---

## 🔦 推理代码（支持图片/视频）

```python
# predict.py
from ultralytics import YOLO

model = YOLO(f'runs/train/{EXPERIMENT_NAME}/weights/best.pt')

source = 'litter_dataset/images/test'  # 或 'drone_video.mp4'

results = model.predict(
    source=source,
    imgsz=IMG_SIZE,
    conf=0.3,
    iou=0.5,
    device=DEVICE,
    show=True,
    save=True,
    project='runs/predict/litter_result',
    name='result',
    line_width=2,
    verbose=True,
    max_det=300,
)

for r in results:
    boxes = r.boxes
    print(f"📷 图像: {r.path}, 检测到 {len(boxes)} 个垃圾")
```

---

## 🎯 优化建议（64类高难度任务）

| 技巧 | 说明 |
|------|------|
| **使用 YOLOv8l** | 更大模型提升小类（如电池、吸管）检出率 |
| **高分辨率训练（1024）** | 提升小物体识别能力 |
| **类别加权损失** | 对样本少的类别（如电池）增加权重 |
| **TTA 推理** | 多尺度+翻转提升召回 |
| **聚类分析** | 对相似类别（如不同塑料瓶）做特征可视化 |

---

## 📦 模型导出（ONNX / TensorRT）

```python
# export_model.py
from ultralytics import YOLO

model = YOLO('runs/train/yolov8m_640_litter/weights/best.pt')

# 导出为 ONNX
model.export(format='onnx', opset=12)

# 导出为 TensorRT（用于 Jetson）
model.export(format='torchscript')
```

---


