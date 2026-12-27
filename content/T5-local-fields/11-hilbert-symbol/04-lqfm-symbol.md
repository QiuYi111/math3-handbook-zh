---
title: 希尔伯特符号
---

现在我们来研究秩为$3$的形式。如果我们将$ax^2 + by^2 + cz^2$乘以$-c$，并用$z$代替$cz$，就得到$(-ac)x^2 + (-bc)y^2 - z^2$。因此，只需研究方程$z^2 = ax^2 + by^2$。

::: definition def:lqfm-symbol (希尔伯特符号)
设$K$为特征不等于$2$，或$K = \mathbb{R}$，或$K = \mathbb{C}$的局部域。对于$a, b \in K^\times$，**希尔伯特符号**是
$$ (a, b) = \begin{cases} 1 & \text{if } z^2 = ax^2 + by^2 \text{ has a solution } (x, y, z) \neq (0, 0, 0) \text{ in } K^3 , \\ -1 & \text{if not.} \end{cases} $$ {#eq:lqfm-symbol}
对于一个位置 $v$ 的 $\mathbb{Q}$ 和 $a, b \in \mathbb{Q}^\times$，我们用 $(a, b)_v$ 表示 $\mathbb{Q}_v$ 中的符号，其中 $\mathbb{Q}_\infty = \mathbb{R}$。
:::

::: lean def:lqfm-symbol
:::

所以$(a, b) = 1$表示形式$\langle a, b, -1 \rangle$是各向同性的。由@cor:lqfm-represents，这等价于：形式$\langle a, b \rangle$表示$1$。有三条规则可以直接得到。该符号是对称的，即$(a, b) = (b, a)$。它只取决于$a$和$b$平方类的类。并且对所有的$b$，有$(1, b) = 1$。对于秩$3$，我们有如下规则
$$ \langle a, b, c \rangle \text{ is isotropic if and only if } (-ac, -bc) = 1 . $$ {#eq:lqfm-ternary}

在$\mathbb{C}$上，该符号始终为$1$。在$\mathbb{R}$上，当$a$和$b$均为负数时，它为$-1$，否则为$1$（@exr:lqfm-real）。

## 符号与范数

如果$a$不是平方数，那么$z^2 - ax^2$是元素$z + x\sqrt a$从域$K(\sqrt a)$的范数。

::: proposition prop:lqfm-norm (符号作为范数条件) {lean="none: the proof is long and is left to a later pass"}
设$K$是一个特征不为$2$的域，且设$a, b \in K^\times$。方程$z^2 = ax^2 + by^2$在$K$中有非平凡解，当且仅当$b$是$K(\sqrt a)^\times$中某元素的范数。若$a$是平方数，则$K(\sqrt a) = K$，范数为恒等映射，两个命题对每个$b$均成立。
:::

::: proof
若$a = c^2$，则$(1, 0, c)$是解，且$b$是$b$的范数。现在设$a$不是平方数。若$b = N(z + x\sqrt a) = z^2 - ax^2$，则$(x, 1, z)$是解。设$(x, y, z)$为非平凡解。若$y = 0$，则$z^2 = ax^2$，且$x \neq 0$使$a$成为平方数，而$x = 0$给出$z = 0$。所以$y \neq 0$，且$b = (z/y)^2 - a(x/y)^2$是$\frac zy + \frac xy\sqrt a$的范数。
:::

来自$K(\sqrt a)^\times$的范数构成一个群。我们写
$$ N_a = N\bigl( K(\sqrt a)^\times \bigr) = \{ b \in K^\times : z^2 = ax^2 + by^2 \text{ has a nontrivial solution} \} . $$ {#eq:lqfm-norm-group}
$\sqrt a$的范数是$-a$（当$a$不是平方数时），所以在所有情况下都得$-a \in N_a$。故$b \in N_a$当且仅当$-ab \in N_a$。由此得到这个符号
$$ (a, -a) = 1 , \qquad (a, b) = (a, -ab) , \qquad (a, a) = (a, -1) . $$ {#eq:lqfm-rules}
最后一条规则是第二条规则在$b = a$时的情形，因为$-a^2$和$-1$属于同一类。

群$N_a$包含所有平方$c^2 = N(c)$。对于局部域$K$，它的大小是已知的。

::: theorem thm:lqfm-symbol (希尔伯特符号是双乘性的且非退化的) {lean="none: the proof needs the index of the squares and the norm groups of quadratic extensions, which this library has not stated yet"}
设$K$为特征不等于$2$的局部域。对所有$a, a', b, b' \in K^\times$均有
$$ (a, bb') = (a, b)(a, b') , \qquad (aa', b) = (a, b)(a', b) . $$ {#eq:lqfm-bimultiplicative}
如果$a$不是平方数，则存在一个$b \in K^\times$满足$(a, b) = -1$。在这种情况下，$N_a$是$K^\times$的一个指数为$2$的子群。
:::

::: proof
如果$a$是平方数，则$(a, b) = 1$对所有$b$成立，且第一条规则成立。若$a$不是平方数，则$L = K(\sqrt a)$是次数为$2$的扩张。这是一个伽罗瓦扩张，因为特征不等于$2$，且$L$是局部域。由@thm:lrmg-norm-index及素数次数$r = 2$可知，群$N_a$在$K^\times$中指数为$2$。该定理在每个剩余特征下均成立，也适用于$2$。因此存在一个$b \notin N_a$，且$(a, b) = -1$成立。

映射 $K^\times \to K^\times/N_a \cong \{1, -1\}$ 是一个同态。它在 $N_a$ 上取值为 $1$，因此由 @prop:lqfm-norm 可知它是映射 $b \mapsto (a, b)$。这是第一条规则。第二条规则由对称性得出。
:::

::: pitfall pit:lqfm-any-field (并非在每个域上成立)
若我们以@eq:lqfm-symbol除以$\mathbb{Q}$来定义一个符号，则它不具有乘性。对于$a = -1$，方程为$z^2 + x^2 = by^2$。$3$、$7$和$21$这三个数都不能表示为两个有理数平方之和，因此这三个数的符号均为$-1$。但乘法规则会给出$(-1)(-1) = 1$，其中$21 = 3 \cdot 7$。集合$N_a$在每个域上构成一个群。指数$2$对局部域具有特殊意义。
:::

群 $K^\times/K^{\times 2}$是$\mathbb{F}_2$上的向量空间。它的维数是$2$，如果$q$是奇数；若是$K$是$\mathbb{Q}_2$的次数为$d$的扩张（@cor:lcdv-square-classes，且@prop:padl-squares对应$\mathbb{Q}_p$），则维数为$d + 2$。若我们将值$1$和$-1$在$\mathbb{F}_2$中写成$0$和$1$，则该符号是此空间上的对称双线性型，定理说明它是非退化的。线性代数由此给出两个我们后续会用到的事实。

::: corollary cor:lqfm-duality (规定符号) {lean="none: the proof needs the nondegeneracy of the Hilbert symbol, which this library has not stated yet"}
设$K$为特征不等于$2$的局部域。

1. 设$a, a' \in K^\times$使得$a$、$a'$和$aa'$不是平方数。则对所有符号$s, s' \in \{1, -1\}$，存在一个$x \in K^\times$，满足$(a, x) = s$和$(a', x) = s'$。
2. 若$N_a = N_{a'}$，则$aa'$是平方数。因此，$K$在$\bar K$中的两个不同的二次扩张具有不同的范群。$K^\times$中每个指数为$2$的子群都包含$K^{\times 2}$，且恰好是某个二次扩张的范群。
:::

::: proof
1. 映射$x \mapsto \bigl( (a, x), (a', x) \bigr)$是到$\{1, -1\}^2$的同态。如果它不是满射，则其像位于三个阶为$2$的子群之一或为平凡群。在每种情况下，$(a, x)$、$(a', x)$或乘积$(aa', x)$对所有$x$都是$1$。由@thm:lqfm-symbol可知，$a$、$a'$或$aa'$是平方数。

2. 若$N_a = N_{a'}$，则$(a, x) = (a', x)$对所有$x$成立。因此$(aa', x) = 1$对所有$x$成立，且$aa'$是平方数。现在$\sqrt{a'} \in K(\sqrt a)$。设向量空间$K^\times/K^{\times 2}$有$N$个元素。它有$N - 1$个索引为$2$的子空间，因为每个子空间都是恰好一个非零线性形式的核。还有$N - 1$个二次扩张，对应每一个类$a \neq 1$。它们的范数群不同，因此每个子群均出现。
:::

::: example ex:lqfm-norm-groups ($\mathbb{Q}_2$的七个范数群)
$\mathbb{Q}_2^\times$模平方的类是$1, 3, 5, 7, 2, 6, 10, 14$。在@ex:lrmg-norms-three和@ex:lrmg-norms-two中我们得到了$N_3 = \{1, 5, 6, 14\}$和$N_2 = \{1, 2, 7, 14\}$。域$\mathbb{Q}_2(\sqrt5)$是非分歧的，因此根据@prop:lunr-norm-units，它的范数是赋值为偶数的数，即$N_5 = \{1, 3, 5, 7\}$。这三个群也都可以由下一节的公式@eq:lqfm-two得到。其余部分可由双线性型得到。例如$(6, b) = (2, b)(3, b)$。因此$N_6$包含同时属于$N_2$和$N_3$的类，以及两者都不属于的类，即$\{1, 14, 3, 10\}$。

@fig:lqfm-norms展示了七个群。这是具有七个点和七条直线的平面：一条直线是阶为$4$的子群，不含类$1$。
:::

::: figure fig:lqfm-norms {fig=t5-lqfm-norms width=0.72}
$\mathbb{Q}_2$的七个二次扩张的范数群。七个点是$\mathbb{Q}_2^\times$模平方的类（除去$1$）。六条线段和圆各有三个点。再加上$1$，它们就是各自直线旁所标出的域的范数群。
:::

在$\mathbb{Q}_2(\sqrt a)$这条线上总是有类$-a$。类$a$本身恰好在$(a, a) = (a, -1) = 1$时出现，例如当$a = 2$时出现，而当$a = 3$时不出现。

::: check chk:lqfm-symbol
1. 仅用定义证明：$(a, b) = 1$若$a + b$是非零平方数。依此方法，求出$(2, 7)$、$(-3, 7)$和$(5, -1)$在$\mathbb{Q}_2$上的值。
2. 利用这些规则，由$N_3$和$N_2$求出$\mathbb{Q}_2$上的$(3, 3)$、$(3, 7)$和$(6, 6)$。
3. 设$K$为一个奇数$q$的局部域。在$K^\times/K^{\times 2}$中，有多少个类对$(a, b)$满足$(a, b) = 1$？对于$\mathbb{Q}_2$，又有多少个？
:::
