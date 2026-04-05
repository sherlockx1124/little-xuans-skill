---
name: prompt-stability-preflight
description: Use when proactively hardening prompt templates before RD or QA batch testing, especially for AI image and creative-generation workflows where the user wants to restructure a raw prompt,补全遗漏的 badcase，生成稳定性测试清单，并尽可能自己先提升 prompt 稳定性而不是等测试打回
---

# Prompt Stability Preflight

## Overview

把一条“不太稳的提示词”改造成一套“更可控的提示词结构”，重点是提测前预检，而不是等 RD 批量跑完再被动修 bug。

## Skill 目标

这个 skill 默认同时服务两个目标：

1. `UE 自用目标`
帮助用户在提测前主动完善 prompt 稳定性，把一段松散提示词整理成结构化 prompt，并提前补出遗漏的 badcase。

2. `研发协作目标`
把 prompt 整理成研发可读、可拆槽位、可版本管理、可接自动化测试的结构，而不是只有一段自然语言大段描述。

只要用户提出的是“我想自己先把 prompt 打磨稳”这类诉求，就优先满足 `UE 自用目标`；如果用户后续还要和 RD 对齐，则额外输出 `研发友好结构`。

默认按下面的顺序工作：

1. 抽取任务目标、输入变量和已知风险。
2. 把原始 prompt 重写成结构化 prompt，而不是简单加长。
3. 主动补全用户没想到的 badcase 和风险分类。
4. 生成稳定性测试清单，区分 `Smoke / Regression / Golden`。
5. 给出优先级明确的 prompt 加固建议。

## 工作原则

- 目标是帮助用户在 RD 跑批前，自己先把 prompt 稳定性尽可能打磨好。
- 把 prompt 稳定性视为系统问题，而不只是“文案写得够不够长”：
  - 用户输入
  - 变量槽位
  - 参考图/参考物料
  - 指令优先级
  - 负向约束
  - 输出可用性
- 优先给出结构性修复，不要只会建议“再多写几个不要”。
- 即使用户只提供一段原始 prompt，也要继续做，必要时带着假设前进。
- 区分 `硬错误` 和 `审美可优化项`，不要混在一起。

## 执行流程

### 1. 任务归一化

从用户请求或现有 prompt 中抽取这些字段：

- 生成类型
- 物料类型
- 核心主体
- 可输入变量
- 参考输入
- 风格目标
- 必须保留的元素
- 明确禁止项
- 已知 badcase

如果缺字段，谨慎补全并标注假设，不要停在“信息不够”。

### 2. 重写为结构化 Prompt

使用 [references/prompt-schema.md](references/prompt-schema.md) 中的模板。

默认优先输出“研发友好结构”，至少拆开这些部分：

- 任务目标
- 输入契约
- 主体定义
- 变量槽位
- 参考规则
- 领域规则
- 风格规则
- 输出可用性要求
- 禁止项
- 冲突优先级
- 输出契约

不要只是把原 prompt 扩写得更长。要改成模型遇到冲突时也能稳定裁决的结构。

### 3. 主动补全 Badcase

使用 [references/stability-checklist.md](references/stability-checklist.md) 中的风险 taxonomy。

重点检查这些风险层：

- 语义污染
- 参考物污染
- 主体身份漂移
- 场景/领域漂移
- 风格漂移
- 版式/可用性漂移
- 品牌或规范风险

对每个补出来的风险，都说明：

- 触发方式
- 常见失败表现
- 现有 prompt 为什么拦不住
- 应该补到 prompt 的哪一层

### 4. 生成稳定性测试清单

默认输出三套集合：

- `Smoke Set`：5-10 条最高风险样本，用于快速试错
- `Regression Set`：15-30 条覆盖主要风险桶的样本
- `Golden Set`：5-10 条优质基线样本，用于防止过度加约束导致效果变差

每条 case 至少包含：

- `case_id`
- `case_type`
- `input_summary`
- `risk_tags`
- `expected_requirements`
- `hard_fail_conditions`
- `optional_notes`

### 5. 给出迭代建议

最后必须补一个简短的迭代计划：

- 当前最该修的 3 个 prompt 缺口
- 先改哪一层
- 哪些项不要一起改
- 下一轮先重跑哪些 smoke cases

## 输出格式

除非用户另有要求，否则按这个结构输出：

### 1. 结构化 Prompt

先给一版适合人读的结构化 prompt，再给一版适合研发接入的 prompt 结构。

### 2. 补充 Badcase

按风险分类列出遗漏的失败模式。

### 3. 稳定性测试清单

拆成 `Smoke / Regression / Golden` 三段。

### 4. Prompt 加固建议

给出有优先级的下一步动作。

## 研发友好结构要求

当输出面向研发时，优先把 prompt 整理成下面这种可拆分结构：

- `system_goal`
- `input_contract`
- `variable_slots`
- `instruction_layers`
- `forbidden_mappings`
- `conflict_priority`
- `output_contract`

如果用户提供的是一整段中文 prompt，也不要原样返回；要主动把它翻译成可以被研发拆到配置、模板或代码字段中的结构。

推荐同时提供两版：

1. `内容版`
给 UE、PM、设计同学快速读懂。

2. `接入版`
给研发拆成模板字段、变量表、规则表或自动化测试输入。

## 质量要求

- 不要停留在“多写几个 negative prompt”这种泛化建议。
- 不要把所有问题都归因到措辞，要优先考虑层级、边界和冲突裁决。
- 不要把稳定性硬错误和主观审美意见混成一类。
- 清单要具体到 UE、PM、RD 都能直接拿去执行。
- 面向研发的结构必须字段清晰、边界明确，避免“这一句到底该放 system 还是 user prompt”这种二义性。

## 常见失败模式

- 人名里带动物含义，结果被模型翻译成角色外观。
- 参考图里有宠物、玩偶、吉祥物或动物图案，结果污染主体设计。
- 赛事或运动语义漂到邻近领域。
- 负向约束写得太重，导致结果保守、僵硬、质量下降。
- prompt 说了“忽略某元素”，但没写清冲突优先级，模型还是照用了。
