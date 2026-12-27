---
title: 导子
---

“不同”这个名称来自根的差。在数域$K$中，若$\mathcal{O}_K = \mathbb{Z}[a]$，则不同由$f'(a)$生成，其中$f$是$a$的最小多项式（@prop:ramk-different-derivative）。在局部情形这更好，因为几乎所有情况下一个生成元就够了。

::: proposition prop:ldif-derivative (不同与导数)
设$x \in \mathcal{O}_L$，且$L = K(x)$，并设$g(X)$是$x$在$K$上的最小多项式。

1. 总有$g'(x) \in \mathfrak{D}_{L/K}$。
2. $\mathfrak{D}_{L/K} = g'(x)\mathcal{O}_L$当且仅当$\mathcal{O}_L = \mathcal{O}_K[x]$。
:::

::: proof
设$R = \mathcal{O}_K[x]$，它以$1, x, \dots, x^{n - 1}$为$\mathcal{O}_K$上的基，并令$v_j = \frac{x^j}{g'(x)}$$0 \leq j < n$。由于$L/K$可分，$g(X)$的根互不相同。因此在@eq:ramk-euler中的部分分式运算是成立的：$\operatorname{Tr}_{L/K}(x^iv_j)$在$i + j < n - 1$时是$0$，在$i + j = n - 1$时是$1$，在$i + j \geq n$时属于$\mathcal{O}_K$。这些迹的矩阵元素属于$\mathcal{O}_K$，行列式为$\pm1$。设$R^\vee$是满足$\operatorname{Tr}_{L/K}(yR) \subseteq \mathcal{O}_K$的所有$y \in L$的集合。同@prop:ramk-different-derivative的证明一样，$v_j$组成$R^\vee$的一组基。所以
$$ R^\vee = g'(x)^{-1}R . $$ {#eq:ldif-dual-order}

*第一部分.* 由$R \subseteq \mathcal{O}_L$得到$\mathcal{O}_L^\vee \subseteq R^\vee = g'(x)^{-1}R \subseteq g'(x)^{-1}\mathcal{O}_L$。所以$g'(x)\mathcal{O}_L^\vee \subseteq \mathcal{O}_L$，这意味着$g'(x) \in \mathfrak{D}_{L/K}$。

*第二部分.* 若$R = \mathcal{O}_L$，则@eq:ldif-dual-order为$\mathcal{O}_L^\vee = g'(x)^{-1}\mathcal{O}_L$。反之，设$\mathfrak{D}_{L/K} = g'(x)\mathcal{O}_L$。则$g'(x)^{-1}\mathcal{O}_L = \mathcal{O}_L^\vee \subseteq g'(x)^{-1}R$，从而$\mathcal{O}_L \subseteq R$。
:::

::: lean prop:ldif-derivative
:::

若$\ell/k$可分，由@thm:lrmg-monogenic知存在$x$使得$\mathcal{O}_L = \mathcal{O}_K[x]$。因此一个导数就能算出不同。对局部域这总是可行的。设$x = x_1, x_2, \dots, x_n$是$g(X)$在$\bar K$中的根。则$g'(x) = \prod_{i \geq 2}(x - x_i)$，且
$$ d(L/K) = v_L(g'(x)) = \sum_{i = 2}^n v_L(x - x_i) . $$ {#eq:ldif-distances}
如果生成元的共轭离它很近，指数$d(L/K)$就很大。

::: example ex:ldif-zeta-nine (九次单位根)
设$L = \mathbb{Q}_3(\zeta)$，其中$9$的阶为$\zeta$。由@thm:lunr-cyclotomic得$\mathcal{O}_L = \mathbb{Z}_3[\zeta]$。最小多项式是$g(X) = X^6 + X^3 + 1$。所以
$$ g'(\zeta) = 6\zeta^5 + 3\zeta^2 = 3\zeta^2(2\zeta^3 + 1) . $$
这里$(2\zeta^3 + 1)^2 = 4\zeta^6 + 4\zeta^3 + 1 = -3$。由于$v_L(3) = 6$，我们得到$d(L/\mathbb{Q}_3) = 6 + 3 = 9$，且$\mathfrak{d}_{L/\mathbb{Q}_3} = 3^9\mathbb{Z}_3$。

距离给出同样的数。对$a = 2, 5, 8$，差$\zeta - \zeta^a$的赋值是$1$；对$a = 4, 7$，其赋值是$3$（@ex:lrmg-zeta-nine，@fig:ldif-derivative）。总和是$1 + 1 + 1 + 3 + 3 = 9$。
:::

::: figure fig:ldif-derivative {fig=t5-ldif-derivative width=0.95}
$\zeta$到其共轭的距离，分别对应$\zeta$在$\mathbb{Q}_3$上的阶为$9$和$\zeta$在$\mathbb{Q}_2$上的阶为$8$的情形。较小的圆盘里的共轭更接近$\zeta$。这些数就是差的赋值。它们的和$9$与$8$是不同理想的指数。
:::

::: example ex:ldif-seven-quadratic ($\mathbb{Q}_2$的二次扩张)
生成元及其多项式见@sec:lunr-opening的表格。对$x^2 - x - 1$，在根$\omega$处的导数是$2\omega - 1 = \sqrt5$，它是个单位。因此$\mathbb{Q}_2(\sqrt5)$的指数为$0$。对$c = 3$和$c = 7$，$x^2 - c$的导数是$2\sqrt c$，其赋值为$2$。对$c = 2, 6, 10, 14$，它也是$2\sqrt c$，但这时$\sqrt c$一致化子，赋值为$3$。所以这七个域的指数为
$$ 0, \quad 2, 2, \quad 3, 3, 3, 3 . $$
在所有情况下，$f \cdot d$是多项式的判别式的指数。

多项式$x^2 - 5$在根$\sqrt5$处的导数是$2\sqrt5$，在无分歧域中的赋值为$1$。因此它是$\mathfrak{D} = \mathcal{O}_L$中的一个元素，但不是生成元。由命题的第2部分，$\mathbb{Z}_2[\sqrt5]$不是整个环$\mathcal{O}_L$。
:::

## 什么时候不同是平凡的？

下一个定理是戴德金定理的局部形式：一个素数是分歧的当且仅当它整除判别式（@thm:ramk-discriminant）。它不需要对$\ell/k$作任何假设，因为“无分歧”意味着$e = 1$且$\ell/k$可分。

::: theorem thm:ldif-unramified (无分歧扩张)
对有限可分扩张$L/K$，下列命题等价：$L/K$无分歧；$d(L/K) = 0$；$\mathfrak{d}_{L/K} = \mathcal{O}_K$。
:::

::: proof
后两个命题等价，由@prop:ldif-rules的第1部分可知。

设$V = \mathcal{O}_L/\pi\mathcal{O}_L$。它是$k$上维数为$n$的向量空间，也是一个环。对$x \in \mathcal{O}_L$，在$\mathcal{O}_L$关于$\mathcal{O}_K$的一组基下，乘以$x$的矩阵模$\pi$后，成为乘以类$\bar x$在$V$上的矩阵。因此$\operatorname{Tr}_{L/K}(x)$的类就是这个乘法的迹$\operatorname{Tr}_V(\bar x)$。所以$\mathfrak{d}_{L/K} = \mathcal{O}_K$当且仅当$V$上的形式$\operatorname{Tr}_V(yz)$是非退化的。

*设$e > 1$。* $\Pi$的类$y$在$V$中不是$0$，且$y^e = 0$。所以对每个$z \in V$，乘以$yz$都是幂零的，其迹为$0$。该形式是退化的。

*设 $e = 1$.* 则 $V = \ell$。若$\ell/k$可分离，由A7知该形式非退化，@lem:intx-trace-form。现设$\ell/k$不可分离，特征为$p$。我们证明每个$y \in \ell$的迹都是$0$：对 y∈ℓ，它是$[\ell : k(y)]$倍的$y$的迹，其中$k(y)/k$。若$y$在$k$上可分，则$\ell/k(y)$不可分，且$p$整除其次数。若$y$在$k$上不可分，则其极小多项式是$X^p$的多项式。故其二次项系数为$0$，即迹的相反数。因此该形式是$0$。
:::

::: lean thm:ldif-unramified
:::

::: check chk:ldif-derivative
1. 由导数求$d(L/\mathbb{Q}_5)$，其中$L = \mathbb{Q}_5(\sqrt[3]5)$。
2. 设$\zeta$为阶为$p$的单位根。证明$d(\mathbb{Q}_p(\zeta)/\mathbb{Q}_p) = p - 2$与@eq:ldif-distances。
3. 多项式$x^2 + x + 1$（系数在$\mathbb{Q}_2$中）与多项式$x^2 + 3$有相同的分裂域。对其中哪一个，导数生成差分？
:::
