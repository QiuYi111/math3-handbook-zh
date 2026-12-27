---
title: 大集合填满空间
---

球面上满足$\{ \xi_1 \le 0 \}$的那一半（在$\mathbb{R}^{1000}$中）测度为$\frac12$。由@prop:cms-cap，满足$\xi_1 \le \frac1{10}$的点的测度超过$0.99$。所以这一半及其附近的点几乎就是全部。那么，测度占一半的集合都有这个性质吗？

::: definition def:cms-concentration-function (集中函数) {lean="none: a new definition of the handbook, not in Mathlib"}
设$(T, d)$是度量空间，其博雷尔集上有概率测度$\mu$。非空集合$A \subseteq T$的开$t$-邻域是$A_t = \{ x \in T : d(x, A) < t \}$。$(T, d, \mu)$的**集中函数**是
$$ \alpha(t) = \sup \big\{ 1 - \mu(A_t) : A \subseteq T \text{ is a Borel set with } \mu(A) \ge \tfrac12 \big\} \qquad (t > 0) . $$ {#eq:cms-alpha}
:::

一个至少占一半测度的集合，其$t$-邻域之外的测度至多为$\alpha(t)$。函数$\alpha$不增，且不超过$\frac12$。@fig:cms-function展示了平面上的一个集合及其两个邻域（高斯测度）。

::: figure fig:cms-function {fig=p8-cms-function width=0.62}
平面上的集合$A$，带有$\gamma^2(A) = 0.50$（深色）及其邻域$A_{1/2}$和$A_1$。它们的测度分别为$0.83$和$0.95$。我们按分布$\gamma^2$画了$400$个点；图外的点省略了。
:::

本章的空间都成族出现，每个维度$n$对应一个空间。当$t$相对于两个典型点之间的距离很小时，$\alpha(t)$已经接近$0$，我们称其为**测度的集中**。在球面上，两个典型点的距离接近$\sqrt2$，我们将得到$\alpha(t) \le 2e^{-cnt^2}$。在高斯空间中，典型距离接近$\sqrt{2n}$，我们将得到$\alpha(t) \le 2e^{-ct^2}$，其中$c$不依赖于$n$。

## 从集合到函数，再回到集合

集中现象有用的形式是关于函数的。记$Mf$为$f$在$\mu$下的中位数，于是$\mu(f \le Mf) \ge \frac12$和$\mu(f \ge Mf) \ge \frac12$。

::: proposition prop:cms-equivalence (集合与利普希茨函数) {lean="none: a new tie, planned for this chapter"}
设$\alpha$为$(T, d, \mu)$的浓度函数，且设$t > 0$。

1. 对于每个$1$-利普希茨$f : T \to \mathbb{R}$和每个中位数$Mf$的$f$，
$$ \mu(f \ge Mf + t) \le \alpha(t) , \qquad \mu(f \le Mf - t) \le \alpha(t) , \qquad \mu(\lvert f - Mf \rvert \ge t) \le 2\alpha(t) . $$ {#eq:cms-median-tail}
2. 令$\beta \ge 0$为一个数，使得对每个$1$-Lipschitz 的$f$以及$f$的每个中位数$Mf$，都有$\mu(f \ge Mf + t) \le \beta$。则$\alpha(t) \le \beta$。
:::

对于函数$f$，我们使用集合$\{ f \le Mf \}$；对于集合$A$，使用它到$A$的距离。

::: proof
1. 集合$A = \{ f \le Mf \}$的测度至少为$\frac12$。若$x \in A_t$，则存在$y \in A$，使得$d(x, y) < t$，所以$f(x) \le f(y) + d(x, y) < Mf + t$。因此$\{ f \ge Mf + t \}$与$A_t$不相交。函数$-f$的中位数是$-Mf$，这给出下尾部分。双边集合是两者的并集。@exr:cms-sets-functions要求补充细节，并给出一个$L$-利普希茨函数。

2. 设$\mu(A) \ge \frac12$。函数$f(x) = d(x, A)$是$1$-利普希茨的，因为$d(x, a) \le d(x, y) + d(y, a)$对每个$a \in A$成立。它在$A$上取值为$0$，且处处非负，所以$0$是中位数。集合$\{ f \ge t \}$是$A_t$的补集。因此$1 - \mu(A_t) = \mu(f \ge 0 + t) \le \beta$。对$A$取上确界。
:::

所以$\alpha(t)$是$\mu(f \ge Mf + t)$在$1$-利普希茨函数$f$及其所有中位数上的上确界。

## 用均值代替中位数

中位数适合集合，但用指数矩的证明给出的是均值。我们可以把两者互换，只在指数中损失一个常数因子。

::: lemma lem:cms-median-mean (中位数与均值) {lean="none: a new tie, planned for this chapter"}
设$Y$为一个随机变量，设$K > 0$。

1. 假设$\mathbb{P}(\lvert Y - m \rvert \ge t) \le 2e^{-t^2/K^2}$对某些$m \in \mathbb{R}$及所有$t \ge 0$成立。则$Y$可积，$\lvert \mathbb{E} Y - m \rvert \le \sqrt\pi \, K$，且对所有$t \ge 0$有$\mathbb{P}(\lvert Y - \mathbb{E} Y \rvert \ge t) \le 2e^{-t^2/(12K^2)}$。
2. 假设$Y$可积，且对所有$t \ge 0$有$\mathbb{P}(\lvert Y - \mathbb{E} Y \rvert \ge t) \le 2e^{-t^2/K^2}$。则$Y$的每一个中位数$m$都有$\lvert m - \mathbb{E} Y \rvert \le K \sqrt{\log 4}$，且对所有$t \ge 0$有$\mathbb{P}(\lvert Y - m \rvert \ge t) \le 2e^{-t^2/(10K^2)}$。
:::

这些假设给出了$\psi_2$范数的界，三角不等式则移动中心。@exr:cms-median-mean给出了步骤。

::: check chk:cms-function
1. 计算$\alpha(t)$：空间有两个点，两点距离为$1$，每点的测度为$\frac12$。
2. 设$f$是$L$-利普希茨函数，且$L > 0$。对$\mu(f \ge Mf + t)$能得到什么界？
3. 命题的第一部分对常值函数说明了什么？
:::
