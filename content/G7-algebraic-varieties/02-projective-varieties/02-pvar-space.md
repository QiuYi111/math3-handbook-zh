---
title: 射影 n 空间
---

## 把点看作直线

第 1 节中过$0$的直线，在任意维数和任意域上都有意义。

::: definition def:pvar-space (射影空间)
域$k$上的**射影 n 空间** $\mathbb{P}^n$是$k^{n + 1}$的一维子空间组成的集合。对$k^{n + 1}$中的$a = (a_0, \dots, a_n) \ne 0$，我们用$[a]$或$[a_0 : \dots : a_n]$表示由$a$张成的直线。数$a_0, \dots, a_n$是点$[a]$的齐次坐标。
:::

::: lean def:pvar-space
:::

一个点有许多坐标向量。根据定义
$$ [a] = [b] \iff b = \lambda a \text{ for some } \lambda \in k, \ \lambda \ne 0 , $$
而$[0 : \dots : 0]$不是点。在$\mathbb{C}$上的$\mathbb{P}^2$中，有$[2 : 4 : 1] = [4 : 8 : 2] = [1 : 2 : \tfrac12]$。单个坐标没有意义，但它们的比值有意义，命题$a_i = 0$也有意义。空间$\mathbb{P}^0$只有一个点。我们用$\mathbb{P}^n(K)$表示同一集合在另一个域$K$上的情形，例如$\mathbb{R}$或有限域$\mathbb{F}_q$。当$n = 1$时，$2$和$3$通常写作$[s : t]$、$[x : y : z]$和$[x : y : z : w]$。

## 标准仿射片

固定一个指标$i$。如果$a_i \ne 0$，就除以它。那么点$[a]$恰好有一个坐标向量，在第$i$个位置上是$1$，其余$n$个分量是自由的。

::: definition def:pvar-piece (标准仿射片)
对于$i = 0, \dots, n$，**标准仿射片**$U_i$是满足$a_i \ne 0$的点$[a] \in \mathbb{P}^n$的集合。映射
$$ \varphi_i : U_i \to \mathbb{A}^n , \qquad [a_0 : \dots : a_n] \longmapsto \left( \frac{a_0}{a_i}, \dots, \frac{a_{i - 1}}{a_i}, \frac{a_{i + 1}}{a_i}, \dots, \frac{a_n}{a_i} \right) , $$
是一个双射。它的逆将数字$1$放在位置$i$。
:::

::: lean def:pvar-piece
:::

每个点都有某个非零坐标，所以$\mathbb{P}^n = U_0 \cup \dots \cup U_n$。一片缺少哪些点？缺少满足$a_i = 0$的点。它们是维数为$n$的空间中过$0$的直线，因此构成一个$\mathbb{P}^{n - 1}$的副本。除非另有说明，我们用$\mathbb{A}^n$与$U_0$等同：
$$ (a_1, \dots, a_n) \longleftrightarrow [1 : a_1 : \dots : a_n] , $$ {#eq:pvar-embedding}
并称$H_\infty = \{ x_0 = 0 \}$为*无穷远超平面*。于是
$$ \mathbb{P}^n = \mathbb{A}^n \sqcup H_\infty = \mathbb{A}^n \sqcup \mathbb{A}^{n - 1} \sqcup \dots \sqcup \mathbb{A}^0 . $$ {#eq:pvar-cells}
在平面中，用字母$x, y, z$时，我们改用第 1 节的图示：$(x, y)$是$[x : y : 1]$，而$z = 0$是无穷远直线。把哪个坐标放在无穷远处是一个选择，@fig:pvar-pieces展示了它对一条曲线的影响。

::: figure fig:pvar-pieces {fig=g7-pvar-pieces width=0.98}
曲线$x^2 = yz$在平面的三个标准仿射片中的样子。(a) 在$z = 1$中，它是抛物线$y = x^2$。(b) 在$y = 1$中，它是抛物线$z = x^2$。(c) 在$x = 1$中，它是双曲线$yz = 1$。点$P = [1 : 1 : 1]$和$Q = [2 : 4 : 1]$在三幅图中都出现。
:::

::: example ex:pvar-pieces (三个仿射片中的同一条曲线)
把$x$、$y$和$z$都乘以$\lambda$时，方程$x^2 = yz$的真假不变，因为两边都得到因子$\lambda^2$。所以它定义了$\mathbb{P}^2$中的一个点集。现在设$k = \mathbb{C}$。点$Q = [2 : 4 : 1]$在曲线上。在片$z \ne 0$中，它是$(x, y) = (2, 4)$。在片$y \ne 0$中，我们除以$4$，得到$Q$为$(x, z) = (\tfrac12, \tfrac14)$。在片$x \ne 0$中，它是$(y, z) = (2, \tfrac12)$。第一片漏掉了曲线上的点$[0 : 1 : 0]$，它是第二幅图中的原点。第三片漏掉了$[0 : 1 : 0]$和$[0 : 0 : 1]$。
:::

## 线性子空间

对维数为$r + 1$的$k^{n + 1}$的子空间$W$，$\mathbb{P}^n$中位于$W$的点组成$\mathbb{P}^n$的一个*线性子空间*，维数为$r$。我们记它为$\mathbb{P}(W)$。它是$\mathbb{P}^r$的副本：$W$的一组基给出齐次坐标。当$r = 0, 1, 2$时，它是点、直线和平面；当$r = n - 1$时，它是超平面，即一个非零线性形式的零点集。空集是$\mathbb{P}(0)$，维数为$-1$。两条不同的直线……不对：两个不同的点$[a]$和$[b]$恰好在一条直线上，即直线$\mathbb{P}(\operatorname{span}(a, b))$。它的点是$[sa + tb]$，其中$(s, t) \ne (0, 0)$。

::: proposition prop:pvar-linear (线性子空间的交集) {lean="none: Mathlib has the dimension formula for subspaces, but no linear subspaces of P^n with the projective dimension and the line through a point that meets two of them"}
设$L$和$M$是$\mathbb{P}^n$的线性子空间，维数分别为$r$和$s$。

1. 若$r + s \ge n$，则$L \cap M$是维数至少为$r + s - n$的线性子空间。特别地，它非空。
2. 若$r + s = n - 1$且$L \cap M = \emptyset$，则过$L \cup M$外每一点，恰有一条直线与$L$和$M$都相交。
:::

::: proof
@exr:pvar-linear证明了第 2 部分。对第 1 部分，设$L = \mathbb{P}(V)$且$M = \mathbb{P}(W)$。$k^{n + 1}$中的直线同时位于$V$和$W$中，当且仅当它位于$V \cap W$中，所以$L \cap M = \mathbb{P}(V \cap W)$。由维数公式（A1，@thm:dimension-of-sum），
$$ \dim(V \cap W) = \dim V + \dim W - \dim(V + W) \ge (r + 1) + (s + 1) - (n + 1) = r + s - n + 1 . $$
所以$L \cap M$的维数至少为$r + s - n$。
:::

两条直线在$\mathbb{P}^2$处相交，因为$1 + 1 \ge 2$。一条直线与一个平面在$\mathbb{P}^3$处相交，两个平面在$\mathbb{P}^3$处共有一条直线。两条直线在$\mathbb{P}^3$处不一定相交，不相交的直线称为*异面直线*。第二部分说明：从两条异面直线外的任意一点，存在一条直线同时与这两条直线相切。

::: pitfall pit:pvar-coordinates (坐标不是函数)
考虑$k = \mathbb{C}$。$x$在$[1 : 2 : 3]$处的值不是$1$，因为$[1 : 2 : 3] = [2 : 4 : 6]$。比值$x/z$是片段$z \ne 0$上的一个函数。诸如$x + 1$这样的多项式在射影空间中没有零点集：它在向量$(-1, 0, 0)$处为$0$，在$(1, 0, 0)$处不是，而两者是同一点。
:::

::: check chk:pvar-space
1. 点$[0 : 3 : 6]$位于$\mathbb{C}$上的$\mathbb{P}^2$的哪些标准仿射片中？它在这些片中的坐标是什么？
2. 求直线$x + y = z$与$x + y = 2z$在$\mathbb{P}^2$中的公共点。
3. $\mathbb{P}^4$中的两个平面总是相交。至少相交于几个点？@prop:pvar-linear对$\mathbb{P}^5$中的两个平面说明了什么？
:::
