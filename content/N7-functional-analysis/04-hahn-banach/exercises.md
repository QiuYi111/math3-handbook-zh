---
title: 练习
---

::: exercise exr:hahn-extensions-r3 {level=1}
在$\mathbb{R}^3$中，设$M$为过$(1, 1, 0)$的直线，且设$f(t, t, 0) = t$。求$\lVert f \rVert$，并求出$f$到$\mathbb{R}^3$的所有具有相同范数的延伸，首先针对$\lVert \cdot \rVert_1$，然后针对$\lVert \cdot \rVert_2$。对于$\lVert \cdot \rVert_1$，求@prop:hahn-one-step在$x_0 = (0, 0, 1)$下的区间，并进行比较。
:::

::: exercise exr:hahn-gauge-square {level=1}
证明平方$[-1, 1]^2$的闵可夫斯基函数是$\lVert \cdot \rVert_\infty$。然后求长方体$[-1, 2] \times [-3, 1]$的闵可夫斯基函数，并计算其在$(4, 0)$、$(-1, -1)$和$(1, 2)$处的值。它是否是一个半范数？
:::

::: exercise exr:hahn-banach-limit-alternating {level=1}
设$L$为一个Banach极限。证明$L(x) = \frac12$对$x = (1, 0, 1, 0, \ldots)$成立，且$L(y) = 0$对$y_k = (-1)^k$成立。仅使用@def:hahn-banach-limit的三个性质。
:::

::: exercise exr:hahn-sublinear-check {level=1}
下列哪些映射在$\ell^\infty$上是次线性的？为每个映射给出证明或反例。

1. $p(x) = \sup_k x_k$.
2. $p(x) = \inf_k x_k$.
3. $p(x) = \limsup_k |x_k| + x_1$.
4. $p(x) = |x_1| - |x_2|$.
5. $p(x) = \sum_k 2^{-k} |x_k|$.
:::

::: exercise exr:hahn-complex-real {level=2}
1. 将$\mathbb{C}$视为复向量空间，令$f(z) = (2 + i) z$。将$u = \operatorname{Re} f$表示为关于$(x, y)$的实函数，其中$z = x + i y$，并验证$f(z) = u(z) - i u(i z)$。
2. 设$X$为复赋范空间，$f$是$X$上的有界复线性泛函。证明$\lVert f \rVert = \lVert \operatorname{Re} f \rVert$。验证第一部分，其中范数为$|z|$。
3. 陈述并证明复赋范空间中的@thm:hahn-norming。
:::

::: exercise exr:hahn-dual-separable-apps {level=2}
1. 证明$(\ell^\infty)^*$不可分。
2. 对于$t \in [0, 1]$，令$\delta_t(u) = u(t)$在$C[0, 1]$上。证明当$s \ne t$时，有$\lVert \delta_s - \delta_t \rVert = 2$，并由此推得$C[0, 1]^*$不可分离，而$C[0, 1]$是可分离的。
3. 证明$\ell^1$到其二重共轭空间中的典范嵌入不是满射。
:::

::: exercise exr:hahn-distance-plane {level=2}
1. 设$X$为赋范空间，$f \in X^*$满足$f \ne 0$。证明对每个$x_0 \in X$都有$\operatorname{dist}(x_0, \ker f) = |f(x_0)|/\lVert f \rVert$。利用@prop:hahn-distance以及$\ker f$的零化子。
2. 在$\mathbb{R}^2$中设$f(x, y) = x + 2 y$和$x_0 = (3, 1)$。求点$x_0$到直线$x + 2 y = 0$的距离，对于$\lVert \cdot \rVert_1$、$\lVert \cdot \rVert_2$和$\lVert \cdot \rVert_\infty$。
3. 对于每种范数，找出直线上的最近点。
:::

::: exercise exr:hahn-banach-limit-periodic {level=2}
1. 设$x = (0, 1, 2, 0, 1, 2, \ldots)$。证明对每个巴拿赫极限$L$，都有$L(x) = 1$。
2. 设$x$以$n$为周期，因此对所有$k$有$x_{k+n} = x_k$。证明每一个巴拿赫极限都给出平均值$(x_1 + \dots + x_n)/n$。
3. 设$L$为一个Banach极限。证明对某个$x, y \in \ell^\infty$，$L(x y) = L(x) L(y)$不成立，因此$L$不具备乘法性。
:::

::: exercise exr:hahn-unique-strictly-convex {level=2}
1. 设$X$为赋范空间，其对偶空间$X^*$是严格凸的（@def:bsp-uniformly-convex）。证明：从$X$的任一子空间到实数域的有界线性泛函，恰有一个同范数延拓到$X$上。
2. 由此推出：对$1 < p < \infty$，$\ell^p$中的延拓是唯一的。利用@prop:bsp-clarkson。
3. 在$\ell^1$中，设$M$为经过$e_1$和$f(t e_1) = t$的直线。求所有具有相同范数的$f$的扩展。
:::

::: exercise exr:hahn-projection-norm {level=2}
1. 设$x_0 \ne 0$为赋范空间$X$中的元素。证明存在$P$将$X$投影到直线$\mathbb{R} x_0$上，且满足$\lVert P \rVert = 1$。
2. 在$C[0, 1]$中取最大范数，设$x_0(t) = t$。求一个范数为$1$的到$\mathbb{R} x_0$上的投影。
3. 证明$P u = 2 \big( \int_0^1 u \big) x_0$也是投射到$\mathbb{R} x_0$上的投影，并求其范数。
:::

::: exercise exr:hahn-compute {level=2 compute=true}
使用@alg:hahn-gauge、@alg:hahn-one-step和@alg:hahn-separate给出的工具集。

1. 计算由顶点$(2, 0)$、$(1, 2)$、$(-1, 1)$、$(-1, -1)$和$(1, -2)$围成的五边形的规范。求它在点$(3, 3)$、$(-2, 0)$、$(1, 1)$和$(0, -3)$处的值。手算验证其中一个值。
2. 设$\mathbb{R}^3$赋以范数$\lVert \cdot \rVert_\infty$，设$f(t, t, 0) = t$定义在过$(1, 1, 0)$的直线上。分别计算对$x_0 = (0, 0, 1)$和对$x_0 = (1, 0, 0)$的一步区间，并求出$f$的所有同范数延拓。
3. 设$P = \{ (0, 0), (3, 0), (0, 3), (2, 2) \}$和$Q = \{ (4, 3), (5, 1), (6, 4), (3, 5) \}$。找出一条严格分离两个凸包的直线，并求出两个凸包之间的距离。然后将点$(2, 1)$添加到$Q$中，并解释程序的答案。
:::

::: exercise exr:hahn-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，设 `E`为一个实赋范空间。证明每个 `x : E`满足 `x ≠ 0`的函数都存在一个函数 `g : StrongDual ℝ E`，满足 `‖g‖ = 1`和 `g x = ‖x‖`，如 @thm:hahn-norming所示。然后证明两个不同的点 `x ≠ y`存在一个函数 `g`，满足 `g x ≠ g y`，如 @cor:hahn-separates-points所示。
:::

::: exercise exr:hahn-minimal-sublinear {level=3}
本题给出@thm:hahn-dominated的第二种证明：对次线性泛函应用 Zorn 引理。设$p$、$M$和$f$如定理中所述。

1. 设$p'(x) = \inf_{m \in M} \big( p(x - m) + f(m) \big)$。证明$p'$是实值次线性泛函，满足$p' \le p$，并且在$M$上满足$p' = f$。证明每个线性泛函$F \le p'$都延拓$f$。
2. 证明：满足$q \le p'$的次线性泛函$q$，按逐点的$q_1 \le q_2$排序，有极小元。链的逐点下确界是一个下界。
3. 设$q$为极小元，设$x_0 \in X$，且设$q_1(y) = \inf_{t \ge 0} \big( q(y + t x_0) - t q(x_0) \big)$。证明$q_1$是次线性的，且$q_1 \le q$。由此推出$q(x_0) + q(-x_0) = 0$。
4. 证明$q$是线性的，并完成证明。
:::

::: exercise exr:hahn-hilbert-strict {level=3}
设$H$为希尔伯特空间，设$A$为非空闭凸子集，设$B$为非空紧凸子集且满足$A \cap B = \emptyset$。

1. 证明$K = B - A$是闭集且是凸集，并证明$0 \notin K$。
2. 设$z$是$K$中离$0$最近的点（@thm:bsp-nearest-point）。证明对每个$k \in K$都有$\langle z, k \rangle \ge \lVert z \rVert^2$。
3. 不使用 Hahn-Banach 定理，推出@thm:hahn-separation-strict在$H$中成立，其中$f = \langle z, \cdot \rangle$；并证明$\inf_B f - \sup_A f = \lVert z \rVert^2$。
:::

::: exercise exr:hahn-ellinfty-annihilator {level=3}
本题给出@cor:hahn-ellinfty-dual的另一种证明，并描述了$\ell^\infty$的整个对偶。

1. 证明存在$g \in (\ell^\infty)^*$，它在$c_0$上等于$g = 0$，满足$g(\mathbf{1}) = 1$和$\lVert g \rVert = 1$。
2. 证明$g$不能写成$\varphi_b$的形式，其中$b \in \ell^1$。
3. 设$f \in (\ell^\infty)^*$，并令$b_k = f(e_k)$。证明$b \in \ell^1$，且$\lVert b \rVert_1 \le \lVert f \rVert$；并证明$f - \varphi_b \in c_0^0$。因此每个$f$都可以唯一地写成$\varphi_b + h$的形式，其中$b \in \ell^1$，$h \in c_0^0$。
:::

::: exercise exr:hahn-separable-dominated {level=3}
设$X$为可分的赋范空间，设$p$为$X$上的次线性泛函，且对所有$x$及某个常数$C$，有$p(x) \le C \lVert x \rVert$。

1. 证明$|p(x) - p(y)| \le C \lVert x - y \rVert$。
2. 设$M$是子空间，$f$是$M$上的线性泛函，且$f \le p$。证明$f$在不用 Zorn 引理的情况下，有到$X$的线性延拓$F \le p$。
3. 在$c_0$上设$p(x) = \sup_k x_k$。求所有满足$F \le p$的$F \in c_0^*$。
:::

::: exercise exr:hahn-moments-1927 {level=4 source=hahn1927}
Hahn 在 1927 年的论文中提出：关于泛函的线性方程组，何时有解且解的范数有给定上界 [@hahn1927]？设$X$为赋范空间，$x_1, \dots, x_n \in X$给定，$c_1, \dots, c_n$为实数，且设$K \ge 0$。

1. 假设某个$f \in X^*$对每个$i$和$\lVert f \rVert \le K$都有$f(x_i) = c_i$。证明对所有实数$a_1, \dots, a_n$都有$\big| \sum_i a_i c_i \big| \le K \big\lVert \sum_i a_i x_i \big\rVert$。
2. 证明逆命题。
3. 在$C[0, 1]$中，取最大范数。找出所有$c$，使得存在$f$满足$\lVert f \rVert \le 1$、且$f(1) = 1$的，恰好是$f(t) = c$。
4. 证明没有$f \in C[0, 1]^*$带有$\lVert f \rVert \le 1$会具有$f(1) = 1$、$f(t) = \frac12$和$f(t^2) = 0$。
:::

::: exercise exr:hahn-invariant-mean-1923 {level=4 source=banach1923}
兰兰在实线上构造了一个对所有有界子集有限可加的测度，该测度在平移下不变，并且给每个区间赋予其长度@banach1923。本题通过Hahn-Banach定理在圆上构造这样的测度，这是一种更晚出现且更简洁的方法。设$X$为所有有界函数$f \colon \mathbb{R} \to \mathbb{R}$组成的空间，其中$f(x + 1) = f(x)$成立，配备上确界范数。对于实数$a$，定义$(\tau_a f)(x) = f(x + a)$。对于$f \in X$，定义
$$ p(f) = \inf \sup_x \frac1n \sum_{i=1}^n f(x + a_i) , $$
其中下确界取遍所有$n \ge 1$和所有实数$a_1, \dots, a_n$。

1. 证明$p$是次线性的，并证明$p(f) \le \sup f$。对于次可加性，使用$n m$的$a_i + b_j$个数。
2. 证明每个 $f \in X$ 对应的 $p(f - \tau_a f) \le 0$ 和每个 $a$。使用 $a_i = i a$。
3. 推导出在$X$上存在一个线性$L$，满足$\inf f \le L(f) \le \sup f$和$L(\tau_a f) = L(f)$，对所有$f$和$a$成立。
4. 对每个集合$A \subseteq [0, 1)$，定义$\mu(A) = L(1_A)$，其中$1_A$以周期$1$扩展。证明$\mu$是有限可加的，对圆的旋转不变，且对整数$0 \le r \le n$有$\mu([0, r/n)) = r/n$。
:::
