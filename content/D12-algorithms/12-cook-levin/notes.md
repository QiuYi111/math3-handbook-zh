---
title: 补充阅读
---

## 历史

S. A. Cook 在1971年证明：非确定性机器在多项式时间内接受的每个问题，都能归约到析取范式中的永真式，也就是可满足性问题的补集 [@cook1971]。他还证明了子图问题同样难。L. A. Levin 独立地得到了搜索问题的同一定理，并列举了几个通用问题，其中包括集合覆盖 [@levin1973]。1972年，R. M. Karp 通过从可满足性问题出发的一棵归约树，证明了21个问题是 NP 完全的 [@karp1972]。他的树中有团问题、顶点覆盖问题、染色数问题、哈密顿回路问题、背包问题和划分问题。

L. Stockmeyer 在1973年证明，即使只考虑平面图，三着色也是难的 [@stockmeyer1973]。M. R. Garey、D. S. Johnson 和 L. Stockmeyer 在1976年简化了许多这类归约 [@garey1976]，Garey 和 Johnson 在他们的1979年著作中汇集了已知的 NP 完全问题 [@garey1979]。C. A. Tovey 在1984年给出了每个变量出现次数的上界 [@tovey1984]。B. Aspvall、M. F. Plass 和 R. E. Tarjan 在1979年给出了 2-SAT 的线性时间算法 [@aspvall1979]。

Davis 和 Putnam 的方法 [@davis1960]，以及 Davis、Logemann 和 Loveland 给出的它的回溯形式 [@davis1962]，是现代求解器的基础。S. Kirkpatrick 和 B. Selman 在1994年研究了随机公式的相变阈值 [@kirkpatrick1994]。U. Schöning 在1999年提出了求解 3-SAT 的随机游走算法 [@schoning1999]，G. J. Woeginger 在2003年综述了 NP 难问题的精确算法 [@woeginger2003]。

## 延伸阅读

D14 计算复杂性讨论空间、多项式层次和电路，并证明更多问题对其所属类完备。F2 逻辑研究命题公式以及基于 DPLL 的求解器。D15 随机算法分析随机游走，例如 Schöning 的随机游走。C7 组合优化给出 NP 难问题的近似算法，D25 概率可检查证明则说明其中一些问题不能被很好地近似。

## 其他参考书

J. Kleinberg 和 É. Tardos [@kleinberg2006，第8章] 使用与本章相近的小部件，把 3-SAT 归约到独立集、有向哈密顿回路、3-着色和子集和问题，并把 NP 完全问题分成若干类。T. H. Cormen、C. E. Leiserson、R. L. Rivest 和 C. Stein [@cormen2022，第34章] 首先证明电路可满足性问题是难的，再把它归约到可满足性问题、3-SAT、团问题、顶点覆盖问题、哈密顿回路问题、旅行商问题和子集和问题。
