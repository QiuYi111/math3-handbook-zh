---
title: 有多少个扩张？
---

$\mathbb{Q}$有无穷多个二次扩张，而$\mathbb{Q}_2$有七个。本节我们证明：对每个不被特征整除的次数，这样的扩张个数是有限的，并对这些扩张逐一计数。

::: theorem thm:lunr-finitely-many (有限多个给定次数的扩张) {lean="none: the proof needs Krasner's lemma for families of Eisenstein polynomials and the compactness of their coefficients, which this library has not stated yet"}
设$K$为局部域，且$n \geq 1$不可被$K$的特征整除。则$\bar K$中仅存在有限多个次数为$n$的$K$的扩张。
:::

::: proof
*归约为全分歧扩张。* 次数为$n$的扩张$L$有最大的非分歧部分$L_0 = K_f$，其中$f$整除$n$。这样的域只有有限多个。扩张$L/K_f$是次数为$\frac nf$的全分歧扩张，而$K_f$是同一特征的局部域。因此只需证明：$K$只有有限多个次数为$n$的全分歧扩张。不妨设$n \geq 2$。

*多项式空间。* 一个次数为$n$的艾森斯坦多项式是一个点$(a_0, \dots, a_{n - 1})$的
$$ \mathcal{E}_n = (\mathfrak{m} \setminus \mathfrak{m}^2) \times \mathfrak{m}^{n - 1} . $$ {#eq:lunr-space}
环 $\mathcal{O}_K$是紧致的（@thm:lcmp-locally-compact），且 $\mathfrak{m}$与 $\mathfrak{m} \setminus \mathfrak{m}^2$是闭集。因此 $\mathcal{E}_n$是紧致的（@thm:tcpt-finite-product）。

*近多项式。* 每个$g \in \mathcal{E}_n$都是不可约的。导数的首项系数是$n \neq 0$，因此$g(x)$也是可分离的。固定$g(x)$的一个根$a$。由@prop:lext-near-polynomials，$\mathcal{E}_n$中存在$g$的一个开邻域$W_g$，使得每个$h \in W_g$都有一个根$b$，且$K(b) = K(a)$。由$h(x)$的其他根生成的域是上述域的共轭。因此，所有$W_g$中多项式的根共同生成的域至多有$n$个。

*紧致性。* 有限多个集合 $W_g$ 覆盖 $\mathcal{E}_n$。由 @thm:lunr-eisenstein，每个次数为 $n$ 的完全分岔扩张由一个属于 $\mathcal{E}_n$ 的多项式的根生成。因此，这样的集合是有限的。
:::

$n$的条件是必要的。在特征为$p$的情形下，存在无穷多个次数为$p$的扩张，由第10章中的@thm:lpos-artin-schreier可知。证明在一点上失败：在$x^p - t$附近不存在上述邻域，因为该多项式不可分离。

对于$n = 2$我们知道这个数。

::: proposition prop:lunr-quadratic (二次扩张) {lean="none: the proof needs the square classes of a local field, which this library has not stated yet"}
设$K$为一个局部域，其剩余域中含有$q$个元素，且特征不等于$2$。

1. 如果$q$是奇数，则$K$有三个二次扩张。$K(\sqrt\varepsilon)$是未分化的，其中$\varepsilon$是一个单位，其类不是平方。$K(\sqrt\pi)$和$K(\sqrt{\varepsilon\pi})$是分化的。
2. 如果$K$是$\mathbb{Q}_2$的次数为$d$的扩张，则$K$有$2^{d + 2} - 1$个二次扩张。其中一个是无分歧的。
:::

::: proof
每一个二次扩张都是$K(\sqrt c)$，且$K(\sqrt c) = K(\sqrt{c'})$成立当且仅当$\frac c{c'}$是$K$中的平方。因此，这些扩张是$K^\times/K^{\times 2}$中的类，除了$1$的类，而@cor:lcdv-square-classes计数了这些类。根据@cor:lunr-each-degree，其中恰好有一个是未分化的。对于奇数$q$，多项式$x^2 - \varepsilon$在模$\mathfrak{m}$下不可约，因此这个扩张是$K(\sqrt\varepsilon)$。
:::

## 数 d(L)

更细致的计数为每个域赋予一个权重。它用一个数来衡量扩张的分歧程度。设$L/K$是完全分歧、次数为$n$的可分离扩张，并设$\Pi$是一个统一化元，其艾森斯坦多项式为$g(x)$。我们规定
$$ d(L) = v_K(\operatorname{disc} g) = v_L(g'(\Pi)) . $$ {#eq:lunr-d}
这两个值相等，因为$\operatorname{disc} g = \pm N_{L/K}(g'(\Pi))$和$f(L/K) = 1$（@thm:lext-ef）。

::: lemma lem:lunr-discriminant (这个数$d(L)$仅取决于$L$) {lean="none: the proof is long and is left to a later pass"}
$d(L)$对$L$的所有统一化元$\Pi$都相同。若$g(x)$的系数为$a_i$，且$a_n = 1$，则
$$ d(L) = \min_{1 \leq i \leq n} \bigl( n\,v_K(ia_i) + i - 1 \bigr) . $$ {#eq:lunr-d-formula}
所以$d(L) \geq n - 1$，当且仅当$L/K$是驯分歧时取等号。
:::

::: proof
设$\Pi'$是另一个统一化元，其多项式为$h(x)$。$\Pi$的幂和$\Pi'$的幂是$\mathcal{O}_L$在$\mathcal{O}_K$上的两组基。基变换矩阵$C$及其逆矩阵的元素都属于$\mathcal{O}_K$，因此$\det C$是一个单位。多项式的判别式是其幂基的迹矩阵$\operatorname{Tr}(\Pi^{i + j})$的行列式，如@def:nrmd-discriminant所示。所以$\operatorname{disc} h = (\det C)^2\operatorname{disc} g$，从而赋值相等。

在$g'(\Pi) = \sum_{i = 1}^{n} ia_i\Pi^{i - 1}$中，项$i$的赋值是$v_L = n\,v_K(ia_i) + i - 1$。这些数模$n$互不相同，因此其中最小的一个就是和的赋值。项$i = n$给出$n\,v_K(n) + n - 1$。满足$i < n$的项至少给出$n$。所以$d(L) \geq n - 1$，当且仅当$n$是$K$的单位时取等号。
:::

公式由系数读出$d(L)$。在第八章中，同一个数是$L/K$的判别式的指数。

## 质量公式

若$K$的特征不整除$n$，则空间$\mathcal{E}_n$被划分为有限多个开部分，每部分对应一个同构域类。每个部分的大小如何？我们通过模高次幂$\mathfrak{m}$的剩余类份额来度量。

::: example ex:lunr-discs ($\mathbb{Q}_2$上的六个分歧二次域)
设$g(x) = x^2 + ax + b$，其中$a, b \in 2\mathbb{Z}_2$，且$\frac b2$是一个单位。该域是$\mathbb{Q}_2(\sqrt c)$，其中$c = (\frac a2)^2 - b$。

*$v(a) = 1$。* 这里$(\frac a2)^2 \equiv 1 \pmod 8$，所以$c \equiv 1 - b$。对于$b \equiv 2 \pmod 8$，这等于$7$；对于$b \equiv 6$，它等于$3$。因此，两个满足$d(L) = 2$的域各得到满足$v(a) = 1$的多项式的一半。这就是所有多项式中占$\frac14$的份额。

*$v(a) \geq 2$。* 写出$a = 4a_1$和$b = 2b_1$。于是$c = 2(2a_1^2 - b_1)$。若$a_1$是偶数，则$2a_1^2 - b_1$模$8$的类等于$-b_1$的类；若$a_1$是奇数，则它等于$2 - b_1$的类。两种情况下，单位$b_1$模$8$的四个类给出四个单位，因此每个满足$d(L) = 3$的域都得到份额$\frac18$。

和是$2 \cdot \frac14 + 4 \cdot \frac18 = 1$，这理所当然。@fig:lunr-finite显示了各个部分。
:::

::: figure fig:lunr-finite {fig=t5-lunr-finite width=0.95}
艾森斯坦多项式$x^2 + ax + b$在$\mathbb{Z}_2$上。每一列是$a$模$8$的一个类，每一行是$b$模$16$的一个类。单元格中的数是使该域为$\mathbb{Q}_2(\sqrt c)$的$c$。两个域填充满足$v(a) = 1$的列，另外四个域填充其余的列。
:::

在例子中，份额是$\frac12 \cdot 2^{-(d(L) - 1)}$。一般地，$L$类的份额是
$$ \frac{1}{\lvert \operatorname{Aut}(L/K) \rvert} \cdot q^{-(d(L) - n + 1)} . $$ {#eq:lunr-share}
我们不证明这一点。思路如下：把$L$的每个统一化元映射到它的极小多项式。这是从统一化元集合（一个圆盘去掉一个小圆盘）到$\mathcal{E}_n$的映射。像中的每个点来自$\lvert \operatorname{Aut}(L/K) \rvert$个统一化元。雅可比行列式说明映射如何改变体积，在正规化后它等于$q^{-(d(L) - n + 1)}$。对于驯分歧扩张，没有体积损失。

$L$的类由$\bar K$的$n/\lvert \operatorname{Aut}(L/K) \rvert$个子域组成。所有份额之和为$1$。因此，这些$\bar K$的$L$个子域上的$q^{-(d(L) - n + 1)}$之和为$n$。

::: theorem thm:lunr-mass (塞尔质量公式，不加证明地陈述) {lean="none: the book states this result without a proof"}
设$K$是一个局部域，其剩余域中含有$q$个元素，且$n \geq 1$。则
$$ \sum_{L} q^{-(d(L) - n + 1)} = n , $$ {#eq:lunr-mass}
其中$L$遍历$\bar K$中$K$的次数为$n$的完全分歧可分离扩张。
:::

这就是**塞尔质量公式**（@serre1978）。如果$K$的特征整除$n$，则这个和有无穷多项，并收敛到$n$。右边与$K$无关：一个有很多扩张的域，其扩张的$d(L)$较大。

::: example ex:lunr-mass-check (两项检验)
对于$K = \mathbb{Q}_2$和$n = 2$，各项为$2^{-(d(L) - 1)}$。开头给出两个$d(L) = 2$的域和四个$d(L) = 3$的域。所以和为$2 \cdot \frac12 + 4 \cdot \frac14 = 2$。

当$n$与$q$互素时，所有项都是$1$。因此公式说明，$\bar K$中次数为$n$的完全分歧扩张有$n$个。这是@cor:lunr-tame-count。
:::

若$p$不整除$n$，我们可以数出所有次数为$n$的扩张，而不仅仅是完全分歧的。每个剩余次数为$f$的扩张$L$在域$K_f$上是完全分歧的，在那里@cor:lunr-tame-count再次适用。

::: example ex:lunr-small-degrees ($\mathbb{Q}_p$的二次、三次和四次扩张)
设$n = 2$且$p \neq 2$。有一个扩张满足$f = 2$，有两个满足$e = 2$。所以共有三个，与@prop:lunr-quadratic一致。设$n = 3$且$p \neq 3$。有一个扩张满足$f = 3$，有三个满足$e = 3$。所以共有四个。

设$n = 4$且$p \neq 2$。有一个扩张满足$f = 4$，有四个满足$e = 4$。满足$e = f = 2$的扩张包含次数为$2$的无分歧域$K_2$，并且它是$K_2$的两个分歧二次扩张之一。所以共有$1 + 2 + 4 = 7$个四次扩张。@exr:lunr-count-tame给出了每个$n$对应的数目。

四个三次域如何划分成类？其中一个无分歧。若$p \equiv 1 \pmod 3$，则$\mathbb{Q}_p$包含三次单位根，三个分歧域均为伽罗瓦域，共有四类。若$p \equiv 2 \pmod 3$，则三个分歧域为共轭域$\mathbb{Q}_p(\zeta_3^i\sqrt[3]p)$，共有两类。

若$p$整除$n$，则会有更多域。$\mathbb{Q}_2$有$7$个二次扩张，而不是$3$个。$\mathbb{Q}_3$有$22$个三次扩张，而不是$4$个，我们将在@sec:lunr-computing中看到这一点。这些情形下，质量公式的各项都小于$1$，因此要达到同样的和，就需要更多项。
:::

@fig:lunr-mass展示了次数为$2$和$3$的项。本图列出的$\mathbb{Q}_3$的三次扩张见@sec:lunr-computing。

::: figure fig:lunr-mass {fig=t5-lunr-mass width=0.95}
质量公式的各项。每个方框是一个子域$L$，属于$\bar K$，其高度为$q^{-(d(L) - n + 1)}$。次数为$2$的各列总高度为$2$，次数为$3$的各列总高度为$3$。在驯分歧情形下，有$n$个方框，高度为$1$。
:::

::: check chk:lunr-finite
1. 使用@eq:lunr-d-formula证明在特征$0$下$d(L) \leq n - 1 + n\,v_K(n)$成立。哪些多项式能达到这个值？
2. $\mathbb{Q}_2(i)$有多少个二次扩张？
3. 计算$d(L)$：分别取$x^3 + 3x^2 + 3$的一个根和$x^3 - 3$的一个根（在$\mathbb{Q}_3$上）。
:::
