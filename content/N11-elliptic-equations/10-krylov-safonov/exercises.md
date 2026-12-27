---
title: 练习
---

$U$是有界且开集，若无其他说明。$A$是关于$a_0$和$a_1$对称且可测的。$C_n$是@thm:eks-abp的常数。

::: exercise exr:eks-four-dimensions {level=1}
令$n = 4$和$b = 5$在@prop:eks-nonuniqueness中。求$\gamma$及所有满足$u \in W^{2,p}(B_1)$的$p$。在$W^{2,3}(B_1)$中，$b$必须多大才能有第二个解？
:::

::: exercise exr:eks-cosine {level=1}
设$u = \cos x$在$(-3, 3)$上。证明上接触集为$[-y_*, y_*]$，并求出从图形端点出发的切线的$y_*$，保留两位小数。将接触点处的斜率与@eq:eks-slopes比较。
:::

::: exercise exr:eks-means {level=1}
设$M$为一个对称$n \times n$矩阵，满足$M \ge 0$。

1. 展示 $n (\det M)^{1/n} \le \operatorname{tr} M$。两边相等的情况是何时？
2. 设 $M > 0$。求一个对称矩阵 $A > 0$，满足 $\det A = 1$ 和 $\operatorname{tr}(AM) = n (\det M)^{1/n}$。这说明了什么关于 @eq:eks-det-trace？
:::

::: exercise exr:eks-classify {level=1}
在 $\mathbb{R}^2$ 中定义的 $u$ 的哪些方程是完全非线性椭圆方程？对于其中哪些方程成立 @eq:eks-f-elliptic，或者在 @ex:eks-operators 中被其差分不等式所替代？

1. $\Delta u = |\nabla u|^2$.
2. $\max (\Delta u, \ 2 \, \partial_{11} u + \partial_{22} u) = 0$.
3. $\partial_{11} u \, \partial_{22} u - (\partial_{12} u)^2 = 1$.
4. $(1 + (\partial_2 u)^2) \, \partial_{11} u - 2 \, \partial_1 u \, \partial_2 u \, \partial_{12} u + (1 + (\partial_1 u)^2) \, \partial_{22} u = 0$.
:::

::: exercise exr:eks-nonuniqueness {level=2}
证明 @prop:eks-nonuniqueness。

1. 证明$0 < \gamma < 1$与$b > n - 2$相同，并求$A(x)$的特征值。
2. 推导命题下方公式$|x|^\gamma$中的二阶导数的两个公式。
3. 证明 $|x|^\gamma \in W^{2,p}(B_1)$ 当且仅当 $(2 - \gamma) \, p < n$。
:::

::: exercise exr:eks-one-dimension {level=2}
设$U = (0, d)$，设$a \ge a_0 > 0$可测，且设$u \in C([0, d])$在紧子区间上具有导数$u'$，该导数几乎处处满足$-a u'' \le f$。设$m = \max(u(0), u(d), 0)$。

1. 无需接触集证明
$$ \max u \le m + \frac{d}{4 a_0} \int_{\{ u > m \}} f_+ \, dx . $$
2. 证明$\frac{d}{4 a_0}$不能被更小的数替代。
3. @thm:eks-abp给出的是哪个常数？
:::

::: exercise exr:eks-small-volume {level=2}
证明 @prop:eks-small-volume。写出 $c = c_+ - c_-$，并将含有 $c_-$ 的项移到右边。
:::

::: exercise exr:eks-approximation {level=2}
设$n \ge 2$和$b > n - 2$，设$A$为矩阵@eq:eks-radial-matrix。设$\psi \in C^\infty(\mathbb{R})$与$0 \le \psi \le 1$，$\psi(s) = 0$对应$s \le \frac12$，$\psi(s) = 1$对应$s \ge 1$，并设$A_k(x) = I + b \, \psi(k |x|) \, \frac{x \otimes x}{|x|^2}$。

1. 求一个函数 $v = \kappa (1 - |x|^2)$，使其在 $-A : D^2 v = 1$ 中满足 $B_1 \setminus \{ 0 \}$。
2. 设$u_k$为$-A_k : D^2 u_k = 1$在$B_1$中关于$u_k = 0$在$\partial B_1$的解。证明$u_k \to v$在$\bar B_1$上一致成立，并求出其收敛速率。
3. 当$p$较小时，具有$t \in \mathbb{R}$的函数$v + t (|x|^\gamma - 1)$也是$A$的强解。逼近会选择其中哪一个，原因是什么？
:::

::: exercise exr:eks-line {level=2}
取@lem:eks-covering在维度$1$中，以$[0, 1]$代替$Q_1$，并令$\delta = \frac12$。

1. 设 $E = [0, \frac14] \cup [\frac12, \frac58]$。求最大的二进制区间 $Q$，满足 $|E \cap Q| > \frac12 |Q|$，及其前驱区间，以及允许的最小集合 $G$。验证该引理。
2. 证明在没有假设$|E| \le \delta$的情况下，该引理是错误的。
:::

::: exercise exr:eks-liouville {level=2}
设$u \in W^{2,n}_{\mathrm{loc}}(\mathbb{R}^n)$在$\mathbb{R}^n$中几乎处处满足$A : D^2 u = 0$。设$\gamma$为@thm:eks-holder的指数。

1. 证明：若$|u(x)| \le K (1 + |x|)^\beta$对一个$\beta$成立且满足$0 \le \beta < \gamma$，则$u$为常数。
2. 证明：若$u$有下界，则$u$为常数。
:::

::: exercise exr:eks-flat-boundary {level=2}
设 $B_r^+ = \{ x \in B_r : x_n > 0 \}$，且设 $u \in W^{2,n}(B_2^+)$在 $B_2^+$ 和 $u = 0$ 中几乎处处满足 $-A : D^2 u = f$ 且对 $x_n = 0$ 成立。设 $Sx = (x_1, \dots, x_{n-1}, -x_n)$，且对 $x_n \ge 0$ 有 $\tilde u = u$，对 $x_n < 0$ 有 $\tilde u(x) = -u(Sx)$。

1. 证明 $\tilde u \in W^{2,n}(B_2)$。
2. 求$\tilde u$在$B_2$中的表达式，并证明其矩阵满足$a_0$和$a_1$的界限。
3. 由此推出：在 $B_1^+$ 中，在平边处，@eq:eks-holder 成立。
4. 对于光滑的$A$，新的矩阵是连续的吗？这在第六章曾引起麻烦，为什么现在却没有这个问题？
:::

::: exercise exr:eks-drift {level=3}
证明 @prop:eks-abp-drift。首先设 $u$在 $U$中属于类 $C^2$，且设 $M = \max_{\bar U} u - m > 0$与 $\mu > 0$满足 $\mu \ge \lVert f_+ \rVert_{L^n(U)}$。

1. 在与 $u > m$ 的接触点处证明。
$$ (-A : D^2 u)^n \le 2^{n-1} \Big( \frac{f_+^n}{\mu^n} + |b|^n \Big) \big( |\nabla u|^n + \mu^n \big) . $$
2. 使用@eq:eks-area与$g(p) = (|p|^n + \mu^n)^{-1}$，计算$g$在$B_{M/d}$上的积分。得出结论
$$ M \le d \mu \, \big( e^{K / \omega_n} - 1 \big)^{1/n} , \qquad K = \frac{2^{n-1} \big( 1 + \lVert b \rVert_{L^n(U)}^n \big)}{(n a_0)^n} . $$
3. 延伸到$u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$。在哪里需要$b$有界？
:::

::: exercise exr:eks-c1-proof {level=3}
证明 @prop:eks-c1-estimate。设 $\gamma$为 @thm:eks-holder的指数，设 $[v]_s$为 $\frac{|v(x) - v(y)|}{|x - y|^\gamma}$在所有 $x \ne y$∈$B_s$上的上确界，且设 $S = \sup_{B_1} |u|$。设 $\frac12 \le s < t \le \frac34$和 $t' = \frac{s + t}{2}$。

1. 用@thm:eks-holder来表示$w_h(x) = \frac1h (u(x + he) - u(x))$，在小球中使用$|e| = 1$，并让$h \to 0$。展示$[\nabla u]_s \le C (t - s)^{-\gamma} \sup_{B_{t'}} |\nabla u|$。
2. 证明$y \in B_{t'}$和$0 < \rho \le \frac{t - s}{4}$可得$|\nabla u(y)| \le \rho^\gamma [\nabla u]_t + \frac2\rho S$。
3. 取 $\rho = \eta (t - s)$，其中通用常数 $\eta$ 取小，并使用 @lem:esc-absorb。
4. 给出 $\sup_{B_{1/2}} |\nabla u|$ 的上界。
:::

::: exercise exr:eks-plane {level=3}
设$U \subset \mathbb{R}^2$有界、开且凸。设$|A|^2 = \sum a_{ij}^2$和$\theta = \frac{\operatorname{tr} A}{|A|^2}$。未命名的范数是$L^2(U)$的范数。

1. 证明：对 $w \in H^2(U)$，$|\Delta w - \theta A : D^2 w| \le q \, |D^2 w|$ 几乎处处成立，其中 $q = \frac{a_1 - a_0}{\sqrt{a_0^2 + a_1^2}} < 1$。
2. 用@thm:edq-convex证明$\lVert D^2 w \rVert \le \frac{1}{1 - q} \lVert \theta A : D^2 w \rVert$对$w \in H^2(U) \cap H_0^1(U)$成立。
3. 证明：对每个 $f \in L^2(U)$，恰有一个 $u \in H^2(U) \cap H_0^1(U)$ 使得 $-A : D^2 u = f$ 几乎处处成立。对给定的 $w$，先解出 $-\Delta u = \theta f + \theta A : D^2 w - \Delta w$。
4. 在维数 $n$ 中，只要 $\sup \big( n - \frac{(\operatorname{tr} A)^2}{|A|^2} \big) < 1$，同样的论证就成立。这是 Cordes@cordes1956 的条件。对于哪些 $b > 0$，矩阵 @eq:eks-radial-matrix 在 $n = 3$ 时满足这一条件？与满足 $|x|^\gamma \in W^{2,2}(B_1)$ 的 $b$ 比较。
:::

::: exercise exr:eks-hitting {level=4 source=krylovsafonov1979}
设 $B = B_{2 \sqrt n}$，设 $F \subset Q_1$ 为紧集，且 $|F| > 0$ 成立，设 $w \in W^{2,n}_{\mathrm{loc}}(B \setminus F) \cap C(\bar B)$ 满足 $0 \le w \le 1$，在 $F$ 上 $w = 1$ 成立，在 $\partial B$ 上 $w = 0$ 成立，并且 $A : D^2 w = 0$ 在 $B \setminus F$ 中几乎处处成立。用随机路径的说法，$w(x)$ 是：从 $x$ 出发的路径在离开 $B$ 之前先击中 $F$ 的概率。设 $M$ 和 $\mu$ 为 @lem:eks-measure 中的常数。

1. 设 $|F| > 1 - \mu$。在 $Q_3$ 上证明 $w \ge \frac1M$。
2. 令$0 < \eta \le 1$。假设$w$在球$B_{2n}$中按同样方式定义，而不是$B$。证明：若$|F| \ge \eta$，则$w \ge c$在$Q_3$上成立，其中$c > 0$只依赖于$n$、$a_0$、$a_1$和$\eta$。对函数$\lambda w$（取$\lambda = (\min_{Q_3} w)^{-1}$）、对高度$M^k < \lambda$，照@eq:eks-induction的证明来做。
3. 设 $u \in W^{2,n}_{\mathrm{loc}}(\mathbb{R}^n)$，满足 $A : D^2 u = 0$ 和 $0 \le u \le 1$ 在 $Q_{4 \sqrt n}$ 中成立。利用 @thm:eks-weak-harnack 证明 $u$ 在 $Q_3$ 上的振幅至多为 $1 - c$，其中 $c > 0$ 是一个通用常数。因此，正如文章标题所说，只要对正测度集合有界，就足以得到 Hölder 连续性。
:::

::: exercise exr:eks-two-limits {level=4 source=nadirashvili1997}
设 $\partial U$ 属于 $C^\infty$ 类，设 $f$ 有界，并设 $g \in C^2(\bar U)$。设 $A_1, A_2, \dots$ 在 $\bar U$ 上连续，满足界限 $a_0$ 和 $a_1$，并且在 $A_k \to A$ 几乎处处成立。设 $u_k$ 为 $-A_k : D^2 u_k = f$ 在 $U$ 中的解，且在 $\partial U$ 上满足 $u_k = g$。

1. 证明子列在$U$的紧子集上一致收敛。
2. 假设存在 $u \in W^{2,n}(U)$，使得 $-A : D^2 u = f$ 几乎处处成立，且在 $\partial U$ 上 $u = g$ 成立。证明：对整个序列以及对 $A_k$ 的每种选择，$u_k \to u$ 在 $\bar U$ 上一致成立。
3. 纳季拉什维利发现，对于$n \ge 3$，存在一个矩阵$A$以及两个此类序列，且这两个序列的极限不同。由第2部分可以推出关于这个$A$的什么结论？为什么在平面上关于凸区域$U$不存在这样的例子？
:::

::: exercise exr:eks-compute {level=2 compute=true}
在单位正方形上取 $N = 64$ 的网格。在每个内点，设 $A$ 的特征值为 $1$ 和 $5$，并取一个随机角度的轴，各点彼此独立。解 $L_h u = 0$，其中 @alg:eks-scheme 满足：在满足 $x_1 > \frac12$ 的边界点处 $u = 1$，在其余点处 $u = 0$。计算 $u$ 在以正方形中心为圆心、半径分别为 $2h$、$4h$、$8h$ 和 $16h$ 的圆盘内的振幅。你能读出哪个 Hölder 指数？与 @thm:eks-holder 比较。
:::

::: exercise exr:eks-lean-means {level=1 lean=true}
在 Lean 中陈述并证明：若实数 $a$、$b$ 和 $c$ 对所有 $x$ 和 $y$ 满足 $a x^2 + 2bxy + cy^2 \ge 0$，则 $ac - b^2 \ge 0$ 和 $2 \sqrt{ac - b^2} \le a + c$ 成立。这是 $n = 2$ 和 $A = I$ 情形下的 @eq:eks-det-trace。
:::

## 谈谈它

- 用一张纸和一个碗向朋友解释，为什么一个高顶必须被许多平面接触。
- 为什么在 $\operatorname{div}(A \nabla u)$ 中可以移导数，但在 $A : D^2 u$ 中不行？本章中用什么代替检验函数？
- 证明给出了$\varepsilon = 3.6 \cdot 10^{-12}$。这是否是一个有用的定理？请列举本章中两个仅需$\varepsilon > 0$的结果。
- 项目：从章节开头开始，用一个骰子在由$9 \times 9$个方格组成的板上玩这个游戏。每个方格上，一个人说“行”或“列”。若说“行”，当骰子显示$1$到$5$时，棋子沿其所在行移动，若显示$6$则沿其所在列移动。若说“列”，则方向相反。一枚硬币决定是行还是列。这个人最多能改变通过东侧离开的概率吗？
