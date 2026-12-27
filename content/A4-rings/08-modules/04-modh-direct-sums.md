---
title: 直和与直积
---

## 外直和

::: definition def:modh-direct-sum (模的直和)
设$M_1, \dots, M_k$是$R$-模。它们的**模的直和**$M_1 \oplus \dots \oplus M_k$是由满足$m_i \in M_i$的元组$(m_1, \dots, m_k)$组成的集合，加法和数乘都逐分量进行。
:::

::: lean def:modh-direct-sum
:::

公理逐分量成立。模$R^n$是$n$个$R$的直和。对两个模，映射
$$ \iota_1(m) = (m, 0), \quad \iota_2(n) = (0, n), \quad p_1(m, n) = m, \quad p_2(m, n) = n $$
是同态，满足$p_1 \iota_1 = \mathrm{id}$、$p_2 \iota_2 = \mathrm{id}$和$\iota_1 p_1 + \iota_2 p_2 = \mathrm{id}$。

对于无限族$(M_i)_{i \in I}$，有两种构造。*直积*$\prod_i M_i$是所有族$(m_i)_{i \in I}$的集合。直和$\bigoplus_i M_i$是仅含有限多个$m_i \neq 0$的族所构成的子模。对有限族而言，两者相同。多项式模$R[x]$是可数多个$R$的副本的直和，$x$的每个幂对应一个。幂级数模$R[[x]]$是直积。

## 内直和

一个模常常是它自己的两个子模的直和。检验方法就是关于子空间的A2判定法。

::: proposition prop:modh-internal (内直和)
设$N$和$K$是$M$的子模，且$N + K = M$、$N \cap K = 0$。则$\alpha: N \oplus K \to M$，$\alpha(n, k) = n + k$，是同构。每个$m \in M$恰好等于一对$n \in N$（$k \in K$）的$n + k$。
:::

::: proof
映射$\alpha$是同态，且是满射，因为$N + K = M$。若$\alpha(n, k) = 0$，则$n = -k$属于$N \cap K = 0$，所以$n = k = 0$。因此$\alpha$是单射（@prop:modh-kernel-image）。最后一句重述了$\alpha$是双射。
:::

::: lean prop:modh-internal
:::

当$N + K = M$且$N \cap K = 0$时，我们写作$M = N \oplus K$，并称它是内直和。此时$K$是$N$的补，$N$是$M$的直和项。

::: example ex:modh-z6 (模 6 的整数环)
在$\mathbb{Z}/6$中，令$N = \{0, 3\}$、$K = \{0, 2, 4\}$。它们是子模，$N \cap K = 0$，且$N + K$有$2 \cdot 3 = 6$个元素，所以$N + K = \mathbb{Z}/6$。因此$\mathbb{Z}/6 = N \oplus K \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$。@fig:modh-direct-sum把这六个元素排成一个网格。这就是第7章的中国剩余定理，用模的语言表述。
:::

::: figure fig:modh-direct-sum {fig=a4-modh-direct-sum width=0.55}
$\mathbb{Z}/6$的元素排成两行三列的网格。每个元素$x$放在它在$N = \{0, 3\}$中的分量所在的行、在$K = \{0, 2, 4\}$中的分量所在的列，所以$x$是行标与列标之和。
:::

## 直和项

在域上，每个子空间都有补空间（A2，第4章）。在环上，这不再成立。

::: example ex:modh-not-summand (没有补的子模)
1. $\mathbb{Z}$的子模$2\mathbb{Z}$没有补。补$K$会是非零子群，因为$2\mathbb{Z} \neq \mathbb{Z}$，所以$K = k\mathbb{Z}$，其中$k \neq 0$。于是$2k \in 2\mathbb{Z} \cap K$，且$2k \neq 0$。
2. $\mathbb{Z}/4$的子模$\{0, 2\}$没有补。$\mathbb{Z}/4$的子模只有$0$、$\{0, 2\}$和$\mathbb{Z}/4$，它们中没有一个与$\{0, 2\}$的交是$0$、和是$\mathbb{Z}/4$。
:::

下一个命题说明：一个子模是直和项，当且仅当存在一个同态映射回它本身。

::: proposition prop:modh-summand (直和项与投影)
$M$的子模$N$是$M$的直和项，当且仅当存在同态$p: M \to N$，使得对所有$n \in N$都有$p(n) = n$。此时$M = N \oplus \ker p$。
:::

::: proof
若$M = N \oplus K$，写$m = n + k$，并令$p(m) = n$。由@prop:modh-internal，这是良定义的；它是同态，且对$n \in N$有$p(n) = n$。反之，设给定$p$，并令$K = \ker p$。每个$m$都是$p(m) + (m - p(m))$，其中$p(m) \in N$且$p(m - p(m)) = p(m) - p(m) = 0$。所以$N + K = M$。若$n \in N \cap K$，则$n = p(n) = 0$。因此$M = N \oplus K$。
:::

::: lean prop:modh-summand
:::

直和也由它的射入和射出映射确定。同态$M \oplus N \to P$是一对同态$M \to P$和$N \to P$，同态$P \to M \oplus N$是一对$P \to M$和$P \to N$。用符号表示：
$$ \begin{gathered} \operatorname{Hom}_R(M \oplus N, P) \cong \operatorname{Hom}_R(M, P) \oplus \operatorname{Hom}_R(N, P), \\ \operatorname{Hom}_R(P, M \oplus N) \cong \operatorname{Hom}_R(P, M) \oplus \operatorname{Hom}_R(P, N) . \end{gathered} $$
第一个映射是$\varphi \mapsto (\varphi\iota_1, \varphi\iota_2)$，第二个是$\psi \mapsto (p_1\psi, p_2\psi)$。

::: check chk:modh-direct-sums
1. 把$\mathbb{Z}/10$写成两个非零子模的内直和。
2. $\{(a, a) : a \in \mathbb{Z}\}$是$\mathbb{Z}^2$的直和项吗？给出一个补，或证明不存在补。
3. $\mathbb{Z}/4 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2$成立吗？
:::
