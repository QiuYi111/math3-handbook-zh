---
title: 完全统计量
---

一个充分统计量可以含有一部分，其分布不依赖于$\theta$。在@ex:smod-uniform-interval的均匀分布族中，极差$R = X_{(n)} - X_{(1)}$是极小充分统计量的函数，且其分布对每一个$\theta$都相同。对于$n \ge 2$，差值$R - E_\theta R$是统计量的函数，对所有$\theta$，其均值均为$0$，且它不恒等于$0$。完备统计量不存在这样的函数。

::: definition def:smod-complete (完备且有界完备)
设$T$为取值于可测空间$\mathcal{T}$的统计量。若对每个可测函数$\varphi \colon \mathcal{T} \to \mathbb{R}$，由$E_\theta \lvert \varphi(T) \rvert < \infty$对所有$\theta$成立可推出该函数几乎处处为0，则称该统计量对该模型是完备的。
$$ E_\theta \, \varphi(T) = 0 \ \text{ for all } \theta \quad \text{implies} \quad \varphi(T) = 0 \ P_\theta\text{-almost surely for all } \theta . $$ {#eq:smod-complete}
若@eq:smod-complete对每个有界可测函数$\varphi$都成立，则称它为**有界完备统计量**。
:::

若$T$是完备的，则$T$的两个函数只要对所有$\theta$均值相同，就几乎必然相等。第三章基于这一事实构造最佳无偏估计量。

## 参数集的内部非空的分布族

::: lemma lem:smod-laplace (一个开集上的变换) {lean="none: Mathlib has MeasureTheory.Measure.ext_of_complexMGF_eq only on the line"}
设$\nu_1$和$\nu_2$是$\mathbb{R}^k$的博雷尔集上的测度，且$O \subseteq \mathbb{R}^k$是非空开集。若
$$ \int e^{\langle \eta, t \rangle} \, \nu_1(dt) = \int e^{\langle \eta, t \rangle} \, \nu_2(dt) < \infty \qquad \text{for all } \eta \in O , $$
则$\nu_1 = \nu_2$。
:::

::: proof
选取$\eta_0 \in O$和$r > 0$，使$\eta_0 + u \in O$对所有$\lvert u \rvert < r$成立。设$c$为积分在$\eta_0$处的公共值。若$c = 0$，则两个测度都为$0$。否则，$Q_i(dt) = \frac1c e^{\langle \eta_0, t \rangle} \nu_i(dt)$都是概率测度，且
$$ \int e^{\langle u, t \rangle} \, Q_1(dt) = \int e^{\langle u, t \rangle} \, Q_2(dt) < \infty \qquad (\lvert u \rvert < r) . $$ {#eq:smod-tilt}
任取$\mathbb{R}^k$中的$u \ne 0$，考察实变量$\langle u, t \rangle$在$Q_1$和$Q_2$下的情形。由@eq:smod-tilt可知，它的两个矩母函数在满足$\lvert s \rvert < r/\lvert u \rvert$的每个$s$处都有限且相等。由@prop:chf-mgf-uniqueness可知，$\langle u, t \rangle$的两个分布相同。因此，它们的特征函数在$1$处相等，即$\int e^{\mathrm{i}\langle u, t \rangle} dQ_1 = \int e^{\mathrm{i}\langle u, t \rangle} dQ_2$。这对每个$u$都成立，故由@prop:chf-vector-uniqueness得$Q_1 = Q_2$。密度$\frac1c e^{\langle \eta_0, t \rangle}$为正，所以$\nu_1 = \nu_2$。
:::

::: theorem thm:smod-full-rank-complete (指数族中的完备性) {lean="none: Mathlib has no complete statistics"}
设$\{P_\eta : \eta \in \Xi_0\}$为如@def:smod-exponential所述的指数族，且$\Xi_0$包含一个非空开集$O$。则统计量$T$是完备的。
:::

::: proof
设 $E_\eta \varphi(T) = 0$对所有 $\eta \in \Xi_0$成立，且设 $\varphi^+$和 $\varphi^-$分别为 $\varphi$的正部和负部。在 $\mathbb{R}^k$上定义测度由 $\nu_\pm(B) = \int \varphi^\pm(T) \, \mathbf{1}\{T \in B\} \, h \, d\mu$给出。对 $\eta \in O$
$$ \int e^{\langle \eta, t \rangle} \, \nu_+(dt) - \int e^{\langle \eta, t \rangle} \, \nu_-(dt) = e^{A(\eta)} E_\eta \varphi(T) = 0 , $$
且两个积分都是有限的，因为$E_\eta \lvert \varphi(T) \rvert < \infty$。所以$\nu_+ = \nu_-$由@lem:smod-laplace得出。但$\nu_-$在$\{\varphi > 0\}$上是$0$，而$\nu_+$在其补集上是$0$。因此两者都是$0$，且$\varphi(T) = 0$在某个测度为$\int_N h \, d\mu = 0$的集合$N$之外成立，该集合对每一个$P_\eta$都是零测集。
:::

所以对于泊松分布、二项分布或指数分布的样本，其和是完备的，而$\big( \sum_i X_i, \sum_i X_i^2 \big)$在两个参数均未知的正态分布情况下也是完备的。

## 完备蕴含极小充分

::: theorem thm:smod-bahadur (巴哈杜尔) {lean="none: Mathlib has no sufficient statistics"}
设$T$为取值于$\mathbb{R}^k$的统计量。若$T$是充分且有界完备的，则$T$是最小充分的。
:::

::: proof
设$U$为充分统计量，$Y = J(T)$，其中$J$由@lem:smod-one-number给出，因此$0 < Y < 1$。由于$U$充分，对所有$\theta$，$a(U) = E_\theta(Y \mid U)$都是$a$的函数，即$J(T)$关于$U$的核的积分。由于$T$充分，对所有$\theta$，$b(T) = E_\theta(a(U) \mid T)$都是$b$的函数。于是
$$ E_\theta \big( b(T) - J(T) \big) = E_\theta \, a(U) - E_\theta Y = 0 \qquad \text{for all } \theta . $$
函数$b - J$有界，所以几乎必然有$b(T) = J(T) = Y$。用两种方法计算$E_\theta(Y a(U))$：先以$U$为条件，再以$T$为条件：
$$ E_\theta(Y a(U)) = E_\theta(a(U)^2) , \qquad E_\theta(Y a(U)) = E_\theta(Y b(T)) = E_\theta(Y^2) . $$
因此$E_\theta (Y - a(U))^2 = E_\theta Y^2 - 2 E_\theta(Y a(U)) + E_\theta(a(U)^2) = 0$，所以在每个$P_\theta$下几乎必然有$Y = a(U)$。于是$T = L(Y) = L(a(U))$，其中把同一引理中的映射$L$在$(0, 1)$之外取为$0$。所以$T$是$U$的函数。
:::

这是**巴达乌定理**。其逆命题不成立。

::: example ex:smod-minimal-not-complete (极小充分但不有界完备)
由@ex:smod-normal-curve可知，数对$\big( \sum_i X_i, \sum_i X_i^2 \big)$是$N(\theta, \theta^2)$在$\theta > 0$且$n \ge 2$时的极小充分统计量。我们有$E_\theta \sum_i X_i^2 = 2n\theta^2$和$E_\theta \big( \sum_i X_i \big)^2 = n\theta^2 + n^2\theta^2$。因此，$(n + 1) \sum_i X_i^2 - 2 \big( \sum_i X_i \big)^2$对所有$\theta$的均值都是$0$，该数对不完备。此函数无界。但设
$$ V = \frac{\big( \sum_i X_i \big)^2}{\sum_i X_i^2} , \qquad 0 \le V \le n . $$
借助$Z_i$由$N(1, 1)$写出$X_i = \theta Z_i$。因子$\theta$在$V$中约去，所以$V$的分布不依赖于$\theta$。函数$V - E V$有界，均值为$0$，且不恒等于$0$。因此该数对连有界完备都不是。
:::

## 具有密度的所有定律

::: theorem thm:smod-order-complete (有序样本是完整的) {lean="none: Mathlib has no complete statistics"}
设$\mathcal{P}$是$\mathbb{R}$上的一族规律，都有关于勒贝格测度的密度。假设$\mathcal{P}$包含每个这样的规律$Q_\eta$，$\eta \in \mathbb{R}^n$，其密度正比于
$$ \exp\big( \eta_1 x + \eta_2 x^2 + \cdots + \eta_n x^n - x^{2n} \big) . $$ {#eq:smod-power-family}
从$\mathcal{P}$中未知规律抽取容量为$n$的样本时，次序样本是充分且完备的。
:::

::: proof
由@ex:smod-ordered可知它充分。对每个$\eta$，@eq:smod-power-family中的函数可积，因为$x^{2n}$比其余各项增长得快。因此，来自规律$Q_\eta$的样本构成指数族，参数集为$\mathbb{R}^n$，统计量为$W = (W_1, \ldots, W_n)$，其中$W_j = \sum_i x_i^j$。由@thm:smod-full-rank-complete可知，$W$对它完备。

*幂和确定次序样本。* 设$P(z) = \prod_{i=1}^n (1 - x_i z) = \sum_{j=0}^n c_j z^j$。当$\lvert z \rvert$很小时，几何级数给出
$$ \frac{P'(z)}{P(z)} = -\sum_{i=1}^n \frac{x_i}{1 - x_i z} = -\sum_{j \ge 1} W_j \, z^{j - 1} . $$
乘以$P(z)$并比较$z^{j-1}$的系数：$c_0 = 1$，且对$1 \le j \le n$，有$j c_j = -\sum_{i=1}^{j} W_i \, c_{j-i}$。因此$W$依次确定$c_1, \ldots, c_n$，从而确定$P$。$P$的零点就是满足$x_i \ne 0$的数$1/x_i$，计重数，其余的$x_i$为$0$。所以，从次序样本到$W$的连续映射在闭集$\{x_1 \le \cdots \le x_n\}$上是一一的；由@lem:smod-inverse可知，次序样本等于$G(W)$，其中$G$可测。

现设$\varphi$是次序样本的函数，对所有$\mathcal{P}$中的规律，它的均值都是$0$。在规律$Q_\eta$下，该函数为$\varphi(G(W))$，且$W$完备。因此，使$\varphi$不等于$0$的样本集$N \subseteq \mathbb{R}^n$对$Q_\eta$是零测集。从$Q_\eta$抽取的样本的联合密度在$\mathbb{R}^n$上为正，所以$N$的勒贝格测度为$0$。$\mathcal{P}$中的每个规律都有密度，因此$N$对$\mathcal{P}$中的每个规律都是零测集。
:::

该定理对所有有密度的规律成立，也对所有有密度且矩有限的规律成立。

::: check chk:smod-completeness
1. 设$X$取值$-1, 0, 1$的概率为$\theta, 1 - 2\theta, \theta$，对于$0 < \theta < \frac12$。$X$是否完备？$\lvert X \rvert$是否完备？
2. @thm:smod-bahadur的证明在哪里用了$T$的充分性，又在哪里用了$U$的充分性？
3. 当$n = 2$时，由$W_1 = 3$和$W_2 = 5$，用多项式$P$求出$x_1 \le x_2$。
:::
