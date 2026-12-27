---
title: 练习
---

::: exercise exr:lwit-add-three {level=1}
在$W_2(\mathbb{F}_3)$中计算$(1, 0) + (1, 0)$，使用$S_1$。这是$\mathbb{Z}/9$中的哪个数？验证你的答案。
:::

::: exercise exr:lwit-ghost-teichmuller {level=1}
设$A$是环，$a \in A$。求$[a]$和$[a] + [-a]$的幽灵分量。然后在$W(\mathbb{Z})$中计算$[1] + [-1]$的前两个分量，其中$p = 2$。
:::

::: exercise exr:lwit-z-four {level=1}
写出$W_2(\mathbb{F}_2)$的加法表。由此读出它与$\mathbb{Z}/4$的一个同构。
:::

::: exercise exr:lwit-two {level=1}
设 $x = 2 \in W(\mathbb{F}_2) = \mathbb{Z}_2$。求 $F(x)$、$V(x)$ 和 $V(x) + 1$ 的分量。它们是哪些 $2$-进数？
:::

::: exercise exr:lwit-product-one {level=2}
对每个素数 $p$ 计算 $P_1$。设 $pA = 0$，设 $a \in A$ 为一个单位。在 $W_2(A)$ 中求 $(a, b)$ 的逆元。
:::

::: exercise exr:lwit-s-two {level=2}
设 $p = 2$。由 $S_0$ 和 $S_1$ 计算 $S_2$。检验 @eq:lwit-s-two-short，并在 $W_3(\mathbb{F}_2)$ 中用 $S_2$ 代替 $(1, 1, 1) + (1, 0, 0)$。
:::

::: exercise exr:lwit-p-invertible {level=2}
设$p$在$A$中可逆。证明幽灵映射是同构$W(A) \to A^{\mathbb{N}}$。哪些$A^{\mathbb{N}}$中的映射对应于$F$和$V$？$W(\mathbb{Q})$是整环吗？
:::

::: exercise exr:lwit-torsion {level=2}
设 $A = \mathbb{F}_2[x]/(x^2)$。找一个非零的 $y \in W(A)$，满足 $2y = 0$。然后令 $A$为任意一个满足 $pA = 0$的环。证明：$W(A)$中存在一个非零元素 $y$，满足 $py = 0$，当且仅当 $A$中存在一个幂零元。
:::

::: exercise exr:lwit-units {level=2}
设 $pA = 0$。

1. 证明 $V^iW(A) \cdot V^jW(A) \subseteq V^{i + j}W(A)$。
2. 证明$x \in W(A)$是单位当且仅当$x_0$是$A$的单位。
3. $W_n(\mathbb{F}_q)$有多少个单位？
:::

::: exercise exr:lwit-v-additive {level=2}
使用幽灵映射证明$V$是可加的。得出结论：
$$ S_n(0, X_0, \dots, X_{n - 1}; \, 0, Y_0, \dots, Y_{n - 1}) = S_{n - 1}(X_0, \dots, X_{n - 1}; \, Y_0, \dots, Y_{n - 1}) , \qquad n \geq 1 . $$
是否存在这样的规则，用$P_n$代替$S_n$？
:::

::: exercise exr:lwit-f-minus-one {level=2}
证明$F - 1$将$W(\bar{\mathbb{F}}_p)$映射到自身，且其核是$\mathbb{Z}_p$。$F - 1$在$W(\mathbb{F}_p)$上是什么？
:::

::: exercise exr:lwit-domain {level=3}
设$A$是特征为$p$的整环。证明$W(A)$也是特征为$0$的整环。不要假设$A$是完美域。
:::

::: exercise exr:lwit-section {level=3}
设 $\mathcal{O}$ 是 $K_f$ 对 $\mathbb{Q}_p$ 的无分歧扩张的整数环，其剩余域为 $k$，自同构为 $\varphi$ 作用于 @cor:lwit-unramified。

1. 证明存在唯一一个映射 $s: \mathcal{O} \to W(\mathcal{O})$，使得对所有 $w_n(s(x)) = \varphi^n(x)$ 和 $x$ 有 $n$，且 $s$ 是一个单射环同态。
2. 证明$\mathcal{O} \to W(\mathcal{O}) \to W(k)$是@cor:lwit-unramified中逆映射的同构。
3. 求$s(p)$的前两个分量。
:::

::: exercise exr:lwit-not-noetherian {level=3}
设$k$是一个特征为$p$且不完美的域，设$\mathfrak{a} = VW(k)$。

1. 证明 $\mathfrak{a}^2 = V(pW(k))$。
2. 对于$n \geq 1$，设$M_n \subseteq \mathfrak{a}/\mathfrak{a}^2$是$V^nW(k)$的像。证明$M_{n + 1} \neq M_n$对$n \geq 2$成立。取一个不是$p$次幂的元素$b \in k$。
3. 推得$\mathfrak{a}$不是有限生成的。因此$W(k)$不是诺特环。
:::

::: exercise exr:lwit-fixed-vectors {level=3}
设$W = W(\bar{\mathbb{F}}_p)$，并设$M$是秩为$2$的自由$W$-模。设$\Phi: M \to M$是可加的，且对$x \in W$、$m \in M$满足$\Phi(xm) = F(x)\Phi(m)$，并且是双射。

1. 找出$M/pM$的一个基，该基由$\Phi$的固定向量构成。从一个非零的固定向量开始。
2. 将其提升为$M$的一个基，该基中的向量是$\Phi$的固定向量。
3. 证明$\Phi$的固定向量构成一个自由$\mathbb{Z}_p$-模，秩为$2$。
:::

::: exercise exr:lwit-upper-breaks {level=4 source=thomas2005}
设$K = \mathbb{F}_p((t))$，$a = (a_0, a_1) \in W_2(K)$。假设$a_0$和$a_1$是关于$t^{-1}$的多项式，其中只出现与$p$互素的指数。设$m_0$为$a_0$关于$t^{-1}$的次数，并假设$a_0 \neq 0$。设$m_1$为$a_1$的次数，若$a_1 = 0$，则$m_1 = 0$。设$\wp(y) = a$。证明$K(y)/K$是完全分岔的，次数为$p^2$，并且在@def:lrmg-upper的上编号中其断裂点为
$$ m_0 \qquad \text{and} \qquad \max(p\,m_0, m_1) . $$

1. 处理较低的一步$K_1 = K(y_0)$。
2. 对于$a_1 = 0$求$y_1^p - y_1$在$K_1$中的估值，然后求$K(y)/K_1$的下断点和第二个上断点。
3. 一般情形使用$a = [a_0] + V[a_1]$。
:::

::: exercise exr:lwit-compute {level=2 compute=true}
计算$S_0, \dots, S_4$对于$p = 2$。统计项数，并找出绝对值最大的系数。然后把$S_n$看作$\mathbb{F}_2$上的函数：将系数模$2$约化，并把每个幂$x^m$（$m \geq 1$）替换为$x$。还剩下多少项？解释这个数目。
:::

::: exercise exr:lwit-lean {level=2 lean=true}
在 Lean 中配合 Mathlib，说明`WittVector p (ZMod p)`和`ℤ_[p]`是同构环，并用`WittVector.equiv`证明。然后证明这一同构将`verschiebung x`映为`p`倍的`x`的像。
:::

::: lean exr:lwit-lean
:::

## 谈谈它

- *教它。* 向一个了解普通进位的朋友解释，为什么 $[a] + [b]$ 的进位是一个多项式。使用 $\mathbb{Z}_5$ 和 @fig:lwit-carry。
- 本章的证明中，哪些地方用了$k$是完美的这一性质？若去掉这一条件，各个结果还剩下什么？
- 项目：编写一个程序，为不超过$31$的素数绘制第一个进位$c(a, b)$的表。你看到了哪些对称性？其中哪些可以从@eq:lwit-carry证明？
