---
title: 计算
---

要由@eq:mci-function计算$f(A)$，我们需要特征向量。兰兰1846年的雅可比方法通过在两个坐标构成的平面内旋转，使$A$越来越接近对角矩阵[@jacobi1846]。

设$A$关于$a_{pq} \ne 0$对称。设$R$是具有$Re_p = \cos\phi \, e_p - \sin\phi \, e_q$和$Re_q = \sin\phi \, e_p + \cos\phi \, e_q$的旋转，其余$e_j$保持不变。则$R^{\mathsf T} A R$在位置$(p, q)$处的数值为$\frac12 (a_{pp} - a_{qq}) \sin 2\phi + a_{pq} \cos 2\phi$。
$$ \theta = \frac{a_{qq} - a_{pp}}{2 a_{pq}} , \qquad \tau = \tan \phi = \frac{\operatorname{sgn} \theta}{\lvert \theta \rvert + \sqrt{\theta^2 + 1}} \qquad (\operatorname{sgn} 0 = 1) $$ {#eq:mci-rotation}
这个数是$0$，因为$\tau^2 + 2\theta\tau - 1 = 0$。

::: algorithm alg:mci-function (对称矩阵的函数)
1. 给定一个对称的$n \times n$矩阵$A$，一个函数$f$和一个数$\eta > 0$
2. 设 $Q = I$
3. 当$A$对角元素之外的平方和大于$\eta^2$时，重复执行
4. | 选择$p < q$中使$\lvert a_{pq} \rvert$最大的那一对
5. | 设$R$为由@eq:mci-rotation得到、参数为$\tau$的旋转
6. | 将$A$替换为$R^{\mathsf T} A R$，并将$Q$替换为$QR$
7. 返回 $Q \operatorname{diag}(f(a_{11}), \ldots, f(a_{nn})) Q^{\mathsf T}$
:::

::: proposition prop:mci-jacobi (循环结束) {lean="none: not in Mathlib"}
设$n \ge 2$，并设$h_k$为$k$次旋转后对角元素之外的平方和。则$h_{k+1} \le \big( 1 - \frac{2}{n(n-1)} \big) h_k$。最后，每个$a_{ii}$按正确的顺序与第一个矩阵的某个特征值相差至多$\eta$。
:::

::: proof
旋转保持所有元素平方和不变，并且在第$p$和第$q$行、列中，它对$(a_{pj}, a_{qj})$（其中$j \ne p, q$）这一个对施加旋转。因此，对角元素之外只有$(p, q)$和$(q, p)$处的两个元素会改变平方和，且$h_{k+1} = h_k - 2a_{pq}^2$。在$n(n-1)$个平方中，最大的一个至少等于它们的平均值，因此$a_{pq}^2 \ge h_k/(n(n-1))$。对于第二部分，把最后的矩阵写成$D + E$，其中$D$是对角矩阵。则$\lVert E \rVert \le \lVert E \rVert_F \le \eta$，并且@cor:man-weyl给出特征值的变化界。
:::

对于$\log A$，末尾的数$a_{ii}$必须为正。当$\eta$小于$\lambda_{\min}(A)$时，确实如此。对于随机的$5 \times 5$矩阵和$\eta = 10^{-14} \lVert A \rVert_F$，程序需要约$33$次旋转，且界为$612$。测试在$10^{-12}$以内检验$e^{\log A} = A$，并对阶为$5$的随机矩阵检验@thm:mci-golden-thompson和@thm:mci-lieb。

特征值也给出范数。我们取@fig:mci-bernstein，其中有$N = 20n$个求和项。则$\sum_i \mathbb{E} X_i^2 = \frac{2N}{n} I$，并且对每个$n$都有$\sigma^2 = 40$。

| $n$ | $\lVert S \rVert$的均值 | 界@eq:mci-expectation |
| --- | --- | --- |
| $5$ | $9.6$ | $14.3$ |
| $10$ | $11.0$ | $16.5$ |
| $20$ | $11.7$ | $18.4$ |
| $40$ | $12.2$ | $20.2$ |

该界按$\sqrt{\log n}$增长。模拟得到的均值始终低于$2\sigma = 12.6$。对于高斯和，这正是@eq:mci-free中的第一项。

::: check chk:mci-computing
1. 对具有行$(2, 1)$和$(1, 2)$的矩阵，执行一步@alg:mci-function。
2. 该算法如何处理对角矩阵？
3. 对于$n = 2$，@prop:mci-jacobi允许多少次旋转？
:::
