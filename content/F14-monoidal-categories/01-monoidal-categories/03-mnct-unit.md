---
title: 单位
---

对于向量空间，$\lambda_K$和$\rho_K$都是映射$K \otimes K \to K$，$c \otimes d \mapsto cd$。对于集合，从$(1 \times A) \times B$到$A \times B$有两种走法。我们可以立即去掉这个点，也可以先移动括号：
$$ ((\ast, a), b) \mapsto (a, b) , \qquad ((\ast, a), b) \mapsto (\ast, (a, b)) \mapsto (a, b) . $$
结果相同。幺半范畴的定义中，没有关于这两种情况的公理。我们是否必须添加一条公理，还是它能自动推出？

## 单位不会遗忘任何东西

要证明一个等式，我们将它乘以$I$，并在最后去掉这个因式。

::: lemma lem:mnct-cancel (单位的消去)
设$f, g \colon A \to B$是幺半范畴中的态射。

1. 如果 $1_I \otimes f = 1_I \otimes g$，那么 $f = g$。
2. 如果 $f \otimes 1_I = g \otimes 1_I$，那么 $f = g$。

所以函子$I \otimes -$和$- \otimes I$是忠实的。
:::

::: proof
$\lambda$的自然性说明$f \circ \lambda_A = \lambda_B \circ (1_I \otimes f)$。由于$\lambda_A$是同构，故有$f = \lambda_B \circ (1_I \otimes f) \circ \lambda_A^{-1}$。因此$1_I \otimes f$决定了$f$。第二部分用$\rho$以相同方式处理。
:::

对于占据$I$位置的对象$X$，这是错误的。在$K$-空间范畴中取$X = 0$。那么对所有$f$，有$1_X \otimes f = 0$。

## 凯利定理

::: theorem thm:mnct-kelly (凯利关于单位的定理)
设$A$和$B$是单子范畴中的对象。则
$$ \lambda_{A \otimes B} \circ \alpha_{I, A, B} = \lambda_A \otimes 1_B , $$ {#eq:mnct-kelly-left}
$$ \rho_{A \otimes B} = (1_A \otimes \rho_B) \circ \alpha_{A, B, I} , $$ {#eq:mnct-kelly-right}
$$ \lambda_I = \rho_I . $$ {#eq:mnct-kelly-unit}
:::

三角形从中间去掉一个单位，@eq:mnct-kelly-left从左端去掉一个单位。因此我们将这个单位移入中间：我们在左边乘以一个额外的对象$X$，并使用五边形处理$X, I, A, B$，如@fig:mnct-kelly所示。然后我们取$X = I$并进行消去。

::: figure fig:mnct-kelly {fig=f14-mnct-kelly width=0.95}
凯利定理第一个等式的证明。外侧箭头构成$X$、$I$、$A$和$B$的五边形，其中$XA$记作$X \otimes A$。里面的两个对象都不含单位。标为“triangle”的面按三角公理交换，标为“nat”的面按$\alpha$的自然性交换。所以带问号的面也交换。它就是第一个等式两边同加$1_X \otimes -$得到的。
:::

::: proof
*第一个等式。* 设$X$为任意对象。$X, I, A, B$的五边形是
$$ (1_X \otimes \alpha_{I, A, B}) \circ \alpha_{X, I \otimes A, B} \circ (\alpha_{X, I, A} \otimes 1_B) = \alpha_{X, I, A \otimes B} \circ \alpha_{X \otimes I, A, B} . $$ {#eq:mnct-kelly-pentagon}
我们用$1_X \otimes \lambda_{A \otimes B}$对两边进行复合。在右边我们计算
$$ \begin{aligned} (1_X \otimes \lambda_{A \otimes B}) \circ \alpha_{X, I, A \otimes B} \circ \alpha_{X \otimes I, A, B} &= (\rho_X \otimes 1_{A \otimes B}) \circ \alpha_{X \otimes I, A, B} \\ &= \alpha_{X, A, B} \circ ((\rho_X \otimes 1_A) \otimes 1_B) \\ &= \alpha_{X, A, B} \circ ((1_X \otimes \lambda_A) \otimes 1_B) \circ (\alpha_{X, I, A} \otimes 1_B) \\ &= (1_X \otimes (\lambda_A \otimes 1_B)) \circ \alpha_{X, I \otimes A, B} \circ (\alpha_{X, I, A} \otimes 1_B) . \end{aligned} $$
第一步是$X$和$A \otimes B$的三角形。第二步是对$\rho_X$、$1_A$和$1_B$应用$\alpha$的自然性，取$1_{A \otimes B} = 1_A \otimes 1_B$。第三步是$X$和$A$的三角形，再乘以$1_B$。最后一步是对$1_X$、$\lambda_A$和$1_B$应用$\alpha$的自然性。

新方程的两边现在右端都以同构 $\alpha_{X, I \otimes A, B} \circ (\alpha_{X, I, A} \otimes 1_B)$ 结尾。我们消去它，得到
$$ 1_X \otimes (\lambda_{A \otimes B} \circ \alpha_{I, A, B}) = 1_X \otimes (\lambda_A \otimes 1_B) . $$
这对每个$X$成立。取$X = I$时，由@lem:mnct-cancel的第 1 部分得到@eq:mnct-kelly-left。

*第二个等式。* 关于$A, B, I, X$的五边形是
$$ (1_A \otimes \alpha_{B, I, X}) \circ \alpha_{A, B \otimes I, X} \circ (\alpha_{A, B, I} \otimes 1_X) = \alpha_{A, B, I \otimes X} \circ \alpha_{A \otimes B, I, X} . $$
我们在两边同复合$1_A \otimes (1_B \otimes \lambda_X)$。在右边，$\alpha$的自然性以及关于$A \otimes B$和$X$的三角形给出
$$ \alpha_{A, B, X} \circ (1_{A \otimes B} \otimes \lambda_X) \circ \alpha_{A \otimes B, I, X} = \alpha_{A, B, X} \circ (\rho_{A \otimes B} \otimes 1_X) . $$
在左边，先用关于$B$和$X$的三角形，再用$\alpha$的自然性，得到
$$ (1_A \otimes (\rho_B \otimes 1_X)) \circ \alpha_{A, B \otimes I, X} \circ (\alpha_{A, B, I} \otimes 1_X) = \alpha_{A, B, X} \circ \bigl( ((1_A \otimes \rho_B) \circ \alpha_{A, B, I}) \otimes 1_X \bigr) . $$
我们约去左边的$\alpha_{A, B, X}$，取$X = I$，并使用@lem:mnct-cancel的第2部分。这是@eq:mnct-kelly-right。

*第三个等式。* 对于态射$\lambda_I \colon I \otimes I \to I$，$\lambda$的自然性给出$\lambda_I \circ \lambda_{I \otimes I} = \lambda_I \circ (1_I \otimes \lambda_I)$。由于$\lambda_I$是同构，所以$\lambda_{I \otimes I} = 1_I \otimes \lambda_I$。现在取$A = B = I$，应用@eq:mnct-kelly-left，然后用三角形：
$$ \lambda_I \otimes 1_I = \lambda_{I \otimes I} \circ \alpha_{I, I, I} = (1_I \otimes \lambda_I) \circ \alpha_{I, I, I} = \rho_I \otimes 1_I . $$
由@lem:mnct-cancel的第2部分可知，$\lambda_I = \rho_I$。
:::

凯莉于1964年证明了这一点 [@kelly1964]。对我们来说，这意味着工作量更少：新的例子只需检查五边形和三角形，别的什么都不用检查。

*一个陷阱。* 对于另一个对象 $A$，方程 $\lambda_A = \rho_A$ 没有意义，因为 $\lambda_A$ 从 $I \otimes A$ 开始，而 $\rho_A$ 从 $A \otimes I$ 开始。

## 有多少个元素？

幺半群只有一个单位元，因为对两个单位元有$e = e e' = e'$。对于单子范畴，同样的论证给出同构$I \cong I \otimes I' \cong I'$。这种同构有多少个？

::: proposition prop:mnct-unit-unique (单位元是唯一的)
设$\mathcal{C}$是一个范畴，带有函子$\otimes$和结合子$\alpha$。假设$(I, \lambda, \rho)$和$(I', \lambda', \rho')$都使它成为单子范畴。那么存在唯一一个态射$u \colon I \to I'$，使得对所有$A$都有$\lambda'_A \circ (u \otimes 1_A) = \lambda_A$。它是同构，并且对所有$A$也满足$\rho'_A \circ (1_A \otimes u) = \rho_A$。
:::

::: proof
*唯一性。* 当$A = I$时，条件说的是$u \otimes 1_I = \lambda_I'^{-1} \circ \lambda_I$。由@lem:mnct-cancel可知，这样的$u$至多有一个。

*存在性。* 设$u = \lambda_{I'} \circ \rho_I'^{-1} \colon I \to I \otimes I' \to I'$。它是同构。关于$u$的条件等价于$\lambda'_A \circ (\lambda_{I'} \otimes 1_A) = \lambda_A \circ (\rho'_I \otimes 1_A)$，这是一个映射等式$(I \otimes I') \otimes A \to A$。它成立，因为
$$ \begin{aligned} \lambda'_A \circ (\lambda_{I'} \otimes 1_A) &= \lambda'_A \circ \lambda_{I' \otimes A} \circ \alpha_{I, I', A} \\ &= \lambda_A \circ (1_I \otimes \lambda'_A) \circ \alpha_{I, I', A} = \lambda_A \circ (\rho'_I \otimes 1_A) . \end{aligned} $$
步骤是@eq:mnct-kelly-left针对单位$I$，$\lambda$的自然性针对$\lambda'_A$，以及单位$I'$的三角恒等式。

第二个条件等价于在$A \otimes (I \otimes I')$上有$\rho'_A \circ (1_A \otimes \lambda_{I'}) = \rho_A \circ (1_A \otimes \rho'_I)$。我们与同构$\alpha_{A, I, I'}$复合。由$I$的三角形恒等式，左边变成$\rho'_A \circ (\rho_A \otimes 1_{I'})$。由关于单位$I'$的@eq:mnct-kelly-right，右边变成$\rho_A \circ \rho'_{A \otimes I}$。由$\rho'$关于$\rho_A$的自然性，两者相等。
:::

同构$I \to I'$可以有很多个，同构$K \to K$也一样。其中只有一个保持$\lambda$。

::: check chk:mnct-unit
1. 在@eq:mnct-kelly-left的证明中，我们何时使用$\alpha$是同构这一性质？
2. 对于只有一个元素的集合$I' = \{0\}$，@prop:mnct-unit-unique中从$I = \{\ast\}$到$I'$的映射$u$是什么？
3. 设$I = K$，配以通常的映射；设$I' = K$，带有$\lambda'(c \otimes v) = 2cv$和$\rho'(v \otimes c) = 2cv$，其中在$K$中$2 \neq 0$。检验$I'$的三角形恒等式，并求出$u$。
:::
