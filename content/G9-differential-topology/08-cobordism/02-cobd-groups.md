---
title: 群
---

本章中，闭流形是紧致且无边界的。它可能有有限多个连通分支，各分支维数相同，也可能为空。空集是每个维数的流形，且具有一个定向。

## 定义

::: definition def:cobd-cobordism (配边) {lean="none: Mathlib has only SingularManifold for the objects of a bordism theory, and no cobordism relation"}
设$M$和$M'$为闭的$n$维流形。从$M$到$M'$的**配边**是紧致的$(n+1)$维流形$W$，并带有微分同胚$\partial W \cong M \sqcup M'$。若存在这样的配边，则称$M$与$M'$*配边*。

设$M$和$M'$具有定向。从$M$到$M'$的*有向配边*是紧致有向的$(n+1)$维流形$W$，且带有保持定向的微分同胚$\partial W \cong (-M) \sqcup M'$，其中$\partial W$带有边界定向。记作$\partial W = M' - M$。若存在这样的配边，则称$M$与$M'$*有向配边*。
:::

若一个流形与空流形配边，即它是某个紧致流形的边界，则称它*围成*该流形。带定向时，我们要求有一个紧致有向的$W$，满足$\partial W = M$。

第一个例子是圆柱$W = [0, 1] \times M$。在$t = 1$处外法向量为$\partial_t$，在$t = 0$处为$-\partial_t$，且它排在最前面。因此$\partial W = \{1\} \times M - \{0\} \times M$，如同第4章所述，而$W$是从$M$到$M$的有向配边。同一个流形$W$也是从$M \sqcup M$到$\emptyset$的配边。*每个流形都与自身的第二个副本一起围成一个边界。* 带定向时，起边界作用的是$M \sqcup (-M)$。称哪一端为起点只是个命名问题，但符号也随之确定。

::: pitfall pit:cobd-coarse (配边并不近似于相等)
配边的流形不一定具有相同的同调、相同的同伦类型或相同的连通分支数。此外，这一关系要求一个紧致的$W$。每个闭流形$M$都是非紧致流形$[0, 1) \times M$的边界，因此若缺少“紧致”一词，所有流形都将彼此配边。
:::

## 和与积

::: theorem thm:cobd-group (配边群与配边环) {lean="none: Mathlib has no cobordism relation"}
1. 配边是闭的$n$维流形上的等价关系，而有向配边是闭的有向$n$维流形上的等价关系。微分同胚的流形是配边的；带定向时，若微分同胚保持定向，结论相同。每种情况下的类都构成一个集合。无声向的类集合$[M]$是$\mathfrak{N}_n$，带定向时是$\Omega_n$。
2. 在$[M] + [N] = [M \sqcup N]$中，这两个集合都是阿贝尔群。零元是$[\emptyset]$，即所有边界流形的类。在$\Omega_n$中，有$-[M] = [-M]$。在$\mathfrak{N}_n$中，对每个$M$都有$2[M] = 0$。
3. 以$[M] \cdot [N] = [M \times N]$为基准，直接和$\mathfrak{N}_* = \bigoplus_n \mathfrak{N}_n$与$\Omega_* = \bigoplus_n \Omega_n$是关联的分次环，重点在于单位元。$\mathfrak{N}_*$是可交换的。在$\Omega_*$中，有$xy = (-1)^{mn} yx$对$x \in \Omega_m$和$y \in \Omega_n$成立。
:::

我们称$\mathfrak{N}_n$和$\Omega_n$为无定向和有定向的第$n$个**配边群**，称$\mathfrak{N}_*$和$\Omega_*$为无定向和有定向的**配边环**。

::: proof
*第一部分.* 我们写出有定向的情形；另一种情形则省略符号。设$\varphi \colon M \to M'$是保持定向的微分同胚。那么$[0, 1] \times M$，在$0$处为恒等映射，在$\varphi$处为$1$，是从$M$到$M'$的配边。对于$\varphi = \mathrm{id}$，这具有自反性。若$\partial W = M' - M$，则$\partial(-W) = M - M'$，因此该关系是对称的。设$\partial W = M' - M$和$\partial W' = M'' - M'$。将$W$与$W'$沿$M'$粘合（@prop:tubn-gluing）。在$\partial W$中，这部分具有$M'$的定向，在$\partial W'$中则具有相反的定向。因此粘合映射反转边界定向，而该命题的第4部分给出了$W \cup W'$的一个定向，使其同时延伸两者的定向。边界是$M'' - M$。

由@thm:msrd-whitney可知，每一个闭$n$-流形都微分同胚于$\mathbb{R}^{2n+1}$的一个子流形。因此，每类都包含一个$\mathbb{R}^{2n+1}$的子流形，有向情形下带有定向。这些子流形构成一个集合，这些类也构成一个集合。

*第二部分.* 如果$\partial W = M' - M$和$\partial V = N' - N$，则$\partial(W \sqcup V) = M' \sqcup N' - M \sqcup N$。因此，这个和是良定义的。它以$[\emptyset]$为零元，且满足结合律与交换律，因为不相交并集在微分同胚意义下也具有这些性质。$[M] = 0$恰好意味着$M$围成边界。圆柱的边界是$M \sqcup (-M)$，且无定向时为$M \sqcup M$。这给出了最后两个结论。

*第三部分.* 设$\partial W = M' - M$，设$N$为闭的。$W \times N$的外法向量就是$W$的外法向量，且它们排在最前面，因此$\partial(W \times N) = \partial W \times N = M' \times N - M \times N$。设$\partial V = N' - N$。$M \times V$的边界点有一个正基，形如（$TM$的基，外法向量，$T\partial V$的基）。为把外法向量移到前面，需要$m = \dim M$次交换。所以$\partial(M \times V) = (-1)^m M \times \partial V$，且$(-1)^m (M \times V)$是从$M \times N$到$M \times N'$的有向配边。因此乘积是良定义的。它满足分配律和结合律，因为这些定律对集合成立，且带符号$+1$的点是单位元。交换$M \times N \to N \times M$是一个微分同胚，它使定向乘以$(-1)^{mn}$。
:::

连通和不会产生新内容。$M \mathbin{\#} N$可通过对$M \sqcup N$中的两个点作手术（@def:tubn-connected-sum，@def:hndl-surgery）得到，所用圆盘的嵌入符合定向。该手术在两部分之间形成一个管子$[-1, 1] \times S^{n-1}$。这个管子是一个领圈，因此结果与直接粘合微分同胚。由@prop:hndl-trace可知，此手术的迹是一个有向配边。因此，对于维数为$n \geq 2$的连通有向流形，
$$ [M \mathbin{\#} N] = [M] + [N] \quad \text{in } \Omega_n , $$ {#eq:cobd-sum}
而无定向时，对圆盘的每种选择，结论在$\mathfrak{N}_n$中也同样成立。

## 维数 0、1 和 2

::: proposition prop:cobd-low (低维中的群) {lean="none: Mathlib has no cobordism relation and no classification of surfaces"}
1. $\Omega_0 \cong \mathbb{Z}$由各点符号之和给出，$\mathfrak{N}_0 \cong \mathbb{Z}/2$由点的个数给出。
2. $\Omega_1 = 0$ 和 $\mathfrak{N}_1 = 0$。
3. $\Omega_2 = 0$，以及$\mathfrak{N}_2 \cong \mathbb{Z}/2$与生成器$[\mathbb{R}P^2]$。
:::

::: proof
*第一部分.* 闭的有向0维流形是一个带符号的有限点集。紧致有向1维流形边界的符号之和为$0$（@eq:oint-sum-zero）。因此，符号之和是一个满同态$s \colon \Omega_0 \to \mathbb{Z}$。若$s = 0$，就把符号相反的点两两配对。每一对都是某个区间的边界，因此该类是$0$。无符号时，由@prop:pou-one-manifolds可知，有限点集是边界当且仅当其点数为偶数。

*第二部分.* 由@prop:pou-one-manifolds，闭的1维流形是有限个圆的并集。每个圆都围成一个圆盘，并且对圆盘的适当定向而言，圆的两种定向都成立。

*第三部分.* 球面$S^2$围成球体，环面$T^2 = S^1 \times S^1$围成$D^2 \times S^1$，两者对每种定向都成立。由@thm:hndl-surfaces，连通的闭有向曲面是$S^2$或$\#^g \, T^2$，而@eq:cobd-sum给出$[\#^g \, T^2] = g [T^2] = 0$。所以$\Omega_2 = 0$。无定向的连通闭曲面是$\#^h \, \mathbb{R}P^2$，它的类在$\mathfrak{N}_2$中是$h [\mathbb{R}P^2]$。由于$2[\mathbb{R}P^2] = 0$，群$\mathfrak{N}_2$最多只有两个元素$0$和$[\mathbb{R}P^2]$。这两个元素不同，因为$\chi(\mathbb{R}P^2) = 1$是奇数，而边界的欧拉示性数是偶数（@eq:hndl-euler-boundary）。
:::

这个证明还说明了如何从$\mathfrak{N}_2$中读出闭曲面的类：它是$\chi$模$2$。

::: example ex:cobd-klein (克莱因瓶围成边界)
由@ex:tubn-rp2-sum可知，克莱因瓶是$\mathbb{R}P^2 \mathbin{\#} \mathbb{R}P^2$。因此它的类是$2[\mathbb{R}P^2] = 0$。我们也可以看到一个以它为边界的三维流形。取$[0, 1] \times D^2$，用圆盘的反射把两端粘合。这个*实心克莱因瓶*的边界是$[0, 1] \times S^1$，其两端由圆的反射粘合，这就是克莱因瓶。它只在无定向时围成边界，因为它本身没有定向。
:::

::: example ex:cobd-rp3 (三维射影空间的边界为)
设$E = \{ (x, v) \in S^2 \times \mathbb{R}^3 : x \cdot v = 0 \}$为球面的切丛，设$D(E)$为其中满足$|v| \leq 1$的部分。这是一个紧致的4维流形，因为$1$是$|v|^2$在$E$上的正则值。它的边界是正交单位向量对的集合。映射$(x, v) \mapsto (x, v, x \times v)$是从这个集合到$SO(3)$的微分同胚，其中三个向量是列。由@thm:lgp-su2-so3得$SO(3) \cong \mathbb{R}P^3$。因此$\mathbb{R}P^3$是$S^2$上圆丛的总空间，并且它围成圆盘丛。作为流形，$E$是可定向的：$T_xS^2$的一个正基给出$T_xS^2 \oplus E_x$的一个正基，而两种选择给出相同的定向。所以$[\mathbb{R}P^3] = 0$在$\Omega_3$中也成立。
:::

射影平面则不同。我们将在第8.6节看到，不存在满足$k \geq 0$的$\mathbb{R}P^{2k}$围成边界。

## 配边作为箭头

我们可以把配边看作从$M$指向$M'$的箭头，并把箭头一个一个地粘合。从$M$到$M'$的两个定向配边，如果它们之间有一个在边界上为恒等映射的微分同胚，就表示同一个箭头。根据@prop:tubn-gluing的第3部分，粘合后的流形不依赖于领口的选择，所以复合是良定义的。它满足结合律，而圆柱是单位元。具有这种复合的对象和箭头构成一个*范畴*。这里，对象是闭的定向$n$-流形，而不相交并把对象和箭头并排放置。

阿蒂亚[@atiyah1988]用这类公理描述了一种*拓扑场论*。用我们的话说，它是一个规则$Z$，为每个对象指定一个有限维复向量空间，为每个箭头指定一个线性映射。它保持复合与恒等，把不交并变成张量积，并且$Z(\emptyset) = \mathbb{C}$。这样的$Z$为每个闭的$(n+1)$-流形指定一个数，因为闭流形是从$\emptyset$到$\emptyset$的箭头。

当$n = 1$时，所有对象都是圆的并。设$A = Z(S^1)$。把裤子从两个圆读到一个圆，得到一个线性映射$m \colon A \otimes A \to A$。把圆盘看作从$\emptyset$到$S^1$的箭头，得到一个元素$1 \in A$。把圆盘粘到裤子的一个入口上，结果是一个圆柱。所以$1$是乘法$m$的单位元。按照两种可能的方式粘合两条裤子，两个结果都是去掉四个圆盘的球面，曲面分类给出一个保持这四个圆的微分同胚。所以$m$满足结合律，同样也满足交换律。圆盘反向给出一个线性映射$\varepsilon \colon A \to \mathbb{C}$。把圆柱从两个圆读到$\emptyset$，得到形式$(a, b) \mapsto \varepsilon(ab)$，这个形式是非退化的。所以一个2维理论给出一个有限维交换代数$A$，并带有这样的映射$\varepsilon$，而代数定律就是曲面的图。

我们不再使用这种语言。群 $\mathfrak{N}_n$ 和 $\Omega_n$ 提出了一个更简单的问题：不是有多少条箭头，而是是否存在一条箭头。

::: check chk:cobd-groups
1. 设$M$是一个闭的定向流形，且有一个反转定向的微分同胚$M \to M$。证明$2[M] = 0$在$\Omega_n$中。
2. 在$\Omega_*$中，若$x$的次数为奇数，规则$xy$和$yx$对$x^2$有何说明？
3. 计算$T^2 \mathbin{\#} \mathbb{R}P^2$在$\mathfrak{N}_2$中的类，以及三个克莱因瓶与五个射影平面的不相交并的类。
:::
