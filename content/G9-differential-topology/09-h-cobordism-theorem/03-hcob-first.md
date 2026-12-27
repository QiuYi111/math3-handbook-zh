---
title: 一对相互抵消的临界点
---

一个山谷和旁边的一个山口可以一起消失。把沙子把山谷填到山口那么高，地面又变成平缓的斜坡了。对于柄来说，本章中我们移除任何东西都只能这样做。

::: example ex:hcob-birth (两个临界点相遇)
对于一个实数$t$，令$u_t(x) = x^3 - 3tx$。则$u_t'(x) = 3(x^2 - t)$。

- 对于$t = 1$，在$x = -1$处有局部最大值，其值为$2$，在$x = 1$处有局部最小值，其值为$-2$。
- 对$t = 0$，两者已经在$x = 0$处汇合。这个临界点是退化的。
- 对于$t = -1$我们有$u_t' \geq 3$，没有临界点。

现在加一个平方项：$f_t(x, y) = x^3 - 3tx + y^2$，定义在$\mathbb{R}^2$上。对$t = 1$，点$(1, 0)$的指标是$0$，而点$(-1, 0)$的指标是$1$。@fig:hcob-birth的下一行显示集合$\{ f_1 \leq c \}$。当$c = -3$时，我们看到一个左边的区域，它的边界是一条直线。在$c = -2$时出现一个圆盘，即一个0-柄。在$c = 2$时，一个带把圆盘与左边的区域连接起来，即一个1-柄。结果看起来像$c = -3$时的集合。所以这两个柄合在一起什么也没改变；当$t = -1$时，它们就不存在了。
:::

::: figure fig:hcob-birth {fig=g9-hcob-birth width=1.0}
上行：$x^3 - 3tx$在$t = 1$、$t = 0$和$t = -1$时的图像。两个临界点相遇并消失。下行：$x^3 - 3x + y^2 \leq c$在$c = -3$、$c = 0$和$c = 3$时的图像。先有一个区域，然后出现一个圆盘，再有一个带把两者连接起来。
:::

在$f_1$的两个临界点之间，恰好有一条梯度线。这就是一般情形的条件。用柄的语言来说，这条线是一个点，上面那个柄的附着球与下面那个柄的 belt 球在此相交。

## 定理

::: theorem thm:hcob-first-cancellation (第一抵消定理) {lean="none: Mathlib has no gluing of manifolds along a boundary and no handles"}
设$Y$是一个边界紧致的$n$维流形，$N$是$\partial Y$的若干连通分支的并。沿$N$把一个$\lambda$-柄$h$附着到$Y$上，然后沿新边界$0 \leq \lambda \leq n - 1$把一个$(\lambda+1)$-柄$h'$附着到$Y \cup h$上。假设$h'$的附着球$S$与$h$的 belt 球$B$恰好交于一点，并且两个球面在该点横截相交。那么
$$ Y \cup h \cup h' \cong Y $$ {#eq:hcob-first}
存在一个微分同胚，它在$Y$中$N$的一个给定邻域之外是恒等映射。
:::

我们称之为**柄的抵消**。@fig:hcob-field展示了它在类梯度场$\xi$下是什么样子。只有一条流线，从较低的临界点$p$上升到较高的临界点$p'$。在这条线附近，我们把场改成使流线穿过而不停下。不存在从$p$到$p'$的第二条流线能与改动部分构成环路。所以所有流线都从底部通向顶部，中间的流形是一个乘积。下面的证明用附着映射做同样的事。它的好处是所用工具都在第5章和第7章。

::: figure fig:hcob-field {fig=g9-hcob-field width=1.0}
两个指标分别为$0$和$1$的临界点之间有一条流线，图是这条流线附近的一个类梯度场。(a) 改动前。点$p'$和$p$是场的零点，有一条线从$p$通向$p'$。(b) 在虚曲线内部改动后。场没有零点，每条线都离开画面。
:::

::: proof
*计划。* 对于$\lambda = 0$，有@ex:hndl-ball-pair。这是因为，一个1-柄的附着球面上有一点位于球面$\partial h$上，它的另一个点就在$N$上。设$\lambda \geq 1$，于是$n \geq 2$；再设$k = n - 1 - \lambda$。我们证明：经过同伦，每一对这样的对象都能化成一个标准形式，该形式只依赖于$N$中的一个嵌入球。由盘定理，可以把所有这些球彼此移到一起。标准的@prop:hndl-standard-pair就是其中之一，这些变换不改变结果。初次阅读时，只需读步骤1、3和6，并相信参数化和标架是合适的。

*坐标*。将点$D^{n-\lambda}$写成$(a, v)$，用$a \in \mathbb{R}$和$v \in \mathbb{R}^k$表示。设$\varphi$为$h$的附着映射，并将其扩展为$S^{\lambda-1} \times \{ |y| < 1 + 2\beta \}$的一个嵌入，如@eq:hndl-edge-tube所示，令$N'$为新的边界。对$D^{n-\lambda}$进行旋转后，$S$与$B$的公共点变为$(0, w_0)$，与$w_0 = (1, 0)$相接。令
$$ c \colon \{ |x| < 1 + 2\beta \} \times S^k \to N' , \qquad c(x, w) = \begin{cases} (x, w) \in h & \text{for } |x| \leq 1 , \\ \varphi( x/|x| , |x| w ) & \text{for } |x| \geq 1 . \end{cases} $$ {#eq:hcob-new-boundary}
这是一个光滑嵌入。因为在$N'$中沿边缘$|x| = 1$的坐标卡里，两个公式的坐标都是$|x|^2 - 1$。

*第1步。球面$S$笔直穿过$h$。* 因为$S$在点$(0, w_0)$处与$B = \{ x = 0 \}$横截，投影到$x$在那里是$S$的局部微分同胚。并且$S$是紧的，与$B$不再相交。因此，对足够小的$\delta > 0$，$S$中满足$|x| < \delta$的部分是一个图像$\{ c(x, g(x)) \}$，且$g(0) = w_0$。在$S^k$的一个把$w_0$映到$0$的坐标卡里，我们把$g(x)$乘以$1 - r\chi(|x|)$，其中$\chi$在$|x| \leq \delta/3$处取$1$，在$|x| \geq \delta/2$处取$0$。对$0 \leq r \leq 1$，这是$S$的一个同伦，因为图像仍保持为图像。同伦结束时，$S$在$|x| \leq \delta/3$处为$\{ w = w_0 \}$。然后我们沿$N'$上的向量场$\chi_1(|x|) \, x \, \partial/\partial x$的流，如同@thm:hndl-rearrangement的证明中那样。它保持$w$不变，并把满足$|x| = \delta/3$的点送到满足$|x| = 1 + \beta$的点。由@thm:tubn-isotopy-extension，这两个同伦都移动$h'$的附着映射$\psi$；由@prop:hndl-isotopy，结果不变。现在
$$ S \cap c\bigl( \{ |x| \leq 1 + \beta \} \times S^k \bigr) = c\bigl( \{ |x| \leq 1 + \beta \} \times w_0 \bigr) . $$ {#eq:hcob-straight}

*第2步。参数化。* 设$\sigma \colon \mathbb{R}^\lambda \to S^\lambda$，其中$\sigma(x) = \frac{1}{1 + |x|^2} (2x, |x|^2 - 1)$，是球极投影的逆映射。它把$D^\lambda$映到球面的下半部分。由@eq:hcob-straight，存在$\{ |x| \leq 1 + \beta \}$到$S^\lambda$的嵌入$j$，满足$\psi(j(x), 0) = c(x, w_0)$。由$S^\lambda$中的@thm:tubn-disc，存在$S^\lambda$的微分同胚$\Theta$，使得在这个圆盘上$\Theta \circ \sigma = j$，并且$\Theta$同伦于恒等映射或一个反射。把$\psi$换成$\psi \circ (\Theta \times \mathrm{id})$。$S^\lambda$的同伦给出附着映射的同伦，而反射可延拓到块体$h'$。所以结果不变，并且现在
$$ \psi(\sigma(x), 0) = c(x, w_0) \qquad \text{for } |x| \leq 1 + \beta . $$ {#eq:hcob-core-parameter}

*第3步：$N$中的一个圆盘。* $S$的其余部分位于$N$内，是一个其边界为$\varphi(S^{\lambda-1} \times w_0)$的圆盘。这个球与连接球$\varphi(S^{\lambda-1} \times 0)$之间的径向部分使其变大。令$r(s)$是一个光滑函数，满足$r' < 0$，在$\frac{1}{1+\beta} \leq s \leq 1$处取值为$r(s) = 1/s$，在$\frac32 \leq s < 3$处取值为$r(s) = 2 - s$。定义
$$ d(z) = \psi\bigl( \sigma( z/|z|^2 ), 0 \bigr) \ \text{ for } |z| \leq 1 , \qquad d(z) = \varphi\bigl( z/|z| , \, r(|z|) \, w_0 \bigr) \ \text{ for } \tfrac{1}{1 + \beta} \leq |z| < 3 . $$ {#eq:hcob-disc-map}
对于$z = 0$，第一个公式表示北极。它在那里是光滑的，因为$\sigma(z/|z|^2) = \frac{1}{1 + |z|^2} (2z, 1 - |z|^2)$。两个公式在都有定义的地方一致，由@eq:hcob-core-parameter可知。所以$d$是开圆盘$|z| < 3$到$N$中的嵌入，并且当$u \in S^{\lambda-1}$时有$d(2u) = \varphi(u, 0)$。$h$的附着球面围成圆盘$d(\{ |z| \leq 2 \})$，如@fig:hcob-normal-form所示。

*第4步。标架。* 设$k \geq 1$。沿着$c$中的球面$w = w_0$，$c$沿$T_{w_0}S^k$中方向$v_1, \dots, v_k$的导数是$S$的法丛的一个标架$e$。附着映射$\psi$在$S$的整个球面上给出该丛的另一个标架$f$。当$|x| \leq 1 + \beta$时，有$f = e M(x)$，其中$M(x) \in \mathrm{GL}_k(\mathbb{R})$。$h'$第二个分量的一个反射使得$\det M(0) > 0$。路径$M(rx)$，其中$0 \leq r \leq 1$，以及从$M(0)$到$I$的$\mathrm{GL}_k(\mathbb{R})$中的路径，把$M$形变为常值映射$I$。用$|x|$中的一个截断函数，我们得到标架$f$的同伦，它在$|x| \geq 1 + \beta$上不变。同伦结束时，所得标架在$|x| \leq 1 + \beta/2$上等于$e$。由@prop:hndl-isotopy的第2部分，我们可以假设$\psi$定义了这个标架。在圆盘$d$上，我们现在有法丛的标架$F_1, \dots, F_k$：当$|z| \leq 1$时，它是$\psi$的标架；当$|z| \geq 1$时，它是$\partial\varphi/\partial v_i$乘以$|z|$的一个正函数。两者光滑地吻合。

*第5步：球体。* 设$K = \{ (z, v) \in \mathbb{R}^\lambda \times \mathbb{R}^k : \frac{4}{25}|z|^2 + |v|^2 \leq 1 \}$，是一个$n - 1$维的椭球体。我们寻找$\theta > 0$以及一个嵌入$e \colon K \to N$，使得
$$ e(z, 0) = d(z) , \qquad e(su, v) = \varphi\bigl( u, (2 - s, \theta v) \bigr) \ \text{ for } u \in S^{\lambda-1} , \ s \geq \tfrac32 , $$ {#eq:hcob-ball}
使得$\partial e/\partial v_i$在$(z, 0)$处模$d$的切空间后是$F_i(z)$的正倍数。设$N \subseteq \mathbb{R}^m$，并有一个从邻域到$N$的光滑收缩$\rho$（@lem:trnv-retraction）。令$E_1(z, v) = \varphi(z/|z|, (r(|z|), v))$，其中$|z| \geq 1$，并且$E_2(z, v) = \rho( d(z) + \sum v_i F_i(z) )$。取$\chi_2(|z|)$，它在$|z| \leq 1$处取$0$，在$|z| \geq \frac32$处取$1$。映射$E = \rho( \chi_2 E_1 + (1 - \chi_2) E_2 )$满足$E(z, 0) = d(z)$，且它沿方向$v_i$的导数符合要求。因此$E$在$\{ |z| \leq \frac52, |v| \leq \theta \}$上是嵌入，其中$\theta$足够小；而$e(z, v) = E(z, \theta v)$正是我们寻找的映射。

*标准形。*线性映射$\Lambda(a, v) = (\frac14 a, \frac\theta4 v)$使$\varphi$变细：
$$ \varphi\bigl( u, \Lambda(a, v) \bigr) = e\bigl( (2 - \tfrac14 a) u , \tfrac14 v \bigr) =: \varphi_e(u, (a, v)) . $$ {#eq:hcob-thin}
存在$N$的微分同胚$\alpha$，形如$\alpha(\varphi(u, y)) = \varphi(u, m(y))$，且在$|y| \leq 1$附近$m = \Lambda$，当$|y| \geq 1 + \beta$时$m = \mathrm{id}$。取$m$为向量场$-\chi_3(|y|)( a \log 4, \, v \log \frac{4}{\theta} )$在时间$1$后的流，并带有截断函数$\chi_3$。它把轴$v = 0$映到自身，所用的函数只依赖于$\chi_3$。把$\alpha$连同$N$的领圈延拓到$Y$，再按恒等映射延拓到$h$。于是$Y \cup_\varphi h$变成$Y \cup_{\varphi_e} h$。$h'$的新附着球面由$D^\lambda \times w_0$和圆盘$e(\{ v = 0 \})$中的一些点组成。它的参数化为
$$ \sigma(x) \mapsto (x, w_0) , \qquad \sigma\bigl( z/|z|^2 \bigr) \mapsto e\bigl( \mu(|z|) \, z/|z| , 0 \bigr) \qquad (|x| \leq 1 , \ |z| \leq 1) , $$ {#eq:hcob-normal-core}
有一个函数$\mu$，从$[0, 1]$映射到$[0, \frac74]$，仅依赖于$\beta$、$r$和$\chi_3$。它的框架在柄上是$\partial/\partial v_i$，在盘上是$\partial e/\partial v_i$，相差正因子。我们可以让$\beta$小到任意程度，因此对于任何两组我们比较的配对，都取相同的$\beta$、$r$和$\chi_3$。然后由@prop:hndl-isotopy可知，结果仅依赖于$e$，至多相差微分同胚。我们称其为$Y_e$。

*第6步. 所有球都给出相同的结果。* 我们有两个规则。

1. 设$\Psi$是$N$上的微分同胚，且同伦于恒等映射，设$e' = \Psi \circ e$。将$\Psi$用领域扩展至$Y$，并以恒等映射扩展至$h$。这使得@eq:hcob-thin和@eq:hcob-normal-core在$e$下的表达式与$e'$的表达式相同。因此$Y_e \cong Y_{e'}$。
2. 设$R$是$z_1 \mapsto -z_1$关于$K$的反射。$Y$的恒等式与作用于$h$的映射$x \mapsto Rx$，将$e \circ R$的公式转化为$e$的公式，并伴随$S^\lambda$的反射。后者可推广至$h'$。因此$Y_{e \circ R} \cong Y_e$。

设$N_1$是$N$中包含$e(K)$的分支。在$Y$中取$N_1$的一点的小邻域$U$。由@prop:hndl-standard-pair，存在一对具有相同指标的对$h_0$、$h_0'$，附着在$U$内部，满足$Y \cup h_0 \cup h_0' \cong Y$。它满足定理的假设。因此步骤 1 到 5 给出嵌入$e_0 \colon K \to N$，满足$Y \cup h_0 \cup h_0' \cong Y_{e_0}$。集合$e_0(K)$是连通的，并包含$h_0$的附着球面，所以它位于$N_1$中。椭球$K$是球$D^{n-1}$的线性像。由@thm:tubn-disc，存在$N_1$的一个与恒等映射同痕的微分同胚$\Psi$，使得$\Psi \circ e = e_0$或$\Psi \circ e \circ R = e_0$。因此
$$ Y \cup h \cup h' \cong Y_e \cong Y_{e_0} \cong Y \cup h_0 \cup h_0' \cong Y . $$ {#eq:hcob-first-chain}
这些映射在$Y$上恒等，且在$N$的一个邻域外保持恒等，我们可以根据@lem:hndl-side的第4部分将这个邻域选择得任意小。
:::

::: figure fig:hcob-normal-form {fig=g9-hcob-normal-form width=1.0}
$\lambda = 1$在维度$3$中的标准形式，在曲面$N$上看到的样子。(a) 1-柄$h$的两个脚，以及$h'$的附着圆周穿过$N$的那段弧。(b) 径向的部分把这段弧延长到两个附着点$d(\pm 2)$。围绕它的球$K$包含了一切重要的东西。
:::

最后一步中，我们与一个已知的配对作比较。因此定理说，在每个连通分支中这样的配对至多有一个，在微分同胚意义下是唯一的。点$S \cap B$决定了一切，而$h'$的标架没有影响。

::: example ex:hcob-solid-torus (实心环面上的一条曲线)
把1-柄附在$D^3$上。结果是实心环面$D^2 \times S^1$，该柄的腰带球面是圆周$B = \partial D^2 \times 1$。对整数$m$，设$S_m$是环面上的曲线$z \mapsto (z^m, z)$。它恰好当$z = 1$时与$B$相交，并且在那里它的最后一个坐标的速度为$1$，所以相交是横截的。由@thm:hcob-first-cancellation，对每个$m$，沿$S_m$粘上2-柄得到球面$D^3$。曲线$z \mapsto (z^m, z^p)$满足$p \geq 2$，且$m$与$p$互素，它与$B$相交于$p$个点，符号全都相同。于是2-柄给出一个不带球的透镜空间，其中$H_1 = \mathbb{Z}/p$，没有消去。
:::

## 余下的柄

在$W$的分解中还有更多的柄。它们会怎样？

::: corollary cor:hcob-remove-pair (少一个配对) {lean="none: Mathlib has no handle decompositions"}
设$W$相对于$V$有有序分解，包含$c_\mu$个索引为$\mu$的柄。假设一个$(\lambda+1)$-柄$h_\beta$的附着球与一个$\lambda$-柄$h_\alpha$的带球恰在一点相交，且是横截相交的。则$W$相对于$V$有有序分解，包含$c_\lambda - 1$个索引为$\lambda$的柄，$c_{\lambda+1} - 1$个索引为$\lambda + 1$的柄，以及每个其他索引各$c_\mu$个柄。
:::

::: proof
设$Y$为$W_{(\lambda-1)}$去掉所有$\lambda$-柄，除了$h_\alpha$。所有$\lambda$-柄同时被附加，因此$W_{(\lambda)} = Y \cup h_\alpha$。所有$(\lambda+1)$-柄也同时被附加，因此我们可以先附加$h_\beta$。由@thm:hcob-first-cancellation可知，存在一个微分同胚$\Omega \colon Y \cup h_\alpha \cup h_\beta \to Y$，它在$V$附近恒等。若$\psi$是下一个柄的连接映射，则将一个柄附加到$Y$上，方式为$\Omega \circ \psi$，依此类推。@lem:hndl-side的第3部分将$\Omega$延拓到所有后续的柄上。因此，$W$是$Y$加上其余索引为$\lambda + 1$及更大的柄。
:::

球面$S_\beta$可能以任何方式与其它$\lambda$-柄的带状球面相交。这些柄属于$Y$，定理对它们没有任何要求。但索引为$\lambda + 1$的其他柄可能跨越$h_\alpha$。经过消去后，它们会出现在别处，其交数可能会改变。

::: pitfall pit:hcob-number-and-point (一个点比数字1更大。)
该定理需要一个交点。矩阵$D_{\lambda+1}$仅给出符号的和。三个具有符号$+$、$+$、$-$的点其符号和也为$1$，此时定理不适用。在维度$3$时，这种情况会产生差异。取一个具有同调群为$S^3$且不单连通的闭合3维流形，移除一个球体。其1柄与2柄的矩阵$D_2$的行列式为$\pm 1$。但所有柄无法相互抵消，否则结果将是一个球体。下一节将去除这些额外的点，而这需要空间来容纳。
:::

::: check chk:hcob-first
1. 在@fig:hcob-birth中，0-柄的带球位于何处？1-柄的附着球在哪个点与之相交？
2. 一个0柄和一个1柄具有矩阵 $D_1 = (1)$ 或 $D_1 = (-1)$。为何当1柄的另一端位于 $V$ 时，第一个消去定理总是适用？
3. 步骤1中为何使用$S$和$B$是横截的？
4. 在@cor:hcob-remove-pair中，为什么要在其他$(\lambda+1)$-柄之前先附加$h_\beta$？
:::
