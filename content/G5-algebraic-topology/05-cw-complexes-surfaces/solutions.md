---
title: 答案与解法
---

## 自我检测

::: answer chk:cw-examples
1. 取$1$的三个立方根作为$0$维胞腔。它们之间的三条开弧是$1$维胞腔，所以还需要三条$1$维胞腔。交错计数为$3 - 3 = 0$。
2. 取$x = \frac12$时，公式给出$h(\frac12) = (\sin(\pi / 2), \cos(\pi / 2)) = (1, 0)$。北极$(0, 1)$就是$h(0)$，而$D^1$的两个端点$\pm 1$都映到南极$(0, -1)$。
3. 当两端落在两个不同的点上时，结果是一条弧，同胚于$I$。当两端都落在同一点$p$时，结果是过$p$的圆，再加上另一个孤立点。
:::

::: answer chk:cw-complexes
1. 设顶点为$v_0$、$v_1$、$v_2$，闭边为$E_{01}$、$E_{12}$、$E_{20}$。若子复形含有某条开边，就必含有该边的两个端点。连通的子复形有：三个顶点、三条闭边、三条由两条闭边组成的并集，以及整个圆周，共$10$个。
2. $e$在$\mathbb{R}P^2$中的闭包是$\mathbb{R}P^1$，它还包括$0$维胞腔$\mathbb{R}P^0$，所以$e$不是闭的。包含$e$的最小子复形是$\mathbb{R}P^1 = e^0 \cup e$。
3. $g(\frac12, 0) = [\frac12, 0, \frac{\sqrt{3}}{2}]$，即过原点和点$(1, 0, \sqrt{3})$的直线。
:::

::: answer chk:cw-properties
1. 顶点为$0$、$1$、$2$，开边为$(-1, 0)$、$(0, 1)$、$(1, 2)$、$(2, 3)$。这些是$7$个胞腔，共有限个，正如@thm:cw-compact-finite所说。
2. $A$同胚于$I$，所以是可缩的。商空间$X/A$有一个顶点，即$A$的像，还有一条边，所以是一个圆。该命题说明商映射$X \to X/A$是同伦等价。
3. $s(e_1) = e_2$，所以 $F(e_1, \frac12) = (\frac12 e_1 + \frac12 e_2) / |\frac12 e_1 + \frac12 e_2| = (e_1 + e_2)/\sqrt{2}$。
:::

::: answer chk:cw-fundamental-group
1. 该树只有一个顶点，所以由@prop:cw-presentation得$\langle a, b, c \mid a b c, a c b \rangle$。第一个关系式给出$c = b^{-1} a^{-1}$。于是第二个关系式变为$a b^{-1} a^{-1} b = 1$，所以$a$和$b$可交换。该群是$\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$，它是阿贝尔群。
2. 该结构有一个$0$维胞腔和一个$n$维胞腔。当$n \ge 3$时，$2$维骨架是一个点，它单连通，由@thm:cw-two-skeleton得$\pi_1(S^n) = 1$。当$n = 2$时没有$1$维胞腔，所以@prop:cw-presentation给出没有生成元的表示，该群是平凡群。
3. 新树之外的边是$h_{10}$、$h_{11}$、$u_{01}$、$u_{10}$和$u_{11}$。这五条边就是生成元。
:::

::: answer chk:cw-surfaces
1. 字$a b c a^{-1} b^{-1} c^{-1}$满足$V = 2$和$\chi = 2 - 3 + 1 = 0$，它是可定向的。字$a b c a b c$满足$V = 3$和$\chi = 3 - 3 + 1 = 1$，它不可定向。
2. 这里$A = b$且$B = b$，所以由引理得$y y b b^{-1}$。由@prop:cw-sum-words，这就是$X_{y y} \# X_{b b^{-1}} \cong \mathbb{R}P^2 \# S^2$。从球面去掉一个开圆盘得到闭圆盘，所以再与$S^2$作连通和，又得到$\mathbb{R}P^2$。
3. 由@prop:cw-sum-words，该字是$a b a^{-1} b^{-1} c d c^{-1} d^{-1} e e$。它的所有顶点都在同一类中，所以$\chi = 1 - 5 + 1 = -3$。
:::

::: answer chk:cw-classification
1. 由@chk:cw-surfaces得$V = 2$和$\chi = 0$，且字可定向，所以它是环面$M_1$。逐步施变形：对$a$和$b$应用@lem:cw-moves的柄变形，其中$P$和$R$为空，即$Q = c$和$S = c^{-1}$。再加入新字母$e$和$f$，结果为$e f e^{-1} f^{-1} c c^{-1}$。消去$c c^{-1}$得$e f e^{-1} f^{-1}$，即环面。
2. $M_2 \# \mathbb{R}P^2$不可定向且具有$\chi = -2 + 1 - 2 = -3$，因此它是$N_5$。$N_3 \# T^2$具有$\chi = -1 + 0 - 2 = -3$且不可定向，因此它也是$N_5$。
3. 由@prop:cw-surface-groups可知，扭部分$\mathbb{Z}/2$说明曲面不可定向。于是$1 - \chi = 3$，所以$\chi = -2$，该曲面是$N_4$。
:::

## 练习题

::: solution exr:cw-product-cells
乘积胞腔是第一个圆的一个胞腔与第二个圆的一个胞腔的乘积。两个顶点的乘积有$m n$个，顶点与边的乘积有$m n + m n = 2 m n$个，两条边的乘积有$m n$个。交错计数为$m n - 2 m n + m n = 0$。@fig:cw-skeleta的结构有$4$、$8$、$4$个胞腔，其$m = n = 2$。
:::

::: solution exr:cw-genus-two-word
由@prop:cw-sum-words，$M_2 \cong X_w$对$w = a b a^{-1} b^{-1} c d c^{-1} d^{-1}$。标出顶点$v_0, \ldots, v_7$。字母$a$将$v_0$粘合到$v_3$，并将$v_1$粘合到$v_2$。字母$b$将$v_1$粘合到$v_4$，并将$v_2$粘合到$v_3$。字母$c$将$v_4$粘合到$v_7$，并将$v_5$粘合到$v_6$，且$d$将$v_5$粘合到$v_0$，并将$v_6$粘合到$v_7$。因此所有八个顶点属于同一类，且$\chi = 1 - 4 + 1 = -2$。最大树是单个顶点，所以
$$ \pi_1(M_2) \cong \langle a, b, c, d \mid a b a^{-1} b^{-1} c d c^{-1} d^{-1} \rangle . $$
:::

::: solution exr:cw-rp2-cells
$0$维胞腔是直线$[1, 0, 0]$。$1$维胞腔是满足$x_2 \neq 0$的直线$[x_1, x_2, 0]$的集合，也就是平面$x_3 = 0$中除第一条直线以外的所有直线。$2$维胞腔是满足$x_3 \neq 0$的直线$[x_1, x_2, x_3]$的集合。粘合映射是商映射$(\cos \theta, \sin \theta) \mapsto [\cos \theta, \sin \theta]$，它化为$e^{i \theta} \mapsto e^{2 i \theta}$，即$z \mapsto z^2$。$1$维骨架是一个圆，有一个顶点和一条边$a$，粘合环路绕它转两圈。所以$\pi_1(\mathbb{R}P^2) \cong \langle a \mid a^2 \rangle \cong \mathbb{Z}/2$。
:::

::: solution exr:cw-lean-closed-cell
Mathlib中的引理`isCompact_closedCell`就是这一命题。

```lean
example {X : Type*} [TopologicalSpace X] (C : Set X) [CWComplex C] (n : ℕ) (i : cell C n) :
    IsCompact (closedCell n i) := by
  exact isCompact_closedCell
```

手算证明用到：闭胞是特征映射在闭球上的像，而该特征映射在闭球上连续：`(isCompact_closedBall _ _).image_of_continuousOn (continuousOn n i)`。
:::

::: solution exr:cw-sphere-word
当$|x| < 1$时，有$\rho > 0$，且$f$在此连续。在$(\pm 1, 0)$附近，$f(x, y)$到$(\pm 1, 0, 0)$的距离至多为$|x \mp 1| + \rho$，它趋于$0$，所以$f$连续。由$x^2 + \rho^2 = 1$，$f$映到$S^2$中。对$S^2$中的点$(x, u, v)$，若$|x| < 1$，写成$(u, v) = \rho (\cos \varphi, \sin \varphi)$，其中$-\pi \le \varphi \le \pi$。则$y = \rho \varphi / \pi$满足$|y| \le \rho$，所以$(x, y) \in D^2$且$f(x, y) = (x, u, v)$。所以$f$是满射。$f$的第一个坐标是$x$，固定$x$后，映射$y \mapsto \varphi = \pi y / \rho$在$[-\rho, \rho]$上是单射。它的两个端点$\varphi = \pm \pi$给出同一点，这两个端点是$S^1$中的点$(x, \pm \rho) = z, \bar{z}$。所以$f$恰好把$z$粘到$\bar{z}$上，由@lem:cw-recognize得$X_{a a^{-1}} \cong S^2$。
:::

::: solution exr:cw-cpn-cells
将$(z_0, z_1)$替换为$(\lambda z_0, \lambda z_1)$相当于同时将分子和分母乘以$|\lambda|^2$，因此该映射是良定义的。它连续，因为来源于在$\mathbb{C}^2 \setminus \{ 0 \}$上的连续映射。它映射到$S^2$，因为
$$ |2 z_0 \bar{z}_1|^2 + (|z_0|^2 - |z_1|^2)^2 = (|z_0|^2 + |z_1|^2)^2 . $$
选取满足$|z_0|^2 + |z_1|^2 = 1$的代表元。点 $(w, t)$ 属于$S^2$，故$|z_0|^2 = (1 + t)/2$、$|z_1|^2 = (1 - t)/2$ 和 $z_0 \bar{z}_1 = w / 2$。对于 $t = -1$，唯一的点是 $[0, 1]$。对于 $t > -1$，乘以一个单位，使$z_0 > 0$。于是$z_0 = \sqrt{(1 + t)/2}$和$z_1 = \bar{w} / (2 z_0)$，且这些值满足三个方程，因为 $|w|^2 = 1 - t^2$。因此该映射是双射。从紧致空间 $\mathbb{C}P^1$ 到豪斯多夫空间 $S^2$ 的连续双射是同胚。$4$-胞腔的附着映射是商映射 $S^3 \to \mathbb{C}P^1$ 再接此同胚：
$$ (z_0, z_1) \mapsto \bigl( 2 z_0 \bar{z}_1, \ |z_0|^2 - |z_1|^2 \bigr) . $$
它是满射的，因为商映射和同胚都是满射的。
:::

::: solution exr:cw-s-infinity
1. 环路 $\gamma \colon I \to S^\infty$ 的像是紧集。由@thm:cw-compact-finite知，它仅与有限多个开胞腔相交，因此位于某个有限骨架中，即某个 $S^n$。于是 $\gamma$ 也位于 $S^{n+1}$ 中，并且由@prop:fgrp-sphere知它在其中零伦同值。该同伦在 $S^\infty$ 中也是同伦。任意两点都位于某个 $S^n$ 中（$n \ge 1$），所以 $S^\infty$ 也是道路连通的。
2. 设$x_k$为$x$的第一个非零坐标。$O(x)$的坐标$k$在$k$为奇数时是$0$，在$k$为偶数时是$x_{k/2} = 0$，因为$k/2 < k$。所以$(1 - t) x + t O(x)$的坐标$k$是$(1 - t) x_k$，该值在$t < 1$时非零。对于$t = 1$，向量是$O(x)$，是一个单位向量。$O(x)$的第一个坐标是$0$，因此$O(x)$与$e_1$正交。故$|\cos(\pi t / 2) O(x) + \sin(\pi t / 2) e_1|^2 = \cos^2(\pi t / 2) + \sin^2(\pi t / 2) = 1$。
3. 令$F'(x, t)$为第 2 部分的第一个向量除以其长度，并令$G'(x, t) = \cos(\pi t / 2) O(x) + \sin(\pi t / 2) e_1$。则$F'$是从恒等到$O$的同伦，$G'$是从$O$到$e_1$处常值映射的同伦。在$S^n \times I$上，两个公式都是到$S^{2n+1}$的连续映射，再复合$S^{2n+1}$到$S^\infty$的包含。球面是$S^{2n+1}$，因为$O$把坐标$n + 1$移到第$2n + 2$个位置。由@def:cw-complex的条件 3 和@lem:htpy-quotient-product，它们$S^\infty \times I$上连续，如@prop:cw-s-infinity的证明中那样。合在一起，它们把$S^\infty$收缩。
:::

::: solution exr:cw-name-words
单词$a b c d a^{-1} b^{-1} c^{-1} d^{-1}$有一个顶点类，所以$\chi = 1 - 4 + 1 = -2$。它可定向，因此是$M_2$。单词$a b c a^{-1} c b$有$V = 2$，所以$\chi = 2 - 3 + 1 = 0$。配对$b$和$c$是扭曲的，因此是$N_2$，即克莱因瓶。单词$a b a c b c$有一个顶点类，所以$\chi = 1 - 3 + 1 = -1$。三对均被扭曲，因此是$N_3$。`Classify`返回`M_2`，`N_2`和`N_3`。
:::

::: solution exr:cw-rpn-subcomplexes
$\mathbb{R}P^n$ 的 $k$-胞腔的闭包是 $\mathbb{R}P^k$，它包含所有维数不超过 $k$ 的胞腔。所以最高胞腔维数为 $k$ 的子复形是 $\mathbb{R}P^k$。这些子复形是 $\emptyset, \mathbb{R}P^0, \ldots, \mathbb{R}P^n$，它们共 $n + 2$ 个。在 $S^n$ 上，两个 $k$-胞腔的闭包是 $S^k$ 的两个闭半球 $D^k_+$ 和 $D^k_-$，每个都包含 $S^{k-1}$。所以最高胞腔维数为 $k$ 的子复形是 $D^k_+$、$D^k_-$ 或 $S^k$。加上空集，$S^n$ 共有 $1 + 3 (n + 1) = 3 n + 4$ 个子复形。
:::

::: solution exr:cw-compute-words
1. 程序打印这些步骤。对于$a b c d a^{-1} b^{-1} c^{-1} d^{-1}$：一次柄移动得到 `efEFcdCD`，再得到标准形 $M_2$。对于$a b c a^{-1} c b$：两次顶点移动和一次消去，最后得到 `ddee`，重命名为 `aabb`，即 $N_2$。对于$a b a c b c$：两次扭对移动，最后得到 `aabbcc`，即 $N_3$。对于$a b a^{-1} c b^{-1} c^{-1}$：一次顶点移动得到 `aDBdbA`，一次消去得到 `DBdb`，最后得到环面 `abAB`。
2. 对于$n = 1$：$S^2$一次，$N_1$一次。对于$n = 2$：$S^2$两次，$M_1$一次，$N_1$五次，$N_2$四次。对于$n = 3$：$S^2$五次，$M_1$十次，$N_1$$22$次，$N_2$$42$次，$N_3$$41$次。对于$n = 4$：$S^2$$14$次，$M_1$$70$次，$M_2$$21$次，$N_1$$93$次，$N_2$$304$次，$N_3$$690$次，$N_4$$488$次。$n = 4$的总数是$1680$。
3. 在一个可定向的词中，若没有两对交叉，则最内层的一对作为邻接对$x x^{-1}$。消去它，并用归纳法：该词变为$a a^{-1}$，它是$S^2$。反之，含有扭对的词不可定向。若两对未扭的对交叉，则柄变换得到$c d c^{-1} d^{-1} u$。若$u$为空，则这是环面。否则，它是$T^2 \# X_u$由@prop:cw-sum-words构成。每个词都有$\chi \le 2$，因为它的$1$骨架是一个连通图，具有$V \le E + 1$。因此$\chi \le 2 - 2 = 0$，且该表面不是$S^2$。没有交叉对的词对应于在圆周上匹配$2n$个点的弦，这些弦不相交。第一个点与一个将其余点分成两个此类匹配的点配对，因此其数量$C_n$满足$C_n = \sum_{i=0}^{n-1} C_i C_{n-1-i}$。这给出$1, 2, 5, 14$，即卡塔兰数。
:::

::: solution exr:cw-earring
两个不同的圆 $C_m$ 和 $C_n$ 只在原点 $0$ 相交。每个集合 $C_n \setminus \{ 0 \}$ 在 $H \setminus \{ 0 \}$ 中连通且闭。它的补集 $\bigcup_{m \neq n} C_m \setminus \{ 0 \}$ 在 $H \setminus \{ 0 \}$ 中也闭，因为来自无穷多个不同圆的点列的极限是 $0$。所以各集合 $C_n \setminus \{ 0 \}$ 既开又闭，且共有无穷多个连通分支。

设$X$为一个有限的CW复形，且$x \in X$。则$X \setminus \{ x \}$是不包含$x$的所有开胞腔的并集，以及包含$x$的胞腔$e$对应的$e \setminus \{ x \}$的并集。每个开胞腔都是连通的，且$e \setminus \{ x \}$至多有两个连通分支。因此$X \setminus \{ x \}$是有限个连通集的并集。每个连通分支是其中一些开胞腔的并集，所以连通分支的数量是有限的。

集合$H$在$\mathbb{R}^2$中是闭合且有界的，因此是紧致的。如果$H$与一个CW复形$X$是同胚的，那么$X$将由@thm:cw-compact-finite可知是紧致且有限的。于是$H \setminus \{ 0 \}$将仅有有限多个连通分支，这与事实不符。
:::

::: solution exr:cw-hep-deformation
设 $Y = D^n \times \{ 0 \} \cup S^{n-1} \times I$。同伦 $H_s(y, t) = (1 - s)(y, t) + s \, r(y, t)$ 始终在凸集 $D^n \times I$ 中取值。它从恒等映射出发，终止于 $r$，并固定 $Y$，因为 $r$ 固定 $Y$。所以 $Y$ 是 $D^n \times I$ 的变形收缩。

设 $Y_n = R \cup X^n \times I$，其中 $Y_{-1} = R$。对每个不在 $A$ 中的 $n$-胞腔 $\alpha$，令 $D^{(n)}_s(\Phi_\alpha(y), t) = (\Phi_\alpha \times \mathrm{id})(H_s(y, t))$，并在 $Y_n$ 的其余部分令 $D^{(n)}_s$ 为恒等映射。这是良定义的，因为 $H_s$ 固定 $Y$；由 @lem:cw-topology 和 @lem:htpy-quotient-product 知它连续。它是 $Y_n$ 到 $Y_{n-1}$ 的变形收缩。令 $\lambda_n(s)$ 在 $s \le 2^{-n-1}$ 时为 $0$，在 $s \ge 2^{-n}$ 时为 $1$，中间取线性。令 $D^{(n)}_0$ 为 $X \times I$ 上的恒等映射。定义
$$ \Theta_s = D^{(0)}_{\lambda_0(s)} \circ D^{(1)}_{\lambda_1(s)} \circ D^{(2)}_{\lambda_2(s)} \circ \cdots . $$
在 $Y_n$ 上，$D^{(n)}$ 之后的所有因子都是恒等映射，所以该复合在那是有限的。当 $\lambda_{n-1}(s) > 0$ 时，有 $\lambda_n(s) = 1$，所以该点已在 $Y_{n-1}$ 中，而 $D^{(n-1)}$ 在此有定义。所以 $\Theta$ 是良定义的，且在每块 $X^n \times I \times I$ 上连续。由 @lem:htpy-quotient-product（如 @sec:cw-complexes 中那样），这些块给出 $X \times I \times I$ 的拓扑。又 $\Theta_0$ 是恒等映射，每个 $\Theta_s$ 固定 $R$，$\Theta_1$ 把 $X \times I$ 映到 $Y_{-1} = R$。
:::

::: solution exr:cw-reduce-by-hand
给顶点编号 $v_0, \ldots, v_5$。字母 $a$ 把 $v_0$ 与 $v_3$ 粘合，把 $v_1$ 与 $v_2$ 粘合。字母 $b$ 把 $v_1$ 与 $v_5$ 粘合，把 $v_2$ 与 $v_4$ 粘合。字母 $c$ 把 $v_3$ 与 $v_0$ 粘合，把 $v_4$ 与 $v_5$ 粘合。所以顶点类为 $C = \{ v_0, v_3 \}$ 和 $C' = \{ v_1, v_2, v_4, v_5 \}$，且 $V = 2$，$\chi = 0$。没有相邻的两项相互消去，所以第 1 步不起作用。

第 2 步使用顶点类 $C$，它有两个角。顶点 $v_0$ 位于 $c^{-1}$ 和 $a$ 之间，接着是 $v_1 \in C'$。把单词循环移位为 $c^{-1} a b a^{-1} c b^{-1}$，并令 $x = c^{-1}$。该词是带 $U = b a^{-1} x^{-1} b^{-1}$ 的 $x a U$，所以 $U_1 = b a^{-1}$，$U_2 = b^{-1}$。由 @lem:cw-moves 的第 3 部分（第一种情形）得 $a d^{-1} b^{-1} d b a^{-1}$。现在 $C$ 有一个角，在 $a^{-1}$ 与 $a$ 之间。由 @lem:cw-moves 的第 1 部分，第 1 步消去这一对，剩下 $d^{-1} b^{-1} d b$。重命名后为 $a b a^{-1} b^{-1}$，即环面。第 3 到第 5 步不起作用。
:::

::: solution exr:cw-step-four
1. 块是一段相邻的边：两个是 $x x$，四个是 $c d c^{-1} d^{-1}$。它不包含 $a$，因为 $a$ 是未扭的，不属于第二类块。不含 $a$ 和 $a^{-1}$ 的相邻边段位于 $P$ 或 $Q$ 内。
2. 给顶点标号$v_0, \ldots, v_{2E-1}$，以$v_0$为$a$的起点，令$v_s$为$a^{-1}$的起点。配对$a$将$v_1$与$v_s$连接，将$v_0$与$v_{s+1}$连接。一个两根均在$P$中的配对，将$v_1, \ldots, v_s$中的顶点相互连接；一个两根均在$Q$中的配对，将其余顶点相互连接。因此$v_1, \ldots, v_s$构成若干等价类，不含$v_0$和$V \ge 2$。故存在一个配对$b$，其一根在$P$，另一根在$Q$。由第1部分可知，它不属于一个块，因此是未扭曲的。
3. 写成$a P' b Q' a^{-1} R b^{-1} S$，如同@lem:cw-moves的第2部分。该操作保持$\chi$和配对数$E$，所以$V = \chi + E - 1$保持为$1$。没有块包含$a$或$b$，因此每个块都位于$P'$、$Q'$、$R$或$S$之内，如同第1部分所述。这些子词在$c d c^{-1} d^{-1} R Q' P' S$中保持不变。所以每次操作都保持原有的块，并增加一个含两对的新块。故最多有$E / 2$次操作。
4. 把词移成$a b c d a^{-1} b^{-1} c^{-1} d^{-1} x x$。利用配对$a$和$b$，得$P'$和$R$为空，$Q' = c d$和$S = c^{-1} d^{-1} x x$为空。手柄操作得到$e f e^{-1} f^{-1} c d c^{-1} d^{-1} x x$，因此所有配对都在块中。步骤5适用于$x x e f e^{-1} f^{-1} R$和$R = c d c^{-1} d^{-1}$，得到三个扭块以及$R$或$R^{-1}$。再用一次步骤5，得到五个扭块，即$N_5$。检验：该词有$V = 1$和$E = 5$，所以$\chi = 1 - 5 + 1 = -3 = 2 - 5$，且不可定向。
:::

::: solution exr:cw-klein-diagonal
给顶点$v_0, \ldots, v_3$编号。对角线$c$从$v_0$连到$v_2$。沿$a b \cdot a b^{-1}$剪开，得到三角形$a b c^{-1}$和$c a b^{-1}$。第二个三角形中$a$的指数与第一个相同，所以把它换成其逆$b a^{-1} c^{-1}$，并移到$a^{-1} c^{-1} b$。拼接$a \cdot b c^{-1}$和$a^{-1} \cdot c^{-1} b$，得到$b c^{-1} c^{-1} b$。把它移到$b b c^{-1} c^{-1}$，并把字母$c$取逆。结果是$x x y y$，其中$x = b$和$y = c^{-1}$。由@prop:cw-sum-words，$K \cong X_{x x y y} \cong X_{x x} \# X_{y y} = \mathbb{R}P^2 \# \mathbb{R}P^2$。
:::

::: solution exr:cw-handle-crosscap
由@prop:cw-sum-words，该列表中曲面的连通和，其词由这些曲面的词拼接而成。循环移位表明，因子的顺序无关紧要。

1 和 2。首先，$T^2 \# N_h \cong T^2 \# \mathbb{R}P^2 \# N_{h-1}$。由 @prop:cw-three-crosscaps可知，这等于 $N_3 \# N_{h-1} \cong N_{h+2}$，其中 $N_0$表示该因子缺失。该证明中的步骤，在其余部分存在的情况下，产生三个扭块及其余部分或其逆，如 @thm:cw-classification证明的第 5 步所示。现在对 $g$进行归纳。情形 $g = 1$即上述命题。对于 $g \ge 2$、$M_g \# N_h \cong M_{g-1} \# (T^2 \# N_h) \cong M_{g-1} \# N_{h+2}$，它等于 $N_{2(g-1) + h + 2} = N_{2g + h}$（由归纳法得出）。第一部分对应情形 $h = 1$。

3. 拼接后的词含一个扭对，因此不可定向。它的欧拉示性数是$\chi(M_g) + \chi(N_h) - 2 = (2 - 2g) + (2 - h) - 2 = 2 - (2g + h)$。所以@thm:cw-classification再次得到$N_{2g+h}$。
:::

::: solution exr:cw-dehn1907
1. $x x H_g$和$x x y y H_g$各有一个顶点类，因为$x x$、$x x y y$和$H_g$各有一个顶点类。所以$\chi(x x H_g) = 1 - (1 + 2g) + 1 = 1 - 2g$和$\chi(x x y y H_g) = 1 - (2 + 2g) + 1 = -2g$。这两个词都不可定向。由@thm:cw-classification，它们分别是$N_{2g+1}$和$N_{2g+2}$。因此，若$h$是奇数，需要用第一种形式，取$g = (h - 1)/2$；若$h$是偶数，需要用第二种形式，取$g = (h - 2)/2$。没有其他形式能得到$N_h$，因为这些形式的$\chi$不同。
2. 每个词只有一个顶点，所以所有字母都是生成元。这两个群是$\langle x, c_i, d_i \mid x^2 \prod [c_i, d_i] \rangle$和$\langle x, y, c_i, d_i \mid x^2 y^2 \prod [c_i, d_i] \rangle$。阿贝尔化中交换子为零，关系变为$2x = 0$和$2(x + y) = 0$。以$x + y$、$y$、$c_i$、$d_i$为基，阿贝尔化分别为$\mathbb{Z}^{2g} \oplus \mathbb{Z}/2$和$\mathbb{Z}^{2g+1} \oplus \mathbb{Z}/2$，正如@prop:cw-surface-groups所述。
3. 由@prop:cw-sum-words，得$X_{x x y y H_g} \cong X_{x x y y} \# X_{H_g}$。由@lem:cw-twisted，得$X_{x x y y} \cong K$，如同@fig:cw-normal-form前一段所述。所以该曲面是$K \# M_g$。
:::

::: solution exr:cw-brahana1921
1. 假设选取了三角形$T_1, \ldots, T_j$与$j < F$。若没有其他三角形与它们共享字母，则$X_W$是两个非空闭集的不交并，如同@lem:cw-one-polygon的证明所示。因此，必有某个三角形与它们共享字母，且它是$T_{j+1}$。
2. 由@lem:cw-cut-paste，将$T_{j+1}$沿一个公共字母粘贴到$T_1, \ldots, T_j$的词上。如果该字母在两个词中的指数相同，先把$T_{j+1}$换成它的逆。每次粘贴去掉两条边、增加三条边，所以长度增加$1$。经过$F - 1$次粘贴后，长度为$3 + F - 1 = F + 2$。
3. 粘贴既不改变空间，也不改变顶点的粘合方式，所以$V$保持不变。新词有$E - (F - 1)$个字母和一个多边形。因此它的欧拉示性数是$V - (E - F + 1) + 1 = V - E + F = \chi(W)$。
4. 这里$F = 14$，所以词的长度为$16$，共有$8$个字母。由$V = 7$得到$\chi = 7 - 8 + 1 = 0$。该曲面是环面。
:::
