---
title: 滤过余极限
---

集合链的余极限是它的并，且并中每个元素属于链中的某个集合。两个元素相等，是指它们在某个后续阶段变得相等。本节找出这样的形状：按它取的集合余极限都具有这种简单形式。对这些形状，余极限与有限极限可交换，所以沿这种形状取的群余极限就是底层集合的余极限。

## 滤过范畴

有向集中任意两个元素都有上界。滤过范畴对对象也提出同样的要求，还要求两个平行态射最终变得相等。

::: definition def:lim-filtered (滤过范畴与滤过余极限)
一个范畴$J$是**滤过范畴**，当满足以下三个条件时。

1. $J$至少有一个对象。
2. 对于对象$i$和$j$，存在一个对象$k$以及态射$i \to k$和$j \to k$。
3. 对于平行态射 $u, v \colon i \to j$，存在一个态射 $w \colon j \to k$ 满足 $w \circ u = w \circ v$。

一个**滤过余极限**是图$D \colon J \to \mathcal{C}$的余极限，其中$J$小且滤过。
:::

::: lean def:lim-filtered
:::

有三类范畴是滤过的。

1. 一个有向集，看作预序。条件3取$w = 1_j$即成立，因为预序至多有一个态射$i \to j$。链$\mathbb{N}$是一个例子。
2. 有终对象$1$的范畴。对平行的$u, v \colon i \to j$，$u$和$v$与态射$j \to 1$的复合相等，因为只有一个态射$i \to 1$。
3. 点$a$在空间中的开邻域偏序的对偶。两个邻域$U$和$V$都包含邻域$U \cap V$，它在反序中是上界。

有两个对象的离散范畴不是滤过的，因为条件2不成立。平行对不是滤过的：它的两个态射$u, v \colon 0 \to 1$不同，而$1$中唯一的出态射是$1_1$。群$G \ne \{e\}$的范畴$\mathsf{B}G$也不是滤过的，因为$w g = w$对$g \ne e$不成立。所以余积和余等化子的形状不是滤过的。

三个条件给出了关于$J$的有限部分的余锥。一个有限范畴具有有限多个对象和态射。

::: lemma lem:lim-finite-cocone (过滤范畴中的有限图)
设$J$滤过，设$F \colon K \to J$为图，其中$K$有限。则$F$有余锥。
:::

::: proof
由条件1、条件2以及对$K$的对象数归纳可知，存在对象$j_0$，并对$K$的每个对象$k$，存在态射$a_k \colon F(k) \to j_0$。余锥条件可能不成立。对$K$的每个态射$e \colon k \to k'$，从$F(k)$到$j_0$的态射$a_{k'} \circ F(e)$和$a_k$平行。条件3给出$w_e \colon j_0 \to j_e$满足$w_e \circ a_{k'} \circ F(e) = w_e \circ a_k$。

再由条件2，所有$j_e$都有到同一对象$j_1$的态射$b_e \colon j_e \to j_1$。复合$b_e \circ w_e \colon j_0 \to j_1$平行，有限次使用条件3可得$c \colon j_1 \to j_2$，使所有$c \circ b_e \circ w_e$都等于一个态射$w$。于是态射$w \circ a_k$构成以$j_2$为顶点的余锥：对每个$e \colon k \to k'$，
$$ w \circ a_{k'} \circ F(e) = c \circ b_e \circ w_e \circ a_{k'} \circ F(e) = c \circ b_e \circ w_e \circ a_k = w \circ a_k . $$
:::

::: lean lem:lim-finite-cocone
:::

## 集合的滤过余极限

在@prop:lim-set的余极限中，生成的关系是$\sim$，两个元素可能经过一长串步骤才相等。如果形状是滤过的，一步就够了。

::: proposition prop:lim-filtered-set (集合的滤过余极限)
设$J$是小的滤过范畴，$D \colon J \to \mathsf{Set}$是一个图。在不相交并$\coprod_i D(i)$上，当存在态射$u \colon i \to k$和$v \colon j \to k$使$D(u)(x) = D(v)(y)$时，规定$(i, x) \approx (j, y)$。则$\approx$是@prop:lim-set的等价关系$\sim$。因此，$D$的余极限是$\coprod_i D(i) / {\approx}$。余极限中每个元素都是某个$i$和某个$x$的$s_i(x)$，并且$s_i(x) = s_i(x')$当且仅当对某个$w \colon i \to k$有$D(w)(x) = D(w)(x')$。
:::

::: proof
关系$\approx$是自反的，因为$u = v = 1_i$，并且是对称的。为证传递性，设$(i, x) \approx (j, y)$由$u \colon i \to k$和$v \colon j \to k$给出，设$(j, y) \approx (l, z)$由$v' \colon j \to k'$和$w' \colon l \to k'$给出。条件2给出$a \colon k \to m$和$b \colon k' \to m$。从$j$到$m$的态射$a \circ v$和$b \circ v'$是平行的，所以条件3给出$c \colon m \to n$，其中$c \circ a \circ v = c \circ b \circ v'$。于是
$$ D(c a u)(x) = D(c a v)(y) = D(c b v')(y) = D(c b w')(z) , $$
所以 $(i, x) \approx (l, z)$。

关系$\approx$包含$\sim$的生成对：对$u \colon i \to j$，取$u$和$1_j$。如果$(i, x) \approx (j, y)$由$u$和$v$给出，则$(i, x) \sim (k, D(u)(x)) = (k, D(v)(y)) \sim (j, y)$。所以$\approx$是包含这些生成对的最小等价关系，也就是$\sim$。

对最后一个结论，设$s_i(x) = s_i(x')$，由$u, v \colon i \to k$和$D(u)(x) = D(v)(x')$得到。条件3给出$c$，其中$c \circ u = c \circ v$，而$w = c \circ u$满足要求。反方向可直接由$\approx$的定义看出。
:::

::: lean prop:lim-filtered-set
:::

@fig:lim-filtered画出一串群的链的前几行，这些群的并集是$\mathbb{Q}$。

::: figure fig:lim-filtered {fig=f6-lim-filtered width=0.8}
群链$\frac{1}{n!} \mathbb{Z}$及其并集$\mathbb{Q}$。四行展示了当$n = 1, 2, 3, 4$时，$\frac{1}{n!} \mathbb{Z}$中落在区间$[0, 1]$内的点$0, 1/n!, \dots, 1$。每一行都包含在下一行中，链的并集是$\mathbb{Q}$。程序检验了：对$n \le 6$有$\frac{1}{n!} \mathbb{Z} \subseteq \frac{1}{(n+1)!} \mathbb{Z}$；并且每个满足$1 \le q \le 30$的分数$p/q$都在$\frac{1}{q!} \mathbb{Z}$中。它用并查集计算各行有限集合构成的链的余极限，并得出最后一行的$25$个点。
:::

1. *有理数。* 群$\frac{1}{n!} \mathbb{Z}$构成一个链，因为$\frac{1}{n!} = \frac{n+1}{(n+1)!}$。每个满足$q \ge 1$的分数$p/q$都在$\frac{1}{q!} \mathbb{Z}$中，因为$q$整除$q!$。所以这个链在$\mathsf{Set}$中的余极限是$\mathbb{Q}$。它在$\mathsf{Ab}$中也是余极限。并集中的两个元素都在这个链的同一个群里，所以它们的和在那里有定义。而同态的余锥给出并集上的同态。
2. *普吕弗群。* 固定一个素数$p$，令$D(n) = \mathbb{Z}/p^n$，映射为$\mathbb{Z}/p^n \to \mathbb{Z}/p^{n+1}$：$x \mapsto p x$。映射$x \mapsto x / p^n$把$\mathbb{Z}/p^n$与$\mathbb{Q}/\mathbb{Z}$的子群$\frac{1}{p^n} \mathbb{Z} / \mathbb{Z}$等同起来。在这些映射下，$x \mapsto p x$变成包含映射，因为$x / p^n = p x / p^{n+1}$。所以余极限是并集$\mathbb{Z}[1/p] / \mathbb{Z}$，即普吕弗群。它是无限的，并且每个元素的阶都是$p$的幂。
3. *芽。* 设$a$是空间$X$中的一个点。规则$U \mapsto C(U, \mathbb{R})$以及限制映射构成一个图，其指标范畴是$a$的开邻域构成的偏序集的反范畴。由@prop:lim-filtered-set可知，它的余极限是$a$处的芽的集合：如果两个函数在$a$的某个更小的邻域上相同，它们就有相同的芽。这里的映射不是单射，所以余极限不是并集。第12章把这个余极限称为茎。

## 滤过余极限与有限极限可交换

设$D \colon J \times K \to \mathsf{Set}$是一个函子。记$D(u, k)$为$D(u, 1_k)$，记$D(j, e)$为$D(1_j, e)$。对每个$k$，令$C(k) = \operatorname{colim}_j D(j, k)$，并把$[j, y]$记作$y \in D(j, k)$的类。从$\lim_k D(j, k)$到$\lim_k C(k)$的映射$(x_k)_k \mapsto ([j, x_k])_k$在$j$中构成一个余锥。因此它们给出一个映射
$$ \varphi \colon \operatorname{colim}_j \lim_k D(j, k) \to \lim_k \operatorname{colim}_j D(j, k) . $$

::: theorem thm:lim-filtered-commute (滤过余极限与有限极限可交换)
设$J$是小的滤过范畴，$K$是有限的，$D \colon J \times K \to \mathsf{Set}$是一个函子。则映射$\varphi$是双射。
:::

::: proof
由@prop:lim-filtered-set可知，$\varphi$的定义域中的元素是相容族$x = (x_k)$的类$[j, x]$，其中各分量属于$D(j, -)$，并且$\varphi([j, x]) = ([j, x_k])_k$。如果$J$中的态射$u$和$v$满足在$C(k)$中$[j, y] = [j, y']$，那么由@prop:lim-filtered-set的最后一条结论，可以用一个有$D(w, k)(y) = D(w, k)(y')$的态射$w \colon j \to m$取代它们。

*满射。* 设$(c_k) \in \lim_k C(k)$，其中$c_k = [j_k, y_k]$。由于$K$只有有限多个对象，条件1和条件2给出一个对象$j$和态射$a_k \colon j_k \to j$。把$y_k$换成$D(a_k, k)(y_k)$，它属于同一个类。于是得到$c_k = [j, y_k]$，对所有$k$都是同一个$j$。对$K$的每个态射$e \colon k \to k'$，相容性说明在$C(k')$中$[j, D(j, e)(y_k)] = [j, y_{k'}]$成立。因此存在$w_e \colon j \to j_e$，使得
$$ D(w_e, k')(D(j, e)(y_k)) = D(w_e, k')(y_{k'}) . $$
态射$w_e$在$J$中构成一个有限图。由@lem:lim-finite-cocone可知，它有一个余锥：顶点为$j^\ast$，有一个态射$b \colon j \to j^\ast$，还有态射$b_e \colon j_e \to j^\ast$满足$b_e \circ w_e = b$。于是对每个$e$有$D(b, k')(D(j, e)(y_k)) = D(b, k')(y_{k'})$。令$z_k = D(b, k)(y_k)$。由于$D$是定义在$J \times K$上的函子，有$D(j^\ast, e) \circ D(b, k) = D(b, k') \circ D(j, e)$。所以
$$ D(j^\ast, e)(z_k) = D(b, k')(D(j, e)(y_k)) = D(b, k')(y_{k'}) = z_{k'} , $$
并且$z = (z_k)$是$D(j^\ast, -)$的一个相容族。它的像是$\varphi([j^\ast, z]) = ([j^\ast, z_k])_k = (c_k)$。

*单射。* 设$[j, x]$和$[j', x']$有相同的像。由条件2，可以把它们移到同一个对象上，所以设$j = j'$。对每个对象$k$，在$C(k)$中$[j, x_k] = [j, x'_k]$，因此存在$w_k \colon j \to m_k$使$D(w_k, k)(x_k) = D(w_k, k)(x'_k)$成立。由@lem:lim-finite-cocone可知，由$w_k$构成的有限图有一个余锥，其中有态射$b \colon j \to m$通过每个$w_k$分解。于是对所有$k$有$D(b, k)(x_k) = D(b, k)(x'_k)$成立。因此$x$和$x'$在$\lim_k D(m, k)$中的像相同，所以$[j, x] = [j, x']$。
:::

::: lean thm:lim-filtered-commute
:::

需要两个假设。两个例子说明这一点，第三个例子展示定理的实际应用。

1. *无限极限。* 设$J = \mathbb{N}$，设$K$是$\mathbb{N}$上的离散范畴，并设：$D(n, k) = \{\ast\}$（当$k < n$时），$D(n, k) = \varnothing$（当$k \ge n$时）；映射只有可能的那一种。每个$\operatorname{colim}_n D(n, k)$都是一个点，所以$\varphi$的右边是一个点。每个积$\prod_k D(n, k)$都是空集，因为它的因子$D(n, n)$是空集。所以左边是空集。
2. *一个余积。* 设$J$是具有两个对象的离散范畴，它不是过滤的，设$K$是具有两个对象的离散范畴。一个函子$D$由四个集合$A(j) = D(j, 0)$和$B(j) = D(j, 1)$构成。对于$A = (1, 3)$和$B = (2, 4)$，乘积的余极限有$1 \cdot 2 + 3 \cdot 4 = 14$个元素。乘积的余极限有$4 \cdot 6 = 24$个元素。
3. *一条链。* 对于链$0 \to 1 \to 2$（它是滤过范畴），设$A$是包含关系$\{0\} \subseteq \{0, 1\} \subseteq \{0, 1, 2\}$，设$B$是集合的包含关系，大小分别为$2, 3, 4$。$A \times B$的余极限有$12 = 3 \cdot 4$个元素，正如定理所述。

包`finlim`中的测试`TestFilteredCommutes`用`Colimit`计算最后两个例子，得到$14$、$24$和$12$。

这个定理解释了有理数的例子。群$G$的群运算是一个映射$G \times G \to G$。当$K$是只有两个对象的离散范畴时，定理指出$\operatorname{colim}_j (G_j \times G_j)$等于$(\operatorname{colim}_j G_j) \times (\operatorname{colim}_j G_j)$。所以滤过图中的群的群运算给出集合的余极限上的群运算。这样，遗忘函子$\mathsf{Grp} \to \mathsf{Set}$保持滤过余极限，但不保持余积（@sec:lim-preservation）。环和模也是如此。

::: check chk:lim-filtered
1. 偏序集$\{a, b, c\}$，在$a \le c$与$b \le c$下，是滤过范畴吗？偏序集$\{a, b\}$，$a$与$b$之间没有关系，它是滤过的吗？
2. 设$D \colon \mathbb{N} \to \mathsf{Ab}$把每个$n$映到$\mathbb{Z}$，把每个态射$n \to n + 1$映到乘以$2$。证明$(n, x)$在余极限中的类等于$(n + 1, 2x)$的类，并且$[(n, x)] \mapsto x / 2^n$是从余极限到$\mathbb{Z}[1/2]$的双射。
3. 在普吕弗群$\operatorname{colim}_n \mathbb{Z}/2^n$中，求$3 \in \mathbb{Z}/8$中元素所属类的阶。
:::
