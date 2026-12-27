---
title: 本章小结
---

- 守恒律$u_t + f(u)_x = 0$表明，区间内的总量只因其两端的通量而改变。光滑解可能在有限时间内终止。
- 在整数解中，跃变必须具有速度 $s = \frac{[f(u)]}{[u]}$（@thm:pcs-rankine-hugoniot）。
- 整数解并不唯一。对于严格凸函数$f$，跳跃必须向下；对于严格凹函数$f$，跳跃必须向上。跳跃方向相反的数据会形成扇形（@prop:pcs-fan）。
- 熵解满足对所有常数$k$成立的不等式@eq:pcs-entropy，其数据以平均意义给出。在跃变处，这是关于$f$（@prop:pcs-entropy-jump）弦的条件。
- 两个熵解在平均意义下不会相互远离，因此至多存在一个（@thm:pcs-kruzkov）。
- 对于均匀凸函数$f$，熵解为$u = (f')^{-1}(\frac{x - y}{t})$，其中$y$使$tL(\frac{x - y}{t}) + G(y)$取最小值（@thm:pcs-lax-oleinik）。
- 黎曼问题的解要么是激波，要么是扇形波（@thm:pcs-riemann）。对于均匀凸函数$f$，以及有界、可积的数据，其解至少以$\frac{1}{\sqrt t}$的速度下降（@prop:pcs-decay）。
- 科尔-霍夫变换得到热方程。当$\varepsilon \to 0$时，具有粘性的解在几乎每一个点上趋近于熵解（@thm:pcs-vanishing）。
- 守恒格式给出速度正确的激波。戈杜诺夫格式是单调的，并且不会增加总变分（@prop:pcs-godunov）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f$ | 守恒律的通量，是$u$的函数 | @sec:pcs-opening |
| $u_-$ | 跳跃点左侧$u$的极限 | @sec:pcs-integral |
| $u_+$ | 跳跃点右侧$u$的极限 | @sec:pcs-integral |
| $[q]$ | 曲线两侧$q$的跳变，即右极限减左极限 | @sec:pcs-integral |
| $Q(u, k)$ | 克鲁茨科夫熵在常数$k$处的通量 | @sec:pcs-entropy |
| $A(y; x, t)$ | 在$y$上取最小值便得到$(x, t)$处解的函数 | @sec:pcs-lax-oleinik |
| $N_t$ | 在时刻$t$有多个极小值点的点$x$构成的可数集 | @sec:pcs-lax-oleinik |
| $u^\varepsilon$ | 黏度为 $\varepsilon$ 的解 | @sec:pcs-burgers |
| $F(a, b)$ | 取值分别为$a$和$b$的两单元之间的通量 | @sec:pcs-godunov |
| $U_j^k$ | 在时刻$k \tau$对编号为$j$的单元计算出的平均值 | @sec:pcs-godunov |
