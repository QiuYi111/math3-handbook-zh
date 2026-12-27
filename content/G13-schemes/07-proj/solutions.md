---
title: 答案与解法
---

## 自我检测

::: answer chk:prj-opening
1. $(6 : 4 : 3)$和$(2 : -3)$。
2. 化简结果相等，当且仅当在$\mathbb{F}_p$中有$15 \cdot 1 = 0$，因此对$p = 3$和$p = 5$而言。
3. 第一个是$x_1 \ne 0$上的函数。第二个的次数不同，所以它不是任何非空开集上的函数。第三个是$x_0x_1 \ne 0$上的函数。
4. $4(1 + 1 + 2 + 2 + 4) = 40$.
:::

::: answer chk:prj-proj
1. $S_{(x)} = k[y/x^2]$和$S_{(y)} = k[x^2/y]$。第二个不是$k[x/y]$，因为$x/y$的次数是$-1$。
2. 在$S_x$中有$xy = 0$，所以$y = 0$。因此$S_{(x)} = \mathbb{Z}$，同理$S_{(y)} = \mathbb{Z}$。交集是$D_+(xy) = \emptyset$。因此该方案是$\operatorname{Spec}\mathbb{Z}$的两个不相交副本。
3. 分数$a^d/f^n$对每个$a \in S_n$的次数都是$0$。当$d = 0$时，它是$1/f^n$，并且不提供关于$a$的任何信息。当$d \ge 1$时，每个$\mathfrak{p} \in D_+(f)$也都是$\operatorname{Proj}$中的一个点，因为$f \in S_+$。
4. 两者都是$\operatorname{Spec} A$。我们有$\operatorname{Proj} S_\bullet = D_+(x)$，其环为$S_{(x)} = A$。在$T_\bullet$中，理想$T_+$是$(x^2, x^3)$，并且$D_+(x^2) = D_+(x^3)$。因此$\operatorname{Proj} T_\bullet = D_+(x^2)$，其环为$A$。包含映射$T_\bullet \to S_\bullet$给出同构。
:::

::: answer chk:prj-examples
1. 这个理想是饱和的。若$z^Na \in (x^2, xy)$，则$a \in (x^2, xy)$，因为$z$不出现在生成元中。因此，该理想与$(x)$在$\mathbb{P}^2$中定义了不同的子方案。在点$(0 : 0 : 1)$处，前者有一个幂零函数。在@ex:prj-two-ideals中没有变量$z$，差别出现在原点，即在$\operatorname{Proj}$之外。
2. 理想$I$满足：对某个$N$，有$S_+^N \subseteq I$。空子方案由理想$S_\bullet$定义，而$I^{\mathrm{sat}} = S_\bullet$表示$1 \in I^{\mathrm{sat}}$。
3. 理想$(\ell_1\ell_2)$。它是饱和的，因为$x^Na$和$y^Na$都能被$\ell_1\ell_2$整除，当且仅当$a$能被整除。在每块$D_+(\ell)$上，它给出两个点的理想，或其中一个点的理想。
4. 它是$\mathbb{P}^n_A$。出现的次数是$d$的倍数，而$S_\bullet^{(d)}$是所有变量都在次数$1$上的多项式环。使用@prop:prj-veronese。
:::

::: answer chk:prj-functorial
1. 它是$(s : t) \mapsto (s^2 : st : t^2)$，其中$U = \mathbb{P}^1_k$，因为除了$(s, t)$之外没有齐次素理想包含$s^2$和$t^2$。像是$V_+(x_0x_2 - x_1^2)$，因为核由这个形式生成。
2. 在$2$上，形式是$(x + y)^2$；在$5$上，形式是$x^2$。两个纤维都是带幂零函数的一个点，其环为$\mathbb{F}_p[u]/(u^2)$。在$3$上，形式是$x^2 + y^2$，它是不可约的，纤维是剩余域为$\mathbb{F}_9$的一个点。在$11$上，有$5 = 4^2$，纤维是$(4 : 1)$和$(-4 : 1)$这两个点。
3. $S_0 = \mathbb{Z}$。在$2$上，分次环是$\mathbb{F}_2[x, y]$，纤维是$\mathbb{P}^1_{\mathbb{F}_2}$。在所有其他素数和$(0)$上，数$2$是可逆元，所以$x = y = 0$，纤维为空。
4. 在每条过$(0 : 0 : 1)$的直线上，投影值恒定，不同直线的值不同。在直线$\mathbb{P}^1_k$上，延拓部分在中心处的值与其余部分相同，因为$\mathbb{P}^1_k$ 是分离的。因此中心处会有两个不同的值。
:::

::: answer chk:prj-proper
1. 在$\mathbb{Z}_{(2)}$上，除以$6$，它的最小取值是$1$：$(2/3 : 1 : 5/3)$。在$\mathbb{Z}_{(3)}$上，最小取值是$0$，而$(4 : 6 : 10)$本身就是提升。向量$(2 : 3 : 5)$在两个环上都是本原的。
2. 该矩阵是对角矩阵，对角元为$t$和$1$，所以$J_1 = (t)$。在$I$中有$x \cdot t$和$y \cdot t$。对$y$取模后，理想$I$在$k[t][x]$中变为$(tx)$，因此在$(t)$之外没有$c \in k[t]$满足$cx^m \in I$。所以交集是$(t)$，像是点$t = 0$。
3. 它是$S_m$的商，且$S_m$由有限多个单项式生成。
4. 对于满足$b^2 - 4ac = 0$的点。在特征不等于$2$时，公共零点是该形式的二重零点，或该形式为$0$。在特征$2$时，后两个形式分别是$by$和$bx$。若$b \ne 0$，则它们没有公共零点。若$b = 0$，则$ax^2 + cy^2$在某个域扩张上有零点，因此纤维非空。这里$b^2 - 4ac = b^2$，所以答案相同。
:::

::: answer chk:prj-projective
1. 射影态射由@thm:prj-projective-proper可知是恰当的，而$\mathbb{A}^1_S \to S$在$S \ne \emptyset$时不是恰当的（@prop:vlc-finite-proper）。
2. 三、一个$2 \times 3$矩阵的$2 \times 2$阶子式。
3. 是的。复合映射$Z \to X \to \mathbb{P}^n_S$是一个闭浸入。
4. 不对。它是$\operatorname{Spec} k[x] = \mathbb{A}^1_k$，在$S_0 = k[x]$上是射影的，但在$k$上不是恰当的。在@cor:prj-projective-affine中，同态$A \to S_0$必须是满射。
:::

::: answer chk:prj-blow-up
1. 对于$f = x^2$而言，该部分是$k[x, y, y^2/x^2] = k[x, y, w]/(wx^2 - y^2)$。$E$的理想是$(x^2)$，且它留下$k[x, y, w]/(x^2, y^2)$。另一部分与之相同，只是将$x$和$y$互换。$wx^2 - y^2$的导数$2wx$、$-2y$、$x^2$都在直线$x = y = 0$上是$0$的。因此，每部分沿一条线都是奇异的。
2. 第一个是空集，因为理想是 $0$ 和 $A[It] = A$。第二个是 $X$，因为理想是 $A$ 和 $\operatorname{Proj} A[t] = \operatorname{Spec} A$。
3. 当$y = xt$时，方程为$x^2(t^2 - x) = 0$，严格变换是抛物线$x = t^2$。当$x = sy$时，方程为$y^2(1 - s^3y) = 0$，严格变换是$s^3y = 1$。它不经过$E$这一部分。
4. 爆破之前，$x = 5$、$x = 10$和$x = 30$经过该点，而$x = 6$没有。爆破之后，$c/5$模$5$的值为$1$、$2$和$1$。因此$x = 5$和$x = 30$仍然相交，因为$30 \equiv 5$模$25$，而$x = 10$与它们分离。
:::

::: answer chk:prj-chow
1. 它是准射影的，作为$\mathbb{P}^1_k$的一个开部分。它是$\mathbb{A}^1_k$，这不是紧致的，因此不是射影的。
2. $U = X$. 这个态射$U \to X$是恰当的，因为$U$是恰当的，且$X$在$k$上是分离的。所以$U$是闭的、开的且非空的。
3. $X' = X$和$\pi = \mathrm{id}$，且$U = X$。
4. 第二个。在$p_2$处，$L_1$也分解为$M_2$和族$L_2$中的一条直线，因此$\deg L_1 = \deg M_2 + \deg L_2$。这并不矛盾。利用丰沛线丛（第九章）可以证明，这个概形是射影的。
:::

::: answer chk:prj-computing
1. $d = 5$给出$z = (0, -6, 20)$。最大公约数是$2$，且第一个非零项为负，因此$g = -2$。结果是$(0 : 3 : -10)$。
2. 由于$x^2 \in I$，我们有$(I : x^\infty) = k[x, y]$。由于$yx \in I$和$I \subseteq (x)$，我们有$(I : y^\infty) = (x)$。交集是$(x)$。
3. 它给出了基$\{1\}$。每个包含$x^3$和$y^5$的齐次素理想都包含$S_+$，因此该子概形是空集。
4. 对于任意情况均不成立。理想$I$和$S_+I$对每一个$I$都有相同的饱和度，因为$S_+^Na \subseteq I$蕴含$S_+^{N + 1}a \subseteq S_+I$。
:::

## 练习题

::: solution exr:prj-clear
我们乘以 $12$ 得到 $(9 : 10 : 12)$，其最大公约数为 $1$。一个坐标变为 $0$ 模 $2$，$3$ 和 $5$。约简结果为 $(1 : 0 : 0)$ 模 $2$，$(0 : 1 : 0)$ 模 $3$ 和 $(4 : 0 : 2) = (2 : 0 : 1)$ 模 $5$。
:::

::: solution exr:prj-point
理想$S_+ = (x)$由$x$生成，因此$\operatorname{Proj} S_\bullet = D_+(x)$。在$k[x]$中，$k[x, x^{-1}]$中次数为$0$的元素是常数。所以$\operatorname{Proj} k[x] = \operatorname{Spec} k$，一个点。在$k[x]/(x^2)$中，元素$x$是幂零的，因此$D_+(x) = \emptyset$且$\operatorname{Proj} k[x]/(x^2) = \emptyset$。
:::

::: solution exr:prj-conic-pieces
在$D_+(x)$上设$a = y/x$。则$z/x = a^2$，且该环是$A[a]$。在$D_+(z)$上设$b = y/z$。该环是$A[b]$，具有$x/z = b^2$。在$D_+(y)$上我们有$(x/y)(z/y) = 1$，所以由$c = x/y$可知，该环是$A[c, c^{-1}]$。

一个包含$x$和$z$的齐次素理想也包含$y^2$，因此$D_+(x)$和$D_+(z)$覆盖了$C$。我们有$c = 1/a = b$。因此$D_+(y)$是第一行的$a \ne 0$部分与第二行的$b \ne 0$部分，它通过$b = 1/a$粘合。这就是$\mathbb{P}^1_A$。
:::

::: solution exr:prj-irrelevant
这里 $S_+ = (x, y)$，而 $\operatorname{Proj}$中的点是不包含 $S_+$的齐次素理想。一个包含 $(x, y)$的齐次素理想 $\mathfrak{p}$等于它本身，因为 $(x, y)$是极大理想。它是齐次且素的，因为商环是 $k$。

对于$A[x, y]$，包含$S_+$的齐次理想$\mathfrak{p}$都具有形式$\mathfrak{a} \oplus S_+$，其中理想$\mathfrak{a} = \mathfrak{p} \cap A$。商环是$A/\mathfrak{a}$。因此被排除的理想是$\mathfrak{a} \oplus S_+$，其中$\mathfrak{a}$是$A$的素理想。它们构成$\mathbb{A}^2_A$中的闭集$V(S_+) \cong \operatorname{Spec} A$，即$\operatorname{Spec} A$的每个点上的原点。
:::

::: solution exr:prj-intersection
1. 对于素理想$\mathfrak{p}$，$fg \notin \mathfrak{p}$成立当且仅当$f \notin \mathfrak{p}$且$g \notin \mathfrak{p}$。
2. 如果$\mathfrak{p}$包含$f$和$g$，那么它也包含$f + g$。这是关于补集的断言。在$k[x, y]$中取$f = x$和$g = y$时，它们的并集是整个$\mathbb{P}^1_k$，而$D_+(x + y)$只漏掉了点$(1 : -1)$。
:::

::: solution exr:prj-empty
若$S_+$的所有元素都是幂零的，那么每个素理想都包含$S_+$，从而$\operatorname{Proj} S_\bullet$是空集。反之，设它是空集，并设$g \in S_+$是齐次的。那么$V_+(0) = \emptyset \subseteq V_+(g)$，于是由@lem:prj-radical和$I = 0$得到$g^N = 0$。$S_+$的一般元素是$S_+$中有限个齐次元素的和。这些齐次元素都是幂零的，它们的和也是幂零的。

例如，取$S_\bullet = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$，其中所有$x_i$的次数都是$1$。每个$x_i$都是幂零元，因此$S_+$中的每个元素也都是幂零元。但对所有$N$都有$x_1x_2 \cdots x_N \ne 0$，所以$S_+^N \ne 0$。
:::

::: solution exr:prj-p112
设$u, v, w$的次数为$1, 1, 2$。两片$D_+(u) = \operatorname{Spec} k[v/u, w/u^2]$和$D_+(v)$都是平面。在每个平面的闭点处，$\mathfrak{m}/\mathfrak{m}^2$的维数为$2$。这些片之外唯一的点是$q = (0 : 0 : 1)$。

它位于$D_+(w)$中，其环是$B = k[a, b, c]/(ac - b^2)$，其中$a = u^2/w$、$b = uv/w$和$c = v^2/w$（@prop:prj-weighted的证明）。在$q$处有$a = b = c = 0$，因此$\mathfrak{m}_q = (a, b, c)$。关系$ac - b^2$没有次数为$0$和$1$的项，所以$\mathfrak{m}_q/\mathfrak{m}_q^2$的基为$a, b, c$，维数为$3$。这里没有用到特征。
:::

::: solution exr:prj-saturate
我们有$I = xy \cdot (x, y) = S_+ \cdot (xy)$。因此$(xy) \subseteq I^{\mathrm{sat}}$。如果$x^Na$和$y^Na$在$I \subseteq (xy)$中，则$y$整除$x^Na$，且$x$整除$y^Na$。因此$x$和$y$整除$a$，且$a \in (xy)$。所以$I^{\mathrm{sat}} = (xy)$。在$I$中，只差一个因子而缺失的唯一形式是$xy$，次数为$2$；并且两个理想在所有次数$m \ge 3$上一致。该子概形是两个约化点$(0 : 1)$和$(1 : 0)$。
:::

::: solution exr:prj-product
设$X \to \mathbb{P}^m_S$和$Y \to \mathbb{P}^n_S$为闭浸入。其复合
$$ X \times_S Y \to \mathbb{P}^m_S \times_S Y \to \mathbb{P}^m_S \times_S \mathbb{P}^n_S \xrightarrow{\ \sigma\ } \mathbb{P}^N_S $$
由两个闭浸入的基变换以及@prop:prj-segre的塞格雷嵌入组成。因此它是一个闭浸入。

在例子中，方程是$x_0x_1 = 0$。在乘积上，将它分别乘以$y_0^2$、$y_0y_1$和$y_1^2$。这得到$z_{00}z_{10} = 0$、$z_{00}z_{11} = 0$和$z_{01}z_{11} = 0$，以及$z_{00}z_{11} = z_{01}z_{10}$。这些正是合用的方程：在$x_i \ne 0$、$y_j \ne 0$上，三者之一是$x_0x_1y_j^2$，它给出$x_0x_1/x_i^2 = 0$。像是两条不相交直线$z_{00} = z_{01} = 0$和$z_{10} = z_{11} = 0$的并。
:::

::: solution exr:prj-segre-product
设$f \in S_1$和$g \in T_1$。$S_{(f)}$的每个元素都是$a/f^n$，其中$a \in S_n$。因此$S_{(f)}$是$S_0 \to S_1 \to S_2 \to \cdots$的直接极限，其中每个映射都是乘以$f$。同样，$T_{(g)}$是$T_n$的直接极限，每个映射都乘以$g$；$R_{(f \otimes g)}$是$S_n \otimes_A T_n$的直接极限，每个映射都乘以$f \otimes g$。张量积与直接极限可交换，并且对$(m, n)$的极限，只需考察配对$(n, n)$。因此
$$ S_{(f)} \otimes_A T_{(g)} \cong R_{(f \otimes g)} , \qquad \frac{a}{f^n} \otimes \frac{b}{g^n} \mapsto \frac{a \otimes b}{(f \otimes g)^n} . $$
这是一个环同构，且保持分数映射。

环$R_\bullet$是由$f \in S_1$和$g \in T_1$的乘积$f \otimes g$在$A$上生成的，因为$S_n$和$T_n$由次数为$1$的$n$次乘积生成。因此集合$D_+(f \otimes g)$覆盖$\operatorname{Proj} R_\bullet$。乘积$D_+(f) \times D_+(g)$覆盖纤维积。这些同构可以粘合：在另一对$f', g'$上，交集由两边分别对$f'/f \otimes 1$和$1 \otimes g'/g$取逆、以及对它们的乘积$(f' \otimes g')/(f \otimes g)$取逆给出。两个元素的乘积是单位元，当且仅当两者都是单位元。
:::

::: solution exr:prj-graph
设$X \to \mathbb{P}^n_k$为闭浸入。概形$Y$在$k$上分离，因此图$\Gamma_u : X \to X \times_k Y$是闭浸入（@prop:vlc-graph）。基变换$X \times_k Y \to \mathbb{P}^n_k \times_k Y = \mathbb{P}^n_Y$也是闭浸入。因此复合映射$X \to \mathbb{P}^n_Y$是闭浸入；连同到$Y$的投影，它给出$u$。我们只用了$Y$在$k$上分离这一点。同样的证明对每个基概形$S$都成立，只要用它代替$k$。
:::

::: solution exr:prj-p23
设$S_\bullet = A[x, y]$，次数为$2$和$3$，取$d = 6$。单项式$x^ay^b$的次数能被$6$整除，当且仅当$6 \mid 2a + 3b$。则$3 \mid a$且$2 \mid b$，其逆命题也成立。因此$S_\bullet^{(6)} = A[x^3, y^2]$，是两个变量的次数为$1$的多项式环。由@prop:prj-veronese得$\mathbb{P}_A(2, 3) \cong \operatorname{Proj} A[x^3, y^2] = \mathbb{P}^1_A$。
:::

::: solution exr:prj-finite
设$b_1, \dots, b_r$作为$A$-代数生成$B$。满同态$A[t_1, \dots, t_r] \to B$给出闭浸入$\operatorname{Spec} B \to \mathbb{A}^r_A = D_+(x_0) \subset \mathbb{P}^r_A$。因此$\operatorname{Spec} B$在$A$上拟射影。它是恰当的，因为$B$是有限的（@prop:vlc-finite-proper）。由@prop:prj-quasi-proper可知它是射影的。

*带方程。* 设$I$是由满足$F(1, b_1, \dots, b_r) = 0$的形式$F$生成的$A[x_0, \dots, x_r]$的理想。那么，$I_{(0)}$是$A[t_1, \dots, t_r] \to B$的核，因为$t_j = x_j/x_0$中的每个多项式都是$F/x_0^m$，其中$F$是一个形式。所以$Z = \operatorname{Proj} A[x_0, \dots, x_r]/I$的$D_+(x_0)$这一部分就是$\operatorname{Spec} B$。每个$b_j$在$A$上是整的，满足方程$b_j^m + c_1b_j^{m - 1} + \dots + c_m = 0$。因此
$$ x_j^m + c_1x_0x_j^{m - 1} + \dots + c_mx_0^m \in I . $$
任何包含$I$和$x_0$的齐次素理想，对所有$j$都包含$x_j^m$，因此也包含$S_+$。于是$Z$中没有满足$x_0 = 0$的点，并且$Z = \operatorname{Spec} B$。
:::

::: solution exr:prj-principal
该理想由一个元素生成，所以$\operatorname{Bl} = D_+(ft)$是$A[I/f]$的谱（@prop:prj-blow-up-pieces）。满足$a \in (f)$的分数$a/f$是$A$中元素的像。因此$A[I/f]$是$A \to A_f$的像。如果$f$不是零因子，这就是$A$。

在$A = k[x, y]/(xy)$中，$A \to A_x$的核由那些被$x$的某个幂消去的元素组成。这就是理想$(y)$。所以吹胀是$\operatorname{Spec} k[x]$，即这两条直线之一。另一条直线（其上$x = 0$）消失了。
:::

::: solution exr:prj-hilbert
1. 由@thm:prj-saturation的第3部分可知，$Z$的两个理想在所有充分大的次数上一致，因为$S_0 = k$是诺特的。所以商在那些次数上的维数一致，而这些维数决定了这个多项式。
2. *一个形式的维数多项式。* 对于次数为$d$的形式$F \ne 0$，乘以$F$是单射。所以当$n \ge d$时，$\dim (S_\bullet/(F))_n = (n + 1) - (n - d + 1) = d$。

*单射性。* 理想$(F)$是饱和的：如果$F$整除$x^Na$和$y^Na$，那么$F$整除$a$，因为$x^N$和$y^N$没有公因式。所以子概形决定了$(F)$，而$(F)$在相差$k^\times$中的一个因子的意义下决定了$F$。

*满射性。* 设$P_Z = d$，并设$I$是$Z$的饱和理想。当$I = 0$时，该多项式是$n + 1$，所以$I \ne 0$。设$F$为$I$中各形式的最大公因式。它是形式，因为形式的因式仍是形式。于是$I = F \cdot I'$，其中$I'$是齐次理想，其各形式没有公因式。我们证明$V_+(I')$是空集。在$D_+(y)$上，环是$k[u]$，其中$u = x/y$，而$I'_{(y)}$由多项式$G(u, 1)$生成，其中$G \in I'$遍历各形式。正次数的公因式会给出形式$G$的公因式。所以不存在这样的公因式，该理想是$k[u]$。在$D_+(x)$上，论证相同。

由@lem:prj-radical可知，$x$的某个幂和$y$的某个幂属于$I'$。所以当$N$足够大时，$x^NF$和$y^NF$属于$I$，并且$F \in I^{\mathrm{sat}} = I$。因此$I = (F)$。由第一步可知$\deg F = d$。
:::

::: solution exr:prj-chow
*计划。* 我们用有限多个仿射开集$U_i$覆盖$X$，并把每个开集闭包到某个射影空间里。在交集$U$上，所有这些嵌入同时有定义。概形$X'$是$U \to P$的图像的闭包，其中$P$是这些闭包的乘积。要点是：$X' \to P$是浸入。

*分块。* 这里所有概形在 $S$ 上都是有限型的，因此它们都是诺特概形，彼此之间的态射也都是拟紧的。这正是 @prop:fpr-image 所需的条件。概形 $X$ 可以用有限个非空仿射开集 $U_1, \dots, U_r$ 覆盖，使得 $U_i$ 映入一个仿射开集 $V_i \subseteq S$。由有限型条件，$U_i$ 是某个 $\mathbb{A}^{n_i}_{V_i}$ 的闭子概形，后者在 $\mathbb{P}^{n_i}_S$ 中是开集。所以 $U_i \to \mathbb{P}^{n_i}_S$ 是浸入。设 $P_i$ 是它的概形论像（@prop:fpr-image）。限制到开集 $\mathbb{A}^{n_i}_{V_i}$ 上，这个像正是 $U_i$ 本身，因此 $U_i$ 是 $P_i$ 的开子概形。概形 $P_i$ 是约化的，并且在 $S$ 上是射影的。

设$U = U_1 \cap \dots \cap U_r$。它是开集且非空，因为$X$是不可约的。设$P = P_1 \times_S \dots \times_S P_r$。由@exr:prj-product可知，它在$S$上是射影的。包含映射$U \to X$和各包含映射$U \to U_i \to P_i$给出一个态射$h : U \to X \times_S P$。设$X'$为它的概形论像，并带有投影$\pi : X' \to X$和$q : X' \to P$。因为$U$是整的，$X'$是约化的；又因为它是$U$的像的闭包，所以它是不可约的。因此$X'$是整的。

*态射$\pi$。* 投影$X \times_S P \to X$作为$P \to S$的基变换是射影的，并且$X'$在$X \times_S P$中是闭的。所以$\pi$是射影的。在$U$之上，概形$X'$是$U \to U \times_S P$的概形论像。这是态射$U \to P$的图像，是一个闭浸入，因为$P$在$S$上是分离的（@prop:vlc-graph）。所以$\pi^{-1}(U) \cong U$。$\pi$的像是闭的，因为$\pi$是真的，并且它包含稠密集$U$。所以$\pi$是满射。

*态射$q$。* 设$P_i^\circ \subseteq P$是$U_i$在投影$\mathrm{pr}_i : P \to P_i$下的原像。它是开集。设$X'_i = \pi^{-1}(U_i)$。在$X'_i$上，有两个到$P_i$的态射，即$\mathrm{pr}_i \circ q$以及$\pi$后接$U_i \subseteq P_i$。它们在稠密开集$U$上一致，概形$X'_i$是约化的，并且$P_i$在$S$上是分离的。所以它们相等（@prop:vlc-agree），并且$q(X'_i) \subseteq P_i^\circ$。$X'_i$覆盖$X'$，所以集合$W_i = q^{-1}(P_i^\circ) \supseteq X'_i$也覆盖$X'$。

设$g_i : P_i^\circ \to U_i \to X$为投影后接嵌入。在$W_i$上，态射$g_i \circ q$和$\pi$到$X$在$U$上一致。由于$X$在$S$上是分离的，因此二者相等。所以闭子方案$W_i$位于$X \times_S P_i^\circ$的子方案中，该子方案上投影到$X$与$g_i$一致。这正是交换因子后的$g_i$的图象。它在$X \times_S P_i^\circ$中是闭的，且其到$P_i^\circ$的投影是同构的。因此$W_i \to P_i^\circ$是一个闭浸入。

所以$q$是到$P$的开集$P_1^\circ \cup \dots \cup P_r^\circ$中的闭浸入，因此它是浸入。结合闭浸入$P \to \mathbb{P}^N_S$，我们得到$S$上的浸入$X' \to \mathbb{P}^N_S$（@prop:fpr-immersions第3部分，分别用于开浸入和闭浸入$P \to \mathbb{P}^N_S$）。它是拟紧的，因为$X'$是诺特的。所以$X'$在$S$上是拟射影的。

*恰当情形。* 若$X$在$S$上是恰当的，则$X'$也是恰当的，因为$\pi$是恰当的。由@prop:prj-quasi-proper可知，它在$S$上是射影的。
:::

::: solution exr:prj-compute
设 $\ell_0, \ell_1, \ell_2$ 是三个线性形式。对 $y_0, y_1, y_2$ 中次数为 $d$ 的形式 $G$，它在 $(s^3 : s^2t : st^2 : t^3)$ 处的拉回为 $G(\ell_0, \ell_1, \ell_2)$。把它看作 $s$ 与 $t$ 的多项式，这个拉回为 $0$ 当且仅当 $G(\ell_0, \ell_1, \ell_2) \in I$。事实上，模 $I$，每个单项式是 $x_0^ax_3^b$、 $x_0^ax_1x_3^b$、 $x_0^ax_2x_3^b$ 之一，而它们在 $s^it^j$ 下的像两两不同。 $I$ 中次数为 $d$ 的形式由三个生成元与次数为 $d - 2$ 的单项式的乘积张成。所以次数为 $d$ 的 $G$ 是 $\mathbb{F}_p$ 上一个线性映射的核。程序用一个矩阵来算。矩阵各行依次是这些乘积（每个乘积后面补零），然后是次数为 $d$ 的 $y_i$ 中单项式 $m$ 对应的形式 $m(\ell)$（每个形式后跟一个单位向量，记录 $m$）。阶梯形中前半部分为 $0$ 的行给出核。

```go file=examples/G13/proj/image.go region=image
// Image returns a basis of the forms G of degree d over F_p such that G(ls[0], ..., ls[r]) is in the ideal of the forms
// fs. The fs and the linear forms ls have n variables.
func Image(p, n int, fs, ls []Form, d int) []Form {
    basis, names := Monomials(n, d), Monomials(len(ls), d)
    // A row is the vector of a form of degree d in the x_i, followed by a vector in the monomials G.
    row := func(f Form) []int {
        v := make([]int, len(basis)+len(names))
        for i, m := range basis {
            v[i] = f[m]
        }
        return v
    }
    var rows [][]int
    for _, f := range fs {
        if d < degree(f) {
            continue
        }
        for _, m := range Monomials(n, d-degree(f)) {
            rows = append(rows, row(product(p, f, Form{m: 1})))
        }
    }
    for j, m := range names {
        g := Form{string(make([]byte, n)): 1}
        for i, e := range []byte(m) {
            for range e {
                g = product(p, g, ls[i])
            }
        }
        v := row(g)
        v[len(basis)+j] = 1
        rows = append(rows, v)
    }
    var out []Form
    for _, v := range echelon(p, rows) {
        if slices.ContainsFunc(v[:len(basis)], func(c int) bool { return c != 0 }) {
            continue
        }
        g := Form{}
        for j, c := range v[len(basis):] {
            if c != 0 {
                g[names[j]] = c
            }
        }
        out = append(out, g)
    }
    return out
}
```

在$p = 7$、$p = 11$和$p = 101$时结果相同：

| 中心 | 次数为$1$、$2$、$3$的形式 | 像的方程 | 在$\mathbb{P}^2(\mathbb{F}_p)$中的零点 | 来自$C(\mathbb{F}_p)$的点 |
|---|---|---|---|---|
| $(1 : 0 : 0 : 0)$ | $0$, $1$, $3$ | $y_0y_2 = y_1^2$ | $p + 1$ | $p$ |
| $(0 : 1 : 0 : 0)$ | $0$, $0$, $1$ | $y_0y_2^2 = y_1^3$ | $p + 1$ | $p + 1$ |
| $(1 : 0 : 0 : 1)$ | $0$, $0$, $1$ | $y_0y_1y_2 = y_0^3 - y_1^3$ | $p$ | $p$ |

手工计算：点$C$是$(s^3 : s^2t : st^2 : t^3)$。第一个中心在$C$上，其余点的像是满足$t \ne 0$的$(s^2 : st : t^2)$。闭包是一条圆锥曲线，并且还多一个点$(1 : 0 : 0)$。第二个中心在$(1 : 0 : 0 : 0)$处的切线上。像$(s^3 : st^2 : t^3)$在$(1 : 0 : 0)$处有一个尖点，映射是单射的。第三个中心在过$(1 : 0 : 0 : 0)$和$(0 : 0 : 0 : 1)$的直线上。这两个点有相同的像$(0 : 0 : 1)$，是一个节点，所以有$p$个点，而不是$p + 1$个。
:::

::: solution exr:prj-lean
真性在复合下保持不变，Mathlib 将其作为态射类`IsProper`的一个事实知道。第二个陈述用到的是：`Proj`在次数为$0$的那部分的谱上是真的。在 Mathlib 中，这是有限型的分次代数的一个实例。

```lean
import Mathlib.AlgebraicGeometry.ProjectiveSpectrum.Proper

open AlgebraicGeometry CategoryTheory

theorem isProper_of_closed_comp {X P S : Scheme} (i : X ⟶ P) (π : P ⟶ S)
    [IsClosedImmersion i] [IsProper π] : IsProper (i ≫ π) :=
  MorphismProperty.comp_mem _ i π inferInstance inferInstance

theorem isProper_closed_in_proj {σ A : Type*} [CommRing A] [SetLike σ A]
    [AddSubgroupClass σ A] (𝒜 : ℕ → σ) [GradedRing 𝒜] [Algebra.FiniteType (𝒜 0) A]
    {X : Scheme} (i : X ⟶ Proj 𝒜) [IsClosedImmersion i] :
    IsProper (i ≫ Proj.toSpecZero 𝒜) :=
  isProper_of_closed_comp i (Proj.toSpecZero 𝒜)
```
:::
