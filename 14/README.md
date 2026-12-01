# 多篇对比笔记表 Skill（lit-comparison-table）

把三篇同主题文献要点整理成**同维度对比表**：研究对象、方法、样本量、主要结论、局限，并用一段话总结三者共识与分歧。重点解决四个难点：

- 对得上：三篇统一五列字段、同一口径，并排逐列可比。
- 留得住：每篇五个字段齐全，样本量保留数值与单位，结论保留方向与数值。
- 找得回：每个字段值标注来源文献与段落，跨篇不混淆来源。
- 用得上：对比表可检索、可机器解析，共识与分歧可直接引用。

## 目录

- SKILL.md：Skill 本体（规则、工作流、自检、异常处理）。
- templates/comparison-schema.json：字段字典与骨架模板。
- README.md：本文档。

## 使用流程

1. 读 /input/case.json（case_id、output_contract、三篇要点路径）与 /input/task.md。
2. 统一五列字段口径（研究对象、方法、样本量、主要结论、局限）。
3. 逐篇填写并标注来源。
4. 提取共识与分歧，写一段总结。
5. 写 /app/output/result.json，按自检清单核对。

## 输出约定

result.json 必含 case_id、status、output_contract 全部字段、papers（恰好三篇，每篇五字段加 anchor）、consensus、divergence、summary、sources、uncertainty、change_log。

## 限制

- 三篇文献身份与内容以实际材料为准，字段缺失填 null 或「未报告」，不编造。
- 三篇之间信息矛盾以各自原文为准，分歧记录在 divergence，不强行统一。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
