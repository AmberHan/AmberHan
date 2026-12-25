<img src="./amberhan.svg" width="100%" alt="AmberHan · 月下行舟与量子线路">

我是 AmberHan，平时写 Python 和 C++。最近除了维护老项目，也在做大模型微调，还试着用代码剪片子、做音乐。

## 开源项目

**[CaseJudge-Qwen4-35B-A3B-LoRA](https://github.com/AmberHan/CaseJudge-Qwen4-35B-A3B-LoRA)** · 大模型微调

给 Qwen4-35B-A3B 微调的 LoRA 插件，专门研判中文犯罪案件文本。输入案件描述、聊天对话或举报文本，输出固定格式的 JSON：风险等级、犯罪类型、证据原句、判断理由、情绪升级等级，可以直接解析入库。训练数据从 25 万+ 条中文案件语料里去重、清洗，按涉嫌 / 正常 / 灰色配比精选，训练和选型都以漏判率优先。300 步先行版在内部评测中，综合卷（1000 条）准确率 0.868、诈骗专项卷（500 条）0.914；3000 步正式版训练中，权重训完评测后发布，Hugging Face 和 ModelScope 上有同步仓库。

**[Software Analysis Lab](https://github.com/AmberHan/software-analysis-lab/blob/main/README.zh-CN.md)** · 软件逆向分析

我用它拆解一款软件，弄清楚它有哪些功能、这些功能是怎么实现的。可以先看安装包里有哪些资源，有源码时再顺着函数调用，找到具体的实现代码。

**[Vibe Coding Standards](https://github.com/AmberHan/vibe-coding-standards/blob/main/README.zh-CN.md)** · 代码维护

这是我和 AI 一起维护老项目时用的一套规范。修 bug、加功能之前，先弄清哪些代码需要改、哪些行为要保留。改完再跑一遍测试，确认原来的功能还能正常用。

**[han-motion-skills](https://github.com/AmberHan/han-motion-skills)**

做城市宣传片时，可以把不同城市的地平线对齐成同一道圆弧，踩着鼓点切换镜头。这套工具也能做歌词 MV、用真乐器采样编曲。我在 [wish-motion/skills](https://github.com/wish-motion/skills) 的基础上补充了跨平台配置和渲染中断后的恢复说明。

**[OracleOptimise](https://github.com/AmberHan/OracleOptimise)**

早年做量子线路优化时，我试着用图匹配和模板替换来减少 Oracle 线路里的量子门。仓库里保留了 Deutsch 和 Grover 算法的测试数据，以及优化后的线路文件。
