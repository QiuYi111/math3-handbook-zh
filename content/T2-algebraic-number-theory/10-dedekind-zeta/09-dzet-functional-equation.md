---
title: 整个平面
---

我们的证明只用到$\zeta_K(s)$在$\operatorname{Re} s > 1 - \frac1n$上。该函数在整个平面上存在，并且具有对称性。本节陈述一些事实和一个猜想，但不予证明。本卷后续内容不依赖这些事实。

## 函数方程

对于具有签名$(r_1, r_2)$的数域$K$，设
$$ \Lambda_K(s) = \lvert d_K\rvert^{s/2}\bigl(\pi^{-s/2}\,\Gamma(\tfrac s2)\bigr)^{r_1}\bigl((2\pi)^{-s}\,\Gamma(s)\bigr)^{r_2}\,\zeta_K(s) . $$
每个实嵌入对应一个因子，每对复嵌入对应一个因子。

::: theorem thm:dzet-functional-equation (海克尔) {lean="none: the functional equation of the Dedekind zeta function needs the theta function argument of Hecke, which Mathlib does not have"}
函数$\zeta_K$可延拓为在$\mathbb{C} \setminus \{1\}$上的全纯函数，且
$$ \Lambda_K(s) = \Lambda_K(1 - s) . $$ {#eq:dzet-functional-equation}
:::

我们不证明这个定理 [@hecke1917; @neukirch1999]。对于 $K = \mathbb{Q}$，它是 $\zeta(s)$的函数方程。该方程将位于 $s = 1$的极点移动到点 $s = 0$，在该点，类数公式呈现出最简洁的形式。

::: example ex:dzet-at-zero (在$s = 0$处的公式)
设$s \to 0$。由@eq:dzet-functional-equation及在$1$处的留数，结合$\Gamma(\frac12) = \sqrt\pi$，
$$ \Lambda_K(s) \sim \lvert d_K\rvert^{1/2}(2\pi)^{-r_2} \cdot \frac{h_K\kappa_K}{-s} = -\frac{2^{r_1}h_KR_K}{w_K} \cdot \frac1s . $$
另一方面，$\Gamma(\frac s2) \sim \frac2s$且$\Gamma(s) \sim \frac1s$，所以$\Lambda_K(s) \sim 2^{r_1}s^{-r_1-r_2}\zeta_K(s)$。因此
$$ \zeta_K(s) \sim -\frac{h_KR_K}{w_K}\,s^{r_1+r_2-1} . $$ {#eq:dzet-at-zero}
判别式以及所有$\pi$的幂次都消失了。零点的阶是单位群的秩。对于$K = \mathbb{Q}$我们得到$\zeta(0) = -\frac12$。
:::

## 其他整数处的值

::: example ex:dzet-value-two ($2$处$\mathbb{Q}(\sqrt5)$的值)
这里$\zeta_K(2) = \zeta(2)L(2, \chi_5)$，其中$\zeta(2) = \pi^2/6$。我们不加证明地使用一个级数：对于$0 \leq x \leq 1$，$\cos(2\pi mx)/m^2$关于$m \geq 1$的和为$\pi^2(x^2 - x + \frac16)$。如同@thm:dzet-finite-formula的证明，高斯和给出
$$ \sqrt5\,L(2, \chi_5) = \sum_{a=1}^{4}\chi_5(a)\,\pi^2\left(\frac{a^2}{25} - \frac a5 + \frac16\right) = \frac{4\pi^2}{25} . $$
因此 $\zeta_K(2) = \frac{\pi^2}{6} \cdot \frac{4\pi^2}{25\sqrt5} = \frac{2\pi^4}{75\sqrt5} = 1.1616\ldots$。函数方程将其化为有理数，$\zeta_K(-1) = \frac{1}{30}$。
:::

## 零点与$h_KR_K$的大小

由欧拉乘积可知，$\zeta_K$在$\operatorname{Re} s > 1$的区域内没有零点。*广义黎曼猜想*是如下猜想：对每个数域$K$，$\zeta_K$的每个满足$0 < \operatorname{Re} s < 1$的零点$s$都满足$\operatorname{Re} s = \frac12$。即使在$K = \mathbb{Q}$的情形，它仍是未解决的问题。类群计算程序会用到它（第6章）。

类数公式将$h_KR_K$与$\sqrt{\lvert d_K\rvert}$进行比较。余数是二者的商，差一个$w_K$因子和$2$与$\pi$的幂；在下面的条件下，它的对数相对于$\log\sqrt{\lvert d_K\rvert}$很小[@brauer1947a]。

::: theorem thm:dzet-brauer-siegel (Brauer 与西格尔) {lean="none: Mathlib does not have the theorem of Brauer and Siegel"}
设$K_1, K_2, \dots$是$\mathbb{Q}$的伽罗瓦扩张，次数为$n_i$，判别式为$d_i$，且满足$n_i/\log\lvert d_i\rvert \to 0$。则
$$ \frac{\log(h_{K_i}R_{K_i})}{\log\sqrt{\lvert d_i\rvert}} \longrightarrow 1 . $$
:::

这一点也未加证明。对于虚二次域，$R_K = 1$，该定理说明$h(d)$的增长大约像$\sqrt{\lvert d\rvert}$。这就是@sec:qfld-euler中的西格尔定理。对于实二次域，该定理只给出$h\log\varepsilon$的信息。它没有回答是否有无穷多个实二次域的类数为$1$。

::: check chk:dzet-functional-equation
1. 哪些数域中成立$\zeta_K(0) \neq 0$？求$\mathbb{Q}(i)$的值。
2. 验证@ex:dzet-value-two中的和$\frac{4}{25}$。
3. 为何@thm:dzet-brauer-siegel未说明$h(d) \to \infty$适用于实二次域？
:::
