---
title: 本章小结
---

- 算子$V$、$S$和$M$都没有特征值，但对某些$z$，$z - T$没有有界逆（@sec:sptr-examples）。
- 希尔伯特空间伴随满足$\langle T^* y, x \rangle = \langle y, T x \rangle$（@def:sptr-hilbert-adjoint），并且$\lVert T^* \rVert = \lVert T \rVert$和$\lVert T^* T \rVert = \lVert T \rVert^2$成立（@thm:sptr-adjoint）。$T^*$的核是$T$的值域的正交补（@prop:sptr-kernel-range）。在巴拿赫空间上，对偶映射$T'$就是伴随（@def:sptr-banach-adjoint）。
- 谱是闭的，位于半径为$\lVert T \rVert$的圆盘内（@thm:sptr-closed-bounded）。它分为点谱、连续谱和剩余谱（@def:sptr-parts），其边界由近似特征值组成（@prop:sptr-boundary）。位移算子的谱是闭圆盘，而$M$的谱是$[0, 1]$（@prop:sptr-shift，@prop:sptr-left-shift，@prop:sptr-multiplication）。
- 由预解恒等式和柯西–黎曼方程，$f(R(z) x)$在圆周上的平均值与半径无关（@lem:sptr-cauchy-riemann）。所以复巴拿赫空间上算子$X \ne \{0\}$的谱非空（@thm:sptr-nonempty）。
- 谱半径为$r(T) = \lim_n \lVert T^n \rVert^{1/n}$（@thm:sptr-gelfand），且对多项式$p$，$\sigma(p(T)) = p(\sigma(T))$（@prop:sptr-polynomial-mapping）。沃尔泰拉算子的谱为$\sigma(V) = \{ 0 \}$（@prop:sptr-volterra）。
- 自伴算子的谱位于$\langle x, T x \rangle$在单位向量上的下确界与上确界之间，且包含这两者（@thm:sptr-self-adjoint）。对自伴算子$T$，$|\langle x, T x \rangle|$在单位向量上的上确界为$\lVert T \rVert$（@prop:sptr-numerical-norm）。正规算子没有剩余谱，且$r(T) = \lVert T \rVert$（@thm:sptr-normal-radius）。
- 在 Hardy 空间$H^2$上，右移是乘以$z$，左移的特征向量是$1/(1 - w z)$。圆盘上有界全纯函数若不恒为$0$，则可写成 Blaschke 积乘以无零点的有界函数（@prop:sptr-blaschke-factorization）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $T^{*}$ | $T$在希尔伯特空间中的伴随算子 | @sec:sptr-adjoint |
| $T'$ | 巴拿赫空间对偶，$T$的对偶映射 | @sec:sptr-adjoint |
| $\sigma(T)$ | $T$的谱 | @sec:sptr-spectrum |
| $R(z)$ | 解析函数 $(z - T)^{-1}$ | @sec:sptr-spectrum |
| $\sigma_p(T)$ | $T$的点谱 | @sec:sptr-spectrum |
| $\sigma_c(T)$ | $T$的连续谱 | @sec:sptr-spectrum |
| $\sigma_r(T)$ | $T$的残差谱 | @sec:sptr-spectrum |
| $r(T)$ | $T$的谱半径 | @sec:sptr-radius |
| $W(T)$ | $T$的数值范围 | @sec:sptr-self-adjoint |
