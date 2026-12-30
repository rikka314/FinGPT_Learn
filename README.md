![FinGPT Learn · 金融文本情绪分析复现](.github/readme/banner.svg)

**一条金融新闻表达的是负面、中性还是正面情绪？** 这个项目复现了 [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) 的金融文本分类流程，并逐条检查模型答错或无法解析的输出。

[复现指南](student_local/README.md) · [实测记录](student_local/results.md) · [错误分析](student_local/error_analysis.md) · [原始预测](student_local/outputs/fpb_benchmark_hf_32_20260522.csv)

## 32 条测试样本的分类结果

使用 HF 后端加载 FinGPT LoRA，在 Financial PhraseBank 的 `sentences_50agree` 子集上固定 `seed=42`，取测试切分的前 32 条。**8 条分类正确，13 条分错，另有 11 条无法解析。** 后两类合计 24 条错误。

| Accuracy | Macro F1 | Weighted F1 |
| ---: | ---: | ---: |
| 0.2500 | 0.2222 | 0.3125 |

[![混淆矩阵。行是真实标签，列是预测标签，最后一列是未解析输出](student_local/outputs/fpb_benchmark_hf_32_20260522_confusion_matrix.svg)](student_local/outputs/fpb_benchmark_hf_32_20260522_confusion_matrix.csv)

三类标签为 `negative`、`neutral` 和 `positive`。图中最后一列 `unparsed` 表示无法解析的预测。可查看[混淆矩阵原表](student_local/outputs/fpb_benchmark_hf_32_20260522_confusion_matrix.csv)，也可以交叉核对[指标 JSON](student_local/outputs/fpb_benchmark_hf_32_20260522_metrics.json) 和 [24 条错误样本](student_local/outputs/fpb_benchmark_hf_32_20260522_errors.csv)。

## 复现范围

本仓库用于个人学习与项目展示，保留了 [student_local](student_local/) 下的复现实验和分析。上游完整代码由 [AI4Finance Foundation](https://github.com/AI4Finance-Foundation/FinGPT) 维护。

- **评估**只覆盖这 32 条样本，结果不能代表完整数据集上的模型性能。
- **训练**单独用 8 条样本验证 QLoRA 训练、保存和重新加载流程。这组测试没有验证微调带来的性能提升。
- **运行环境**需自行准备。模型权重、数据缓存、checkpoint 和本地环境均未上传。

| 想查看的内容 | 入口 |
| --- | --- |
| 环境、数据准备与运行限制 | [本地复现指南](student_local/README.md) |
| HF / LoRA 情绪推理 | [run_sentiment_inference.py](student_local/run_sentiment_inference.py) |
| 评估、混淆矩阵与错误样本 | [run_sentiment_benchmark.py](student_local/run_sentiment_benchmark.py) |
| QLoRA 小样本训练 | [train_sentiment_qlora.py](student_local/train_sentiment_qlora.py) |
| 实验记录与协作约定 | [工作日志](WORKLOG.md) · [项目上下文](AI_CONTEXT.md) |

## 快速开始

```bash
cd student_local
```

进入个人复现层目录。

```bash
cat README.md
```

阅读详细环境、数据准备、推理、benchmark 和训练命令。
