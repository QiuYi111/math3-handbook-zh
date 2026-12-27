---
title: 练习
---

矩阵$A$是可测的，并满足@eq:ewk-elliptic。若无其他说明，其中$a_0$和$a_1$，且$n \ge 2$。“解”指$\operatorname{div}(A \nabla u) = 0$的弱解。

::: exercise exr:edg-hundred {level=1}
设 $a_0 = 1$ 和 $a_1 = 100$。

1. @prop:edg-sharp-exponent的解的指数是多少？在哪个以$0$为中心的球内$|u| \le \frac12$？
2. @eq:edg-quadrant-exponent对热导率为$100$和$1$的四个象限给出什么指数？
:::

::: exercise exr:edg-threshold {level=1}
设$C > 0$、$b > 1$，并设$y_{k+1} = C b^k y_k^2$对$k \ge 0$成立。求@lem:edg-fast-convergence的阈值。若$y_0$等于该阈值，数列会怎样？若$y_0$是其两倍，又会怎样？
:::

::: exercise exr:edg-means {level=1}
一块板由两种材料组成，热导率分别为$1$和$9$，各占一半。求两个方向的层状结构和棋盘形结构的混合热导率。现在材料按任意周期图案混合。当$|e| = 1$时，$\bar A e \cdot e$介于哪两个数之间？
:::

::: exercise exr:edg-liouville-bounded {level=1}
设$u$是$\mathbb{R}^n$中的一个解。

1. 用@eq:edg-holder证明：若$u$有界，则它是常数。
2. 设$\gamma$为@thm:edg-holder的指数。证明$|u(x)| \le K (1 + |x|)^\beta$结合$\beta < \gamma$已足够。
3. 证明$\beta < 1$不够。
:::

::: exercise exr:edg-sequence-proof {level=2}
证明@lem:edg-fast-convergence。再证明：若$y_{j+1} = K b^j y_j^{1 + \beta}$且$y_0$是阈值，则$y_j \le b^{-j/\beta} y_0$对所有$j$取等号。
:::

::: exercise exr:edg-positive-subsolution {level=2}
设$u \in H^1(B_R)$在$B_R$中满足$u \ge 0$和$-\operatorname{div}(A \nabla u) \le 0$，并设$\eta \in C_c^\infty(B_R)$。

1. 证明$\int \eta^2 |\nabla u|^2 \, dx \le \frac{4 a_1^2}{a_0^2} \int u^2 |\nabla \eta|^2 \, dx$。
2. 证明$u \ge 0$是必要的：取$n \ge 3$、$A = I$和$u_k = -\min(|x|^{2-n}, k)$，并令$k \to \infty$。
:::

::: exercise exr:edg-positive-part {level=2}
设$u \in H^1(U)$在$U$中满足$-\operatorname{div}(A \nabla u) \le 0$。

1. 证明$u_+$满足相同的不等式。以$\varphi \, h_\varepsilon(u)$为例，其中$h_\varepsilon(s) = \min(\frac{s_+}{\varepsilon}, 1)$和$\varphi \in C_c^\infty(U)$，$\varphi \ge 0$。
2. 证明若$u$是解，则$|u|$也满足它。
3. 两个解的最小值是亚解还是超解？
:::

::: exercise exr:edg-harnack-line {level=2}
设$a$在$(-1, 1)$上关于$a_0 \le a \le a_1$可测，且$u \ge 0$是$(a u')' = 0$在$(-1, 1)$中的弱解。证明
$$ \max_{[-1/2, 1/2]} u \le \Big( 1 + \frac{2 a_1}{a_0} \Big) \min_{[-1/2, 1/2]} u . $$
求使等号成立的$a$和$u \ne 0$。
:::

::: exercise exr:edg-layers {level=2}
设 $A(y) = k(y_1) I$，其中 $k$具有周期 $1$ 和 $a_0 \le k \le a_1$。求解 @eq:edg-cell 中的 $e = e_1$ 和 $e = e_2, \dots, e_n$。证明 $\bar A$ 是一个对角矩阵，且其元素分别是 $k$ 的调和平均与算术平均。
:::

::: exercise exr:edg-loglog {level=3}
设$u = \log L$，其中$L = 1 - \log |x|$在$B_1$上。

1. 求$x \ne 0$时的$f = -\Delta u$。证明$f \in L^{n/2}(B_1)$，并证明当$s > \frac n2$时$f \notin L^s(B_1)$。
2. 证明：若$n \ge 3$，则$u \in H_0^1(B_1)$是$-\Delta u = f$在$B_1$中的弱解。
3. 因此@thm:edg-bounded中的哪个条件是精确的？对$q = n$，证明在哪一步失效？
:::

::: exercise exr:edg-turn {level=3}
证明@prop:edg-checkerboard。设$J$为平面旋转$90$度，设$k$为棋盘形的标量热导率，并设$\sigma = k (e + \nabla \chi_e)$。

1. 证明当$\psi \in H_{\mathrm{per}}^1$时$J \sigma = J \bar A e + \nabla \psi$成立。为此，在$H_{\mathrm{per}}^1$中解$\Delta \psi = \operatorname{div} J\sigma$，并证明其余部分是常数。
2. 设$\bar B$为$\frac1k$的均匀化系数。证明$\bar B = J \bar A^{-1} J^{-1}$。
3. 证明$\bar B = \frac{1}{ab} \bar A$。
4. 证明由对称性可得$\bar A = cI$，其中$c > 0$。求$c$。
:::

::: exercise exr:edg-hole-filling {level=3}
设$n = 2$，并设$u$是$B_R$中的解。只用@exr:edq-hole和@thm:esc-campanato证明：$u$在$B_{R/2}$上是霍尔德连续的，其指数只依赖于$a_0$和$a_1$。为什么该证明对$n \ge 3$不成立？
:::

::: exercise exr:edg-removable {level=3}
设$u$在$B_1 \setminus \{0\}$上有界，对每个$\varepsilon \in (0, 1)$有$u \in H^1(B_1 \setminus \bar B_\varepsilon)$，并设$u$是$B_1 \setminus \{0\}$中的解。

1. 证明$u \in H^1(B_{1/2})$。用在点$0$附近为$0$且能量小的函数（@exr:esb-point-capacity）。
2. 证明$u$是$B_1$的一个解。
3. 在平面中，找一个矩阵$A$和一个$B_1 \setminus \{0\}$中的无界解$u$，满足$|u| \le |x|^{-1/10}$。
:::

::: exercise exr:edg-half-space {level=3}
设$H = \{ x_n > 0 \}$。设$u \ge 0$在$\bar H$上连续，且在$\partial H$上满足$u = 0$，对每个$R$有$u \in H^1(H \cap B_R)$，并设$u$是$H$内的一个解。设$M(r) = \max_{\bar H \cap \bar B_r} u$。

1. 存在一个$\eta \in (0, 1)$，它仅依赖于$n$、$a_0$和$a_1$，且对所有$r > 0$满足$M(\frac r4) \le (1 - \eta) M(r)$。
2. 由此可得$u = 0$，或对$r \ge 1$得到$M(r) \ge c \, r^\gamma$，其中$c, \gamma > 0$。
3. 对每个$\alpha \in (0, 1)$，在平面中找出一个满足$M(r) = r^\alpha$的例子。
:::

::: exercise exr:edg-degiorgi {level=4 source=degiorgi1957}
设$g \colon U \times \mathbb{R}^n \to \mathbb{R}$关于$x$可测，关于$p$连续，并满足$a_0 |p|^2 \le g(x, p) \le a_1 |p|^2$。它不必是凸函数。设$u \in H^1(U)$对所有$v \in u + H_0^1(U)$满足$\int_U g(x, \nabla u) \, dx \le \int_U g(x, \nabla v) \, dx$。

1. 设$B_r \Subset U$，$\rho < r$，且设$\eta \in C_c^\infty(B_r)$是$B_\rho$上取值为$1$的函数，满足$0 \le \eta \le 1$和$|\nabla \eta| \le \frac{C}{r - \rho}$。比较$u$与$u - \eta (u - k)_+$。证明对$w = (u - k)_+$成立
$$ \int_{B_\rho} |\nabla w|^2 \, dx \le C \int_{B_r \setminus B_\rho} |\nabla w|^2 \, dx + \frac{C}{(r - \rho)^2} \int_{B_r} w^2 \, dx . $$
2. 去掉右边半径$\rho < r$的第一个积分。
3. 可得$u$在$U$中满足霍尔德连续性。
4. 阅读德吉奥吉的论文。他证明了哪类函数的霍尔德连续性？他在哪里使用了@lem:edg-isoperimetric的不等式？
:::

::: exercise exr:edg-nash {level=4 source=nash1958}
设$A$在$\mathbb{R}^n$上对称且光滑，且在球域外为常数。设$u(x, t) \ge 0$是$\partial_t u = \operatorname{div}(A \nabla u)$在$t > 0$下的解，且在无穷远处及其导数均快速衰减。

1. 证明纳什不等式 $\lVert v \rVert^{2 + 4/n} \le C \lVert \nabla v \rVert^2 \, \lVert v \rVert_{L^1}^{4/n}$ 对于 $v \in C_c^\infty(\mathbb{R}^n)$。在 $\int |\hat v|^2 \, d\xi$ 处进行分割 $|\xi| = \rho$。
2. 展示 $\lVert u(\cdot, t) \rVert \le C t^{-n/4} \lVert u(\cdot, 0) \rVert_{L^1}$，其中 $C$仅依赖于 $n$ 和 $a_0$。
3. 展示 $\sup u(\cdot, t) \le C t^{-n/2} \lVert u(\cdot, 0) \rVert_{L^1}$。利用映射 $S_t \colon u(\cdot, 0) \mapsto u(\cdot, t)$在 $L^2(\mathbb{R}^n)$上具有对称性。
4. 兰兰在阅读纳什的论文时，使用了某些量来说明在时间$t$内热量扩散的距离，并使用另一个量来说明下界。
:::

::: exercise exr:edg-random {level=2 compute=true}
用硬币掷出的结果，将导电性$1$和$4$分别填入一个$m \times m$格的正方形中，以该正方形作为周期性图案的单元。对多种图案，在$m = 16$、$32$和$64$下，用@alg:edg-cell计算$\bar A_{11}$。平均值与离散程度（标准差）如何依赖于$m$？解释$m$在离散程度中的作用。你预计$m \to \infty$的值是多少？
:::

::: exercise exr:edg-lean-sequence {level=2 lean=true}
在Lean中证明@lem:edg-fast-convergence的$K = b = 2$和$\beta = 1$情形：若$y_k \ge 0$、$y_{k+1} \le 2 \cdot 2^k y_k^2$和$y_0 \le \frac14$，则对所有$k$都有$y_k \le 2^{-k} y_0$。
:::

## 讨论一下

1. 莫塞尔的证明使用幂运算，德吉奥吉的证明则在高度处进行切割。你认为哪一种更容易记住？对于一个不满足任何方程的函数，你会选用哪种方法？
2. 本章的所有证明仅使用了两个材料的数值。它们解答了工程师的哪些问题，又不解答哪些问题？
3. @thm:edg-holder的指数无法从证明中以有用的方式计算出来。因此这个定理的价值就降低了吗？

项目：为@sec:edg-computing中的程序添加第二个求解器，该求解器使用两种尺寸的单元，小单元位于颗粒的角落附近。比较相同未知数数量下的测得指数的误差。
