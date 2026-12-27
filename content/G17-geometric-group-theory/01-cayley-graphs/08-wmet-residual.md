---
title: 透过有限商群来观察一个群
---

一个整数$k \ne 0$不是$0$模某个$m$。因此，$\mathbb{Z}$的有限商共同观测到每一个元素。对于哪些群成立这一性质？

::: definition def:wmet-residually-finite (可余有限群)
一个群$G$是**残差有限群**，如果对每个$g \ne 1$∈$G$，都存在从$G$到有限群的同态$\varphi$，且$\varphi(g) \ne 1$成立。
:::

由@lem:wmet-finitely-many可知，$G$中的有限指数子群的交集为$\{ 1 \}$。该性质通过$\varphi$的限制传递到子群中。

::: proposition prop:wmet-integer-matrices (整数矩阵群)
每个$\mathrm{GL}(n, \mathbb{Z})$的子群都是余有限的。
:::

::: proof
设$A \ne I$属于$\mathrm{GL}(n, \mathbb{Z})$。选取一个整数$m$，使其绝对值大于$A - I$中所有项的绝对值。模$m$的约化是到有限群$\mathrm{GL}(n, \mathbb{Z}/m)$的同态。$A - I$中的某一项不是$0$，因此它在模$m$下不是$0$，且$A$不会映射到$I$。
:::

所以$\mathbb{Z}^n$和$H(\mathbb{Z})$都是剩余有限的。对于$BS(1, 2)$，将映射$u \mapsto 2^ku + d$对一个大奇素数取模。对于$L_2$，让街道靠近一个有许多灯柱的圆。Malcev 证明了任意域上每个有限生成的矩阵群都是剩余有限的 [@malcev1940]。我们不使用这一结果。该群必须是有限生成的：满足$q \in \mathbb{Q}$的矩阵$\begin{pmatrix} 1 & q \\ 0 & 1 \end{pmatrix}$构成一个与$\mathbb{Q}$同构的群，而它不是剩余有限的（@exr:wmet-rationals）。

::: proposition prop:wmet-free-residual (自由群)
每一个自由群$F(S)$都是余有限的。
:::

::: proof
设$w = x_1 \cdots x_k$是满足$k \ge 1$的约化字。我们为每个$s \in S$找一个$\{ 0, 1, \dots, k \}$上的置换$\sigma_s$，使得$w$把$k$变到$0$。字母$x_i$必须把$i$送到$i - 1$。所以当$x_i = s$时，我们要求$\sigma_s(i) = i - 1$；当$x_i = s^{-1}$时，我们要求$\sigma_s(i - 1) = i$。这些要求互不冲突。如果有两个要求给$\sigma_s(i)$两个不同的值，或者把同一个值$i$给两个不同的点，那就只可能是$x_ix_{i+1}$为$ss^{-1}$或$s^{-1}s$的情形，而$w$是约化字。所以每个$\sigma_s$都是有限集的两个子集之间的单射，并且能扩充成一个置换。由@thm:pres-universal，这些$\sigma_s$给出从$F(S)$到有限群的同态，并且$w$不会映到$1$。
:::

## 两个推论

::: definition def:wmet-hopfian (霍普夫群)
一个群$G$称为**霍普夫群**，如果每个满同态$G \to G$都是同构。
:::

::: theorem thm:wmet-malcev (马尔采夫定理)
每一个有限生成的余有限群都是霍普菲安的。
:::

::: proof
设$\varphi \colon G \to G$是满射，且满足$\varphi(g) = 1$，其中$g \ne 1$为某值。选取一个从$\psi$到有限群$Q$的同态，且满足$\psi(g) \ne 1$。对$n \ge 0$，定义$\psi_n = \psi \circ \varphi^n$。由于$\varphi^n$是满射，存在$g_n$使得$\varphi^n(g_n) = g$成立。于是有$\psi_n(g_n) = \psi(g) \ne 1$，但对所有$m > n$都有$\psi_m(g_n) = 1$，因为$\varphi^m(g_n) = \varphi^{m-n}(g) = 1$。因此，同态$\psi_0, \psi_1, \dots$均互不相同。但从$G$到$Q$的同态由有限多个生成元的像所决定，故其数量是有限的。
:::

例如，如果$n$个元素生成$F_n$，那么它们构成一组基：将字母映射到这些元素的同态是满射，因此是同构。并非每一个有限生成群都是霍普夫群。鲍姆斯拉格和索拉特发现$BS(2, 3)$不是@baumslagsolitar1962。具有$a \mapsto a^2$和$t \mapsto t$的映射是一个满射同态，因为它的像包含$a^2$和$ta^2t^{-1} = a^3$。它将$[tat^{-1}, a]$映射到$[a^3, a^2] = 1$。第六章表明，这个交换子在$BS(2, 3)$中不是$1$。所以$BS(2, 3)$不是余有限的。

::: theorem thm:wmet-mckinsey (有限商解决了词问题。)
每一个有限呈现的余有限群都有可解的词问题。
:::

::: proof
设$G = \langle S \mid R \rangle$中$S$与$R$有限，设$w$是$S$中的一个词。轮流进行两次搜索，每次一步。第一次列出所有由$r^{\pm 1}$中各元素的共轭元相乘得到的乘积，当$w$的约化形式出现时停止。第二次遍历$m = 1, 2, \dots$，并遍历所有满足$s \in S$的置换族$\sigma_s \in S_m$。它检查每个关系式是否映到$1$，因而该置换族给出一个同态$G \to S_m$，并在$w$不映到$1$时停止。若$w = 1$在$G$中，则只有第一次搜索停止。若$w \ne 1$成立，则只有第二次搜索停止：某个$G$的有限商能看到$w$，且某个有限群可嵌入某个$S_m$中。
:::

麦肯锡在1943年把这一原理用于代数类[@mckinsey1943]。它对德恩函数无需设定上界，但也没有给出时间估计。借助@thm:pres-novikov-boone，它表明某个有限呈现群不是剩余有限的。

::: check chk:wmet-residual
1. 求$\mathbb{Z}^2$的一个有限商，使$(6, 10)$在该商中不等于$0$。
2. @prop:wmet-free-residual的证明为$w = ab$给出了哪些置换？
3. $\mathbb{Z}^\infty = \bigoplus_{\mathbb{N}} \mathbb{Z}$是霍夫型的吗？
:::
