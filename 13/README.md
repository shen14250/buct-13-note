# 一页纸结构化笔记 Skill（lit-one-page-note）

把给定材料（含研究问题、方法、主要结果、局限）整理成**一页纸结构化笔记**：研究问题、方法、三条主要结果、两条局限、一条可延伸方向，每条结论标注来源段落。重点解决四个难点：

- 对得上：笔记按问题、方法、结果、局限、延伸的顺序展开，不套通用摘要模板。
- 留得住：问题、方法及前提条件、三条结果、两条局限、一条延伸方向齐全，数值方向显著性不丢。
- 找得回：每条结论标注来源段落，能回到原文。
- 用得上：字段齐全、可检索、可复用，输出可机器解析的 result.json。

## 目录

- SKILL.md：Skill 本体（规则、工作流、自检、异常处理）。
- templates/one-page-note-schema.json：字段字典与骨架模板。
- README.md：本文档。

## 使用流程

1. 读 /input/case.json（case_id、output_contract、材料路径）与 /input/task.md。
2. 提取研究问题与方法（含关键参数与前提条件）。
3. 提取三条主要结果、两条局限、一条可延伸方向。
4. 每条结论标注来源段落与原文片段，作者自述与推断区分。
5. 写 /app/output/result.json，按自检清单核对。

## 输出约定

result.json 必含 case_id、status、output_contract 全部字段、question、method、results（恰好三条）、limitations（恰好两条）、extension（一条）、sources、uncertainty、change_log。可选 notes.md（人类可读一页纸版）。

## 限制

- 结果与局限数量严格按题面（三条结果、两条局限、一条延伸），不足时标 partial 并说明，不编造凑数。
- 每条结论忠实于原文，直接陈述与推断用 derived 区分。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
