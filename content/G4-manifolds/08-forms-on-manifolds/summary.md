---
title: 本章小结
---

- 一个交替的$k$-张量在交换两个参数时会改变符号（@def:dfm-alternating-tensor）。余外积的协变向量是其取值的行列式（@eq:dfm-wedge-det）。楔积$dx^{i_1} \wedge \dots \wedge dx^{i_k}$与$i_1 < \dots < i_k$构成$\Lambda^k(V^*)$的一组基，维数为$\binom{n}{k}$（@prop:dfm-wedge-basis）。内积$i_v$将$v$置于第一个位置（@def:dfm-interior-product），且它是一个反导算子（@eq:dfm-interior-antiderivation）。
- 流形$M$上的$k$形式是$\Lambda^kT^*M$的光滑截面（@def:dfm-k-form）。在坐标卡中，它是$\sum_I \omega_I \, dx^I$，其分量按@eq:dfm-basis-change变换。$S^2$的面积形式是$\omega_p(v, w) = \det(p, v, w)$，在球坐标下是$\sin\varphi \, d\varphi \wedge d\theta$。形式也存在于$T^2$、$\mathbb{R}P^2$和$SO(3)$上。
- 光滑映射$F$将微分形式拉回（@def:dfm-pullback）。拉回是线性的，并且与楔积可交换。对于$n$维流形之间的映射，它将上形式乘以雅可比行列式（@prop:dfm-top-pullback）。霍普夫映射将$S^2$的面积形式拉回至$-4(dx_1 \wedge dy_1 + dx_2 \wedge dy_2)$上的$S^3$（@ex:dfm-hopf-pullback）。
- 存在一个外微分$d \colon \Omega^k(M) \to \Omega^{k+1}(M)$，它扩展了$f \mapsto df$，遵循乘积法则并带有符号$(-1)^k$，且满足$d(df) = 0$（@thm:dfm-exterior-derivative）。它具有$d \circ d = 0$（@thm:dfm-dd-zero），并与拉回相交换（@thm:dfm-pullback-d）。在$\mathbb{R}^3$上，它是梯度、旋度和散度（@prop:dfm-grad-curl-div），在$1$-形式上，它有不变公式@eq:dfm-invariant-formula。
- 微分形式的李导数满足卡塔诺公式 $\mathcal{L}_X = d \, i_X + i_X \, d$（@thm:dfm-cartan），且与 $d$对易。$S^2$的旋转保持面积形式不变，而高度的梯度流具有 $\mathcal{L}_Y \omega = -2z \, \omega$。在 $\mathbb{R}^n$上，有 $\mathcal{L}_X \mathrm{vol} = (\operatorname{div} X) \, \mathrm{vol}$（@prop:dfm-divergence-free）。
- 一个微分形式是闭的，如果$d\omega = 0$，是恰当的，如果$\omega = d\eta$（@def:dfm-closed，@def:dfm-exact）。恰当形式是闭的。每一个$1$-形式在$S^1$上是$c \, d\theta + df$，而$d\theta$不是恰当的（@prop:dfm-angle-form）。$S^2$的面积形式是闭的，霍普夫映射使其在$S^3$上成为恰当的（@prop:dfm-area-form-closed）。在一个以原点为中心的星形开集上，$\mathbb{R}^n$的每一个闭形式都是恰当的。
- 电场和磁场构成一个$2$-形式$F$在$\mathbb{R}^4$上。麦克斯韦方程是$dF = 0$（@prop:dfm-maxwell）和$d{\star}F = j$，而$dj = 0$是电荷守恒。在$\mathbb{R}^4$上，$F = dA$对一个势$A$成立，且在$A \mapsto A + df$下唯一。
- $T^*M$上的典范一形式$\lambda = \sum_i p_i \, dq^i$无需任何选择（@def:dfm-tautological-form）。形式$-d\lambda = \sum_i dq^i \wedge dp_i$是辛形式，即闭且非退化（@def:dfm-symplectic-form，@thm:dfm-symplectic-canonical）。
- 哈密顿向量场 $X_H$ 具有 $i_{X_H} \omega = dH$（@def:dfm-hamiltonian-field）。其流保持 $H$、$\omega$ 和体积 $\omega^n$（@thm:dfm-hamiltonian-flow）。摆动在 $T^*S^1$ 上以及 $S^2$ 的转动是例子。
- 由计算机可知，具有多项式系数的形式是從索引集到多项式的映射，具備楔乘與拉回（@alg:dfm-exterior-algebra），以及$d$、$i_X$和$\mathcal{L}_X$（@alg:dfm-d）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Lambda^k(V^*)$ | 兰兰所研究的反对称 $k$-张量空间在向量空间 $V$上的空间 | @sec:dfm-alternating |
| $\alpha \wedge \beta$ | 两个交替张量或两个微分形式的楔积 | @sec:dfm-alternating |
| $i_v$ | 切向量 $v$ 或向量场的内积 | @sec:dfm-alternating |
| $\Lambda^kT^*M$ | $M$的切空间上交错$k$张量丛 | @sec:dfm-forms |
| $\Omega^k(M)$ | 流形$M$上光滑$k$形式构成的向量空间 | @sec:dfm-forms |
| $F^*\omega$ | 兰兰由光滑映射$F$对微分形式$\omega$的拉回 | @sec:dfm-pullback |
| $d\omega$ | 微分形式的外微分 $\omega$ | @sec:dfm-exterior-derivative |
| $\mathcal{L}_X$ | 沿向量场的李导数 $X$ | @sec:dfm-cartan |
| $\star F$ | 刘维尔度量的霍奇星算子，作用于$2$形式$F$在$\mathbb{R}^4$上 | @sec:dfm-maxwell |
| $\lambda$ | 共切丛上的塔罗形式 | @sec:dfm-symplectic |
| $X_H$ | 函数的哈密顿向量场 $H$ | @sec:dfm-symplectic |
