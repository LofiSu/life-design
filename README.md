<p align="center">
  <img src="assets/banner.png" alt="Life Design · 人生设计 — three five-year Odyssey Plans, one question at a time" width="100%">
</p>

<h1 align="center">Life Design · 人生设计</h1>

<p align="center">
  <b>一次一问的人生设计访谈 · A one-question-at-a-time life design interview</b><br>
  职业转型 · 三个五年奥德赛计划 · 低成本原型验证<br>
  Career transitions · Three five-year Odyssey Plans · Low-cost prototypes
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-81B29A?style=flat-square"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent_Skill-SKILL.md-E07A5F?style=flat-square">
  <img alt="Codex" src="https://img.shields.io/badge/Codex-ready-3D405B?style=flat-square">
  <img alt="Bilingual" src="https://img.shields.io/badge/中文_%7C_English-bilingual-F2CC8F?style=flat-square">
  <img alt="No API key" src="https://img.shields.io/badge/no_API_key-pure_Markdown-5C5B66?style=flat-square">
  <a href="https://github.com/LofiSu/life-design/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/LofiSu/life-design?style=flat-square&color=E07A5F"></a>
</p>

<p align="center">
  <a href="#简体中文">简体中文</a> ·
  <a href="#english">English</a> ·
  <a href="#快速开始--quick-start">快速开始 Quick start</a> ·
  <a href="#方法来源与引用--sources-and-citation">方法来源 Sources</a>
</p>

---

**Life Design** 是一个 MIT 开源的中英双语 Codex Agent Skill。它把人生设计、职业转型和五年规划变成一次一问的访谈，帮助你构思三个奥德赛计划，用低成本实验验证自己想过怎样的生活。

**Life Design** is an MIT-licensed, bilingual Codex Agent Skill for life design, career transitions, and five-year planning. It guides a one-question-at-a-time interview, develops three Odyssey Plans with you, and turns possibilities into low-cost experiments.

## 亮点 · Highlights

| | 中文 | English |
| --- | --- | --- |
| 💬 | **一次只问一个问题**，根据你的回答追问，不填问卷 | **One question per turn**, with follow-ups grounded in your answers |
| 🧭 | **工作观 × 人生观**，找出真正想守住的价值 | **Workview × lifeview** to surface the values you want to protect |
| 🔀 | **三个奥德赛计划**：当前路线、另一条路、不考虑钱与评价的人生 | **Three Odyssey Plans**: your current path, plan B, and the wild card |
| 🧪 | **低成本原型**：一次访谈、一周体验或一件小作品 | **Low-cost prototypes**: a conversation, a week-long trial, or a small artifact |
| 📄 | **个人人生设计蓝图**：中文 8,000–12,000 字 / 英文 4,000–6,000 词 | **Personal blueprint**: 4,000–6,000 words in English, 8,000–12,000 characters in Chinese |
| 🔒 | **纯 Markdown 指令**，无独立服务、无需 API 密钥 | **Pure Markdown**, no separate service or API key |

## 快速开始 · Quick start

```sh
# 当前项目 · this project
git clone https://github.com/LofiSu/life-design.git .agents/skills/life-design

# 或全局安装 · or for all projects
git clone https://github.com/LofiSu/life-design.git ~/.agents/skills/life-design
```

然后在新的 Codex 对话中输入 · Then, in a new Codex chat:

```text
$life-design 我正在考虑转行，想比较三种五年生活。请用中文从第一个问题开始。
$life-design I'm considering a career change and want to explore three five-year lives.
```

## 简体中文

### 什么时候用

- **职业转型**。你在纠结留任、换工作或转行，想先弄清楚自己希望改变的是哪部分日常。
- **人生方向**。你想重新安排工作、健康、娱乐和关系之间的时间与精力。
- **五年规划**。你已有一条路，也想看看另外两种真心愿意过的生活。
- **验证一个想法**。你想用一次访谈或一周小实验，了解一个方向的真实日常和成本。

### 安装与启动

需要支持 Agent Skills 的 Codex 客户端。把整个仓库放到目标项目的 `.agents/skills/life-design/`，保留 `SKILL.md` 和 `references/` 的相对路径。在目标项目目录执行：

```sh
git clone https://github.com/LofiSu/life-design.git .agents/skills/life-design
```

希望跨项目使用时，把安装目录换成 `~/.agents/skills/life-design`。也可以[下载 ZIP](https://github.com/LofiSu/life-design/archive/refs/heads/main.zip)，解压后把目录改名为 `life-design` 再放入对应位置。打开一个新的 Codex 对话，输入：

```text
$life-design 我正在考虑转行，想比较三种五年生活。请用中文从第一个问题开始。
```

如果 Codex 没有识别调用，检查安装目录是否直接包含 `SKILL.md`，然后重新开启对话。[Codex 安装路径参考](https://developers.openai.com/api/reference/cli)

### 访谈怎么走

| 阶段 | 你会一起做什么 |
| --- | --- |
| 盘点现状 | 给健康、工作、娱乐和爱打分，从最近发生的一件事看哪块最需要关注。 |
| 重新定义问题 | 辨认暂时无法直接改变的重力条件、仍需核实的假设，以及自己能影响的部分。 |
| 找指南针 | 对照工作观与人生观，找出具体的价值冲突和值得守住的方向。 |
| 看心流和能量 | 回忆投入到忘记时间的场景，区分擅长、喜欢、回血和耗能。 |
| 构思三个奥德赛计划 | 从当前路线、路线消失后的选择，以及暂时放下金钱和外部评价后的愿望，各构思一套五年生活。 |
| 做一个原型 | 选一次访谈、短体验或小作品，确定观察信号和本周第一步。 |

完整访谈通常需要约 30–60 分钟的交流，可以分几次完成。Skill 每轮问一个问题，并根据你的答案追问。素材充足后，中文版《个人人生设计蓝图》以 8,000–12,000 字为目标，覆盖现状、真问题、指南针、能量地图、三套逐年计划和原型行动。每套计划会评估物力、喜欢程度、自信心及与价值观的一致性。你明确想先试一条路时，蓝图还会给出一个季度验证问题和一个月内可做出的小成果。

### 示例｜想转行，但担心收入波动

假设你对做教育内容感兴趣，每月仍需维持固定收入。访谈可以把「我该不该辞职」改成「我怎样在现有收入约束下，用一周体验教育内容创作的日常？」一个原型是请一位从业者讲讲最近一个普通工作日，再用两小时做一段微课，请一位读者试用。回顾时记录自己最想重复的是讲解、写脚本还是收集反馈，并把后续行动建立在这些观察上。此处是虚构示例。

### 常见问题

- **什么是奥德赛计划？** 它是一套包含工作和私人生活的五年设想。三套方案各自成立，每套都提出可以验证的问题。
- **什么是重力问题？** 它是你在当前情境下无法直接改变的条件。若收入下限暂时固定，可以从每周可用时间、实验预算或协商空间入手。
- **还不知道自己喜欢什么，可以开始吗？** 可以。从一件曾让你投入或回血的小事开始，边试边找线索。
- **如何处理个人信息？** Skill 本身由 Markdown 指令组成，无独立服务或 API 密钥。聊天记录由你使用的客户端及其设置管理。提交 GitHub Issue 时请用虚构或去标识化的例子。

## English

### When to use it

- **Career transition.** You are considering staying, changing jobs, or switching fields and want to understand which parts of daily work you want to change.
- **Life direction.** You want to reconsider how you spend time and energy across work, health, play, and relationships.
- **Five-year planning.** You have one path in mind and want to explore two other lives you would genuinely choose.
- **Testing an idea.** You want a conversation or a week-long experiment that reveals the routines and costs of a possible path.

### Install and start

Use a Codex client that supports Agent Skills. Copy or clone the complete repository into the target project's `.agents/skills/life-design/` directory. Keep `SKILL.md` and `references/` in the same relative locations. From the target project, run:

```sh
git clone https://github.com/LofiSu/life-design.git .agents/skills/life-design
```

For use across projects, use `~/.agents/skills/life-design` as the destination. You can also [download the ZIP](https://github.com/LofiSu/life-design/archive/refs/heads/main.zip), extract it, and rename the extracted folder to `life-design`. Start a new Codex chat and enter:

```text
$life-design I'm considering a career change and want to explore three five-year lives. Start with the first question in English.
```

If Codex cannot find the skill, check that the installation directory contains `SKILL.md` directly, then start a new chat. [Codex installation paths](https://developers.openai.com/api/reference/cli)

### How the interview works

| Stage | What you do together |
| --- | --- |
| Take stock | Rate health, work, play, and love. Use a recent incident to see what needs attention. |
| Reframe the problem | Identify gravity conditions you cannot directly change, assumptions to investigate, and aspects you can influence. |
| Find your compass | Compare your workview and lifeview to surface concrete trade-offs and values you want to protect. |
| Map flow and energy | Recall moments of absorption and separate skill, enjoyment, replenishment, and depletion. |
| Draft three Odyssey Plans | Imagine continuing your current path, choosing if it disappears, and exploring what you would want with money and outside judgment temporarily set aside. |
| Run a prototype | Choose an interview, brief experience, or small artifact. Decide what evidence to look for and take a first step this week. |

The interview typically takes about 30–60 minutes of active conversation and can span several chats or sittings if you bring your previous answers forward. The skill asks one question at a time and follows up on what you say. Once it has enough material, the English Personal Life Design Blueprint targets 4,000–6,000 words and covers your starting point, the reframed problem, compass, energy map, three year-by-year plans, and next experiments. Each plan considers resources, liking, confidence, and coherence with your values. If you clearly favor testing one path, the blueprint also includes a core question for the quarter and a small deliverable for the first month.

### Example | A career change with an income floor

Suppose you're interested in creating educational content and need to maintain a fixed monthly income. The interview might reframe “Should I quit?” as “How could I sample the daily work of creating educational content this week while keeping my current income?” You could ask someone in the field to walk through a recent workday, then spend two hours making a micro-lesson and ask one reader to try it. During your debrief, notice which part you would want to repeat: explaining, writing the script, or getting feedback. This is a fictional example.

### FAQ

- **What is an Odyssey Plan?** It is a five-year version of your life that covers work and personal life. Each of the three plans stands on its own and raises questions you can test.
- **What is a gravity problem?** It is a condition you cannot directly change in your present situation. If your income floor is fixed for now, you can still design around your time, budget, or room to negotiate.
- **Can I start without knowing what I enjoy?** Yes. Start with one experience that absorbed or restored you, then look for more evidence through experiments.
- **Where does my information go?** The skill consists of Markdown instructions and runs no separate service or API integration. Your client and its settings govern chat history. Use fictional or anonymized examples in GitHub issues.

## 文件与维护 · Files and maintenance

| File | 内容 / Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Skill 入口、触发条件和共同访谈规则 / Entry point, triggers, and shared interview rules |
| [references/zh.md](references/zh.md) | 中文访谈与蓝图规范 / Chinese interview and blueprint instructions |
| [references/en.md](references/en.md) | 英文访谈与蓝图规范 / English interview and blueprint instructions |
| [LICENSE](LICENSE) | MIT 许可证 / MIT license |

欢迎通过 [GitHub Issues](https://github.com/LofiSu/life-design/issues) 报告安装问题、翻译错误或访谈偏差。改动流程时，欢迎同步更新两种语言的参考文档。

Use [GitHub Issues](https://github.com/LofiSu/life-design/issues) for installation problems, translation errors, or interview behavior. When changing the workflow, update both language guides together.

## 方法来源与引用 · Sources and citation

本项目独立维护。Bill Burnett 和 Dave Evans 的《斯坦福大学人生设计课》及其课程资料为奥德赛计划、重力问题和工作观／人生观提供了方法来源。心流观察和能量话题也受到 Mihaly Csikszentmihalyi 的心流研究及 Martin Seligman 的积极心理学启发。

This independent project draws on Bill Burnett and Dave Evans's *Designing Your Life* and course materials for Odyssey Plans, gravity problems, and workview and lifeview. Its attention to flow and energy also draws on Mihaly Csikszentmihalyi's flow research and Martin Seligman's positive psychology.

- [斯坦福人生设计课程 / Designing Your Life course at Stanford](https://designingyour.life/insights/designing-your-life-course-at-stanford/)
- [作者的奥德赛计划及练习 / Authors’ worksheets and discussion questions](https://designingyour.life/worksheets-and-discussion-questions/)
- [重力问题与锚问题 / Gravity and anchor problems](https://designingyour.life/insights/vox-how-to-reframe-and-solve-a-tricky-life-problem/)

引用本实现时，可写作 **LofiSu, Life Design · 人生设计, MIT-licensed Agent Skill**，并链接到[项目仓库](https://github.com/LofiSu/life-design)或你使用的具体提交。方法概念请引用上方原始资料。

To cite this implementation, use **LofiSu, Life Design · 人生设计, MIT-licensed Agent Skill** and link to the [repository](https://github.com/LofiSu/life-design) or the commit you used. Cite the original resources above for the underlying method.

---

<p align="center">
  如果这个 Skill 帮你想清楚了一点点，欢迎点个 ⭐ · If it helped you think a little clearer, a ⭐ is appreciated.
</p>
