---
title: 单纯同调与奇异同调
---

我们现在有两种同调理论。单纯同调是有限且可计算的，但它依赖于一个三角复形。奇异同调仅依赖于空间本身，但其链是不可数的。本节将第一种理论映射到第二种理论，说明这种映射是同构，并得出结论：贝蒂数和欧拉示性数是空间的不变量。

## 比较映射

设$X$为一个三角复形，其空间为$|X|$。每个$n$-单纯形$x$都有其特征映射$\sigma_x \colon \Delta^n \to |X|$，这是一个$|X|$的奇异单纯形。在基上定义$\theta \colon C^\Delta_n(X) \to C_n(|X|)$为$\theta(x) = \sigma_x$。

::: lemma lem:shom-comparison-chain-map (比较映射是一个链映射) {lean="none: the statement uses the space of a Delta complex, which this library has not defined yet"}
对于每一个$n$-单纯形$x$和每一个$i$，都有$\sigma_x \circ \delta_i = \sigma_{d_i x}$。因此$\theta$是一个链映射，并诱导出同态$\theta_* \colon H^\Delta_n(X) \to H_n(|X|)$。
:::

::: proof
对于$t \in \Delta^{n-1}$，由@def:shom-delta-complex的关系可得$\sigma_x(\delta_i t) = [x, \delta_i t] = [d_i x, t] = \sigma_{d_i x}(t)$。因此
$$ \partial \theta(x) = \sum_i (-1)^i \sigma_x \circ \delta_i = \sum_i (-1)^i \sigma_{d_i x} = \theta(\partial x) , $$
并且@prop:shom-chain-map-homology得到$\theta_*$。
:::

::: theorem thm:shom-simplicial-singular (单纯同调与奇异同调一致) {lean="none: the statement uses the space of a Delta complex, which this library has not defined yet"}
对于每一个三角复形 $X$ 和每一个 $n$，映射 $\theta_* \colon H^\Delta_n(X) \to H_n(|X|)$ 是同构。
:::

第7.3节证明了该定理。证明需要用到对的长正合序列和割补性质，它们把$|X|$的同调与它的骨架的同调作比较。第一种情形现在就能看清。当$n = 0$时，$X$中由边链相连的顶点在$H^\Delta_0(X)$中有相同的类，这些类就是$|X|$的路径连通分量。因此由@thm:shom-h0得$H^\Delta_0(X) \cong H_0(|X|)$。当$n = 1$且$X$连通时，由@thm:shom-hurewicz和@prop:cw-presentation从$2$-骨架得到$H_1(|X|)$，而史密斯标准形从单纯边界得到了同一个群。

## 推论

利用该定理，我们可以从任意的三角复形结构读取奇异同调。从@ex:shom-tetrahedron、@prop:shom-torus、@prop:shom-rp2和@prop:shom-klein可知，
$$ H_n(S^2) \cong \mathbb{Z}, 0, \mathbb{Z} , \qquad H_n(T^2) \cong \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z} , $$
$$ H_n(\mathbb{R}P^2) \cong \mathbb{Z}, \mathbb{Z}/2, 0 , \qquad H_n(K) \cong \mathbb{Z}, \mathbb{Z} \oplus \mathbb{Z}/2, 0 $$
对$n = 0, 1, 2$成立；对$n \ge 3$有$H_n = 0$。特别地，$S^2$不可缩，因为$H_2(S^2) \ne 0$，并且$S^2$、$T^2$、$\mathbb{R}P^2$、$K$具有四种不同的同伦型。第3章用$\pi_1$得到了同样的结论，但这里的群是阿贝尔群，来自矩阵。

还有三个推论立即成立。第一，空间同胚的两个德尔塔复形具有同构的单纯同调，因为二者都是该空间的奇异同调。@fig:shom-snf中的$7$顶点环面与单顶点环面给出相同的群，程序已发现这一点。第二，如果$X$没有维数大于$d$的单纯形，那么对$n > d$有$H_n(|X|) = 0$，因为$C^\Delta_n(X) = 0$。第三，如果$X$是有限的，那么所有群$H_n(|X|)$都是有限生成的。奇异同调的定义本身并不显示这些事实。

## 贝蒂数

::: definition def:shom-betti (贝蒂数)
设$X$是一个同调群有限生成的空间。空间$X$在$n$次**贝蒂数**是$H_n(X)$的秩$b_n(X)$（@def:fab-rank）。$H_n(X)$的挠子群的不变因子就是它的挠系数。
:::

由@thm:fab-structure，$H_n(X) \cong \mathbb{Z}^{b_n(X)} \oplus \mathbb{Z}/d_1 \oplus \cdots \oplus \mathbb{Z}/d_k$，其中挠系数$d_1 \mid d_2 \mid \cdots \mid d_k$都大于$1$。这些数决定了该群。贝蒂数$b_n$也是向量空间$H_n(X) \otimes \mathbb{Q}$的维数，而@thm:shom-snf-homology给出有限复形的$b_n = c_n - r_n - r_{n+1}$。

::: proposition prop:shom-euler (欧拉示性数) {lean="none: this library has not stated it yet"}
设$C$为一个链复形，具有$C_n = \mathbb{Z}^{c_n}$，且$c_n = 0$对于$n < 0$和$n > N$成立。则
$$ \sum_{n=0}^{N} (-1)^n c_n = \sum_{n=0}^{N} (-1)^n \operatorname{rank} H_n(C) . $$
:::

::: proof
由@thm:shom-snf-homology，$\operatorname{rank} H_n(C) = c_n - r_n - r_{n+1}$，且$r_0 = r_{N+1} = 0$。在$r_n + r_{n+1}$的交错和中，每个满足$1 \le n \le N$的$r_n$都出现两次，符号分别为$(-1)^n$和$(-1)^{n-1}$。因此相互抵消，$(-1)^n (r_n + r_{n+1})$之和为$0$。
:::

对于有限德尔塔复形$X$，数$\chi(X) = \sum_n (-1)^n c_n$（其中$c_n$是$n$维单纯形的个数）称为欧拉示性数。由@prop:shom-euler和@thm:shom-simplicial-singular，
$$ \chi(X) = \sum_n (-1)^n b_n(|X|) , $$ {#eq:shom-euler}
它只依赖于空间$|X|$。这就是欧拉计数@sec:shom-examples的原因。球面的每个三角剖分都满足$V - E + F = b_0 - b_1 + b_2 = 1 - 0 + 1 = 2$。环面的每个三角剖分都满足$V - E + F = 1 - 2 + 1 = 0$。对有$c_n$个$n$维胞腔的每个有限CW复形也成立，第8章会用胞腔同调证明。对多边形的字，@eq:shom-euler解释了第5章中的数$\chi(w)$。

## 曲面

欧拉示性数给出每个闭曲面的$b_2$。在$M_g$的多边形中心放一个新顶点，该多边形有$4 g$条边，再把它与各顶点相连。这把多边形分成$4 g$个三角形；把中心放在每个三角形的最后，就得到一个 Delta 复形。它有$2$个顶点、$2 g + 4 g$条边和$4 g$个三角形，所以$\chi = 2 - 2 g$。由@cor:shom-h1-examples取$b_0 = 1$和$b_1 = 2 g$，@eq:shom-euler给出$b_2(M_g) = 1$。同样地，$N_h$的多边形给出$\chi = 2 - 3 h + 2 h = 2 - h$；再由$b_1(N_h) = h - 1$得到$b_2(N_h) = 0$。因为$H_2$是$2$维复形中$2$维闭链构成的群，而它是自由群的子群，所以它没有挠。

| 空间 | $b_0$ | $b_1$ | $b_2$ | $H_1$的挠部分 | $\chi$ |
| --- | --- | --- | --- | --- | --- |
| 点 | $1$ | $0$ | $0$ | 无 | $1$ |
| $S^1$ | $1$ | $1$ | $0$ | 无 | $0$ |
| $S^2$ | $1$ | $0$ | $1$ | 无 | $2$ |
| $T^2$ | $1$ | $2$ | $1$ | 无 | $0$ |
| $M_g$ | $1$ | $2 g$ | $1$ | 无 | $2 - 2 g$ |
| $\mathbb{R}P^2$ | $1$ | $0$ | $0$ | $\mathbb{Z}/2$ | $1$ |
| $K$ | $1$ | $1$ | $0$ | $\mathbb{Z}/2$ | $0$ |
| $N_h$ | $1$ | $h - 1$ | $0$ | $\mathbb{Z}/2$ | $2 - h$ |

可定向曲面有$b_2 = 1$，且没有挠。其余曲面有$b_2 = 0$，挠为$\mathbb{Z}/2$。环面和克莱因瓶的欧拉示性数相同，但$b_1$和挠都不同。庞加莱正是用这些数——贝蒂数和挠系数——作为空间的不变量。诺特后来认识到，它们是同一个对象——群$H_n$——的不变量；从数到群的转变，正是本章视角的转变。

当有挠时，域上同调的贝蒂数不同于$\mathbb{Z}$上同调的贝蒂数。在$\mathbb{Z}/2$上，射影平面的边界矩阵由@prop:shom-rp2模$2$约化得到，$\partial_2$的秩从$2$降到$1$。因此它模$2$的贝蒂数为$1, 1, 1$，交错和为$1$，$\chi$相同。第9章用系数同调精确说明了这一点。

::: check chk:shom-comparison
1. 一个顶点数为$V$、边数为$E$、连通分量数为$k$的有限图，其贝蒂数是多少？
2. 一个三角复形具有$c = (1, 3, 2)$和$b_1 = 1$。$b_2$是什么？
3. 证明表中$S^2$、$T^2$、$\mathbb{R}P^2$、$K$中任意两个的同调群都不同。
:::
