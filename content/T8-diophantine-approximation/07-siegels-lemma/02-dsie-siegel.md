---
title: 带连续极小值的西格尔引理
---

@lem:dgsc-siegel中的界$(NA)^{M/(N-M)}$只用到系数的大小。对于@ex:dgsc-two-equations的方程组，它是$7.348$，但存在大小为$1$的解。整数解构成一个格子，第1章说明了它的短向量有多长。

本节中$1 \leq M < N$，$A$是一个秩为$M$的$M \times N$整数矩阵。设$V = \{x \in \mathbb{R}^N : Ax = 0\}$是维数为$N - M$的空间，并设$\Lambda = V \cap \mathbb{Z}^N$。我们使用长度$\lvert x\rvert_2 = (x_1^2 + \dots + x_N^2)^{1/2}$，等距映射$V \to \mathbb{R}^{N-M}$将格子映到$V$上。若$B$是一个$N \times r$矩阵，其列是维数为$r$的空间中一个格子的基，则其共体积为$\sqrt{\det(B^{\mathsf T}B)}$。

## 余体积

$A$的*子式*是由其$M$列组成的$M \times M$行列式。它们并不全为零。

::: proposition prop:dsie-kernel-lattice (解的格子) {lean="none: the pinned Mathlib has the covolume of a lattice that spans the space, and no Cauchy-Binet formula"}
设$D$是$A$的所有子式的最大公约数。则$\Lambda$是$V$中的格子，且
$$ \operatorname{covol}(\Lambda) = \frac{\sqrt{\det(AA^{\mathsf T})}}D . $$ {#eq:dsie-covolume}
数$\det(AA^{\mathsf T})$是各子式的平方和。
:::

::: proof
最后一句话是$A$和$A^{\mathsf T}$的柯西-比奈公式（A2，@cor:wedge-cauchy-binet）。

由@thm:fab-smith(A3)，存在行列式为$\pm1$的整数矩阵$P$和$Q$，使得$PAQ = (\Delta \mid 0)$，其中$\Delta$是对角$M \times M$矩阵，对角元为$d_1, \dots, d_M > 0$。由@prop:fab-smith-minors得$d_1 \cdots d_M = D$。设$Q_2$为$Q$的最后$N - M$列组成的矩阵，设$A'$为$Q^{-1}$的前$M$行组成的矩阵。

*$\Lambda$的一组基。* 对$x \in \mathbb{Z}^N$，令$z = Q^{-1}x \in \mathbb{Z}^N$。则$PAx = (\Delta \mid 0)z$。因此$Ax = 0$当且仅当$z_1 = \dots = z_M = 0$，这意味着$x$是$Q_2$各列的整系数线性组合。所以这些列构成$\Lambda$的基。它们是$N - M$个线性无关的向量，所以$\Lambda$是$V$中的格子。

*两个行列式。* 我们有$A = P^{-1}(\Delta \mid 0)Q^{-1} = P^{-1}\Delta A'$。因此
$$ \det(AA^{\mathsf T}) = \det(\Delta)^2\det(A'A'^{\mathsf T}) = D^2\det(A'A'^{\mathsf T}) . $$ {#eq:dsie-divide}
还需证明$\det(A'A'^{\mathsf T}) = \det(Q_2^{\mathsf T}Q_2)$，因为右边是$\operatorname{covol}(\Lambda)^2$。设$T = (A'^{\mathsf T} \mid Q_2)$是一个$N \times N$矩阵，$A''$为$Q^{-1}$的最后$N - M$行组成的矩阵。由$Q^{-1}Q = I$可直接读出$A'Q_2 = 0$和$A''Q_2 = I$。所以
$$ Q^{-1}T = \begin{pmatrix} A'A'^{\mathsf T} & 0 \\ A''A'^{\mathsf T} & I \end{pmatrix}, \qquad T^{\mathsf T}T = \begin{pmatrix} A'A'^{\mathsf T} & 0 \\ 0 & Q_2^{\mathsf T}Q_2 \end{pmatrix} . $$
第一个矩阵给出$\det(T) = \pm\det(A'A'^{\mathsf T})$。第二个矩阵给出$\det(T)^2 = \det(A'A'^{\mathsf T})\det(Q_2^{\mathsf T}Q_2)$。由于由@eq:dsie-divide知$\det(A'A'^{\mathsf T}) \neq 0$，两个行列式相等。
:::

为什么会看到$D$？方程$x + 2y + 3z = 0$和$2x + 4y + 6z = 0$的解相同。第二行的长度分别是$\sqrt{56}$和$D = 2$，两者的商都是$\sqrt{14}$。在@fig:dsie-kernel中，这个格子的基本单元面积是$\sqrt{14} = 3.741\ldots$

::: figure fig:dsie-kernel {fig=t8-dsie-kernel width=0.8}
方程$x + 2y + 3z = 0$的整数解画在其所在平面上，没有变形。向量$(1, 1, -1)$和$(2, -1, 0)$构成一组基。阴影单元的面积是$\sqrt{3 \cdot 5 - 1} = \sqrt{14}$。
:::

## 许多短解

设$V_r$为$\mathbb{R}^r$中单位球的体积，并设
$$ c(N) = \max_{1 \leq r < N}\frac{2^r}{V_r} . $$ {#eq:dsie-cn}
例如$c(3) = \frac4\pi$和$c(4) = \frac6\pi$。

::: theorem thm:dsie-siegel (对所有解的西格尔引理) {lean="none: Mathlib has only the bound for one solution, Int.Matrix.exists_ne_zero_int_vec_norm_le"}
设$A$是一个秩为$M < N$的$M \times N$整数矩阵，$D$为其各子式的最大公约数。方程组$Ax = 0$有$N - M$个线性无关的解$x_1, \dots, x_{N-M} \in \mathbb{Z}^N$，满足
$$ \prod_{i=1}^{N-M}\lvert x_i\rvert_2 \leq c(N)\,\frac{\sqrt{\det(AA^{\mathsf T})}}D . $$ {#eq:dsie-siegel}
由于$\lvert x\rvert_\infty \leq \lvert x\rvert_2$，同样的界对$\lvert x_i\rvert_\infty$的乘积也成立。
:::

::: proof
设$r = N - M$，并通过等距映射将$V$与$\mathbb{R}^r$等同。设$K$为单位球，其体积为$V_r$。由@prop:dgeo-minima-attained，存在线性无关的$x_1, \dots, x_r \in \Lambda$，满足$\lvert x_i\rvert_2 = \lambda_i$，它们是$K$的相继极小值。球是椭球，所以@thm:dgeo-second-theorem的第2部分给出$\lambda_1 \cdots \lambda_rV_r \leq 2^r\operatorname{covol}(\Lambda)$。再利用@eq:dsie-covolume和$2^r/V_r \leq c(N)$。
:::

常数$c(N)$只依赖于$N$。最小的$x_i$至多是所有这些极小值的几何平均，因此存在非零解$x \neq 0$，满足
$$ \lvert x\rvert_\infty \leq \Bigl(c(N)\sqrt{\det(AA^{\mathsf T})}/D\Bigr)^{1/(N-M)} . $$ {#eq:dsie-one-solution}
若所有系数都不超过$a$，则$\sqrt{\det(AA^{\mathsf T})} \leq (\sqrt N\,a)^M$，即各行长度的乘积。因此当$a$较大时，这个界与简单引理具有关于$a$的相同幂次。好处体现在其他解以及共体积较小的方程组上。

::: pitfall pit:dsie-not-a-basis (线性无关的解不必构成一组基)
向量$x_i$张成$V$，但未必生成$\Lambda$。在@ex:dgeo-not-a-basis中，没有一组基能达到这些极小值。要找一组基，需要更大的常数。
:::

::: example ex:dsie-kernel-six (第5.3节的方程组)
设$A$的行分别为$(3, -7, 2, 9, -4, 1)$和$(5, 1, -8, 2, 6, -3)$。则
$$ AA^{\mathsf T} = \begin{pmatrix} 160 & -17 \\ -17 & 139 \end{pmatrix}, \qquad \det(AA^{\mathsf T}) = 21951 . $$
$15$阶子式中有两个，一个等于$38$，来自第$1, 2$列；另一个等于$-39$，来自第$1, 4$列。因此$D = 1$，共体积是$\sqrt{21951} = 148.158\ldots$。这四个解线性无关：
$$ \begin{aligned} b_1 &= (1, 1, 0, 0, -1, 0) , & b_2 &= (1, 0, 1, 0, 2, 3) , \\ b_3 &= (2, -2, 2, -2, 1, -2) , & b_4 &= (0, 2, 3, 2, 2, -2) . \end{aligned} $$
它们的标量积矩阵的行列式为$21951$。所以$b_1, \dots, b_4$是$\Lambda$的一组基。它们的长度$\sqrt3$、$\sqrt{15}$、$\sqrt{21}$和$5$就是四个极小值。它们的乘积是$153.704\ldots$，@thm:dsie-siegel给出$\frac{32}{\pi^2}\sqrt{21951} = 480.371\ldots$。在最大范数下，乘积是$1 \cdot 3 \cdot 2 \cdot 3 = 18$。
:::

函数`Kernel`在`examples/T8/auxiliary`中利用欧几里得算法，逐个求出这样的基。

## 精确形式

对于上确界范数，常数$c(N)$可以被$1$替代。

::: theorem thm:dsie-bombieri-vaaler (Bombieri 与 Vaaler) {lean="none: the pinned Mathlib has no volumes of slices of a cube and no successive minima"}
设$A$是一个秩为$M < N$的$M \times N$整数矩阵，$D$为其各子式的最大公约数。方程组$Ax = 0$有$N - M$个线性无关的解$x_i \in \mathbb{Z}^N$，满足
$$ \prod_{i=1}^{N-M}\lvert x_i\rvert_\infty \leq \frac{\sqrt{\det(AA^{\mathsf T})}}D . $$ {#eq:dsie-bombieri-vaaler}
:::

这就是$\mathbb{Q}$上的**邦贝里-瓦勒定理** [@bombierivaaler1983]。我们只叙述而不证明，其后的证明也不会用到它。证明用立方体代替球：立方体$\lvert x\rvert_\infty \leq 1$与$V$相交的部分，体积至少是$2^{N-M}$。常数$1$是最优的，方程$x_N = 0$说明了这一点。

该定理在次数为$d$的数域$K$上也成立。设$\lvert\cdot\rvert_v$为$K$的归一化绝对值，如@def:dbak-height所述。对$x \in K^N$，$x \neq 0$，令$H(x) = \prod_v\max_j\lvert x_j\rvert_v^{1/d}$。矩阵的大小为
$$ H_2(A) = \Bigl(\prod_{v \nmid \infty}\max_J\lvert\det A_J\rvert_v \cdot \prod_{\sigma}\det\bigl(\sigma(A)\,\overline{\sigma(A)}^{\mathsf T}\bigr)^{1/2}\Bigr)^{1/d} . $$
这里 $A_J$ 遍历 $A$ 的 $M \times M$ 个部分，而 $\sigma$ 遍历 $K$ 到 $\mathbb{C}$ 的嵌入。于是 $Ax = 0$ 在 $\mathcal{O}_K^N$ 中有 $N - M$ 个线性无关的解，满足
$$ \prod_{i=1}^{N-M}H(x_i) \leq \lvert d_K\rvert^{(N-M)/(2d)}H_2(A) , $$ {#eq:dsie-bv-field}
其中$d_K$是$K$的判别式 [@bombierigubler2006，第2.9节]。当$K = \mathbb{Q}$时，它就是@eq:dsie-bombieri-vaaler。判别式代替了@cor:dgsc-siegel-number-field中的常数$c_K$。@exr:dsie-quadratic-siegel对实二次域证明了这类界的一个较弱版本。

::: check chk:dsie-siegel
1. 求$6x + 10y + 15z = 0$的整数解所成格子的共体积，以及$6x + 10y = 0$在$\mathbb{Z}^2$中的整数解所成格子的共体积。
2. 计算 $c(5)$，并说明哪个 $r$ 的值最大。
3. 为什么需要假设$A$的秩为$M$，才能使用@thm:dsie-siegel？
:::
