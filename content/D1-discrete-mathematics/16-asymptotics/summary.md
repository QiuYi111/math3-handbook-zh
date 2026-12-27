---
title: 本章小结
---

- 算法的运行时间是在规模为$n$的输入上执行步数的最大值（@def:running-time）。循环不变式在循环的每一轮之前和之后都成立，并且与终止条件一起证明了循环是正确的（@def:loop-invariant）。二分查找最多进行$\lfloor \log_2 n \rfloor + 1$轮（@prop:asy-binary-search）。
- $f(n) = O(g(n))$表示：对所有$n \ge n_0$，都有$|f(n)| \le C |g(n)|$（@def:big-o）。$\Omega$给出下界（@def:big-omega），$\Theta$同时给出上下界（@def:big-theta）。常数、和、积、链、项的和等规则能给出大多数不含常数的界（@thm:big-o-rules）；首项系数为正的$d$次多项式是$\Theta(n^d)$（@cor:asy-polynomial）。
- 对数增长慢于幂函数，幂函数增长慢于指数函数，指数函数增长慢于$n!$（@prop:growth-hierarchy）。调和数满足$\ln(n + 1) \le H_n \le 1 + \ln n$（@prop:harmonic-log），并且$\log_2 n! = \Theta(n \log n)$（@eq:asy-log-factorial）。
- 插入排序是正确的。对于有$I$个逆序的列表，它进行的比较次数介于$I$和$I + n - 1$之间，最坏情况下为$\binom{n}{2}$次，平均约为$n^2/4$次（@prop:asy-insertion-cost）。
- 归并排序是正确的（@thm:merge-sort-correct），它最多进行$n \lceil \log_2 n \rceil$次比较（@prop:asy-merge-cost）。在我们的服务器上测得的时间，其增长指数分别为 2.09 和 0.98（@fig:timing-plot）。
- 主定理求解$T(n) = a T(n/b) + c n^d$：结果分别是$\Theta(n^d)$、$\Theta(n^d \log n)$或$\Theta(n^{\log_b a})$，当$a$小于、等于或大于$b^d$时成立（@thm:master-theorem）。它给出 Karatsuba 乘法的$\Theta(n^{\log_2 3})$。
- 迪杰斯特拉算法在非负权重的图中找出一顶点到其他顶点的距离（@thm:dijkstra-correct）。当边权为负时，该算法会失效（@pit:asy-negative-weights）。用二叉堆实现时，它需要$O((n + m) \log n)$步。
- 比较排序是一种决策树（@def:asy-decision-tree），在最坏情况下至少需要$\lceil \log_2 n! \rceil$次比较，因此$\Omega(n \log n)$（@thm:comparison-lower-bound）。
- P 类包含能在多项式时间内求出解的问题；NP 类包含那些答案为“是”时有证书、且证书能在多项式时间内验证的问题。图的三染色问题和哈密顿回路问题是 NP-完全问题，P 是否等于 NP 尚未解决。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $O(g(n))$ | 一个序列，对所有足够大的$n$，其绝对值至多是$g(n)$的绝对值的常数倍 | @sec:big-o |
| $\Omega(g(n))$ | 一个序列，对所有足够大的$n$，其绝对值至少是$g(n)$的绝对值的正常数倍 | @sec:big-o |
| $\Theta(g(n))$ | 一个既是$O(g(n))$又是$\Omega(g(n))$的序列 | @sec:big-o |
| $H_{n}$ | 第$n$个调和数$1 + 1/2 + \dots + 1/n$ | @sec:comparing-growth |
