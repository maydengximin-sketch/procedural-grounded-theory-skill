# 程序化扎根理论专项助手 · Procedural / Straussian Grounded Theory Skill

**🌐 [English](./README.en.md) | 简体中文**

> 一个面向 **Claude Code / Claude Agent** 的 **程序化扎根理论（Procedural / Straussian Grounded Theory · Strauss & Corbin）专项**方法学技能包。不是泛扎根，也不是经典 Glaser / 建构主义 Charmaz，而是专攻一件事：**如何用一套系统化的编码程序（开放—主轴—选择性）与两大分析工具（编码范式、条件/结果矩阵），从资料中建构出一个结构清晰、关系明确、经得起国际审稿的解释性理论。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
![Lang](https://img.shields.io/badge/lang-中文%20|%20English-blue)
![Type](https://img.shields.io/badge/Claude-Skill-8A2BE2)
![Scope](https://img.shields.io/badge/覆盖-要不要用程序化扎根→范式模型成文-success)
![Refs](https://img.shields.io/badge/文献-60+篇注释书目-orange)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

> 给正在做程序化扎根、却总卡在"开放编码像贴标签""主轴编码是不是就是归类""审稿人说我在硬套编码范式（forcing）""核心范畴凭什么是它""饱和怎么算"上的你。

> 核心立场（贯穿全包）：**编码范式（条件—现象—脉络—中介条件—行动—结果）是帮助你系统看见关系的脚手架，不是必须硬套的公式；关系必须从资料里长出来。**（Strauss & Corbin, 1998；Corbin & Strauss, 2015）

---

## 📑 目录

- [这是什么 / 解决什么痛点](#-这是什么--解决什么痛点)
- [它在扎根家族里的位置](#-它在扎根家族里的位置)
- [内容结构](#-内容结构)
- [十二个环节能帮你做什么](#-十二个环节能帮你做什么)
- [安装与使用](#-安装与使用)
- [八条"破误区"原则](#-八条破误区原则)
- [方法学渊源](#-方法学渊源)
- [免责声明 / 贡献 / 许可](#-免责声明)
- [☕ 赞赏支持](#-赞赏支持)

---

## ✨ 这是什么 / 解决什么痛点

程序化扎根理论（Strauss & Corbin）是社科、管理、护理、教育、传播等领域最常被使用、也最常被"误做"的扎根变体之一。很多论文挂了"三级编码"的名，却在这些地方翻车：

- 明明只想**归纳主题**，却硬套"开放—主轴—选择性编码"，答辩被问"你的核心范畴/理论产出是什么"；
- 开放编码做成**给资料贴标签**（看到"不见朋友"就写"社会隔离"），没做**属性与维度**；
- 主轴编码做成**把开放码分几个大抽屉**，说不清范畴之间到底什么关系；
- 为了规范，把资料**硬塞进编码范式六个格子**——正是 Glaser 批评的 **forcing**，被审稿人一眼识破；
- 理论抽样写成**"我又找了几个人"**，饱和写成**"没有新话题了"**；
- 标题写 Strauss & Corbin，正文却混进 Charmaz 的相对主义共建语言——**流派混用**。

这个 skill 把"一项经得起国际审稿的程序化扎根研究该怎么做"沉淀成 Claude 能直接调用的技能包——**每个环节都带具体判定标准、正反例改写、追问清单和可套用模板，并附 60+ 篇中外经典与前沿文献注释书目（含近年 SSCI 应用依据）。**

## 🆚 它在扎根家族里的位置

本仓库与另外两个扎根 skill 构成"一广两深"的体系：

| | 泛扎根 skill | 建构主义扎根 skill | 本 · 程序化扎根专项 |
| --- | --- | --- | --- |
| 覆盖 | 三流派并列 | 只做 Charmaz | **只做 Strauss & Corbin 程序化**，做到最细 |
| 编码语言 | 兼容各流派 | 初始—聚焦—理论，**不用**主轴 | **开放—主轴—选择性**，**用**编码范式 |
| 认识论 | 三种都讲 | 相对主义·共建 | **后实证→实用主义**·允许适度验证 |
| 独有 | 三流派对照 | 反身性·情境分析·四标准 | **编码范式**·**条件/结果矩阵**·**属性与维度**·**故事线**·**反 forcing** |

> 三者可并用：**用本 skill 把程序化扎根做深，用泛 skill 做广。** 若你倾向 Charmaz（不用主轴编码），请用[建构主义扎根 skill](https://github.com/maydengximin-sketch/constructivist-grounded-theory-skill)；若你想在三流派间选，用[泛扎根 skill](https://github.com/maydengximin-sketch/grounded-theory-skill)。

## 📂 内容结构

```
procedural-grounded-theory/
├── SKILL.md                                          # 技能主入口（Claude 自动读取）
├── references/                                       # 13 份方法学子文档（用时先读）
│   ├── 00-should-you-use-pgt.md                     # 你到底该不该用程序化扎根
│   ├── 01-straussian-stance-and-lineage.md          # 立场与系谱：后实证→实用主义·涌现vs强加·版本演变
│   ├── 02-research-question-sensitivity-literature.md # 研究问题·理论敏感性·文献的合法位置
│   ├── 03-open-coding.md                            # 开放编码：概念化 + 属性与维度
│   ├── 04-axial-coding.md                           # 主轴编码：编码范式建关系（非归类）
│   ├── 05-selective-coding.md                       # 选择性编码：核心范畴6标准·故事线·命题
│   ├── 06-paradigm-and-conditional-matrix.md        # 两大工具 + 反 forcing 自检
│   ├── 07-memo-and-integrative-diagrams.md          # 备忘录三类 + 整合图示
│   ├── 08-theoretical-sampling-saturation.md        # 理论抽样(补维度) + 理论饱和(解释稳定)
│   ├── 09-constant-comparison-verification.md       # 持续比较 + 程序化的"验证"与负个案
│   ├── 10-model-and-writing.md                      # 范式模型·方法章·发现章写作
│   ├── 11-quality-and-viva.md                       # 质量标准·答辩应对·新手十大错误
│   ├── 12-case-library.md                           # 研究骨架案例库 + 近年 SSCI 应用
│   └── bibliography.md                              # ★ 60+ 篇中外经典与前沿注释书目
├── diagrams/
│   └── procedural-gt-flow.md                        # 迭代循环/三级漏斗/编码范式/条件矩阵/流派对照/模型模板(Mermaid 6图)
├── templates/
│   ├── paradigm-model-worksheet.md                  # 编码范式六要素填充工作表
│   ├── three-level-coding-table.md                  # 开放→主轴→选择性三级编码表
│   ├── conditional-matrix-worksheet.md              # 条件/结果矩阵工作表
│   ├── straussian-memo-template.md                  # 程序化备忘录模板
│   └── method-chapter-template.md                   # 程序化扎根方法章模板
├── README.md / README.en.md / LICENSE
```

## 🧭 十二个环节能帮你做什么

| 环节 | 你可以让我做的事 | 文档 |
| --- | --- | --- |
| 0 要不要用 | 判断你是否真需要建构结构化理论、为什么是程序化而非经典/建构主义/主题分析 | `00` |
| 1 立场与系谱 | 把后实证→实用主义、涌现vs强加、版本演变写清并全文自洽 | `01` |
| 2 问题·敏感性·文献 | 界定问题类型、发展理论敏感性、说清文献可作敏感性来源 | `02` |
| 3 开放编码 | 把"贴标签"改成"概念化 + 属性与维度" | `03` |
| 4 主轴编码 | 用编码范式建关系，而非把开放码归类 | `04` |
| 5 选择性编码 | 用6条标准定核心范畴、写故事线、写命题 | `05` |
| 6 两大工具 | 讲透编码范式 + 条件矩阵，并做反 forcing 自检 | `06` |
| 7 备忘录与图示 | 三类 memo + 整合图示让概念升温、把关系画出来 | `07` |
| 8 抽样与饱和 | 补维度不凑人数、看解释稳定不看新话题 | `08` |
| 9 比较与验证 | 四层持续比较 + 程序化的"验证"与负个案 | `09` |
| 10 建模与成文 | 画范式模型、写方法/发现章、把程序讲成可信叙事 | `10` |
| 11 质量与答辩 | 用程序化标准自检、逐条应对"forcing/核心范畴/饱和"质疑 | `11` |
| ★ 案例库/书目 | 五类研究骨架 + 近年 SSCI 应用 + 60+ 注释文献 | `12`/`bibliography` |

## 🚀 安装与使用

作为 Claude Code / Claude Agent 的 skill 使用。把本仓库克隆到你的 skills 目录即可：

**macOS / Linux**
```bash
git clone https://github.com/maydengximin-sketch/procedural-grounded-theory-skill.git \
  ~/.claude/skills/procedural-grounded-theory
```

**Windows（PowerShell）**
```powershell
git clone https://github.com/maydengximin-sketch/procedural-grounded-theory-skill.git "$env:USERPROFILE\.claude\skills\procedural-grounded-theory"
```

装好后，直接对 Claude 说你的需求即可触发，例如：

- "我想用扎根，但纠结经典/程序化/建构主义，帮我判断"
- "帮我把这几条开放编码从'贴标签'改成'概念化 + 属性维度'"
- "主轴编码是不是就是归类？编码范式怎么用才不算硬套"
- "审稿人说我在 forcing，怎么回应"
- "核心范畴怎么定 / 故事线怎么写 / 怎么写成命题"
- "条件矩阵是什么，怎么把宏观情境写进理论"
- "帮我写程序化扎根的方法章 / 访谈几个人算饱和"

> Claude 会按需读取对应 `references/` 文档，用里面的判定标准与模板来回答，而不是泛泛而谈。

## 🎯 八条"破误区"原则

1. **先判断要不要用程序化扎根**——只想归纳主题就用主题分析，别硬套三级编码。
2. **立场要落地并全文自洽**——声明程序化，就别又全用建构主义四标准或经典"只涌现不验证"。
3. **编码范式是工具不是律法**——用来提问、看见关系；硬填六格 = forcing。
4. **开放编码的灵魂是概念化 + 属性与维度**——不是换个词贴标签。
5. **主轴编码是建关系不是归类**——说清谁在什么条件下引发什么、导向什么结果。
6. **核心范畴要过6条标准**——别把词频冠军当核心范畴。
7. **理论抽样补维度、饱和看解释稳定**——都不是拍数字。
8. **memo + 持续比较 + 图示**——这是程序化区别于"机械填表"的地方。

## 📚 方法学渊源

完整 60+ 篇见 [`references/bibliography.md`](./references/bibliography.md)。核心：

- Strauss, A., & Corbin, J. (1990/1998). *Basics of Qualitative Research* (1st/2nd ed.). Sage.
- Corbin, J., & Strauss, A. (2008/2015). *Basics of Qualitative Research* (3rd/4th ed.). Sage.
- Glaser, B. (1992). *Basics of Grounded Theory Analysis: Emergence vs. Forcing.* Sociology Press.
- Glaser, B., & Strauss, A. (1967). *The Discovery of Grounded Theory.* Aldine.
- Kelle, U. (2005). "Emergence" vs. "forcing" of empirical data? *FQS, 6*(2).
- Kendall, J. (1999). Axial coding and the grounded theory controversy. *WJNR, 21*(6).
- Vollstedt, M., & Rezat, S. (2019). An introduction to grounded theory with a special focus on axial coding and the coding paradigm. Springer.
- Scott, K. W., & Howell, D. (2008). Conditional relationship guide and reflective coding matrix. *IJQM, 7*(2).
- Suddaby, R. (2006). What grounded theory is not. *AMJ, 49*(4).
- 陈向明 (2000).《质的研究方法与社会科学研究》. 教育科学出版社.
- 费小冬 (2008). 扎根理论研究方法论.《公共行政评论》.
- 贾旭东、衡量 (2016). 扎根理论的"丛林"、过往与进路.《科研管理》.

## ⚠️ 免责声明

本 skill 是**方法学辅助工具**，不替代你的学术判断、导师指导与目标期刊的具体规范。所有编码、范畴、核心范畴、理论都必须**从你自己的资料中生成**——本仓库的案例骨架仅为体例示范，切勿套用现成结论。书目页码/版次请以原文为准；近年 SSCI 应用条目请以数据库原文核对，并优先替换成你自己领域的近作。请遵守研究伦理与数据合规（`.gitignore` 已默认忽略常见数据文件，避免误传真实访谈数据）。

## 🤝 贡献

欢迎 Issue / PR：补充程序化细节、修订判定标准、增补文献与案例、改进翻译、报告错别字。学术圈一起把它打磨得更好。

## 📄 许可

[MIT](./LICENSE) — 自由使用、修改、分发，保留版权声明即可。

---

## ☕ 赞赏支持

如果这个项目帮你把程序化扎根"绕过的坑"变少了，欢迎请主包喝杯咖啡 ☕
**创作不易，你的一杯咖啡是我继续更新的动力～**（完全自愿，点个 ⭐ Star 就更开心啦）

| 支付宝 | 微信支付 |
| :---: | :---: |
| <img src="assets/alipay.jpg" width="240" alt="支付宝收款码"> | <img src="assets/wechat.jpg" width="240" alt="微信收款码"> |
| 秘境瑰宝 Mystery Realm | May |

> 也欢迎 Star ⭐ / Fork 🍴 / 分享给同样在做程序化扎根的同学，这对开源项目同样是莫大的支持 🙏
