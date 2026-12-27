---
title: 本章小结
---

- 一个$\Sigma_n$关系具有$n$个交替的无界量词块，第一个$\exists$位于可判定关系之前。配对会合并一个块，且类在$\wedge$、$\vee$以及有界量词（@def:ahier-sigma-n、@prop:ahier-contraction、@thm:ahier-closure）下是封闭的。
- $\mathrm{Tot}$是$\Pi_2$-完全的，$\mathrm{Fin}$是$\Sigma_2$-完全的，且$\mathrm{Cof}$是$\Sigma_3$-完全的（@thm:ahier-tot，@prop:ahier-fin，@prop:ahier-cof）。
- 一个停机预言机的运行依赖于预言机的有限部分。$\le_T$是一个预序关系（@def:ahier-oracle，@prop:ahier-use，@prop:ahier-preorder）。
- 跃迁$A'$在$A$中可枚举，不可在$A$中计算，且对在$A$中可枚举的集合是$\le_1$-完全的（@thm:ahier-jump，@prop:ahier-jump-monotone）。
- Post定理：$\Sigma_{n + 1}$集合是在$\emptyset^{(n)}$中可枚举的集合，$\Delta_{n + 1}$集合是在$\emptyset^{(n)}$中可计算的集合。因此对$n \ge 1$，有$\Sigma_n \ne \Pi_n$（@thm:ahier-post，@thm:ahier-proper）。
- 极限引理：$A$属于$\Delta_2$当且仅当存在一个可计算的猜测收敛到$\chi_A$（@thm:ahier-limit，@prop:ahier-expansionary）。
- $\mathrm{Tr}_{\Sigma_n}$是$\Sigma_n$-完全的，而$\mathrm{Tr}$不是算术集合（@prop:ahier-truth）。
- 跃迁沿着可计算良序进行迭代（@fig:ahier-ordinals）。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Sigma_n$ | 与$n$交替的量词块，第一个存在量词位于可判定关系之前 | @sec:ahier-classes |
| $\Pi_n$ | 与$n$的交替量词块，第一个全称量词置于一个可判定关系之前 | @sec:ahier-classes |
| $\Delta_n$ | 同时满足$\Sigma_n$和$\Pi_n$的关系 | @sec:ahier-classes |
| $\mathrm{Cof}$ | 有余定义域的指数 | @sec:ahier-index-sets |
| $\varphi^A_e$ | 兰兰用oracle程序$e$与oracle$A$计算的部分函数 | @sec:ahier-oracles |
| $W^A_e$ | $\varphi^A_e$的定义域 | @sec:ahier-oracles |
| $A \le_T B$ | $A$可被$B$图灵约化 | @sec:ahier-oracles |
| $A \equiv_T B$ | $A \le_T B$ 和 $B \le_T A$，图灵等价 | @sec:ahier-oracles |
| $A'$ | $A$ 的跳跃，$e$ 和 $\varphi^A_e(e)$ 的数值定义 | @sec:ahier-jump |
| $\emptyset^{(n)}$ | 空集的第$n$跳 | @sec:ahier-jump |
| $\mathrm{Tr}_{\Sigma_n}$ | 真实$\Sigma_n$句的代码 | @sec:ahier-truth |
