---
title: 练习
---

::: exercise exr:itm-jacobi-gs-steps {level=1}
设 $A = \begin{pmatrix} 4 & -1 & 0 \\ -1 & 4 & -1 \\ 0 & -1 & 4 \end{pmatrix}$ 和 $b = (2, 4, 10)^{\mathsf T}$。

1. 验证 $x^{*} = (1, 2, 3)^{\mathsf T}$。
2. 进行两个雅可比迭代步和两个高斯-赛德尔迭代步，从$x_0 = 0$出发，并给出每一步的误差$\lVert x^{*} - x_2 \rVert_\infty$。
3. 求 $\rho(G_J)$ 和 $\rho(G_{GS})$。
:::

::: exercise exr:itm-laplacian-n3 {level=1}
设 $m = 3$，则 $h = \frac{1}{4}$。

1. 写出$A_1$，并从@prop:itm-laplacian-eigen中计算其特征值，保留三位数字。
2. 直接验证$(\sin\frac{\pi}{4}, \sin\frac{\pi}{2}, \sin\frac{3\pi}{4})^{\mathsf T}$是特征向量。
3. 计算 $\kappa_2(A_1)$，并与 $\cot^{2}(\pi/8)$ 和估计值 $4/(\pi^{2} h^{2})$ 进行比较。
:::

::: exercise exr:itm-cg-step {level=1}
设 $A = \begin{pmatrix} 3 & 1 \\ 1 & 2 \end{pmatrix}$ 和 $b = (1, 1)^{\mathsf T}$。

1. 用分数手动完成从$x_0 = 0$出发的共轭梯度法两步，写出$\alpha_0$、$x_1$、$r_1$、$\beta_0$、$p_1$、$\alpha_1$和$x_2$。
2. 验证$x_2$是方程组的解，正如@cor:itm-cg-distinct所保证的那样。
3. 验证$r_1^{\mathsf T} r_0 = 0$和$p_1^{\mathsf T} A p_0 = 0$。
:::

::: exercise exr:itm-jacobi-spd-diverges {level=2}
设$A$为$3 \times 3$阶矩阵，对角线元素为1，其余元素均为数$a$。

1. 求$A$的特征值，并证明$A$正定当且仅当$-\frac{1}{2} < a < 1$。
2. 求$G_J$的特征值。证明当$\frac{1}{2} \le a < 1$时雅可比法对某些初值发散，尽管$A$是正定的。
3. @prop:itm-gauss-seidel-spd对这些矩阵说了什么？
:::

::: exercise exr:itm-gs-1d {level=2}
设$A = \operatorname{tridiag}(-1, 2, -1)$，它是 3 阶矩阵。

1. 显式计算 $G_{GS} = (D - L)^{-1} U$。
2. 求其特征值，并与$G_J$的特征值$\cos(k\pi/4)$的平方进行比较。
3. 为什么$G_J$的零特征值在@prop:itm-model-rates的特征值关系中不会对应到$G_{GS}$的某个特征值？$G_{GS}$的两个零特征值又是从哪里来的？
:::

::: exercise exr:itm-sor-two {level=2}
设 $A = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$ 和 $\omega = 2$。

1. 证明 $G_2 = \begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}$。
2. 求其特征值，并证明 $G_2^{3} = I$。
3. 描述 SOR 取$\omega = 2$时在这个系统上（从初始值$x_0 \ne x^{*}$出发）的表现，并将其与@prop:itm-kahan-bound联系起来。
:::

::: exercise exr:itm-descent-identity {level=2}
设$A$为对称正定矩阵。

1. 最速下降法在一步内达到$x^{*}$，当且仅当初始误差$e_0$是$A$的特征向量。
2. 证明：对于$A = cI$带$c > 0$的情况，每一个起点在一步内都到达$x^{*}$；而对于其他$A$的情况，存在某个起点无法到达。
3. 找出$A = \operatorname{diag}(1, 4)$和$b = 0$的一个初始值，使最速下降法永不终止。
:::

::: exercise exr:itm-jacobi-digits {level=2}
考虑$h = \frac{1}{100}$的模型问题，因此$n = 99^{2} = 9{,}801$。

1. 使用@eq:itm-steps和@prop:itm-model-rates来估计雅可比法、高斯-赛德尔法和最优超松弛法达到六位数字所需的迭代步数。
2. 使用@eq:itm-cg-steps和$\varepsilon = 10^{-6}$来估计共轭梯度法的步数。
3. 已知每步的浮点运算次数分别为$6n$、$6n$、$8n$和$16n$，比较四种方法的总工作量。
:::

::: exercise exr:itm-cg-monotone {level=2}
1. 利用@thm:nla-cg-optimal证明：共轭梯度法从不增大误差的 A-范数。
2. 设 $A = \operatorname{diag}(1, 100)$ 和 $b = (1, 0.1)^{\mathsf T}$。从 $x_0 = 0$ 进行共轭梯度法的一步计算。计算 $\lVert r_1 \rVert_2 / \lVert r_0 \rVert_2$ 和 $\lVert e_1 \rVert_A / \lVert e_0 \rVert_A$。
3. 第2部分对用残差进行停止检验意味着什么？
:::

::: exercise exr:itm-gs-dominant {level=3}
设$A$按行严格对角占优，且$\gamma = \lVert G_J \rVert_\infty < 1$。

1. 设$y = G_{GS} x$且$\lVert x \rVert_\infty = 1$。将$y_i$的方程写成@eq:itm-gauss-seidel的形式，其中$b = 0$。
2. 由$i$进行数学归纳法证明$\lvert y_i \rvert \le \gamma$。
3. 可得$\lVert G_{GS} \rVert_\infty \le \lVert G_J \rVert_\infty$，且高斯-赛德尔法收敛。
:::

::: exercise exr:itm-sor-2x2 {level=3}
设 $A = \begin{pmatrix} 1 & -a \\ -a & 1 \end{pmatrix}$ 与 $0 < a < 1$。

1. 直接证明$G_\omega$的特征值$\lambda$满足$(\lambda + \omega - 1)^{2} = \lambda \omega^{2} a^{2}$。
2. 求$\omega_{\mathrm{opt}}$和$\rho(G_{\omega_{\mathrm{opt}}})$作为$a$的函数的表达式。
3. 对于$a = 0.99$，比较雅可比法、高斯-赛德尔法和最优超松弛法在$\rho$上的取值，以及它们各需多少步达到八位有效数字。
:::

::: exercise exr:itm-cg-cluster {level=3}
设$A$是对称正定矩阵，其所有特征值均在$[a, b]$内，除了$r$个特征值为$\mu_1, \dots, \mu_r > b$。

1. 证明对于$k \ge r$，共轭梯度法的误差满足
$$ \lVert e_k \rVert_A \le 2 \left( \frac{\sqrt{b/a} - 1}{\sqrt{b/a} + 1} \right)^{k - r} \lVert e_0 \rVert_A . $$
2. 将此结论应用于@fig:itm-clusters中聚类的矩阵。该界对八位有效数字承诺了多少步？
3. 当一个异常值$\mu$位于$a$以下、接近 0 时，为什么这个论证会给出差得多的界？
:::

::: exercise exr:itm-laplacian-kronecker {level=3}
$B$（$p \times p$）与$C$（$q \times q$）的克罗内克积是具有块$b_{ij} C$的$pq \times pq$矩阵$B \otimes C$。

1. 证明在逐行顺序下，$A_2 = I \otimes A_1 + A_1 \otimes I$，其中$I$是$m$阶单位矩阵。
2. 证明$(B \otimes C)(v \otimes w) = (Bv) \otimes (Cw)$，并用它推导@prop:itm-laplacian-eigen的第2部分。
3. 用同样的方式写出三维离散拉普拉斯算子，并求其特征值和条件数。
:::

::: exercise exr:itm-young {level=4 source=young1954}
阅读兰兰关于有序矩阵的论文。陈述她对性质A及一致顺序的定义，并在一般情形下证明关系式$(\lambda + \omega - 1)^{2} = \lambda \omega^{2} \mu^{2}$。接着完成@prop:itm-optimal-omega的证明：证明较大的实根在$\omega$低于$\omega_{\mathrm{opt}}$。将结果与曲线@fig:itm-sor-omega进行对比。
:::

::: exercise exr:itm-hestenes {level=4 source=hestenes1952}
阅读 Hestenes 和 Stiefel 的论文。找出他们讨论该方法作为迭代方法（而非直接法）的部分，以及他们关于舍入误差和残差范数行为的论述。将他们的建议与@pit:itm-cg-rounding和@pit:itm-cg-stopping进行比较。
:::

::: exercise exr:itm-counts {level=2 compute=true}
使用本章的 Go 包求解模型问题，取$b$为全 1 向量，求到相对残差$10^{-8}$。

1. 对于$m = 16, 32$和$64$，记录雅可比法、高斯-赛德尔法、SOR（取$\omega_{\mathrm{opt}}$）以及共轭梯度法的步数，并与@eq:itm-steps和@eq:itm-cg-steps的预测值进行比较。
2. 对于$m = 32$和$64$，分别取$\omega_{\mathrm{opt}} - 0.05$和$\omega_{\mathrm{opt}} + 0.05$运行 SOR。哪一种选择带来的误差代价更高，为什么？
3. 将每种方法的步骤对应到$c\,h^{-\alpha}$，并给出$\alpha$。
:::

## 谈谈它

- 一位同事说：“迭代法是那些无法负担足够内存的人才使用的。只要拥有1太字节的内存，我总是使用 Cholesky 分解。” 这种说法在哪些问题上是正确的，在哪些问题上是错误的？
- 雅可比法在单个处理器上比高斯-赛德尔法慢，但它的每一步可以同时在所有处理器上运行。如何比较这两种方法在拥有$10^{4}$个处理器的机器上的表现？
- 共轭梯度法于 1952 年作为直接法发表，此后二十年无人问津。是什么变化使其成为一种标准方法？这对判断新算法有什么启发？
- 小项目：编写一个 Go 程序，用共轭梯度法求解取$f = 1$的模型问题，并使用三种预条件子：无、IC(0) 和对称高斯-赛德尔（一次前向扫描和一次后向扫描）。比较$m = 32, 64, 128, 256$时的步数和运行时间。
