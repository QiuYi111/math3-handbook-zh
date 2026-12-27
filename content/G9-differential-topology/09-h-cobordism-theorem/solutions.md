---
title: 答案与解法
---

## 自测

::: answer chk:hcob-opening
1. 去掉带子后的上边界由两个圆组成，盖子封住了其中一个。这个圆在带子上走一次。因此，$D_2 = (1)$或$D_2 = (-1)$，取决于核的定向。
2. 空间$S^2 \times D^4$去掉一个小球后，相对于它的内边界，是一个只含有一个$2$指标柄的分解。链复形$C$在$2$次为$\mathbb{Z}$，在其他次数为$0$，因此$H_2(W, V) = \mathbb{Z}$。
3. 是的。正合列给出$\chi(W) = \chi(V)$。系数在$\mathbb{Z}/2$中的群也为零，由@thm:hndl-duality可知$H_*(W, V'; \mathbb{Z}/2)$也为零。因此$\chi(W) = \chi(V')$。
:::

::: answer chk:hcob-statement
1. $W$是紧的，因为$V$是闭的。它是单连通的，因为它与$V$同伦等价，而且两端都是$V$的副本。集合$V \times 0$是形变收缩核，所以$H_*(W, V) = 0$。维数必须至少为$6$，所以$\dim V \geq 5$。
2. 是的。如果球的中心是$\mathbf{0}$、半径是$\frac12$，那么在$x \mapsto (x/|x|, |x|)$下它与$S^{n-1} \times [\frac12, 1]$微分同胚。因此它是从$S^{n-1}$到$S^{n-1}$的h-配边。
3. “连通”这一行。如果$W$是h-配边，且$V$有两个分支，那么$W$也有两个分支，且$V'$在每个分支中各有一个。所以对每个分支应用该定理。
:::

::: answer chk:hcob-first
1. 0-柄就是盘，它的腰带球是整个边界圆。带子把这个圆连到左边的区域。所以1-柄的附着球由两个点组成，其中一个点是带子末端所在的圆上的点。
2. 0-柄的腰带球是整个球面$\partial D^n$。附着球有两个点。如果一个点在$V$上，另一个在$\partial D^n$上，则交集恰好是一个点，并且该点与水平集的一个开部分横截。
3. 对于函数图像。由于$S$与$B = \{ x = 0 \}$横截，$S$到$x$的投影在公共点处是局部微分同胚。所以在$B$附近，球面$S$是$x$的函数图像。
4. 该定理需要$h_\beta$附着在$Y \cup h_\alpha$上。由于同一指标的所有柄同时附着，且附着像两两不交，我们可以任意选择顺序。其余的柄稍后附着，并随微分同胚一起移动。
:::

::: answer chk:hcob-whitney
1. 维数$5$用在盘成为嵌入的地方（@prop:trnv-discs）。$M$的余维数$3$是$s \geq 3$。它用在把盘移离$M$时：在一般位置下，$2$维的盘不碰到余维数至少为$3$的子流形。
2. $\xi$的秩是$r - 1 = 1$，$\zeta$的秩是$s - 1 = 2$。所以秩为$3$的丛中的一个向量$\mathbf{v}_1$必须从边界延拓到盘上。
3. 这条曲线由满足$x \neq 0$的点组成。片$N$中只有这些坐标下满足$x = 0$的点。
4. 标架$\mathbf{v}$沿透镜两侧回到$q$。两种只在其定向相同时才相容，而@eq:hcob-sign-frame说明这表示符号相反。没有标架，就不存在使两片都是直的坐标。
:::

::: answer chk:hcob-second
1. 我们需要$2 \leq \lambda$和$\lambda + 1 \leq 3$。所以只有$\lambda = 2$。
2. 当$\lambda = n - 2$时，附着球在$N$中的余维数是$2$，其补集不一定是单连通的。当$n = 4$和$\lambda = 2$时，沿$S^3$中的一个平凡圆，以框架$0$在$D^4$上附着一个2-柄。新边界是$S^2 \times S^1$，它的群是$\mathbb{Z}$。
3. 当$n = 4$时，水平集的维数是$3$。同伦的圆不一定同痕，因为存在结，所以@lem:hcob-circles不成立。在第2步中，对偶柄的指标是$2$和$3$，而$2$维的胞腔可以改变基本群。所以$N_2$不一定是单连通的。
4. $c_1$减少1，$c_3$增加1。两者的符号都是$-1$，所以交错和不变。
:::

::: answer chk:hcob-matrix
1. 矩阵是$I - 3E_{21}$。第一个柄在第二个柄上滑动三次，每次的符号为$-1$。
2. 它的各列是自由阿贝尔群$C_{\lambda+1}$的一组基。所以标准基的每个向量都是它们的整系数线性组合。这些系数构成一个整数逆矩阵。
3. 下一轮不用旧的写法。它重新从新复形正合这一事实出发，选取新元素$b_\alpha$，再次滑动。只有$\lambda$-柄的个数起作用，而且它在每一轮都减少。
4. 在第3步中，分解从$V'$读取，而@thm:hcob-second-cancellation要求下端是单连通的。
:::

::: answer chk:hcob-spheres
1. 这个群$H_3(W, V) \cong H_3(M, B) = \mathbb{Z}^2$不是$0$。所以@thm:hcob-h-cobordism不适用。单连通端部没有问题。
2. 保持单位球面的线性映射是正交映射。对于这样的映射，公式$\rho u \mapsto \rho \varphi^{-1}(u)$是盘上的线性映射，因此是微分同胚。
3. h-配边$W$的维数是$\dim V + 1$，而定理要求它至少是$6$。
4. van Kampen定理使用两个部分$S^2 \times D^k$和$S^2 \times S^{k-1}$。当$k \geq 3$时，球面$S^{k-1}$是单连通的，因此两部分都是单连通的。当$k = 2$时，部分$P^\circ \times S^1$有额外的群$\mathbb{Z}$，粘合把它消去。所以结果相同，但论证更长。
:::

::: answer chk:hcob-limits
1. 它们都有挠$0$，所以由@thm:hcob-s-cobordism，每个都是柱面$V \times [0, 1]$。特别地，每个h-配边于$V$的流形都与$V$微分同胚。
2. 由 @lem:hcob-elementary，每个行列式为 $\pm 1$ 的整数矩阵都可以写成初等矩阵与一个对角矩阵的乘积，该对角矩阵的元素为 $\pm 1$。后者是大小为 $1$ 的矩阵 $(\pm 1)$，由交换两个坐标的矩阵共轭得到，分量被放大。该群是交换群，所以它的类也是 $0$。
3. 将一个圆盘$D^4$粘贴在$W$的每端。结果$\Sigma$是单连通的，其同调群同构于$S^4$。根据假设，它与$S^4$微分同胚。由@thm:tubn-disc可知，可将一个圆盘移到一个半球上，再将另一个圆盘移到对面半球中的一个小圆盘上。因此，去掉这两个圆盘后的补集是$S^3 \times [0, 1]$。端部$V$上的微分同胚可延拓到圆柱体上成为乘积结构，因此我们可以使其在$V$上为恒等映射。
:::

::: answer chk:hcob-computing
1. 从第$1$列中减去第$2$列的2倍：得到$\begin{pmatrix} 1 & 2 \\ 1 & 3 \end{pmatrix}$。从第$2$列中减去第$1$列的2倍：得到$\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$。再从第$1$列中减去第$2$列。这组操作共包含3行、5次滑动。
2. 滑块不会改变行列式，一次方向变化会使其符号相反。因此对角线上的值是$2$，单位矩阵无法达到。余核有两个元素。
3. 不能。这个定理只是证明：对于该矩阵，存在一组幻灯片式的操作。柄的运动还需要为每次滑动准备一条弧，并为每一对必须消去的点准备一个怀特尼盘；而矩阵本身无法体现这些信息。
:::

::: answer chk:hcob-g28-link
1. 对维度为$\lambda - 1$的球体在维度为$m = n - 1$的流形上的手术，相当于一个$\lambda$-柄对边界的操作。该同伦是其迹。在最后一步中，我们需要迹在对其内部进行更多手术后满足$H_*(W, V) = 0$。然后@thm:hcob-h-cobordism将同调变为微分同胚。
:::

## 习题

::: solution exr:hcob-count
1. 对于有限秩的自由阿贝尔群复形，其秩的交错和等于其同调的秩。复形$C$的秩为$c_\lambda$，其同调为$H_*(W, V) = 0$。因此，该和为$0$。
2. 复形$0 \to C_4 \to C_3 \to C_2 \to 0$是正合的。所以$D_3$是满射且秩为$c_2$，而$D_4$是单射且秩为$c_4$。此外还有$c_3 = c_2 + c_4$。
3. 复形$0 \to C_4 \to C_3 \to 0$是正合的，所以$D_4$是同构。因此$c_3 = c_4$，并且$\det D_4 = \pm 1$。
:::

::: solution exr:hcob-one-five
1. 柄$h_2$以符号$-1$在$h_1$上滑动5次。每次滑动都从第$2$列中减去第$1$列，因此项$5$变为$0$。
2. $P = \begin{pmatrix} 1 & -5 \\ 0 & 1 \end{pmatrix}$和$P^{-1} = \begin{pmatrix} 1 & 5 \\ 0 & 1 \end{pmatrix}$。第二个是$D_{\lambda+1}$本身，因为它在$D_{\lambda+1} P = I$时必须如此。
3. 设$\mathbf{x}$为列向量。由于$D_{\lambda+1} D_{\lambda+2} = 0$，因此有$D_{\lambda+1}\mathbf{x} = \mathbf{0}$。矩阵$D_{\lambda+1}$可逆，所以$\mathbf{x} = \mathbf{0}$。
:::

::: solution exr:hcob-dimensions
1. 对于$r = 1$和$s = 5$，该定理不适用。对于$r = 2$和$s = 4$，我们需要条件2：维数为$4$的球面的补集是单连通的。对于$r = s = 3$，条件1已经足够：所在流形是单连通的，因此每个闭曲线$C \cup C'$都是可缩的。
2. 这个层次的维数是$5$。3-柄的附着球的维数是$2$，2-柄的带球的维数是$6 - 2 - 1 = 3$。
3. 这个水平集的维数是$5$。此时4-柄的附着球的维数是$3$，3-柄的带球的维数是$2$。所以$s = 2$，但定理需要$s \geq 3$。我们可以交换这两个球面的名称。于是$r = 2$和$s = 3$，条件2就问附着球面的补集是否单连通。这正是我们从$V'$中看到的。
:::

::: solution exr:hcob-cylinder-pair
*指标$0$和$1$。*从一个$V$的领口和一个单独的圆盘（0-柄）开始。一条带将领口的外边缘连接到圆盘上。带球就是圆盘的边界圆。附着球由带的核心的两个端点组成：一个在领口上，一个在圆盘上。公共点是圆盘上的那个端点，并且$D_1 = (1)$或$(-1)$。

*指标$1$和$2$。*将一条带的两端都附着在领口的外边缘上，不带扭转。此时上边界有两个圆：里面一个小圆，外面一个大圆。带球由带的两条长边的中点组成。在小圆上加一个盖，就得到环面。附着球就是这个小圆，它恰好包含这两个点中的一个。所以$D_2 = (1)$或$(-1)$。
:::

::: solution exr:hcob-three-slides
1. 让$h_1$滑过$h_2$，符号为$+$，然后让$h_2$滑过$h_1$，符号为$-$，再让$h_1$滑过$h_2$，符号为$+$：
$$ \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} \to \begin{pmatrix} 1 & 1 \\ -1 & 0 \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} . $$
2. 一次滑动把矩阵乘以$I + mE_{ji}$，该矩阵的行列式为$1$。因此滑动保持行列式不变，而这里的行列式是$-1$。改变$h_1$的核心的定向，就得到第1部分的矩阵。接下来就是这三次滑动。
3. 基从$(e_1, e_2)$变到$(e_1 + e_2, e_2)$，再变到$(e_1 + e_2, -e_1)$，最后变到$(e_2, -e_1)$。因此这三次滑动交换了两个柄，并把其中一个翻转过来。
:::

::: solution exr:hcob-other-side
1. 由@thm:coh-uct可知，所有群$H^j(W, V)$都是$0$，因为所有$H_i(W, V)$都是如此。对偶性给出$H_k(W, V') \cong H^{n-k}(W, V) = 0$，其中$V$与$V'$的角色互换。
2. 设$C$是关于$V$的分解所对应的复形。它是正合的，并由有限秩的自由阿贝尔群组成。因此每个$C_\lambda$都是$\ker D_\lambda \oplus C_\lambda'$，且$D_\lambda$将$C_\lambda'$同构地映到$\ker D_{\lambda-1}$上。这里用到了$\ker D_{\lambda-1}$是自由的。所以在适当的基下，每个矩阵都具有形式$\begin{pmatrix} 0 & I \\ 0 & 0 \end{pmatrix}$。转置后的矩阵也具有这一形式，只是块的顺序相反，并且它们构成一个正合复形。由@eq:hndl-dual-matrix，它们在对偶分解的矩阵意义下（至多相差符号）就是这些矩阵，而符号的变化既不影响核也不影响像。
3. 在命题$W$中，它被称为单连通的；因此，把@prop:pdual-orientation-cover的第4部分应用于内部可知，它是可定向的。所以第1部分表明条件2蕴含条件3。把$W$翻转过来：交换$V$与$V'$后，同样的论证给出相反的方向。
:::

::: solution exr:hcob-contractible
1. 如果$\partial M = \emptyset$，那么$M$是闭的连通可定向流形，且$H_n(M) \cong \mathbb{Z}$（@thm:pdual-closed）。但是$n \geq 2$，并且$M$的同调与一个点相同。
2. 由@thm:hndl-duality取$V = \emptyset$和$V' = \partial M$，可得$H_k(M, \partial M) \cong H^{n-k}(M)$。当$k = n$时这是$\mathbb{Z}$，而对所有其他$k$它为$0$。带约化群对的精确序列对所有$k$给出$\tilde{H}_{k}(\partial M) \cong H_{k+1}(M, \partial M)$，因为$\tilde{H}_*(M) = 0$。所以$\tilde{H}_{n-1}(\partial M) \cong \mathbb{Z}$，且所有其他约化群都是$0$。这就是$S^{n-1}$的同调。
3. 由第2部分可知，$H_0(\partial M) = \mathbb{Z}$和$H_1(\partial M) = 0$。所以$\partial M$是一个闭的可定向曲面，其亏格为$0$，即为一个球面（@thm:cw-classification）。
:::

::: solution exr:hcob-minus-disc
设$B = f(D^n)$，并设$c$是它的中心。集合$B \setminus c$可以沿着射线推到$\partial B$上，所以$M$是$\Sigma \setminus c$的形变收缩核。一个点的余维数是$n \geq 3$。由@prop:trnv-complement的第2部分可知$\pi_1(M) \cong \pi_1(\Sigma \setminus c) \cong \pi_1(\Sigma) = 1$，并且$M$是连通的。

由切除可得$H_k(M, \partial M) \cong H_k(\Sigma, B)$。因为$B$是可缩的，所以这是$\tilde{H}_k(\Sigma)$。因此当$k = n$时它是$\mathbb{Z}$，而对所有其他$k$它是$0$。流形$M$作为$\Sigma$的一部分而被定向。由对偶性，$H^{j}(M) \cong H_{n-j}(M, \partial M)$，而$j \geq 1$时这就是$0$。群$H_j(M)$是有限生成的。由@thm:coh-uct，对每个$j \geq 1$有$\operatorname{Hom}(H_j(M), \mathbb{Z}) = 0$和$\operatorname{Ext}(H_{j}(M), \mathbb{Z}) = 0$。第一个等式说明$H_j(M)$是有限的，第二个等式进而说明它是$0$。
:::

::: solution exr:hcob-linear-gluing
1. $S^{n-1}$的一个正交映射是$D^n$的一个线性微分同胚的限制。因此这是第2部分的一个情形。
2. 设$\varphi = \Phi|_{S^{n-1}}$，并令$\Phi$是$D^n$的一个微分同胚。对@prop:tubn-isotopic-gluing的第2部分，我们取第一个粘合映射为$\varphi$，第二个为$\varphi' = \mathrm{id}$，在第一个圆盘上取$\alpha = \mathrm{id}$，在第二个圆盘上取$\beta = \Phi^{-1}$。所要求的条件是：在球面上$\varphi' \circ \alpha = \beta \circ \varphi$，并且两边都是恒等映射。所以$D^n \cup_\varphi D^n \cong D^n \cup_{\mathrm{id}} D^n$。后者是$S^n$连同它的两个半球。
3. 设$\psi_t$是通过一系列微分同胚从$\mathrm{id}$到$\psi$的同位素。那么$\varphi \circ \psi_t$是从$\varphi$到$\varphi\psi$的同位素。由同一命题的第1部分可知，这两个流形是微分同胚的。
:::

::: solution exr:hcob-four-handles
*同伦。* 在$M$中取两个不相交的闭圆盘$B_1$和$B_2$，并令$W$是去掉这两个圆盘内部后余下的部分。它给出了从$V = \partial B_1$到$V' = \partial B_2$的同伦，这两者都是球面$S^5$。如同@exr:hcob-minus-disc所示，$W$是单连通的。设$M_2 = M \setminus \operatorname{int} B_2$。当$k = 6$时群$H_k(M, M_2) \cong H_k(B_2, \partial B_2)$是$\mathbb{Z}$，而对所有其他$k$它是$0$，并且$H_6(M) \to H_6(M, M_2)$是同构。因此当$k \leq 5$时$H_k(M_2) \cong H_k(M)$，并且$H_6(M_2) = 0$。由切除可得$H_k(W, V) \cong H_k(M_2, B_1) = \tilde{H}_k(M_2)$。当$k = 3$时这是$\mathbb{Z}^2$，而对所有其他$k$其为$0$。

*指标$2$。* 由@prop:hcob-index-0-1，$W$具有一个只含指标$2$、$3$、$4$的分解。因为$H_2(W, V) = 0$，映射$D_3$是满射。h-配边定理证明的第2步在$\lambda = 2 = n - 4$时不需要别的条件。因此它会消去所有的2-柄，每个2-柄配一个3-柄。

*索引 $4$。* 把 $W$ 翻转。此时，4-柄变为 2-柄。由于 $H_3(W, V)$ 是自由的，由 @thm:hndl-duality 和 @thm:coh-uct $H_2(W, V') \cong H^4(W, V) \cong \operatorname{Hom}(H_4(W, V), \mathbb{Z}) \oplus \operatorname{Ext}(H_3(W, V), \mathbb{Z}) = 0$，同样的步骤可移除它们。不会出现新指数的柄。

*结束。* 只剩下 3-柄。所有矩阵都是 $0$，所以矩阵的个数等于 $H_3(W, V)$ 的秩，即为 $2$。现在 $B_1$ 是一个 0-柄，而 $B_2$ 沿着它的整个边界接在末端，是一个 6-柄。所以 $M$ 共有四个柄。
:::

::: solution exr:hcob-slice-exterior
设$D = D^{n+3}$，设$T \cong \Delta \times D^2$为闭管。$\Delta$的法束是平凡的，因为$\Delta$是可缩的。

1. 由割补 $H_k(D, X) \cong H_k(T, \Delta \times S^1) \cong H_k(D^2, S^1)$。当 $k = 2$ 时它是 $\mathbb{Z}$，对所有其他的 $k$ 它是 $0$。由于 $D$ 可缩，故 $\tilde{H}_{k-1}(X) \cong H_k(D, X)$。所以 $H_1(X) = \mathbb{Z}$，更高阶的群都是 $0$。生成元是 $H_2(D^2, S^1)$ 的生成元的边界：一个围绕 $\Delta$ 的小圆圈 $x \times S^1$。
2. 在$S = S^{n+2}$中得到$H_k(S, Y) \cong H_k(K \times D^2, K \times S^1)$。它对$k = 2$和$k = n + 2$是$\mathbb{Z}$，对所有其他$k$是$0$，因为$K \cong S^n$。（对于$k = 2$和$k = n+2$，这些类分别是$\text{point} \times D^2$和$K \times D^2$。）在$(S, Y)$的序列中，映射$H_{n+2}(S) \to H_{n+2}(S, Y)$将基本类映射到生成元$[K \times D^2]$。因此它是同构。其他的群$\tilde{H}_k(S)$是$0$。所以$\tilde{H}_1(Y) \cong H_2(S, Y) = \mathbb{Z}$，而所有其他约化群都是$0$。生成元是一个围绕$K$的小圆圈，在$X$中它也是一个围绕$\Delta$的小圆圈。所以$H_*(Y) \to H_*(X)$是同构，且$H_*(X, Y) = 0$。
:::

::: solution exr:hcob-surface-curves
*圆。* 取一个圆 $a_1$ 在 $F_1$ 中，且不分离 $F_1$，再取一个圆 $a_2$ 在 $F_2$ 中。用一条细带连接它们，该细带穿过 $M$ 一次。两个不包含细带端点的圆，连同细带的两条长边，构成一个圆 $N$。它在 $M$ 上相交于两点，分别位于细带的两侧。由于 $M$ 是 $F_1$ 的边界，它的类是 $0$，因此 $I(M, N) = 0$。所以符号相反。在适当的定向下 $[N] = [a_1] + [a_2]$，因为链 $N - a_1 - a_2$ 是细带的边界（至符号）。

*无同伦。* 假设对 $F$ 的同伦 $\Phi$，有 $\Phi_1(M) \cap N = \emptyset$。则 $N' = \Phi_1^{-1}(N)$ 不与 $M$ 相交。它连通，所以位于 $F_1$ 或 $F_2$ 中。它的类等于 $[N]$，因为 $\Phi_1$ 同伦于恒等映射。但 $H_1(F) = H_1(F_1) \oplus H_1(F_2)$，而 $[N]$ 的分支为 $[a_1] \neq 0$ 和 $[a_2] \neq 0$。所以 $[N]$ 不在两个直和项中的任何一个里。这是矛盾。

*假设。* 这两个点把 $N$ 分成一段在 $F_1$ 中的弧和一段在 $F_2$ 中的弧。用 $M$ 中一段弧 $C$ 把其中一段弧闭合成圈。该环同调于 $\pm a_1$ 或 $\pm a_2$，因为 $[M] = 0$。所以它在 $F$ 中不可缩，两段弧之间不存在圆盘。
:::

::: solution exr:hcob-schoenflies
*两部分。* 设 $\tau$ 为一段短弧，与 $S$ 横截相交一次。假设 $S^n \setminus S$ 中有一条路径连接它的两个端点。两者合起来构成一个环，该环与 $S$ 交于一点。但此环在 $S^n$ 中可缩，所以它与 $S$ 的交数模 $2$ 为 $0$。这是矛盾。所以 $S$ 在每一点附近的两侧属于 $S^n \setminus S$ 的不同分支。$S$ 的法丛是单连通空间上的线丛，所以是平凡的，$S$ 有两面。补集的每个分支在 $S$ 附近都有点。因此恰好有两个分支。设 $M_1$ 和 $M_2$ 为它们的闭包，它们是边界为 $S$ 的紧致流形。

*群。* 球面 $S$ 是单连通的。由 @thm:svk-van-kampen，加上窄领口，得 $\pi_1(M_1) * \pi_1(M_2) \cong \pi_1(S^n) = 1$。所以两个群都是平凡群。

*同调。* Mayer-Vietoris 序列有如下部分
$$ H_{k+1}(S^n) \to H_k(S) \to H_k(M_1) \oplus H_k(M_2) \to H_k(S^n) . $$
当 $1 \leq k \leq n - 2$ 时，第二个群和第四个群都是 $0$，所以 $H_k(M_i) = 0$。当 $k = n - 1$ 时，最后一个群是 $0$，所以 $H_{n-1}(S)$ 满射到直和上。但 $S = \partial M_i$ 的基本类等于 $M_i$ 的基本类的边界。所以它在两个群中都映到 $0$，从而 $H_{n-1}(M_i) = 0$。最后，由于 $M_i$ 有边界，故 $H_n(M_i) = 0$。所以 $M_i$ 的同调群与一个点相同。

*结束。* $M_i$ 和 $\partial M_i \cong S^{n-1}$ 都是单连通的，且 $n \geq 6$。由 @thm:hcob-disc，得 $M_i \cong D^n$。
:::

::: solution exr:hcob-no-one-handles
1. 在 $M$ 中取两个不相交的圆盘 $B_1$ 和 $B_2$，令 $W$ 为去掉它们内部后的剩余部分。如同 @exr:hcob-minus-disc 中所示，$W$ 是单连通的。它的端是维数为 $n - 1 \geq 4$ 的球面，所以是连通的。由 @prop:hcob-index-0-1 知，$W$ 具有指标介于 $2$ 与 $n - 2$ 之间的分解。以 $B_1$ 作为 0-柄，以 $B_2$ 作为 $n$-柄，可得到一种 $M$。
2. 这些数是 $c_0 = 1$、$c_2$、$c_3$、$c_5 = 1$。奇维闭流形的欧拉示性数为 $0$（@prop:pdual-odd-euler）。所以 $1 + c_2 - c_3 - 1 = 0$，且 $c_2 = c_3$。由于 $C_1 = 0$，我们有 $H_2(M) = C_2 / D_3 C_3$。它是方阵 $D_3$ 的余核。
3. 在同伦意义下，$M$ 是一个点加上维数至少为 $2$ 的胞腔（@lem:hndl-core）。由一个点加上维数至少为 $2$ 的胞腔得到的空间是连通的，其基本群是平凡群的商群（@thm:svk-attach-cell，@prop:svk-higher-cells）。
:::

::: solution exr:hcob-with-boundary
我们说明每一步之间的变化。一个*层*现在是一个边界为 $\partial V$ 的紧致流形，并且在这个边界附近什么都不发生。

*分解。* 取一个 Morse 函数 $f \colon W \to [0, 1]$，它在 $V$ 上为 $0$，在 $V'$ 上为 $1$，并且在 $Q$ 上是第二个坐标。构造它时，先在 $Q$ 附近取这个函数，再把它延拓，并在远离边界处加以改动，使它成为 Morse 函数。类梯度场与 $Q$ 相切。所以 $W$ 是在各层内部附加柄得到的 $V \times [0, 1]$，而 $Q$ 是领口的一部分。

*拓扑。* 一个层的内部是无边界流形，其基本群相同。所以 @prop:trnv-complement、@lem:hcob-levels、Whitney 技巧和 @lem:hcob-circles 都在内部使用。所有同痕变换在那里都有紧支集。第一个消去定理只改变内部某个球的一个邻域。

*同调。* 矩阵像以前一样计算 $H_*(W, V)$。对对偶分解，对偶关系再次写成 $H_k(W, V') \cong H^{n-k}(W, V)$。用矩阵 @eq:hndl-dual-matrix 的证明不变，因为所有柄都在内部。用一般定理来检验：$V$ 是 $V \cup Q$ 的形变收缩。

*结束。* h-配边定理证明的第 1 至第 4 步现在给出一个不含柄的分解。该场的流给出微分同胚 $W \cong V \times [0, 1]$，它在 $Q$ 上沿着直线 $x \times [0, 1]$。所以它延拓了给定的 $Q$ 上的微分同胚。边界 $\partial V$ 可以有任意多个分支。证明从未用到 $\partial V$ 中的路径。

详见 [@kosinski1993，第 8 章]。
:::

::: solution exr:hcob-mazur
1. $S^1 \times D^3$ 在同伦意义下是一个圆。由 @lem:hndl-core 知，$M$ 在同伦意义下是这个圆加上一个 2-胞腔。粘贴映射 $K \to S^1 \times D^3$ 同伦于圆上的恒等映射。所以 $M$ 同伦等价于 $D^2$，并且可缩。特别地，$M$ 可定向。由 @exr:hcob-contractible 知，$\partial M$ 的同调群与 $S^3$ 相同。
2. $S^1 \times D^3$ 是 $D^4$ 加一个 1-柄，该柄的腰带球面是 $\mathrm{pt} \times S^2$。圆 $S^1 \times \mathrm{pt}$ 与它横截交于一点。由 @thm:hcob-first-cancellation 知，无论标架如何，都有 $M \cong D^4$。
3. 文献 [@mazur1961] 中的圆 $K$ 经过这个 1-柄三次，在一个方向上两次，在另一个方向上一次，并且它与自己环绕。Mazur 证明，对一种标架，$\partial M$ 的群不是平凡的。Laudenbach 证明了更多 [@laudenbach1979]。如果 $K$ 与某个球面 $\mathrm{pt} \times S^2$ 至多交于三点，且不同痕于 $S^1 \times \mathrm{pt}$，那么无论标架如何，该群都不是平凡的。他证明了 Mazur 的圆就是这种类型。我们不重复这些证明。$D^4$ 的边界是 $S^3$，它是单连通的。流形的同胚把边界映到边界（@cor:exc-boundary），所以 $M$ 不同胚于 $D^4$。
4. $M \times [0, 1]$，带有光滑角点，是$S^1 \times D^4$沿$K$附加一个2柄，现在位于维度为$4$的边界$S^1 \times S^3$中。由@lem:hcob-circles可知，$K$在该流形中同胚于$S^1 \times \mathrm{pt}$。如同第2部分所述，柄相互抵消，最终得到$D^5$。$M \times [0, 1]$的维数为$5$，因此@thm:hcob-disc不适用。但仅有一对柄，而第一个抵消定理对维度没有限制。
:::

::: solution exr:hcob-random-matrices
所有500个矩阵都达到单位矩阵，且每份列表通过了@alg:hcob-check。@sec:hcob-computing中的表格列出了我们的数值。线数的平均值从$3.5$（对应规模$2$）增长到$67.1$（对应规模$8$），增长速度大约相当于$c^2$。

开始时，最大的数有两三位数字。过程中，它们随规模增长：规模为 $4$ 时最多四位，规模为 $8$ 时最多十位。原因是第 4 步。它减去第 $k$ 列的一个大的倍数，并使第 $k$ 行以下的各行得到第 $k$ 列元素乘以这个倍数后的结果。你的数值取决于随机数。各数的大小应该相近。

函数 `TestRandom` 在 `examples/G9/hcobordism` 中做这个实验。
:::

::: solution exr:hcob-lean-matrices
矩阵$S$是三个初等矩阵的乘积，而$T$本身是初等矩阵。因此闭包包含了数学库所知的两个生成元。矩阵$S$的方程是矩阵$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$的三步平移列表。所有这些矩阵的元素均为固定整数，所以`decide`证明了它们之间的关系。

```lean
import Mathlib.LinearAlgebra.Matrix.FixedDetMatrices

open Matrix ModularGroup Subgroup
open scoped MatrixGroups

def upper (m : ℤ) : SL(2, ℤ) := ⟨!![1, m; 0, 1], by simp [Matrix.det_fin_two]⟩

def lower (m : ℤ) : SL(2, ℤ) := ⟨!![1, 0; m, 1], by simp [Matrix.det_fin_two]⟩

theorem S_eq : S = upper (-1) * lower 1 * upper (-1) := by
  decide

theorem slides_generate :
    closure {upper 1, lower 1} = (⊤ : Subgroup SL(2, ℤ)) := by
  have hU : upper 1 ∈ closure {upper 1, lower 1} := subset_closure (by simp)
  have hL : lower 1 ∈ closure {upper 1, lower 1} := subset_closure (by simp)
  have hi : upper (-1) = (upper 1)⁻¹ := eq_inv_of_mul_eq_one_left (by decide)
  have hT : T = upper 1 := by decide
  rw [eq_top_iff, ← SpecialLinearGroup.SL2Z_generators, closure_le]
  rintro A (rfl | rfl)
  · rw [S_eq, hi]
    exact mul_mem (mul_mem (inv_mem hU) hL) (inv_mem hU)
  · rw [hT]
    exact hU
```
:::
