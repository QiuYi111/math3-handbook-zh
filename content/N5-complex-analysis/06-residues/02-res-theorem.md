---
title: 留数定理
---

柯西定理的一般形式（@thm:cint-general）指出，若闭链不绕区域内以外的任何点，则全纯函数沿该闭链的积分为$0$。若函数在区域内有孤立奇点，则每个奇点按闭链关于它的绕数贡献其留数。

## 定理

::: theorem thm:res-residue-theorem (留数定理) {lean="none: Mathlib has no residue theorem for cycles"}
设$U \subseteq \mathbb{C}$为开集，设$S = \{a_1, \dots, a_k\}$是$U$的一个有限子集，且$f$在$U \setminus S$上全纯。设$\Gamma$是$U \setminus S$中的一个环路，且对每个$w \notin U$有$n(\Gamma, w) = 0$。则
$$ \oint_\Gamma f(z) \, dz = 2\pi i \sum_{j=1}^{k} n(\Gamma, a_j) \operatorname{Res}(f, a_j) . $$ {#eq:res-residue-theorem}
:::

::: proof
设$P_j(z) = \sum_{n \ge 1} c^{(j)}_{-n} (z - a_j)^{-n}$为$f$在$a_j$处的主部（@def:laur-principal-part）。它是关于$\frac{1}{z - a_j}$的幂级数，对所有$z \ne a_j$收敛。因此$P_j$在$\mathbb{C} \setminus \{a_j\}$上全纯，且该级数在每个集合$|z - a_j| \ge \delta$（其中$\delta > 0$）上一致收敛。

在$U \setminus S$上设$g = f - P_1 - \dots - P_k$。在$a_j$附近，差$f - P_j$是$f$的洛朗级数的幂级数部分，其余$P_i$在$a_j$处全纯。因此$g$在每个$a_j$附近有界，由黎曼可去奇点定理（@thm:laur-riemann-removable），它可以延拓为$U$上的全纯函数。由@thm:cint-general，$\oint_\Gamma g \, dz = 0$。

还需分别积分每个$P_j$。迹$\Gamma^*$是紧集，且不含$a_j$，所以它位于某个满足$|z - a_j| \ge \delta$的集合中。我们可以逐项积分（@prop:cint-uniform-limit）。当$n \ge 2$时，函数$(z - a_j)^{-n}$在$\mathbb{C} \setminus \{a_j\}$上有原函数$\frac{(z - a_j)^{1-n}}{1 - n}$，它沿每条闭曲线的积分为$0$（@thm:cint-primitive-integral）。当$n = 1$时，由@def:cint-index，积分为$2\pi i \, n(\Gamma, a_j)$。因此$\oint_\Gamma P_j \, dz = 2\pi i \, n(\Gamma, a_j) \, c^{(j)}_{-1}$，对$j$求和得@eq:res-residue-theorem。
:::

我们称@thm:res-residue-theorem为**留数定理**。在多数应用中，$\Gamma$是一个圆、矩形的边界或其他闭曲线，它绕有界区域$D$逆时针一周，且$\bar D \subseteq U$。于是，对$a \in D$有$n(\Gamma, a) = 1$，对$a \notin \bar D$有$0$，而@eq:res-residue-theorem变成
$$ \oint_\Gamma f(z) \, dz = 2\pi i \sum_{a_j \in D} \operatorname{Res}(f, a_j) . $$ {#eq:res-inside}

::: example ex:res-three-poles (圆内有两只极点，圆外有一只)
设$f(z) = \frac{1}{z(z - 1)(z - 3)}$和$\Gamma = C(0, 2)$。极点$0$和$1$在内部，$3$在外部。由@eq:res-simple-pole得$\operatorname{Res}(f, 0) = \frac{1}{(-1)(-3)} = \frac13$和$\operatorname{Res}(f, 1) = \frac{1}{1 \cdot (-2)} = -\frac12$。因此$\oint_{C(0, 2)} f \, dz = 2\pi i \big( \frac13 - \frac12 \big) = -\frac{\pi i}{3}$。
:::

第四章的积分公式是一个特例。若$f$在$U$上全纯且$w \in U \setminus \Gamma^*$，则$\frac{f(z)}{z - w}$在$w$处至多有一阶极点，留数为$f(w)$，由@eq:res-residue-theorem得$n(\Gamma, w) f(w) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(z)}{z - w} \, dz$，即@thm:cif-general-formula。上面的证明只用了第三章，没有用到这个公式，所以这两个结果互不依赖。@exr:res-prove-residue-theorem用很小的圆给出了第二种证明。

## 球面上的留数

::: theorem thm:res-sphere-sum (所有留数之和) {lean="none: rests on thm:res-residue-theorem"}
设$f$在$\mathbb{C}$上除点$a_1, \dots, a_k$外全纯。则
$$ \sum_{j=1}^{k} \operatorname{Res}(f, a_j) + \operatorname{Res}(f, \infty) = 0 . $$ {#eq:res-sphere-sum}
:::

::: proof
取 $\rho > \max_j |a_j|$。圆 $C(0, \rho)$ 关于每个 $a_j$ 有索引 $1$，且 $U = \mathbb{C}$ 没有外部点。由 @thm:res-residue-theorem，得 $\oint_{C(0, \rho)} f \, dz = 2\pi i \sum_j \operatorname{Res}(f, a_j)$。由 @eq:res-residue-infinity，相同的积分是 $-2\pi i \operatorname{Res}(f, \infty)$。
:::

在第一章所述的扩充复平面上，点$\infty$是额外的一个点，定理指出所有留数之和为$0$。有理函数$P/Q$具有$\deg Q \ge \deg P + 2$，其在$\infty$处的留数为$0$，因此其有限极点处的留数之和为$0$。对于$\frac{1}{1 + z^4}$，该值为$-\frac14 (a_0 + a_1 + a_2 + a_3) = 0$，因为$z^4 + 1$的四个根之和为$0$。

该定理还用一个留数替代了许多留数。考虑
$$ \oint_{C(0, 2)} \frac{dz}{(z^5 - 1)(z - 3)} . $$
五个单位根位于圆内，$3$位于圆外。分母的次数是$6$，所以$\infty$处的留数是$0$。由@eq:res-sphere-sum可知，五个位于圆内的留数之和为$-\operatorname{Res}(f, 3) = -\frac{1}{3^5 - 1} = -\frac{1}{242}$，积分值为$-\frac{2\pi i}{242} = -\frac{\pi i}{121}$。

留数也用于部分分式。设$R = \frac{P}{Q}$，其中$\deg P < \deg Q$，且$Q$的零点$a_1, \dots, a_n$为单零点。在$a_j$附近，函数$R(z) - \frac{\operatorname{Res}(R, a_j)}{z - a_j}$有界，由@prop:res-simple-pole可知。因此，该有理函数
$$ D(z) = R(z) - \sum_{j=1}^{n} \frac{\operatorname{Res}(R, a_j)}{z - a_j} $$
没有极点，所以它是一个多项式。当 $z \to \infty$ 时，它趋于 $0$，因此 $D = 0$。这证明了公式
$$ \frac{P(z)}{Q(z)} = \sum_{j=1}^{n} \frac{P(a_j)}{Q'(a_j)} \cdot \frac{1}{z - a_j} , $$ {#eq:res-partial-fractions}
这是 N1（@thm:partial-fractions）的复数形式的部分分式。系数来自每次单独求值，无需解线性方程组。

::: example ex:res-partial-fractions (两种分解方式)
对于$\frac{1}{z^2 - 1}$，在$a = \pm 1$处的值$\frac{1}{2a}$给出
$$ \frac{1}{z^2 - 1} = \frac12 \cdot \frac{1}{z - 1} - \frac12 \cdot \frac{1}{z + 1} . $$
对于$\frac{1}{1 + z^4}$，@ex:res-quartic的留数给出$\frac{1}{1 + z^4} = -\frac14 \sum_{k=0}^{3} \frac{a_k}{z - a_k}$，其中$a_k = e^{i\pi(2k+1)/4}$。如果把$a_k$与$\bar a_k$的项相加，就得到 N1 的实分解，即分解为两个二次因式。
:::

::: check chk:res-theorem
1. 计算 $\oint_{C(0, 2)} \frac{dz}{z^2 + 1}$。
2. 计算 $\oint_{C(0, 1)} \frac{dz}{\sin z}$。
3. 求$\operatorname{Res}(\frac{z^2}{z^3 + 1}, \infty)$，并由此求出$\frac{z^2}{z^3 + 1}$在三个极点处的留数之和。
:::
