---
title: 雅各布森根
---

## 最大左理想

从$R = \mathbb{Z}/72$开始。它的理想是$d\mathbb{Z}/72$中的$d \mid 72$，当商环$\mathbb{Z}/d$是域时，理想称为极大理想。由于$72 = 2^3 \cdot 3^2$，存在两个极大理想：$(2)$和$(3)$。它们的交集是$(6)$，即$12$的$6$倍（@fig:jrad-maximal）。这些元素都是幂零元：$6^3 = 216 = 3 \cdot 72$。下面的定义将这种交集推广到任意环中。

::: figure fig:jrad-maximal {fig=a6-jrad-maximal width=0.9}
兰兰在六行的$\mathbb{Z}/72$中选取$72$个$12$元素，使得$n = 12q + c$位于第$c$列。最大理想$(2)$是六列中的偶数列，而$(3)$是第$0$、$3$、$6$和$9$列。它们的交集，即根理想$(6)$，是第$0$和$6$列，用斜体颜色标出：$12$个元素。
:::

::: definition def:jrad-jacobson-radical (雅各布森根)
环$R$的**雅各布森根**$J(R)$是$R$的所有极大左理想的交集。
:::

::: lean def:jrad-jacobson-radical
:::

若$R \neq 0$，则$R$是具有简单商$R/\mathfrak{m}$（@cor:ssm-simple-quotient）的循环模，因此$R$有一个极大左理想$\mathfrak{m}$，且$J(R) \neq R$。定义中使用了左理想。我们下面将证明极大右理想给出相同的集合，并且$J(R)$是一个双边理想。

## 根号的描述

对于左模$S$， annihilator $\operatorname{Ann}(S) = \{ r \in R : rS = 0 \}$是一个双边理想：若$rS = 0$，则$(ar)S = 0$且$(ra)S \subseteq rS = 0$。

::: theorem thm:jrad-characterizations (radical 的特征) {lean="none: this library has only the equivalence of conditions 1 and 3"}
在环 $R$ 中，$x$ 成立的以下条件是等价的。

1. $x \in J(R)$.
2. 对每个简单的左 $R$-模 $S$，对应一个 $xS = 0$。
3. $1 - rx$对每个$r \in R$都有左逆。
4. $1 - rx$是每个$r \in R$的单位。
5. $1 - xr$是每个$r \in R$的单位。

所以$J(R) = \bigcap_S \operatorname{Ann}(S)$是一个双边理想，也是$R$的所有极大右理想的交集。
:::

::: proof
1 当且仅当 2。由@prop:ssm-simple-cyclic可知，每个单模都是$S \cong R/\mathfrak{m}$与$\mathfrak{m}$一个极大左理想，且$\operatorname{Ann}(s)$是每个$s \neq 0$在$S$中的极大左理想。因此$\operatorname{Ann}(S) = \bigcap_{s \neq 0} \operatorname{Ann}(s)$包含$J(R)$。反之，$\mathfrak{m} = \operatorname{Ann}(1 + \mathfrak{m})$在$R/\mathfrak{m}$中，所以$\bigcap_S \operatorname{Ann}(S) \subseteq \bigcap_{\mathfrak{m}} \mathfrak{m} = J(R)$。

1 ⇒ 3. 假设$1 - rx$没有左逆。则$R(1 - rx) \neq R$，循环模$R/R(1 - rx)$有一个简单商$R/\mathfrak{m}$，其$\mathfrak{m} \supseteq R(1 - rx)$是极大的。由于$x \in \mathfrak{m}$，也得$rx \in \mathfrak{m}$，且$1 = (1 - rx) + rx \in \mathfrak{m}$。这不可能成立。

3 ⇒ 1。假设对一个极大左理想$\mathfrak{m}$，有$x \notin \mathfrak{m}$。则$\mathfrak{m} + Rx = R$，因此$1 = m + rx$，其中$m \in \mathfrak{m}$。现在$1 - rx = m$属于$\mathfrak{m}$。若$y m = 1$，则$1 \in \mathfrak{m}$。所以$1 - rx$没有左逆。

3 ⇒ 4。设$u = 1 - rx$，且$yu = 1$。则$y = 1 + yrx = 1 - (-yr)x$。对元素$-yr$应用 3，$y$有左逆$z$。于是$z = z(yu) = (zy)u = u$，所以$uy = zy = 1$。因此$u$是单位，其逆为$y$。条件 4 立即推出 3。

4 当且仅当 5。如果$1 - rx$有逆$v$，那么$1 - xr$有逆$1 + xvr$：
$$ (1 - xr)(1 + xvr) = 1 - xr + x(1 - rx)vr = 1, \qquad (1 + xvr)(1 - xr) = 1 - xr + xv(1 - rx)r = 1 . $$
将字母$x$和$r$互换后的同一公式给出了逆命题。

条件 2 给出$J(R) = \bigcap_S \operatorname{Ann}(S)$，这是双边理想的交集。条件 5 不提左理想。对反环$R^{\mathrm{op}}$（@def:lmod-opposite-ring）应用 1 ⇔ 4，它的左理想就是$R$的右理想。这说明$x$属于每个极大右理想，当且仅当条件 5 成立。
:::

在$\mathbb{Z}/72$中，简单模是$\mathbb{Z}/2$和$\mathbb{Z}/3$，而$x$同时零化这两个模，当且仅当$6 \mid x$。条件 4 给出一种检验方法，不必列出极大理想。在$\mathbb{Z}$中，元素$x = 2$不满足这一条件，因为$1 - 2 \cdot 2 = -3$不是单位。

## 单位和幂零元素

::: proposition prop:jrad-unit-criterion (模根的单位) {lean="none: this library has not stated the test in the quotient by the radical yet"}
设$R$是一个环。

1. 如果$x \in R$是幂零元，则$1 - x$是单位元。
2. 一个元素$u \in R$是单位，当且仅当它在$R/J(R)$中的像$\bar u$是单位。
:::

::: proof
1. 若$x^m = 0$，则$(1 - x)(1 + x + \dots + x^{m-1}) = 1 - x^m = 1$，且因数顺序互换时结论同样成立。

2. 环同态将单位映射为单位。反之，设$\bar u \bar v = \bar v \bar u = 1$。则$uv = 1 - j$和$vu = 1 - j'$满足$j, j' \in J(R)$。由@thm:jrad-characterizations知，$uv$和$vu$是单位。因此$u$有右逆$v(uv)^{-1}$和左逆$(vu)^{-1}v$，且$u$是单位。
:::

在$\mathbb{Z}/72$中，$1 + 6$的逆是$1 - 6 + 36 = 31$，因为$6^3 = 0$。验证：$7 \cdot 31 = 217 = 3 \cdot 72 + 1$。

::: proposition prop:jrad-quotient (商的平方根)
设$f : R \to R'$是一个满射环同态。则$f(J(R)) \subseteq J(R')$。若$I$是双边理想且满足$I \subseteq J(R)$，则$J(R/I) = J(R)/I$。特别地，$J(R/J(R)) = 0$。
:::

::: proof
如果$\mathfrak{m}'$是$R'$的一个极大左理想，则$R/f^{-1}(\mathfrak{m}') \cong R'/\mathfrak{m}'$是单的，因此$f^{-1}(\mathfrak{m}')$是极大左理想。它包含$J(R)$，所以$f(J(R)) \subseteq \mathfrak{m}'$。对于第二个命题，$R/I$的极大左理想是$\mathfrak{m}/I$，其中$\mathfrak{m}$在$R$中是极大的（@thm:modh-isomorphism-theorems）。每个$\mathfrak{m}$都包含$I$，所以这些$\mathfrak{m}/I$的交集是$J(R)/I$。
:::

::: lean prop:jrad-quotient
:::

::: check chk:jrad-radical
1. 从$\mathbb{Z}/12$的最大理想中找出$J(\mathbb{Z}/12)$。
2. 用几何级数在$\mathbb{Z}/72$中求$1 + 12$的逆。
3. 使用@thm:jrad-characterizations中的条件4证明$3 \notin J(\mathbb{Z})$。
:::
