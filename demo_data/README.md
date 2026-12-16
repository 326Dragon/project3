# Retrieval demo data

> 本次提交核验说明：现有十张演示图片、`cases.json`、`reference.npz` 均已取得并用于真实测试。下述恢复流程的前置文件 `demo_data/data.csv` 和相邻教师工程中的 `demo_reference.npz` 未提供，`rebuild.py` 当前不能独立重建。不要删除现有数据后直接运行。根目录 20,000 条记录的 `data.csv` 不能直接替代缺失的十条恢复清单。原始说明另存于 `docs/ORIGINAL_DEMO_README.md`。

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
