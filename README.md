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

从畅课 Project 3 下发的原始项目附件中取出 `openclip.npz`，
放到仓库根目录，与 `test.py` 同级。演示数据已在 `demo_data/` 中。

## 安装与运行

实测环境为 Apple Silicon Mac、Python 3.15.0、NumPy 2.5.5、Pillow 13.0.0。
在仓库根目录执行：

```bash
python3 -m venv .venv315
source .venv315/bin/activate
python -m pip install -r requirements.txt
python test.py --check
python test.py --text "a panda relaxing"
python test.py --image "demo_data/images/n24_017ea726-ccc3-5ace-840d-11dac408bbea.jpg"
```

教师测试通过了图像与文本特征的 FP32 参考比对、对称 CLIP 损失检查，
以及 5 个文字找图和 5 个图片找文本的精选用例。