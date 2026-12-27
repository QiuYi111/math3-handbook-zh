---
title: 本章小结
---

- 谱序列是一系列页$E_r$。微分$d_r$从$(p, q)$指向$(p + r, q - r + 1)$，而$E_{r+1}$是$E_r$（@def:spsq-spectral-sequence）的上同调。
- 所有页都是第一页的子商。上循环$Z_r$缩小，上边缘$B_r$扩大（@prop:spsq-cycles-boundaries）。在第一象限中，每个位置从某一页起保持不变（@prop:spsq-first-quadrant）。
- 滤过复形的长正合序列构成一个正合对。它的导出对给出各页（@thm:spsq-derived-couple），并且每一页都有一个公式（@prop:spsq-explicit）。
- 在域上，利用有序基进行一次消元可找出所有页（@prop:spsq-adapted，@alg:spsq-pages）。
- $E_2^{p,q} \Rightarrow H^{p+q}$指出，极限页具有$H$的有限滤过的层（@def:spsq-convergence）。边缘态射是$E_2^{n,0} \to H^n \to E_2^{0,n}$（@prop:spsq-edge）。
- 一个在某一页上是同构的态射，若与极限的态射相容，则它在极限上也是同构（@thm:spsq-mapping）。
- 低角给出五项正合序列（@thm:spsq-five-term）。两行给出长正合序列（@prop:spsq-two-rows），两列给出短正合序列（@prop:spsq-two-columns）。
- 极限页只在扩张的意义下确定极限（@ex:spsq-extension）。在域上，或者对于阶互素的有限层，它是各层的直和（@prop:spsq-no-extension）。
- 在乘积中，$d_r$遵循符号法则@eq:spsq-leibniz，一个值可以决定所有其他值（@ex:spsq-leibniz）。极限页可以隐藏乘积（@ex:spsq-two-rings）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $E_r^{p,q}$ | 谱序列中第$r$页位置$(p, q)$处的项 | @sec:spsq-pages |
| $d_r$ | 谱序列第$r$页的微分，双次数为$(r, 1 - r)$ | @sec:spsq-pages |
| $Z_r^{p,q}$ | 第一页上在$(p, q)$处的子对象延续至第$r$页 | @sec:spsq-pages |
| $B_r^{p,q}$ | 第一页在$(p, q)$处的子对象，在第$r$页之前是上边缘 | @sec:spsq-pages |
| $E_\infty^{p,q}$ | 谱序列在位置$(p, q)$处的极限页的项 | @sec:spsq-pages |
| $F^pH^n$ | 谱序列极限$H^n$上递减滤过的第$p$步 | @sec:spsq-convergence |
| $E_2^{p,q} \Rightarrow H^{p+q}$ | 谱序列向其极限的收敛 | @sec:spsq-convergence |
