---
title: 贝思数与分析中的集合大小
---

阿列夫数按顺序列出无限的基数，一个接一个。幂集又给出另一列数，它按$\kappa \mapsto 2^\kappa$这一步一步地增长。本节定义这一列数，即贝思数，并求出分析中各集合在这一列的前几级上的大小。

## 贝特数

::: definition def:crd-beth (贝特数)
对序数$\alpha$进行递归定义，令

1. $\beth_0 = \aleph_0$;
2. $\beth_{\alpha + 1} = 2^{\beth_\alpha}$;
3. $\beth_\lambda = \sup \{\beth_\alpha : \alpha < \lambda\}$对于一个极限序数 $\lambda$。

称基数$\beth_\alpha$为指标为$\alpha$的**贝思数**。
:::

::: lean def:crd-beth
:::

所以$\beth_1 = 2^{\aleph_0} = \mathfrak{c}$，并且$\beth_2 = 2^{\mathfrak{c}}$。字母$\beth$是希伯来字母表的第二个字母，排在$\aleph$之后。由康托定理，$\beth_\alpha < \beth_{\alpha + 1}$，映射$\alpha \mapsto \beth_\alpha$是正规函数，与阿列夫数的情况相同。

对$\alpha$归纳，得$\aleph_\alpha \le \beth_\alpha$。情形$\alpha = 0$是等式。若$\aleph_\alpha \le \beth_\alpha$，则$\aleph_{\alpha + 1}$是大于$\aleph_\alpha$的最小基数，且$\beth_{\alpha + 1} > \beth_\alpha \ge \aleph_\alpha$。所以$\aleph_{\alpha + 1} \le \beth_{\alpha + 1}$。极限序数时，两边取上确界。

*广义连续统假设*是说，对每个$\alpha$，$\aleph_\alpha = \beth_\alpha$，即$2^{\aleph_\alpha} = \aleph_{\alpha + 1}$。ZFC 既不能证明这个命题，也不能证明它的否定。第八章说明 ZFC 能证明哪些关于幂$2^\kappa$的事实。

## 分析的规模

分析中的集合位于贝思阶梯的前三级上，如图@fig:crd-beth-ladder所示。由@prop:crd-continuum可知，$|\mathbb{N}| = |\mathbb{Q}| = \beth_0$且$|\mathbb{R}| = |\mathbb{R}^n| = \beth_1$。下一级上的集合是所有函数的集合和所有子集的集合。

::: figure fig:crd-beth-ladder {fig=f3-crd-beth-ladder width=1}
贝思数$\beth_0$、$\beth_1$、$\beth_2$，每个都有相应大小的分析中的集合。每一级都是下一级的幂集。
:::

::: proposition prop:crd-continuous-functions (连续函数)
从 $\mathbb{R}$ 到 $\mathbb{R}$ 的连续函数构成的集合 $C(\mathbb{R})$ 的大小为 $\mathfrak{c}$。从 $\mathbb{R}$ 到 $\mathbb{R}$ 的所有函数构成的集合 $\mathbb{R}^{\mathbb{R}}$ 的大小为 $2^{\mathfrak{c}}$。
:::

::: proof
两个连续函数如果在$\mathbb{Q}$上相等，就处处相等。每个实数$x$都是某个有理数列$q_n$的极限，且$f(x) = \lim f(q_n) = \lim g(q_n) = g(x)$。因此映射$f \mapsto f \restriction \mathbb{Q}$是从$C(\mathbb{R})$到${}^{\mathbb{Q}}\mathbb{R}$的单射，并且

$$
|C(\mathbb{R})| \le \mathfrak{c}^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0 \cdot \aleph_0} = \mathfrak{c}.
$$

常数函数给出$\mathfrak{c}$个连续函数，因此$|C(\mathbb{R})| = \mathfrak{c}$。对所有函数，$|\mathbb{R}^{\mathbb{R}}| = \mathfrak{c}^{\mathfrak{c}}$，并且

$$
2^{\mathfrak{c}} \le \mathfrak{c}^{\mathfrak{c}} \le (2^{\mathfrak{c}})^{\mathfrak{c}} = 2^{\mathfrak{c} \cdot \mathfrak{c}} = 2^{\mathfrak{c}},
$$

由@prop:crd-power-laws和@thm:crd-hessenberg可知。
:::

::: lean prop:crd-continuous-functions
:::

所以$C(\mathbb{R})$位于$\beth_1$这一级，$\mathbb{R}^{\mathbb{R}}$位于$\beth_2$这一级。在基数的意义上，从$\mathbb{R}$到$\mathbb{R}$的函数多数不是连续的：连续函数构成一个大小为较小基数$\mathfrak{c} < 2^{\mathfrak{c}}$的集合。

::: example ex:crd-open-sets ($\mathbb{R}$的开集)
每个开集$U$的$\mathbb{R}$是开区间的并$(p, q)$其端点为有理数且包含于$U$。因此$U$由集合$\{(p, q) \in \mathbb{Q}^2 : (p, q) \subseteq U\}$所确定。这给出了从开集到$\mathcal{P}(\mathbb{Q}^2)$的单射，该集合的大小为$2^{\aleph_0} = \mathfrak{c}$。开集$(x, \infty)$（对应$x \in \mathbb{R}$）互不相同，所以恰有$\mathfrak{c}$个开集。它们的补集表明有$\mathfrak{c}$个闭集。
:::

有$2^{\mathfrak{c}}$个$\mathbb{R}$的子集，因此大多数$\mathbb{R}$的子集都不是开集，也不是闭集。同样的计数表明，$\mathbb{R}$的可数子集仅有$\mathfrak{c}$个：每一个都是一个序列的像，而这样的序列共有$\mathfrak{c}^{\aleph_0} = \mathfrak{c}$个。

::: check chk:crd-beth
1. 哪个beth数等于$\mathcal{P}(\mathcal{P}(\mathbb{N}))$？
2. $|C([0, 1])|$比$\mathfrak{c}$小、相等还是大？
3. 在广义连续统假设下，$\beth_3$是哪个阿列夫数？
:::
