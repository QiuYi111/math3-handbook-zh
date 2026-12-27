---
title: 完备空间
---

::: definition def:cmpl-complete (完备度量空间)
一个度量空间$X$是**完备度量空间**，或称为**完备**的，当且仅当$X$中的每一个柯西序列都收敛于$X$中的一个点。
:::

::: lean def:cmpl-complete
:::

“of $X$”很重要。$\sqrt 2$的十进制近似值序列在$\mathbb{R}$中收敛，但在$\mathbb{Q}$中没有极限，因此$\mathbb{Q}$不完备。根据@prop:cmpl-cauchy-bounded，一个空间恰好当且仅当它的柯西序列与收敛序列相同，才是完备的。

实数轴是完备的。这是N1中的柯西准则（@thm:cauchy-criterion），而N1借助波尔扎诺-魏尔斯特拉斯定理，从完备公理（@def:reals-complete-field）推出该准则。反之也成立：具有阿基米德性质且每个柯西序列都收敛的有序域满足完备公理（@exr:cmpl-nested-intervals）。因此，对于实数而言，度量空间意义下的完备性就是N1中的完备性。离散空间是完备的，见@ex:cmpl-cauchy-examples的第2部分。

::: proposition prop:cmpl-rm-complete (空间$\mathbb{R}^m$是完备的)
空间$\mathbb{R}^m$对于度量$d_1$、$d_2$和$d_\infty$都是完备的。
:::

::: proof
这三个度量有相同的柯西序列和相同的收敛序列，因此只需考虑$d_\infty$。设$(x_n)$是$d_\infty$下的柯西序列，其坐标为$x_n = (x_{n,1}, \dots, x_{n,m})$。对每个$k$，都有$|x_{n,k} - x_{l,k}| \le d_\infty(x_n, x_l)$，所以第$k$个坐标构成实数中的柯西序列。由柯西准则可知，它有极限$y_k$。令$y = (y_1, \dots, y_m)$。给定$\varepsilon > 0$，对每个$k$，存在$N_k$，使得当$n \ge N_k$时，$|x_{n,k} - y_k| < \varepsilon$。当$n \ge \max(N_1, \dots, N_m)$时，得到$d_\infty(x_n, y) < \varepsilon$。因此，$x_n \to y$。
:::

::: lean prop:cmpl-rm-complete
:::

有限多个坐标中的最大值这一步，在序列的情形下不成立；而@sec:cmpl-function-spaces用不同的论证来处理序列空间和函数空间。

## 闭子空间

许多完备空间是某个更大完备空间的子集。下一个定理说明哪些子集会继承这一性质。

::: theorem thm:cmpl-closed-subspace (完备子空间)
设$Y$是度量空间$X$的一个子集，配备子空间度量。

1. 如果$Y$是完备的，则$Y$是$X$的闭集。
2. 如果$X$是完备的，且$Y$是$X$的闭集，则$Y$是完备的。

一个完备空间的子集是完备的，当且仅当它是闭集。
:::

::: proof
第一部分：设$y_n \in Y$且$y_n \to x$在$X$中。由@prop:cmpl-cauchy-bounded可知，序列$(y_n)$是柯西序列。$Y$中的距离就是$X$中的距离，所以它是$Y$中的柯西序列，且有极限$y \in Y$。它在$X$中也收敛于$y$，而$X$中的极限是唯一的，所以$x = y \in Y$。由@thm:mtop-closed-sequential可知，$Y$是闭集。

第二部分中，设$(y_n)$是$Y$的一个柯西序列。它也是$X$的一个柯西序列，因此在$X$中收敛于$x$。由于$Y$是闭集，@thm:mtop-closed-sequential推出$x \in Y$。所以$(y_n)$在$Y$中收敛。
:::

::: lean thm:cmpl-closed-subspace
:::

第一部分在每个度量空间$X$中都成立，无论它是否完备。它说明：一个完备空间在包含它的每个保持相同距离的空间中都是闭的。第二部分一次性给出了许多完备空间。

::: example ex:cmpl-complete-examples (完备子空间与非完备子空间)
1. 集合$[a, b]$、$[0, \infty)$、$\mathbb{Z}$和$\{0\} \cup \{ 1/n : n \ge 1 \}$是$\mathbb{R}$的闭集，因此它们是完备的。
2. 集合$(0, 1]$和$\{ 1/n : n \ge 1 \}$在$\mathbb{R}$中不闭，因此不完备。序列$1/n$在它们之中都是柯西序列，但在其中没有极限。
3. 集合$\mathbb{Q}$在$\mathbb{R}$中不闭，无理数集$\mathbb{R} \setminus \mathbb{Q}$也不闭。两者在通常距离下都不完备。
4. 闭单位球$\{ x : x_1^2 + \dots + x_m^2 \le 1 \}$和球面$\{ x : x_1^2 + \dots + x_m^2 = 1 \}$是$\mathbb{R}^m$中的闭集，因此它们是完备的。
:::

## 完备性不是开集的性质

两个具有相同开集的度量不一定在完备性上一致。在$\mathbb{R}$上，度量$d(x, y) = |\arctan x - \arctan y|$与通常的度量等价。通常的度量使$\mathbb{R}$成为完备空间，而对$d$而言，序列$x_n = n$是一个没有极限的柯西序列（见@ex:cmpl-cauchy-examples的第4部分）。另一方面，$(0, 1)$在通常度量下不完备，而@exr:cmpl-open-interval给出了$(0, 1)$上的一个与其等价的度量，使得该空间成为完备空间。

所以，完备性是度量本身的性质，开集不能决定它。G1把只依赖于开集的性质称为拓扑性质，完备性不是拓扑性质。但可比较的度量有相同的柯西序列和相同的收敛序列。所以，如果$d$和$d'$满足@eq:ms-comparable，那么$X$对$d$完备当且仅当它对$d'$完备。

::: check chk:cmpl-complete
1. 下列$\mathbb{R}$的子集哪些是完备的：$[1, \infty)$、$\mathbb{N}$、$\{ 1 + 1/n : n \ge 1 \}$、$\mathbb{Q} \cap [0, 1]$？
2. 集合$\{ (x, y) : xy = 1 \}$在平面的度量$d_2$下是否完备？开圆盘是否完备？
3. 设$Y$是度量空间中的有限子集。用两种方法证明$Y$是完备的。
:::
