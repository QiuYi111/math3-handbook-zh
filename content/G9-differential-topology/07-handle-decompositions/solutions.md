---
title: 答案与解法
---

## 自我检查

::: answer chk:hndl-opening
1. 一个圆盘接两条并排的平直条带，有三个边界圆。所以需要三个盖子。所得曲面是一个球面，$\chi = 1 - 2 + 3 = 2$。
2. 一条边。沿着它走的一根线经过条带的所有四条边后才回来。
3. 把角磨圆后，对每个$\lambda$，它都是一个球$D^n$。各个砖块只在粘合的边界部分上不同。
4. 两者都有一块圆盘和一条带状物，所以$\chi = 1 - 1 = 0$。
:::

::: answer chk:hndl-handles
1. 指标为$1$时，附着球是$S^0$，带球是$S^2$；指标为$2$时，附着球是$S^1$，带球是$S^1$；指标为$3$时，附着球是$S^2$，带球是$S^0$。
2. 那个命题沿整个边界分支粘合。一条条带的两端是边界圆上的区间，在这些区间的端点处，所得结果起初带有角。
3. 角度$3\pi/2$：从$W$的侧面算起是半圈，从砖块算起是四分之一圈。
4. 第二步和第三步。第二步中，场必须从内侧穿过磨圆的角到外侧，为此要用到$\eta s > 0$和$\eta t > 0$。第三步中，离开柄的流线不得返回。
5. 两个。根据@prop:hndl-isotopy的第3部分，标架对应映射$S^1 \to \mathrm{O}(1) = \{ \pm 1 \}$的同伦类。它们给出相同的结果，因为$D^1$的反射$y \mapsto -y$可以延拓到砖块上。
:::

::: answer chk:hndl-morse
1. 在乘积的侧$|\mathbf{x}|^2 = \varepsilon$上有$f = c - \varepsilon + |\mathbf{y}|^2$。当$\mathbf{y} \neq \mathbf{0}$时，这大于$c - \varepsilon$，所以只有附着球位于水平$c - \varepsilon$上。由@eq:hndl-morse-level，有了这个因子，整个侧$|x| = 1$都位于这一水平上。
2. 一个$n$-柄。水平集的一个分支是一个小球面$S^{n-1}$，它缩成一点并消失。
3. 根据定义，它是一个乘积，$W \cong V \times [0, 1]$。
4. 是的。柄按临界值的次序出现，而两个Morse函数的临界点次序可以不同。@thm:hndl-rearrangement把临界点按指标排好序。
:::

::: answer chk:hndl-order
1. 在于维数计算。对$\mu = \lambda + 1$，附着球与带球的维数之和为$\dim N$。横截映射不会避开带球，而是与它相交于有限个点。
2. 盖子变成圆盘，圆盘变成盖子，条带仍是条带。曲面不变，所以条带仍带半扭转。我们得到同样形式的分解。
3. 因为$W$连通，1-柄必须把球与领圈$V \times [0, 1]$连起来。所以$V$连通，并且由@ex:hndl-ball-pair得$W \cong V \times [0, 1]$。
4. 不对。@prop:hndl-function的函数在闭流形上有最大值，所以至少有一个3-柄。
:::

::: answer chk:hndl-complex
1. 每条半扭转的条带上，盖子沿同一方向经过两次。所以取合适的定向时有$D_1 = 0$和$D_2 = \begin{pmatrix} 2 \\ 2 \end{pmatrix}$。从而$H_0 = \mathbb{Z}$，$H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$，$H_2 = 0$。
2. 交叉点处的符号需要附着球的定向和带球法空间的定向。这两个定向都由核的定向给出。
3. 转置。由@eq:hndl-dual-matrix，$D_2^* = (-1)^{\lambda+1} D_2^{\mathsf{T}} = D_2^{\mathsf{T}}$。
4. $H_2(W) = \mathbb{Z}$，并且由@eq:hndl-duality，$H_1(W, \partial W) \cong H^3(W) = 0$，因为$W$没有指标为$3$的柄，且$H_2(W)$是自由群。
5. 不行。它的欧拉示性数是$2 + 3 = 5$，而由@eq:hndl-euler-boundary，边界的欧拉示性数是偶数。
:::

::: answer chk:hndl-slides
1. 它是扭转的。除了自身路线的扭转，它还多绕了$h_j$的半扭转一次。
2. $D_\lambda' D_{\lambda+1}' = D_\lambda P P^{-1} D_{\lambda+1} = D_\lambda D_{\lambda+1} = 0$.
3. 于是$v$和$w$在@eq:hndl-finger-chart中各自至少有一个非零坐标。我们可以沿弧转动标架，使$v$的一个方向和$w$的一个方向改变符号。行列式的符号不变，而球面$S_i$以相反的定向到达$B_j$。
4. $D_1$新增一列零，因为新1-柄的两端位于同一个0-柄分支上。$D_2$新增一行和一列，交点处为$\pm 1$，其余为$0$。$D_3$新增一行，并因$D_2D_3 = 0$而为$0$。
:::

::: answer chk:hndl-surfaces
1. 按@fig:hndl-surface-edges的规则沿边走。有两个边界圆，所以一个盖子不够。用两个盖子时$\chi = 1 - 2 + 2 = 1$，所得曲面是$\mathbb{R}P^2$。
2. 由@lem:hndl-three-bands，每个环面相当于两个射影平面。所以它是$\#^5 \, \mathbb{R}P^2$，且$\chi = -3$。
3. 当所有条带都是平直条带时。如果没有任何条带$b$的两端落在环带不同的两个边界圆上，那么$\partial A$将至少有两个分支。
4. 不是。滑动是带条带的圆盘到自身的微分同胚，边界圆的个数是不变量。
:::

::: answer chk:hndl-low
1. 该函数给出一个0-柄和一个3-柄，所以是两个球，亏格$0$。指标$1$和$2$的标准对给出亏格$1$。
2. 两个圆盘被一根管子替代。如果管子保持定向，结果是环面；如果不保持，结果是克莱因瓶。
3. $\det \begin{pmatrix} 2 & 1 \\ 1 & 3 \end{pmatrix} = 5$，而有一个元素为$1$的矩阵，其余核是循环群。所以这个群是$\mathbb{Z}/5$。
4. 行列式是$0$，因为$H_1(S^2 \times S^1) = \mathbb{Z}$是无穷的。
5. 由@eq:hndl-slide-form，它是$\begin{pmatrix} \pm 2 & 1 \\ 1 & 0 \end{pmatrix}$。移动的那个分支的标架现在是$\pm 2$。
:::

::: answer chk:hndl-computing
1. 我们有$D_2 = 3 \cdot (1, 2)^{\mathsf{T}}$，而$(1, 2)$是$\mathbb{Z}^2$的一个基的成员。所以$H_1 = \mathbb{Z}/3 \oplus \mathbb{Z}$，并且$h_1 + 2h_2$生成有限部分。
2. $g_2$行。它变为$2$行减去$1$行。
3. 我们不知道。该元素带符号地计算交叉数。可能有三个交叉，符号为$+$、$+$、$-$，而标准对只有一个交叉。第九章在某些条件下消去多余的交叉。
:::

::: answer chk:hndl-g18-link
1. 4维流形是边界连通和$W_L \natural W_{L'}$，所以新的边界是$\partial W_L \# \partial W_{L'}$。链接矩阵的对角块是$Q_L$和$Q_{L'}$，其余全为$0$，因为彼此分离的纽结不相链。
:::

## 练习题

::: solution exr:hndl-annulus-mobius
1. 带一条平直条带的圆盘是环带，带一条扭转条带的圆盘是莫比乌斯带。我们需要一个0-柄，没有第二个柄就只得到圆盘。所以两个柄是最少的。
2. 相对于一个圆$V$，环带是$V$的领圈，不需要柄。设$V$由这两个圆组成。由@eq:hndl-euler，$0 = c_0 - c_1 + c_2$。环带在$V$之外没有边界分支，所以它上面的函数在内部有最大值，从而$c_2 \geq 1$。于是$c_1 \geq 1$。一个1-柄和一个2-柄就够了：把第1部分的分解上下翻转（@prop:hndl-dual）。条带连接两个领圈，盖子封住洞。
:::

::: solution exr:hndl-extreme-index
指标为$0$时，附着球为空，带球是整个球面$S^{n-1}$，即一个新球的边界。当$n \geq 2$时，上边界多一个新分支。

对于索引$n$，附着球是$S^{n-1}$，带球为空。柄覆盖了上边界的一个整体分量，该分量消失。

当$n = 1$时，球面$S^0$由两个点组成，所以有两个分支出现或消失。
:::

::: solution exr:hndl-count
1. 奇维闭流形有$\chi = 0$（@prop:pdual-odd-euler）。所以$1 - 5 + c_2 - 1 = 0$，$c_2 = 5$。
2. $\chi = 1 + b + 1 = b + 2$。没有两个指标相差$1$，所以所有映射$d$都为$0$。这些群依次为$\mathbb{Z}$，$0$，$\mathbb{Z}^b$，$0$，$\mathbb{Z}$。
3. 由@thm:hndl-boundary-operator$H_\lambda$是$\mathbb{Z}^{c_\lambda}$的一个子群的商群，所以$c_\lambda$至少等于$H_\lambda$的秩。这些秩分别是$1$、$2g$、$1$。因此至少有$2g + 2$个柄，一个带有$2g$条带的盘加上盖板具有这样的数量。
:::

::: solution exr:hndl-dual-projective
1. 对偶分解再次包含每个索引的一个柄。其条带有一个半转，因为该表面是 $\mathbb{R}P^2$。因此由 @ex:hndl-projective-plane $D_1^* = (0)$ 和 $D_2^* = (\pm 2)$。
2. 当$n = 2$时，公式会给出$D_2^* = -D_1^{\mathsf{T}} = (0)$和$D_1^* = D_2^{\mathsf{T}} = (\pm 2)$。两者都不成立。@eq:hndl-dual-matrix的证明借助$W$的定向，确定对偶柄核心的定向；而$\mathbb{R}P^2$没有定向。系数取在$\mathbb{Z}/2$中时不需要定向，此时四个矩阵都是$0$。
:::

::: solution exr:hndl-sphere-product
1. 将每个球体切成两个圆盘，$S^p = D_-^p \cup D_+^p$和$S^q = D_-^q \cup D_+^q$。零件$D_-^p \times D_-^q$是一个球体，即0柄。

   片段$D_+^p \times D_-^q$是一个$p$柄。它的附着球面是$\partial D_-^p \times 0$。完成这一步后，我们得到$S^p \times D_-^q$，其边界是$S^p \times \partial D_-^q$。片段$D_-^p \times D_+^q$是一个$q$柄，沿$D_-^p \times \partial D_+^q$附着，它的附着球面是$0 \times \partial D_-^q$。最后一片$D_+^p \times D_+^q$沿整个边界附着，所以它是一个$(p+q)$柄。

   这两个附着球面都位于$S^{p+q-1} = \partial(D_-^p \times D_-^q)$中。它们分别是$\mathbb{R}^p \times \mathbb{R}^q$两个因子中的球面$S^{p-1}$和$S^{q-1}$，分别是圆盘$D_-^p \times 0$和$0 \times D_-^q$的边界；这两个圆盘只在一点处横截相交。因此，这两个球面相互环绕一次，就像$p = q = 2$中霍普夫链环的两个圆环一样。

2. 设 $n = p + q$。流形 $S^p \times S^q$是闭合且可定向的。它也是连通的，并有一个 $n$-柄。因此 $H_n = \mathbb{Z}$是 $D_n$的核，且 $D_n = 0$。同样地，$D_1 = 0$：有一个 0-柄，且 $H_0 = \mathbb{Z}$。

   如果$\lambda$既不是$1$也不是$n$，那么$D_\lambda$仅在$\{ \lambda - 1, \lambda \} = \{ p, q \}$处可能不同于$0$。于是，索引为$\lambda - 1$的柄的带球与另一个柄的附着球不相交。设$q = p + 1$为例。索引为$p$的柄的带球位于$\operatorname{int} D_+^p \times \partial D_-^q$中，索引为$q$的柄的附着球位于$D_-^p \times \partial D_-^q$中。对于$p = q + 1$，交换这两个因子。

   同调是自由的，在度数$0$、$p$、$q$和$p + q$中各有一个生成元。对于$p = q$，这意味着$\mathbb{Z}^2$在度数$p$中。
:::

::: solution exr:hndl-torus-slope
1. 设$S$为曲线。数$p$与$q$互素，因此$(p, q)$是$\mathrm{GL}_2(\mathbb{Z})$中矩阵的一列。该矩阵给出一个将$S^1 \times 1$映射到$S$的微分同胚。因此，沿$S$割开的环面是一个圆环。2-柄用两个盘封闭其两端，所以$\partial W$是一个球面。
2. $W$有一个0柄、一个1柄和一个2柄。由@thm:svk-attach-cell$\pi_1(W) = \mathbb{Z}/p$可知。这是$\mathbb{Z}$在$p = 0$中的情形。矩阵为$D_1 = (0)$和$D_2 = (p)$。因此$H_2(W) = 0$适用于$p \geq 1$，而$H_2(W) = \mathbb{Z}$适用于$p = 0$。
3. 将一个3柄粘接到球体$\partial W$上。2柄与3柄共同构成一个第二个实心环面，其经线为$S$。通过@ex:hndl-lens-matrices可知，闭合流形是$S^3$对于$p = 1$，且是$L(p, q)$对于$p \geq 2$。对于$p = 0$，曲线$S$是$V$的经线，由@ex:tubn-solid-tori可得$S^2 \times S^1$。因此$W$是这个流形去掉一个开球后的部分。对于$S^3$，其余部分是一个球体，由@cor:tubn-disc-complement之后的注记可知。
:::

::: solution exr:hndl-surface-one-disc
将表面分解为圆盘、条带和盖子。设$\Gamma$为具有一个顶点对应每个圆盘、一个边对应每个条带的图。

*图是连通的。* 每个盖子都沿一个圆周粘合，所以去掉盖子后，曲面仍然连通。圆盘与条带的并集连通，当且仅当$\Gamma$连通。

*一步。* 如果圆盘有两个或更多个，那么因为$\Gamma$是连通的，必有某条条带$h$连接两个不同的圆盘$D_1$和$D_2$。把它们画出来：$D_1 \cup h \cup D_2$仍是一个圆盘。其他所有条带的端点都落在这个新圆盘的边界上，盖子保持不变。这样就少了一个圆盘和一条条带，而图仍然连通。经过有限步后，只剩下一个圆盘。

*由上文。* 现在把图倒过来看。盖子变成了圆盘，条带还是条带，而圆盘变成了盖子。按照同样的步骤，盖子的个数减少到一个。每一步都去掉一个盖子和一条条带，而圆盘的个数不变。
:::

::: solution exr:hndl-simply-connected
1. 若$\pi_1(\Sigma)$平凡，则$H_1(\Sigma) = 0$。设$\Sigma$是一个带$k \geq 1$条条带和一个盖子的圆盘。则$D_1 = 0$，且$D_2$有一列，含$k$个元素。当$k \geq 2$时，群$H_1 = \mathbb{Z}^k / D_2\mathbb{Z}$是无限的。当$k = 1$时，条带是扭转的，因为一个盖子就封闭了整个曲面。所以$H_1 = \mathbb{Z}/2$。因此$k = 0$，且$\Sigma$是$S^2$。在列表@eq:hndl-surface-list中，其余所有曲面都有$k \geq 1$。
2. 由@prop:hndl-one-zero-handle结合$V = \emptyset$和$V' = \partial F$可知，曲面$F$有一个分解，含一个0柄且不含2柄。设$c$为1柄的个数。由@lem:hndl-core可知，$F$同伦等价于一个顶点、带$c$条边的图，所以$\pi_1(F)$是含$c$个生成元的自由群。它平凡，故$c = 0$。因此$F$是一个0柄，也就是一个圆盘。
:::

::: solution exr:hndl-boundary-sum
设 $X = W \natural W'$。集合 $\operatorname{int} W$ 和 $\operatorname{int} W'$ 是 $\operatorname{int} X$ 中的不相交开集。具有紧支集的类的零延拓给出映射
$$ e \colon H^{2k}(W, \partial W) \to H^{2k}(X, \partial X) , \qquad e' \colon H^{2k}(W', \partial W') \to H^{2k}(X, \partial X) . $$

*它们构成一组基。* 由帽积$D(e(a)) = i_*D(a)$关于包含映射$i \colon W \to X$的自然性可知，对$e'$也同理。在同伦意义下，$X$由$W$和$W'$用一条弧连接而成。所以$H_{2k}(X) = H_{2k}(W) \oplus H_{2k}(W')$。由于$D$对这三个流形都是同构，$e \oplus e'$也是同构。

*乘积。* 我们有 $e(a) \smile e(b) = e(a \smile b)$，且 $e$保持定向类的值。所以 $Q_X(e(a), e(b)) = Q_W(a, b)$。类 $e(a)$ 和 $e'(a')$ 的支撑不相交，它们的乘积是 $0$。所以 $Q_X = Q_W \oplus Q_{W'}$。在 $\mathbb{R}$ 上，为每种形式选择一个对角矩阵，并计算符号：$\sigma(X) = \sigma(W) + \sigma(W')$。

*链环。* 把$L$和$L'$分别放进$S^3$中两个不相交的球里，并赋予相同的标架。那个0柄是$D^4 = D^4 \natural D^4$，$L$的柄和$L'$的柄附着在它的不同部分。所以这个链环给出$W_L \natural W_{L'}$。
:::

::: solution exr:hndl-free-group
1. 由@lem:hndl-core可知，$W$同伦等价于一个带$g$条弧的球。把球缩成一点，就得到一个由$g$个圆组成的楔和，其基本群是含$g$个生成元的自由群（@prop:svk-wedge）。
2. 群$\pi_1(T^2 \times [0, 1]) = \mathbb{Z}^2$是交换群，但不是循环群。自由群只有当生成元至多一个时才是交换的，而那时它也是循环群。所以厚环面被排除。对于闭三维流形$M$，群$H_3(M; \mathbb{Z}/2)$不是$0$。若是图的同伦型，则会得到$0$。
:::

::: solution exr:hndl-lens-sum
1. 设$W$为去掉一个开球后的$L(p, q)$，$W'$为去掉一个开球后的$L(p', q')$。取它们由@exr:hndl-torus-slope中指标为$0$、$1$、$2$的柄给出的分解。和为$M = W \cup (S^2 \times [0, 1]) \cup W'$。

   将球体切成两个圆盘，$S^2 = D_- \cup D_+$。部件$D_- \times [0, 1]$是一个1柄，连接$W$和$W'$。部件$D_+ \times [0, 1]$是一个球体，沿其整个边界附着，是一个3柄。两个0柄和连接的1柄构成一个球体（@ex:hndl-ball-pair）。$W$和$W'$的柄分别附着在它的边界的不同部分。

   我们有一个 0-柄，两个索引为 $1$的柄，两个索引为 $2$的柄，以及一个 3-柄。每个 2-柄的附着圈仅缠绕在其所属部分的 1-柄上。因此
   $$ D_1 = 0 , \qquad D_2 = \begin{pmatrix} p & 0 \\ 0 & p' \end{pmatrix} , \qquad D_3 = 0 , $$
   其中$D_3 = 0$，因为$M$是闭的且有向的。同调群为$\mathbb{Z}$，$\mathbb{Z}/p \oplus \mathbb{Z}/p'$，$0$，$\mathbb{Z}$。

2. 设$h_1, h_2$为2柄，$g_1, g_2$为1柄。一个可能的列表如下，`TestSum`在`examples/G9/handles`中重复了它：

   | 幻灯片 | 次数 | 操作后的矩阵 |
   | --- | --- | --- |
   | 用$h_2$替换$h_1$ | $1$ | $\begin{pmatrix} 2 & 2 \\ 0 & 3 \end{pmatrix}$ |
   | 用$g_1$替换$g_2$ | $1$ | $\begin{pmatrix} 2 & 2 \\ -2 & 1 \end{pmatrix}$ |
   | 用$h_1$替换$h_2$ | $2$ | $\begin{pmatrix} 6 & 2 \\ 0 & 1 \end{pmatrix}$ |
   | 用$g_2$替换$g_1$ | $2$ | $\begin{pmatrix} 6 & 0 \\ 0 & 1 \end{pmatrix}$ |

   所以$H_1(M) = \mathbb{Z}/6$，且$M$与$L(6, 1)$的同调群相同。

3. 不是。由@thm:svk-attach-cell可知，$\pi_1(M)$有两个生成元$a$和$b$，以及关系$a^2 = b^3 = 1$。规则$a \mapsto (1\,2)$、$b \mapsto (1\,2\,3)$定义了一个到对称群$S_3$的同态。所以$\pi_1(M)$不是交换的，而$\pi_1(L(6, 1)) = \mathbb{Z}/6$是交换的。
:::

::: solution exr:hndl-heegaard-genus
1. 取@prop:hndl-heegaard证明中的分解及其组成部分$H_1$和$H_2$，包含$g$个索引为$1$的柄和$g'$个索引为$2$的柄。由@eq:hndl-euler-boundary结合$n = 3$
   $$ \chi(\Sigma) = 2\chi(H_1) = 2(1 - g) , \qquad \chi(\Sigma) = 2\chi(H_2) = 2(1 - g') . $$
   所以$g = g'$和$\chi(M) = 1 - g + g' - 1 = 0$。这个计数不使用定向。

2. 从$\Sigma$看，柄体$H_2$由具有指标$2$和$3$的柄组成。因此，在同伦意义下，$M$是在$H_1$上粘接维数为$2$和$3$的胞腔得到的。由@thm:svk-attach-cell和@prop:svk-higher-cells可知，$\pi_1(M)$是自由群$\pi_1(H_1)$的商，该自由群有$g$个生成元（@exr:hndl-free-group）。因此，这些生成元的像生成$\pi_1(M)$。对$T^3$，该群是$\mathbb{Z}^3$，它的商群$(\mathbb{Z}/2)^3$不能用少于三个生成元生成。

3. 在$T^3 = \mathbb{R}^3/\mathbb{Z}^3$上取$f(x, y, z) = \cos 2\pi x + \cos 2\pi y + \cos 2\pi z$。临界点的所有坐标都在$\{ 0, \frac12 \}$中。它们是非退化的，索引是坐标$0$的个数。因此，一个索引为$0$的点的值是$-3$，三个索引为$1$的点的值是$-1$，三个索引为$2$的点的值是$1$，一个索引为$3$的点的值是$3$。由@thm:hndl-morse可知，$\{ f \leq 0 \}$是一个带有三个1-柄的球面，且是可定向的。因此它是由@ex:hndl-solid构成的$V_3$。平移$(\frac12, \frac12, \frac12)$会改变$f$的符号，并将其与$\{ f \geq 0 \}$交换。因此，该表面$f = 0$给出了亏格为$3$的分裂。
:::

::: solution exr:hndl-hopf-attaching
1. 小球是$\{ |z_0|^2 + |z_1|^2 < \delta |z_2|^2 \}$。在$W$上，配对$(z_0, z_1)$不是$0$。所以$([z_0, z_1, z_2], t) \mapsto [z_0, z_1, (1 - t)z_2]$是$W$到直线$z_2 = 0$的变形收缩。4柄是坐标为$(z_0/z_2, z_1/z_2)$的球，其边界是围绕$0$的球面$S^3$。这个收缩将该球面上的点$(z_0, z_1)$映射到$[z_0, z_1]$。
2. 我们有$\varphi_1(z, y) = z \cdot (\sqrt{1 - r^2|y|^2}, \, ry)$。因此，对固定的$y$，这条曲线是乘以$z \in S^1$中数的轨道，并且$h$在它上面取常数值$[\sqrt{1 - r^2|y|^2}, \, ry]$。由@ex:hndl-unknot-framings可知，纤维$y = 0$和$y = 1$的环绕数为$1$。$\mathbb{C}P^1$中两个不同点的有序对构成一个连通空间。如果这样的点对沿一条路径移动，两条纤维随之移动且不相交，环绕数保持不变。因此，任意两条纤维的环绕数都是1。
3. 假设$h$同伦于常值映射。那么$h$延拓为映射$D^4 \to \mathbb{C}P^1$。它与收缩映射$W \to \mathbb{C}P^1$合起来给出一个收缩映射$r \colon \mathbb{C}P^2 \to \mathbb{C}P^1$。设$x$是$H^2(\mathbb{C}P^2)$的一个生成元，$x'$是它在$\mathbb{C}P^1$上的限制。限制映射$H^2(\mathbb{C}P^2) \to H^2(\mathbb{C}P^1)$是同构，因为$\mathbb{C}P^2$只多出一个维数为$4$的胞腔。所以$x = r^*x'$和$x \smile x = r^*(x' \smile x') = 0$，因为$H^4(\mathbb{C}P^1) = 0$。但$x \smile x$生成$H^4(\mathbb{C}P^2)$（@thm:cup-projective）。这导致矛盾。
:::

::: solution exr:hndl-surgery-product
1. 球$D^{p+q+1}$是把$D^{p+1} \times D^q$的角磨圆后得到的（@ex:tubn-disc-product）。因此
   $$ S^{p+q} = (S^p \times D^q) \cup (D^{p+1} \times S^{q-1}) , $$
   第一部分是$S^p$的标准管。手术把它去掉，再沿$S^p \times S^{q-1}$用恒等映射粘入一个$D^{p+1} \times S^{q-1}$的副本。把两个$D^{p+1}$沿$S^p$用恒等映射粘起来，得到$S^{p+1}$。结果就是$S^{p+1} \times S^{q-1}$。
2. 球 $D^{p+1} \times D^q$ 沿 $S^p \times D^q$ 获取柄 $D^{p+1} \times D^q$，由恒等式可知。这是 $S^{p+1} \times D^q$，其边界是第一部分的流形。
3. 现在，对$x \in S^p$和$y \in S^{q-1}$，新片段中的点$(x, y)$与旧片段中的点$(x, A(x)y)$粘在一起。两个片段到$D^{p+1}$的投影在$S^p \times S^{q-1}$上一致，因此它们合起来给出到$D^{p+1} \cup D^{p+1} = S^{p+1}$的映射。把$A$沿$S^p$的边界延拓到一个领圈上，在每个半径上取$A(x)$。这样，两个片段分别是两个圆盘上的平凡化，两者之间的变换是$(x, y) \mapsto (x, A(x)y)$。因此这是一个纤维为$S^{q-1}$的丛。它是以$A$为粘合函数、$S^{p+1}$为底空间的向量丛的球面丛。
:::

::: solution exr:hndl-unimodular
1. 设$Q$有$c$行。从互不相交的球中的$c$个平凡结开始。我们把$\operatorname{lk}(K_i, K_j)$改变$\pm 1$，其他环绕数不变。取一个围绕$K_i$的小圆$\mu$，方向任取。它围成一个小圆盘，这个圆盘与$K_i$相交一次，不与其他结相交。用一条细带把$K_j$与$\mu$连接起来，细带避开链环的其余部分，并保持定向。新结$K_j'$在其他结的补集里同调于$K_j + \mu$。因此，$\operatorname{lk}(K_i, K_j)$改变$\operatorname{lk}(K_i, \mu) = \pm 1$，而对$k \neq i$，$\operatorname{lk}(K_k, K_j)$保持不变。经过有限步后，所有环绕数都正确了。最后给$K_i$赋予框架$q_{ii}$。由@prop:hndl-isotopy的第3部分可知，每个整数都可取到。
2. 由@prop:hndl-linking-matrix的第3部分可知，条件为$\det Q = \pm 1$。当有两行
   $$ Q = \begin{pmatrix} a & k \\ k & b \end{pmatrix} , \qquad ab = k^2 + 1 \ \text{ or } \ ab = k^2 - 1 . $$
   于是取整数$k$，取两个数中某一个的正或负因数$a$，取$b$为商。对于$k = \pm 1$，第二个数是$0$。那么$a$、$b$之一是$0$，另一个是任意整数。
3. 矩阵是$\begin{pmatrix} n_1 & 1 \\ 1 & n_2 \end{pmatrix}$。它有一个条目$1$，因此第一个正规形条目是$1$，其余核是阶为$|n_1n_2 - 1|$的循环群。环绕$n_1 = 1$和$n_2 = m + 1$给出的阶为$m$，对每个$m \geq 1$。
:::

::: solution exr:hndl-poincare-sphere
*计划。* 图的臂位于围绕三个彼此平行的圆圈的管状邻域内。对中间结进行手术，仍保持管外与圆周的乘积。对一条臂进行手术，会把该管变成一个实心环面。

*一个工具。* 设$F$是紧致连通定向曲面，至少有两个边界圆，设$B$是其中一个。将实心环面沿$B \times S^1$粘到$F \times S^1$上，使它的经线在每个圆$x \times S^1$、$x \in B$上各交一次。则所得结果是$\hat{F} \times S^1$与$\hat{F} = F \cup_B D^2$，由一个保持圆$x \times S^1$的微分同胚给出。证明时，在$B$上取坐标$\theta$，使经线经同伦变为$s = m\theta$，其中整数$m$。在$F$中用一条弧把$B$连到另一个边界圆。设$u \colon F \to S^1$是光滑映射：沿弧的一小条带内绕圆转一转，条带外为常数。取合适的转动方向，其在$B$上的度数为$1$。若$F \times S^1$上的微分同胚$(x, s) \mapsto (x, s - m u(x))$用加法记，则使经线同伦变为$B \times 0$。这时实心环面是$D^2 \times S^1$，第二因子不变。

*中间结。* 设$K_0$是中间顶点的结。$K_0$在$S^3$中的小管道的其余部分是实心环面$D^2 \times S^1$。它的圆$x \times S^1$是$K_0$的经线，其中任意两条的环绕数为$0$，因为它们是$\varphi_0$在@ex:hndl-unknot-framings中的平行曲线。$K_0$在链环中的三个邻点就是这样的圆$x_i \times S^1$。臂上的其他结$i$都离第一个结很近。所以整条臂位于$U_i = E_i \times S^1$中，并带有互不相交的圆盘$E_1, E_2, E_3 \subset D^2$。

对$K_0$做手术，粘入一个实心环面，它的经线是$K_0$的平行曲线，框架为$2$。它与圆$x \times S^1$交一次。把上述工具用于$F = D^2 \setminus \bigcup \operatorname{int} E_i$，结果是$P \times S^1$，其中$P$是去掉三个开圆盘的球面。所以$M = (P \times S^1) \cup T_1 \cup T_2 \cup T_3$，其中$T_i$由$U_i$对臂$i$做手术得到。

1. *$T_i$是实心环面。* 设臂由$J_1, \dots, J_k$构成，其中$J_1$是$U = U_i$的核心。在$J_1$的管外，实心环面$U$就是$S^1 \times S^1 \times [0, 1]$。第一个因子是$m_1$，即$J_1$的经线。当$k = 1$时，这只是一个领圈，而$T_i$是手术所得的实心环面带一个领圈。

   设 $k \geq 2$。结 $J_2$是 $J_1$的一个经圈，是第一个因子中的一个圆。设 $U'$是它的管状邻域，包含 $J_2, \dots, J_k$。$U'$在 $S^1 \times S^1 \times [0, 1]$中的其余部分是一个没有三个开圆盘的球面，乘以圆 $m_1$。对 $J_1$进行手术得到的实心环面，其经圈沿 $J_1$绕一圈。因此它与 $m_1$相交一次。由工具可知，结果是一个圆柱面乘以圆，即 $\partial U'$的领圈。因此，在 $U$中对 $J_1, \dots, J_k$进行手术等价于在 $U'$中对 $J_2, \dots, J_k$进行手术。通过对 $k$的归纳可知，结果是一个实心环面。

   *$t$的类。* 设$m_j$是$J_j$的经线，设$m_0 = t$是$K_0$的经线。$U$去掉结$J_1, \dots, J_k$后的同调，就是$K_0, J_1, \dots, J_k$在$S^3$中补集的同调。它是自由群，基为$m_0, \dots, m_k$；曲线的系数就是它和这些结的环绕数。对$J_j$做手术，会消去$J_j$的平行曲线，框架为$2$。所以$H_1(T_i)$有这些关系
   $$ m_{j-1} + 2m_j + m_{j+1} = 0 , \qquad 1 \leq j \leq k , \quad m_{k+1} = 0 . $$
   从最后一个往上，依次得到$m_{k-1} = -2m_k$、$m_{k-2} = 3m_k$，一般地得到$m_{k-i} = (-1)^i (i + 1) m_k$。所以$m_k$生成$H_1(T_i) \cong \mathbb{Z}$，并且$t = \pm (k + 1) m_k$。对$k = 1, 2, 4$的臂，得到$\pm 2$、$\pm 3$和$\pm 5$。

2. 设$\gamma$是$P$中从$T_1$的边界圆到$T_2$的边界圆的一条弧，设$R = \gamma \times [-\delta, \delta]$是$P$中它周围的一条带。把圆分成两个区间，$S^1 = J \cup J'$。设
   $$ H_1 = T_1 \cup T_2 \cup (R \times J) . $$
   最后一块是1-柄$\gamma \times ([-\delta, \delta] \times J)$，它把两个实心环面连起来。所以$H_1$是亏格为$2$的柄体（见@ex:hndl-ball-pair和@ex:hndl-solid）。

   其余部分是$H_2 = \bigl( (P \setminus R) \times S^1 \bigr) \cup T_3 \cup (R \times J')$。如果我们沿着$\gamma$把$P$剪开，就会剩下一个围绕第三个边界圆的圆环。于是，前两部分与一个带套环的实心环面一起构成$T_3$。其中$R \times J' = [-\delta, \delta] \times (\gamma \times J')$这一部分沿两端$\pm \delta$与它粘合。这是一个1-柄，而$H_2$也是亏格为$2$的柄体。在棱角被修圆之后，$H_1$和$H_2$构成一个分裂。

3. 设$c_1, c_2, c_3$是$P$的边界圆，连到一个基点，并且定向使得$c_1c_2c_3 = 1$。那么$\pi_1(P \times S^1)$由$c_1$、$c_2$、$c_3$和$t$生成，其中$t$与其他元素交换。实心环面$T_i$增加一个关系，即它的经线$c_i^{\alpha_i} t^{\beta_i}$。数$\alpha_i$除符号外，就是经线与$t$在环面上的交数。这就是$t$沿$T_i$绕行的次数，所以$\alpha_i = \pm 2, \pm 3, \pm 5$。如果再加上$t = 1$，就得到$\pi_1(M)$的一个商：
   $$ \langle c_1, c_2, c_3 \mid c_1c_2c_3 = c_1^2 = c_2^3 = c_3^5 = 1 \rangle . $$
   在$A_5$中取$c_1 = (1\,2)(3\,4)$和$c_2 = (2\,3\,5)$，并把乘积从左往右读。那么$c_1c_2 = (1\,3\,4\,5\,2)$的阶为$5$，而$c_3 = (c_1c_2)^{-1}$满足所有关系。由它们生成的子群的阶能被$2$、$3$和$5$整除，所以是$30$或$60$。阶为$30$的子群会是正规的，而$A_5$是单群。所以它们生成$A_5$。

   因此$\pi_1(M)$不是平凡的，而$M$与$S^3$不同伦等价。由@ex:hndl-e8可知，它具有与$S^3$相同的同调群。$\pi_1(M)$恰好有$120$个元素，这一点见[@gompfstipsicz1999]。
:::

::: solution exr:hndl-random-links
1. 函数`RandomLinks`在`examples/G9/handles/links.go`中使矩阵发挥作用，并使用`Smith`。若正规形式中有四个非零项，群是有限的；若全部为$1$，则群是平凡的。该检验将四个项的乘积与`Determinant`的绝对值进行比较，对于$100$矩阵采用不同的方法。两者结果一致。
2. 该表显示了使用种子$2026$的一次运行，以及每个$s$对应的$100$个矩阵。

   | $s$ | 有限 | 平凡 |
   | --- | --- | --- |
   | $1$ | $69$ | $25$ |
   | $3$ | $97$ | $4$ |
   | $100$ | $100$ | $0$ |

   对于$s = 1$，共有$3^{10} = 59049$个矩阵。函数`AllLinks`遍历所有矩阵。它找到$44868$个有限群和$16700$个平凡群，所以精确比例分别为$0.760$和$0.283$。计数$69$和$25$都在两个标准差之内，两个标准差约为$4.3$和$4.5$。

   对于一个大的$s$，其行列式是一个数量级为$s^4$的整数，且只有很少情况取到固定值如$0$、$1$或$-1$。因此我们预计几乎所有的群都是有限的，而几乎没有任何群是平凡的。
:::

::: solution exr:hndl-lean-matrices
第一个事实使用逆矩阵，其元素为整数，因为行列式是单位元。对于第二个事实，`step`指出，每个空间的维数等于其映射的像的维数、同调的维数以及前一个映射的像的维数之和。在交错和中，像的维数相互抵消。

```lean
import Mathlib.LinearAlgebra.Dimension.RankNullity
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas
import Mathlib.LinearAlgebra.Matrix.NonsingularInverse
import Mathlib.Algebra.Field.Rat
import Mathlib.Tactic.Ring

open Module

example {n : ℕ} (A : Matrix (Fin n) (Fin n) ℤ) (h : A.det = 1 ∨ A.det = -1)
    (v : Fin n → ℤ) : ∃ w, A.mulVec w = v := by
  have hu : IsUnit A.det := Int.isUnit_iff.mpr h
  exact ⟨A⁻¹.mulVec v, by
    rw [Matrix.mulVec_mulVec, Matrix.mul_nonsing_inv _ hu, Matrix.one_mulVec]⟩

/-- The dimension of the homology at `B` for `A → B → C`. -/
noncomputable def homologyDim {A B C : Type} [AddCommGroup A] [Module ℚ A]
    [AddCommGroup B] [Module ℚ B] [AddCommGroup C] [Module ℚ C]
    (f : A →ₗ[ℚ] B) (g : B →ₗ[ℚ] C) : ℕ :=
  finrank ℚ (LinearMap.ker g ⧸ (LinearMap.range f).submoduleOf (LinearMap.ker g))

example (C : ℕ → Type) [∀ k, AddCommGroup (C k)] [∀ k, Module ℚ (C k)]
    [∀ k, FiniteDimensional ℚ (C k)] (d : ∀ k, C (k + 1) →ₗ[ℚ] C k)
    (hd : ∀ k, d k ∘ₗ d (k + 1) = 0) (n : ℕ) (h0 : d 0 = 0) (hn : d (n + 1) = 0) :
    ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * finrank ℚ (C (k + 1)) =
      ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * homologyDim (d (k + 1)) (d k) := by
  have step : ∀ k, (finrank ℚ (C (k + 1)) : ℤ) = finrank ℚ (LinearMap.range (d k)) +
      homologyDim (d (k + 1)) (d k) + finrank ℚ (LinearMap.range (d (k + 1))) := by
    intro k
    have hle : LinearMap.range (d (k + 1)) ≤ LinearMap.ker (d k) :=
      LinearMap.range_le_ker_iff.mpr (hd k)
    have h1 := LinearMap.finrank_range_add_finrank_ker (d k)
    have h2 := Submodule.finrank_quotient_add_finrank
      ((LinearMap.range (d (k + 1))).submoduleOf (LinearMap.ker (d k)))
    have h3 := (Submodule.submoduleOfEquivOfLe hle).finrank_eq
    unfold homologyDim
    omega
  have sums : ∀ m, ∑ k ∈ Finset.range (m + 1), (-1 : ℤ) ^ k * finrank ℚ (C (k + 1)) =
      ∑ k ∈ Finset.range (m + 1), (-1 : ℤ) ^ k * homologyDim (d (k + 1)) (d k) +
      (-1) ^ m * finrank ℚ (LinearMap.range (d (m + 1))) := by
    intro m
    induction m with
    | zero => simp [step 0, h0]
    | succ m ih =>
      rw [Finset.sum_range_succ, ih, Finset.sum_range_succ _ (m + 1), step (m + 1), pow_succ]
      ring
  rw [sums n, hn]
  simp
```
:::
