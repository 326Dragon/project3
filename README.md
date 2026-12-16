# Project 3 — NumPy OpenCLIP 图文双向检索

本项目在课程提供的代码框架中，用基础 NumPy 补全 OpenCLIP ViT-B-32
图像与文本 Transformer 的前向推理。支持文字找图片和图片找 caption、headline。

## 代码结构

| 文件或目录 | 用途 |
| --- | --- |
| `image_encoder.py` | 图像分块、Transformer 编码和图像特征输出 |
| `text_encoder.py` | 因果 Transformer 编码和文本特征输出 |
| `clip.py` | 权重加载、余弦相似度和对称 CLIP 损失 |
| `preprocess_image.py`、`preprocess_text.py` | 课程提供的图像与文本预处理 |
| `test.py` | 课程提供的参考校验和双向检索命令 |
| `demo_data/` | 10 对演示图文及教师参考数据 |
| `data.csv` | 课程原始图文记录表 |
| `requirements.txt` | Python 3.15 实验依赖 |

## 获取权重

从畅课的 Project 3 作业下载并解压教师提供的原始项目附件。在解压后的项目根目录找到
`openclip.npz`（本次使用的原始文件位于 `Python_Final_Project/`），复制到本仓库根目录，
与 `test.py` 同级。权重文件随课程附件获取。仓库已包含 10 对演示图文和教师参考特征，
这些文件可直接用于默认演示和校验。详见[演示数据说明](demo_data/README.md)。

在 macOS 上可执行 `shasum -a 256 openclip.npz` 核对权重，预期的 SHA-256 如下。

```text
462e438871d75a33e1d98ad7c02101d1e6b31476214167fc79747f4030a964bd
```

## 安装与运行

实测环境为 Apple Silicon Mac、Python 3.15.0、NumPy 2.5.5、Pillow 13.0.0。
在终端克隆仓库：

```bash
git clone https://github.com/326Dragon/project3.git
cd project3
```

按上节放置课程权重，再在仓库根目录执行以下命令。

```bash
python3.15 -m venv .venv315
source .venv315/bin/activate
python --version
python -m pip install -r requirements.txt
python test.py --check
python test.py --text "a panda relaxing"
python test.py --image "demo_data/images/n24_017ea726-ccc3-5ace-840d-11dac408bbea.jpg"
```

## 实测结果

| 检查 | 结果 |
| --- | --- |
| 图像与文本特征 | 通过教师 FP32 参考比对 |
| 对称 CLIP 损失 | `1.2921942248535493e-05`，通过有限值和非负性检查 |
| 文字找图片 | 5/5 个精选用例通过，熊猫文字查询返回最佳匹配图片路径 |
| 图片找描述 | 5/5 个精选用例通过，熊猫图片查询返回对应 caption 和 headline |

检索用例的候选库为课程提供的 10 对精选图文。默认测试与两条演示命令均使用这套候选库。
`--full-gallery` 另需课程完整图库的 `datasets/sources.csv`、图片文件及相邻教师项目的
`openclip_teacher/runs/current/gallery.npz`，根目录的 `data.csv` 是源记录表。
