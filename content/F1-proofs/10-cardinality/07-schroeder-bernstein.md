---
title: 施罗德-伯恩斯坦定理
---

$[0, 1]$与$(0, 1)$等势吗？闭区间比开区间多两个点，而且不容易找到双射（@exr:card-closed-open-interval要求给出一个）。但两个方向的单射都容易找到：包含映射$(0, 1) \to [0, 1]$，以及从$[0, 1]$到$[\frac14, \frac34] \subseteq (0, 1)$的函数$x \mapsto \frac{x}{2} + \frac14$。对于有限集合，两个方向都有单射意味着元素个数相同。本节的定理说明，这对所有集合也成立。

## 定理

::: theorem thm:schroeder-bernstein (施罗德-伯恩斯坦定理)
设$A$和$B$是集合。如果存在单射函数$f \colon A \to B$和$g \colon B \to A$，那么$A \approx B$。用符号表示：$A \preceq B$和$B \preceq A$推出$A \approx B$。
:::

::: lean thm:schroeder-bernstein
:::

证明的思路是：在$A$的一部分上使用$f$，在其余部分上使用$g$的逆。$g$的逆只在$g(B)$上有定义，所以$A \setminus g(B)$中的元素必须使用$f$。如果$x$使用了$f$，那么元素$g(f(x))$也必须使用$f$：否则它会到$g^{-1}(g(f(x))) = f(x)$，和$x$到同一个地方。这就迫使一整串元素都使用$f$。证明就是把这些串收集起来。

::: proof
递归地定义$A$的子集$C_0, C_1, C_2, \dots$：
$$ C_0 = A \setminus g(B), \qquad C_{n + 1} = g(f(C_n)) , $$
并令$C = \bigcup_{n \in \mathbb{N}} C_n$。用下式定义$h \colon A \to B$
$$ h(x) = \begin{cases} f(x) & \text{if } x \in C, \\ g^{-1}(x) & \text{if } x \notin C. \end{cases} $$
这里$g^{-1}(x)$表示满足$g(b) = x$的唯一$b \in B$。它存在，因为由$x \notin C$得$x \notin C_0$，所以$x \in g(B)$；它也是唯一的，因为$g$是单射。所以$h$是一个函数。我们来证明$h$是双射。

单射。设$x, y \in A$，且$h(x) = h(y)$。如果$x, y \in C$，那么$f(x) = f(y)$，所以$x = y$。如果$x, y \notin C$，那么$g^{-1}(x) = g^{-1}(y)$，再应用$g$得$x = y$。假设$x \in C$且$y \notin C$。那么$f(x) = g^{-1}(y)$，所以$y = g(f(x))$。由于$x \in C_n$对某个$n$成立，我们得到$y \in g(f(C_n)) = C_{n + 1} \subseteq C$，矛盾。情形$x \notin C$和$y \in C$同理。

满射。设$b \in B$，考察$A$中的元素$g(b)$。如果$g(b) \notin C$，那么$h(g(b)) = g^{-1}(g(b)) = b$。如果$g(b) \in C$，那么存在$n$使得$g(b) \in C_n$。这里$n \neq 0$，因为$g(b) \in g(B)$且$C_0 = A \setminus g(B)$。所以$g(b) \in C_n = g(f(C_{n - 1}))$，即$g(b) = g(f(x))$对某个$x \in C_{n - 1}$成立。由于$g$是单射，$b = f(x)$；又因为$x \in C$，$h(x) = f(x) = b$。
:::

证明不依赖任何选择：集合$C$和函数$h$由规则给出。因此该定理无需借助选择公理即可成立。

::: example ex:card-sb-shift (一个平移的证明)
设 $A = B = \mathbb{N}$ 和 $f(n) = g(n) = n + 1$。两者都是单射，定理给出了一个双射，尽管恒等映射本身已是双射。证明构造了一个不同的双射。这里 $g(B) = \{1, 2, 3, \dots\}$，所以 $C_0 = \{0\}$。然后 $C_1 = g(f(\{0\})) = \{2\}$、$C_2 = \{4\}$ 和 $C_n = \{2n\}$。因此 $C$ 是偶数集合。函数 $h$ 在偶数上是 $f$，在奇数上是 $g^{-1}$：
$$ h(x) = \begin{cases} x + 1 & \text{if } x \text{ is even}, \\ x - 1 & \text{if } x \text{ is odd}. \end{cases} $$
它把 0 与 1 交换，把 2 与 3 交换，把 4 与 5 交换，依此类推。@fig:schroeder-bernstein-chains画出了两个单射和双射$h$。
:::

::: figure fig:schroeder-bernstein-chains {fig=f1-schroeder-bernstein-chains width=1.0}
$\mathbb{N}$上$f(n) = g(n) = n + 1$的证明。（a）$f$的箭头从$A$向下指向$B$，$g$的箭头从$B$向上指向$A$。$C$中涂色的元素从$C_0 = \{0\}$出发，即没有被$g$击中的元素，并沿$g \circ f$延伸。（b）双射$h$：在$C$上沿用$f$，在$C$之外沿$g$反向。
:::

## 使用该定理

根据该定理，要证明两个集合大小相同，只需找到两个单射即可，而单射往往比双射更容易找到。

::: example ex:card-closed-open (闭区间与开区间)
开头的两个单射$(0, 1) \to [0, 1]$和$[0, 1] \to (0, 1)$，由@thm:schroeder-bernstein得到$[0, 1] \approx (0, 1)$。由@ex:card-interval-line可得$[0, 1] \approx \mathbb{R}$。同样，任意含不止一个点的区间都与$\mathbb{R}$等势。
:::

::: example ex:card-reals-power-set (直线与自然数的子集)
我们证明$\mathbb{R} \approx \mathcal{P}(\mathbb{N})$。一方面，@sec:diagonal-argument给出了从$\{0, 1\}^{\mathbb{N}}$到$[0, 1)$的单射，所以由@cor:card-power-nat-uncountable得$\mathcal{P}(\mathbb{N}) \preceq \mathbb{R}$。另一方面，把每个实数$x$映到集合$\{q \in \mathbb{Q} \mid q < x\}$，它是$\mathbb{Q}$的子集。若$x < y$，则有有理数$q$满足$x < q < y$（N1 第 1 章证明了这一点），且$q$属于$y$的集合，不属于$x$的集合。所以这个函数是单射，从而$\mathbb{R} \preceq \mathcal{P}(\mathbb{Q})$。最后，$\mathcal{P}(\mathbb{Q}) \approx \mathcal{P}(\mathbb{N})$，因为$\mathbb{Q} \approx \mathbb{N}$（@exr:card-equinumerous-power）。由定理得$\mathbb{R} \approx \mathcal{P}(\mathbb{N})$。
:::

::: example ex:card-pairs-sb (没有配对公式的配对)
函数$n \mapsto (n, 0)$是单射$\mathbb{N} \to \mathbb{N} \times \mathbb{N}$，且$(m, n) \mapsto 2^m 3^n$是单射$\mathbb{N} \times \mathbb{N} \to \mathbb{N}$，这由素因数分解的唯一性可知。所以由定理得$\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$，不用@prop:card-pairing的公式。
:::

::: pitfall pit:card-sb-two-directions
定理需要在每个方向各有一个单射。同方向的两个单射什么也证明不了。包含映射$\mathbb{N} \to \mathbb{R}$和函数$n \mapsto -n$都是从$\mathbb{N}$到$\mathbb{R}$的单射，但$\mathbb{N} \not\approx \mathbb{R}$。应用定理前，请写下两个单射及其定义域和陪域。
:::

::: pitfall pit:card-sb-inverse-domain
在证明中，$g^{-1}(x)$不是某个双射的逆，因为$g$未必是满射。它只对$x \in g(B)$有定义。证明在使用$g^{-1}(x)$之前，必须先检查每个$x \notin C$都属于$g(B)$，证明用$C_0 \subseteq C$做了这项检查。
:::

::: check chk:card-sb
1. 在@ex:card-sb-shift中，计算$h(6)$和$h(7)$。
2. 设 $A = B = \mathbb{N}$、$f(n) = 2n$ 和 $g(n) = 2n$。计算 $C_0$、$C_1$ 和 $C_2$。
3. 在$\mathbb{N}$与$\mathbb{Z}$之间，两个方向各给出一个单射。
:::
