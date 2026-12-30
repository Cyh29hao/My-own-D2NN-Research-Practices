# D²NN Research Practices / 光电计算研究练习

I am a rookie at optoelectronic computing and D2NN. Although it's hard, I'm trying my best.

这是早期 D²NN、ViT 与知识蒸馏实验的过程档案，保留 Notebook、训练日志及当时的说明。建议从已整理的 [Ver11r 可复现版](https://github.com/Cyh29hao/D2NN-ViT-KD-Ver11r-Reproducible) 开始运行；本仓库用于回看实验如何演进。

## 实验索引 / Experiment index

| 阶段 | 内容 | 入口 |
| --- | --- | --- |
| 初期光学网络 | 单层 D²NN 在 CIFAR-10 上的尝试 | [Notebook](D2NN-single-layer-CIFAR10%28FO%29.ipynb) |
| Task 1 | 有／无预训练权重的 ViT 对照训练 | [预训练](task1_ViT_with%26without_Weights/pretrained%28with_weight%29/exp1_vit_pretrained%28withweight%29.ipynb) · [无预训练](task1_ViT_with%26without_Weights/not_pretrained%28without_weight%29/exp1_vit_notpretrained%28withoutweight%29.ipynb) · [当时的备注](task1_ViT_with%26without_Weights/备注.txt) |
| Task 2 | ViT-Base 与 12 层 D²NN 对照，研究复杂视觉任务下的表现差异 | [实验说明](task2_comparison/task2_summary.txt) · [Notebook](task2_comparison/task2_RevisedCode.ipynb) · [结果图](task2_comparison/task2_results_plot.png) |
| Task 3 / v8 | 从 CMOS 读出的非负空间响应构造蒸馏目标 | [设计笔记](task3_kd_version8_design_notes.txt) · [主要实验](task3_kd_version8_64_primary.ipynb) |
| v11 | 辅助分类头与分组特征蒸馏 | [历史 Notebook](kd_ver11_auxhead_fullyrun_67.ipynb) · [发布整理版](https://github.com/Cyh29hao/D2NN-ViT-KD-Ver11r-Reproducible) |

## 如何理解这些结果

早期实验的模型、训练条件和数据处理并不完全统一。Task 1 的原始备注明确记录了 AI 辅助与审查程度；Task 2 有独立的对照设置与结果说明。各版本的准确率应在各自实验条件下理解，不能简单视为同一条排行榜。

- **完整资产历史归档：** [D2NN-ViT-KD-final](https://github.com/Cyh29hao/D2NN-ViT-KD-final)
- **源代码与运行说明的推荐版本：** [D2NN-ViT-KD-Ver11r-Reproducible](https://github.com/Cyh29hao/D2NN-ViT-KD-Ver11r-Reproducible)

The original notebooks and result files are kept for historical comparison; this index does not claim that the early experiments were rerun in December 2026.
