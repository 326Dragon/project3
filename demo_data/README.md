# Retrieval demo data

## 直接运行演示

仓库已包含 10 张图片、`cases.json` 和教师提供的 `reference.npz`。
按[主 README](../README.md)放置课程权重后，可直接运行 `python test.py --check` 和双向检索命令。

## 使用完整课程材料恢复演示数据

下面保留课程的原始恢复流程。执行 `rebuild.py` 前需准备 `demo_data/data.csv`（10 条恢复清单）
及项目相邻的 `openclip_teacher/runs/current/demo_reference.npz`。
执行前先确认手上已有这两份教师提供的材料。仓库根目录的 `data.csv` 是源记录表，
恢复脚本读取的是 `demo_data/data.csv`。建议先用 `--root` 指定一个单独的输出目录，
因为脚本会写入 `cases.json` 和 `reference.npz`。教学演示直接使用仓库已提交的数据文件。

### 课程原始恢复流程

Five text-to-image and five image-to-text cases share ten local images and their caption+headline text. The cases are curated fine-tuned-model successes, not a full-dataset accuracy estimate. `test.py` calculates its own NumPy embeddings after the exercises are completed; `reference.npz` is an independent teacher FP32 reference.

`data.csv` preserves the ten source records, original URLs and image hashes. `rebuild.py` restores all generated demo files without running the unfinished student encoder.

From the enclosing student directory:

```powershell
python demo_data/rebuild.py
```

Missing images are downloaded and converted to the original 512-pixel/JPEG format, then checked against the CSV SHA-256. Cases are reconstructed from CSV order. The independent reference is restored from `openclip_teacher/runs/current/demo_reference.npz`.

For an already-restored dataset:

```powershell
python demo_data/rebuild.py --source-root "C:\path\to\datasets"
```

The local source folder must contain raw/images paths from the CSV. Keep data.csv and rebuild.py when deleting generated demo files; these recovery files and the teacher reference restore images, cases.json and reference.npz.
