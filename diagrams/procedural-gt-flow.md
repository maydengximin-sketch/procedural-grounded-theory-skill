# 程序化扎根理论 · 流程与结构图（Mermaid）

> 说明：以下 Mermaid 图在 GitHub / 支持 Mermaid 的编辑器中可直接渲染，可截图用于论文、汇报或科普。**替换成你自己的范畴**再使用；图上每条关系都应有资料支撑（见 `references/04`/`06`）。

---

## 1. 程序化扎根迭代操作循环

```mermaid
flowchart TD
    A[研究问题 + 理论敏感性<br/>文献作敏感性来源] --> B[目的抽样:选信息丰富的起点]
    B --> C[资料收集:访谈/观察/文件]
    C --> D[开放编码<br/>概念化 + 属性与维度]
    D --> E[主轴编码<br/>编码范式:建立关系]
    E --> F[选择性编码<br/>核心范畴 + 故事线]
    D -.持续比较.-> D
    E -.持续比较.-> D
    F -.持续比较/负个案.-> E
    F --> G{理论饱和?<br/>属性维度关系是否稳定}
    G -- 否:发现缺口 --> H[理论抽样:补范式维度上的边界]
    H --> C
    G -- 是 --> I[条件/结果矩阵<br/>整合跨层情境]
    I --> J[范式模型 + 命题<br/>方法章/发现章成文]
    D -.随时.-> M[备忘录 memo + 整合图示]
    E -.随时.-> M
    F -.随时.-> M
    M -.排序 sorting.-> F
```

---

## 2. 三级编码抽象漏斗

```mermaid
flowchart TD
    R[原始资料:访谈/观察/文件片段] --> L[贴标签:初级码]
    L --> C1[概念 concept<br/>可跨事例复用]
    C1 --> C2[范畴 category<br/>+ 属性 properties + 维度 dimensions]
    C2 --> AX[主范畴:按编码范式重连]
    AX --> CORE[核心范畴 core category<br/>统摄全局的解释主线]
    style R fill:#eef
    style L fill:#e7f0ff
    style C1 fill:#dbe8ff
    style C2 fill:#cfe0ff
    style AX fill:#bcd4ff
    style CORE fill:#a7c7ff
```

---

## 3. 编码范式六要素（主轴编码脚手架）

```mermaid
flowchart LR
    CC[因果条件<br/>causal conditions] --> PH[现象<br/>phenomenon]
    CTX[脉络/情境<br/>context] --> PH
    IC[中介条件<br/>intervening conditions] --> AS
    PH --> AS[行动/互动策略<br/>action-interaction]
    AS --> CO[结果<br/>consequences]
    CO -.回路:结果可成为新条件.-> CC
    style PH fill:#a7c7ff
    style AS fill:#ffe1a8
    style CO fill:#c8f0c8
```

> ⚠️ 范式是**启发式提问工具**，不是填空题：该空就空，关系必须从资料长出来（见 `references/06` 反 forcing）。

---

## 4. 条件/结果矩阵（微观—宏观嵌套）

```mermaid
flowchart TD
    subgraph G6[全球/国际]
    subgraph G5[国家/社会]
    subgraph G4[组织/社区]
    subgraph G3[群体/家庭]
    subgraph G2[互动]
    subgraph G1[个体:核心行动]
    X((核心现象<br/>/行动))
    end
    end
    end
    end
    end
    end
    G6 -. 条件向内影响 .-> X
    X -. 结果向外扩散 .-> G6
```

> 用"追踪 tracing"把中心行动与各层条件、后果连起来；只画资料支撑、与核心过程相关的层次（见 `references/06`）。

---

## 5. 三流派对照（定位程序化）

```mermaid
flowchart TB
    ROOT[Glaser & Strauss 1967<br/>持续比较·理论抽样·饱和] --> GL[经典 Glaser<br/>涌现 emergence·拒绝验证与预设]
    ROOT --> ST[**程序化 Strauss & Corbin**<br/>开放-主轴-选择性 + 编码范式<br/>后实证→实用主义·允许敏感性与验证]
    ROOT --> CH[建构主义 Charmaz<br/>初始-聚焦-理论编码·不用主轴<br/>相对主义·反身性]
    style ST fill:#a7c7ff
```

---

## 6. 范式模型模板（选择性编码整合 · 替换成你的范畴）

```mermaid
flowchart TD
    CAUSE[因果条件<br/>〔你的条件〕] --> PHEN[核心现象<br/>〔你的现象〕]
    CONTEXT[脉络<br/>〔属性·维度〕] --> PHEN
    PHEN --> STRAT[行动/互动策略<br/>〔你的策略,随维度变化〕]
    INTERV[中介条件<br/>〔更宽条件〕] --> STRAT
    STRAT --> CONSEQ[结果<br/>〔预期/非预期〕]
    CONSEQ -.回路.-> CAUSE
    CORE([核心范畴<br/>〔统摄主线〕]) -.统摄.-> PHEN
    CORE -.统摄.-> STRAT
    CORE -.统摄.-> CONSEQ
    style CORE fill:#ffd0d0
    style PHEN fill:#a7c7ff
    style STRAT fill:#ffe1a8
    style CONSEQ fill:#c8f0c8
```

---

> 提示：Mermaid 节点文字里避免使用会破坏语法的字符（如未转义的括号成对问题）。如渲染失败，把中文括号 `（）` 或英文 `()` 内容简化即可。
