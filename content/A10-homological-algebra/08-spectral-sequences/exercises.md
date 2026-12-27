---
title: 练习
---

::: exercise exr:spsq-target {level=1}
1. 从位置$(2, 5)$出发的$d_3$在哪里终止？
2. 哪个微分从$(0, 4)$到$(4, 1)$？
3. 在同调中，从位置$(5, 3)$出发的$d^3$在哪里终止？
:::

::: exercise exr:spsq-one-row {level=1}
设 $E_2^{p,q} \Rightarrow H^{p+q}$，且对所有 $q \neq b$有 $E_2^{p,q} = 0$。证明对所有 $n$有 $H^n \cong E_2^{n-b,b}$。
:::

::: exercise exr:spsq-last-page {level=1}
设$E$是始于$a = 2$的第一象限谱序列。能到达$(3, 0)$的最后一个微分在第几页？它从哪里出发？从第几页起，位于$(3, 0)$的对象等于$E_\infty^{3,0}$？
:::

::: exercise exr:spsq-checkerboard {level=1}
设$E_2^{p,q} \Rightarrow H^{p+q}$为第一象限谱序列，当$p$或$q$为奇数时，满足$E_2^{p,q} = 0$。证明其在第$2$页上退化。对于向量空间，将$\dim H^n$用第$2$页表示。
:::

::: exercise exr:spsq-edge {level=2}
证明 @prop:spsq-edge。
:::

::: exercise exr:spsq-two-columns {level=2}
证明 @prop:spsq-two-columns。当两列是 $0$ 和 $2$ 时，为何该序列不符合这种形式？
:::

::: exercise exr:spsq-euler {level=2}
1. 证明 @eq:spsq-euler。
2. 设$A^p$和$B^q$是向量空间，除有限多个指标外均为$0$，且都是有限维的，并设$E_2^{p,q} = A^p \otimes B^q$。证明极限的欧拉特征等于$A$和$B$的欧拉特征的乘积。
:::

::: exercise exr:spsq-homology-five {level=2}
设$E^2_{p,q} \Rightarrow H_{p+q}$为同调中的第一象限谱序列。这里$H_n$有递增的滤过$0 = F_{-1}H_n \subseteq F_0H_n \subseteq \cdots \subseteq F_nH_n = H_n$，其中$E^\infty_{p,q} \cong F_pH_{p+q}/F_{p-1}H_{p+q}$。证明
$$ H_2 \to E^2_{2,0} \xrightarrow{\ d^2\ } E^2_{0,1} \to H_1 \to E^2_{1,0} \to 0 $$
是精确的。
:::

::: exercise exr:spsq-injective-couple {level=2}
1. 在精确对中，设$i$是单射。证明所有$d_r$都是$0$，且对所有$r$有$E_r = E \cong D/iD$。
2. 对$D = K[t]$，求所有页，其中$i$是乘以$t^2$的映射。
3. 当$i$是满射时，有什么结论？
:::

::: exercise exr:spsq-order {level=2}
设$E_2^{p,q} \Rightarrow H^{p+q}$为有限阿贝尔群的第一象限谱序列。

1. 证明$\lvert H^n \rvert$整除$E_2^{p,q}$的阶的乘积，其中$p + q = n$。
2. 设$E_2^{0,1} = \mathbb{Z}/4$，$E_2^{1,0} = \mathbb{Z}/3$，$E_2^{2,0} = \mathbb{Z}/2$，其余位置为$0$。求所有可能的$H^1$和$H^2$。
:::

::: exercise exr:spsq-one-step {level=3}
对$r$用归纳法证明@prop:spsq-explicit。同时证明$j_r(i^{r-1}x) = [jx]$和$k_r[e] = ke$。
:::

::: exercise exr:spsq-limit-iso {level=3}
设$f\colon E \to E'$和$h\colon H \to H'$相容，其中$E$和$E'$收敛。

1. 举一个域上的例子，其中所有$h^n$都是同构，但没有任何$f_r$是同构。（提示：取$E = 0$。）
2. 举一个例子，使得$h$是同构，而$f_\infty$不是。
3. 假设所有$h^n$都是同构映射，且$f_\infty$在所有位置上都是满射。证明$f_\infty$是同构映射。
:::

::: exercise exr:spsq-seven-term {level=3}
设$E_2^{p,q} \Rightarrow H^{p+q}$位于第一象限，设$N$是边态射$H^2 \to E_2^{0,2}$的核。证明序列
$$ 0 \to E_2^{1,0} \to H^1 \to E_2^{0,1} \xrightarrow{d_2} E_2^{2,0} \to N \to E_2^{1,1} \xrightarrow{d_2} E_2^{3,0} $$
是精确的。
:::

::: exercise exr:spsq-bockstein-torsion {level=3}
在@ex:spsq-bockstein的对中，设所有$H^n(C)$都是有限生成的。对$s \geq 1$，令$c_s^n$为$H^n(C)$分解成素数幂或无限阶循环群时，形如$\mathbb{Z}/\ell^s$的直和项的个数。

1. 证明$E_r$在度$n$上关于$\mathbb{F}_\ell$的维数为$\operatorname{rank} H^n(C) + \sum_{s \geq r} (c_s^n + c_s^{n+1})$。（提示：使用@eq:spsq-explicit，先对$\operatorname{im} j$，再对$\operatorname{im} k$。）
2. 求$d_r$从度$n$到度$n + 1$的秩。
3. 所有页合起来给出了关于$H(C)$的哪些信息？
:::

::: exercise exr:spsq-realize {level=4 source=weibel1994}
项目。对于第一象限中哪些维数族$e_2(p, q)$和$e_\infty(p, q)$，存在以这些页$2$和$\infty$为页的、有限维向量空间的收敛谱序列？

1. 此式成立当且仅当$e_2 - e_\infty$是若干对的和。一对在位置$(p, q)$和$(p + r, q - r + 1)$上分别具有值$1$，对于某个$r \geq 2$，其余位置上的值为$0$。
2. 举一个例子，满足$e_\infty = 0$，其中$e_2$的欧拉特征为$0$，但不存在这样的谱序列。
3. 现在考虑有限生成阿贝尔群。设只有$E_2^{0,1}$和$E_2^{2,0}$非零。哪些数对$(H^1, H^2)$会出现？然后加入$E_2^{1,0}$。
:::

::: exercise exr:spsq-conditional {level=4 source=boardman1999}
设$C = F^0C \supseteq F^1C \supseteq \cdots$是带有无穷多步的滤过复形。Boardman 说，如果对所有$n$都有$\lim_p H^n(F^pC) = 0$和$R^1\lim_p H^n(F^pC) = 0$，则它的谱序列条件收敛于$H(C)$。

1. 设$C = \mathbb{Z}$在度$0$，其中对素数$\ell$有$F^p = \ell^p\mathbb{Z}$。求所有页。证明第一个条件成立，第二个条件不成立。
2. 设$C' = \mathbb{Z}_\ell$，其中$F^p = \ell^p\mathbb{Z}_\ell$。证明两个条件都成立，且$C \to C'$在页$1$上是同构，但在上同调上不是同构。@thm:spsq-mapping的哪个假设不成立？
3. 项目。阅读 Boardman 论文的第 5 到第 7 节。要在条件收敛之外再加什么条件，才能让$H(C)$的滤过的层就是极限页，并且在无穷远处没有损失？验证当所有群$E_1^{p,q}$都是有限群时该条件成立。
:::

::: exercise exr:spsq-compute-random {level=2 compute=true}
编写一个程序，生成$\mathbb{F}_2$上的随机滤过复形，使其在$6$层中有$60$个基元素，次数为$0$、$1$和$2$。用@alg:spsq-pages求每一页的总维数。验证最后一页的维数等于上同调的维数，后者由秩算出。
:::

::: exercise exr:spsq-lean-row {level=2 lean=true}
设谱序列的第二页在行$q = 0$之外为$0$。证明它的微分为$0$。

```lean
import Mathlib

open CategoryTheory Limits

example {C : Type*} [Category C] [Abelian C]
    (E : E₂CohomologicalSpectralSequence C)
    (h : ∀ pq : ℤ × ℤ, pq.2 ≠ 0 → IsZero ((E.page 2).X pq))
    (pq pq' : ℤ × ℤ) : (E.page 2).d pq pq' = 0 := by
  sorry
```
:::

::: lean exr:spsq-lean-row
:::
