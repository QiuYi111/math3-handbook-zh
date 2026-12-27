---
title: 答案与解法
---

## 自我检测

::: answer chk:avar-opening
1. 对于$(8, -24)$，值是$t = b/a = -3$，确实有$t^2 - 1 = 8$和$t^3 - t = -24$。对于$(-1, 0)$，它是$t = 0$。
2. 根据@prop:avar-node-ring的第3部分，只有奇部$t\,w(t^2)$起作用。对四个多项式$w$分别是$z$、$z - 1$、$0$和$z^2 - z$，其中$w(1) = 1, 0, 0, 0$。所以$t^3 \notin R$，其余三个都在$R$中。
3. 直线$y = tx$与$C$相交于原点和$\varphi(t)$。点$\varphi(t)$是原点，当且仅当$t = \pm 1$。所以直线$y = x$和$y = -x$与$C$只相交于原点。竖直线$x = 0$也是如此，因为在那里$y^2 = 0$。
:::

::: answer chk:avar-topology
1. 若多项式$f(x, y)$在所有点$(0, 1/n)$处为零，则$f(0, y)$有无穷多个根。所以$f(0, y) = 0$，从而$f$在直线$x = 0$上为零。闭包就是这条直线。
2. 设$f \in k[x, y]$。在$X$上它的取值是$f(a, a^2)$。这是关于$a$的多项式，所以它等于$0$或有有限多个根。因此闭集是$X$和有限子集。每个有限子集都是闭集，因为点是闭集。
3. 它是闭集$V(xy)$的补集，因此是开集。它非空，且$\mathbb{A}^2$不可约，所以由@prop:avar-dense可知它是稠密的。
:::

::: answer chk:avar-dictionary
1. 理想$\mathfrak{m}_p$由$x - 1$和$y - 1$的类生成。在$k[X]$中有$y = x^2$，所以$y - 1 = (x - 1)(x + 1)$。因此$\mathfrak{m}_p = (x - 1)$。
2. 不。我们有$x^2 + y^2 = (x + iy)(x - iy)$，而两个因子都不在理想中，因为该理想中非零元素的次数至少为$2$。这个代数簇是两条直线$x = iy$和$x = -iy$的并集，因此是可约的。
3. 这些集合是$\{0, 1\}$、整条直线和空集。理想$(x^3 - x^2)$不是根式理想，因为它的根是$(x^2 - x)$。理想$(0)$和$(1)$是根式理想。
:::

::: answer chk:avar-components
1. 这个多项式是$x^2y^2(y - 1)$。分量是直线$x = 0$、$y = 0$和$y = 1$，理想是$(xy(y - 1))$。
2. 方程是$x(y - 1) = 0$和$y(y - 1) = 0$。对于$y = 1$，两者都成立。对于$y \neq 1$，它们给出$x = 0$和$y = 0$。因此，分量是直线$y = 1$和点$(0, 0)$。
3. 多项式$f$和$g$除常数外没有公因式，所以由@prop:avar-plane-closed知交点有限。它可以有任意有限个点，例如当$f = y$和$g = y - (x - a_1) \cdots (x - a_r)$中$a_i$互不相同时。它也可以是空集。
:::

::: answer chk:avar-maps
1. $\varphi$的坐标是$x$和$y$的拉回，所以$\varphi(t) = (t + 1, t^2)$。代入$t = x - 1$，方程是$y = (x - 1)^2$。每个满足此方程的点都在像中，因为$t = x - 1$。
2. 逆映射是$(x, y) \mapsto (x, y - x^2)$，它的坐标都是多项式。
3. 我们有$\varphi^*(y - x^2) = (a + b)^2 - (a + b)^2 = 0$。对$g \in k[x, y]$，除以$y - x^2$得到$g = h \cdot (y - x^2) + r(x)$。于是$\varphi^*g = r(a + b)$，而这仅在$r = 0$时为$0$。所以核是$(y - x^2)$，像的闭包是抛物线$V(y - x^2)$。像就是整条抛物线，因为$a + b$取遍所有值。
:::

::: answer chk:avar-products
1. 环是$k[x, y, z]/(xy)$。$V(xy)$的分量是两条坐标轴，所以乘积的分量是$\mathbb{A}^3$中的平面$x = 0$和$y = 0$。
2. 是的，补集是$(X \setminus Z) \times Y$与$X \times (Y \setminus W)$的并集，且二者在积拓扑下都是开集。
3. 理想$(x^2 - y^3)$和$(z^2 - w^3)$是素理想，所以这两个环是$k$上有限生成的代数，且都是整环。由@cor:avar-tensor-domain知它们的张量积是整环。
:::

::: answer chk:avar-principal
1. $D(x)$是满足$a \neq 0$的$(a, 0)$的集合。它的闭包是直线$y = 0$。在$k[X]_x$中，关系$xy = 0$给出$y = 0$，所以$k[X]_x \cong k[x, x^{-1}]$。
2. 如果$f$是单位，则$f(p)f^{-1}(p) = 1$，所以$f(p) \neq 0$对每个$p$成立。反之，设$D(f) = X$。那么$V(f) = \emptyset$，所以由@thm:avar-dictionary可得$\operatorname{rad}((f)) = k[X]$。于是$1 \in (f)$，而$f$是单位。
3. 对于$ad - bc = 1$，$\begin{pmatrix} a & b \\ c & d \end{pmatrix}$的逆是$\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$。因此该映射是$(a, b, c, d) \mapsto (d, -b, -c, a)$。
:::

::: answer chk:avar-computing
1. 设$s$满足$s^2 = x$。方程$t^2 - x$的根是$s$和$-s$。由乘积公式得$(s^3 - y)(-s^3 - y) = y^2 - s^6 = y^2 - x^3$。
2. 在$0$、$1$和$2$处为零的多项式能被$x(x - 1)(x - 2) = x^3 - x$整除。所以这个理想是$(x^3 - x)$。
3. 在$\mathbb{R}$上，零点集是原点，它是不可约的。在$\mathbb{C}$上，它是直线$y = ix$和$y = -ix$的并集，这两条直线就是它的分量。
:::

## 练习题

::: solution exr:avar-plane-line
一个点$(a, b, c)$属于该集合，当且仅当$a = 0$或$b = c = 0$。因此，该集合是平面$V(x)$与直线$V(y, z)$的并集。两者都同构于仿射空间，所以都不可约，并且互不包含。它们就是该集合的不可约分支。理想分别为$(x)$和$(y, z)$：两者都是素理想，由零点定理，它们分别是各自零点集的理想。唯一的公共点是原点。

理想$(xy, xz)$同时包含于这两个理想中。设$f \in (x) \cap (y, z)$，并写出$f = xg$。理想$(y, z)$是素理想且不包含$x$，所以$g \in (y, z)$。因此$f \in x(y, z) = (xy, xz)$。
:::

::: solution exr:avar-two-points
两个多项式在这两个点处都为零。反之，设$f(0, 0) = f(1, 1) = 0$。模$x - y$，我们可以把$y$换成$x$，所以$f = (x - y)g + h(x)$，其中$h(x) = f(x, x)$。于是$h(0) = h(1) = 0$。由于$0 \neq 1$在$k$中，多项式$x(x - 1)$整除$h$。所以$f \in (x - y, x^2 - x)$。

映射$k[X] \to k \times k$，$f \mapsto (f(0, 0), f(1, 1))$，是$k$-代数的单同态。它是满射，因为$x \mapsto (0, 1)$且$1 - x \mapsto (1, 0)$。所以$k[X] \cong k \times k$。
:::

::: solution exr:avar-integers-closure
集合$\mathbb{Z}$是无限的，$\mathbb{A}^1$的闭子集是有限集和该直线。所以闭包是$\mathbb{A}^1$。

设对所有$n \in \mathbb{Z}$都有$f(n, n^2) = 0$。则$f(t, t^2)$是关于$t$的多项式，有无穷多个根，所以它是$0$，且$f$在抛物线$V(y - x^2)$上恒为零。该抛物线是闭集，且包含该集合。所以它是闭包。

第三个集合的闭包是平面。设对所有$n \in \mathbb{N}$都有$f(n, 2^n) = 0$，并假设$f \neq 0$。写出$f = \sum_{i=0}^{d} f_i(x)y^i$，其中$f_d \neq 0$。当$d = 0$时，多项式$f_0$有无穷多个根，这不可能。当$d \geq 1$时，除以$2^{dn}$：
$$ f_d(n) = -\sum_{i=0}^{d-1} f_i(n)\,2^{-(d - i)n} . $$
当$n \to \infty$时，右边趋于$0$，因为$2^{-n}$趋于$0$，比$n$的每个幂增长得都快。左边作为$n$处的一个非零多项式，其绝对值对所有充分大的$n$至少为某个常数$c > 0$。这是矛盾。所以只有$f = 0$在该集合上为零。
:::

::: solution exr:avar-pullback-sum
1. $\varphi^*(x + y) = t^2 + t^3$ 和 $\varphi^*(xy - x) = t^5 - t^2$。
2. 尖点三次曲线上面的点都是$\varphi(t)$形如的点。这样的点位于该直线上，当且仅当$t^2 + t^3 = t^2(1 + t) = 0$，所以$t = 0$或$t = -1$。这两个点是$(0, 0)$和$(1, -1)$。
3. 取$g = x^2y$。则$\varphi^*g = t^4 \cdot t^3 = t^7$。
:::

::: solution exr:avar-square-irreducible
1. 若$g = h^2$，则$y^2 - g = (y - h)(y + h)$可约。反之，设$y^2 - g = uv$，其中多项式$u, v$都不是常数。把它们看成$K[x]$上关于$y$的多项式。它们的首项系数之积为$1$，所以这些首项系数都是常数，我们可以取二者都为$1$。它们关于$y$的次数之和为$2$。若其中一个是$0$，则该因子等于它的首项系数$1$，这与条件矛盾。故$u = y + b$且$v = y + d$，其中$b, d \in K[x]$。于是$b + d = 0$且$bd = -g$，所以$g = b^2$。
2. 这里$g$是$x^3 + x^2$，$x^3$和$x^3 - x^2$。它们的次数都是$3$，而平方的次数是偶数。所以它们都不是平方。
3. 我们有$y^2 - (x^2 - 1)^2 = (y - x^2 + 1)(y + x^2 - 1)$。两个因式作为关于$y$的多项式，次数都是$1$，首项系数为$1$，因此都不可约。若特征不为$2$，两个因式不相伴，两条分支是抛物线$y = x^2 - 1$和$y = 1 - x^2$。在特征为$2$时，两个因式相等，该簇是唯一的抛物线$y = x^2 + 1$，它不可约。
:::

::: solution exr:avar-graph
1. 从$X \times Y$到$Y$的映射$(p, q) \mapsto \varphi(p)$和$(p, q) \mapsto q$都是多项式映射，而$\Gamma$是它们取值相同的点的集合。由@prop:avar-agree知它是闭集。映射$X \to \Gamma$，$p \mapsto (p, \varphi(p))$，是多项式映射。它的逆是投影$(p, q) \mapsto p$，也是多项式映射。所以$X \cong \Gamma$。
2. 映射$h$存在且唯一，因为每个$a \in k$在$k$中恰有一个$p$次方根（@ex:avar-frobenius）。它的图像是满足$b^p = a$的点$(a, b)$的集合，所以是闭集$V(y^p - x)$。若$h$由多项式$u \in k[x]$给出，则对所有$a \in k$有$u(a)^p = a$。所以$u^p = x$，因为$k$是无限的。但$u^p$的次数是$p$的倍数，而$1$不是。
:::

::: solution exr:avar-pullback-onto
设$\varphi$是从$X$到$Y$的闭子簇$Z$上的同构。则$\varphi^*$是先作限制映射$k[Y] \to k[Z]$，再作同构$k[Z] \to k[X]$而成的复合映射。由@thm:avar-dictionary的第4部分，限制映射是满射，所以$\varphi^*$是满射。

反之，设$\varphi^*$是满射。令$J = \ker\varphi^*$，$Z = V(J) \subseteq Y$。由命题的第1部分，$\varphi(X) \subseteq Z$，所以$\varphi$是多项式映射$\varphi_1 : X \to Z$。理想$J$是根理想，因为$k[X]$是约化环。所以由@thm:avar-dictionary得$I_Y(Z) = J$且$k[Z] = k[Y]/J$。映射$\varphi_1^* : k[Y]/J \to k[X]$由$\varphi^*$诱导，所以既是单射又是满射。由@thm:avar-pullback，$\varphi_1$是从$X$到$Z$的同构。

对于$t \mapsto (t^2, t^3, t^4)$，拉回的像是$k[t^2, t^3, t^4] = k[t^2, t^3]$。它不包含$t$，所以该映射不是到闭子簇的同构。对于$t \mapsto (t^2, t^3, t^4 + t)$，拉回把$z - x^2$映为$t^4 + t - t^4 = t$。所以拉回是满射，该映射是到闭子簇的同构。
:::

::: solution exr:avar-hyperbola-line
1. 我们有$k[H] = k[x, x^{-1}]$。形如$cx^n$、其中$c \in k$、$c \neq 0$和$n \in \mathbb{Z}$的元素都是单位。反之，设$fg = 1$在$k[x, x^{-1}]$中。取$i, j \geq 0$，使$F = x^if$和$G = x^jg$都是多项式。则$FG = x^{i+j}$，由$k[x]$中的唯一分解得$F = cx^m$。所以$f = cx^{m-i}$。
2. 设$\varphi : \mathbb{A}^1 \to H$是多项式映射。则$\varphi^*x$是$k[t]$的单位，逆为$\varphi^*y$，所以两者都是常数。因此$\varphi$是常数。同构是双射，而$H$不止一个点，所以不存在这样的同构。
3. 由@thm:avar-pullback，我们寻找$k[x, x^{-1}]$作为$k$-代数的自同构$\alpha$。元素$\alpha(x)$是单位，所以$\alpha(x) = cx^n$。$\alpha$的像是$k[x^n, x^{-n}]$，它恰好是整个环，当且仅当$n = 1$且$n = -1$。两种情形都给出自同构。所以同构是映射$(a, a^{-1}) \mapsto (ca, c^{-1}a^{-1})$和$(a, a^{-1}) \mapsto (ca^{-1}, c^{-1}a)$，其中$c \neq 0$。
:::

::: solution exr:avar-sl2
1. 多项式$f = xw - (yz + 1)$关于$w$的次数为$1$。在分解$f = uv$中，有一个因子不含$w$，不妨设为$u$。则$u$同时整除系数$x$和$yz + 1$。$x$的因子是常数或常数乘$x$，而$x$不整除$yz + 1$。所以$u$是常数，$f$不可约。由@prop:avar-hypersurface，$\mathrm{SL}_2(k) = V(f)$是理想为$(f)$的不可约超曲面。
2. 对于$A \in \mathrm{GL}_n(k)$，令$\varphi(A)$为把矩阵$A$的第一行除以$\det A$所得的矩阵。它的行列式是$1$。矩阵$\varphi(A)$的元素是$x_{ij}$和$1/\det$的多项式，所以$\varphi : \mathrm{GL}_n(k) \to \mathrm{SL}_n(k)$是仿射代数簇的多项式映射。它是满射，因为$A \in \mathrm{SL}_n(k)$时$\varphi(A) = A$。代数簇$\mathrm{GL}_n(k)$不可约。由@sec:avar-maps，像的闭包即$\mathrm{SL}_n(k)$，是不可约的。
:::

::: solution exr:avar-diagonal
1. 设$p = (a, b)$，且$a \neq b$。假设对角线是闭集。则存在$\mathbb{A}^1$中的开集$U$和$W$，满足$p \in U \times W$，且$U \times W$不含对角线上的点。所以$U \cap W = \emptyset$。但$U$和$W$是不可约空间$\mathbb{A}^1$中的非空开子集，由@prop:avar-dense它们相交。这是矛盾。
2. $\mathbb{A}^1$的非空开集是有限集的补集。所以集合$U \times W$的补集，即$((\mathbb{A}^1 \setminus U) \times \mathbb{A}^1) \cup (\mathbb{A}^1 \times (\mathbb{A}^1 \setminus W))$，是平面或有限个竖直直线和水平直线的并。乘积拓扑中的闭集是这类集合的交。它们都是扎里斯基拓扑中的闭集，而其中的闭集递减链都会终止，所以其中有限多个的交就等于这些闭集的交。这类直线中不同的两条要么交于一点，要么不相交。所以有限个这种直线的有限并的有限交，是有限条直线和有限个点的并。反之，每条竖直或水平直线在乘积拓扑中都是闭集，每个点也是两条这样的直线的交，因而也是闭集。
3. 若$f = 0$，则$V(f)$是平面。若$f$是非零常数，则$V(f) = \emptyset$。否则，$V(f)$的不可约分支是$f$的不可约因式$f_i$所对应的集合$V(f_i)$，它们都不是点，因为点的理想$(x - a, y - b)$不能由单个元素生成。由第2部分，$V(f)$是闭集，当且仅当每个$V(f_i)$都是竖直或水平直线，即当且仅当每个$f_i$是某个$x - a$或$y - b$的常数倍。答案是$f = 0$以及乘积$f = c\prod_i(x - a_i)\prod_j(y - b_j)$（允许有重复因子，也可以没有因子）。
:::

::: solution exr:avar-product-ring
1. 设$u \neq 0$在核中，把$u = \sum_{i=1}^r f_i \otimes g_i$写成$r$尽可能小的形式。则$g_1, \dots, g_r$在$k$上线性无关：若其中之一是其余项的线性组合，代入后就得到更短的和。对每个$p \in X$，函数
$$ q \mapsto \tau(u)(p, q) = \sum_{i=1}^r f_i(p)\,g_i(q) $$
在$Y$上为$0$。所以$\sum_i f_i(p)g_i = 0$在$k[Y]$中，且对所有$i$有$f_i(p) = 0$。由于$p$是任意的，所有$f_i$都是$0$，所以$u = 0$，矛盾。
2. 设$J$是$k[x, y] = k[x_1, \dots, x_n, y_1, \dots, y_m]$中由$I(X)$和$I(Y)$生成的理想。则$J \subseteq I(X \times Y)$成立。映射$k[X] \to k[x, y]/J$和$k[Y] \to k[x, y]/J$给出一个同态$\sigma : k[X] \otimes_k k[Y] \to k[x, y]/J$。它具有满射性，因为它的像包含所有变量的类。设$\rho : k[x, y]/J \to k[X \times Y]$为商映射。则$\rho \circ \sigma = \tau$成立，因为两者在坐标函数上一致。设$\rho(v) = 0$，并记$v = \sigma(u)$。则$\tau(u) = 0$，所以$u = 0$且$v = 0$。因此$\rho$是单射，这说明$J = I(X \times Y)$。
3. 多项式$z^p - s$在$\mathbb{F}_p(s)$上不可约，依据是艾森斯坦判别法，素元取$\mathbb{F}_p[s]$中的$s$（A4，@exr:irrt-eisenstein-domain）。所以$L$是一个域，以$1, z, \dots, z^{p-1}$为$K$-基。由A6（@thm:tnsm-free），满足$0 \leq i, j < p$的元素$z^i \otimes z^j$构成$L \otimes_K L$的一组基。所以$w = z \otimes 1 - 1 \otimes z$不是$0$。但$w^p = z^p \otimes 1 - 1 \otimes z^p = s \otimes 1 - 1 \otimes s = 0$，因为$s \in K$。域$K$不是代数闭域，$L$也不是$K$上的点函数环：方程$z^p = s$在$K$中无解。所以第一部分不适用。
:::

::: solution exr:avar-connected
1. 假设$X$不连通。则$X = Y \cup Z$可表示为两个不相交的非空闭集$Y$和$Z$。理想$I_X(Y) + I_X(Z)$没有零点，所以由@thm:avar-dictionary可知它包含$1$。将$1 = a + b$写成$a \in I_X(Y)$与$b \in I_X(Z)$之和。乘积$ab$在$Y$上和在$Z$上都为零，因此$ab = 0$。故得$a = a(a + b) = a^2$。幂等元$a$在$Y$上为$0$，在$Z$上为$1$，因此它既不是$0$也不是$1$。反之，设$e$是不同于$0$和$1$的幂等元。在每个点$e(p)^2 = e(p)$处，$e(p)$要么是$0$，要么是$1$。因此$X$是两个闭集$V(e)$与$V(1 - e)$的不相交并。若其中一个为空，则$e$是常值函数$1$或$0$，这与前提矛盾。所以$X$不连通。
2. 限制映射给出同态$k[X] \to k[Y] \times k[Z]$。它是单射，因为一个函数在$Y$和$Z$上都取$0$，它就取$0$。设$a$和$b$如第一部分所设，设$(g, h) \in k[Y] \times k[Z]$是$G, H \in k[X]$的限制。则$bG + aH$在$Y$上取$G$，在$Z$上取$H$。所以这个映射是满射。若$Y$或$Z$为空，其环为$0$，结论同样成立。
3. 第二个方程给出 $x = 0$ 或 $x = 1$。对于 $x = 0$，第一个方程对所有 $y$ 成立，而对于 $x = 1$，它给出 $y = 0$。因此，$X$ 是直线 $x = 0$ 和点 $(1, 0)$ 的并集。函数 $x$ 在 $X$ 上满足 $x^2 = x$，在直线上是 $0$，在点处是 $1$。
:::

::: solution exr:avar-real-one-equation
1. 根据希尔伯特基定理（A4，@cor:noeth-polynomials），由$S$生成的理想可由有限个多项式$f_1, \dots, f_r$生成，且它与$S$有相同的零点。取$f = f_1^2 + \dots + f_r^2$。实数平方和是$0$当且仅当每个数都是$0$。
2. 存在一个次数为$d \geq 1$、在$K$中无根的多项式$g = \sum_{i=0}^{d} c_iu^i \in K[u]$。设$h(u, v) = \sum_{i=0}^{d} c_iu^iv^{d-i}$。令$h(a, b) = 0$满足$a, b \in K$。若$b \neq 0$，则$h(a, b) = b^dg(a/b) \neq 0$。因此$b = 0$，且$h(a, 0) = c_da^d = 0$得出$a = 0$。反之亦然$h(0, 0) = 0$。所以$V_K(f_1, f_2) = V_K(h(f_1, f_2))$对两个多项式$f_1, f_2$成立。由归纳法可知，$V_K(f_1, \dots, f_r)$是某个多项式的零点集，基础定理将每一个$S$化为这种情况。
3. 设$K$代数闭，$n \geq 2$，$S = \{x_1, \dots, x_n\}$，其零点集为$\{0\}$。我们证明：不存在多项式$f$使$V(f) = \{0\}$。若$f$是常数，其零点集为空集或等于$K^n$。否则，某个变量出现在$f$中，不妨设为$x_n$。写成$f = \sum_{i=0}^{d} f_ix_n^i$，其中$f_i \in K[x_1, \dots, x_{n-1}]$，$d \geq 1$，$f_d \neq 0$。由@prop:avar-dense，且因$K^{n-1}$是无限集，存在无穷多个点$a \in K^{n-1}$满足$f_d(a) \neq 0$。对每个这样的点，$f(a, x_n)$都有一个根。所以$V(f)$是无限集。
:::

::: solution exr:avar-space-curve
1. 点$(a, b, c)$在像中，当且仅当$b = a^2$且$c = a^3$。所以$X = V(y - x^2, z - x^3)$是闭集。设$f \in I(X)$。模去$y - x^2$和$z - x^3$，可以把$y$换成$x^2$，把$z$换成$x^3$。所以$f$与$h(x) = f(x, x^2, x^3)$同余。由于$f$在$X$上消失（即在该集合上为零），对一切$t \in k$都有$h(t) = 0$，所以$h = 0$。因此$f \in (y - x^2, z - x^3)$。
2. 三个多项式在$(t^3, t^4, t^5)$处为零：两边的指数分别是$8$、$9$和$10$。反之，设$(a, b, c)$为公共零点。若$a = 0$，则$b^2 = 0$和$c^2 = 0$，该点是$t = 0$的像。若$a \neq 0$，令$t = b/a$。由第二个方程得$bc = a^3$，由第一个方程得$b^2 = ac$。因此$t^3 = b \cdot b^2/a^3 = abc/a^3 = a$。于是$t^4 = ta = b$和$t^5 = tb = b^2/a = c$。
3. 给单项式$x^iy^jz^l$赋予权重$3i + 4j + 5l$。映射$\alpha : k[x, y, z] \to k[t]$由$x \mapsto t^3$$y \mapsto t^4$$z \mapsto t^5$给出，它把权重为$w$的单项式映到$t^w$。它的核是$I(Y)$。所以，多项式属于$I(Y)$，当且仅当对每个$w$，它那些权重为$w$的单项式系数之和为$0$。特别地，它的权重$w$部分仍属于$I(Y)$。不存在权重为$1$或$2$的单项式；在每个权重$0, 3, 4, 5, 6, 7$处恰好有一个单项式，它们是$1, x, y, z, x^2, xy$。在权重$8, 9, 10$处恰好有两个单项式：先是$xz, y^2$，然后$x^3, yz$，然后$x^2y, z^2$。所以$I(Y)$中没有权重小于$8$的非零元；在权重$8, 9, 10$处，它的元素分别是$g_1 = xz - y^2$、$g_2 = x^3 - yz$、$g_3 = z^2 - x^2y$的倍数。

$I(Y)$的每个元素都是若干个部分之和，这些部分都在$I(Y)$内，权重至少为$8$；每个变量的权重至少为$3$。所以$\mathfrak{m}I(Y)$的每个元素的各部分权重都至少为$11$。若$c_1g_1 + c_2g_2 + c_3g_3 \in \mathfrak{m}I(Y)$，其中$c_i \in k$，则$c_1 = c_2 = c_3 = 0$。所以$k$上的向量空间$I(Y)/\mathfrak{m}I(Y)$的维数至少为$3$。若两个元素生成$I(Y)$，它们的类在$k[x, y, z]/\mathfrak{m} = k$上张成这个空间，维数至多为$2$。所以两个元素不能生成$I(Y)$。
:::

::: solution exr:avar-commuting
$AB - BA$的元素都是多项式，所以$C_n$是仿射簇，并且包含$(0, 0)$。

1. 设$v$为一个向量，使得$v, Bv, \dots, B^{n-1}v$构成一组基。则$Av = c_0v + c_1Bv + \dots + c_{n-1}B^{n-1}v$满足$c_i \in k$。令$q(B) = \sum_i c_iB^i$，于是有$Av = q(B)v$。$A$与$q(B)$均与$B$可交换，因此对每个$i$都有$A(B^iv) = B^iAv = B^iq(B)v = q(B)(B^iv)$。矩阵$A$与$q(B)$在一组基上一致，故$A = q(B)$。
2. 考虑多项式映射
$$ \psi : \mathbb{A}^n \times \mathbb{A}^{n^2} \to C_n , \qquad (c_0, \dots, c_{n-1}, B) \mapsto \Bigl(\sum_i c_iB^i, \; B\Bigr) . $$
它的出发点是不可约簇$\mathbb{A}^{n + n^2}$。所以其像的闭包$D$是不可约的（@sec:avar-maps）。令$W$为满足$B$循环的$(A, B) \in C_n$构成的集合。由第1步，$W$在$\psi$的像中，所以$\overline{W} \subseteq D$。另一方面，令$E \subseteq \mathbb{A}^{n + n^2}$为满足$B$循环的$(c, B)$构成的集合。它是所有这样的开集的并：对每个$v$，以$v, Bv, \dots, B^{n-1}v$为列的矩阵行列式不为$0$。所以$E$是开集。它非空，因为把每个基向量$e_i$映到$e_{i+1}$、把$e_n$映到$0$的矩阵是循环的，且$v = e_1$成立。所以$E$在$\mathbb{A}^{n + n^2}$中稠密。闭集$\psi^{-1}(\overline{W})$包含$E$，所以它就是整个空间，且$D \subseteq \overline{W}$。因此$\overline{W} = D$不可约。
3. 由若尔当标准形（A4，@thm:canf-jordan）可知，存在可逆矩阵$P$，使$P^{-1}AP$的对角块为$\lambda_iI + N_i$，$i = 1, \dots, r$。这里$N_i$是大小为$n_i$的幂零若尔当块。由于$k$是无限域，可以选取互不相同的$\mu_1, \dots, \mu_r \in k$。设$R'$是对角块为$\mu_iI + N_i$的矩阵。它逐块与$P^{-1}AP$可交换，所以$R = PR'P^{-1}$与$A$可交换。只需再证$R'$是循环的：此时$R$也是循环的，只需把$v$换成$Pv$。

作为$k[z]$上的模（其中$z$作用为$\mu_iI + N_i$），大小为$n_i$的块同构于$k[z]/((z - \mu_i)^{n_i})$。多项式$(z - \mu_i)^{n_i}$两两互素。由中国剩余定理（A4，@thm:rcrt-crt），模$k^n$（其中$z$作用为$R'$）同构于$k[z]/(\prod_i(z - \mu_i)^{n_i})$。对于对应$1$的类的向量$v$，向量$v, R'v, \dots, R'^{n-1}v$对应$1, z, \dots, z^{n-1}$的类，而这些类构成一组基。

4. 设$(A, B) \in C_n$，取步骤3中的$R$，其中$v, Rv, \dots, R^{n-1}v$为一组基。对$s \in k$，置$B_s = (1 - s)B + sR$。$B$和$R$都与$A$可交换，因此$AB_s = B_sA$，且$\ell(s) = (A, B_s)$是多项式映射$\ell : \mathbb{A}^1 \to C_n$。以$v, B_sv, \dots, B_s^{n-1}v$为列的矩阵，其行列式是$s$的多项式。在$s = 1$处它不等于$0$。所以对有限集合外的所有$s$，$B_s$都是循环的，且$\ell^{-1}(\overline{W})$是无限集。它在$\mathbb{A}^1$中是闭的，所以它是$\mathbb{A}^1$。对$s = 0$有$(A, B) \in \overline{W}$。所以$C_n = \overline{W}$，且由步骤2知其不可约。
:::

::: solution exr:avar-ax
设$x = (x_1, \dots, x_n)$，设$I(X) = (g_1, \dots, g_m)$，又设$\varphi$由多项式$f_1, \dots, f_n \in k[x]$给出。假设$\varphi$是单射，且$c = (c_1, \dots, c_n) \in X$不在其像中。我们把四个事实写成恒等式。

1. 映射$\varphi$把$X$映到$X$，所以对每个$j$，$g_j(f_1, \dots, f_n)$属于$I(X)$。存在$a_{jl} \in k[x]$使
$$ g_j(f_1(x), \dots, f_n(x)) = \sum_l a_{jl}(x)\,g_l(x) . $$
2. 点$c$在$X$内，因此对所有$j$有$g_j(c) = 0$。
3. 设$y = (y_1, \dots, y_n)$为新变量。$\mathbb{A}^{2n}$中所有$g_l(x)$、$g_l(y)$和$f_i(x) - f_i(y)$的公共零点$(p, q)$，就是$X$中满足$\varphi(p) = \varphi(q)$的点对。由于$\varphi$是单射，每个$x_i - y_i$在这些点上都为零。由强零点定理，存在$N \geq 1$和多项式$b_{il}, b'_{il}, d_{ij} \in k[x, y]$，使得
$$ (x_i - y_i)^N = \sum_l b_{il}\,g_l(x) + \sum_l b'_{il}\,g_l(y) + \sum_j d_{ij}\,(f_j(x) - f_j(y)) \qquad (i = 1, \dots, n) . $$
4. 多项式$g_l(x)$和$f_j(x) - c_j$没有公共零点，因为$c$不在像集中。由零点定理可知存在$u_l, w_j \in k[x]$使得
$$ 1 = \sum_l u_l(x)\,g_l(x) + \sum_j w_j(x)\,(f_j(x) - c_j) . $$

设$R \subseteq k$是由$c_j$以及这些恒等式中所有的多项式系数、还有$f_i$和$g_l$生成的子环。这些元素只有有限个，所以$R$作为环是有限生成的。四个恒等式在$R$上的多项式环中成立。设$\mathfrak{m}$是$R$的极大理想（A4，@prop:rquo-maximal-exists）。域$F = R/\mathfrak{m}$作为环是有限生成的，所以它是有限的（A7，@prop:nlst-z-residue）。

现在把每个系数替换为它在$F$中的类。恒等式仍然成立，新多项式用横线标记。置
$$ X_F = \{ a \in F^n : \bar{g}_1(a) = \dots = \bar{g}_m(a) = 0 \} , $$
一个有限集，且$\bar\varphi(a) = (\bar{f}_1(a), \dots, \bar{f}_n(a))$。由恒等式1，$\bar\varphi$把$X_F$映到$X_F$。由恒等式3，若对$a, b \in X_F$有$\bar\varphi(a) = \bar\varphi(b)$，则对所有$i$有$(a_i - b_i)^N = 0$，所以$a = b$。因此$\bar\varphi : X_F \to X_F$是单射。由恒等式2，$c$的类$\bar{c}$属于$X_F$。由恒等式4，没有$a \in X_F$满足$\bar\varphi(a) = \bar{c}$，因为右边在$a$处会是$0$。所以$\bar\varphi$是单射但不是满射。这对有限集合是不可能的。所以$\varphi$是满射。

逆命题不成立。从$\mathbb{A}^1$到$\mathbb{A}^1$的映射$t \mapsto t^2 - t$是满射，因为$k$是代数闭域。它把$0$和$1$都映到$0$。
:::

::: solution exr:avar-node-points
1. 该程序给出：$p = 2$时有$2$个点；$p = 3, 5, 7, 11, 13, 17, 19, 23, 29, 31$时有$p - 1$个点。由@prop:avar-node-points，$\mathbb{F}_p$上的点是$t \in \mathbb{F}_p$中元素的像：对坐标为$\mathbb{F}_p$中元素、且$a \neq 0$的点，值$t = b/a$在$\mathbb{F}_p$中；原点来自$t = 1$。只有原点来自多个$t$，即来自$1$和$-1$。当$p$为奇数时，这两个值不同，所以有$p - 1$个点。当$p = 2$时，它们相等，所以有$2$个点。
2. 对于$p = 7$，$c = 1, 2, 4$时有$6$个点，$c = 3, 5, 6$时有$8$个点。对于$p = 11$，$c = 1, 3, 4, 5, 9$时有$10$个点，$c = 2, 6, 7, 8, 10$时有$12$个点。对奇数$p$的规则是：若$c$是$\mathbb{F}_p$中的平方数，有$p - 1$个点；若不是，有$p + 1$个点。

证明如下。设$(a, b)$是满足$a \neq 0$的点，且$t = b/a$。把方程除以$a^2$得$t^2 = a + c$。因此$a = t^2 - c$，$b = ta$。反过来，每个满足$t^2 \neq c$的$t \in \mathbb{F}_p$都给出这样一个点。唯一满足$a = 0$的点是原点。若$c$是非零平方数，则有两个$t$的值满足$t^2 = c$，共有$(p - 2) + 1 = p - 1$个点。若$c$不是平方数，则有$p + 1$个点。
:::

::: solution exr:avar-lean
```lean
import Mathlib

open MvPolynomial

example (k : Type*) [Field k] :
    zeroLocus k (Ideal.span {(X 0 * X 1 : MvPolynomial (Fin 2) k)}) =
      zeroLocus k (Ideal.span {(X 0 : MvPolynomial (Fin 2) k)}) ∪
      zeroLocus k (Ideal.span {(X 1 : MvPolynomial (Fin 2) k)}) := by
  ext p
  simp [zeroLocus_span, mul_eq_zero]
```

在`ext p`之后，目标是一个关于一个点的陈述。引理`zeroLocus_span`将成员关系转化为条件$p_0p_1 = 0$和$p_0 = 0$或$p_1 = 0$，而`mul_eq_zero`说明这些条件是等价的。该证明对每一个域都成立。
:::
