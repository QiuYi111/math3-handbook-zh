---
title: 紧致性
---

第一章问：一个无限公式集能否在每一个有限子集都可满足时仍不可满足（@sec:plf-consequence）？答案是否定的；这由本章两个定理和推导的一个性质得出：推导是有限的，因此只用有限多个前提。

## 紧致定理

::: definition def:psc-finitely-satisfiable (有限可满足)
一组公式$\Gamma$称为**有限可满足**，如果$\Gamma$的每个有限子集都可满足。
:::

::: lean def:psc-finitely-satisfiable
:::

可满足的集合是有限可满足的，因为满足$\Gamma$的赋值也满足$\Gamma$的每个子集。反之就是该定理的内容。

::: theorem thm:psc-compactness (紧致性)
1. 一组公式可满足，当且仅当它有限可满足。
2. 对于每组公式$\Gamma$及每个公式$\varphi$：$\Gamma \models \varphi$当且仅当$\Gamma_0 \models \varphi$对$\Gamma$的某个有限子集$\Gamma_0$成立。
:::

::: proof
1. 设$\Gamma$有限可满足。$\Gamma$的每个有限子集都可满足，因此由@cor:psc-satisfiable-consistent相容。由@prop:psc-consistent-iff的第4部分，$\Gamma$相容；再由@thm:psc-completeness，它可满足。
2. 若$\Gamma_0 \models \varphi$对有限$\Gamma_0 \subseteq \Gamma$成立，则$\Gamma \models \varphi$，因为每个满足$\Gamma$的$v$也满足$\Gamma_0$。反之，设$\Gamma \models \varphi$。由完备性得$\Gamma \vdash \varphi$，由@prop:pnd-finite-assumptions得$\Gamma_0 \vdash \varphi$对有限$\Gamma_0 \subseteq \Gamma$成立，再由正确性得$\Gamma_0 \models \varphi$。
:::

::: lean thm:psc-compactness
:::

**紧致性定理**是关于真理的一个命题。它没有提及推导，但我们的证明过程涉及推导，而推导的有限性正是使其成立的关键。@sec:psc-konig给出了一个不使用推导的第二种证明。第二部分说明，无限集合的任一结论总有其有限原因。第一部分则说明同样的结论适用于不可满足性：一个不可满足的集合必有其有限的不可满足子集。

::: example ex:psc-chain (有限的理由)
设 $\Gamma = \{p_0\} \cup \{p_n \to p_{n + 1} : n \in \mathbb{N}\}$。则 $\Gamma \models p_5$成立，有限子集 $\{p_0, p_0 \to p_1, \dots, p_4 \to p_5\}$ 已经能推出 $p_5$。再对所有 $n$ 加入公式 $\neg p_n \vee \neg p_{n + 1}$。新的集合是不可满足的，而有限子集 $\{p_0, p_0 \to p_1, \neg p_0 \vee \neg p_1\}$ 已经不可满足。
:::

该定理以空间的一个性质命名。把所有赋值构成的集合赋予一个拓扑：每个赋值都是变量到 $\{0, 1\}$ 的函数；开集是满足某个公式的赋值集合的并集。在这个拓扑下，第一部分说明该空间在 N3 的意义下是紧的。第八章证明一阶逻辑的紧致性定理，它对于模型的大小有重要推论。

## 使用紧致性

紧致性让我们能够从有限对象过渡到无限对象。该方法包含三个步骤。

1. 把无限问题写成一个公式集合$\Gamma$，对象上每一个基本的是非问题对应一个变量。
2. 证明$\Gamma$的每个有限子集都是可满足的。有限子集只涉及有限多个变量，因此描述的是问题的有限部分，我们用有限情形来解它。
3. 紧致性给出一个满足$\Gamma$的赋值，我们从中读出无限解。

第一章的变量是$p_0, p_1, \dots$。一个问题常常需要带两个或多下标的变量，例如$p_{i, c}$表示国家$i$和颜色$c$。用从下标对集合到$\mathbb{N}$的双射，如F1第10章的做法，把这些变量改名为$p_0, p_1, \dots$，所以我们就可以随意使用双下标。

::: example ex:psc-order (延拓一个序)
设 $\leq$ 是可数集合 $X$ 上的偏序（@def:partial-order）。我们要证明：对 $X$ 的某个全序包含它。对 $X$ 的每一对元素取一个变量 $p_{x, y}$，读作“$x$排在不晚于$y$的位置”。令 $\Gamma$ 对所有 $x$、$y$、$z$ ∈ $X$ 包含：
$$ p_{x, x}, \qquad p_{x, y} \wedge p_{y, x} \to \bot \ (x \neq y), \qquad p_{x, y} \wedge p_{y, z} \to p_{x, z}, \qquad p_{x, y} \vee p_{y, x}, $$
并对每一对满足 $x \leq y$ 的元素加入 $p_{x, y}$。满足 $\Gamma$ 的赋值定义了一个包含 $\leq$ 的全序。$\Gamma$ 的一个有限子集只涉及有限集合 $Y \subseteq X$。把 $\leq$ 限制在 $Y$ 上，得到的序能延拓成 $Y$ 上的全序：每次取 $Y$ 的极小元放在最前面，然后重复。这个 $Y$ 上的全序满足该子集。由紧致性，$\Gamma$ 是可满足的。@exr:psc-order-extension 要求读者补出细节。
:::

::: check chk:psc-compactness
1. 集合$\{p_0 \vee p_1, \neg p_0\} \cup \{p_n \to \neg p_{n + 1} : n \geq 1\}$可满足吗？它是有限可满足的吗？
2. 设$\Gamma$不可满足。$\Gamma$中一定含有单个不可满足的公式吗？
3. @thm:psc-compactness的证明在哪里用到了推导是有限的？
:::
