<img src="./amberhan.svg" width="100%" alt="AmberHan · 月下行舟与量子线路">

你好，我是 **杨冬晗**。我研究过怎样用更少的量子门实现同一个运算，也写过程序统计《临川四梦》里每支曲牌出现了多少次。

[研究与经历](https://github.com/AmberHan/AmberHan/blob/main/RESEARCH.md)　·　[算法笔记](https://github.com/AmberHan/CodeEveryDay)　·　[哔哩哔哩](https://space.bilibili.com/32701035)　·　[力扣](https://leetcode.cn/u/amber_han-x/)　·　[邮箱](mailto:1198391037@qq.com)

## 一个背包，两种解法

有四件物品，重量分别是 `1`、`3`、`11` 和 `7`，每件最多选一次。要恰好装满容量为 `11` 的背包，可以选 `11`，也可以选 `1 + 3 + 7`。程序怎样找到这些组合？

- **[动态规划 · C++](https://github.com/AmberHan/CodeEveryDay/tree/main/0-1bagproblem)**　从穷举到记忆化搜索，再用一维数组记录哪些重量可以凑出。[看视频讲解 ↗](https://www.bilibili.com/video/BV1zK4y1Z74c/)
- **[Grover 搜索 · Cirq](https://github.com/AmberHan/Grover_Bag)**　用量子比特表示每件物品选或不选，在模拟器上运行线路，观察哪些组合最常出现。

## 项目选集

**[软件分析与维护](https://github.com/AmberHan/software-analysis-lab)**<br>
接手陌生项目时，怎样把它跑起来、验证改动、准备回滚？这里有我整理的操作步骤和检查清单。

**[量子线路优化](https://github.com/AmberHan/OracleOptimise)**<br>
用最小权匹配和模板简化 Deutsch–Jozsa 与 Grover 算法中的 Oracle 线路。[ESOP 优化实验](https://github.com/AmberHan/EsopOptimise) 从共享子表达式入手，减少重复计算。

**[用代码读《临川四梦》](https://github.com/AmberHan/FMM)**<br>
用知识图谱追踪各出戏里的曲牌和收尾诗。我还用[神经网络](https://github.com/AmberHan/Train)提取昆曲文本中的颜色与意象。

**[远程物联网实验台](https://github.com/AmberHan/virtual-simulation-experiment)**<br>
在家写好程序，远程烧录到学校的实验箱，再从浏览器里看传感器读数。
