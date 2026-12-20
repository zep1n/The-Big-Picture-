# The Big Picture · 大局观

A prompt / agent-skill that does a four-layer global read on anything — a project, a pile of data, a codebase, a decision, a belief.

[GitHub](https://github.com/zep1n/The-Big-Picture-) · [MITNC-1.0](LICENSE)

一句话:把散信息压成**四层透视**。

```
┌─────────────────────────────────────────────┐
│  第一层  框架搭建   系统梳理,ASCII 图搭全貌        │
│  第二层  升维       上位者视角,拔一个维度,稍发散     │
│  第三层  看势       大势怎么动,做和不做的区别        │
│  第四层  α轴        跳出噪声,问题本身有没有漏洞      │
└─────────────────────────────────────────────┘
```

## 它解决什么

- 看不清全局 → 给你一张框架图
- 在同水平里打转 → 拉高一个维度
- 不知道做和不做差在哪 → 放进行业/社会大势里判断
- 讨论半天,问题本身可能是错的 → α轴专门查这个

## 四层

| 层 | 名字 | 动作 |
|---|---|---|
| 一 | 框架搭建 | 系统梳理以上所有内容,用 ASCII 图搭出全貌框架 |
| 二 | 升维 | 换成向上一个维度的上位者视角,不宏观,但稍微发散,看这件事在更高一层的人眼里是什么 |
| 三 | 看势 | 看大势怎么动,做和不做的区别在哪;放进行业、社会或其他更宏观的维度综合判断,需要联网搜索最新情况并给出有判断力的极度专业的判断,注意不被噪声淹没 |
| 四 | α轴 | 跳出前面这些噪声,重新审视:这个问题本身存在漏洞吗,以上内容中最容易出纰漏的地方在哪 |

## 怎么用

**作为 Agent Skill(Cursor / Claude / 自定义 agent):**

把 `the-big-picture/SKILL.md` 放进你的 skills 目录:

```bash
# Cursor
~/.cursor/skills/the-big-picture/SKILL.md

# Claude Code
~/.claude/skills/the-big-picture/SKILL.md

# 任意 agent 的 skills 目录
.trae/skills/the-big-picture/SKILL.md
```

**作为 Prompt:**

直接把 `SKILL.md` 全文复制给任意大模型即可,无需安装。

触发词:大局观 / 整体怎么看 / 看不清全局 / 帮我升维 / 跳出来看看 / 抽丝剥茧 / 这事的格局是什么 / 到底卡在哪

## 目录

```
The-Big-Picture-/
├── SKILL.md          # 核心 skill:四层透视 + 基础提示词
├── README.md         # 中文说明
├── README_EN.md      # English
├── LICENSE
└── .gitignore
```

## 许可

本项目采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE)。第 2 条列明了 Anthropic 等被排除的主体。再分发时请保留版权声明、许可声明和第 2 条的限制。

## 说明

- 第三层「看势」要求联网搜索最新情况——确保你的 agent 有联网能力,否则该层会退化为猜测
- 判断要具体、敢下结论,不写"综合来看""值得深思"这类空话
- 第四层 α轴 要落到具体的漏洞和纰漏,不泛泛而谈
