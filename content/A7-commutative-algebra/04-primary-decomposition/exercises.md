---
title: 练习
---

::: exercise exr:pdec-integers {level=1}
求$(12)$在$\mathbb{Z}$中的极小准素分解，以及$(x^3 - x^2)$在$k[x]$中的极小准素分解。每种情况下列出各准素分支的根，并指出哪些根是嵌入素理想。
:::

::: exercise exr:pdec-ass-z12 {level=1}
求出$\mathbb{Z}/12$的十二个类各自的零化子，并验证$\operatorname{Ass} \mathbb{Z}/12 = \{(2), (3)\}$。然后证明：对每个$n \ge 2$，$\operatorname{Ass} \mathbb{Z}/n$正是所有满足$p$是$n$的素因子的$(p)$组成的集合。
:::

::: exercise exr:pdec-not-power {level=1}
证明$(x^2, y)$在$k[x, y]$中是准素理想，并且它不是某个素理想的幂。
:::

::: exercise exr:pdec-maximal-radical {level=2}
详细证明@prop:pdec-maximal-radical。

1. 证明：只有一个素理想的环，其每个元素要么是可逆元，要么是幂零元。
2. 推导出该命题，并证明：对素数$p$和$n \ge 1$，$(p^n, x)$在$\mathbb{Z}[x]$中是$(p, x)$-准素理想。
3. 证明$(x^2)$在$k[x, y]$中是准素理想，且它的根不是极大理想。因此该命题的逆命题不成立。
:::

::: exercise exr:pdec-power-not-primary {level=2}
补全@prop:pdec-power-not-primary的证明步骤，其中$A = k[x, y, z]/(xy - z^2)$。

1. 证明单项式$x^a y^b$和$x^a y^b z$的类在$k$上构成$A$的一组基。由此推出$A$是分次环，且$x \notin \mathfrak{p}^2$。
2. 证明$A/\mathfrak{p} \cong k[y]$和$A/(x) \cong k[y, z]/(z^2)$。
3. 证明$k[y, z]/(z^2)$的每个零因子都在$(z)$中，且$(x)$是$\mathfrak{p}$-准素理想。
:::

::: exercise exr:pdec-staircase {level=2}
设$A = k[x, y]$中的$I = (x^2, xy, y^3)$。

1. 证明$I = (x^2, y) \cap (x, y^3)$，并证明$(x^2, y)$和$(x, y^3)$都是不可约理想。
2. 证明$I = (x^2, y) \cap (x + y^2, y^3)$，并证明$(x + y^2, y^3)$不可约。
3. 在$I$的分解中，素元与不可约元有何独特之处？
:::

::: exercise exr:pdec-ass-axes {level=2}
求作为$k[x, y]$上模的$k[x, y]/(xy)$和$k[x, y]/(x^2, xy)$的$\operatorname{Ass}$。对每个素理想，给出一个以它为自身零化子的类。描述每个环的零因子。
:::

::: exercise exr:pdec-symbolic-square {level=2}
设 $A = k[x, y, z]/(xy - z^2)$ 和 $\mathfrak{p} = (x, z)$。证明 $x \in \mathfrak{p}^{(2)}$ 和 $x \notin \mathfrak{p}^2$。推得 $\mathfrak{p}^{(2)} = (x)$。也证明 $z \notin \mathfrak{p}^{(2)}$。
:::

::: exercise exr:pdec-variables {level=2}
设$A = k[x_1, \dots, x_n]$，$\mathfrak{p} = (x_1, \dots, x_r)$，且$1 \le r \le n$。证明对每个$m \ge 1$，$\mathfrak{p}^m$是$\mathfrak{p}$-准素理想，并推出$\mathfrak{p}^{(m)} = \mathfrak{p}^m$。参照@lem:pdec-monomial-pieces第1部分的证明。
:::

::: exercise exr:pdec-first-uniqueness {level=3}
写出@thm:pdec-first-uniqueness的证明。

1. 证明$(I : x) = \bigcap_i (\mathfrak{q}_i : x)$，并证明有限个理想之交的根等于它们各自根的交。
2. 证明：包含有限个理想之交的素理想，必包含其中至少一个理想。
3. 证明$(x) = (x) \cap (x, y)$在$k[x, y]$中，且$(x, y)$不是任何$((x) : a)$的根。@def:pdec-minimal-decomposition中的哪个条件不成立？
:::

::: exercise exr:pdec-zero-divisors {level=3}
1. 证明@thm:pdec-zero-divisors，并证明当$A$是诺特环时，满足$M \neq 0$的$\operatorname{Ass} M$非空。
2. 设$A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$。证明$A$恰有一个素理想$\mathfrak{m} = (x_1, x_2, \dots)$，且$A$中没有任何元素的零化子是$\mathfrak{m}$。
3. 推导出$\operatorname{Ass}_A A$为空集，并且第1部分中的两个结论对$M = A$均不成立。
:::

::: exercise exr:pdec-second-uniqueness {level=3}
设$I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$为一个极小素分解，其素因子为$\mathfrak{p}_i$。若一组素因子$\Sigma$满足$\mathfrak{p}_j \subseteq \mathfrak{p}_i$且$\mathfrak{p}_i \in \Sigma$蕴含$\mathfrak{p}_j \in \Sigma$，则称这组素因子为孤立的。

1. 素理想回避：证明包含在有限个素理想之并中的理想，必包含在其中某一个素理想中。
2. 设$S = A \setminus \bigcup_{\mathfrak{p}_i \in \Sigma} \mathfrak{p}_i$。证明$S$是乘法封闭集，且$\mathfrak{p}_j \cap S = \emptyset$当且仅当$\mathfrak{p}_j \in \Sigma$。
3. 证明$\bigcap_{\mathfrak{p}_i \in \Sigma} \mathfrak{q}_i = \{a \in A : sa \in I \text{ for some } s \in S\}$。由此推出@thm:pdec-second-uniqueness，并求出$(x^2, xy)$的孤立集。
:::

::: exercise exr:pdec-monomial {level=3}
1. 证明@prop:pdec-monomial，并举一个例子说明当$u$和$v$共享一个变量时，该结论不成立。
2. 手算$(xy, xz, yz)$在$k[x, y, z]$中的分解，并通过求三个素理想的交来验证@eq:pdec-three-lines。
3. 证明该分解是极小的，并且它的每个素理想都是孤立的。
:::

::: exercise exr:pdec-monomial-witness {level=3}
设$I$是$A = k[x_1, \dots, x_n]$的一个单项式理想，$L$为其极小生成元的最小公倍数。

1. 证明$A/I$的每个相伴素理想都具有形式$(I : m)$，其中$m$是单项式。使用@eq:pdec-split、@lem:pdec-monomial-pieces以及@prop:pdec-ass-decomposition的证明。
2. 证明$m$可选为$L$的因数。比较$(I : m)$与$(I : m')$，其中$m'$将$m$的每个指数限制在$L$的对应指数之下。
3. 证明：对整除$L$的有限个单项式$m$，$\operatorname{Ass}(A/I)$正是这些$(I : m)$中所含素理想的集合。
:::

::: exercise exr:pdec-lasker {level=4 source=lasker1905}
拉斯克证明了：系数为复数或整数的多项式环中，每个理想都是有限个准素理想的交。任意域上同样如此。

1. 由A4第11章的希尔伯特基定理和A4的@thm:noeth-lasker-noether推出这一点。
2. 较早的定义称理想$\mathfrak{q} \neq A$是准素的，如果对任意理想$J$和$K$，$JK \subseteq \mathfrak{q}$且$J \not\subseteq \mathfrak{q}$蕴含$K \subseteq \operatorname{rad}(\mathfrak{q})$。证明它与A4的@def:noeth-primary一致。
3. 在$\mathbb{Z}[x]$中，证明$(4, 2x) = (2) \cap (4, x)$是极小准素分解，并找出它的嵌入素理想。
:::

::: exercise exr:pdec-macaulay {level=4 source=macaulay1916}
麦克雷把一个理想称为无混合的，如果它的所有准素分量的维数都相同。特别地，无混合的理想没有嵌入素理想。

1. 证明$(x^2, xy)$在$k[x, y]$中有嵌入素理想，因此不是无混合的。
2. 设$f \in k[x_1, \dots, x_n]$既不是$0$，也不是单位，其分解为$f = c f_1^{e_1} \cdots f_r^{e_r}$，其中各因子互异且不可约。证明$(f) = (f_1^{e_1}) \cap \dots \cap (f_r^{e_r})$是极小准素分解，且没有嵌入素理想。
3. 证明$(xy, xz) = (x) \cap (y, z)$在$k[x, y, z]$中成立。它没有嵌入素理想。为什么它在麦克雷的意义下不是无混合的？
:::

::: exercise exr:pdec-compute {level=2 compute=true}
在$k[x, y, z]$中对$I = (x^3, x^2 y, x y^2 z, z^2)$运行@alg:pdec-monomial和@alg:pdec-associated。检查$I = (x, z)^2 \cap (x^3, x^2 y, y^2, z^2)$和$\operatorname{Ass}(A/I) = \{(x, z), (x, y, z)\}$，其中$(x, y, z)$是嵌入素理想。找出一个单项式$m$，使$(I : m) = (x, y, z)$。
:::

::: exercise exr:pdec-lean {level=2 lean=true}
在 Mathlib 中，准素理想定义为`Ideal.IsPrimary`。证明它的根是素理想。

```lean
import Mathlib

example (R : Type*) [CommRing R] {I : Ideal R} (hI : I.IsPrimary) :
    I.radical.IsPrime := by
  sorry
```
:::
