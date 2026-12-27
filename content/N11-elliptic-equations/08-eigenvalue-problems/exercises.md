---
title: 练习
---

若无其他说明，$U$是有界开集。$\varphi_1$是第一个特征函数，也称主特征函数。

::: exercise exr:eei-neumann-rectangle {level=1}
证明@eq:eei-rectangle：说明余弦之积在$(0, l) \times (0, h)$中满足@eq:eei-neumann-weak，且没有其他诺伊曼特征值。$\mu_2 = \mu_3$何时成立？
:::

::: exercise exr:eei-drift-length {level=1}
求$-u'' + bu'$在$(0, l)$上的主特征值和主特征函数，其中$b$为常数。对于哪些$\mu$，对每个$l$，$-u'' + bu' - \mu u$在$(0, l)$上满足最大值原理？
:::

::: exercise exr:eei-product {level=1}
画出$\sin 2x \sin 3y$在$(0, \pi)^2$中的节点集，并数出节点域的个数。它的特征值在列表中排在哪里？与@thm:eei-courant比较。
:::

::: exercise exr:eei-tanh {level=1}
通过求导证明$u = \tanh(x / \sqrt2)$满足$-u'' = u - u^3$。然后对$\kappa > 0$，求$-u'' = \kappa \, (u - u^3)$的一个解，使其从$-1$变到$1$。当$\kappa \to \infty$时，过渡层会怎样？
:::

::: exercise exr:eei-constants {level=2}
设$\lambda_k$是@eq:eei-drum的特征值，对应特征向量$A$和$\rho$，并设$\alpha, \beta > 0$。

1. 求$\alpha A$和$\beta \rho$的特征值。
2. 设$R > 0$。求在$RU$中，系数取$A(x/R)$和$\rho(x/R)$时的特征值。
3. 用一根钢弦替换原来的钢弦，长度和张力不变，直径减为原来的一半。每个频率$\omega_k$变为原来的多少倍？
:::

::: exercise exr:eei-second {level=2}
设$U$连通，且$u$是$-\Delta$对应于$\lambda_2$的特征函数，在边界上取零值。证明$u$恰好有$2$个节点域。
:::

::: exercise exr:eei-gradient-drift {level=2}
设$h \in C^\infty(\bar U)$，且设$Lu = -\Delta u - 2 \nabla h \cdot \nabla u$。边界属于$C^\infty$类，且$U$连通。

1. 设$u = e^{-h} v$，并证明$Lu = e^{-h} \big( -\Delta v + (|\nabla h|^2 + \Delta h) \, v \big)$。
2. 由此推出$L$的所有特征值都是实数，并把$\lambda_1(L)$写成最小值的形式。
3. 证明$L$可以写成@eq:eei-weak的形式，其中$A = \rho \, I$，$\rho = e^{2h}$。
4. 用@ex:eei-drift检验第1部分。
:::

::: exercise exr:eei-neumann-proof {level=2}
证明@prop:eei-neumann。使用$H^1(U)$上的内积$\int_U (\nabla u \cdot \nabla v + uv) \, dx$，以及@thm:eei-spectrum的证明。
:::

::: exercise exr:eei-simple {level=3}
设$U$连通，$A$、$c$和$\rho$如@thm:eei-spectrum所述。我们证明$\lambda_1$是单重的，且$\varphi_1$不变号。

1. 设$u$是$\lambda_1$的特征函数。证明$|u|$也是特征函数，而$u_+$是特征函数或恒为$0$。
2. 设$w \ge 0$是$\lambda_1$的特征函数，设$B$是一个球，其闭包包含在$U$中。用测试函数$\frac{\eta^2}{w + \varepsilon}$，把$\int_B |\nabla \log(w + \varepsilon)|^2 \, dx$用一个与$\varepsilon > 0$无关的数从上方控制。
3. 设$w = 0$在$B$中几乎处处成立。假设$w = 0$在$B$的一个正测度子集上成立。将@prop:esm-zero-set应用于$\log(1 + \frac w\varepsilon)$，并证明这一点。
4. 由此得出结论。
:::

::: exercise exr:eei-triangle {level=3}
设$U$有界且开，对边界不加任何条件。

1. 设$w > 0$在$U$上属于$C^2$类，且满足$-\Delta w \ge \kappa w$。证明$-\Delta$的第一个特征值满足$\lambda_1(U) \ge \kappa$。@prop:eei-positive-stable的证明会有帮助。
2. 设$U$是边长为$1$的等边三角形。设$l_1, l_2, l_3$是$x$到三边所在直线的距离。证明$w = l_1 l_2 l_3$给出下界$36$。
3. 证明：取试函数$w$可得上界$56$。（当$a, b, c \ge 0$为整数时，$l_1^a l_2^b l_3^c$在$U$上的平均值是$\frac{2 \, a! \, b! \, c!}{(a + b + c + 2)!} \, h^{a+b+c}$，其中$h$是三角形的高。）
4. 用$v = \sum_i \sin \frac{2 \pi l_i}{h}$证明$\lambda_1(U) = \frac{16 \pi^2}{3} = 52.64$。
:::

::: exercise exr:eei-translation {level=3}
设$\partial U$属于$C^\infty$类。

1. @eq:eei-hadamard对常向量$e$给出$V(x) = e$的哪些恒等式？在平面上，对$V(x, y) = (-y, x)$又给出哪些恒等式？
2. 设$F$在$\mathbb{R}$上属于$C^1$类，且$f = F'$、$F(0) = 0$。设$u$是$-\Delta u = f(u)$的解，在$\bar U$上属于$C^2$类，在$\partial U$上满足$u = 0$。证明$\int_{\partial U} (\partial_\nu u)^2 \, \nu \, dS = 0$，即使$u$并非来自特征值。
3. 设$u$如第2部分所述。$\partial_\nu u$能否在$\partial U$上除$\nu_1 > 0$的部分外处处为零？
:::

::: exercise exr:eei-pohozaev-ball {level=3}
设$B$是$\mathbb{R}^3$中的单位球。

1. 设$u > 0$在$\bar B$上属于$C^2$类，在$B$中满足$-\Delta u = \mu u + u^5$，在$\partial B$上满足$u = 0$。证明
$$ \mu \int_B u^2 \, dx = \frac12 \int_{\partial B} (\partial_\nu u)^2 \, dS , $$
并由此推出$0 < \mu < \pi^2$。
2. 证明$w(x) = \big( 1 + \frac{|x|^2}{3} \big)^{-1/2}$在$\mathbb{R}^3$中满足$-\Delta w = w^5$。因此，满足$w(0) = 1$的径向解没有零点。
3. 对$\varepsilon > 0$，设$w_\varepsilon(x) = \varepsilon^{-1/2} \, w(x / \varepsilon)$。证明它也满足同一个方程，并且当$\varepsilon \to 0$时，在$\partial B$上$w_\varepsilon \to 0$。与@fig:eei-pohozaev比较。
:::

::: exercise exr:eei-minimizer {level=3}
设$u$是$-\Delta u = u - u^3$在$\mathbb{R}^n$中的解。如果对每个球$B$和每个$\xi \in C_c^\infty(B)$，都有$E_B(u) \le E_B(u + \xi)$，我们称$u$为*极小化子*，其中$E_B$是@eq:eei-allen-cahn-energy在$B$上的积分。

1. 证明极小化子是稳定的。
2. 设$n = 1$。证明对每个$C^1$类函数$w$，有
$$ \tfrac12 w'^2 + \tfrac14 (1 - w^2)^2 \ge \frac{d}{dx} \, \frac{1}{\sqrt2} \Big( w - \frac{w^3}{3} \Big) , $$
当且仅当$w = \tanh(x / \sqrt2)$时，处处取等号。由此推出这个剖面是极小化子。
3. 通过与在一个大球中$1$的函数比较，证明$u = 0$不是极小化子。$\pm 1$是极小化子吗？
:::

::: exercise exr:eei-perron {level=3}
设$M$是一个$n \times n$矩阵，所有元素均为正数。

1. 设$\Sigma$是所有分量$\ge 0$且和为$1$的向量组成的集合。利用@thm:fred-schauder-fixed-point（当$\mathbb{R}^n$时，它就是布劳威尔定理），证明$M$在$\Sigma$中有特征向量。证明它的分量和特征值$\mu$都是正数。
2. 对转置矩阵应用第1部分，并证明$M$的每个复特征值$\lambda$都满足$|\lambda| \le \mu$。
3. 证明$M$的每个分量$\ge 0$的特征向量，都是第1部分中那个特征向量的倍数。
4. @thm:eei-principal的证明中，哪些步骤对应第1部分和第3部分？
:::

::: exercise exr:eei-general-domains {level=4 source=berestycki1994}
设$U$有界且连通，对边界不加任何条件。设$L$如@eq:eei-operator所述，系数在$C^{0,\gamma}(\bar U)$中。定义$\lambda_1(L, U)$为所有$\lambda$的上确界：存在函数$w > 0$，在$U$上属于$C^2$类，且满足$Lw \ge \lambda w$。

1. 如果$\partial U$属于$C^\infty$类，证明这与@thm:eei-principal一致。
2. 设$U_1, U_2, \dots$是有光滑边界的连通区域，满足$\bar U_j \subset U_{j+1}$，且并集为$U$。证明$\lambda_1(L, U_j)$递减，且极限是$\lambda_1(L, U)$。
3. 证明在$U$中存在函数$\varphi > 0$，满足$L \varphi = \lambda_1(L, U) \, \varphi$。
:::

::: exercise exr:eei-three-dimensions {level=4 source=ambrosiocabre2000}
设$u$是$-\Delta u = u - u^3$在$\mathbb{R}^3$中的有界解，且$\partial_3 u > 0$。再假设对每个$x' \in \mathbb{R}^2$，当$x_3 \to \infty$时，$u(x', x_3) \to 1$。设$E_R(u)$是球$B_R$中的能量@eq:eei-allen-cahn-energy。

1. 设$u^t(x) = u(x', x_3 + t)$。证明$\frac{d}{dt} E_R(u^t) = \int_{\partial B_R} \partial_\nu u^t \, \partial_t u^t \, dS$。
2. 从$t = 0$到$\infty$积分，并证明对$R \ge 1$，有$E_R(u) \le C R^2$。
3. 结合@lem:eei-liouville推出$u$的等值面是平面。
4. 安布罗西奥和卡夫雷是如何去掉这个附加条件的？
:::

::: exercise exr:eei-compute-nodal {level=2 compute=true}
在矩形$(0, 1) \times (0, \sqrt2)$上，列出$-\Delta$的前五十个特征函数$\sin j \pi x \, \sin \frac{k \pi y}{\sqrt2}$。对每个特征函数，找出它在列表中的位置（特征值相等的特征函数并列同一位置），再用@alg:eei-nodal数出它的节点域个数。哪些位置上个数等于位置编号？最后十个位置上，个数与位置编号的比值是多少？与@eq:eei-pleijel比较。
:::

::: exercise exr:eei-lean-perron {level=1 lean=true}
陈述并用 Lean 证明：元素全为正数的实$2 \times 2$矩阵有一个正特征值，其对应的特征向量两个分量都为正。
:::
