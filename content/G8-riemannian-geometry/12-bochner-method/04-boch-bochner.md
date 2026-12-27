---
title: 博chner消失定理
---

## 定理

::: theorem thm:boch-bochner (博chner)
设$M$为一个维度为$n$的紧致连通黎曼流形，具有$\operatorname{Ric} \ge 0$，即对所有$v$有$\operatorname{Ric}(v, v) \ge 0$。

1. 每一个调和$1$形式都是平行的。因此$\dim \mathcal{H}^1(M) \le n$，且$b_1(M) \le n$。
2. 若$\operatorname{Ric}(v, v) > 0$对所有$v \ne 0$在$M$的某一点成立，则$\mathcal{H}^1(M) = 0$且$b_1(M) = 0$。
3. $b_1(M) = n$当且仅当$M$等距于平坦环面。
:::

第二部分是**博chner消失定理**。关于$\mathcal{H}^1$的陈述已完全证明。关于$b_1$的陈述使用了$b_1 = \dim \mathcal{H}^1$，以及所陈述的@thm:boch-hodge。

::: proof
1. 设$\omega$为调和的。对@eq:boch-formula积分。左边得到$0$，所以
$$ \int_M |\nabla\omega|^2 \, dV_g + \int_M \operatorname{Ric}(\omega^\sharp, \omega^\sharp) \, dV_g = 0 . $$ {#eq:boch-integral}
两个被积函数都是 $\ge 0$，因此两者都是 $0$，且 $\nabla\omega = 0$。连通的 $M$ 上的平行形式由其在一点的值确定。所以 $\omega \mapsto \omega_p$ 在 $\mathcal{H}^1(M)$ 上是单射的，且 $\dim \mathcal{H}^1(M) \le \dim T_p^*M = n$。

2. 设$p$为一点。第二个被积函数在$p$处为$0$，所以$\omega^\sharp_p = 0$。一个平行形式具有恒定长度。因此$\omega = 0$。

3. 在平直环面$b_1 = n$（@ex:boch-torus）上。反之，设$b_1(M) = n$。则存在$n$个独立的平行$1$-形式。它们在每一点均独立。经过常数变换后，它们在某一点正交归一，因而处处正交归一。因此，形式$\omega_i$和场$\omega_i^\sharp$构成平行正交归一框架，且$R = 0$。当$n = 1$时，流形是圆。当$n \ge 2$时，它是空间型流形，具有$k = 0$，且由@thm:scc-killing-hopf可知，存在一个覆盖$F \colon \mathbb{R}^n \to M$，它是局部等距映射，且$M$与$\mathbb{R}^n/\Gamma$等距。形式$F^*\omega_i$在$\mathbb{R}^n$上是平行的，因此具有常数系数。对于$\gamma \in \Gamma$、$\gamma(x) = Ax + b$，有$F \circ \gamma = F$，因而
$$ F^*\omega_i = \gamma^*F^*\omega_i = (F^*\omega_i) \circ A . $$ {#eq:boch-deck}
由于$n$形成的$F^*\omega_i$是基底，$A = 1$。因此$\Gamma$由平移构成。根据@thm:scc-bieberbach，它是一个晶格，且$M$是一个平坦的环面。
:::

与第7.6节比较。如果$\operatorname{Ric} > 0$处处成立，则@cor:svar-finite-group给出更多：$\pi_1(M)$是有限的，且$b_1 = 0$无需借助霍奇定理即可得出。新情况仅出现在$\operatorname{Ric} \ge 0$和$\operatorname{Ric} > 0$的一个点上。那里不存在统一的界$k > 0$。@fig:boch-bochner显示了八种情形。

::: figure fig:boch-bochner {fig=g8-boch-bochner width=1.0}
八种紧致流形的首个贝蒂数以及一个著名度量中$\operatorname{Ric}$的符号。条形图显示了$n$在@thm:boch-bochner成立时的界限。$K$是克莱因瓶，$HW$是哈恩策-温特流形，$\Sigma_2$是亏格为$2$的曲面，$N$是亏格为@ex:boch-nil的nil流形。当$dx$、$dy$和$\theta$正交时，$\operatorname{Ric}$在$N$上的特征值为$-\frac12$、$-\frac12$和$\frac12$。
:::

::: example ex:boch-list (八维流形)
- $S^3$和$\mathbb{R}P^2$具有$\operatorname{Ric} > 0$和$b_1 = 0$。
- $S^1 \times S^2$具有$\operatorname{Ric} \ge 0$和$b_1 = 1$。圆的形态$d\theta$是平行的。$\operatorname{Ric}$在其每一个点的方向上都是$0$，正如第二部分所要求的。
- 紧致平坦流形满足 $0 \le b_1 \le n$：$T^2$满足 $2$，克莱因瓶满足 $1$（@exr:drc-klein），哈恩泽-温特流形满足 $0$（@prop:scc-hantzsche-wendt）。所以 $b_1 = 0$ 并不意味着 $\operatorname{Ric} > 0$ 在某处成立。
- 满足$b_1 = 4 > 2$的$\Sigma_2$（具有$K = -1$）满足@ex:drc-genus。由@thm:boch-bochner可知，它没有满足$\operatorname{Ric} \ge 0$的度量。
:::

## 需要平行形式的流形

有时$b_1 \le n$成立，但仍不存在具有$\operatorname{Ric} \ge 0$的度量。

::: example ex:boch-nil (nil流形)
设$N = \Gamma \backslash \mathbb{R}^3$，其中$\mathbb{R}^3$具有 Heisenberg 群与$\Gamma = \mathbb{Z}^3$的乘积$(x, y, z)(x', y', z') = (x + x', y + y', z + z' + xy')$。立方体$[0, 1]^3$与每个轨道相交，所以$N$是紧的。左不变形式$dx$、$dy$和$\theta = dz - x \, dy$存在于$N$上，且$dx \wedge dy \wedge \theta$没有零点。所以$N$是可定向的。

*$b_1(N) = 2$。* 群$\pi_1(N) = \Gamma$由三个单位向量$a, b, c$生成，其中心包含$ab = bac$和$c$。同态$\Gamma \to \mathbb{R}$在换位子$c$上取值为$0$，而在$a$和$b$上的取值是自由的。由@prop:coh-h1-hom和@thm:drc-de-rham可得$b_1(N) = 2$。

*不存在满足$\operatorname{Ric} \ge 0$的度量。* 假设$N$存在这样的度量。由@thm:boch-hodge可知，存在两个线性无关的调和$1$-形式$\alpha$和$\beta$。由@thm:boch-bochner可知，它们都是平行的，因此在每一点都线性无关。定向流形的星算子与$\nabla$可交换，因为体积形式是平行的。所以$\star(\alpha \wedge \beta)$是平行的$1$-形式，并且是调和的。它不等于$0$，并且与$\alpha$和$\beta$正交。因此$b_1(N) \ge 3$，矛盾。
:::

同样的论证适用于任意维数为$3$的紧致连通定向$M$：当满足$\operatorname{Ric} \ge 0$时，数$b_1$只能是$0$、$1$或$3$。这里的关键是这些微分形式都是平行的。

::: check chk:boch-bochner
1. 问：$T^3$是否存在满足$\operatorname{Ric} \ge 0$而非平坦的度量？
2. 两个$S^1 \times S^2$的连通和具有$b_1 = 2$且可定向；它是否存在满足$\operatorname{Ric} \ge 0$的度量？
3. 第一部分在$M = \mathbb{R}^2$处为什么失效？
:::
