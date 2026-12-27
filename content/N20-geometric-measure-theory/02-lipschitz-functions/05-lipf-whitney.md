---
title: Whitney的扩展定理
---

现在，延拓函数要有连续的导数。已知闭集$F \subset \mathbb{R}^n$上的$f$，也知道在$F$的每一点处导数应该是什么。如果这些数据来自一个$C^1$类函数，它们满足什么条件？这些条件够吗？

我们把开集$\mathbb{R}^n \setminus F$切成立方体，这些立方体越靠近$F$越小。在每个立方体上，我们使用$F$中一个不远处的点的数据，然后把它们拼接起来。

## 在边界附近变小的立方体

一个闭的二进制立方体是满足$2^{-j}(m + [0, 1]^n)$的集合，且满足$j \in \mathbb{Z}$和$m \in \mathbb{Z}^n$。它的边长为$2^{-j}$，直径为$\sqrt n \, 2^{-j}$。若两个这样的立方体有一个公共的内部点，则其中一个包含另一个。对于一个立方体$Q$，令$Q^*$为具有相同中心且边长为$\frac54$倍的立方体。

::: lemma lem:lipf-whitney-cubes (用大小合适的立方体进行覆盖)
设$U \subset \mathbb{R}^n$为开集，$\varnothing \ne U \ne \mathbb{R}^n$，且$F = \mathbb{R}^n \setminus U$。设$d(Q, F)$为$Q$中一点到$F$的最小距离。设$\mathcal{W}$为满足以下条件的闭二进制立方体$Q$中的极大立方体组成的族，条件为
$$ \operatorname{diam} Q \le d(Q, F) . $$ {#eq:lipf-whitney-size}

1. $\mathcal{W}$ 中的立方体内部两两不相交，它们的并集是 $U$，并且 $d(Q, F) < 4 \operatorname{diam} Q$。
2. 如果 $\mathcal{W}$ 中的两个立方体有公共点，则它们的边长之比介于 $\frac14$ 与 $4$ 之间。
3. 对于$Q \in \mathcal{W}$和$x \in Q^*$我们有$\frac78 \operatorname{diam} Q \le d(x, F) \le \frac{41}{8} \operatorname{diam} Q$。特别地，$Q^* \subset U$。如果$p_Q$是$F$上距离$Q$最近的点，则$|x - p_Q| \le 6 \, d(x, F)$。
4. $U$ 的每个点至多落在 $3 \cdot 2^n$ 个立方体 $Q^*$ 中，其中 $Q \in \mathcal{W}$。
:::

::: proof
*第一部分.* 设 $x \in U$。包含 $x$ 的二进制立方体 $Q$ 若满足 $\operatorname{diam} Q \le \frac12 d(x, F)$，则满足 $d(Q, F) \ge d(x, F) - \operatorname{diam} Q \ge \operatorname{diam} Q$。所以 $x$ 落在某个满足 @eq:lipf-whitney-size 的立方体中。包含 $Q$ 的二进制立方体构成一条链，其中满足 @eq:lipf-whitney-size 的立方体直径至多为 $d(x, F)$。所以其中有一个是极大的。极大立方体的并集是 $U$，因为每个满足 @eq:lipf-whitney-size 的立方体都包含于 $U$。两个极大立方体互不包含，所以它们的内部不相交。

设$Q \in \mathcal{W}$，设$P$为包含$Q$的边长为两倍的二进制立方体。它不满足@eq:lipf-whitney-size，所以$d(P, F) < \operatorname{diam} P$。因此$d(Q, F) \le \operatorname{diam} P + d(P, F) < 2 \operatorname{diam} P = 4 \operatorname{diam} Q$。

*第二部分.* 对 $x \in Q$ 有
$$ \operatorname{diam} Q \le d(Q, F) \le d(x, F) \le \operatorname{diam} Q + d(Q, F) < 5 \operatorname{diam} Q . $$ {#eq:lipf-whitney-distance}
如果$x$也包含于$Q'$，则$\operatorname{diam} Q' \le d(x, F) < 5 \operatorname{diam} Q$。边长之比是$2$的幂且小于$5$，因此至多为$4$。同样的结论成立，当$Q$与$Q'$互换时也是如此。

*第三部分.* 点 $x \in Q^*$ 到某个 $y \in Q$ 的距离至多为 $\frac18 \operatorname{diam} Q$，因为在每个坐标方向上，$Q^*$ 比 $Q$ 在每端各宽出 $\frac18$ 边长。现在对 $y$ 应用 @eq:lipf-whitney-distance 可得 $d(x, F)$ 的界，其中 $1 - \frac18 = \frac78$，$5 + \frac18 = \frac{41}{8}$。最后
$$ |x - p_Q| \le \tfrac18 \operatorname{diam} Q + \operatorname{diam} Q + d(Q, F) \le \tfrac{41}{8} \operatorname{diam} Q \le \tfrac{41}{7} \, d(x, F) . $$

*第四部分.* 设 $x \in Q^*$。由第3部分，$Q$ 的直径介于 $\frac{8}{41} d(x, F)$ 和 $\frac87 d(x, F)$ 之间。这两个数之比为 $\frac{41}{7} < 8$，所以至多有三种二进制边长。对于某一边长 $s$，$x$ 的每个坐标除以 $s$ 后，都落在某个整数 $m$ 对应的区间 $[m - \frac18, \, m + \frac98]$ 内。这样每个坐标至多有 $m$ 种选择，所以至多有 $2^n$ 个立方体。
:::

$\mathcal{W}$ 中的立方体称为 $U$ 的**惠特尼立方体**。有两点很重要：一个立方体的大小与其到 $F$ 的距离可比；而且只有有界多个扩大后的立方体在同一点相交。

::: example ex:lipf-point-cubes (平面内一点的补集)
设 $F = \{0\} \subset \mathbb{R}^2$。第一象限中边长为 $1$ 的正方形是 $[m, m + 1] \times [l, l + 1]$，其中 $m, l \ge 0$ 为整数。它到 $0$ 的距离为 $\sqrt{m^2 + l^2}$，所以由 @eq:lipf-whitney-size 得 $m^2 + l^2 \ge 2$。一个正方形是极大的，当且仅当它周围边长为 $2$ 的正方形不满足这个条件。边长为 $2$ 的不满足条件的正方形，是离 $0$ 最近的三个，指标分别为 $(0, 0)$、$(1, 0)$ 和 $(0, 1)$。它们由 $12$ 个边长为 $1$ 的正方形组成，其中又有三个不满足条件。所以这个象限剩下 $9$ 个正方形，整个平面剩下 $36$ 个。

图在所有项乘以$2$时不会改变。因此，每边有$36$个边长为$2^{-j}$的正方形，共$j \in \mathbb{Z}$个。@fig:lipf-whitney-cubes展示了它们，以及围绕一个圆盘的正方形。
:::

::: figure fig:lipf-whitney-cubes {fig=n20-lipf-whitney-cubes width=0.95}
平面中的惠特尼立方体。（a）对于一点的补集：边长为 $1$、$\frac12$、$\frac14$ 等；边长为 $\frac12$ 的 $36$ 个正方形涂了阴影。图中（b）画的是去掉一个闭圆盘（灰色）的情形，直到边长为 $\frac{1}{32}$ 为止。靠近圆盘的正方形逐渐变小。
:::

由这些立方体，我们得到在 $U$ 上光滑、且总和为 $1$ 的函数。设 $\psi \ge 0$ 是 $\mathbb{R}^n$ 上的光滑函数，满足在 $[-\frac12, \frac12]^n$ 上 $\psi = 1$，在 $[-\frac58, \frac58]^n$ 之外 $\psi = 0$。对于中心为 $c$、边长为 $s$ 的 $Q \in \mathcal{W}$，设 $\psi_Q(x) = \psi \big( \frac{x - c}{s} \big)$，并令
$$ \varphi_Q = \frac{\psi_Q}{\sum_{Q' \in \mathcal{W}} \psi_{Q'}} . $$ {#eq:lipf-whitney-partition}

::: lemma lem:lipf-partition (单位分解)
函数 $\varphi_Q$ 在 $U$ 上光滑，在 $Q^*$ 之外为零，且满足 $0 \le \varphi_Q \le 1$ 和 $U$ 上的 $\sum_Q \varphi_Q = 1$。对每个多重指标 $\alpha$，存在只依赖于 $n$ 和 $\alpha$ 的常数 $C$，使得
$$ |\partial^\alpha \varphi_Q(x)| \le C \, d(x, F)^{-|\alpha|} \qquad \text{for all } x \in U \text{ and } Q \in \mathcal{W} . $$ {#eq:lipf-partition-bound}
:::

::: proof
设 $x_0 \in U$ 和 $\delta = d(x_0, F)$。若 $Q^*$ 与球 $B(x_0, \frac\delta2)$ 相交，则由上一个引理的第3部分可知，$Q$ 的边长介于两个依赖 $\delta$ 和 $n$ 的正数之间。这样的边长下，只有有限多个二进制立方体靠近 $x_0$。因此 @eq:lipf-whitney-partition 中的和在 $x_0$ 附近是有限和，并且是光滑的。它至少为 $1$，因为 $x_0$ 落在某个 $Q$ 中；它至多为一个依赖于 $n$ 的常数。

在 $Q^*$ 上，我们有 $|\partial^\alpha \psi_Q| \le C s^{-|\alpha|}$；由第3部分，有 $\frac1s \le \frac{C}{d(x, F)}$。由第4部分，该和满足同样的界，只是常数不同。商的求导法则给出 @eq:lipf-partition-bound。
:::

## 定理

对于 $a \in F$，设 $L(a)$ 为 $\mathbb{R}^n$ 中的向量，作为 $a$ 处的梯度候选。对 $x \in \mathbb{R}^n$，设 $P_a(x) = f(a) + L(a) \cdot (x - a)$。

::: theorem thm:lipf-whitney (C^1 的惠特尼定理)
设 $F \subseteq \mathbb{R}^n$ 是闭的非空集，$f \colon F \to \mathbb{R}$ 和 $L \colon F \to \mathbb{R}^n$ 连续。对紧集 $K \subseteq F$ 和 $t > 0$，令
$$ \rho_K(t) = \sup \Big\{ \frac{|f(b) - f(a) - L(a) \cdot (b - a)|}{|b - a|} : a, b \in K , \; 0 < |b - a| \le t \Big\} , $$ {#eq:lipf-whitney-condition}
若不存在这样的点对，则 $\rho_K(t) = 0$。存在函数 $g \in C^1(\mathbb{R}^n)$ 使得在 $F$ 上 $g = f$ 且 $\nabla g = L$，当且仅当对每个紧集 $K \subseteq F$，当 $t \to 0$ 时 $\rho_K(t) \to 0$。
:::

这是**惠特尼延拓定理**的一个一阶导数情形。对于映射到$\mathbb{R}^N$的情况，可对每个坐标分别应用它。

::: proof
*该条件是必要条件。* 设$g$为定理中的量，$K \subseteq F$为紧集，$H$为包含$K$的闭球。对于$a, b \in K$，有$g(b) - g(a) - \nabla g(a) \cdot (b - a) = \int_0^1 \big( \nabla g(a + t(b - a)) - \nabla g(a) \big) \cdot (b - a) \, dt$。由于$\nabla g$在$H$上一致连续，积分至多为$|b - a|$乘以一个随$|b - a|$趋于$0$的量。

*构造过程。* 若$F = \mathbb{R}^n$，则条件说明$f$可微，且其梯度$L$连续，且$g = f$。否则设$U = \mathbb{R}^n \setminus F$，其中立方体为$Q \in \mathcal{W}$，点为$p_Q \in F$，函数为$\varphi_Q$（如上所述）。设$g = f$在$F$上。
$$ g(x) = \sum_{Q \in \mathcal{W}} \varphi_Q(x) \, P_{p_Q}(x) , \qquad x \in U . $$ {#eq:lipf-whitney-extension}
于是$g$在$U$上是光滑的。我们必须研究$g$在点$a \in F$附近的性质。设$K = F \cap \overline{B}(a, 7)$。设$\omega(t)$为$\rho_K(t)$与满足$|b - c| \le t$的所有$b, c \in K$上$|L(b) - L(c)|$的上确界中的较大者。函数$\omega$是非减的，且对$t \to 0$有$\omega(t) \to 0$，因为$L$在$K$上一致连续。

*第一步：两个相邻的多项式。* 对$b, c \in K$和$x \in \mathbb{R}^n$有$P_b(x) - P_c(x) = \big( f(b) - f(c) - L(c) \cdot (b - c) \big) + \big( L(b) - L(c) \big) \cdot (x - b)$，因此
$$ |P_b(x) - P_c(x)| \le \omega(|b - c|) \, \big( |b - c| + |x - b| \big) . $$ {#eq:lipf-whitney-polynomials}

*步骤2：$g$在$a$处可微，梯度为$L(a)$。* 设$x \in U$满足$|x - a| \le 1$，且设$\varphi_Q(x) \ne 0$。则$x \in Q^*$，且$|x - p_Q| \le 6 \, d(x, F) \le 6|x - a|$。因此$|p_Q - a| \le 7|x - a| \le 7$，且$p_Q \in K$。由@eq:lipf-whitney-polynomials可知，当$b = p_Q$和$c = a$时成立。
$$ |P_{p_Q}(x) - P_a(x)| \le 13 \, \omega(7|x - a|) \, |x - a| . $$
由于$\sum_Q \varphi_Q(x) = 1$，这些不等式的平均值是
$$ |g(x) - P_a(x)| \le 13 \, \omega(7|x - a|) \, |x - a| . $$ {#eq:lipf-whitney-value}
对于$x \in F$与$|x - a| \le 1$，这也成立，由$\rho_K$的定义可知。因此$g$在$a$处可导，导数为$\nabla g(a) = L(a)$。

*第三步：$\nabla g$在$a$处连续。* 对于$x \in F$接近$a$的情况，有$|\nabla g(x) - L(a)| = |L(x) - L(a)| \le \omega(|x - a|)$。令$x \in U$满足$|x - a| \le 1$，并令$b \in F$为$x$的一个最近点。则$|x - b| = d(x, F) \le |x - a|$且$|b - a| \le 2|x - a|$，所以$b \in K$。由于$\sum_Q \nabla \varphi_Q(x) = 0$，我们可以从第二个和式中减去$P_b(x)$：
$$ \nabla g(x) = \sum_Q \varphi_Q(x) \, L(p_Q) + \sum_Q \big( P_{p_Q}(x) - P_b(x) \big) \nabla \varphi_Q(x) . $$ {#eq:lipf-whitney-gradient}
第一个和式为$|L(p_Q) - L(a)| \le \omega(7|x - a|)$。第二个和式为$|p_Q - b| \le 7 \, d(x, F)$，因此由@eq:lipf-whitney-polynomials得$|P_{p_Q}(x) - P_b(x)| \le 13 \, \omega(7|x - a|) \, d(x, F)$。由@eq:lipf-partition-bound得$|\nabla \varphi_Q(x)| \le \frac{C}{d(x, F)}$。距离的两次幂相互抵消，最多有$3 \cdot 2^n$项不为$0$。所以
$$ |\nabla g(x) - L(a)| \le C' \, \omega(7|x - a|) $$
有一个仅依赖于$n$的常数$C'$。右边在$x \to a$时趋近于$0$。

所以$\nabla g$处处存在，并在$F$及开集$U$上连续。
:::

在第3步，立方体的大小才是关键：$\varphi_Q$的导数大小为$\frac{1}{d(x, F)}$，两个多项式的差小于$d(x, F)$。

## 该条件说明了什么

::: example ex:lipf-cantor (严格递增而导数为零的函数)
设$F \subset [0, 1]$是康托尔集，即形如$\sum_j a_j 3^{-j}$、各位数字满足$a_j \in \{0, 2\}$的数构成的集合。设
$$ f \Big( \sum_{j=1}^{\infty} a_j 3^{-j} \Big) = \sum_{j=1}^{\infty} a_j 9^{-j} , \qquad L = 0 . $$
将$x \ne y$代入$F$，设$k$为它们数字首次不同的位置。则$|x - y| \ge 2 \cdot 3^{-k} - \sum_{j > k} 2 \cdot 3^{-j} = 3^{-k}$，且
$$ |f(x) - f(y)| \le \sum_{j \ge k} 2 \cdot 9^{-j} = \tfrac94 \cdot 9^{-k} \le \tfrac94 |x - y|^2 . $$ {#eq:lipf-cantor}
所以$\rho_F(t) \le \frac94 t$，惠特尼条件以导数$0$成立。存在函数$g \in C^1(\mathbb{R})$，在$F$上满足$g = f$和$g' = 0$。

但$f$在$F$的任意含两点的部分上都不是常数。若$x < y$，则$x$在索引$k$处的数字是$0$，$y$在该索引处的数字是$2$，且$f(y) - f(x) \ge 2 \cdot 9^{-k} - \sum_{j > k} 2 \cdot 9^{-j} = \tfrac74 \cdot 9^{-k} > 0$。所以$g(0) = 0$且$g(1) = \frac14$，尽管在$F$上$g' = 0$。
:::

对彼此靠近的所有点对，余项都必须很小。仅在每个固定的$a \in F$处有当$b \to a$时的$\frac{f(b) - f(a) - L(a) \cdot (b - a)}{|b - a|} \to 0$是不够的。@exr:lipf-sequence展示了沿一列点趋近时的差异。

::: check chk:lipf-whitney
1. 哪些立方体是半直线$(0, \infty) \subset \mathbb{R}$的惠特尼立方体？
2. @thm:lipf-whitney的证明在哪里用到了函数$\varphi_Q$的支撑集包含在立方体$Q^*$内这一事实？
3. 设$F$为一个有限集合。哪些数据$f$和$L$满足该条件？
:::
