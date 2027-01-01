# Deep Seminar Skill（大学原典研讨课与对话框原生交互图示导师）

> 把任何陌生或硬核的新领域，变成一门**「一手原典交锋 + 对话框原生交互图表 + 自动合订单文件总讲义」**的大学研讨课。彻底告别三分钟营销号快餐科普、丑陋拼凑的 ASCII 字符框图与“读着很顺、合上全忘”的流畅度错觉。

[为什么采用“内嵌交互图 + 原典研讨课”](#一学一个新领域到底用什么媒介形式最科学) · [直接复制技术提示词](PROMPT.md) · [Agent Skill 规范](SKILL.md) · [公开样章（第三讲）](examples/Sample_Lecture_Benign_Violation.md) · [5 类交互图示母版](templates/INTERACTIVE_VISUAL_PATTERNS.html) · [开源致谢与学术署名](CREDITS.md)

---

## 🧠 一、学一个新领域，到底用什么媒介形式最科学？

用 AI 学新东西时，很多人纠结该看纯文字、做 PPT、转成 Podcast 播客，还是在对话框里插图。结合多媒体学习认知科学（Richard Mayer *Multimedia Learning*、Allan Paivio 双重编码理论、Bret Victor 可探索解释与 SRI 交互模拟荟萃分析 `g+ = 0.62`），各类形式的真实效果差异非常明显：

| 教学媒介形式 | 认知带宽与优势 | 致命短板（为什么容易翻车） | 在本 Skill 中的定位 |
| :--- | :--- | :--- | :--- |
| 🏆 **对话框内嵌原生交互图表 + 精读推演**（如 T3 Code `html_render` / Artifacts） | 语言与空间双通道同时工作；**零注意力分裂**（视线一抬就能把公式和曲线/分流板对上）；拖动参数滑块能亲眼看见阈值突破 | 若不自检，AI 直接画 SVG 容易出现文字压线重叠 | **主课堂核心标配**（强制配“截图零重叠视觉自检”闭环） |
| 📖 **每轮自动生长的单文件合订总讲义**（`MASTER_COURSEBOOK.md` + 离线高清 PNG） | 解决长对话翻找困难与跨会话失忆；在 GitHub、Obsidian、手机端脱离高级对话框也能 100% 图文并茂通读 | 纯静态阅读缺乏针对个人盲点的实时追问 | **持久化唯一真相源**（每次对话后自动归并更新） |
| 🎧 **Podcast / 双人对话音频** | 适合走路、开车时零视觉负担回顾大脉络 | 纯线性单通道：无法一眼扫视对比两段话差在哪三个字，首次学硬核推导极易产生“听着热闹、复述不出”的假懂 | **可选课后复习插件**（仅用于每学完 1 个单元后的通勤巩固，绝不替代主课堂） |
| ❌ **PPT / 幻灯片** | 适合你已经学会后上台向别人做简报 | Edward Tufte 实证指出：PPT 强迫把严密推导切碎成孤立口号，恰恰阉割了最重要的“旧模型为什么崩 → 新文献怎么推出来”的因果桥 | **默认剔除** |

---

## 🚀 二、如果给足 Token，这套讲课技能在后台怎么运转？（五角色大学教研组 + 极致好读速学架构）

普通单轮提示词让一个模型边想边吐字，难免凭印象编造论文细节、掉进学术翻译腔，或对学生无脑吹捧。在 Token 充裕的 Agent 环境（T3 Code / Claude Code / Codex / Antigravity）中，本技能开启 **五角色教研组流水线**——**把多出来的 Token 烧在后台考据、代码验算、大白话脱敏改写与出图自检上，换前台花一半时间吸收双倍密度**（详见 [references/plain-language-fast-learning.md](references/plain-language-fast-learning.md)）：

```mermaid
flowchart LR
    A["1. 原典考据与验算员<br/>(核实实验/样本 + 代码实算)"] --> B["2. 费曼-原典主讲教授<br/>(30秒先看懂 → 小直觉题 → 六步原典 → 行动小抄)"]
    B --> C["3. 大白话编辑与去AI腔审校<br/>(每段≤4行 · 念一遍像对朋友说 · 删30%水词)"]
    C --> D["4. 图示工程师与视觉质检<br/>(正文原位2x静图 + 顶部单交互沙盒 · 零重叠自检)"]
    D --> E["5. 独立盲审助教 & 书记员<br/>(脱离寒暄验卷 + 隐形间隔复考 + 自动总讲义)"]
    E -->|"支持随时插问加开原典支线专章 (L01b)"| A
```

### 融合自开源社区的 6 项核心教学机制（完整署名见 [CREDITS.md](CREDITS.md)）
1. **最小对比反例开场（Contrast-First）**：不背定义，先摆出表面条件几乎一样、结果截然相反的具体案例，逼出隐藏变量。
2. **先讲机制、后给术语名 + 诚实类比失效边界**：类比必须落回具体身体经验（走楼梯踩空、打包塞满的行李箱），且每打一个比方必须主动点明“这个比方到哪一步就不准了”。
3. **动态支线原典深潜栈（Live Deep-Dive Branching）**：讲课途中你对提到的某本书产生浓厚兴趣（如“先把这本书详细拆透再继续”），随时压栈加开全书支柱精读专章，读透无缝回到主课表。
4. **5 类零依赖交互图示自动路由 + 视觉碰撞自检**：内置分流对比板、阈值甜点曲线、可拖动参数滑块沙盘、1:1 最小改动切换器、门槛概念地图；出图后强制自检预览截图，杜绝文字压线。
5. **`???` 行内疑问批注与导师/盲审分权**：支持在总讲义任意处标 `???[困惑或反驳]`；下一讲开头必先复盘上一讲思考题，不靠一句“我看懂了”放水过关。
6. **原生真符号与去 AI 腔宪法**：一律直写标准符号 `→`、`↔`、`∩`、`Δ`（严禁 `->`、`───►` 拼凑箭头或行内 `$\rightarrow$` 源码外露）；善用贴切 Emoji + `1. 2. 3. 4.` 分点建立阅读呼吸感；彻底禁用“赋能、颗粒度、算子、唯一真传、多巴胺爆鸣”等黑话。

---

## 🛠️ 三、怎么使用

### 方式一：作为 Agent Skill 安装（推荐，适用于 T3 Code / Claude Code / Codex / Antigravity / Cursor）

将本仓库的 [SKILL.md](SKILL.md) 复制到你的 Agent Skills 目录（例如 `~/.codex/skills/deep-seminar-skill/SKILL.md`、`~/.claude/skills/deep-seminar-skill/SKILL.md` 或 `~/.gemini/config/skills/deep-seminar-skill/SKILL.md`），然后直接说：
> “用 `deep-seminar-skill` 开一门关于【你想学的领域】的大学研讨课，按充足 Token 满配标准图文并茂讲第 1 讲，并把总讲义同步建好。”

### 方式二：直接复制技术提示词（适用于任何 AI 聊天窗口）

打开 [PROMPT.md](PROMPT.md) 直接复制对应版本：
- **提示词 1**：充足 Token 满配版（四角色教研组 + 内嵌交互图示 + 单文件总讲义每轮自动生长）
- **提示词 2**：通用单窗口精简版（即贴即学）
- **提示词 3**：跨会话续讲复盘 / 原典支线加餐指令

### 方式三：实操样板工程参考

想看这套教学法在真实学科上跑出来的完整数据库、内嵌图示与原典专章效果，可参考姊妹实战仓库：[**goupenguin/humor-mechanics-lab（HUMOR-301 人类幽默原理研讨课）**](https://github.com/goupenguin/humor-mechanics-lab)。

---

## 🙏 四、开源致谢与学术署名（Credits & Attribution）

本项目站在众多优秀开源教育与可视化项目的肩膀上构建，向以下开源仓库及原作者致以诚挚谢意（详尽借鉴条目与学术论文索引见 [CREDITS.md](CREDITS.md)）：

- **大学讲义与费曼教学体系**：[`walkinglabs/university-skill`](https://github.com/walkinglabs/university-skill) · [`alchaincyf/feynman-skill`](https://github.com/alchaincyf/feynman-skill) · [`guicortei/feynman-technique`](https://github.com/guicortei/feynman-technique)
- **一对一导师制、掌握度门禁与认知原理**：[`Li-Evan/BloomTutor`](https://github.com/Li-Evan/BloomTutor) · [`cskwork/supertutor-skill`](https://github.com/cskwork/supertutor-skill) · [`read2017/learn-anything-with-AI`](https://github.com/read2017/learn-anything-with-AI) · [`nagisanzenin/engram`](https://github.com/nagisanzenin/engram)（致谢其公开认知科学文献梳理）
- **交互式 HTML 图示、可探索解释与白板分支**：[`tt-a1i/archify`](https://github.com/tt-a1i/archify) · [`julianoczkowski/html`](https://github.com/julianoczkowski/html) · [`molly554/whiteboard-ai-tutor`](https://github.com/molly554/whiteboard-ai-tutor) · [`explorableexplanations`](https://github.com/explorableexplanations/explorableexplanations.github.io)
- **持久化状态模式与同系列姊妹规范**：[`jakedahn/pomodoro`](https://github.com/jakedahn/pomodoro) · [`goupenguin/zpd-daily-reading-skill`](https://github.com/goupenguin/zpd-daily-reading-skill) · [`goupenguin/gemini-art-standards`](https://github.com/goupenguin/gemini-art-standards)

---

## 📂 仓库目录

- [SKILL.md](SKILL.md)：标准 Agent Skill 完整规范
- [PROMPT.md](PROMPT.md)：三段开箱即用的技术提示词（满配教研组版 / 单窗口版 / 续讲与原典加餐版）
- [CREDITS.md](CREDITS.md)：开源项目署名致谢与多媒体学习科学文献清单
- [examples/Sample_Lecture_Benign_Violation.md](examples/Sample_Lecture_Benign_Violation.md)：公开实战样章（良性冒犯与心理距离双向定律）
- [references/multi-agent-review-gate.md](references/multi-agent-review-gate.md)：双独立 Agent 盲审与重写门禁（零背景试读官闭卷复述 + 冷血人话主编用 `renhua scan` 逐句挑刺，支持跨模型盲审）
- [references/plain-language-fast-learning.md](references/plain-language-fast-learning.md)：充足 Token 下的「说人话 + 防剧透预测试 + 深层去 AI 味」升级手册
- [references/explanation-clarity-playbook.md](references/explanation-clarity-playbook.md)：把反直觉复杂概念讲清楚的 4 条规矩（极限先行 · 滑块替文字 · 禁绕路编故事 · 实操重头戏）
- [references/blind-assessor-rubric.md](references/blind-assessor-rubric.md)：独立盲审助教验卷规范与反讨好三禁
- [references/unit-review-podcast.md](references/unit-review-podcast.md)：单元结项 8 分钟通勤双人复盘对话稿规范
- [templates/INTERACTIVE_VISUAL_PATTERNS.html](templates/INTERACTIVE_VISUAL_PATTERNS.html)：5 类零依赖主题自适应交互图示完整母版
- [templates/MASTER_COURSEBOOK.template.md](templates/MASTER_COURSEBOOK.template.md)：每轮对话自动归并的单文件总讲义模板
- [templates/STATE.template.json](templates/STATE.template.json)：零上下文断点续课与支线深潜状态模板
- [LICENSE](LICENSE)：MIT License

---

## 🌍 English Overview

**Deep Seminar Skill** transforms an AI agent into a university-grade primary-literature seminar professor equipped with **inline interactive HTML/SVG visuals** and an **auto-growing single-file Master Coursebook**.

Synthesizing best practices from open-source pedagogy and visual-explainer ecosystems (with full attribution in [CREDITS.md](CREDITS.md)), it replaces shallow summaries and broken ASCII boxes with contrast-first openings, mechanism-before-name derivations, honest analogy boundary checks, visual overlap self-QA, live deep-dive branching for favorite books, blind rubric assessment under abundant token budgets, and clean Unicode typography (`→`, `∩`, `Δ`).
