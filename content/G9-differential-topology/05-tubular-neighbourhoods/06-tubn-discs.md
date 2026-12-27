---
title: 所有圆盘都相同
---

从一个球面上切下一个圆盘，可以靠近北极，也可以靠近赤道，可以很小，也可以形状古怪。剩下的部分总是一个圆盘。本节为每个连通流形证明一个这样的命题，然后用它来添加流形。

设$D^n \subset \mathbb{R}^n$为闭单位球。在$n$维流形$M$中的嵌入圆盘是一个光滑嵌入$f \colon D^n \to M$。若$M$是定向的，则$f$在$D^n$的每一点都保持定向，或者在所有点都不保持定向。

## 圆盘定理

::: lemma lem:tubn-gl (矩阵的路径) {lean="none: Mathlib has no statement on the components of the general linear group over the reals in this form"}
设$n \geq 1$。对每个实$n \times n$可逆矩阵$L$，都存在一条可逆矩阵的光滑道路，从$L$连到$I$，如果$\det L > 0$；连到$R = \operatorname{diag}(-1, 1, \dots, 1)$，如果$\det L < 0$。
:::

::: proof
把一行的$c$倍加到另一行，相当于乘一个初等矩阵。把同一个矩阵中的$c$换成$tc$，就得到一条通向单位矩阵的路径。通过这样的步骤，高斯消元把$L$化为对角矩阵。一条对角矩阵的路径把各个元素变成$\pm 1$。两个元素$-1$在它们所在的平面内旋转角度$\pi$，就变成$1$。因此最多剩下一个$-1$；再在某个平面内旋转角度$\pi/2$，就能把它移到第一位。行列式始终保持符号不变。用阶梯函数$h$把各部分连接起来，路径就是光滑的。
:::

::: theorem thm:tubn-disc (圆盘定理) {lean="none: Mathlib has no isotopies between smooth embeddings"}
设$M$是一个无边界连通流形，维数为$n \geq 1$，并设$f_0, f_1 \colon D^n \to M$为光滑嵌入。

1. 若$M$可定向，并且对$M$的某个定向，两个映射都保持定向或都反转定向，则存在一个支集紧致的环境同痕$\Phi$作用于$M$，且满足$\Phi_1 \circ f_0 = f_1$。
2. 若$M$不可定向，则不加任何条件也有这样的$\Phi$。

对带边界的连通流形$X$，同样的结论对$X \setminus \partial X$中的圆盘也成立。
:::

这就是**圆盘定理**。当$n = 0$时，流形只是一个点，无需证明。

::: proof
*第1步：移动中心。* 设$\widetilde{M}$是@def:stk-orientation-cover的定向二重覆盖。它的点是点对$(p, o)$，其中$o$是$T_pM$的一个定向。一个环境同痕$\Phi$把这样的点对移到$(\Phi_1(p), d\Phi_1(o))$。若一个支集紧致的环境同痕能把一个点对移到另一个点对，就称这两个点对等价。

每类都是开的。给定$(p, o)$，并设$\psi$是从$p$的邻域$O$到$\mathbb{R}^n$的坐标图，且在$o$上为正。对每个$q \in O$，存在一个环境同痕$\Phi$，其支撑紧致地包含在$O$和$\Phi_1(p) = q$中（@lem:oint-move-points对应流形$O$）。在坐标图$\psi$中，$d(\Phi_t)$的行列式永不为$0$，且在$t = 0$上为$1$。因此，$d\Phi_1$把$o$映到$T_qM$的一个定向，使得$\psi$为正。这些数对构成$(p, o)$在$\widetilde{M}$中的一个邻域。

这些类是开集且互不相交，所以每个类也是闭集，并且是$\widetilde{M}$的若干连通分支的并。对$i = 0, 1$，设$o_i$是$\mathbb{R}^n$的标准定向在$d(f_i)_{\mathbf{0}}$下的像。若$M$不可定向，则$\widetilde{M}$连通，因此$(f_0(\mathbf{0}), o_0)$与$(f_1(\mathbf{0}), o_1)$等价。若$M$有定向，则该定向的数对构成连通流形$M$的一个副本，相反定向的数对也构成一个副本。按假设，这两个数对落在同一个副本中，因此它们等价。于是经过一个环境同痕，可以假定$f_0(\mathbf{0}) = f_1(\mathbf{0}) = p$和$o_0 = o_1$。

*步骤2：把圆盘线性化。* 设$\psi$是从$p$的邻域到$\mathbb{R}^n$的坐标图，且$\psi(p) = \mathbf{0}$，关于$o_0$为正。对小$r > 0$，像$f_i(rD^n)$落在$\psi$的定义域中。映射$x \mapsto f_i(sx)$（$s$从$1$到$r$）构成一个同痕。映射$g(x) = \psi(f_i(rx))$是$D^n$到$\mathbb{R}^n$中的嵌入，且$g(\mathbf{0}) = \mathbf{0}$。如同@lem:tubn-microscope中那样，对$S = \{\mathbf{0}\}$，映射$\tfrac1t g(tx)$是从$g$到线性映射$L = dg_{\mathbf{0}}$的同痕。由$\psi$的选取有$\det L > 0$，而@lem:tubn-gl给出从$L$到恒等映射的同痕。所以对$i = 0$和对$i = 1$，$f_i$与$\psi^{-1}|_{D^n}$同痕。

*步骤3.* 因此$f_0$与$f_1$同痕。由@thm:tubn-isotopy-extension可知，存在一个环境同痕，使得$\Phi_1 \circ f_0 = f_1$。

有边界的情况。若$X$连通，则流形$X \setminus \partial X$也连通，因为$X$中的道路可以沿领口推入内部。对它应用该定理，并把$\Phi$沿恒等映射延拓。
:::

若$M$可定向，则该条件是必要的，因为环境同痕保持定向。在莫比乌斯带中可以看到第二部分：把画有箭头的小圆盘沿中心线移动一圈。圆盘回到原处，但它的定向被反转。

::: corollary cor:tubn-disc-complement (移除一个圆盘) {lean="none: Mathlib has no isotopies between smooth embeddings"}
设$M$是无边界的连通流形，维数为$n \geq 1$。流形$M \setminus f(\operatorname{int} D^n)$在相差微分同胚的意义下不依赖于嵌入$f \colon D^n \to M$。
:::

::: proof
$f$的像也是$f \circ R$的像，而后者有相反的定向。所以可以按定理选取$f_1$的定向。
:::

对于$M = S^n$，取半球作为$f$的像。其余部分是另一个半球。因此，嵌入在$S^n$中的每个$n$-盘的内部的补集与$D^n$微分同胚。

## 连通和

设$M$和$N$是无边界的连通定向$n$维流形。从它们中各挖去一个圆盘，再把两个边界球面粘合。图@fig:tubn-sum展示了两个曲面的情形。

::: figure fig:tubn-sum {fig=g9-tubn-sum width=1.0}
两个曲面的连通和。(a) 两个环面，各自挖去一个开圆盘。(b) 把边界圆粘合，连同它们的领口一起构成一个管。橙色圆是两个领口的外端。结果的亏格是$2$。
:::

::: definition def:tubn-connected-sum (光滑流形的连通和) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$n \geq 2$，并设$M$和$N$是无边界的连通定向$n$维流形。设$f \colon D^n \to M$是保持定向的嵌入，$g \colon D^n \to N$是反转定向的嵌入。光滑流形$M$和$N$的**连通和**是
$$ M \# N = \bigl( M \setminus f(\operatorname{int} D^n) \bigr) \cup_\varphi \bigl( N \setminus g(\operatorname{int} D^n) \bigr) , \qquad \varphi = g \circ f^{-1} \colon f(S^{n-1}) \to g(S^{n-1}) . $$ {#eq:tubn-connected-sum}
:::

方向匹配。球面 $f(S^{n-1})$ 作为 $f(D^n)$ 的边界时具有一个方向，作为 $M \setminus f(\operatorname{int} D^n)$ 的边界时具有相反方向，同样的情况也适用于 $g$。因此，在两部分 $f$ 的边界上方向反转，而在 $g$ 的边界上保持了 $S^{n-1}$ 的方向。于是 $\varphi$ 反转了边界的定向。根据 @prop:tubn-gluing 的第4部分，$M \# N$ 具有与 $M$ 和 $N$ 在两部分上的方向一致的定向。

::: theorem thm:tubn-connected-sum (连通和是良定义的) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设 $n \geq 2$，设 $M$、$N$ 和 $P$ 为无边界的连通定向 $n$-流形。下述所有微分同胚均保持定向。

1. 在微分同胚意义下，$M \# N$不依赖于$f$、$g$，也不依赖于领口。它是连通的。
2. $M \# N \cong N \# M$.
3. $(M \# N) \# P \cong M \# (N \# P)$.
4. $M \# S^n \cong M$.
:::

::: proof
*第一部分.* 设$f'$和$g'$是别的嵌入。由@thm:tubn-disc可知，存在$M$的微分同胚$\alpha$和$N$的微分同胚$\beta$，满足$\alpha \circ f = f'$和$\beta \circ g = g'$。所以$\alpha$把$M \setminus f(\operatorname{int} D^n)$映到$M \setminus f'(\operatorname{int} D^n)$，$\beta$在$N$中也是如此。此外，在$f(S^{n-1})$上有$\varphi' \circ \alpha = g' \circ f'^{-1} \circ \alpha = g' \circ f^{-1} = \beta \circ \varphi$。@prop:tubn-isotopic-gluing的第2部分给出两个连通和之间的微分同胚，并且它保持定向，因为$\alpha$和$\beta$保持定向。对领口，用@prop:tubn-gluing的第3部分，它的映射也保持定向。由@prop:trnv-complement，去掉点$f(\mathbf{0})$的流形$M$是连通的，并且挖去的圆盘可以推到它的边界。所以两部分都连通，并且它们相交。

*第二部分.* 对$N \# M$，取$N$中的嵌入$g \circ R$和$M$中的嵌入$f \circ R$，配上反射$R$。它们的定向正确。粘合映射是$f \circ R \circ (g \circ R)^{-1} = \varphi^{-1}$。所以两个和是同一个空间。

*第三部分.* 由第1部分，我们可以在$N \setminus g(D^n)$中选取为与$P$求和而挖去的$M \# N$中的圆盘。同样地，在$N$的部分中选取为与$M$求和而挖去的$N \# P$中的圆盘。于是两边都是$N$去掉两个互不相交的开圆盘，并分别用同样的映射把去掉开圆盘的$M$和$P$粘到两个边界球面上。

*第4部分.* 设$\sigma$是$S^n$的反射，它交换两个半球并固定赤道。设$g$是从$D^n$到下半个半球、反转定向的微分同胚。那么$g^+ = \sigma \circ g$把$D^n$映到上半球，保持定向，并且在$S^{n-1}$上与$g$一致。流形$M$是$X_1 = M \setminus f(\operatorname{int} D^n)$和$f(D^n)$的并。由@cor:tubn-cut，它与$X_1 \cup_{\mathrm{id}} f(D^n)$微分同胚。取$X_1$和$\beta = g^+ \circ f^{-1} \colon f(D^n) \to S^n \setminus g(\operatorname{int} D^n)$上的恒等映射。在$f(S^{n-1})$上有$\varphi = g \circ f^{-1} = \beta$。所以@prop:tubn-isotopic-gluing的第2部分说明$X_1 \cup_{\mathrm{id}} f(D^n)$和$M \# S^n$微分同胚。
:::

*低维中的两个检验。* 对$n = 2$，亏格为$g$的曲面与亏格为$g'$的曲面的连通和，亏格是$g + g'$。对$n = 1$，@eq:tubn-connected-sum对两个圆仍有意义，它给出一个圆：两段弧在两端粘合。但对$M = N = \mathbb{R}$，它给出两条直线，因为直线去掉一个开区间后剩下两段。正是这个原因，定义要求$n \geq 2$。

## 定向的作用

记$-N$为取相反定向的$N$。连通和$M \# N$和$M \# (-N)$可能是不同的流形，即使忽略定向也是如此。

::: proposition prop:tubn-sum-homology (连通和的上同调) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$M$和$N$是维数为$n \geq 2$的紧致连通无边界定向流形。存在度为$1$的映射$c_M \colon M \# N \to M$和$c_N \colon M \# N \to N$，使得
$$ H^k(M) \oplus H^k(N) \to H^k(M \# N) , \qquad (x, y) \mapsto c_M^*x + c_N^*y $$ {#eq:tubn-sum-cohomology}
对$0 < k < n$是同构。若$x$和$y$的次数为正，则$c_M^*x \smile c_N^*y = 0$。若$n = 2m$，则$M \# N$的交形式是$Q_M$与$Q_N$的正交和。
:::

::: proof
设$B$是缝。设$c_M$在$M \setminus f(\operatorname{int} D^n)$的边界领口之外是恒等映射。在领口上，它把线段沿$f(D^n)$径向拉伸，使得$B$映到$f(\mathbf{0})$。另一部分也映到$f(\mathbf{0})$。以同样方式定义$c_N$。那么$(c_M, c_N)$是从$M \# N$到楔和$M \vee N$的映射，其中$f(\mathbf{0})$和$g(\mathbf{0})$是同一个点。它把$B$映到这个点，并且$B$之外是单射。所以它是商映射$M \# N \to (M \# N)/B \cong M \vee N$。$c_M$在$f(D^n)$和领口之外的正则值只有一个原像，符号为$+1$。所以$c_M$的度是$1$。

缝有双领口，所以这个对是好的。由@prop:exc-good-pair-quotient和该对的上同调形式的正合列，序列
$$ \tilde{H}^{k-1}(B) \to \tilde{H}^k(M \vee N) \to \tilde{H}^k(M \# N) \to \tilde{H}^k(B) $$ {#eq:tubn-sum-sequence}
是正合的。这里$B$是维度为$n - 1$的球面。对$0 < k < n - 1$，两端都是$0$。对$k = n - 1$，左端是$0$，序列继续为
$$ H^{n-1}(M \# N) \to H^{n-1}(B) \cong \mathbb{Z} \to H^n(M \vee N) \cong \mathbb{Z}^2 \to H^n(M \# N) \cong \mathbb{Z} \to 0 . $$ {#eq:tubn-sum-top}
从$\mathbb{Z}^2$满射到$\mathbb{Z}$的同态的核同构于$\mathbb{Z}$。所以第二个映射的像是无限的，这个映射是单射，而第一个映射是$0$。因此对$0 < k < n$，@eq:tubn-sum-cohomology是同构。

积$c_M^*x \smile c_N^*y$来自$M \vee N$上的一个积，它在$M$和$N$上的限制分别是$x \smile 0$和$0 \smile y$。所以它是$0$。对$x, x' \in H^m(M)$，次数给出
$$ \langle c_M^*x \smile c_M^*x', [M \# N] \rangle = \langle x \smile x', [M] \rangle . $$ {#eq:tubn-sum-form}
同样的结论适用于$N$，混合积则为$0$。
:::

::: example ex:tubn-forms (三维和四维的流形)
设$x \in H^2(\mathbb{C}P^2)$为生成元。在复取向下，$\langle x \smile x, [\mathbb{C}P^2] \rangle = 1$；而在相反映向下，其值为$-1$。因此，由@prop:tubn-sum-homology和$S^2 \times S^2$的交叉积@prop:cup-cross-ring可得到如下矩阵：

| 流形 | $\mathbb{C}P^2 \# \mathbb{C}P^2$ | $\mathbb{C}P^2 \# (-\mathbb{C}P^2)$ | $S^2 \times S^2$ |
| --- | --- | --- | --- |
| 相交形式 | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ | $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ | $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ |
| 取值 $Q(a, a)$ | $u^2 + v^2$ | $u^2 - v^2$ | $2uv$ |

这三个流形都是单连通的：从一个维数为$4$的流形中挖去一个球不会改变它的基本群（@prop:trnv-complement），然后应用 Seifert-van Kampen 定理。这三个流形具有相同的上同调群。第一种形式只取同一种符号，另两种形式则同时取到正、负两种符号。第三种形式只取偶数值，即$Q(a, a)$；第二种形式的取值为$1$。同伦等价在相差一个符号的意义下保持该形式，所以这三个流形中任意两个都不同伦等价。特别地，$M \# N$和$M \# (-N)$可以不同。
:::

如果两个流形中有一个不可定向，这种选择就不存在了。设$M$连通且不可定向，$f$和$g$是任意两个嵌入。把$g$换成$g \circ R$，对$\varphi = g \circ f^{-1}$产生的效果，与把$f$换成$f \circ R$相同。由@thm:tubn-disc的第2部分可知，这只把$M \# N$改变一个微分同胚。所以，当$M$或$N$不可定向时，$M \# N$不依赖定向就有定义，并且@thm:tubn-connected-sum第2至4部分的证明仍然成立。在第3部分中，如果$M$不可定向，而$N$和$P$可定向，先选取$N$和$P$的定向。

::: example ex:tubn-rp2-sum (两个射影平面)
一条线在$\mathbb{R}P^2$中的闭合管状部分是一个莫比乌斯带，由@prop:mint-one-sided可知。其余部分是一个盘：在坐标$[x, y, z]$下，这条线$z = 0$具有闭合管状部分$z^2 \leq x^2 + y^2$，其补集是$x^2 + y^2 < z^2$。因此，$\mathbb{R}P^2$去掉一个开盘后是一个闭合的莫比乌斯带。故$\mathbb{R}P^2 \# \mathbb{R}P^2$由两个莫比乌斯带沿它们的边界圆圈粘合而成。由@exr:tubn-two-discs可知，圆上的每一个微分同胚都同伦于$S^1$的一个旋转或反射。这些变换均可延拓到莫比乌斯带上。由@prop:tubn-isotopic-gluing可知，其和为莫比乌斯带的两倍，即克莱因瓶（@exr:tubn-double-mobius）。G5在@prop:cw-klein-rp2中用多边形证明了相同结论，仅相差一个同胚。
:::

::: check chk:tubn-discs
1. 在证明@thm:tubn-disc时，哪里用到了$M$连通？
2. 设$f \colon D^2 \to \mathbb{R}^2$是包含映射，记$f_1 = f \circ R$。是否存在$\mathbb{R}^2$从$f$到$f_1$的环境同痕？是否存在从像$f(D^2)$到像$f_1(D^2)$的环境同痕？
3. 三个$\mathbb{C}P^2$与一个$-\mathbb{C}P^2$的和，其相交形式是什么？
4. 证明：当$n \geq 2$时，$\mathbb{R}^n \# \mathbb{R}^n$与$S^{n-1} \times \mathbb{R}$微分同胚。
:::
