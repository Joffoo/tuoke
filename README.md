# Tuoke (脱壳)

[中文](#中文) | [English](#english)

---

## 中文

**Tuoke（脱壳）** 是一个面向 AIGC 检测器的纯文本盲写脱壳工作流（无 TTS）。

通过“ASD-STE100 原子剥壳 + 严格隔离盲写重装”，在不调用任何语音合成的前提下彻底切断原稿的句法结构与自回归概率轨迹，专攻极限压低腾讯朱雀等文本检测器的机器生成置信度。

> 若你的首要目标是“写给人看”的自然语感与阅读流畅度，请使用姊妹技能：[qikou（气口）](https://github.com/Joffoo/qikou)。

### 核心架构

```
[子 Agent 1 · 原子剥壳]：提取 ASD-STE100 纯陈述事实清单
       │
       ▼
[子 Agent 2 · 严格盲写重装（无原文、无音频）]：仅凭事实清单重写成段正文
       │
       ▼
    交付正文
```

1. **原子剥壳 (Agent 1)**：依据 ASD-STE100 简明技术规范提取纯陈述事实清单，彻底剥离原稿修辞、比喻、翻案腔与过渡连接词。
2. **零音频盲写重装 (Agent 2)**：子 Agent 2 在绝对盲写隔离下不接触原文底稿与任何音频，仅凭原子事实清单从零重组散文，消除破折号、提示语冒号与假对立结构。

### 目录结构

```text
tuoke/
├── SKILL.md                          # Skill 完整规范与完成标准
└── references/
    └── prompt-templates.md           # 原子剥壳与盲写重装提示词模板
```

### 安装使用

将本仓库克隆至你的 Agent Skills 目录下即可直接触发使用：

```bash
git clone https://github.com/Joffoo/tuoke.git .agents/skills/tuoke
```

---

## English

**Tuoke** is a zero-TTS, pure-text blind-rewriting Agent Skill engineered to minimize AIGC detector confidence scores (such as Tencent Zhuque).

It splits rewriting across two isolated subagents: the first strips source prose down to an ASD-STE100 atomic fact sheet, and the second reconstructs the text in complete blind isolation with zero access to the original text or audio.

> If you prioritize natural human reading cadence over extreme detector score reduction, use the sister skill: [qikou](https://github.com/Joffoo/qikou).

### Install

```bash
git clone https://github.com/Joffoo/tuoke.git .agents/skills/tuoke
```

---

## License

[MIT](LICENSE)
