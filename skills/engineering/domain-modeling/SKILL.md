---
name: domain-modeling
description: 构建并打磨项目的领域模型。当讨论代码库术语、编写或编辑 GLOSSARY.md，或记录或编辑 ADR 时使用。
---

# 领域建模

在设计过程中主动构建并打磨项目的领域模型。这是一门*主动*的修行：质疑术语，构思边界场景，在术语和决策成形的当下就把它们写下来。（仅仅为了词汇而*阅读* `GLOSSARY.md` 并不是本技能：那是任何技能都能做到的一行小习惯。本技能适用于你正在改变模型，而不只是消费它的时候。）

## 文件结构

大多数仓库在 DDD 意义上只有一个[限界上下文](https://martinfowler.com/bliki/BoundedContext.html)：

```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

如果根目录存在 `GLOSSARY-MAP.md`，说明该仓库有多个上下文。该映射文件指向每个上下文的位置：

```
/
├── GLOSSARY-MAP.md
├── docs/
│   └── adr/                          ← system-wide decisions
├── src/
│   ├── ordering/
│   │   ├── GLOSSARY.md
│   │   └── docs/adr/                 ← context-specific decisions
│   └── billing/
│       ├── GLOSSARY.md
│       └── docs/adr/
```

按需创建文件：只有在有内容可写时才创建。如果不存在 `GLOSSARY.md`，就在第一个术语确定时创建它。如果不存在 `docs/adr/`，就在需要第一个 ADR 时创建它。

## 会话期间

### 对照术语表提出质疑

当用户使用的术语与 `GLOSSARY.md` 中已有的语言冲突时，立即指出来。「你的术语表把『取消』定义为 X，但你似乎指的是 Y。到底是哪个？」

### 澄清含糊的措辞

当用户使用含糊或一词多义的术语时，提议一个精确的标准术语。「你说的是『account』：你指的是 Customer 还是 User？它们是不同的东西。」

### 讨论具体场景

在讨论领域关系时，用具体场景对它们做压力测试。构思一些探查边界情况的场景，迫使用户精确界定各概念之间的边界。

### 与代码交叉核对

当用户陈述某件事的运作方式时，核对代码是否一致。如果发现矛盾，就把它摆出来：「你的代码会取消整个 Order，但你刚才说可以部分取消。哪个是对的？」

### 即时更新 GLOSSARY.md

当一个术语确定下来时，就地更新 `GLOSSARY.md`。不要攒着一起做：在它们发生时即时记录。使用 [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md) 中的格式。

`GLOSSARY.md` 应当完全没有实现细节。不要把 `GLOSSARY.md` 当作规格、草稿本或实现决策的仓库。它只是术语表，仅此而已。

### 谨慎提议 ADR

只有在以下三条都成立时，才提议创建 ADR：

1. **难以逆转**：日后改变主意的代价不小
2. **缺乏背景会令人困惑**：未来的读者会疑惑「他们为什么这样做？」
3. **是真实权衡的结果**：确实存在其他备选方案，而你出于特定原因选了其中一个

如果三条中缺少任何一条，就跳过 ADR。使用 [ADR-FORMAT.md](./ADR-FORMAT.md) 中的格式。
