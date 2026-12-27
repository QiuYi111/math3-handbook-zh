---
title: 由已构造的表示得到的特征标
---

第1章通过直和、对偶、张量积和线性映射空间，从已有的表示构造出新的表示。它们的特征标可由分块矩阵的迹求出。

::: proposition prop:chor-constructions (由已构造的表示得到的特征标)
设$V$和$W$是$G$的表示，其特征标分别为$\chi_V$和$\chi_W$。则对任意$g \in G$均有：

1. $\chi_{V \oplus W}(g) = \chi_V(g) + \chi_W(g)$;
2. $\chi_{V^{*}}(g) = \overline{\chi_V(g)}$;
3. $\chi_{V \otimes W}(g) = \chi_V(g)\chi_W(g)$;
4. $\chi_{\operatorname{Hom}(V, W)}(g) = \overline{\chi_V(g)}\,\chi_W(g)$.
:::

::: proof
1. 取$V$的基在前、$W$的基在后的基，$g$在$V \oplus W$上的矩阵是分块对角的，两个对角块分别为$\rho(g)$和$\sigma(g)$。它的迹等于这两个块的迹之和。
2. 由@def:rgal-dual可知，$\rho^{*}(g)$在对偶基下的矩阵是$\rho(g^{-1})^{\mathsf{T}}$。转置不改变迹，所以$\chi_{V^{*}}(g) = \chi_V(g^{-1})$；由@prop:chor-basic可知，这等于$\overline{\chi_V(g)}$。
3. 由@def:rgal-tensor可知，$g$的矩阵是$A = \rho(g)$和$B = \sigma(g)$的克罗内克积$A \otimes B$。它的对角块为$a_{ii}B$，所以它的迹为$\sum_i a_{ii}\operatorname{tr}B = \operatorname{tr}A \cdot \operatorname{tr}B$。
4. 由@prop:rgal-dual-tensor-hom可知，$\operatorname{Hom}(V, W)$等价于$V^{*} \otimes W$，而等价的表示具有相同的特征标。现在应用第2部分和第3部分。
:::

::: lean prop:chor-constructions
:::

所以，$G$的表示的各个特征标对加法和乘法的运算封闭。例如，$S_3$的符号表示与平面的张量积的特征标是$\operatorname{sgn} \cdot \chi$，它又是$2, 0, -1$；$S_3$的平面与自身的张量积的特征标是$\chi^2 = 4, 0, 1$。

## 对称平方和外平方

张量平方$V \otimes V$带有交换算子$\tau(u \otimes v) = v \otimes u$。由A2（@prop:wedge-tensor-square）可知，$V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$，其中$\mathrm{Sym}$和$\mathrm{Alt}$分别由满足$\tau t = t$和$\tau t = -t$的张量组成。另外还有$\mathrm{Sym} \cong S^2 V$和$\mathrm{Alt} \cong \Lambda^2 V$。交换算子与每个$\rho(g) \otimes \rho(g)$都可交换，所以这两部分都是子表示。我们把它们称为该表示的对称平方$S^2 V$和外平方$\Lambda^2 V$。

::: proposition prop:chor-sym-alt (对称平方和外平方) {lean="none: Mathlib has no symmetric or exterior square of a representation"}
设$\chi$是$V$的特征标。那么对所有$g \in G$，
$$ \chi_{S^2 V}(g) = \frac{\chi(g)^2 + \chi(g^2)}{2}, \qquad \chi_{\Lambda^2 V}(g) = \frac{\chi(g)^2 - \chi(g^2)}{2}. $$
:::

::: proof
固定$g$。由@prop:chor-basic可知，存在$V$的基$e_1, \dots, e_n$，使得$\rho(g)e_i = \lambda_i e_i$。满足$i \le j$的张量$e_i \otimes e_j + e_j \otimes e_i$构成$\mathrm{Sym}$的基；满足$i < j$的$e_i \otimes e_j - e_j \otimes e_i$构成$\mathrm{Alt}$的基。$g$把其中每一个都乘以$\lambda_i\lambda_j$。所以
$$ \chi_{S^2 V}(g) = \sum_{i \le j}\lambda_i\lambda_j, \qquad \chi_{\Lambda^2 V}(g) = \sum_{i < j}\lambda_i\lambda_j. $$
现在$\chi(g)^2 = (\sum_i \lambda_i)^2 = \sum_i \lambda_i^2 + 2\sum_{i<j}\lambda_i\lambda_j$，而且$\chi(g^2) = \sum_i \lambda_i^2$，因为$\rho(g^2)$的特征值是$\lambda_i^2$。求出这两个和。
:::

这两个值相加等于$\chi(g)^2$，这是必然的，因为$S^2 V \oplus \Lambda^2 V = V \otimes V$。在$g = 1$处，它们给出度数$n(n+1)/2$和$n(n-1)/2$。

对于$S_3$的平面$V$，$1$、$(1\ 2)$和$(1\ 2\ 3)$的平方分别属于$1$、$1$和$(1\ 2\ 3)$的类。所以$\chi(g^2) = 2, 2, -1$，且$\chi(g)^2 = 4, 0, 1$。对称平方的特征标是$3, 1, 0$，外平方的特征标是$1, -1, 1$，即$\operatorname{sgn}$。

对于$S_4$的标准表示，其中$\chi = 3, 1, -1, 0, -1$，五个共轭类的平方分别属于$1$、$1$、$1$、$(1\ 2\ 3)$和$(1\ 2)(3\ 4)$的类。所以$\chi(g^2) = 3, 3, 3, 0, -1$，而@fig:chor-sym-alt给出了结果：$S^2 V$的特征标是$6, 2, 2, 0, 0$，$\Lambda^2 V$的特征标是$3, -1, -1, 0, 1$。第3.4节会把这两个特征标都分解开。

::: figure fig:chor-sym-alt {fig=a8-chor-sym-alt width=0.95}
$S_4$的标准表示$V$的$V \otimes V$、$S^2 V$和$\Lambda^2 V$的特征标，用五根柱子表示五个共轭类。每一列中，$S^2 V$和$\Lambda^2 V$的柱高之和等于$V \otimes V$的柱高：$9 = 6 + 3$、$1 = 2 - 1$、$1 = 2 - 1$、$0 = 0 + 0$和$1 = 0 + 1$。
:::

## 类函数

特征标在共轭类上是常数，所以它们属于具有这一性质的函数空间。

::: definition def:chor-class-function (类函数)
一个在$G$上的**类函数**是满足$\varphi(hgh^{-1}) = \varphi(g)$的函数$\varphi: G \to \mathbb{C}$，对所有$g, h \in G$成立。类函数构成一个复向量空间$\mathcal{C}(G)$。
:::

::: lean def:chor-class-function
:::

类函数由它在$G$的各个类$C_1, \dots, C_r$上的取值确定，而这些取值可以任意选取。所以，各个类的指示函数构成$\mathcal{C}(G)$的基，且$\dim \mathcal{C}(G) = r$，即类的个数。对$S_3$来说这是$3$，对$S_4$来说这是$5$。由@prop:chor-basic可知，每个特征标都是类函数，特征标的和与差也是类函数。第3.5节会证明不可约特征标是$\mathcal{C}(G)$的基。

::: check chk:chor-constructions
1. 求$S_3$的平面$V$的$V \otimes V^{*}$的特征标。
2. $S_n$的$\operatorname{sgn} \otimes \operatorname{sgn}$的特征标是什么？
3. 对于哪些次数的$n$，$\Lambda^2 V$等于$0$？
:::
