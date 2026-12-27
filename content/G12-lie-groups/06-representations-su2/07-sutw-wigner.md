---
title: 旋转的矩阵
---

::: definition def:sutw-wigner (Wigner 矩阵）{lean="none: 该定义用到 SU(2) 的表示 V_m"), which this library has not defined yet"}
**维格纳矩阵** $D^m(g)$ 是 $g \in SU(2)$ 在 $V_m$ 上、关于基 $p_0, \dots, p_m$（属于 @eq:sutw-basis）的矩阵，其行和列从 $0$ 开始编号：
$$ gp_k = \sum_{j=0}^m D^m_{jk}(g) \, p_j . $$ {#eq:sutw-wigner}
:::

所以$D^m(gh) = D^m(g)D^m(h)$，且$D^m(g)$是酉矩阵（@prop:sutw-scalar-product）。由@ex:sutw-small得$D^1(g) = g$。由@eq:sutw-torus-action知$D^m(d(t))$是对角矩阵，对角元素为$e^{i(m-2j)t}$。乘积$d(\alpha/2)\,r(\beta)\,d(\gamma/2)$有$a = e^{i(\alpha+\gamma)/2}\cos\frac\beta2$和$b = -e^{i(\alpha-\gamma)/2}\sin\frac\beta2$。因此每个$g$都有这种形式，其中$0 \le \beta \le \pi$，且$\alpha$和$\gamma$都是实数。这些是$\rho(g)$的欧拉角（参见@ex:lhaa-euler）。因此$D^m_{jk}(g) = e^{i(m-2j)\alpha/2}\,D^m_{jk}(r(\beta))\,e^{i(m-2k)\gamma/2}$，只需处理绕$y$轴的旋转$r(\beta)$。

::: theorem thm:sutw-wigner-formula (矩阵元) {lean="none: the statement uses Wigner matrices, which this library has not defined yet"}
设$g$如@eq:sutw-element所示
$$ D^m_{jk}(g) = \sqrt{(m-j)!\,j!\,(m-k)!\,k!} \; \sum_s \frac{a^{m-k-s}\,(-\bar b)^s\,\bar a^{\,j-s}\,b^{k-j+s}}{(m-k-s)!\;s!\;(j-s)!\;(k-j+s)!} , $$ {#eq:sutw-wigner-formula}
其中$s$遍历使所有阶乘都没有负自变量的整数。对$r(\beta)$，令$a = \cos\frac\beta2$和$b = -\sin\frac\beta2$。
:::

::: proof
写$u = -z_1$。由@eq:sutw-action，$g$把$z_2$变为$az_2 - \bar bu$，把$u$变为$bz_2 + \bar au$。所以
$$ gp_k = \frac{(az_2 - \bar bu)^{m-k}(bz_2 + \bar au)^k}{\sqrt{(m-k)!\,k!}} . $$
我们取$u$在$s$个一次因式中和$j - s$个二次因式中的乘积。所以分子中$z_2^{m-j}u^j$的系数为$\sum_s \binom{m-k}{s}\binom{k}{j-s}\,a^{m-k-s}(-\bar b)^s\,b^{k-j+s}\,\bar a^{\,j-s}$。由于$z_2^{m-j}u^j = \sqrt{(m-j)!\,j!}\,p_j$，这给出@eq:sutw-wigner-formula。
:::

矩阵$D^m(r(\beta))$是实矩阵，因此是正交矩阵。对于旋转$90^\circ$和$m = 4$
$$ D^4\big( r(\tfrac\pi2) \big) = \begin{pmatrix} \frac14 & -\frac12 & \frac{\sqrt6}4 & -\frac12 & \frac14 \\ \frac12 & -\frac12 & 0 & \frac12 & -\frac12 \\ \frac{\sqrt6}4 & 0 & -\frac12 & 0 & \frac{\sqrt6}4 \\ \frac12 & \frac12 & 0 & -\frac12 & -\frac12 \\ \frac14 & \frac12 & \frac{\sqrt6}4 & \frac12 & \frac14 \end{pmatrix} . $$ {#eq:sutw-ninety}

## 中间的矩阵元

次数为$l$的勒让德多项式是$P_l(x) = \frac{1}{2^l\,l!}\,\frac{d^l}{dx^l}(x^2 - 1)^l$。因此$P_0 = 1$，$P_1 = x$，$P_2 = \frac12(3x^2 - 1)$。

::: proposition prop:sutw-middle (中间的矩阵元) {lean="none: the statement uses Wigner matrices, which this library has not defined yet"}
1. $D^{2l}_{ll}(r(\beta)) = P_l(\cos\beta)$.
2. 函数$P_l(z)$在$S^2$上，属于$\mathcal{H}_l$；且相差一个常数因子，它是$\mathcal{H}_l$中绕$z$轴的旋转都不变的唯一元素。
:::

::: proof
*第一部分.* 设$x = \cos\beta$，则$\cos^2\frac\beta2 = \frac{1+x}2$且$\sin^2\frac\beta2 = \frac{1-x}2$。当$m = 2l$且$j = k = l$时，公式为
$$ D^{2l}_{ll}(r(\beta)) = \frac{1}{2^l} \sum_{s=0}^l \binom ls^2 (x+1)^{l-s}(x-1)^s . $$
对$(x-1)^l(x+1)^l$求$l$阶导数的乘积法则给出$P_l(x)$的相同和式。

*第二部分.* 设$\mathbf{e}_3 = (0, 0, 1)$，并对$j = 0, \dots, 2l$定义$f_j(\rho(g)\mathbf{e}_3) = \overline{D^{2l}_{jl}(g)}$。保持$\mathbf{e}_3$不变的旋转来自$d(t)$。它们通过$1$作用在$p_l$上，所以$D^{2l}(g\,d(t))$的第$l$列就是$D^{2l}(g)$的那一列，因此$f_j$是良定义的。对$h \in SU(2)$，有$D^{2l}(h^{-1}g) = D^{2l}(h)^*D^{2l}(g)$，所以$hf_j = \sum_k D^{2l}_{kj}(h)f_k$。因此$p_j \mapsto f_j$是从$V_{2l}$到$S^2$上连续函数空间的$G$-映射。它不是$0$，因为$f_l(\mathbf{e}_3) = 1$。所以它的像是同构于$V_{2l}$的。由@lem:sutw-orthogonal知，当$k \ne l$时，它与$\mathcal{H}_k$正交；由@thm:sutw-harmonics知，它属于$\mathcal{H}_l$。函数$f_l$对应于$p_l$，所以绕$z$轴的旋转保持它。在高度$z = \cos\beta$处，由第一部分，它的值是$P_l(z)$，因为角$\alpha$和$\gamma$不改变中间矩阵元。权$0$在$V_{2l}$中出现一次，所以它是唯一的。
:::

::: example ex:sutw-ninety (在$\mathcal{H}_2$上旋转$90^\circ$)
$5 \times 5$矩阵的中间矩阵元是$P_2(0) = -\frac12$。用多项式来检验。该旋转把$2z^2 - x^2 - y^2$变为$2x^2 - y^2 - z^2 = -\frac12(2z^2 - x^2 - y^2) + \frac32(x^2 - y^2)$。@fig:sutw-wigner给出了对各个角度的矩阵元。
:::

::: figure fig:sutw-wigner {fig=g12-sutw-wigner width=1.0}
$0 \le \beta \le \pi$时$D^4(r(\beta))$的矩阵元。左图：为$k = 0, \dots, 4$时的第$j = 0$行。右图：中间行$j = 2$。它在$k = 2$处的矩阵元为$P_2(\cos\beta)$，在$\beta = 90^\circ$（圆点）处的值为$-\frac12$。虚线曲线属于$k = 3$和$k = 4$。右图中$k = 0$和$k = 4$的曲线相等。
:::

::: pitfall pit:sutw-conventions (其他书籍中的表格)
使用印好的表格之前，先用$m = 1$检验它。各书的基向量顺序、基向量的符号以及旋转方向可能不同。每种改变都会把$D^m$换成另一个矩阵，常常是它的转置。
:::

::: check chk:sutw-wigner
1. 用@eq:sutw-wigner-formula和@prop:sutw-middle计算$D^2_{11}(r(\beta))$。
2. $D^m(r(\beta))$中哪些项在$\beta = 0$处不是$0$，哪些在$\beta = \pi$处呢？
3. 用$D^m(g)$表示$\chi_m(g)$是什么？对$m = 4$和绕$y$轴旋转$90^\circ$的情况进行检验。
:::
