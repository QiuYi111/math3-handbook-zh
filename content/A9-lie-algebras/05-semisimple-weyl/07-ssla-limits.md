---
title: 定理失效的情形
---

韦伊定理有三个前提：$L$是半单的，特征为$0$，且维数有限。缺少其中任何一个，定理就不成立。

## 一个不是半单的代数

::: example ex:ssla-no-complement (由$e$所张成的直线)
让$L = \mathbb{C}e \subseteq \mathfrak{b}_2$按$e = E_{12}$作用于$\mathbb{C}^2$。直线$W = \mathbb{C}e_1$是一个子模。令$u = ae_1 + be_2$与$b \neq 0$张成另一条直线。则$eu = be_1$不在$\mathbb{C}u$中。所以$W$是唯一的不变直线（@fig:ssla-no-complement），并且它没有补子模。$\mathfrak{b}_2$中的所有情形都如此。
:::

::: figure fig:ssla-no-complement {fig=a9-ssla-no-complement width=0.75}
$e$在$\mathbb{C}^2$上的作用，在实平面中画出。算子$e$把每个$u = ae_1 + be_2$送到$be_1$。水平线是不变的。图中还画了三条直线，每条直线上的箭头$eu$都指向直线外。
:::

实际上，韦伊定理的逆命题也成立。如果$L \neq 0$，并且$\mathbb{C}$上每个有限维模的每个子模都有补模，那么$L$是半单的（@exr:ssla-converse）。

## 特征 $p$

::: example ex:ssla-char-p (次数为$p$的多项式)
设$k$具有特征$p > 0$，设$V$为次数为$p$的$k[X, Y]$元齐次多项式空间。代数$\mathfrak{sl}_2(k)$通过导数作用于该空间。
$$ e = X\partial_Y, \qquad f = Y\partial_X, \qquad h = X\partial_X - Y\partial_Y . $$
由于$\partial_X X^p = pX^{p-1} = 0$和$\partial_Y Y^p = 0$，$X^p$与$Y^p$张成的空间$W$是平凡子模。现在
$$ e(X^{p-1}Y) = X^p, \qquad f(XY^{p-1}) = Y^p . $$
假设 $V = W \oplus U$ 有一个子模 $U$，记作 $X^{p-1}Y = w + u$。则 $X^p = ew + eu = eu \in U$。但 $X^p \in W$ 且 $X^p \neq 0$，矛盾。所以 $W$ 没有补模。
:::

这对每个素数$p$成立。对于$p > 2$，代数$\mathfrak{sl}_2(k)$很简单（@thm:lalg-sl2-simple），因此特征是原因。@exr:sltw-char-three处理了$p = 3$的模。对于$p = 3$，我们可以看到我们证明中的一步失效了。$c_V$的迹在$k$中是$\dim L = 3 = 0$，因此@lem:ssla-codim-one的方程$\lambda \dim W = \dim L$不再给出$\lambda \neq 0$。Cartan准则在特征$p$下也失效。

## 无限维

::: example ex:ssla-infinite (无限维模)
设$V$以$w_0, w_1, w_2, \dots$为$\mathbb{C}$上的基，定义
$$ hw_i = -2iw_i, \qquad fw_i = (i + 1)w_{i+1}, \qquad ew_i = (1 - i)w_{i-1}, $$
带有$w_{-1} = 0$。这些是@eq:ssla-vm关于$m = 0$的规则，无穷无尽。我们来检验$[e, f] = h$。我们有$efw_i = -(i + 1)iw_i$和$few_i = (1 - i)iw_i$，它们的差是$-2iw_i$。另外两个关系成立，因为$e$和$f$将$h$的特征值$-2i$移动了$2$和$-2$。所以$V$是$\mathfrak{sl}_2$的一个模。

由于$ew_1 = 0$，$w_1, w_2, \dots$的张成空间$W$是一个子模。一个补模的维数为$1$，因此它将是平凡模。但$f$在$V$上是单射的，并且在任何一条线上作用为$0$。所以$W$没有补模。
:::

第11章研究了每个半单代数的这类模。这里$ef + \tfrac12h^2 + fe$在整个$V$上都是$0$，因此它无法把$W$与商模区分开。

## 利维定理与阿多定理

有限维李代数$L$有可解理想$\operatorname{Rad} L$，商代数$L/\operatorname{Rad} L$是$0$或半单的。

利维定理指出，在特征为$0$的域上，存在子代数$S$满足
$$ L = S \oplus \operatorname{Rad} L \quad \text{as vector spaces} . $$ {#eq:ssla-levi}
所以$S$同构于$L/\operatorname{Rad} L$。一般而言$S$不是理想（@ex:nsol-levi-affine）。我们不证明这个定理，但可以说明它与本章的联系。

设$L$定义在$\mathbb{C}$上，并设$R = \operatorname{Rad} L$是阿贝尔的。令$S_0 = L/R$。选取一个线性映射$\sigma : S_0 \to L$，使它给出每个类的代表元。空间$R$按$xr = [\sigma(x), r]$成为$S_0$-模。这与$\sigma$的选取无关，因为$R$是阿贝尔的。映射
$$ \omega(x, y) = [\sigma(x), \sigma(y)] - \sigma([x, y]) $$
取值于$R$。我们希望改变$\sigma$，使得$\omega$变为$0$，这样$\sigma(S_0)$就是一个子代数。雅可比恒等式给出了对$\omega$的条件，下一个引理说明这个条件是充分的。

怀特海德第二引理如下。设$S_0$是特征为$0$的域上的半单李代数，$R$是有限维模。设$\omega : S_0 \times S_0 \to R$是满足$\omega(x, x) = 0$的双线性形式，且
$$ x\omega(y, z) + y\omega(z, x) + z\omega(x, y) = \omega([x, y], z) + \omega([y, z], x) + \omega([z, x], y) . $$
那么存在线性映射$g : S_0 \to R$满足
$$ \omega(x, y) = xg(y) - yg(x) - g([x, y]) . $$ {#eq:ssla-whitehead-two}

取这个$g$，令$\sigma' = \sigma - g$。则$[\sigma'(x), \sigma'(y)] = [\sigma(x), \sigma(y)] - xg(y) + yg(x)$，由@eq:ssla-whitehead-two可知这等于$\sigma'([x, y])$。所以$\sigma'(S_0)$是子代数，且@eq:ssla-levi成立。再对$\dim L$归纳，就得到$R$不是阿贝尔的情形。第二个引理的证明也用到卡西米尔元。[@jacobson1962，第III章]证明了怀特海德的两个引理和利维定理。

阿多定理指出：特征为$0$的域上每个有限维李代数$L$都有有限维忠实模。所以$L$同构于某个$\mathfrak{gl}_n$的子代数。当$L$的中心为$0$时（例如$L$半单时），伴随模是忠实的。难点在于带中心的代数。证明见[@jacobson1962，第VI章]。

::: check chk:ssla-limits
1. 设$L = \mathbb{C}h$作为一个可对角化算子作用于模。每个子模都有补模吗？
2. 在@ex:ssla-char-p中取$p = 2$，写出$e$和$f$在基$X^2, XY, Y^2$下的矩阵。
3. 找出满足@eq:ssla-levi的$\mathfrak{gl}_n(\mathbb{C})$的子代数$S$。
:::
