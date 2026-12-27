---
title: 收敛
---

## 极限页是哪一页的页

对象$H$（属于$\mathcal{A}$）的一个递减*过滤*是一串子对象$\cdots \supseteq F^pH \supseteq F^{p+1}H \supseteq \cdots$。若对某个$s \leq t$有$F^sH = H$和$F^tH = 0$，则称它是*有限的*。商$F^pH/F^{p+1}H$称为它的*层*。过滤复形$C$的上同调具有这样的过滤：$F^pH^n(C)$是$H^n(F^pC)$的像。

::: definition def:spsq-convergence (收敛) {lean="none: Mathlib has no the convergence of a spectral sequence to a filtered limit"}
设$H^n$（$n \in \mathbb{Z}$）是具有有限过滤的对象。谱序列$E$**收敛**到$H$，如果它的极限页存在，并且存在同构
$$ E_\infty^{p,q} \cong F^pH^{p+q} / F^{p+1}H^{p+q} $$ {#eq:spsq-convergence}
对所有$p$和$q$成立。我们记作$E_a^{p,q} \Rightarrow H^{p+q}$，其中$E_a$是第一页，或我们要指名的另一页。
:::

因此极限页的对角线$p + q = n$具有$H^n$的各层。$H^n$的子对象位于右下端，商位于左上端。@fig:spsq-filtration展示了这一点。对于@sec:spsq-opening的复形，对角线$n = 0$和$n = 1$各有一个类。位于$(2, -2)$的类$x_2$说明$F^2H^0 = H^0$，位于$(0, 1)$的类$y_0$说明$F^1H^1 = 0$。

::: figure fig:spsq-filtration {fig=a10-spsq-filtration width=0.95}
第一象限中极限页的一条对角线。位于$(3, 0)$的对象是$H^3$的子对象$F^3H^3$，每向左上方一步就增加一层。位于$(0, 3)$的对象是商$H^3/F^1H^3$。
:::

同构@eq:spsq-convergence也是数据的一部分。按定义，任何具有有限过滤的对象$H^n$都算作极限，只要它们的层同构于$E_\infty^{p,n-p}$。有用的极限来自一个构造。第9章证明，如果过滤在每个次数上都是有限的，则过滤复形的谱序列收敛到它的上同调。

在第一象限中，$E_\infty^{p,n-p} = 0$当$p < 0$时成立，当$p > n$时也成立。所以$F^pH^n$在$p = 0$以下和$p = n + 1$以上不变，并且
$$ H^n = F^0H^n \supseteq F^1H^n \supseteq \cdots \supseteq F^nH^n \supseteq F^{n+1}H^n = 0 . $$ {#eq:spsq-first-quadrant-filtration}
所以当$n < 0$时$H^n = 0$，且$H^0 = E_\infty^{0,0}$。

## 边

列$p = 0$和行$q = 0$是第一象限的边界。从第$2$页起，没有非零微分进入该列，也没有微分离开该行。所以$E_\infty^{0,n}$是$E_2^{0,n}$的子对象，$E_\infty^{n,0}$是$E_2^{n,0}$的商。

::: proposition prop:spsq-edge (边态射) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
设$E_2^{p,q} \Rightarrow H^{p+q}$位于第一象限。存在态射
$$ E_2^{n,0} \to H^n \to E_2^{0,n} . $$ {#eq:spsq-edge}
第一个的像是$F^nH^n$，核是$B_\infty^{n,0}$。第二个的核是$F^1H^n$，像是$Z_\infty^{0,n}$。这里$Z_\infty$和$B_\infty$属于从第$E_2$页开始的谱序列。
:::

这些就是**边态射**。第一个是满射$E_2^{n,0} \to E_\infty^{n,0}$与$E_\infty^{n,0} \cong F^nH^n \subseteq H^n$的复合。@exr:spsq-edge要求讨论其余部分。在应用中，边态射通常是已知的映射，例如群上同调中的限制或膨胀。此时谱序列衡量这些映射离同构有多远。在@fig:spsq-edges中，微分显示边上的哪些类会丢失。

::: figure fig:spsq-edges {fig=a10-spsq-edges width=0.95}
$n = 3$的两条边。有两个微分到达$(3, 0)$，所以$E_\infty^{3,0}$是$E_2^{3,0}$的商，并映入$H^3$。有三个微分离开$(0, 3)$，所以$E_\infty^{0,3}$是$E_2^{0,3}$的子对象，且$H^3$满射到它上面。
:::

若对所有$q > 0$都有$E_2^{p,q} = 0$，则每个$H^n$都只有一层，且$E_2^{n,0} \to H^n$是同构。若列$p = 0$是唯一的一列，则$H^n \to E_2^{0,n}$也同样成立。

## 比较定理

设$E$收敛到$H$，$E'$收敛到$H'$。若对所有$p$，$h^n$都把$F^pH^n$映入$F^pH'^n$，且各层的态射是$f$在极限页上诱导的那些，则称态射$f\colon E \to E'$与态射$h^n\colon H^n \to H'^n$是*相容的*。

::: theorem thm:spsq-mapping (谱序列的比较) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
设$f$和$h$相容，其中$E$和$E'$分别收敛于$H$和$H'$。

1. 若$f_\infty$在总次数$n$的每个位置处都是单射（满射），则$h^n$是单射（满射）。
2. 若$f_r\colon E_r \to E_r'$对某个$r$在每个位置处都是同构，则所有$h^n$都是同构。
:::

::: proof
第1部分考虑下图
$$ \begin{array}{ccccccccc} 0 & \to & F^{p+1}H^n & \to & F^pH^n & \to & E_\infty^{p,n-p} & \to & 0 \\ & & \downarrow & & \downarrow & & \downarrow & & \\ 0 & \to & F^{p+1}H'^n & \to & F^pH'^n & \to & E_\infty'^{p,n-p} & \to & 0 \end{array} $$ {#eq:spsq-comparison}
对所有 $p$成立。当 $p$ 足够大时，左边的对象是 $0$。如果左端和右端的态射是单射，则根据蛇引理（@thm:chcx-snake），中间的态射也是单射，同样地，对于满射也是如此。通过归纳法，从大的 $p$ 开始，向下到具有 $F^pH^n = H^n$ 和 $F^pH'^n = H'^n$ 的情形，$F^pH^n \to F^pH'^n$ 对所有 $p$ 都是单射（满射）。

对于第2部分，在每个次数上都是同构的复形态射是上同调上的同构。所以$f_{r+1}$是同构，由归纳法，所有满足$s \geq r$的$f_s$也都是同构。在@prop:spsq-cycles-boundaries的记号中，取$a = r$，态射$f_r$把两个序列的$Z_s$和$B_s$等同起来。所以$f_\infty$是同构，于是第1部分适用。
:::

定理需要态射$h^n$。两个页同构的谱序列可以有不同的极限，如@sec:spsq-extension所示。第2部分不成立逆命题：$h$可以是同构，而没有一个$f_r$是同构（@exr:spsq-limit-iso）。

::: check chk:spsq-convergence
1. 设$E_2^{p,q} \Rightarrow H^{p+q}$位于第一象限，且每个向量空间都是有限维的。证明$\dim H^n \leq \sum_{p+q=n} \dim E_2^{p,q}$。对所有$n$都取等号是什么时候？
2. $E_2$中的哪些对象在扩张的意义下决定$H^1$？
3. 第一象限的谱序列对所有$n > 0$都有$H^n = 0$。关于$E_\infty$，你能知道什么？
:::
