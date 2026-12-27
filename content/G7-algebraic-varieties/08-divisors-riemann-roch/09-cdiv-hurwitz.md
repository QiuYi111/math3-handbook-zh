---
title: 覆盖
---

## 微分的拉回

设$\varphi : C \to C'$为曲线间的非常值态射。为比较两个亏格，在$C'$上取一个微分，把它拉回到$C$，然后数它的零点和极点。

本节假设$\operatorname{char} k = 0$。设$\omega = f \, ds$是$C'$上的有理微分。定义$\varphi^*\omega = \varphi^*f \cdot d(\varphi^*s)$。这与$f$和$s$的选取无关。为说明这一点，把$k(C')$看作$k(C)$的子域。若$s \in k(C')$不是常数且$g \in k(C')$，则$g$在$k(s)$上是代数的。$g$的极小多项式给出满足$h \in k(C')$的$dg = h \, ds$，而同样的计算在$C'$和$C$上都成立。

::: lemma lem:cdiv-pullback-order (拉回的阶) {lean="none: Mathlib has no pullbacks of rational differentials along morphisms of curves, so this formula for the order has no statement there"}
设$\operatorname{char} k = 0$，并设$\varphi : C \to C'$为曲线间的非常值态射。设$p \in C$，$q = \varphi(p)$，且设$\omega \ne 0$为$C'$上的有理微分。则
$$ \operatorname{ord}_p(\varphi^*\omega) = e_p \cdot \operatorname{ord}_q\omega + e_p - 1 . $$ {#eq:cdiv-pullback-order}
:::

::: proof
设$s$是$q$处的局部参数，且$\omega = f \, ds$。设$t$是$p$处的局部参数，且$e = e_p$。则$\varphi^*s = ct^e + \dots$，其中$c \ne 0$；又由@lem:cdiv-uniformizer-differential得$d(\varphi^*s) = (ect^{e - 1} + \dots)dt$。由于$e \ne 0$在$k$中，该微分的阶为$e - 1$。并且由@eq:cdiv-order-pullback得$\operatorname{ord}_p\varphi^*f = e \operatorname{ord}_qf$。
:::

::: theorem thm:cdiv-hurwitz (Hurwitz公式) {lean="none: Mathlib has no ramification of morphisms of smooth projective curves and no degree of canonical divisors, so the Hurwitz formula has no statement there"}
设$\operatorname{char} k = 0$，并设$\varphi : C \to C'$为光滑射影曲线间的非常值态射，次数为$n$。则$\varphi$只在有限多个点处分歧，且
$$ 2g(C) - 2 = n \, (2g(C') - 2) + \sum_{p \in C}(e_p - 1) . $$ {#eq:cdiv-hurwitz}
:::

::: proof
设$\omega \ne 0$是$C'$上的有理微分。由@lem:cdiv-pullback-order，
$$ \operatorname{div}(\varphi^*\omega) = \varphi^*(\operatorname{div}\omega) + \sum_{p \in C}(e_p - 1) \, p . $$ {#eq:cdiv-ramification-divisor}
两个微分的除子都只有有限项，所以最后的和也有限。两边取次数。由@prop:cdiv-canonical和@cor:cdiv-canonical-degree，左边次数为$2g(C) - 2$，$\operatorname{div}\omega$的次数为$2g(C') - 2$。拉回把次数乘以$n$（@eq:cdiv-pullback）。
:::

由于$2g(C) - 2$和$2g(C') - 2$都是偶数，$e_p - 1$的和总是偶数。

## 直线的二重覆盖

::: example ex:cdiv-double-covering (再次考虑曲线$y^2 = h(x)$)
设$h$的次数为$2m + 1$或$2m + 2$，且只有单根，设$C$是$y^2 = h(x)$的光滑模型。函数$x : C \to \mathbb{P}^1$的次数为$2$。一个纤维里，要么有两个点满足$e_p = 1$，要么有一个点满足$e_p = 2$。在$a \in k$上方恰有一个点，当且仅当$h(a) = 0$。由@ex:cdiv-hyperelliptic-model，在$\infty$上方，若$\deg h = 2m + 1$则有一个点，若$\deg h = 2m + 2$则有两个点。所以在两种情形下都有$2m + 2$个分歧点（@fig:cdiv-hurwitz），并且
$$ 2g - 2 = 2 \cdot (-2) + (2m + 2) , \qquad g = m . $$ {#eq:cdiv-double-genus}
对于奇数次的情形，我们在8.5节通过数单项式得到了这个数。
:::

::: figure fig:cdiv-hurwitz {fig=g7-cdiv-hurwitz width=0.9}
$y^2 = x(x^2 - 1)(x^2 - 4)$在直线上的实点。有六个纤维各含一个点：五个根上方的纤维和$\infty$上方的纤维。有些区间上方没有实点。在$k$上方，每隔一个纤维恰有两个点。
:::

::: example ex:cdiv-fermat-covering (费马曲线)
设$d \ge 1$，$C : x^d + y^d + z^d = 0$。点$[0 : 0 : 1]$不在$C$上，因此$\varphi = [x : y]$是到$\mathbb{P}^1$的态射。给定$[x : y]$，当$x^d + y^d \ne 0$时，方程$z^d = -(x^d + y^d)$有$d$个解。满足$x^d + y^d = 0$的点$[x : y]$共有$d$个。每个这样的点上方有一个点，$e_p = d$。所以$\deg\varphi = d$，且
$$ 2g - 2 = -2d + d(d - 1) = d(d - 3) , \qquad g = \frac{(d - 1)(d - 2)}{2} . $$ {#eq:cdiv-fermat-genus}
这与@thm:cdiv-plane-genus一致。
:::

在第二个例子中，我们从纤维求出了次数和分歧指数。一般纤维有$n = \deg\varphi$个点，因为$\varphi$只在有限多个点处分歧。只含一个点的纤维满足$e_p = n$（@thm:cdiv-degree）。

## 特征p

在特征为$p > 0$时，没有附加条件，该公式不成立。证明中除以了$e_p$，更确切地说，在$k$中用到了$e_p \ne 0$。

- 对$\mathbb{P}^1$上的Frobenius映射$t \mapsto t^p$，每个点都分歧，且$e = p$（@ex:cdiv-frobenius）。公式中的和不是有限的。原因是$d(t^p) = 0$。
- 对$\mathbb{P}^1$上的$\varphi(t) = t^p - t$，有$d\varphi = -dt \ne 0$。在$a \in k$处，函数$\varphi - \varphi(a) = (t - a)^p - (t - a)$的阶为$1$。所以只有$\infty$分歧，且$e = p$。公式会给出$-2 = -2p + p - 1$，这是错的。这里$\varphi^*$作用在局部参数$u = 1/t$上得到$u^p/(1 - u^{p - 1})$。它的泰勒级数从$u^p + u^{2p - 1} + \dots$开始，所以该微分的阶为$2p - 2$，而不是$p - 1$。

若扩张$k(C)/k(C')$可分，且没有分歧指数被$p$整除，那么只要在特征$p$下已知@prop:cdiv-canonical，同样的证明仍然成立。

::: check chk:cdiv-hurwitz
1. 设$\varphi : C \to C'$的次数为$2$，$C'$的亏格为$1$，且$\varphi$有$4$个分歧点，$\operatorname{char} k = 0$。$C$的亏格是多少？
2. 设$\operatorname{char} k = 0$。证明：无分歧点的态射$C \to \mathbb{P}^1$的次数为$1$。
3. 对照@fig:cdiv-fibres验证$t \mapsto t^3 - 3t$的公式。
:::
