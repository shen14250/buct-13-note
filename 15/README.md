# 从笔记生成汇报提纲 Skill（note-to-briefing）

把一份阅读笔记转成**十分钟组会汇报提纲**：开场问题、方法图讲法、三条结果、一个争议点、结论，每页配一句口播词。重点解决四个难点：

- 对得上：提纲每个要点都能回到笔记，顺序与笔记论证主线一致。
- 留得住：十分钟结构完整，关键数值、结论、局限不丢。
- 找得回：每个要点标注回到笔记的锚点。
- 用得上：每页配一句可直接口播的话，时长约十分钟。

## 目录

- SKILL.md：Skill 本体（规则、工作流、自检、异常处理）。
- templates/briefing-schema.json：字段字典与骨架模板。
- README.md：本文档。

## 使用流程

1. 读 /input/case.json（case_id、output_contract、笔记路径）与 /input/task.md。
2. 提炼开场问题，设计方法图讲法。
3. 抽取三条结果，确定一个真实争议点，写结论。
4. 每页配一句口播词，排成页面清单。
5. 写 /app/output/result.json，按自检清单核对。

## 输出约定

result.json 必含 case_id、status、output_contract 全部字段、opening、method_slide、results（恰好三条）、controversy、conclusion、slides（每页含 script 与 anchor）、sources、uncertainty、change_log。

## 限制

- 争议点须真实来自笔记（局限、矛盾、未解问题），不凭空制造。
- 每条要点标注锚点，口播词口语化但保留术语与准确度。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
