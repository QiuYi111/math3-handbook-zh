---
title: 添加元素
---

记号$\mathbb{Q}(\sqrt 2, \sqrt 3)$和@sec:fext-examples用构成它们的元素来命名域。$\mathbb{Q}(\sqrt 2 + \sqrt 3)$是更小的域吗？它包含$\sqrt 2 + \sqrt 3$，但乍一看，它既不包含$\sqrt 2$，也不包含$\sqrt 3$。本节定义由一组元素生成的域，并说明这两个域相等。

## 由一组元素生成的域

::: definition def:fext-adjoin (添加元素)
设$L/K$为一个扩张，且设$S \subseteq L$。域$K(S)$是包含$K$和$S$的所有$L$的子域的交集。对于$S = \{\alpha_1, \dots, \alpha_n\}$，我们记作$K(\alpha_1, \dots, \alpha_n)$，并说$K(S)$是通过将$S$添加到$K$而得到的。扩张$L/K$称为**简单扩张**，当且仅当$L = K(\alpha)$对某个元素$\alpha$成立。
:::

::: lean def:fext-adjoin
:::

由@sec:fext-extensions可知，子域的交集仍是子域。因此，$K(S)$是$L$中包含$K$和$S$的最小子域：它是交集中其中一个域，且包含于每个域之中。该域仅依赖于$L$中的元素$S$：若$L \subseteq L'$，则$K(S)$在$L$与$L'$中相同，由@prop:fext-adjoin-quotients可知。

与$K(S)$并列的是环$K[S]$，即$L$的包含$K$和$S$的最小子环。对于单个元素，$K[\alpha]$是多项式$f \in K[x]$的取值$f(\alpha)$的集合。下一个命题以同样的方式描述$K(S)$。

::: proposition prop:fext-adjoin-quotients (K(S)的元素)
设$L/K$为一个扩张，且$\alpha_1, \dots, \alpha_n \in L$。

1. $K(\alpha_1, \dots, \alpha_n)$是商$f(\alpha_1, \dots, \alpha_n)/g(\alpha_1, \dots, \alpha_n)$的集合，其中$f, g \in K[x_1, \dots, x_n]$且$g(\alpha_1, \dots, \alpha_n) \neq 0$。
2. $K(\alpha_1, \dots, \alpha_n) = K(\alpha_1, \dots, \alpha_{n-1})(\alpha_n)$.
3. 对于任意 $S \subseteq L$，$K(S)$ 是 $S$ 的有限子集 $T$ 对应的 $K(T)$ 的并集。
:::

::: proof
1. 设$Q$为商集。每一个包含$K$和$\alpha_i$的子域都包含取值$f(\alpha_1, \dots, \alpha_n)$及其商，因此也包含$Q$。而$Q$是一个子域：运算规则$f/g + f'/g' = (fg' + f'g)/(gg')$和$(f/g)(f'/g') = (ff')/(gg')$保持这种形式，并且在$f(\alpha_1, \dots, \alpha_n) \neq 0$时有$(f/g)^{-1} = g/f$。它包含$K$以及每一个$\alpha_i$。所以$Q$是最小的这样的子域，$K(\alpha_1, \dots, \alpha_n)$。
2. 两边都是包含$K$和$\alpha_1, \dots, \alpha_n$的子域，因此每一边都包含最小的那一个，即左边。右边是包含$K(\alpha_1, \dots, \alpha_{n-1})$和$\alpha_n$的最小子域。左边包含这两者，所以也包含右边。
3. 每个$K(T)$都落在$K(S)$中。$K(T)$的并集$U$是一个子域，因为$U$中任意两个元素都落在同一个$K(T \cup T')$中。它包含$K$和$S$，所以$U = K(S)$。
:::

::: lean prop:fext-adjoin-quotients
:::

第二部分说明，我们可以按任意顺序一次添加一个元素。因此$\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2)(\sqrt 3)$是@sec:fext-examples的域：它是形如$u + v\sqrt 3$的域，其中$u, v \in \mathbb{Q}(\sqrt 2)$，它包含$\mathbb{Q}(\sqrt 2)$和$\sqrt 3$，并且包含在每一个包含这两者的子域中。同样地，$\mathbb{Q}(\sqrt[3]{2})$是数$a + b\sqrt[3]{2} + c\sqrt[3]{4}$和$\mathbb{F}_2(\alpha) = \mathbb{F}_4$的域。

## 两个生成元、一个生成元的域

::: proposition prop:fext-sqrt2-sqrt3 (一个生成两个平方根的生成元)
$\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2 + \sqrt 3)$。特别地，$\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$是简单扩张。
:::

::: proof
设$\theta = \sqrt 2 + \sqrt 3$。由于$\theta \in \mathbb{Q}(\sqrt 2, \sqrt 3)$，域$\mathbb{Q}(\theta)$包含于$\mathbb{Q}(\sqrt 2, \sqrt 3)$。为证另一个包含关系，把$\sqrt 2$和$\sqrt 3$写成$\theta$的多项式。展开立方：
$$ \theta^3 = 2\sqrt 2 + 3 \cdot 2 \cdot \sqrt 3 + 3 \cdot \sqrt 2 \cdot 3 + 3\sqrt 3 = 11\sqrt 2 + 9\sqrt 3 . $$
所以$\theta^3 - 9\theta = 2\sqrt 2$和$11\theta - \theta^3 = 2\sqrt 3$，也就是
$$ \sqrt 2 = \frac{\theta^3 - 9\theta}{2}, \qquad \sqrt 3 = \frac{11\theta - \theta^3}{2} . $$ {#eq:fext-sqrt2-from-theta}
它们都在$\mathbb{Q}(\theta)$中，所以$\mathbb{Q}(\sqrt 2, \sqrt 3) \subseteq \mathbb{Q}(\theta)$。
:::

::: lean prop:fext-sqrt2-sqrt3
:::

这一证明的思路在许多情形下都适用。$\theta$的幂是空间$\mathbb{Q}(\sqrt 2, \sqrt 3)$中的向量，该空间的维数为 4。当$1, \theta, \theta^2, \theta^3$线性无关时，它们张成整个空间，并且每个元素都是$\theta$的多项式。@sec:fext-finite-algebraic把这一点变成一个程序。第 4 章证明了本原元定理：在特征为 0 时，每个有限扩张都是简单的。例如，@sec:fext-finite-algebraic的程序表明$\mathbb{Q}(\sqrt[3]{2}, \omega) = \mathbb{Q}(\sqrt[3]{2} + \omega)$。

::: example ex:fext-not-generator (一个不能生成的元素)
在$\mathbb{Q}(\sqrt 2, \sqrt 3)$中，元素$\sqrt 6$不能生成该域：$\mathbb{Q}(\sqrt 6)$是形如$a + b\sqrt 6$的元素的集合，而它不包含$\sqrt 2$（@exr:fext-sqrt6-sqrt3）。$\sqrt 2 \cdot \sqrt 3 + 1$也不能生成该域。元素生成该域，当且仅当它的幂$1, \theta, \theta^2, \theta^3$在$\mathbb{Q}$上线性无关。对于$\theta = \sqrt 6$，它们不线性无关，因为$\theta^2 = 6$。
:::

## 添加超越元

有些元素生成的域不是有限维向量空间。在$\mathbb{R}$中，域$\mathbb{Q}(\pi)$是有理系数多项式之商$f(\pi)/g(\pi)$的集合。1882 年，林德曼证明了$\pi$不是任何非零有理系数多项式的根[@lindemann1882]。所以幂$1, \pi, \pi^2, \dots$在$\mathbb{Q}$上线性无关，且$[\mathbb{Q}(\pi) : \mathbb{Q}] = \infty$。关于$\pi$的多项式环$\mathbb{Q}[\pi]$不是域，因为$1/\pi$不是$\pi$的多项式（@exr:fext-pi-ring）。@sec:fext-algebraic表明，$\mathbb{Q}(\pi)$是有理函数域$\mathbb{Q}(x)$的一个副本。

::: pitfall pit:fext-two-generators (两个生成元未必使次数加倍)
加入第二个元素不会带来新内容。$\mathbb{Q}(\sqrt 2, \sqrt 8) = \mathbb{Q}(\sqrt 2)$，因为$\sqrt 8 = 2\sqrt 2$，且其次数为2，而非4。同样地，$\mathbb{Q}(\sqrt[3]{2}, \sqrt[3]{4}) = \mathbb{Q}(\sqrt[3]{2})$。始终检查新的生成元是否已存在于域中。
:::

::: check chk:fext-adjoin
1. 证明 $\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 6)$。
2. $\mathbb{Q}(\sqrt 2 - \sqrt 3)$等于$\mathbb{Q}(\sqrt 2, \sqrt 3)$吗？
3. $\mathbb{C}$中的$\mathbb{R}(i)$是什么？
:::
