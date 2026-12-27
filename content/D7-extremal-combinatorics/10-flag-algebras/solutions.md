---
title: 答案与解法
---

## 自我检测

::: answer chk:flga-opening
1. 共有20组三个顶点。其中两组是边，没有边，其余18组都有两条边。因此$d_0 = \frac1{10}$、$d_2 = \frac9{10}$和$d_1 = d_3 = 0$。该公式给出$\frac13 \cdot \frac{18}{10} = \frac35$，这就是$9/15$。
2. 由@eq:flga-edge-density得$\rho = \frac23$。式@eq:flga-first-square的左边是$\frac13$，右边趋近于$\frac49$。当$n \ge 5$时，它已经大于$\frac13$。
3. 对于正则图，因为所有$x_v$都必须相等。
:::

::: answer chk:flga-flags
1. 四个。第三个顶点不与任何根相邻，只与根1相邻，只与根2相邻，或者与两个根都相邻。
2. 它说的是$1 = \sum_M p(M; G)$：同一大小的标志的密度之和为1。
3. 我们需要两个不相交的集合，每个集合中有一个非根顶点，而$G$只有一个非根顶点。
:::

::: answer chk:flga-algebra
1. $e = \frac12 \alpha_1 + \alpha_3 + \frac12 \alpha_4 + \alpha_5$，因为$M$的系数是$p(e; M)$。
2. $\varphi(\bar e) = 1 - \frac13 = \frac23$，以及$\varphi(\alpha_3 + \alpha_5) = \varphi(e^2) = \frac19$。
3. $[2]$的三个元素$x_1, x_2, x_3$以概率$\frac14$相等，此时没有边。如果不相等，则有两个元素相等，第三个不同，这形成一个有两条边的路径。因此，对应$0, 1, 2, 3$条边的值是$\frac14, 0, \frac34, 0$。
:::

::: answer chk:flga-averaging
1. 这个图是一条路径，根1在中间。根1必须在中间，根2可以在任一端点。它们是6个单射映射中的2个，所以$q_\sigma(F) = \frac13$。
2. $[\![ 1_\sigma ]\!] = 1$和$[\![ e ]\!] = \rho$。现在使用@eq:flga-one-square，并结合@eq:flga-cauchy-schwarz与$f = 1_\sigma - 2e$及$g = 1_\sigma$。
3. 只有$K_t \cup K_t$：三个随机顶点落在同一个团中的概率趋于$\frac14$，否则它们恰好构成一条边。对于$C_n$，几乎所有样本都没有边，因此极限为1。对于$K_{t, 2t}$，极限是$\frac1{27} + \frac8{27} = \frac13$。
:::

::: answer chk:flga-semidefinite
1. 从$Y \ge x^{\mathsf T} Q x - \dots$到$c(G)$下界的这一步，其中$x^{\mathsf T} Q x \ge 0$。
2. 这些值是$c$、$\frac13 - \frac c3$和$\frac23 - \frac c3$。对于$c > \frac12$，第一个最大，所以$B = c$。
3. 在此极限下，它的密度由@prop:flga-sharp可知为0。
:::

::: answer chk:flga-pentagons
1. 各项为$-636, -12, 0, 0, 3, 1, 1, 0$。所以和为$-1908 - 540 + 2664 + 948 + 276 = 1440$。
2. 十张图在$C_5(t)$的极限情况下具有正密度，此时该界限被达到。因此，由@prop:flga-sharp可知，$v(L)$必须等于$B$。式$s$中$L$的系数是差值的625倍，故该系数为0。
3. 密度$p(C_5; G(t))$至少需要 5 个顶点，我们除以$\binom{nt}{5}$。
:::

::: answer chk:flga-triangle-density
1. $t = 3$和$w = 0$。然后$g(\frac34) = \frac{2 \cdot 3 \cdot 9}{9 \cdot 16} = \frac38$。由$t = 4$和$w = 1$可得相同结果。
2. 取$n$个顶点中一个大小为$\lfloor n / \sqrt2 \rfloor$的子集，构成一个团，其余顶点孤立。然后上边界上是$\rho \to \frac12$和$\tau \to 2^{-3/2} \approx 0.354$。
3. 没有图的极限具有这一对密度。
:::

::: answer chk:flga-hypergraphs
1. 有五种，对应边数从 0 到 4 的每种情况。四点集中一个三元组，就是去掉一个点后剩下的点集。因此，四点上的 3-图就是选取其中若干个点，只与点的个数有关。
2. 该类中的成员在 4 个顶点上至多有 2 条边。因此上界为$\frac12$。
3. 只有 1983 年的那一行，在@thm:esst-decaen中，也在@ex:flga-first-bounds中。
:::

::: answer chk:flga-computing
1. 根都有编号，旗的同构把根$i$映射到根$i$。
2. 答案是否定的。第一个对角元素是 0，紧挨着它是 1。向量$(-3, 1)$给出$2 \cdot (-3) + 5 = -1 < 0$。
3. 每选择一个根，有四种情况，因为每组都有两种顺序。
:::

## 练习题

::: solution exr:flga-cycle-samples
在$C_5$中有 10 组。连着排的三个顶点构成一条路径，这样的组有 5 个。另外 5 组恰好有一条边。所以$d_1 = d_2 = \frac12$、$d_0 = d_3 = 0$和$\frac13(\frac12 + 1) = \frac12 = \frac5{10}$。

在$C_6$中有 20 组。其中 6 组是连着排的三个顶点，2 组没有边。其余 12 组有一条边。因此$d_0 = \frac1{10}$、$d_1 = \frac35$、$d_2 = \frac3{10}$、$d_3 = 0$和$\frac13 (\frac35 + \frac35) = \frac25 = \frac6{15}$。
:::

::: solution exr:flga-marked-three
1. 补图把边与缺边互换。所以$\alpha_0 \leftrightarrow \alpha_5$和$\alpha_1 \leftrightarrow \alpha_4$，因为边$rx$的补是$ry, xy$。还有$\alpha_2 \leftrightarrow \alpha_3$。
2. 两个标记若存在一个图自身的同构将其映射为另一个，则视为相同的旗帜。

| 图 | 旗 | 图 | 旗 |
|---|---|---|---|
| 无边 | 1 | 有3条边的路径 | 2 |
| 一条边 | 2 | 三角形和一个顶点 | 2 |
| 两条不相交的边 | 1 | 4圈 | 1 |
| 含 2 条边的路径和一个顶点 | 3 | 多了一条边的三角形 | 3 |
| $K_{1,3}$ | 2 | 少了一条边的$K_4$ | 2 |
| | | $K_4$ | 1 |

和是20。
:::

::: solution exr:flga-edge-four
设$M$取遍 4 个顶点上的 11 个图，设$e(M)$为边数。从$M$中随机取一对，它是边的概率为$\frac{e(M)}{6}$。因此$K_2 = \sum_M \frac{e(M)}{6} M$。若删去$C_5$的一个顶点，每次都得到含 3 条边的路径。所以边密度是$\frac36 = \frac12$。
:::

::: solution exr:flga-marked-edge
我们有$e = \frac12 \alpha_1 + \alpha_3 + \frac12 \alpha_4 + \alpha_5$。由@ex:flga-average-table，平均值为
$$ \tfrac12 \cdot \tfrac23 D_1 + \tfrac13 D_2 + \tfrac12 \cdot \tfrac23 D_2 + D_3 = \tfrac13 D_1 + \tfrac23 D_2 + D_3 . $$
这是$\rho = K_2$的链式法则，如@eq:flga-edge-density所示。
:::

::: solution exr:flga-edge-square
1. 这个乘积计数的是：三个不同的非根点，且都与根点相邻。它们之间的边自由。因此$e^3$是四种大小为 4 的旗之和，这四个旗中根点与其余所有点相邻，每个旗的系数为 1。非根点张成$D_0$、$D_1$、$D_2$或$D_3$。
2. $[\![ e^2 ]\!] = \frac13 D_2 + D_3$。对于$e^3$，这四个图是$K_{1,3}$、多一条边的三角形、少一条边的$K_4$和$K_4$。它们分别有 1、1、2、4 个与所有其他顶点相邻的顶点。所以
$$ [\![ e^3 ]\!] = \tfrac14 K_{1,3} + \tfrac14 P + \tfrac12 K_4^- + K_4 , $$
其中$P$是多一条边的三角形。当$K_{t,t}$趋于无穷时，每个根的$e$值为$\frac12$。所以平均值为$\frac14$和$\frac18$。另一种方法如下：$D_2$的密度为$\frac34$，且$\frac13 \cdot \frac34 = \frac14$。四个随机顶点按 3 比 1 分割的概率为$\frac{8}{16}$，所以$K_{1,3}$的密度为$\frac12$，且$\frac14 \cdot \frac12 = \frac18$。其他图含有三角形。
:::

::: solution exr:flga-many-triangles
1. 对于$\sigma = 1$，把$f = e$和$g = 1_\sigma$代入@eq:flga-cauchy-schwarz，得到$\rho^2 \le \varphi([\![ e^2 ]\!])$，并且得到$[\![ e^2 ]\!] = \frac13 D_2 + D_3$。第二个不等式成立，因为$\rho = \varphi(\frac13 D_1 + \frac23 D_2 + D_3)$和$\varphi(D_1) \ge 0$。所以$2\rho^2 \le \varphi(\frac23 D_2 + 2 D_3) \le \rho + \tau$。
2. 假设不是这样。那么对每个$i \ge 1$，都存在一个图$G_i$，它至少有$i$个顶点，边密度至少为$\rho_0$，三角形个数少于$\frac1i n^3$，其中$n$是它的顶点数。由@prop:flga-limit-homomorphism，有一个子列收敛到极限$\varphi$。它有$\rho \ge \rho_0 > \frac12$和$\tau = 0$。这与$\tau \ge \rho(2\rho - 1) > 0$矛盾。
:::

::: solution exr:flga-random-limit
1. 设$R$是$[m]$上的随机图。对固定的$S$元集合$\ell$，图$R[S]$与$F$同构的概率为$\varphi_p(F)$。因此，对每个$m \ge \ell$，$p(F; R)$的均值为$\varphi_p(F)$。按$R$的同构类$M$对结果分类。则$\varphi_p(F) = \sum_M p(F; M)\, \varphi_p(M)$，且$\varphi_p$在$\mathcal{K}^\emptyset$上为 0。同样，$p(F_1, F_2; R)$的均值为$\varphi_p(F_1 \cdot F_2)$。对固定的不相交集合$S_1, S_2$，图$R[S_1]$和$R[S_2]$独立，所以这个均值为$\varphi_p(F_1)\, \varphi_p(F_2)$。单位元是不含顶点的图，其值为 1，且所有值都不小于 0。
2. $\varphi_p(D_0 + D_3) = (1-p)^3 + p^3 = 1 - 3p + 3p^2 = \frac14 + 3 (p - \frac12)^2$。所以只在$p = \frac12$时取等。在极限中，随机着色与$K_{t,t}$一样好。
:::

::: solution exr:flga-induced-path
由@thm:flga-goodman，$\varphi(D_1 + D_2) \le \frac34$，所以$\varphi(D_2) \le \frac34$。当$K_{t,t}$趋于无穷时，$D_2$的密度为$\frac34$。所以$\frac34$是最大值：大图中至多约四分之三的三元组能构成含 2 条边的路径。
:::

::: solution exr:flga-rank-one
我们有：无三角形的$[\![ e^2 ]\!] = \frac13 D_2$，以及$[\![ e \bar e ]\!] = \frac13 (D_1 + D_2)$和$[\![ \bar e^2 ]\!] = D_0 + \frac13 D_1$。所以
$$ v(D_0) = c , \qquad v(D_1) = \tfrac13 (1 + c + 2b) , \qquad v(D_2) = \tfrac13 (2 + a + 2b) . $$
假设三者均不超过$\frac12$。则$c \le \frac12$和$a + 2b \le -\frac12$。由于矩阵是半正定的，故$a, c \ge 0$和$b^2 \le ac \le \frac a2$，所以$b \ge -\sqrt{a/2}$。然后
$$ a + 2b \ge a - \sqrt{2a} = \Bigl( \sqrt a - \tfrac{1}{\sqrt2} \Bigr)^2 - \tfrac12 \ge -\tfrac12 . $$
所以处处取等：$a = \frac12$，$b = -\frac12$，结合$b^2 = ac$得到$c = \frac12$。这是@ex:flga-mantel-matrix的矩阵。它的行是$\frac12(1, -1)$及其相反向量，所以秩为 1。
:::

::: solution exr:flga-mix-certificates
1. 取两种证书的全部类型。把第一种证书的矩阵乘以$\lambda$，第二种证书的矩阵乘以$1 - \lambda$。它们仍半正定。若原值为$v_1(L)$和$v_2(L)$，新值为$v(L) = \lambda v_1(L) + (1 - \lambda) v_2(L)$，因为$p(T; L)$的系数之和为 1。所以对所有$L$，$v(L) \le \lambda B_1 + (1 - \lambda) B_2$成立。
2. 我们有$v(L) \le B$，当且仅当$v_1(L) = B$和$v_2(L) = B$时取等。所以这些就是两种证书共有的图。（新的界仍是$B$，因为任何证书都不能给出比真实最大值更小的界。）
:::

::: solution exr:flga-four-cycles
1. 在 4 个顶点的图中随机选取根$u, v$，令$x, y$为另外两个顶点。在$[\![ N^2 ]\!] + [\![ N'^2 ]\!]$中，该图的系数是$x$和$y$都与$u$和$v$相邻的概率。于是$u, x, v, y$是长度为 4 的圈，而配对$uv$和$xy$可以是边，也可以不是边。在$C_4$中，根必须是 6 对顶点中的 2 对相对顶点之一。在$K_4^-$中，根是没有边的那一对或相对的一对，同样是 6 对中的 2 对。在$K_4$中，每一对都符合。其他 4 顶点图中没有长度为 4 的圈。
2. 设$\sigma, \sigma'$为两种类型，$\varphi$为极限。置$x = \varphi([\![ N ]\!])$、$x' = \varphi([\![ N' ]\!])$、$y = \varphi([\![ N^2 ]\!])$、$y' = \varphi([\![ N'^2 ]\!])$。各单位的平均值为$1 - \rho$和$\rho$。因此@eq:flga-cauchy-schwarz与$g = 1$得$x^2 \le (1 - \rho) y$和$x'^2 \le \rho y'$。然后由@thm:cauchy-schwarz
$$ (x + x')^2 \le \bigl( \sqrt{1 - \rho} \sqrt{y} + \sqrt{\rho} \sqrt{y'} \bigr)^2 \le y + y' . $$
另外，$x + x'$是一个随机顶点与另外两个随机顶点相邻的概率，所以由@exr:flga-many-triangles得$x + x' = \varphi(\frac13 D_2 + D_3) \ge \rho^2$。因此$y + y' \ge \rho^4$。
:::

::: solution exr:flga-ten-of-fourteen
吹胀中同一部分的两点有相同的邻点。假设五边形吹胀的四个顶点只构成两条不相交的边$ab$和$cd$，此外没有别的边。这四个顶点彼此之间没有相同的邻点，所以它们在四个不同的部分中。但五边形的任意四个部分张成一条含 3 条边的路径。所以这不可能。现在$L_4$和$L_7$含有边$01$和$23$，或含有边$01$和$34$，而这两条边之间没有边。$L_{11}$是路径$4, 2, 0, 1, 3$，并且这样含有$42$和$13$。

图$L_6$是路径$2, 0, 1, 3$加上没有邻点的顶点 4。路径的四个顶点邻点各不相同，所以它们在四个不同的部分中。顶点 4 在这四个部分之一，或在第五部分。第一种情况下，它与路径某个顶点的邻点相同。第二种情况下，它与路径的两端都相邻。两种情况都不成立。

对其余十个图，我们给出各顶点$0, 1, 2, 3, 4$在$\{0, \dots, 4\}$中所属的部分。部分$i$与$i + 1$相连，下标模 5。

| 图 | 部分 | 图 | 部分 |
|---|---|---|---|
| $L_1$ | 0, 0, 0, 0, 0 | $L_9$ | 0, 1, 4, 4, 2 |
| $L_2$ | 0, 1, 3, 3, 3 | $L_{10}$ | 0, 1, 1, 0, 3 |
| $L_3$ | 0, 1, 1, 3, 3 | $L_{12}$ | 0, 1, 1, 4, 2 |
| $L_5$ | 0, 1, 1, 1, 3 | $L_{13}$ | 0, 1, 4, 2, 3 |
| $L_8$ | 0, 1, 1, 1, 1 | $L_{14}$ | 0, 1, 1, 1, 0 |
:::

::: solution exr:flga-blowup-trick
1. 设$G$不含$K_r$，有$n$个顶点，且有$c$个诱导子图同构于$T$。吹胀$G(t)$不含$K_r$，因为团的顶点位于不同部分，而这些部分来自$G$中的一个团。它至少有$c\, t^h$个诱导$T$。所以对$nt \ge h$，
$$ p(T; G(t)) \ge \frac{c\, t^h}{\binom{nt}{h}} \ge \frac{h!\, c}{n^h} . $$
一个子序列有极限 $\varphi$，而 $\varphi(T) \le B$ 给出 $c \le B n^h / h!$。当 $T = K_2$、$r = 3$ 和 $B = \frac12$ 时，这就是 $c \le \frac{n^2}{4}$，正是 Mantel 定理。
2. 结论会是：一个不含$C_5$的图至多有 $\frac{n^2}{4}$ 条边。但 $K_4$ 只有四个顶点，所以它不含$C_5$，却有 $6 > 4$ 条边。出错的一步是吹胀这一步：$K_4(2)$ 中含有五边形。例如，从一个部分取两个顶点，从其余每个部分各取一个顶点；绕行时不要让这两个取自同一部分的顶点相邻。
:::

::: solution exr:flga-goodman-small
设 $d(v)$ 为第一种颜色的度数。由 @thm:flga-goodman 的证明可知，单色三角形的个数为 $\binom n3 - \frac12 \sum_v d(v)(n - 1 - d(v))$。

1. 当 $n = 2k$ 时，整数的乘积 $d(2k - 1 - d)$ 至多为 $k(k-1)$。因此该数至少为
$$ \binom{2k}{3} - k \cdot k (k-1) = k(k-1) \Bigl( \frac{4k - 2}{3} - k \Bigr) = \frac{k(k-1)(k-2)}{3} = 2 \binom k3 . $$
将两组各含 $k$ 个顶点的集合内部的边都染成第一种颜色，其余所有边染成第二种颜色。那么单色三角形就是落在两个集合内部的三角形，共有 $2 \binom k3$ 个。
2. 当 $n = 7$ 时，我们有 $d(6 - d) \le 9$，仅当 $d = 3$ 时取等号。七个顶点的度数不能全为 3，因为度数之和是偶数。所以 $\sum_v d(v)(6 - d(v)) \le 6 \cdot 9 + 8 = 62$，且该数至少为 $35 - 31 = 4$。要取等号，第一种颜色下需有六个顶点的度为 3，一个顶点的度为 2 或 4。取 $K_{3,3}$，删去边 $ab$，再加一个新顶点，让它与 $a$ 和 $b$ 相邻。所得图的度数为 $3, 3, 3, 3, 3, 3, 2$。
:::

::: solution exr:flga-two-thirds
1. 由 @exr:flga-many-triangles 得 $\tau \ge \frac23 (\frac43 - 1) = \frac29$。在 $K_{t,t,t}$ 的极限下，边密度为 $\frac23$，三个随机顶点落在三个不同部分的概率为 $\frac{3!}{27} = \frac29$。
2. 作为 $w$ 的函数，该曲线的表达式为 $\frac{(t-1)(t - 2w)(t+w)^2}{t^2(t+1)^2}$。$(t - 2w)(t+w)^2$ 的导数是
$$ -2(t+w)^2 + 2(t - 2w)(t+w) = -6w(t+w) . $$
由 $w^2 = t(t - \rho(t+1))$ 得：当 $w > 0$ 时，$\frac{dw}{d\rho} = -\frac{t(t+1)}{2w}$。两个导数的乘积是
$$ g'(\rho) = \frac{t-1}{t^2(t+1)^2} \cdot 6w(t+w) \cdot \frac{t(t+1)}{2w} = \frac{3(t-1)(t+w)}{t(t+1)} . $$
当 $\rho$ 增大时，$w$ 减小，因此 $g'$ 不会增大。所以 $g$ 在该区间上是凹的。
3. 左侧 $t = 2$ 且 $w \to 0$，斜率趋于 $\frac{3 \cdot 2}{6} = 1$；右侧 $t = 3$ 且 $w \to 1$，斜率趋于 $\frac{3 \cdot 2 \cdot 4}{12} = 2$。抛物线 $\rho(2\rho - 1)$ 的斜率为 $4\rho - 1 = \frac53$。因为 $1 < \frac53 < 2$，所以曲线在公共点附近的两侧都位于抛物线上方。曲线在那里有一个尖角。
:::

::: solution exr:flga-no-finite-graph
我们有 $\varphi(G) = p(G; G) = 1$。对于 $n$ 个顶点的所有图，$\varphi$ 的值加起来为 1，且都不小于 0。因此，对每个 $n$ 个顶点、且不与 $G$ 同构的图 $F$，都有 $\varphi(F) = 0$。

由 @thm:ramsey-finite 可知，存在 $m \ge n$，使每个 $m$ 个顶点的图都包含 $n$ 个顶点，它们张成一个完全图 $K$ 或一个无边图 $E$。因此，对每个 $M \in \mathcal{F}^\emptyset_m$ 都有 $p(K; M) + p(E; M) > 0$。各值 $\varphi(M)$ 之和为 1，所以必有某个 $\varphi(M)$ 为正。由链式法则得 $\varphi(K) + \varphi(E) \ge \varphi(M) \bigl( p(K; M) + p(E; M) \bigr) > 0$。因此 $K$ 或 $E$ 与 $G$ 同构。

对 $\varphi_{1/2}$ 而言，所有图的值都为正。因此，对每个 $n \ge 2$ 个顶点的 $G$，都有 $\varphi_{1/2}(G) < 1$，且没有这样的 $G$ 具有相同的密度。
:::

::: solution exr:flga-complete-four
1. 对于某一部分中的根，随机顶点与它相邻的概率为 $\frac23$。因此 $e$ 和 $\bar e$ 的值分别为 $\frac23$ 和 $\frac13$。两个相邻的根分别位于两部分；第三个顶点可以落在 1 所在的部分、2 所在的部分或第三部分。因此 $N_2, N_1, N_{12}$ 的值都为 $\frac13$，而 $N_\emptyset$ 的值为 0。由 @prop:flga-sharp 可知，$a e + b \bar e$ 必须为 0，所以 $2a + b = 0$，且它是 $e - 2 \bar e$ 的倍数。同理，$N_1 + N_2 - 2N_{12}$ 也是可能的。
2. 表中的条目是平均值 $s_1 = [\![ (e - 2\bar e)^2 ]\!]$ 和 $s_2 = [\![ (N_1 + N_2 - 2N_{12})^2 ]\!]$。计算 $s_1$ 时，对一个根和另外两个顶点取平均；计算 $s_2$ 时，对根的有序对取平均，不相邻的对记为 0。

| $L$ | $\rho$ | $s_1$ | $s_2$ | $v(L)$ |
|---|---|---|---|---|
| 无边 | 0 | 4 | 0 | $\frac23$ |
| 一条边 | $\frac16$ | 2 | 0 | $\frac12$ |
| 一条 2 条边的路径再加一个顶点 | $\frac13$ | $\frac34$ | 0 | $\frac{11}{24}$ |
| 两条互不相交的边 | $\frac13$ | 0 | 0 | $\frac13$ |
| $K_{1,3}$ | $\frac12$ | $\frac14$ | $\frac12$ | $\frac23$ |
| 一个三角形再加一个顶点 | $\frac12$ | $\frac14$ | 0 | $\frac{13}{24}$ |
| 有3条边的路径 | $\frac12$ | $-\frac12$ | $\frac16$ | $\frac{11}{24}$ |
| 一个三角形再加一条边 | $\frac23$ | $-\frac14$ | $-\frac12$ | $\frac12$ |
| $C_4$ | $\frac23$ | $-1$ | $\frac23$ | $\frac23$ |
| 去掉一条边的 $K_4$ | $\frac56$ | 0 | $-\frac23$ | $\frac23$ |

3. $K_{t,t,t}$ 中的图是不含边的图，$K_{1,3}$、$C_4$ 以及去掉一条边的 $K_4$。设 $v = \rho + c_1 s_1 + c_2 s_2$。不含边的图给出 $4 c_1 = \frac23$，所以 $c_1 = \frac16$。最后一行给出 $\frac56 - \frac23 c_2 = \frac23$，所以 $c_2 = \frac14$。代入这些数，$K_{1,3}$ 给出 $\frac12 + \frac1{24} + \frac18 = \frac23$，$C_4$ 给出 $\frac23 - \frac16 + \frac16 = \frac23$。表中其他值都更小。因此，在每种 $K_4$ 自由图的极限下，都有 $\rho \le \frac23$。
4. 对 $r = 4$、$T = K_2$ 和 $B = \frac23$ 使用 @exr:flga-blowup-trick，所得界为 $\frac23 \cdot \frac{n^2}{2} = \frac{n^2}{3}$。
5. 源文献对带任意有限个关系的结构定义旗帜，其类在取子结构下封闭。请寻找链式法则和乘积。那里用词更一般，但证明中随机集的计数方式与本章相同。
:::

::: solution exr:flga-list-fourteen
共有 $5^5 = 3125$ 个由 $x_1 \dots x_5$ 构成的字。对每个字，若 $x_i - x_j \equiv \pm 1 \pmod 5$，就把 $i$ 和 $j$ 连边，再求同构类并计数。包 `flags` 中的函数 `Limit` 可完成这一步。各密度乘以 625 后如下所示。

| $L_1$ | $L_2$ | $L_3$ | $L_4$ | $L_5$ | $L_6$ | $L_7$ | $L_8$ | $L_9$ | $L_{10}$ | $L_{11}$ | $L_{12}$ | $L_{13}$ | $L_{14}$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 31 | 20 | 60 | 0 | 40 | 0 | 0 | 80 | 120 | 30 | 0 | 120 | 24 | 100 |

和是625。
:::

::: solution exr:flga-lean
对于一个颜色为 $x, y, z \in \{0, 1\}$ 的三角形，当三种颜色都相同时，量 $xyz + (1-x)(1-y)(1-z)$ 为 1，否则为 0。设 $T$ 是 20 个三角形上该量的总和，设 $d_v$ 是顶点 $v$ 处各颜色的和。展开乘积并利用 $x^2 = x$，得到 $2T - 4 = \sum_v (d_v - 2)(d_v - 3)$。右边的每一项都非负。在 Lean 中，用数值 $x_{ij}$ 表示颜色，条件为 $i < j$。

```lean
import Mathlib.Algebra.BigOperators.Fin
import Mathlib.Tactic

theorem deg_ineq (d : ℤ) : 0 ≤ (d - 2) * (d - 3) := by
  rcases le_or_gt d 2 with h | h
  · exact mul_nonneg_of_nonpos_of_nonpos (by omega) (by omega)
  · exact mul_nonneg (by omega) (by omega)

theorem goodman_six (x : Fin 6 → Fin 6 → ℤ)
    (col : ∀ i j, x i j = 0 ∨ x i j = 1) :
    2 ≤ ∑ i, ∑ j, ∑ k, if i < j ∧ j < k then
      x i j * x j k * x i k
        + (1 - x i j) * (1 - x j k) * (1 - x i k) else 0 := by
  have sq : ∀ i j, x i j * x i j = x i j := by
    intro i j
    rcases col i j with h | h <;> simp [h]
  have h0 := deg_ineq (x 0 1 + x 0 2 + x 0 3 + x 0 4 + x 0 5)
  have h1 := deg_ineq (x 0 1 + x 1 2 + x 1 3 + x 1 4 + x 1 5)
  have h2 := deg_ineq (x 0 2 + x 1 2 + x 2 3 + x 2 4 + x 2 5)
  have h3 := deg_ineq (x 0 3 + x 1 3 + x 2 3 + x 3 4 + x 3 5)
  have h4 := deg_ineq (x 0 4 + x 1 4 + x 2 4 + x 3 4 + x 4 5)
  have h5 := deg_ineq (x 0 5 + x 1 5 + x 2 5 + x 3 5 + x 4 5)
  simp only [Fin.sum_univ_six, Fin.isValue, Fin.reduceLT, and_true,
    and_false, ite_true, ite_false, add_zero, zero_add]
  linarith [sq 0 1, sq 0 2, sq 0 3, sq 0 4, sq 0 5, sq 1 2, sq 1 3,
    sq 1 4, sq 1 5, sq 2 3, sq 2 4, sq 2 5, sq 3 4, sq 3 5, sq 4 5]
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
