# 启物博言文物3D点云数据集

![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-blue.svg)
![Dataset: 41 Relics](https://img.shields.io/badge/Dataset-41%20Relics-brightgreen)
![Formats: PLY|LAS|XYZ](https://img.shields.io/badge/Formats-PLY%7CLAS%7CXYZ-orange)

**41件**中国古代文物高质量3D点云数据集，适用于点云质量评测、3D重建、计算机图形学研究。

## 数据集预览

### 样例点云可视化

![金戈尊预览](images/Golden_Ge_Zun_preview.png)

*金戈尊 - 50,000点含法向量可视化*

### 质量梯度对比

![质量对比](images/Golden_Ge_Zun_quality_comparison.png)

*同一文物不同质量等级的点云对比：LQ (1,000点) → MQ (10,000点) → HQ (50,000点)*

### 数据集图册

![数据集图册](images/dataset_gallery.png)

## 仓库结构

```
qi_wu_bo_yan_pointcloud_dataset/
├── images/             # 点云可视化图片
│   ├── Golden_Ge_Zun_preview.png
│   ├── Golden_Ge_Zun_quality_comparison.png
│   ├── dataset_gallery.png
│   └── ...
├── data/               # 点云数据文件
│   ├── 金戈尊_HQ.ply
│   └── ...
├── README.md
├── README_en.md
├── LICENSE
└── metadata_full.csv
```

## 数据集概览

| 属性 | 值 |
|------|-----|
| 文物数量 | 41件 |
| 数据规模 | ~98 MB |
| 格式类型 | PLY、LAS、XYZ |
| 质量梯度 | LQ (1K点) / MQ (10K点) / HQ (50K点) |
| 发布日期 | 2026年4月 |

## 数据格式

每件文物提供以下点云格式：

| 格式 | 后缀 | 点数 | 说明 |
|------|------|------|------|
| PLY (含法向量) | `*_normals.ply` | 50,000 | x/y/z/nx/ny/nz，支持LPIPS法向量敏感评测 |
| PLY 高质量 | `*_HQ.ply` | 50,000 | 完整密度版本 |
| PLY 中质量 | `*_MQ.ply` | 10,000 | 中等密度版本 |
| PLY 低质量 | `*_LQ.ply` | 1,000 | 低密度版本 |
| LAS | `*.las` | 可变 | 测绘行业标准格式，CloudCompare兼容 |
| XYZ | `*.xyz` | 可变 | 纯文本，每行 x y z |

## 文物分类

| 类别 | 数量 | 代表文物 |
|------|------|----------|
| 青铜器 | 24件 | 金戈尊、十五连盏铜灯、中山王厝铁足铜鼎 |
| 瓷器 | 8件 | 白釉瓷灯、隋白釉三系盘口壶 |
| 玉器 | 2件 | 海晏河清碧玉烛台、嵌绿松石金质虎形牌饰 |
| 陶器 | 7件 | 三彩狮子灯、三趾马骨骼 |

## 使用方法

```python
import numpy as np

# 读取含法向量的PLY（需手动解析二进制）
with open('data/银首人俑铜灯_normals.ply', 'rb') as f:
    while b'end_header' not in f.readline():
        pass
    data = np.frombuffer(f.read(), dtype='f4').reshape(-1, 6)
    points = data[:, :3]     # 顶点坐标
    normals = data[:, 3:]    # 法向量

# 读取XYZ文本格式
points = np.loadtxt('data/银首人俑铜灯.xyz', delimiter=' ')

# 读取LAS格式（需要laspy）
import laspy
las = laspy.read('data/银首人俑铜灯.las')
points = np.vstack([las.x, las.y, las.z]).T
```

## 相关项目

- [启物博言智能文物解读与3D重建平台](https://github.com/sl820/qi_wu_bo_yan)
- 启物博言文物点云质量评测报告 — WPC/DTU/LPIPS等评测结果

## 引用本数据集

```bibtex
@dataset{qi_wu_bo_yan_pointcloud,
  title = {启物博言文物3D点云数据集},
  author = {sl820},
  year = {2026},
  url = {https://github.com/sl820/qi_wu_bo_yan_pointcloud_dataset}
}
```

## 许可协议

本数据集采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。

---

[English Version](README_en.md) | [GitHub](https://github.com/sl820/qi_wu_bo_yan_pointcloud_dataset)
