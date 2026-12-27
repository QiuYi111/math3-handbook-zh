---
title: 产生元
---

在@thm:mrt-matrix中，$S E_{11}$模块的$S = M_n(R)$完成了工作：$E_{11}N$是$\operatorname{Hom}_S(SE_{11}, N)$。

## 生成器

::: definition def:mrt-generator (生成器)
一个左$R$-模$P$被称为**模范畴的生成元**（这里指$R\text{-Mod}$的模范畴），如果存在某个$n \geq 1$，使$R$同构于$P^n$的直和因子。这时称$P$为生成元。
:::

::: lean def:mrt-generator
:::

::: lemma lem:mrt-generator (生成元与商结构) {lean="none: the three forms of a generator need direct sums of copies of a module and a lift of the unit, a long argument that is not in Lean yet"}
对于一个左 $R$-模 $P$，下列条件等价。

1. $P$是一个生成元。
2. 每个左$R$-模都是若干$P$的直和的商模。
3. 存在某个$n \geq 1$，使$R$是$P^n$的商模。
:::

::: proof
由 1 推出 3：利用到直和因子的投影。由 3 推出 2：每个模$M$都是某个自由模$R^{(I)}$的商模，因而也是$(P^n)^{(I)}$的商模。若 2 成立，则存在满射$g \colon P^{(I)} \to R$。元素$1$是某个仅有有限个非零分量的元素的像，因此$g$限制到某个$P^n$上是满射，从而 3 成立。若 3 成立，则满射$P^n \to R$可裂，因为$R$是投射模，于是$R$是$P^n$的直和因子。
:::

每个非零自由模$R^m$都是生成元。在$\mathbb{Z}$上，由@thm:proj-pid-free知有限生成投射模是自由模，所以有限生成投射生成元正是满足$m \geq 1$的$\mathbb{Z}^m$。模$\mathbb{Q}$和$\mathbb{Z}/2$不是生成元，因为从$\mathbb{Q}^n$或$(\mathbb{Z}/2)^n$到$\mathbb{Z}$的每个映射都是$0$。

::: definition def:mrt-progenerator (产电装置)
**投射生成元**是指有限生成的投射生成元。
:::

::: lean def:mrt-progenerator
:::

## 由幂等元生成的模

设$e$是$R$中的幂等元。左理想$Re$是$R$的直和因子，因为$R = Re \oplus R(1 - e)$，所以它是有限生成的投射模。双边理想$ReR$由所有和$\sum_i a_i e b_i$组成。若$ReR = R$，则称$e$为满的。

::: proposition prop:mrt-full-idempotent (模$Re$) {lean="none: this library has stated only part 1, on the maps out of the module"}
设$e$是环$R$中的幂等元，$M$是左$R$-模。

1. 映射$f \mapsto f(e)$是群$\operatorname{Hom}_R(Re, M) \to eM$的同构。
2. $\operatorname{End}_R(Re) \cong (eRe)^{\mathrm{op}}$；元素$ebe$按$x \mapsto xebe$作用。
3. $Re$是生成元当且仅当$e$是满的。
:::

::: proof
1. $f(e) = f(ee) = ef(e)$属于$eM$。该映射是单射，因为对所有$a$都有$f(ae) = af(e)$。对$m \in eM$，映射$ae \mapsto aem = am$是良定义的，因为由$ae = 0$可得$aem = 0$，并且它把$e$映到$em = m$。

2. 取$M = Re$的情形 1：自同态$f$是$x \mapsto xf(e)$，其中$f(e) \in eRe$。映射$f \mapsto f(e)$把$f \circ g$映到$g(e)f(e)$，因为$(f \circ g)(e) = f(g(e)) = g(e)f(e)$。所以它是到$(eRe)^{\mathrm{op}}$上的同构。

3. 由 1 可知，映射$Re \to R$是$x \mapsto xc$且$c \in eR$，所以每个映射$(Re)^n \to R$的像都在$ReR$中。若$Re$是生成元，则由@lem:mrt-generator知这样的映射是满射，故$ReR = R$。反之，若$1 = \sum_{i=1}^n a_i e b_i$，则从$(Re)^n$到$R$的映射$(x_i) \mapsto \sum_i x_i e b_i$把$(a_1e, \dots, a_ne)$映到$1$。所以它是满射，且$Re$是生成元。
:::

::: example ex:mrt-matrix-progenerator (矩阵环的满幂等元)
在$S = M_n(R)$中取$e = E_{11}$。每个矩阵单位都可用$E_{ij} = E_{i1}E_{11}E_{1j}$表示，而$rE_{ij}$张成$S$，所以$E_{11}$是满的。环$E_{11}SE_{11}$是形如$rE_{11}$的矩阵的集合，同构于$R$。所以$SE_{11}$，即第一列以外元素全为$0$的矩阵，是一个投射生成元，其自同态环为$R^{\mathrm{op}}$，并且$\operatorname{Hom}_S(SE_{11}, N) \cong E_{11}N$。
:::

::: example ex:mrt-triangular-not-full (三角环中非满的幂等元)
设$\Lambda = T_2(k)$是定义在域$k$上的上三角$2 \times 2$矩阵环，其基为$E_{11}$、$E_{12}$、$E_{22}$。非零乘积$aE_{11}b$为$E_{11}$和$E_{11}E_{11}E_{12} = E_{12}$，因此$\Lambda E_{11}\Lambda = kE_{11} + kE_{12}$。非零乘积$aE_{22}b$为$E_{22}$和$E_{12}E_{22}E_{22} = E_{12}$，因此$\Lambda E_{22}\Lambda = kE_{12} + kE_{22}$。两个理想均不包含$1$。所以射影模$\Lambda E_{11} = kE_{11}$和$\Lambda E_{22} = kE_{12} + kE_{22}$不是生成元。
:::

对$R = M_2(k)$和$P = RE_{11}$，@fig:mrt-progenerator表明$R$是$P^n$的直和因子，这里取$n = 2$。

::: figure fig:mrt-progenerator {fig=a6-mrt-progenerator width=0.9}
$R = M_2(k)$的生成元$P = RE_{11}$，用矩阵位置的集合表示。左图：$P$是第一列。中图：$x \mapsto xE_{12}$把$P$满射到第二列$RE_{22}$，且它是单射，所以$RE_{22} \cong P$。右图：$R = RE_{11} \oplus RE_{22} \cong P^2$。
:::

::: check chk:mrt-progenerators
1. $\mathbb{Z}/3$是$\mathbb{Z}$上的一个生成元吗？理由是什么？
2. $M_2(k)$中幂等元$E_{22}$是满的吗？
3. 由@prop:mrt-full-idempotent和$e = 1$，$\operatorname{End}_R(R)$是什么？
:::
