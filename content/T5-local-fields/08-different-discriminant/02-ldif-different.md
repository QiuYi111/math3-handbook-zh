---
title: 离散赋值环扩张的差积
---

设$L/K$是完备域$K$的有限可分扩张。$\mathcal{O}_L$中元素的迹属于$\mathcal{O}_K$，因为所有共轭元都有相同的赋值（@cor:lext-conjugates）。如同在@eq:ramk-dual中一样，我们寻求$L$中所有以强形式具有这一性质的元素：
$$ \mathcal{O}_L^\vee = \{x \in L : \operatorname{Tr}_{L/K}(xy) \in \mathcal{O}_K \text{ for all } y \in \mathcal{O}_L\} . $$ {#eq:ldif-dual}
这是在迹形式下$\mathcal{O}_L$的对偶。它包含$\mathcal{O}_L$，并在乘以$\mathcal{O}_L$下封闭。可分扩张的迹形式是非退化的（A7，@lem:intx-trace-form）。因此，由@lem:ramk-dual的证明无需改动可得，对偶中的元素有公分母。所以对偶是$\mathcal{O}_L$的分式理想。在离散赋值环中，这意味着
$$ \mathcal{O}_L^\vee = \Pi^{-d}\mathcal{O}_L \quad \text{with a whole number } d \geq 0 . $$ {#eq:ldif-exponent}

::: definition def:ldif-different (差积与判别式)
1. **扩张$L/K$的差积**是理想$\mathfrak{D}_{L/K} = (\mathcal{O}_L^\vee)^{-1} = \Pi^d\mathcal{O}_L$。我们用$d(L/K)$表示它的指数$d$。
2. 设$w_1, \dots, w_n$是$\mathcal{O}_L$关于$\mathcal{O}_K$的基。扩张$L/K$的**判别式**是$\mathcal{O}_K$中的理想$\mathfrak{d}_{L/K}$，它由$\det(\operatorname{Tr}_{L/K}(w_iw_j))$生成。
:::

::: lean def:ldif-different
:::

另一个基会使得行列式乘以一个单位的平方$\mathcal{O}_K$。因此判别式与基无关。事实上，行列式在$K^\times$中属于模单位平方的一个类，这比理想更精细。我们只需要理想。差分位于$L$，判别式位于$K$。

::: example ex:ldif-two-fields (两个二次域)
设$L = \mathbb{Q}_2(\sqrt3)$。由@ex:lrmg-quadratic-two得$\mathcal{O}_L = \mathbb{Z}_2[\sqrt3]$，且$1, \sqrt3$是一组基。迹矩阵是对角矩阵，对角元素为$2$和$6$。因此$\mathfrak{d}_{L/\mathbb{Q}_2} = 4\mathbb{Z}_2$。数$x + y\sqrt3$在对偶中，当且仅当$2x$和$6y$属于$\mathbb{Z}_2$。因此对偶是$\frac12\mathcal{O}_L$。由于$v_L(2) = 2$，我们有$d(L/\mathbb{Q}_2) = 2$。

设$L = \mathbb{Q}_2(\sqrt2)$，基为$1, \sqrt2$。迹矩阵的元素为$2$和$4$，所以$\mathfrak{d}_{L/\mathbb{Q}_2} = 8\mathbb{Z}_2$。现在，$x + y\sqrt2$在对偶中，当且仅当$2x$和$4y$属于$\mathbb{Z}_2$。数$\frac12$和$\frac14\sqrt2$的赋值分别为$-2$和$4 \cdot (-1) + 1 = -3$。因此对偶是$\Pi^{-3}\mathcal{O}_L$，且$d(L/\mathbb{Q}_2) = 3$。@fig:ldif-dual展示了各层。
:::

::: figure fig:ldif-dual {fig=t5-ldif-dual width=0.95}
$L = \mathbb{Q}_2(\sqrt2)$时$\mathcal{O}_L$的对偶。上行是$v_L$的各层，每层有一个元素$2^i$或$2^i\sqrt2$。对偶从第$-3$层开始。箭头指向下行每一层上最大迹的赋值。来自第$\geq -3$层的迹，其赋值都不为负。
:::

图示的内容不仅包含指数$d$，还给出了每个理想的具体迹。下一个命题包含这一事实以及另外两个内容。

::: proposition prop:ldif-rules (差积的法则) {lean="none: this library has stated only the rule for the different in a tower"}
1. 我们有 $v_K(\mathfrak{d}_{L/K}) = f \cdot d(L/K)$。因此 $\mathfrak{d}_{L/K}$是由$\mathfrak{D}_{L/K}$中元素的范数生成的理想。
2. 设$M/L$为有限可分离扩张。则
$$ d(M/K) = d(M/L) + e(M/L)\,d(L/K) , $$ {#eq:ldif-tower}
那就是$\mathfrak{D}_{M/K} = \mathfrak{D}_{M/L} \cdot \mathfrak{D}_{L/K}\mathcal{O}_M$。对于判别式
$$ \mathfrak{d}_{M/K} = \mathfrak{d}_{L/K}^{\,[M : L]} \cdot N_{L/K}(\mathfrak{d}_{M/L}) . $$ {#eq:ldif-tower-disc}
3. 对每个整数$m$，我们有$\operatorname{Tr}_{L/K}(\Pi^m\mathcal{O}_L) = \pi^r\mathcal{O}_K$，其中$r = \bigl\lfloor \frac{m + d(L/K)}e \bigr\rfloor$。
:::

::: proof
*第一部分.* 设$w_1, \dots, w_n$是$\mathcal{O}_L$关于$\mathcal{O}_K$的一组基，$w_1^\vee, \dots, w_n^\vee$是$L$关于迹形式的对偶基。与@thm:ramk-different-norm的证明一样，$w_j^\vee$是$\mathcal{O}_L^\vee$关于$\mathcal{O}_K$的一组基，且$w_i = \sum_j \operatorname{Tr}(w_iw_j)w_j^\vee$。因此，迹的矩阵属于一个$K$-线性映射$L \to L$，该映射把$\mathcal{O}_L^\vee$映到$\mathcal{O}_L$上。乘以$\Pi^d$是另一个这样的映射。这两个映射相差$\mathcal{O}_K$-模$\mathcal{O}_L$的一个自同构，且该自同构的行列式是单位。因此$\det(\operatorname{Tr}(w_iw_j))$与$N_{L/K}(\Pi^d)$的赋值相同。由@thm:lext-ef的第3部分知$f \cdot d$。

*第二部分.* 设$x \in M$。集合$\operatorname{Tr}_{M/L}(x\mathcal{O}_M)$关于乘以$\mathcal{O}_L$封闭。因此，根据对偶$\operatorname{Tr}_{L/K}$的定义，它被映到$\mathcal{O}_K$中当且仅当它属于$\mathcal{O}_L^\vee = \Pi^{-d(L/K)}\mathcal{O}_L$。$M/K$的迹是$\operatorname{Tr}_{L/K} \circ \operatorname{Tr}_{M/L}$。因此
$$ x \in \mathcal{O}_M^\vee \text{ for } M/K \iff \operatorname{Tr}_{M/L}\bigl( \Pi^{d(L/K)}x\,\mathcal{O}_M \bigr) \subseteq \mathcal{O}_L \iff v_M(\Pi^{d(L/K)}x) \geq -d(M/L) . $$
由于$v_M(\Pi) = e(M/L)$，这说明$v_M(x) \geq -d(M/L) - e(M/L)d(L/K)$，从而@eq:ldif-tower成立。对于判别式，乘以$f(M/K) = f(M/L)f(L/K)$，并对三个扩张使用第一部分，结合$e(M/L)f(M/L) = [M : L]$。

*第三部分.* 集合$T = \operatorname{Tr}_{L/K}(\Pi^m\mathcal{O}_L)$关于乘以$\mathcal{O}_K$封闭。它不是$0$，因为迹形式是非退化的，并且它包含于某个$\pi^r\mathcal{O}_K$中。对整数$r$，有$T \subseteq \pi^r\mathcal{O}_K$当且仅当$\operatorname{Tr}_{L/K}(\pi^{-r}\Pi^m\mathcal{O}_L) \subseteq \mathcal{O}_K$，即当且仅当$m - er \geq -d(L/K)$。这类$r$的最大值是$\lfloor \frac{m + d(L/K)}e \rfloor$，且对这个$r$有$T = \pi^r\mathcal{O}_K$。
:::

::: example ex:ldif-traces (各层的迹)
对于$L = \mathbb{Q}_2(\sqrt2)$我们有$e = 2$和$d = 3$。所以$\operatorname{Tr}(\mathcal{O}_L) = 2\mathbb{Z}_2$，因为$\lfloor \frac32 \rfloor = 1$，且$\operatorname{Tr}(\Pi\mathcal{O}_L) = 4\mathbb{Z}_2$。事实上$\operatorname{Tr}(x + y\sqrt2) = 2x$，而$x$是偶数当且仅当$\sqrt2$整除$x + y\sqrt2$。

对于$L = \mathbb{Q}_2(\sqrt3)$我们有$d = 2$。$\mathcal{O}_L$和$\Pi\mathcal{O}_L$的迹都是$2\mathbb{Z}_2$。元素$1 + \sqrt3$的赋值是$1$，迹是$2$。
:::

::: pitfall pit:ldif-inseparable (不可分扩张没有不同理想)
$L/K$可分的假设是必要的。设$K = \mathbb{F}_p((t))$和$L = K(\sqrt[p]t)$。$L$中每个元素的迹是$0$，所以@eq:ldif-dual中的集合就是整个$L$。它不是分式理想。

这个条件是关于$L/K$的，而不是关于$\ell/k$的。特征为$0$的任意域扩张总是可分的。如果$\ell/k$不可分，它也有不同理想。但这时后面几节的某些公式失效。
:::

::: check chk:ldif-different
1. 由基$1, \frac{1 + \sqrt5}2$计算$L = \mathbb{Q}_2(\sqrt5)$的$\mathfrak{D}_{L/K}$和$\mathfrak{d}_{L/K}$。
2. 设$M = \mathbb{Q}_2(\sqrt5, \sqrt3)$。利用$\mathbb{Q}_2(\sqrt5)$对应的塔求出$d(M/\mathbb{Q}_2)$。注意$\sqrt3 - 1$仍是$M$的一致化子。
3. 是否存在一个扩张 $L/K$ 具有 $\operatorname{Tr}_{L/K}(\mathcal{O}_L) = \mathcal{O}_K$ 和 $d(L/K) \geq e$？
:::
