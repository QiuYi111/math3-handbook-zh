---
title: 练习
---

::: exercise exr:cpsr-line {level=1}
求方程$x_1 + 2x_2 = 2$的最小 1-范数解。对于矩阵$(1 \ \ 2)$，基追踪能恢复哪些只有一个非零元素的向量？
:::

::: exercise exr:cpsr-delta-one {level=1}
一个矩阵的两列范数分别为$1$和$1.1$。$\delta_1$是多少？应把矩阵除以哪个数，才能使$\delta_1$尽可能小？
:::

::: exercise exr:cpsr-supports {level=1}
长度为$256$的向量有多少个大小为$8$的支撑集？如果每秒检验一百万个，计算机检验所有支撑集需要多长时间？
:::

::: exercise exr:cpsr-net-count {level=1}
对$\rho = \frac14$和$s = 2$计算@lem:cpsr-net中的界$\big( 1 + \frac2\rho \big)^s$。要使这个$\rho$成立，单位圆上等间距点构成的网需要多少个点？
:::

::: exercise exr:cpsr-coherence {level=2}
证明@prop:cpsr-coherence。对单位列向量证明$\delta_2 = \mu$。
:::

::: exercise exr:cpsr-disjoint {level=2}
证明@lem:cpsr-disjoint。当$\mathbb{K} = \mathbb{R}$且$u, v$是单位向量时，利用$4 \langle u, v \rangle = \lVert u + v \rVert^2 - \lVert u - v \rVert^2$。然后把复数情形化归为乘积的实部。
:::

::: exercise exr:cpsr-net {level=2}
通过比较体积证明@lem:cpsr-net。证明中在哪里用到了点数尽可能大这一条件？
:::

::: exercise exr:cpsr-injective {level=2}
设$2k \le N$。证明当$\delta_{2k} < 1$时，一个矩阵会把不同的$k$-稀疏向量映成不同的数据。再证明这一性质成立当且仅当任意$2k$列都线性无关，并且此时有$m \ge 2k$。
:::

::: exercise exr:cpsr-prony-hand {level=2}
对数据$3, 5, 9, 17$运行取$k = 2$的 Prony 方法。序列的下一个数是多少？
:::

::: exercise exr:cpsr-large-constant {level=2}
找一个满足$1$阶零空间性质且满足$\delta_2 \ge 0.9$的矩阵。为什么这不与@thm:cpsr-exact-recovery矛盾？
:::

::: exercise exr:cpsr-quotient {level=2}
设$A$是实$m \times N$矩阵。对$A$的值域中的$w$，令$\lVert w \rVert_A$为使$\lVert z \rVert_1$满足$Az = w$的最小值。证明它是这个值域上的范数。
:::

::: exercise exr:cpsr-concentration {level=3}
证明 @lem:cpsr-concentration。

1. 对标准正态变量$g$，证明当$\lambda < \frac12$时$\mathbb{E} e^{\lambda g^2} = (1 - 2\lambda)^{-1/2}$成立。
2. 用$\lambda = \frac{t}{2(1+t)}$来估计$\mathbb{P}(\lVert Ax \rVert^2 \ge 1 + t)$。
3. 用同样的方法估计$\mathbb{P}(\lVert Ax \rVert^2 \le 1 - t)$。
:::

::: exercise exr:cpsr-prony {level=3}
证明@prop:cpsr-prony。写出$H_n = V D V^{\mathsf T}$，其中$D$是以$x$的非零元素为对角元的对角矩阵。
:::

::: exercise exr:cpsr-signs {level=3}
证明@prop:cpsr-signs的第一个结论。设$Z = \sum_j x_j \varepsilon_j$，其中$\lVert x \rVert = 1$，各随机符号相互独立；再设$g$是标准正态变量。

1. 通过展开两个幂，证明当$q = 0, 1, 2, \dots$时$\mathbb{E} Z^{2q} \le \mathbb{E} g^{2q}$，其中把$g$写成$\sum_j x_j g_j$。由此推出上尾界。
2. 用$e^{-s} \le 1 - s + \frac{s^2}{2}$于$s \ge 0$，证明$\mathbb{E} e^{-\lambda Z^2} \le e^{-\lambda + 3\lambda^2/2}$对$\lambda \ge 0$成立。取$\lambda = \frac t3$，推导下尾界。
:::

::: exercise exr:cpsr-stable-exact {level=3}
设$\delta_{2k} < \sqrt2 - 1$。由@thm:cpsr-stable-recovery推出：每个$k$-稀疏的$x$都是基追踪关于$y = Ax$的唯一解，且$A$具有$k$阶零空间性质。然后直接证明：具有该性质的矩阵对所有$x$及基追踪关于$y = Ax$的每个解$z$都满足$\lVert z - x \rVert_1 \le \frac{2(1 + \gamma)}{1 - \gamma} \sigma_k(x)_1$。这里$\gamma < 1$是$\frac{\lVert h_S \rVert_1}{\lVert h_{S^c} \rVert_1}$对零空间中非零$h$和$|S| \le k$所取的最大值。
:::

::: exercise exr:cpsr-double {level=3}
设$k$为偶数，且$2k \le N$。证明$\delta_{2k} \le 4 \delta_k$。把一个$2k$-稀疏向量切成四块，每块含$\frac k2$个元素。
:::

::: exercise exr:cpsr-fourier {level=4 source=rudelsonvershynin2008}
如@prop:cpsr-fourier所述，取傅里叶矩阵的随机行。

1. 证明$\mathbb{E} A^* A = I$，且所有列的范数为$1$。
2. 对$\langle a_i, a_j \rangle$和@prop:cpsr-coherence的实部与虚部应用 Hoeffding 不等式（@thm:hoeffding），证明当$m \ge 4 k^2 \delta^{-2} \log \frac{2N^2}{\eta}$时，至少有$1 - \eta$的概率有$\delta_k \le \delta$。
3. 写一份两页的报告，说明鲁德尔森和维尔希宁如何把$k^2$换成$k$乘以对数的某次幂。
:::

::: exercise exr:cpsr-polytopes {level=4 source=donohotanner2009}
设 $C = \{x \in \mathbb{R}^N : \lVert x \rVert_1 \le 1\}$，设 $A$ 为一个实数 $m \times N$ 矩阵。

1. 设$x$为$k$-稀疏，且$\lVert x \rVert_1 = 1$。证明：$x$是$y = Ax$的基追踪解，当且仅当$Ax$是凸集$AC$的边界点（相对于$A$的值域）。
2. $C$有多少个含$k$个角的面？假设任意$m$列都线性无关，且不含$0$的超平面至多包含$\pm a_1, \dots, \pm a_N$中的$m$个点。解释为什么"支持集和符号模式"的恢复对中有多少组，等于两个面的数量之比。
3. 写一份报告，说明 Donoho 和 Tanner 如何为大的$N$找出边界。
:::

::: exercise exr:cpsr-sharp {level=4 source=caizhang2014}
$\delta_{2k}$最大能有多大？

1. 设$h = \frac{1}{\sqrt6} (2, 1, 1)$，设$P = I - hh^{\mathsf T}$，且设$A = cP$满足$c > 0$。证明基追踪不能将$e_1$作为唯一解恢复。
2. 求$P_S^{\mathsf T} P_S$在所有含两个元素的$S$中的最小和最大特征值。选择$c$使得$\delta_2$尽可能小，并证明此时$\delta_2 = \frac57$。
3. 写一份报告，介绍蔡和孙用来证明$\frac{1}{\sqrt2}$是最佳常数的那些矩阵。
:::

::: exercise exr:cpsr-compute {level=2 compute=true}
重复@fig:cpsr-experiment的实验，取$k = 4$、$8$和$16$，用$N = 256$组$200$个配对。对每个$k$，找出能恢复至少一半向量的最小偶数$m$。把它与$k \log \frac{eN}{k}$比较。
:::

::: exercise exr:cpsr-lean {level=2 lean=true}
设$t_1, \dots, t_4$为互不相同的实数。在 Lean 中证明：元素为$t_i^{\,j}$（$0 \le j \le 3$）的$4 \times 4$矩阵行列式非零。这对以$(1, t_i, t_i^2, t_i^3)$和$2$-稀疏向量为列的矩阵说明了什么？
:::

::: lean exr:cpsr-lean
:::

## 说一说

- 向朋友解释：为什么一张照片可以用少数几个数存储，以及为什么能用少数几个数测量它令人惊讶。
- 与小组讨论：医生询问一次短时间扫描的图像是否正确。你们的回答中，哪些部分是定理，哪些部分是经验？
- 用分块图教别人证明@thm:cpsr-exact-recovery。为什么要把每一块与它前面的一块比较？
- 项目：取一个长度为$100$、有$5$个非零元的向量，把它藏进$m$个随机和中，并把和交给伙伴，伙伴用线性规划程序来求解。当$m$小到什么程度时，伙伴会失败？
