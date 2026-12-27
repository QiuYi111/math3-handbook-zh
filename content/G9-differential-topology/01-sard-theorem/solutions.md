---
title: 答案与解法
---

## 自我检测

::: answer chk:msrd-opening
1. 我们有$df = 2x(y - 1) \, dx + x^2 \, dy$。$0$当且仅当$x = 0$。因此临界点构成直线$x = 0$，唯一的临界值是$0$。
2. 坎托函数是连续的，但不属于$C^1$类。在$K$的各点上，差商无界，因为在步长为$n$的区间上，它的增量为$2^{-n}$，而区间长度为$3^{-n}$。因此，$K$的各点都不是$C^1$函数的临界点。
3. 是的，常数函数是一个例子。仅在某个开集上为常数的函数是另一个例子。
:::

::: answer chk:msrd-small-sets
1. 是的。设 $x, y \in A$ 和 $x \neq y$。则 $|x^2 - y^2| = (x + y)|x - y|$。若 $1/j$ 是两个数中的较大者，则 $|x - y| \geq \frac1j - \frac{1}{j+1} \geq \frac{1}{2j^2}$。因此对于 $|x - y| < \delta$，我们有 $x + y \leq 2/j \leq 2\sqrt{2\delta}$。这至多为 $\varepsilon$，当 $\delta$ 较小时成立。
2. 对一般的集合而言，切片的测度可以为零，而集合本身的测度却不为零：选择公理能构造出这样的集合，甚至使每个切片至多只含一个点。证明用到了@lem:pou-fubini，它要求集合是紧的：一个紧切片的覆盖（由开长方体构成），也覆盖它附近的所有切片。
3. 大约是$s$个正方形，至多相差一个常数倍。若$|f(x) - f(y)| \leq \varepsilon|x - y|$，则像的长度之和至多是$s \cdot \varepsilon/s = \varepsilon$的常数倍。所以指数取$1$就够了。
:::

::: answer chk:msrd-flat
1. 函数$xy$在$A$上恒为零，且$d(xy) = y \, dx + x \, dy$仅在原点处为$0$。设$f$为任意在$A$上恒为零的$C^1$函数。该函数在原点处的两个偏导数均为$0$。因此，$A''$是原点，而$A'$是其余部分。
2. $K$中没有孤立点。所以在归纳法的两步中都有$A' = \varnothing$，而各块$K \cap B_i$是紧区间$B_i$，并带有包含关系$\psi_i$。点集$\mathbb{Z}$中的点都是孤立的，所以$A_0 = \mathbb{Z}$，也没有别的块了。
3. 在从$y$到$x$的积分路径上，该线段必须位于$B_i$内，因为$\psi_i$仅在该区域有定义。
:::

::: answer chk:msrd-theorem
1. 对于$\det$，我们有$m = 9$和$n = 1$，所以$k = 9$。对于$\mathbb{R}^9 \to \mathbb{R}^8$，两个导数就够了。
2. 在使用@lem:msrd-slices时，图像$f(S_r \cap V)$必须是可数个紧集的并。
3. 在原点$df = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$的秩为$1$。在其他临界点处，第二列是$0$而第一列不是，因此秩也为$1$。
4. 指数是$k - 1 = 1$，并且$kn - m = 4 - 3 = 1$。
:::

::: answer chk:msrd-sharp
1. 对于$C$，区间长度为$\frac14 \cdot \frac13 = \frac1{12}$，间隔为$\frac14 \cdot \frac1{12} = \frac1{48}$。对于$K$，长度分别为$\frac19$和$\frac1{27}$。
2. 我们有 $1 = 0 + 1$。对于 $\frac54$，取 $1$ 和 $\frac14$。数字 $\frac14 = 2\sum_{j \geq 1} 9^{-j}$ 在三进制中的各位数字是 $0, 2, 0, 2, \dots$，因此它属于 $K$。
3. 这时$C = K$，所有斜率都是$1$，每个间隙上导数的最大值是$2$。导数$G$在$C$的各点上不连续。所以斜率必须趋于$0$。
4. 不对。点$(x, y)$是临界点当且仅当$g'(x) = g'(y) = 0$。这包括所有位于$(0, 1)$外部的$x, y$，其中$g$为常数。
5. 代入 $P = \frac1t + \frac1{1-t} = \frac{1}{t(1-t)}$。则 $P^2 = w^2 + 4P$，所以 $P = 2 + \sqrt{w^2 + 4}$。因此 $-w' = \frac1{t^2} + \frac1{(1-t)^2} = P^2 - 2P = w^2 + 4 + 2\sqrt{w^2 + 4}$，且 $h' = -w'/\bigl(4\cosh^2(w/2)\bigr)$。使用 $2\cosh^2(w/2) = 1 + \cosh w \geq 2 + w^2/2$ 和 $\sqrt{w^2 + 4} \leq 2 + w^2/4$。它们给出 $h' \leq (8 + \frac32 w^2)/(4 + w^2) \leq 2$。对于 $t = \frac12$，我们有 $w = 0$ 和 $h' = 2$。
:::

::: answer chk:msrd-boundary
1. 设$q_1, q_2, \dots$是有理数。设$f$是光滑的，在$x = j$附近有$f(x) = q_j$，并在这两点之间用阶梯函数连接各个常数。每个有理数都是临界值。正则值稠密，且不包含有理数，因此它们不构成开集。
2. 当$c \neq \pm 1$时，$\partial f$在圆上的临界点是$(\pm 1, 0)$，对应的函数值是$\pm 1$。当$|c| < 1$时，原像是一条线段，有两个端点；当$|c| > 1$时，原像是空集。当$c = \pm 1$时，原像是圆上的一个点。一个点是不带边界的流形，但$f^{-1}(c) \cap \partial X$只是这个点。
3. $M_c = f^{-1}([0, c])$是紧集的原像（当$c < 0$时为空集）。
:::

::: answer chk:msrd-whitney
1. 若$F$是恰当的，则其像为闭集（@thm:sie-proper-embedding）。设像为闭集且$L \subseteq \mathbb{R}^N$紧致。则$L \cap F(M)$紧致，且$F$是$F(M)$上的同胚。因此$F^{-1}(L)$紧致。
2. 例如 $(x, y) \mapsto \bigl( x, y, 1/(1 - x^2 - y^2) \bigr)$，一个在单位圆上方无限上升的碗。
3. 这些函数族的支持互不相交，因此在每个点附近，总和是一个映射。对于一个函数族，相邻层的映射在重叠区域会被相加，而两个单射浸入的和未必仍是单射浸入。
4. 在构造穷竭函数时用到这一点。它之所以存在，是因为$M$可以写成可数个闭包为紧集的集合的并。使用@prop:pou-mini-sard也需要可数个坐标图。
:::

::: answer chk:msrd-computing
1. 点$\frac12$是间隙$(\frac14, \frac34)$的中点，该间隙在第$0$步。取$t = \frac12$，我们得到$g(\frac12) = \frac13(1 + \frac12) = \frac12$和$g'(\frac12) = s_0 h'(\frac12) = \frac23 \cdot 2 = \frac43$。
2. 沿从$p$到$z$的线段积分二阶导数。由于$df_p = 0$，因此得到$|df_z| \leq B|z - p| \leq Bh$。对于$q$在线段上，同样可得$|df_q| \leq B|q - p|$。再进行一次积分得到$|f(z) - f(p)| \leq \frac12 B|z - p|^2$。
3. 一个非退化临界点是孤立的，所以在环面上这样的点只有有限多个。在这样的点$p$附近，有$|df_z| \geq a|z - p|$，其中$a > 0$对所有这样的点都成立。在这些邻域之外，$|df|$具有正的最小值，因为环面是紧的。所以当$s$足够大时，所有标记点$z$都落在这些邻域内，并且每个都到某个临界点$p$的距离至多为$Bh/a$。于是$|f(z) - f(p)| \leq \frac12 B(Bh/a)^2$，而围绕$f(z)$的区间长度为$Bh^2$。两者都是$h^2$的常数倍，也就是$1/s^2$的常数倍。
:::

## 练习题

::: solution exr:msrd-cubic
我们有 $df = (3x^2 - 3) \, dx + 2y \, dy$。临界点是 $(1, 0)$ 和 $(-1, 0)$，对应的函数值分别为 $-2$ 和 $2$。因此 $f \leq c$ 在所有 $c \neq \pm 2$ 下都是带边界的流形，依据 @prop:msrd-sublevel。
:::

::: solution exr:msrd-constant
设 $\dim N \geq 1$。则 $df_p = 0$不是满射，因此$M$中的每个点都是临界点。存在一个临界值。若 $\dim N = 0$，则 $df_p$满射到空间 $\{0\}$，且没有临界点。该定理要求 $k \geq \max(m - n + 1, 1)$，而 $f$是光滑的，因此具有每一类。
:::

::: solution exr:msrd-saddle
唯一的临界点是原点，其值为$0$。所以所有$c \neq 0$都是正则值。对于$c > 0$，等值线是双曲线，一支在$x > 0$中，另一支在$x < 0$中。对于$c < 0$，两支分别在$y > 0$和$y < 0$中。值为$0$的等值线由两条直线$y = \pm x$组成，它不是流形。它在原点附近有一个连通的邻域；去掉原点后，这个邻域分成四部分，而一个区间去掉一点后分成两部分。
:::

::: solution exr:msrd-determinant
对于$\det = x_{11}x_{22} - x_{12}x_{21}$，偏导数为$x_{22}, -x_{21}, -x_{12}, x_{11}$。它们仅在矩阵$0$处为$0$。因此$0$是唯一的临界值，且$\det^{-1}(c)$对每个$c \neq 0$而言是维度为$3$的子流形。对于$c = 0$，仅有秩为$1$的矩阵构成维度为$3$的子流形。
:::

::: hint exr:msrd-line
设$R, \varepsilon > 0$，并设$E_j$是满足$x \in [-R, R]$且当$|y - x| < 1/j$时有$|f(y) - f(x)| \leq \varepsilon|y - x|$的点的集合。证明$E_j$是闭集。$E_j$的像能有多长？
:::

::: solution exr:msrd-line
取提示中的$R$、$\varepsilon$和$E_j$。函数$f$是连续的。令$x_i \in E_j$与$x_i \to x$，并令$|y - x| < 1/j$。则当$i$充分大时，有$|y - x_i| < 1/j$，而$|f(y) - f(x_i)| \leq \varepsilon|y - x_i|$的极限表明$x \in E_j$。因此$E_j$是紧集，$f(E_j)$也是紧集。

将 $[-R, R]$ 分成长度小于 $1/j$ 的区间 $I$。对于 $x, y \in E_j \cap I$，我们有 $|f(x) - f(y)| \leq \varepsilon|x - y|$。因此 $f(E_j \cap I)$ 位于一个长度为 $\varepsilon|I|$ 的区间内，且 $f(E_j)$ 的长度至多为 $2R\varepsilon$。

若$|x| \leq R$且$f'(x) = 0$，则对某个$j$有$x \in E_j$。这些集合满足$E_1 \subseteq E_2 \subseteq \cdots$。所以所求的值都落在紧集$f(E_j)$的递增并中。由勒贝格测度的可数可加性，这个并的测度至多为$2R\varepsilon$。这里$\varepsilon$是任意的，所以$[-R, R]$各点处的取值集合的测度为0。再对$R = 1, 2, \dots$取并。
:::

::: solution exr:msrd-square-curve
1. 设$|\gamma'| \leq L$，其中$L > 0$。把$[0, 1]$分成$s$等份。每一份的像落在一个边长为$2L/s$的正方形内。总面积至多为$s \cdot 4L^2/s^2 = 4L^2/s$，而它趋于$0$。
2. 若$K$中两点的距离小于$3^{-2n}$，则它们的前$2n$位三进制数字相同。于是像的两个坐标的前$n$位二进制数字分别相同，所以每个坐标的变化至多为$2^{-n}$。因此，该映射在$K$上连续。它是到$[0, 1]^2$上的满射，因为$[0, 1]$中的每个数都有二进制展开。在$K$的每个间隙$(a, b)$上，取在$a$和$b$处取给定值的线性映射。它的值落在正方形内，而正方形是凸的。该延拓在$K$的每一点处连续。在这样的点附近，$K$中各点的值都接近该点处的值。在靠近该点的一段短间隙上，取值落在两个这样的值之间的线段上。在间隙的端点处，线性映射的极限是正确的。
:::

::: solution exr:msrd-middle-parts
考虑两个步长为$n$、长度为$\ell = r^n$的区间，首点分别为$a$和$b$。两区间之和是区间$[a + b, a + b + 2\ell]$。它们各部分在步长$n + 1$下的和分别起始于$a + b$、起始于$a + b + (1 - r)\ell$（两次）、起始于$a + b + 2(1 - r)\ell$。这些部分的长度为$2r\ell$。

设$r \geq \frac13$。则$2r \geq 1 - r$，所以这三个区间覆盖$[a + b, a + b + 2\ell]$。设$c \in [0, 2]$。我们逐步找到步长为$n$的区间$I_n$和$J_n$，满足$c \in I_n + J_n$、$I_{n+1} \subseteq I_n$和$J_{n+1} \subseteq J_n$。集合$I_n$与集合$J_n$的$y$的公共点$x$落在$K_r$中。对所有$n$都有$|x + y - c| \leq 2r^n$，因此$x + y = c$。

设 $r < \frac13$。每一步中，一个求和区间被替换为三个区间。因此，$K_r + K_r$位于 $3^n$ 个长度为 $2r^n$ 的区间内。总长度 $2(3r)^n$ 趋于 $0$。
:::

::: solution exr:msrd-onto
该图像的测度为零（@sec:msrd-small-sets）。流形$N$非空，因此包含一个坐标图域，它的像在$\mathbb{R}^n$中是开集，不具有零测度。所以该图像不是$N$。该证明用可数多个坐标图覆盖$M$；这里用到$M$是二可数的性质。设$M$为集合$\mathbb{R}$，配以离散拓扑。它满足一个$0$维流形的其他条件。恒等映射$M \to \mathbb{R}$是局部常值的，因此是光滑的，并且是满射。
:::

::: solution exr:msrd-polynomial
导数的次数为$d - 1$，且不为$0$，所以它至多有$d - 1$个根。当$d$为偶数时，导数的次数为奇数，且有一个根，所以存在临界值。当$d$为奇数时，多项式$x^d + x$的导数是$dx^{d-1} + 1 > 0$，没有临界值。因此答案是偶数$d$的情形。当次数为$4$时，求导得到$12x(x - 1)(x + 2) = 12x^3 + 12x^2 - 24x$。多项式$3x^4 + 4x^3 - 12x^2$的临界值为：在$0$处取$0$，在$1$处取$-5$，在$-2$处取$-32$。
:::

::: solution exr:msrd-shifts
设$C_j \subseteq \mathbb{R}^n$为$f_j$的临界值集合。该集合测度为零，且每个满足$q \in \mathbb{Q}^n$的集合$C_j - q$的测度也为零。存在可数多个对$(j, q)$。因此，集合$C_j - q$的并集测度为零，且存在一点$a$在该并集之外。对于所有$j$和$q$，有$a + q \notin C_j$。对一个函数$f \colon M \to \mathbb{R}$，所有水平集$a + j$（满足$j \in \mathbb{Z}$）均为正则。它们将$M$分割成若干部分$a + j \leq f \leq a + j + 1$。由@prop:msrd-sublevel可知，对$f$和$-f$，每部分都是带边界的流形。
:::

::: hint exr:msrd-sum-of-m
第一部分考察所有指数$i - mn$。第二部分把步长为$n$的间隔长度与《$K_i$》中的数$2^{-mn}$比较，并从最高阶导数开始。
:::

::: solution exr:msrd-sum-of-m
1. 对$0 \leq i \leq m - 1$和$n \geq 1$，数$mn - i$恰好取遍每个值$1, 2, 3, \dots$一次。因此，$K_0 + \dots + K_{m-1}$的元素是形如$\sum_{j \geq 1} \varepsilon_j 2^{-j}$的和，其中$\varepsilon_j \in \{0, 1\}$。根据二进制展开，这些数恰好是$[0, 1]$中的数。
2. 若$\varepsilon_1, \dots, \varepsilon_n$固定，则其余各项的和介于$0$与$\kappa_n = \sum_{j > n} 2^{i - mj} = 2^{i - mn}/(2^m - 1)$之间。因此$K_i$是$[0, \kappa_0]$中的康托尔集：第$n$步包含$2^n$个长度为$\kappa_n$的区间。第$n$步的间隙位于$\varepsilon_{n+1} = 0$时的和与$\varepsilon_{n+1} = 1$时的和之间。它的长度为
$$ d_n = 2^{i - m(n+1)} - \kappa_{n+1} = 2^{i - m(n+1)} \, \frac{2^m - 2}{2^m - 1} , \qquad 0 < d_n \leq 2^{-mn} . $$
   设$b_n = 2^{-n}/((n+1)(n+2))$为康托尔集$C$第$n$步的间隙长度，设$h$为@lem:msrd-cantor-function的阶梯函数。对于$1 \leq j \leq m - 1$，令$G_j$在$C$上取值为$0$，在$[0, 1]$外取值为 0。设$(a, b)$是第$n$步的一个间隙，在其上定义
$$ G_j(x) = d_n b_n^{-j} \, h^{(j)}\Bigl( \frac{x - a}{b_n} \Bigr) . $$
   利用$c_j = \max |h^{(j)}|$我们有
$$ |G_j| \leq c_j 2^{-mn} \bigl( 2^n(n+1)(n+2) \bigr)^j \leq c_j 2^{-n} \bigl( (n+1)(n+2) \bigr)^{m-1} $$
   在这个间隙上，并且当$n \to \infty$时它趋于$0$。函数$h$的导数在这两个端点$0$和$1$处趋于$0$。因此由@lem:msrd-cantor-function的证明中的论证，$G_j$是连续的。

   设 $g_i(x) = \int_0^x G_1$。则 $g_i$属于类 $C^1$，且具有 $g_i' = G_1$。对于 $1 \leq j \leq m - 2$，有 $G_j(x) = \int_0^x G_{j+1}$。在每个间隙 $G_{j+1}$是 $G_j$的导数，其在整个间隙上的积分是 $0$，因为 $G_j$在两端趋于 $0$。由于 $C$的测度为零，只有包含 $x$的间隙产生贡献，且该贡献为 $G_j(x)$。因此 $G_j$属于类 $C^1$，其导数为 $G_{j+1}$。故 $g_i$属于类 $C^{m-1}$，其阶数为 $1, \dots, m - 1$的导数在 $C$上为 $0$。函数 $G_1 \geq 0$在步长为 $n$的间隙上的积分为 $d_n$。步长为 $n$的 $K_i$的区间总长度为 $2^n\kappa_n \to 0$。因此，如同引理的证明一样，$g_i$将 $C$中的每个点映射到 $K_i$中地址相同的点，且 $g_i(C) = K_i$。
3. 设 $f(x) = g_0(x_1) + g_1(x_2) + \dots + g_{m-1}(x_m)$。它属于$C^{m-1}$类。其所有阶数为$1$的偏导数在$C^m = C \times \dots \times C$上都是$0$，且$f(C^m) = K_0 + \dots + K_{m-1} = [0, 1]$。
:::

::: hint exr:msrd-planes
平面在点$p$处与$S$相切，且法向量为$a$，当且仅当$a$是$S$在$p$处的法线，并且$c = p \cdot a$。这样的点对一共有多少个？
:::

::: solution exr:msrd-planes
1. 设 $f_a \colon S \to \mathbb{R}$, $f_a(p) = p \cdot a$。由萨德定理，几乎每一个 $c$都是正则值。则 $f_a^{-1}(c)$要么为空集，要么是一条光滑曲线（@thm:sie-regular-level-set），且它是 $S$与平面的交线。
2. 平面$(a, c)$在$p$处与$S$相切，当且仅当$p \cdot a = c$且$a \perp T_pS$。用可数多个开集$V_i$覆盖$S$，每个开集都有光滑单位法向量场$\nu_i$。那么所讨论的点对就是这些映射的像点。
$$ V_i \to S^2 \times \mathbb{R} , \qquad p \mapsto \bigl( \pm\nu_i(p), \, \pm p \cdot \nu_i(p) \bigr) . $$
   它们是来自曲面到维数为$3$的流形的可数多个光滑映射。由@prop:pou-mini-sard可知，这些像的测度为零。
:::

::: solution exr:msrd-one-more
1. 若$M = \varnothing$，则无须证明。设$\rho$为光滑的紧致函数（@prop:pou-exhaustion）。映射$(F, \rho) \colon M \to \mathbb{R}^{N+1}$是单射，它的导数也是单射，因为$F$具有这些性质。紧集的原像是某个紧集$\rho \leq R$的子集，且为闭集，因此是紧集。适当的单射浸入是像为闭集的嵌入（@thm:sie-proper-embedding）。
2. 包含映射是一个嵌入。假设$F \colon \mathbb{R}^2 \setminus \{0\} \to \mathbb{R}^2$是一个像为闭集的嵌入。由于维数相同，$F$是局部微分同胚，且其像是开集。它也是闭集且非空，所以它是$\mathbb{R}^2$。于是$\mathbb{R}^2 \setminus \{0\}$与$\mathbb{R}^2$同胚。这是不可能的，因为二者中只有一个是单连通的。
:::

::: hint exr:msrd-dense-embeddings
先从$(f, e) \colon M \to \mathbb{R}^{N+q}$开始，其中$e \colon M \to \mathbb{R}^q$是嵌入，然后逐个去掉最后几个坐标。每一步，设$(g, s) \colon M \to \mathbb{R}^{N'} \times \mathbb{R}$是一个单射浸入，且$N' \geq 2n + 1$。对于哪些$a \in \mathbb{R}^{N'}$，$g + sa$不是单射浸入？
:::

::: solution exr:msrd-dense-embeddings
设$(g, s) \colon M \to \mathbb{R}^{N'} \times \mathbb{R}$是一个单射浸入，且$N' \geq 2n + 1$。我们证明：对几乎所有的$a \in \mathbb{R}^{N'}$，$g + sa$是单射浸入。

*单射。* 设$g(p) + s(p)a = g(q) + s(q)a$，且$p \neq q$。若$s(p) = s(q)$，则$g(p) = g(q)$，这是不可能的。所以$a = -(g(p) - g(q))/(s(p) - s(q))$。这些向量构成某个光滑映射的像，该映射定义在$M \times M$的开集$s(p) \neq s(q)$上；这一像的维数为$2n < N'$。它的测度为零。

*浸入。* 设$dg(v) + ds(v)a = 0$且$v \neq 0$。若$ds(v) = 0$，则$dg(v) = 0$，这是不可能的。于是可以缩放$v$至$ds(v) = 1$，然后$a = -dg(v)$。函数$ds$在$TM$上以$1$为正则值，因为它在过$v$的射线上的导数为$1$。因此满足$ds(v) = 1$的向量构成一个$2n - 1 < N'$维流形（$n = 0$时没有这样的向量）。在映射$v \mapsto -dg(v)$下的像测度为零。

现在从$(f, e) \colon M \to \mathbb{R}^{N+q}$开始。它是一个单射浸入，因为$e$是单射浸入（@prop:pou-compact-embedding）。我们去掉最后一个坐标$q$次。每次，新的目标空间维数至少为$N \geq 2n + 1$，因此可以取到任意小的合格$a$。这些函数在紧流形$M$上有界。所以每一步，前$N$个坐标的改变向量长度小于$\varepsilon/q$。最后我们得到单射浸入$F \colon M \to \mathbb{R}^N$，且$|F - f| < \varepsilon$。由于$M$是紧的，$F$是恰当的，因此它是嵌入（@thm:sie-proper-embedding）。
:::

::: solution exr:msrd-connected
1. 函数$f$连续，所以$f(A)$是连通的，即是一个区间、一个点或空集。由@thm:msrd-morse-sard（取$n = 1$、$k = m$），它的测度为零。所以它至多含有一个点。
2. 设$\gamma \colon [0, 1] \to U$是一条连续曲线，像为$A$，长度为$L$。存在$r > 0$，使得由到$A$距离不超过$r$的点组成的集合$B$是$U$的紧子集。在$B$上导数$df$一致连续。设$\varepsilon > 0$，并设$0 < \delta < r$满足：若$z$到$A$中某点的距离小于$\delta$，则$|df_z| \leq \varepsilon$。当$x, y \in A$满足$|x - y| < \delta$时，从$x$到$y$的线段位于该区域内，所以$|f(x) - f(y)| \leq \varepsilon|x - y|$。取$0 \leq t < t' \leq 1$和点$t = t_0 < \dots < t_l = t'$，满足$|\gamma(t_j) - \gamma(t_{j-1})| < \delta$。则
$$ |f(\gamma(t')) - f(\gamma(t))| \leq \varepsilon \sum_{j=1}^{l} |\gamma(t_j) - \gamma(t_{j-1})| \leq \varepsilon L . $$
   这里$\varepsilon$是任意的，因此$f$在$A$上为常数。
:::

::: hint exr:msrd-hoelder
重复证明@lem:msrd-flat。证明在$A$上为零的$C^{k,\beta}$类函数，在各部分上满足$|f(\psi_i(x))| \leq c|x - y|^{k+\beta}$。隐函数定理中的函数$h$属于哪一类？
:::

::: solution exr:msrd-hoelder
对$k = 0$，设$C^{0,\beta}$为在每个点附近满足指数为$\beta$的霍尔德条件的函数。在紧集$L$上，这样的函数满足$|f(x) - f(y)| \leq c|x - y|^\beta$，且常数只依赖一个常数。相近的点由有限覆盖得到；其他点由$f$在$L$上的界得到。

这个引理的一个形式。断言：对任意$m, k \geq 0$和每个$A \subseteq U \subseteq \mathbb{R}^m$，存在如@lem:msrd-flat中的片段$A_i$和嵌入$\psi_i$，具有如下性质：每个在$U$上为$C^{k,\beta}$类的$f$，若在$A$上$f = 0$，则有常数$c_i$使
$$ |f(\psi_i(x))| \leq c_i|x - y|^{k+\beta} \qquad \text{for all } x, y \in B_i \text{ with } \psi_i(y) \in A_i . $$
我们用函数类$\mathcal{F}$来证明@lem:msrd-flat。情形$m = 0$相同。对于$k = 0$，结论就是$B_i$上的霍尔德条件。在这一步中，$A''$的点不需要改动：偏导数为$C^{k-1,\beta}$类，且在$A''$上为零，因此沿$\psi_i$至多为$c|z - y|^{k-1+\beta}$。线段上的积分给出$c'|x - y|^{k+\beta}$。

对于$A'$中的点，我们需要$f \circ \varphi$属于$C^{k,\beta}$类，其中$\varphi(w) = (w, h(w))$。$C^{j,\beta}$类函数的和与积仍属于这个类；对$u \neq 0$，$1/u$也是如此。若$u$属于$C^{0,\beta}$类且$\varphi$属于$C^1$类，则$u \circ \varphi$属于$C^{0,\beta}$类。由链式法则和对$j$的归纳，若$u$与$\varphi$分别属于相应的类，则对$j \geq 1$，$u \circ \varphi$属于$C^{j,\beta}$类。对于函数$h$，我们有
$$ \partial_i h(w) = -\frac{\partial_i g(w, h(w))}{\partial_m g(w, h(w))} , \qquad 1 \leq i \leq m - 1 . $$
$g$的偏导数为$C^{k-1,\beta}$类，且$h$为$C^1$类。若$h$对某个$1 \leq j \leq k - 1$为$C^{j,\beta}$类，或$j = 0$，则右端为$C^{j,\beta}$类。因此$h$为$C^{j+1,\beta}$类。经过$k$步，$h$为$C^{k,\beta}$类。这就证明了该命题。

*取值。* 现在设$f$和$A$如练习中所述。$\partial_j f$为$C^{k-1,\beta}$类，且在$A$上为零。我们对$k - 1$应用上述结论。可数集$A_0$的像是可数的。设$A_i$为另一块，满足$\psi = \psi_i$和$B = B_i$。按@eq:msrd-rank-zero的方式积分，得到
$$ |f(\psi(x)) - f(\psi(y))| \leq c|x - y|^{k+\beta} \qquad \text{for } x, y \in B , \ \psi(x), \psi(y) \in A_i . $$
存在$\mu > 0$，使得对所有$x, y \in B$有$|\psi(x) - \psi(y)| \geq \mu|x - y|$。否则，存在$x_l \neq y_l$属于$B$，满足$|\psi(x_l) - \psi(y_l)|/|x_l - y_l| \to 0$。取子列后，有$x_l \to x$和$y_l \to y$。于是$\psi(x) = \psi(y)$，故$x = y$。但对$\psi$的延拓映射应用反函数定理可知，商在$(x, x)$附近有正下界。这是矛盾。所以
$$ |f(p) - f(q)| \leq c\mu^{-k-\beta}|p - q|^{k+\beta} \qquad \text{for all } p, q \in A_i . $$
设$\varepsilon > 0$，并设$D_j$为假设中的集合。则$f(A_i \cap D_j)$位于长度为$c\mu^{-k-\beta}(\operatorname{diam} D_j)^{k+\beta}$的区间内。若直径为$0$，则它是一个点。这些长度之和小于$c\mu^{-k-\beta}\varepsilon$。因此$f(A_i)$的测度为零，$f(A)$的测度也为零。

诺顿的论文用同样的归纳法讨论了这一情形和其他情形[@norton1986]。
:::

::: solution exr:msrd-random
程序`examples/G9/sard`对每个函数从$24 \times 24$个起始点运行牛顿法。

1. 这些函数有$10$到$34$个临界点，平均为$21.8$个。最常见的是$20$个。对每个函数，@alg:msrd-critical-values中第3步的和为$0$。
2. 最小差异约为$5.5 \cdot 10^{-5}$。因此每个函数的所有临界值都互不相同。换用其他随机数时，会得到同一类中不同的计数。
3. 极值点的个数减去鞍点的个数为$0$。因此这两个数相等，而两个相等整数之和是偶数。
:::

::: solution exr:msrd-lean
该引理要求每一点处的导数是$s$的，并要求其行列式。导数是从$\mathbb{R}$出发的线性映射$t \mapsto t \cdot 0$，其行列式为$0$。

```lean
open MeasureTheory in
example {f : ℝ → ℝ} {s : Set ℝ} (h : ∀ x ∈ s, HasDerivWithinAt f 0 s x) :
    volume (f '' s) = 0 := by
  refine addHaar_image_eq_zero_of_det_fderivWithin_eq_zero volume
    (fun x hx => (h x hx).hasFDerivWithinAt) fun x _ => ?_
  simp
```

该命题不要求导数连续，因此它也解决了@exr:msrd-line。
:::
