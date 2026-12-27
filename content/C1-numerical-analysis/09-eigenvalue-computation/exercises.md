---
title: 练习
---

::: exercise exr:evc-power-steps {level=1}
设$A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$，其特征值为3和1，且$x_0 = (1, 0)^{\mathsf T}$。

1. 用幂法迭代三步，每一步都把向量缩放使其第一个分量为1，并求出每个向量的瑞利商。
2. 对$k = 0, 1, 2, 3$计算$\tan \angle(x_k, v_1)$，其中$v_1 = (1, 1)^{\mathsf T}$，并把各比值与@thm:evc-power-rate比较。
3. 将瑞利商（雷利商）的误差与@eq:evc-rayleigh-error比较。
:::

::: exercise exr:evc-rayleigh-vector {level=1}
设$A$为$3 \times 3$三对角矩阵，主对角线元素为2，紧邻的对角线元素为1，且$x = (1, 1, 1)^{\mathsf T}$。特征值为$2 - \sqrt{2}$、$2$和$2 + \sqrt{2}$，$v = (1, \sqrt{2}, 1)^{\mathsf T}$是$2 + \sqrt{2}$的特征向量。

1. 计算 $R(x)$ 及其误差，作为 $2 + \sqrt{2}$ 的估计值。
2. 计算$\sin^{2} \angle(x, v)$以及@thm:evc-rayleigh-symmetric中的上界。
3. 此处等号成立。解释原因。
:::

::: exercise exr:evc-sturm-3x3 {level=1}
设$T$为@exr:evc-rayleigh-vector的矩阵。

1. 计算主元 $d_1, d_2, d_3$，以及在 $x = 0, 1.5, 2.5$ 和 $4$ 处的斯图姆计数。
2. 推导出一个长度不超过 2 的区间，使得每个特征值都落在该区间内，并将结果与实际的特征值进行对比。
3. 为什么$x = 1$不适合用于这个矩阵？
:::

::: exercise exr:evc-companion-cubic {level=1}
设$p(x) = x^{3} - 2x - 5$，牛顿所解的三次方程。

1. 写出其伴随矩阵 $C$。
2. 展开 $\det(xI - C)$ 并验证它等于 $p$。
3. 牛顿法得到实根$r \approx 2.0946$。验证到四位数字，有$(1, r, r^{2}) C = r \, (1, r, r^{2})$。
:::

::: exercise exr:evc-condition-triangular {level=2}
设$A_\varepsilon = \begin{pmatrix} 1 & 1 \\ \varepsilon & 1 + \delta \end{pmatrix}$，其中$\delta = 10^{-3}$。

1. 对于$\varepsilon = 0$，求特征值1的右特征向量和左特征向量，并求这个特征值的条件数。
2. 求$A_\varepsilon$的精确特征值，以及@prop:evc-condition-first-order中特征值1的一阶变化。
3. 比较$\varepsilon = 10^{-8}$和$\varepsilon = 10^{-5}$两种情况。一阶估计何时失效？为什么？
:::

::: exercise exr:evc-inverse-exact {level=2}
设$A = \begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$，其特征值为2和4，取精确移位$\sigma = 2$。

1. 消去$A - \sigma I$可得$U = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$。
2. 一个程序将零主元替换为一个小的$\eta$。用这些因子求解$(A - \sigma I) y = (1, 0)^{\mathsf T}$，并找出$y$与特征向量$(1, -1)^{\mathsf T}$之间的夹角。
3. 用第3节说明：无论$\eta$多么小，一步就够了。
:::

::: exercise exr:evc-power-opposite {level=2}
设 $A = \operatorname{diag}(1, -1, \frac{1}{2})$ 和 $x_0 = (1, 1, 1)^{\mathsf T}$。

1. 求幂法中的$x_k$，以及偶数次迭代和奇数次迭代的极限。其中任何一个极限是特征向量吗？
2. 证明$R(x_k) \to 0$，并由此说明0不是特征值。
3. 改在$A + I$上运行幂法。它求出了什么？收敛速率是多少？
:::

::: exercise exr:evc-jacobi-rotation {level=2}
设$A$为@exr:evc-rayleigh-vector的矩阵。

1. 在平面$(1, 2)$中进行雅可比旋转@eq:jacobi-angle，并写出$A' = J^{\mathsf T} A J$。
2. 验证 $\operatorname{off}(A')^{2} = \operatorname{off}(A)^{2} - 2 a_{12}^{2}$。
3. 解释为什么接下来在平面$(1, 3)$中的旋转，会使元素$(1, 2)$再次变为非零。
:::

::: exercise exr:evc-qr-by-hand {level=2}
设 $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$。

1. 用$Q = \frac{1}{\sqrt{5}} \begin{pmatrix} 2 & -1 \\ 1 & 2 \end{pmatrix}$手动完成一步不带移位的QR迭代，并求出$A_1$。
2. 求$A$的瑞利移位和威尔金森移位。分别用这两种移位做一步QR迭代，结果各是什么？
3. 做一步带移位$s = 1.1$的迭代。元素$(2, 1)$缩小了多少倍？这与@prop:evc-inverse-rate相比如何？
:::

::: exercise exr:evc-jordan-3 {level=2}
设$J = J_3(0)$，其对角线以上元素都是1。

1. 在元素$(3, 1)$处填入$\varepsilon$。求特征多项式和特征值。
2. 对于$\varepsilon = 10^{-9}$，比较其大小与@prop:evc-jordan-perturbation给出的界。
3. 改为在元素$(2, 1)$处填入$\varepsilon$。此时特征值移动多少？
:::

::: exercise exr:evc-rqi-quadratic {level=3}
设$A$为实$n \times n$矩阵，有一个单实特征值$\lambda$，单位右特征向量$v$和左特征向量$w$。

1. 证明$R(v + e) - \lambda = O(\lVert e \rVert)$，并举一个$2 \times 2$的例子，其中误差不是$O(\lVert e \rVert^{2})$。
2. 证明双侧商$(w + f)^{\mathsf T} A (v + e) / (w + f)^{\mathsf T} (v + e)$的误差为$O(\lVert e \rVert \lVert f \rVert)$。
3. 由第1部分和@thm:evc-rqi-cubic的证明推出：当$A$可对角化时，瑞利商迭代在$v$附近至少二次收敛。
:::

::: exercise exr:evc-qr-two {level=3}
设$A$为实对称$2 \times 2$，特征值为$\lambda_1 > \lambda_2 > 0$。在每次$R_k$中，正对角线元素运行不带移位的QR迭代。

1. 设$\theta_k$为$\bar Q_k$的第一列与单位特征向量$v_1$之间的夹角。证明$A_k$的元素$(2, 1)$的大小为$(\lambda_1 - \lambda_2) \sin \theta_k \cos \theta_k$。
2. 由此推出，在极限情况下，它每步按因子$\lambda_2 / \lambda_1$缩小。
3. 对$k = 1$和$2$的情况检查公式@exr:evc-qr-by-hand。
:::

::: exercise exr:evc-sturm-interlacing {level=3}
设$T$为对称三对角矩阵，且每个$b_i \ne 0$。

1. 证明@eq:evc-sturm中的$q_{i - 1}$和$q_i$没有公共零点。
2. 推导可知，$q_{i - 1}$的零点严格位于$q_i$的零点之间。
3. 推导可知，$T$的特征值互不相同。
:::

::: exercise exr:evc-gershgorin-sturm {level=3}
设$T$为@fig:evc-sturm的矩阵，对角线元素为$(2, -1, 3, 0, 1, 4)$，非对角线元素为1。

1. 求戈尔丁区间及其并集。
2. 用主元计算$\nu(0)$和$\nu(2.1)$，并推出$[0, 2.1]$中有多少个特征值。
3. 从并集出发，最多需要多少次二分步骤才能把所有六个特征值求到$10^{-12}$？解释前几步怎样在各特征值之间共享。
:::

::: exercise exr:evc-francis {level=4 source=francis1961}
阅读弗朗西斯关于QR变换的论文。描述他如何在实数运算中应用两个平移$s$和$\bar s$，而无需形成$H - sI$，并说明使隐式步骤等于显式步骤的结果。解释他为何首先将矩阵化为赫森伯格形式，以及他的收敛检验与`Eig`中的收敛检验有何不同。
:::

::: exercise exr:evc-mises {level=4 source=misespollaczek1929}
阅读 von Mises 和 Pollaczek-Geiringer 的论文。是什么问题让他们采用了幂法？他们对矩阵作了什么假设？他们证明了幂法的什么收敛性质？把他们的陈述与@thm:evc-power-rate作比较。
:::

::: exercise exr:evc-roots-compute {level=2 compute=true}
使用本章 Go 包中的`Roots`。

1. 求$x^{20} - 1$的根及其到单位圆的距离。
2. 用浮点数从威尔金森多项式@eq:flp-wilkinson的系数求出它的根，并给出最大误差。
3. 结合第一章中根的条件数，解释两个结果的差异，并说明问题是否出在`Roots`上。
:::

## 谈谈它

- QR算法用$O(n^{3})$次浮点运算求出所有特征值，每个库都有它。什么情况下你还会用幂法或逆迭代？
- 一位同事计算一个$1000 \times 1000$非对称矩阵的特征值，结果得到一团点，而不是预期的圆。程序错了吗？你会检查什么？
- 雅可比方法在20世纪60年代败给了QR算法，后来又在并行计算机上重新流行。还有哪些数值方法因硬件变化而地位改变？
- 小项目：编写一个 Go 程序，用二分法求对称三对角矩阵的所有特征值，再用逆迭代求特征向量。对$n = 100, 200, 400$，把它与`Eig`在所用时间和精度上作比较。
