---
title: 数域的凸体
---

要找$\mathfrak{a}$中范数较小的元素，我们需要在$\mathbb{R}^n$中取一个凸对称集，使函数@eq:geon-norm的值较小。对于虚二次域，满足$\lvert\operatorname{N}\rvert \leq c$的全体点构成一个圆盘。对于次数为$n \geq 2$的其他域，该集不是凸的。对于$\mathbb{Q}(\sqrt2)$，该集是四条双曲线之间的区域。因此我们在此区域内取一个凸集。有两种选择是有用的。

## 每个嵌入的一个界

第一组对每个嵌入各有一个界。

::: proposition prop:geon-box (有给定边界的元素)
设$\mathfrak{a}$是$\mathcal{O}_K$的一个非零理想，设$c_1, \dots, c_{r_1+r_2}$是正数，且
$$ \prod_{i=1}^{r_1} c_i \cdot \prod_{i=r_1+1}^{r_1+r_2} c_i^2 \;\geq\; \Bigl( \frac2\pi \Bigr)^{r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} . $$
则存在$\alpha \in \mathfrak{a}$、$\alpha \neq 0$，使得对每个$i = 1, \dots, r_1 + r_2$都有$\lvert\sigma_i(\alpha)\rvert \leq c_i$。
:::

::: proof
满足$\lvert x_i \rvert \leq c_i$和$\lvert z_k \rvert \leq c_{r_1+k}$的点的集合是若干区间与圆盘的乘积。它是紧的、凸的且对称的，体积为
$$ \prod_{i=1}^{r_1} 2c_i \cdot \prod_{i=r_1+1}^{r_1+r_2} \pi c_i^2 \;\geq\; 2^{r_1}\pi^{r_2}\Bigl( \frac2\pi \Bigr)^{r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} = 2^{r_1+r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} . $$
由@thm:geon-covolume可知，最后的数等于$2^{r_1+2r_2}\operatorname{covol}(j_K(\mathfrak{a})) = 2^n\operatorname{covol}(j_K(\mathfrak{a}))$。因此@cor:geon-compact给出该元素。
:::

::: lean prop:geon-box
:::

该元素的范数的绝对值至多为$\prod c_i \prod c_i^2$，所以用最小的乘积得到$\lvert\operatorname{N}(\alpha)\rvert \leq (2/\pi)^{r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a}$。这已经是我们需要的那类界。但盒子可以在一个方向上长、在其他方向上扁。@sec:geon-hermite利用了这一自由。

## 求范数的最佳区域

第二组给出范数的更好的界。对$t > 0$，设
$$ B_{r_1,r_2}(t) = \Bigl\{ (x_1, \dots, x_{r_1}, z_1, \dots, z_{r_2}) \in \mathbb{R}^n : \sum_{i=1}^{r_1}\lvert x_i \rvert + 2\sum_{k=1}^{r_2}\lvert z_k \rvert \leq t \Bigr\} . $$ {#eq:geon-body}
出现因子$2$，是因为一个复坐标代表两个嵌入。对点$j_K(\alpha)$，$\sum\lvert\sigma(\alpha)\rvert$是对所有$n$个嵌入$\sigma$求和。对$\mathbb{Q}(\sqrt2)$，该区域是@fig:geon-real-field的平方；对$\mathbb{Q}(\sqrt{-5})$，它是半径为$t/2$的圆盘；对$\mathbb{Q}(\sqrt[3]2)$，它是双锥（@fig:geon-body）。

::: figure fig:geon-body {fig=t2-geon-body width=0.37}
对只有一个实嵌入的三次域，$\mathbb{R} \times \mathbb{C}$中的区域$\lvert x \rvert + 2\lvert z \rvert \leq t$。它是以同一圆盘（半径$t/2$）为底的两个圆锥，每个高$t$。其体积为$2 \cdot \frac13 \cdot \pi\frac{t^2}{4} \cdot t = \frac{\pi t^3}{6}$，如@lem:geon-volume所述。
:::

::: lemma lem:geon-volume (区域$B_{r_1,r_2}(t)$)
设 $r_1, r_2 \geq 0$ 和 $n = r_1 + 2r_2 \geq 1$。

1. 区域$B_{r_1,r_2}(t)$是紧的、凸的且对称的，其体积为
$$ v(B_{r_1,r_2}(t)) = 2^{r_1}\Bigl( \frac\pi2 \Bigr)^{r_2}\frac{t^n}{n!} . $$
2. 区域中每一点都满足$\lvert x_1 \cdots x_{r_1} \rvert \, \lvert z_1 \rvert^2 \cdots \lvert z_{r_2} \rvert^2 \leq (t/n)^n$。
:::

::: proof
1. 函数$h(x, z) = \sum\lvert x_i \rvert + 2\sum\lvert z_k \rvert$连续，$h(-p) = h(p)$，且由三角不等式，对$0 \leq s \leq 1$有$h(sp + (1 - s)q) \leq s\,h(p) + (1 - s)h(q)$。因此集合$h \leq t$是闭的、对称的且凸的。它有界，因为每个坐标的绝对值至多为$t$。体积通过对$r_1 + r_2$作归纳，每次一个坐标来计算。实坐标$x$满足$\lvert x \rvert \leq t$时，留下的是同类型的区域，只是以$t - \lvert x \rvert$代替$t$。所以
$$ v(B_{r_1+1,r_2}(t)) = \int_{-t}^{t} v(B_{r_1,r_2}(t - \lvert x \rvert)) \, dx . $$ {#eq:geon-volume-step}
当复坐标$z$满足$\lvert z \rvert \leq t/2$时，留下$t - 2\lvert z \rvert$。在极坐标中取$\lvert z \rvert = \rho$，
$$ v(B_{r_1,r_2+1}(t)) = \int_0^{t/2} v(B_{r_1,r_2}(t - 2\rho)) \cdot 2\pi\rho \, d\rho . $$ {#eq:geon-volume-complex}
由归纳法，积分下的体积是$t - \lvert x \rvert$与$t - 2\rho$的幂，带有已知因子。第一步把因子乘以$2$，并把$t^n/n!$换成$t^{n+1}/(n+1)!$。第二步把因子乘以$\frac\pi2$，并把$t^n/n!$换成$t^{n+2}/(n+2)!$。归纳的起点和两个积分见@exr:geon-volume。
2. 设$y_1, \dots, y_n$为各数$\lvert x_1 \rvert, \dots, \lvert x_{r_1} \rvert$以及每个$\lvert z_k \rvert$的两倍。它们的和至多为$t$，我们要证$y_1 \cdots y_n \leq (t/n)^n$。由$1 + u \leq e^u$取$u = ny_i/t - 1$，得$ny_i/t \leq e^{ny_i/t - 1}$。对所有$i$的乘积是
$$ \Bigl( \frac nt \Bigr)^n y_1 \cdots y_n \leq e^{(n/t)\sum y_i - n} \leq e^0 = 1 . $$
:::

::: lean lem:geon-volume
:::

第二部分是几何平均与算术平均之间的不等式。只有当所有$y_i$都等于$t/n$时，才成立等号。

区域比盒子好吗？对$r_2 = 0$，区域$\lvert x_1 \cdots x_n \rvert \leq c$内最大的盒子体积为$2^nc$。区域$B_{n,0}(t)$在$(t/n)^n = c$时体积为$2^nc \cdot n^n/n!$。它多出因子$n^n/n!$，在$n = 2$时为$2$，在$n = 3$时为$4.5$，在$n = 4$时为$10.6\ldots$。

::: check chk:geon-bodies
1. 由引理计算$B_{1,1}(t)$的体积，并与双锥比较。
2. 对哪个$t$，$B_{2,0}(t)$的体积等于$K = \mathbb{Q}(\sqrt{10})$时的$4\operatorname{covol}(j_K(\mathcal{O}_K))$？该区域包含$\mathcal{O}_K$中的哪些元素？
3. 设$K = \mathbb{Q}(\sqrt2)$。用@prop:geon-box取$c_1 = 10$，求$\mathcal{O}_K$中某个满足$\lvert\alpha\rvert \leq 10$的$\alpha \neq 0$的共轭的一个界。给出这样的$\alpha$。
:::
