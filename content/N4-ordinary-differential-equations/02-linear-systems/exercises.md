---
title: 练习
---

::: exercise exr:lsys-third-order {level=1}
将$y''' + y = 0$写成系统$\mathbf{x}' = C\mathbf{x}$。求$C$的特征值，并给出方程的实解的一个基。
:::

::: exercise exr:lsys-exp-simple {level=1}
计算 $e^{tA}$ 的值
$$ A = \begin{bmatrix} 2 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & 0 \end{bmatrix} \quad \text{and} \quad A = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix} , $$
并在每种情况下写出$\mathbf{x}' = A\mathbf{x}$满足$\mathbf{x}(0) = (1, 1, 1)$的解。
:::

::: exercise exr:lsys-classify-five {level=1}
按@thm:lsys-classification对$\mathbf{x}' = A\mathbf{x}$的平衡点$\mathbf{0}$进行分类，并说明它是否稳定。
$$ \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \quad \begin{bmatrix} 0 & -3 \\ 3 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & -5 \\ 1 & -3 \end{bmatrix}, \quad \begin{bmatrix} 2 & 3 \\ 1 & 0 \end{bmatrix}, \quad \begin{bmatrix} -3 & 1 \\ -1 & -1 \end{bmatrix} . $$
对每个焦点或中心，给出旋转方向。
:::

::: exercise exr:lsys-order-n-solve {level=1}
求解$y'' - 3y' + 2y = 0$，初始条件为$y(0) = 1$、$y'(0) = 0$；求解$y'' + 4y = 0$，初始条件为$y(0) = 0$、$y'(0) = 2$。
:::

::: exercise exr:lsys-putzer-compute {level=2}
用Putzer方法计算$e^{tA}$
$$ A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix} , $$
其中特征值按$1, 1, 2$的顺序排列。将结果与$A$的块结构对照检验。
:::

::: exercise exr:lsys-real-form {level=2}
设$A = \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix}$。证明其特征值为$1 \pm 2i$，求对应于@prop:lsys-real-pair的实基$(\mathbf{u}, \mathbf{w})$，并将$e^{tA}$写成闭式。用@alg:lsys-expm2检验你的答案。
:::

::: exercise exr:lsys-steady {level=2}
求$x'' + x' + x = \cos \omega t$的稳态解，将其表示为$\omega$的函数，形式为$a(\omega)\cos(\omega t - \varphi(\omega))$。在哪个$\omega$处振幅最大？在$\omega = 1$时相位滞后$\varphi$是多少？
:::

::: exercise exr:lsys-laplace-tsin {level=2}
通过在积分号下求导，证明当$f$为指数阶时$\mathcal{L}\{tf(t)\}(s) = -F'(s)$，并用它求$\mathcal{L}\{t\sin t\}$和$\mathcal{L}\{t\cos t\}$。
:::

::: exercise exr:lsys-undetermined-solve {level=2}
求$y'' + 2y' + y = e^{-t}$及$y'' + y = t^2$的通解。
:::

::: exercise exr:lsys-laplace-resonance {level=2}
用拉普拉斯变换求解$y'' + y = \sin t$，初始条件为$y(0) = y'(0) = 0$。求$1/(s^2 + 1)^2$的反变换时，使用@exr:lsys-laplace-tsin。
:::

::: exercise exr:lsys-picard-series {level=3}
用另一种方法证明@thm:lsys-exp-solution的存在性部分。证明皮卡迭代$\mathbf{x}_0(t) = \mathbf{x}_0$、$\mathbf{x}_{k+1}(t) = \mathbf{x}_0 + \int_0^t A\mathbf{x}_k(s) \, ds$是部分和$\sum_{j=0}^{k} \frac{t^j A^j}{j!}\mathbf{x}_0$，并由此推出它们在每个有界区间上一致收敛于$e^{tA}\mathbf{x}_0$。
:::

::: exercise exr:lsys-node-proof {level=3}
完成@thm:lsys-classification中结点情形的证明。设$\lambda_1 < \lambda_2 < 0$。证明除$\mathbf{v}_1$所在直线的两个半轴及点$\mathbf{0}$外，每条轨道都沿$\mathbf{v}_2$所在直线的方向趋近$\mathbf{0}$。再证明当$t \to -\infty$时，不在$\mathbf{v}_2$所在直线上的轨道趋于与$\mathbf{v}_1$平行。
:::

::: exercise exr:lsys-companion {level=3}
证明伴随矩阵@eq:lsys-companion的特征多项式$\det(xI - C)$为$p(x) = x^n + a_{n-1}x^{n-1} + \dots + a_0$。再证明$C$的每个特征值只有一个线性无关的特征向量，并推出：$C$可对角化当且仅当$p$有$n$个互异根。
:::

::: exercise exr:lsys-bounded {level=3}
$\mathbf{x}' = A\mathbf{x}$的所有解在$[0, \infty)$上有界，当且仅当以下两个条件成立：$A$的每个特征值实部$\le 0$；实部为$0$的每个特征值只有大小为$1$的若尔当块。
:::

::: exercise exr:lsys-putzer-general {level=4 source=putzer1966}
普策尔的论文@putzer1966给出了@prop:lsys-putzer的方法。证明其中的函数$r_k$是函数$\lambda \mapsto e^{\lambda t}$在点$\lambda_1, \dots, \lambda_k$处的差商：对互异的点，
$$ r_k(t) = \sum_{j=1}^{k} \frac{e^{\lambda_j t}}{\prod_{i \le k, \, i \ne j}(\lambda_j - \lambda_i)} . $$
当两个点重合时会发生什么？
:::

::: exercise exr:lsys-dubious {level=4 source=molervanloan2003}
综述@molervanloan2003说明了为什么用级数的部分和来在浮点运算中计算$e^A$并不可靠。取$A = \begin{bmatrix} -49 & 24 \\ -64 & 31 \end{bmatrix}$，精确求出其特征值和$e^A$，估计级数中最大项$A^k/k!$的大小，并说明在双精度下对级数求和最多能得到多少位正确数字。然后说明缩放与平方（@alg:expm）如何避免这个问题。
:::

::: exercise exr:lsys-atlas {level=2 compute=true}
编写一个程序，生成$25$个随机$2 \times 2$矩阵，其元素在$[-2, 2]$上均匀分布，用@alg:lsys-classify对每个矩阵分类，并在迹-行列式平面上把它标为一个点，注明其类型。哪些类型实际中从不出现？为什么？
:::

::: exercise exr:lsys-lean {level=2 lean=true}
在 Lean 中利用 Mathlib，矩阵的指数是`NormedSpace.exp`。证明零矩阵$2 \times 2$的指数是单位矩阵，且对角矩阵的指数是以指数为对角元的对角矩阵，即`Matrix.exp_diagonal`。然后陈述$\operatorname{diag}(a, b)$的情形，其中`Real.exp`。
:::

::: lean exr:lsys-lean
:::
