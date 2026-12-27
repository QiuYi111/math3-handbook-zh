---
title: 本章小结
---

- 本书的四个算子是：沃尔泰拉算子$V$，弦的算子$K$，平移算子$S$和$S^*$，以及乘法算子$M_g$（@sec:bop-examples）。积分算子$T_k$用核函数$k$作积分（@def:bop-integral-operator）。$K f$是$-u'' = f$在$u(0) = u(1) = 0$下的解。
- $B(X, Y)$是巴拿赫空间，当且仅当$Y$是巴拿赫空间，前提是$X$存在一个不为$0$的泛函（@thm:bop-complete）。$\lVert S \rVert = \lVert S^* \rVert = 1$和$\lVert M_g \rVert = \lVert g \rVert_\infty$（@prop:bop-mult-norm）。$L^2$中的核以其自身的范数给出算子范数的上界（@prop:bop-kernel-bound），舒尔检验则用权重给出上界（@prop:bop-schur）。这一检验给出$\lVert V \rVert \le 2/\pi$，而$\cos(\pi x/2)$使等号成立（@ex:bop-volterra-norm）。该检验还给出希尔伯特不等式，其常数为$\pi$（@thm:bop-hilbert-inequality）。幂法用于计算矩阵的范数（@alg:bop-power）。
- 接近可逆算子的算子是可逆的。$\lVert V^n \rVert \le 1/n!$（@prop:bop-volterra-powers），因此对每个$\lambda$，$I - \lambda V$都可逆，其逆是$I$加上一个核为$\lambda e^{\lambda (x - y)}$的积分算子（@thm:bop-volterra-inverse）。@alg:bop-neumann用计算机对诺伊曼级数求和。
- 对偶空间$X^*$是有界线性泛函构成的巴拿赫空间，其范数为泛函的范数（@def:bop-dual，@prop:bop-dual-complete）。$c_0^* \cong \ell^1$，$(\ell^1)^* \cong \ell^\infty$（@thm:bop-dual-ell1），并且对$1 < p < \infty$有$(\ell^p)^* \cong \ell^q$（@thm:bop-dual-ellp）。$c_0$上的泛函$\varphi_a$达到其范数，当且仅当$a$中仅有有限项非$0$（@exr:bop-dual-c0-attain）。
- $C(K)$的对偶空间是带全变差范数的带符号 Radon 测度空间（@sec:bop-measures）。在$C[a, b]$上，泛函是斯蒂尔切斯积分，其范数是积分元的变差（@ex:bop-variation）。$C[0, 1]$的对偶空间不可分。
- 有界算子的核是闭的，但其值域未必是闭的。$V$的值域稠密但不闭（@prop:bop-volterra-range），因此$V f = u$是病态的。巴拿赫空间上的有下界算子具有闭值域（@thm:bop-closed-range）。
- 等距同构是保持范数（@def:bop-isometric-iso）的线性双射，并且$\ell^2 \cong L^2[0, 1]$（@ex:bop-ell2-l2）。在有限维空间中，保持范数的线性映射是满射；右移算子表明在$\ell^2$中这一结论不成立（@prop:bop-shift-isometry）。希尔伯特空间上的酉算子是到其自身的等距同构（@ex:bop-unitary）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $B(X, Y)$ | 从 $X$ 到 $Y$ 的有界线性映射的空间，配备运算范数； $B(X) = B(X, X)$ | @sec:bop-examples |
| $T_k$ | 核为$k$的积分算子 | @sec:bop-examples |
| $V$ | 兰兰算子，$V f(x)$是$f$从 0 到$x$的积分 | @sec:bop-examples |
| $K$ | 弦在$L^2[0, 1]$上的算子，其核为$\min(x, y) - xy$ | @sec:bop-examples |
| $S$ | 序列空间上的右移算子 | @sec:bop-examples |
| $S^*$ | 序列空间上的左移算子，右移算子的伴随算子 $S$ | @sec:bop-examples |
| $M_g$ | 乘法算子 $f \mapsto gf$ 定义在 $L^2[0, 1]$ 上；当 $g(x) = x$ 时，$M$ 就是 $M_g$ | @sec:bop-examples |
| $X^*$ | 一个赋范空间的对偶空间 $X$，即其有界线性泛函的空间 | @sec:bop-dual |
| $\varphi_b$ | 在序列空间上的函数$x \mapsto \sum_k b_k x_k$ | @sec:bop-dual |
| $X \cong Y$ | $X$ 与 $Y$ 等距同构 | @sec:bop-isometry |
