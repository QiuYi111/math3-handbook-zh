---
title: 形式特征
---

有限维模是权重空间的和。我们以带重数的形式将这些权重写成环中的一个元素，使得模的和与张量积变为和与乘积。

## 权格的群环

::: definition def:wchf-group-ring (权格的群环)
设$\mathbb{Z}[\Lambda]$是以$\{e^\mu : \mu \in \Lambda\}$为基的自由阿贝尔群。它的元素是形如$\sum_\mu a_\mu e^\mu$的和，其中$a_\mu \in \mathbb{Z}$，且除有限个外，所有$0$。乘法是双线性的，并且
$$ e^\mu e^\nu = e^{\mu + \nu} . $$
由此，$\mathbb{Z}[\Lambda]$是一个以$1 = e^0$为单位的交换环，它就是$\Lambda$的群环。
:::

::: lean def:wchf-group-ring
:::

这里$e^\mu$只是一个符号，而不是指数函数的值。设$x_i = e^{\omega_i}$。基本权是$\Lambda$的一组基（@prop:hwm-lattice-basis）。所以当$\mu = \sum p_i\omega_i$时，$e^\mu$就是单项式$x_1^{p_1} \cdots x_\ell^{p_\ell}$。因此，$\mathbb{Z}[\Lambda]$是$x_1, \dots, x_\ell$及其逆元的多项式环。它包含在有理函数域中，所以是一个整环。

Weyl 群通过$w(e^\mu) = e^{w\mu}$作用在这个环上。每个$w$都是这个环的自同构，因为$w(\mu + \nu) = w\mu + w\nu$。

## 特征

::: definition def:wchf-formal-character (形式特征)
设 $V$为一个 $\mathfrak{g}$-模，且维数有限。其**形式特征**是
$$ \operatorname{ch} V = \sum_{\mu \in \Lambda} (\dim V_\mu)\, e^\mu \in \mathbb{Z}[\Lambda] . $$
对于$\lambda \in \Lambda^+$和$\mu \in \Lambda$我们写$m_\lambda(\mu) = \dim L(\lambda)_\mu$。
:::

::: lean def:wchf-formal-character
:::

由@prop:hwm-weights-integral可知，$V$的所有权都在$\Lambda$中，所以没有权丢失。$\operatorname{ch} V$的系数之和是$\dim V$。

::: proposition prop:wchf-character-ring (特征的规则) {lean="none: needs characters of modules of finite dimension, which Mathlib does not have for Lie algebras"}
设$V$和$V'$为$\mathfrak{g}$-模，且维数有限，设$w \in W$。

1. $\operatorname{ch}(V \oplus V') = \operatorname{ch} V + \operatorname{ch} V'$。若$U$是$V$的子模，则$\operatorname{ch} V = \operatorname{ch} U + \operatorname{ch}(V/U)$。
2. $\operatorname{ch}(V \otimes V') = \operatorname{ch} V \cdot \operatorname{ch} V'$.
3. $w(\operatorname{ch} V) = \operatorname{ch} V$.
4. $\operatorname{ch} V^*$源自于$\operatorname{ch} V$，当每个$e^\mu$被替换为$e^{-\mu}$时。
:::

::: proof
1. 由@lem:hwm-weights可知，$U$是各空间$U \cap V_\mu$的直和。因此$(V/U)_\mu \cong V_\mu/(U \cap V_\mu)$，且维数相加。$V \oplus V'$中$U = V'$的情形就是第一个命题。

2. 选取权重向量作为基$(v_i)$（$V$的）和$(v'_j)$（$V'$的），这些权重向量对应的权重分别为$\mu_i$和$\nu_j$。对$h \in H$，有$h(v_i \otimes v'_j) = hv_i \otimes v'_j + v_i \otimes hv'_j = (\mu_i + \nu_j)(h)\, v_i \otimes v'_j$。这些$v_i \otimes v'_j$是$V \otimes V'$的一组基，所以
$$ \operatorname{ch}(V \otimes V') = \sum_{i,j} e^{\mu_i + \nu_j} = \Bigl(\sum_i e^{\mu_i}\Bigr)\Bigl(\sum_j e^{\nu_j}\Bigr) . $$

3. 由@prop:hwm-weights-integral可知，$\dim V_{w\mu} = \dim V_\mu$。

4. 在$V^*$的对偶于$(v_i)$的基中，元素$h$作用在第$i$个向量上得到$-\mu_i(h)$。
:::

::: proposition prop:wchf-character-determines (特征决定模) {lean="none: needs Weyl's theorem and the theorem of the highest weight, which Mathlib does not have"}
设$V$和$V'$是有限维的$\mathfrak{g}$-模。若$\operatorname{ch} V = \operatorname{ch} V'$，则$V \cong V'$。
:::

::: proof
对$\dim V = \dim V'$进行归纳。若为$0$，则无需证明。否则，令$\lambda$在序$\leq$下为最大，其中$\mu$在$\operatorname{ch} V$中的系数为$\neq 0$。则$\mathfrak{n}^+V_\lambda = 0$，因此每个非零$v \in V_\lambda$都是最高权向量。由@cor:hwm-irreducible可知，它生成一个与$L(\lambda)$同构的不可约子模。由韦伊定理$V \cong L(\lambda) \oplus U$对模$U$成立。对$V'$也成立，其对应模为$U'$。由@prop:wchf-character-ring得$\operatorname{ch} U = \operatorname{ch} V - \operatorname{ch} L(\lambda) = \operatorname{ch} U'$。由归纳法得$U \cong U'$，且$V \cong V'$。
:::

因此，模的分解是在$\mathbb{Z}[\Lambda]$中进行的计算：找出最大权$\lambda$，减去$\operatorname{ch} L(\lambda)$，再重复。为此需要用到特征$\operatorname{ch} L(\lambda)$。

## 两个例子

::: example ex:wchf-sl2-character ($\mathfrak{sl}_2$的特征)
这里$\Lambda = \mathbb{Z}\omega_1$，$x = e^{\omega_1}$，所以$\mathbb{Z}[\Lambda] = \mathbb{Z}[x, x^{-1}]$。模$V(m)$的权重为$m, m - 2, \dots, -m$，各出现一次。因此@eq:wchf-sl2-quotient给出
$$ \operatorname{ch} V(m) = \frac{x^{m+1} - x^{-m-1}}{x - x^{-1}} . $$ {#eq:wchf-sl2-character}
取商意味着$(x - x^{-1})\operatorname{ch} V(m) = x^{m+1} - x^{-m-1}$。在整环中，这确定了$\operatorname{ch} V(m)$。@fig:wchf-sl2-character给出了$m = 4$时的乘积。
:::

::: figure fig:wchf-sl2-character {fig=a9-wchf-sl2-character width=0.92}
左边是$\operatorname{ch} V(4)$的五个项，对应的权重为$4, 2, 0, -2, -4$。右边是与$x - x^{-1}$的乘积。乘以$x$，点向上移动一步；乘以$-x^{-1}$，点向下移动一步，并带上符号$-$。四对项相互抵消，剩下$x^5 - x^{-5}$。
:::

::: example ex:wchf-sl3-characters ($\mathfrak{sl}_3$的特征)
对$i = 1, 2, 3$，令$x_i = e^{\varepsilon_i}$。由于在$H$上有$\varepsilon_1 + \varepsilon_2 + \varepsilon_3 = 0$，所以有$x_1x_2x_3 = 1$。于是
$$ \operatorname{ch} \mathbb{C}^3 = x_1 + x_2 + x_3, \qquad \operatorname{ch}(\mathbb{C}^3)^* = x_1^{-1} + x_2^{-1} + x_3^{-1} . $$
伴随模的特征为$2 + \sum_{i \neq j} x_ix_j^{-1}$。这是$\operatorname{ch} \mathbb{C}^3 \cdot \operatorname{ch}(\mathbb{C}^3)^* - 1$。由@prop:wchf-character-determines可知，$\mathbb{C}^3 \otimes (\mathbb{C}^3)^* \cong L(1, 1) \oplus L(0, 0)$。
:::

群$W$在这里是$S_3$。它置换$x_1, x_2, x_3$，而特征关于这些变量是对称的。

::: check chk:wchf-characters
1. 对$\mathfrak{sl}_2$计算$\operatorname{ch} V(2) \cdot \operatorname{ch} V(2)$，并把它写成特征$\operatorname{ch} V(m)$的和。
2. 在秩为一的情形下，令$f = e^{\omega_1}$。为什么$f$不是某个模的特征？
3. 设$V$是$\mathfrak{sl}_3$-模，且$\operatorname{ch} V = \operatorname{ch} V^*$。$V$与$V^*$同构吗？
:::
