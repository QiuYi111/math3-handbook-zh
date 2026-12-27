---
title: 练习
---

这里 $k$ 是一个域，$P$、$Q$ 和 $Q'$ 是 @sec:dede-opening 的理想，而 $v_{\mathfrak{p}}$ 是戴德金整环的非零素理想 $\mathfrak{p}$ 的赋值。

::: exercise exr:dede-p-squared {level=1}
设 $A = \mathbb{Z}[\sqrt{-5}]$。用生成元 $2$ 和 $1 + \sqrt{-5}$ 计算 $P^2$，并证明 $P^2 = (2)$。由此推出 $P^{-1} = A + \tfrac12(1 + \sqrt{-5})A$。
:::

::: exercise exr:dede-z-p {level=1}
设 $p$ 是素数。从定义出发证明：$v_p$ 是 $\mathbb{Q}$ 上的离散赋值，它的赋值环是 $\mathbb{Z}_{(p)}$，且 $p$ 是素元。列出 $\mathbb{Z}_{(p)}$ 的所有理想。
:::

::: exercise exr:dede-power-series {level=1}
证明：常数项非零的 $k[[x]]$ 级数是可逆元。由此推出，$k[[x]]$ 的分式域中的非零元素都可以写成 $x^nu$ 的形式，其中 $n \in \mathbb{Z}$，而 $u$ 是可逆元，并且 $k[[x]]$ 是离散赋值环。
:::

::: exercise exr:dede-which {level=1}
对下列整环 $\mathbb{Q}$、$\mathbb{Z}_{(5)}$、$\mathbb{Z}[1/5]$、$\mathbb{Z}[\sqrt{-3}]$、$k[x, y]$ 以及 @ex:dede-lex 的环，分别判断它是赋值环、离散赋值环还是戴德金整环。
:::

::: exercise exr:dede-intersection {level=2}
设 $A$ 是域 $K$ 的一个子环，且 $\alpha \in K$ 在 $A$ 上不是整的。

1. 证明 $\alpha^{-1}$ 不是 $A[\alpha^{-1}]$ 的单位。
2. 使用@thm:dede-existence求出$K$的一个赋值环$V$，满足$A \subseteq V$和$\alpha \notin V$。这完成了@cor:dede-intersection的证明。
:::

::: exercise exr:dede-lex {level=2}
设$V \subset k(x, y)$为@ex:dede-lex的赋值环。

1. 证明 $v(k(x, y)^\times) = \mathbb{Z}^2$，并证明 $V/(y) \cong k$。
2. 设 $W = k(y)[x]_{(x)}$，记 $h(0, y) \in k(y)$为 $h \in W$在 $x \mapsto 0$下的像。证明 $V = \{h \in W : h(0, y) \in k[y]_{(y)}\}$。
3. 证明对 $V$ 的素理想 $\mathfrak{p} = xW$，有 $W = V_{\mathfrak{p}}$。
:::

::: exercise exr:dede-three-splits {level=2}
设 $A = \mathbb{Z}[\sqrt{-5}]$。

1. 用范数和包含关系证明 $QQ' = (3)$、$PQ = (1 + \sqrt{-5})$ 和 $PQ' = (1 - \sqrt{-5})$。
2. 分解 $(21)$，并求出 $21$ 分解为不可约数的所有方式，不计顺序和可逆元。
:::

::: exercise exr:dede-two-generators {level=2}
设 $A$ 是戴德金整环，$I$ 是非零理想。

1. 对于非零素理想 $\mathfrak{p}$ 和整数 $n \ge 1$，证明 $A/\mathfrak{p}^n$ 的每个理想都是主理想。
2. 证明 $A/I$ 的每个理想都是主理想。
3. 由第 2 部分推出，$A$ 的理想满足 @prop:dede-two-generators。
:::

::: exercise exr:dede-semilocal {level=2}
证明：只有有限多个素理想的戴德金整环是主理想整环。你的证明涵盖域的情形吗？
:::

::: exercise exr:dede-hyperelliptic {level=2}
设 $k$ 的特征不是 $2$，设 $f \in k[x]$ 是无平方因子的多项式，次数至少为 $1$，并且设 $B = k[x, y]/(y^2 - f)$。

1. 证明 $B$ 是 $k[x]$ 在 $k(x)(\sqrt f)$ 中的整闭包。由此推出 $B$ 是戴德金整环。
2. 证明 $k[x, y]/(y^2 - x^2(x + 1))$ 是整环，但不是戴德金整环。
:::

::: exercise exr:dede-dvr {level=3}
设$A$是一个维数为$1$的诺特局部整环，其极大理想为$\mathfrak{m}$。

1. 证明@thm:dede-dvr的条件等价于以下各项：(5) $\dim_{A/\mathfrak{m}} \mathfrak{m}/\mathfrak{m}^2 = 1$；(6) $A$是赋值环。
2. 用@eq:dede-inverse的语言证明定理中从第2步到第3步的推导。证明$\mathfrak{m}^{-1} \ne A$，并证明若$A$是积分闭的，则$\mathfrak{m}\mathfrak{m}^{-1} = A$成立。然后证明局部整环的可逆理想是主理想。
:::

::: exercise exr:dede-factorization {level=3}
不用逆理想，证明 @thm:dede-factorization 的第 1 部分。设 $I$ 是戴德金整环 $A$ 的非零理想。

1. 证明只有有限多个素理想包含 $I$。
2. 对于非零素理想 $\mathfrak{p}$，设指数 $n_{\mathfrak{p}}$ 满足 $IA_{\mathfrak{p}} = \mathfrak{p}^{n_{\mathfrak{p}}}A_{\mathfrak{p}}$。证明 $I$ 和 $\prod_{\mathfrak{p}} \mathfrak{p}^{n_{\mathfrak{p}}}$ 在每个极大理想处的局部化相同，并由此得出它们相等。
3. 证明指数由$I$决定。
:::

::: exercise exr:dede-class-group {level=3}
证明@prop:dede-class-z-sqrt-5无需使用格子。设$A = \mathbb{Z}[\sqrt{-5}]$和$K = \mathbb{Q}(\sqrt{-5})$，满足$N(a + b\sqrt{-5}) = a^2 + 5b^2$对于$a, b \in \mathbb{Q}$。

1. 证明：对每个 $\alpha \in K$，都存在 $t \in \{1, 2\}$ 和 $\gamma \in A$，使得 $N(t\alpha - \gamma) < 1$。
2. 设$I$为非零理想，$\beta \in I$为范数最小的非零元素。证明$2I \subseteq \beta A$。
3. 由此推出，每个类都包含一个整除 $(2)$ 的理想，并完成证明。
:::

::: exercise exr:dede-sum {level=3}
设$R$是一个戴德金环。

1. 设 $I$ 和 $J$ 是非零理想，存在 $a \in I$、$b \in J$ 使得 $a + b = 1$。证明 $(x, y) \mapsto (x + y, bx - ay)$ 是同构 $I \oplus J \to R \oplus IJ$。写出 $P \oplus Q$ 时的具体形式。
2. 推导@prop:dede-sum及@thm:dede-steinitz的第2部分。
3. 设 $M$、$M'$ 和 $N$ 是有限生成的投射 $R$-模，且满足 $M \oplus N \cong M' \oplus N$。证明 $M \cong M'$。
:::

::: exercise exr:dede-kummer {level=4 source=kummer1847}
库默发现，由一个 23 次单位根生成的整数并不具有唯一分解性。设 $\zeta = e^{2\pi i/23}$ 和 $A = \mathbb{Z}[\zeta]$。

1. 证明 $\zeta \mapsto 2$ 定义了一个从 $A$ 到 $\mathbb{F}_{47}$ 的满环同态。设 $\mathfrak{q}$ 是它的核。那么 $\mathfrak{q}$ 的指数是 $47$。
2. 域 $\mathbb{Q}(\zeta)$ 包含 $\mathbb{Q}(\sqrt{-23})$（A5，@prop:cycl-quadratic-subfield）。证明：从 $\mathbb{Q}(\zeta)$ 到 $\mathbb{Q}$ 的范数把 $A$ 中的元素映成形如 $(a^2 + 23b^2)/4$ 的数，其中 $a, b \in \mathbb{Z}$。
3. 证明 $\mathfrak{q}$ 不是主理想。用库默的话说，$47$ 有一个理想素因子，$A$ 中没有任何元素能代表它。
:::

::: exercise exr:dede-pruefer {level=4 source=prufer1932}
整环 $A$ 称为 *Prüfer 整环*，如果 $A$ 的每个非零有限生成理想都是可逆的。

1. 证明：$A$ 是 Prüfer 整环，当且仅当对每个素理想 $\mathfrak{p}$，$A_{\mathfrak{p}}$ 都是赋值环。
2. 证明：诺特整环是 Prüfer 整环，当且仅当它是戴德金整环。举出一个不是诺特环的 Prüfer 整环。
:::

::: exercise exr:dede-compute {level=2 compute=true}
对于每个素数 $p < 30$，列出 $\mathbb{Z}[\sqrt{-5}]$ 中范数为 $p$ 的素理想。判断哪些是主理想，并给出生成元。将结果与 $p$ 模 $20$ 比较。
:::

::: exercise exr:dede-lean {level=2 lean=true}
主理想整环是戴德金整环。在 Lean 中证明这一点，并找出 Mathlib 中该证明用到的三个关于环的事实。

```lean
import Mathlib

example (A : Type*) [CommRing A] [IsDomain A] [IsPrincipalIdealRing A] :
    IsDedekindDomain A := by
  sorry
```
:::
