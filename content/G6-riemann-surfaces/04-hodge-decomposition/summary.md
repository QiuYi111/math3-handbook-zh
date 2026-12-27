---
title: 本章小结
---

- 调和微分是闭的$1$-形式$\omega$，且其$\star \omega$也闭合。局部上它是$du$，其中$u$调和；它也是$\alpha + \bar\beta$，其中$\alpha$和$\beta$全纯。在环面上，调和微分是$a \, dx + b \, dy$（@def:hodg-harmonic-differential，@prop:hodg-harmonic-local，@prop:hodg-harmonic-split，@prop:hodg-torus）。
- $L^2(X)$是光滑且具有紧支集的$1$-形式的完备化。在完备内积空间中，每个闭子空间都有正交补（@def:hodg-square-integrable，@lem:hodg-embed，@thm:hodg-projection）。
- 韦伊引理：$L^2(X)$中与所有$df$和$\star df$正交的元素是光滑的调和微分。证明的做法是在小圆盘上取平均（@thm:hodg-weyl，@prop:hodg-smooth-parts）。
- 在任何黎曼曲面上，范数有限的光滑形式都是$h + df + \star dg$，且各部分互相正交。在紧致曲面上，每个闭形式都是一个唯一的调和微分加上一个恰当形式，且该调和微分在其类中范数最小（@thm:hodg-decomposition，@prop:hodg-closed-split）。
- 在亏格为$g$的紧致曲面上，$\dim \mathcal{H}(X) = 2g$且$\dim \Omega(X) = g$。类型为$(0, 1)$的形式$\eta$是$\bar\partial f$，当且仅当对所有$\omega \in \Omega(X)$都有$\int_X \eta \wedge \omega = 0$（@thm:hodg-dimension，@cor:hodg-dbar，@alg:hodg-discrete-hodge）。
- 对每个点$p$和$n \ge 1$，存在第二类微分，它在$p$处的主部为$dz/z^{n+1}$，且没有其他极点。当$p \ne q$时，存在第三类微分，仅在$p$和$q$处有单极点，留数分别为$1$和$-1$（@thm:hodg-singularities，@def:hodg-second-kind，@def:hodg-third-kind）。
- 在亏格为$g$的紧致曲面上，在$p_i$处极点阶数至多为$n_i$的函数空间维度至少为$\sum n_i + 1 - g$。所以存在一个函数，它唯一的极点在$p$处，阶数至多为$g + 1$。亚纯函数能分离点，并给出坐标卡（@thm:hodg-functions-exist，@prop:hodg-separate）。
- 狄利克雷原理：圆盘上光滑到边界为止的调和函数，在具有相同边界值的光滑函数中能量最小（@prop:hodg-dirichlet-principle，@alg:hodg-relax）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $H^1(X; \mathbb{C})$ | 闭的复$1$-形式模去恰当形式 | @sec:hodg-harmonic |
| $A^1_c(X)$ | 具有紧支集的光滑复$1$-形式 | @sec:hodg-l2 |
| $L^2(X)$ | $A^1_c(X)$的完备化，即平方可积的$1$-形式 | @sec:hodg-l2 |
| $C^\infty_c(X)$ | 具有紧支集的光滑复函数 | @sec:hodg-l2 |
| $E$ | 形式$df$的闭包，其中$f \in C^\infty_c(X)$ | @sec:hodg-l2 |
| $E^\star$ | 形式$\star df$的闭包，其中$f \in C^\infty_c(X)$ | @sec:hodg-l2 |
| $\mathcal{H}(X)$ | 范数有限的调和微分构成的空间 | @sec:hodg-l2 |
| $\rho_\varepsilon$ | 半径为$\varepsilon$的圆盘上的径向权，积分值为$1$ | @sec:hodg-weyl |
| $E(u)$ | $u$的狄利克雷能量 | @sec:hodg-functions |
