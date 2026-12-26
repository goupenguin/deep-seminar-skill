# Credits, Attributions & Academic Foundations (`CREDITS.md`)

`deep-seminar-skill` 是一套独立编写的开源教学工作流（MIT License）。在设计其教学结构、内嵌交互可视化协议与多智能体教研闭环时，我们深入调研并吸收了 GitHub 开源社区中多个优秀教育与可视化 Agent Skill 的设计思想。

本仓库未复制任何受限许可证项目的源代码；以下逐一列出给予我们重要启发的所有开源项目、原作者及学术文献，谨致谢忱。

---

## 🌟 一、开源项目与 Agent Skills 致谢

1. **[`walkinglabs/university-skill`](https://github.com/walkinglabs/university-skill)**（《大学.skill》）
   - **致谢贡献**：章节因果咬合链（反常现象 → 旧理论崩盘 → 新文献破局）、“类比必须落到具体身体经验而非另一个抽象概念”的写作铁律，以及所有手算数值必须先经代码核验的数据纪律。
2. **[`alchaincyf/feynman-skill`](https://github.com/alchaincyf/feynman-skill)**（MIT License）& **[`guicortei/feynman-technique`](https://github.com/guicortei/feynman-technique)**
   - **致谢贡献**：理查德·费曼式的“先讲清运作机制，再给术语起名字（Mechanism Before Name，拒绝把外文术语翻译成中文冒充解释）”，以及“给出一个诚实的类比，并主动点明这个类比在哪个边界会失效（Honest Analogy With Its Limits）”。
3. **[`Li-Evan/BloomTutor`](https://github.com/Li-Evan/BloomTutor)**（MIT License）
   - **致谢贡献**：基于 Benjamin Bloom “2 Sigma” 一对一导师制的分讲文档持久化机制、`???[困惑或反驳]` 行内批注协议，以及续讲开头强制先复盘上一讲思考题与所有疑问的闭环规则。
4. **[`tt-a1i/archify`](https://github.com/tt-a1i/archify)**（Apache-2.0 License）& **[`julianoczkowski/html`](https://github.com/julianoczkowski/html)**（MIT License）
   - **致谢贡献**：实践“有结构的知识不应堆成纯文字墙（HTML-Effectiveness Thesis）”，彻底淘汰简陋易错位的纯文本 ASCII 字符框图，根据知识形态自动路由为自包含零依赖的交互式 HTML/SVG 图表看板与高清导出图。
5. **[`molly554/whiteboard-ai-tutor`](https://github.com/molly554/whiteboard-ai-tutor)**（MIT License）
   - **致谢贡献**：边讲边画的视觉节奏控制，以及允许学习者中途随时打断主线、针对某本喜欢的原著切入支线深读专章（如 `L01b`）、读透后无缝弹栈回到主课表的动态分支协议。
6. **[`cskwork/supertutor-skill`](https://github.com/cskwork/supertutor-skill)**（MIT License）& **[`read2017/learn-anything-with-AI`](https://github.com/read2017/learn-anything-with-AI)**（MIT License）
   - **致谢贡献**：权威一手原典文献优先策略（拒绝无源二手科普洗稿），以及拒绝以一句“我看懂了”放行、必须通过反例辨析或亲手改写实操验证真实掌握度。
7. **[`jakedahn/pomodoro`](https://github.com/jakedahn/pomodoro)**（MIT License）
   - **致谢贡献**：System Skill Pattern（`SKILL.md + 状态数据库/JSON + 自动同步脚本`），让技能脱离单次聊天上下文限制，实现跨会话长程演进。
8. **[`nagisanzenin/engram`](https://github.com/nagisanzenin/engram)**（MITNC-1.0 · 仅致谢其公开文档系统梳理的教育心理学原理，零代码引用）
   - **致谢贡献**：门槛概念（Threshold Concepts）优先排课、对比先行（Contrast-First）破除流畅度错觉、反讨好客观反馈准则，以及在充足算力下将“温和授课导师”与“独立盲审考官”分权隔离的架构思想。
9. **[`explorableexplanations`](https://github.com/explorableexplanations/explorableexplanations.github.io)**（Bret Victor & Nicky Case 社区，CC0-1.0）、**[`seeingtheory/Seeing-Theory`](https://github.com/seeingtheory/Seeing-Theory)**（布朗大学概率统计可视化标杆）、**[`ncase/trust`](https://github.com/ncase/trust)** & **[`ncase/polygons`](https://github.com/ncase/polygons)**（CC0-1.0）、**[`blob42/awesome-explorables`](https://github.com/blob42/awesome-explorables)** & **[`idyll-lang/idyll`](https://github.com/idyll-lang/idyll)**（MIT License）
   - **致谢贡献**：可探索解释（Explorable Explanations）与“先玩滑块、再看结论（Play Before Explain）”设计范式——把导致反直觉的旋钮（如截断长度、杠杆倍数）直接做成滑块，让学习者亲手拨动、亲眼看曲线爬升或塌缩，用 5 秒交互取代 500 字绕圈文字。
10. **同系列姊妹开源项目**：**[`goupenguin/zpd-daily-reading-skill`](https://github.com/goupenguin/zpd-daily-reading-skill)**（MIT · 最近发展区起点校准与去 AI 腔红线）& **[`goupenguin/gemini-art-standards`](https://github.com/goupenguin/gemini-art-standards)**（高对比零重叠视觉排版规范）。

---

## 📚 二、多媒体学习与认知科学原典依据

1. **Lev Vygotsky (1978)**, *Mind in Society* —— 最近发展区（Zone of Proximal Development, ZPD）：锚定“已知舒适区”向外跳一格的高杠杆前沿。
2. **Benjamin S. Bloom (1984)**, *"The 2 Sigma Problem"*, *Educational Researcher*, 13(6), 4–16 —— 一对一掌握度辅导相较传统大班讲授提升两个标准差。
3. **Robert A. Bjork (1994)** & **Koriat & Bjork (2005)** —— 必要难度（Desirable Difficulties）与流畅度错觉（Fluency Illusion）：顺滑易读的二手总结最容易制造“假懂”。
4. **Allan Paivio (1986)** & **Richard E. Mayer (2001)**, *Multimedia Learning* —— 双重编码与空间邻近原则（Spatial Contiguity）：图示直接内嵌在对应推理段落旁可显著消除注意力分裂效应（Split-Attention Effect）。
5. **Cynthia D'Angelo et al. (2014, SRI Meta-Analysis)** & **Berney & Bétrancourt (2016)** —— 带引导的可交互模拟（`g+ = 0.62`）与表征性结构图显著提升迁移能力，而无关装饰动画与碎片化幻灯片（Edward Tufte, 2003）反而损害深层因果理解。
