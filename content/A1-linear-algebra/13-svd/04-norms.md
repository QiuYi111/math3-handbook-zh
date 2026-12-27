---
title: 范数与条件数
---

一个矩阵有多大？对于向量，答案是它的长度。对于矩阵，有两个自然的答案，而奇异值同时给出了这两个答案。

::: definition def:spectral-norm (谱范数)
实$m \times n$矩阵$A$的**谱范数**是$A$拉伸向量时的最大倍数，
$$ \lVert A \rVert = \max_{\mathbf{x} \neq \mathbf{0}} \frac{\lVert A\mathbf{x} \rVert}{\lVert \mathbf{x} \rVert} = \max_{\lVert \mathbf{x} \rVert = 1} \lVert A\mathbf{x} \rVert . $$
:::

::: definition def:frobenius-norm (弗罗贝尼乌斯范数)
$A$的**弗罗贝尼乌斯范数**，是把$A$看作由$mn$个数组成的列表时的长度，
$$ \lVert A \rVert_F = \Big( \sum_{i=1}^{m} \sum_{j=1}^{n} a_{ij}^2 \Big)^{1/2} = \sqrt{\operatorname{tr}(A^{\mathsf T}A)} . $$
:::

$\lVert A \rVert_F$的两个公式一致，因为$A^{\mathsf T}A$的对角元素$j$是$A$的第$j$列的平方长度。两种范数都具有长度的三个性质：$\lVert A \rVert \ge 0$，且仅当$A = 0$时取等号；$\lVert cA \rVert = |c|\,\lVert A \rVert$；以及三角不等式$\lVert A + B \rVert \le \lVert A \rVert + \lVert B \rVert$。对弗罗贝尼乌斯范数，这就是$\mathbb{R}^{mn}$中的三角不等式。对谱范数，它由$\lVert (A + B)\mathbf{x} \rVert \le \lVert A\mathbf{x} \rVert + \lVert B\mathbf{x} \rVert$推出。谱范数还满足$\lVert A\mathbf{x} \rVert \le \lVert A \rVert\,\lVert \mathbf{x} \rVert$和$\lVert AB \rVert \le \lVert A \rVert\,\lVert B \rVert$。

::: theorem thm:norm-sigma (由奇异值得到的范数)
设$A$的奇异值为$\sigma_1 \ge \dots \ge \sigma_p$。则
$$ \lVert A \rVert = \sigma_1 \qquad\text{and}\qquad \lVert A \rVert_F = \sqrt{\sigma_1^2 + \sigma_2^2 + \dots + \sigma_p^2} . $$ {#eq:norm-sigma}
当$A$的左边或右边乘以一个正交矩阵时，两种范数都不变。
:::

::: proof
由@eq:svd-length-squared，$\lVert A\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x}$。对于单位向量$\mathbf{x}$，这是对称矩阵$A^{\mathsf T}A$的瑞利商。由@thm:rayleigh，它的最大值是最大特征值$\lambda_1 = \sigma_1^2$。因此$\lVert A \rVert = \sigma_1$。$\lVert A \rVert_F$的公式是@exr:svd-norm-sigma。乘以正交矩阵不会改变奇异值，因为当$Q$和$R$是正交矩阵时，$(QAR)^{\mathsf T}(QAR) = R^{\mathsf T}A^{\mathsf T}AR$的特征值与$A^{\mathsf T}A$相同。
:::

::: lean thm:norm-sigma
:::

对于前面的连续例子$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$，谱范数是$\sigma_1 = 3\sqrt5 \approx 6.71$，即@fig:circle-ellipse中椭圆最长半轴的长度。弗罗贝尼乌斯范数是$\sqrt{9 + 16 + 25} = \sqrt{50}$，确实有$\sigma_1^2 + \sigma_2^2 = 45 + 5 = 50$。谱范数总是不超过弗罗贝尼乌斯范数，而弗罗贝尼乌斯范数不超过谱范数的$\sqrt{p}$倍。

::: remark rem:frobenius-cheap
弗罗贝尼乌斯范数需要$mn$次乘法，不需要分解。谱范数需要最大的奇异值。实际中，通常用@sec:power-method中的幂法，在$A^{\mathsf T}A$上迭代几步来估计它；这只用到与$A$和$A^{\mathsf T}$的乘积。
:::

## 条件数

第2章用希尔伯特矩阵求解了方程组$H\mathbf{x} = \mathbf{b}$，看到随着规模增大，正确的数字逐渐消失。第7章提醒：行列式很小，并不意味着矩阵接近奇异。奇异值把这两点都解释清楚了。

假设$A$是方阵且可逆，$A\mathbf{x} = \mathbf{b}$，右端变为$\mathbf{b} + \delta\mathbf{b}$。解的变化是$\delta\mathbf{x} = A^{-1}\delta\mathbf{b}$。由@eq:svd-inverse，$A^{-1}$的谱范数是$1/\sigma_n$，所以$\lVert \delta\mathbf{x} \rVert \le \lVert \delta\mathbf{b} \rVert/\sigma_n$。又有$\lVert \mathbf{b} \rVert = \lVert A\mathbf{x} \rVert \le \sigma_1\lVert \mathbf{x} \rVert$。用第一个不等式除以第二个不等式，
$$ \frac{\lVert \delta\mathbf{x} \rVert}{\lVert \mathbf{x} \rVert} \le \frac{\sigma_1}{\sigma_n}\,\frac{\lVert \delta\mathbf{b} \rVert}{\lVert \mathbf{b} \rVert} . $$ {#eq:condition-bound}

::: definition def:condition-number (条件数)
阶数为$n$的可逆矩阵$A$的**条件数**是
$$ \kappa(A) = \lVert A \rVert\,\lVert A^{-1} \rVert = \frac{\sigma_1}{\sigma_n} . $$
对于奇异方阵，规定$\kappa(A) = \infty$。
:::

不等式@eq:condition-bound说明，$\mathbf{b}$中的相对误差在解中最多放大约$\kappa(A)$倍，不会更多。这个界是精确的：当$\mathbf{b}$沿$\mathbf{u}_1$方向、$\delta\mathbf{b}$沿$\mathbf{u}_n$方向时取等号。此时$\mathbf{x}$沿长轴$\mathbf{v}_1$，$\delta\mathbf{x}$沿短轴$\mathbf{v}_n$，而$A$在短轴方向上收缩得最多。@fig:condition-ellipse展示两种情形：一个矩阵把圆映成圆，另一个把圆映成细长的椭圆。

::: figure fig:condition-ellipse {fig=a1-condition-ellipse width=0.85}
单位圆及其在两个矩阵作用下的像。左图：$\kappa = 3$，椭圆较胖，$\mathbf{b}$稍微移动，$\mathbf{x}$也移动差不多的距离。右图：$\kappa = 40$，椭圆很扁，$\mathbf{b}$沿椭圆方向的微小移动来自$\mathbf{x}$大得多的移动，是后者的四十倍（相对于$\mathbf{x}$和$\mathbf{b}$的大小）。
:::

总有$\kappa(A) \ge 1$。等于1的是正交矩阵的倍数，它们把圆映成圆。第7章的矩阵$0.1\,I$大小为100，行列式为$\det = 10^{-100}$，但它的奇异值都是$0.1$，所以$\kappa = 1$：它和单位矩阵一样好。把$A$乘以一个数，条件数不变，因为$\sigma_1$和$\sigma_n$按同一因子变化。行列式却会改变，所以它不能很好地衡量矩阵是否接近奇异。

奇异值确实衡量了这种距离。在谱范数下，离$A$最近的奇异矩阵距离为$\sigma_n$，这由@thm:eckart-young取$k = n - 1$得到。因此$1/\kappa(A) = \sigma_n/\sigma_1$是$A$到奇异矩阵的相对距离。

::: example ex:hilbert-condition
第2章中元素为$1/(i + j - 1)$的希尔伯特矩阵$H_n$的条件数为

| $n$ | 3 | 5 | 8 | 10 |
|---|---|---|---|---|
| $\kappa(H_n)$ | $5.2 \times 10^2$ | $4.8 \times 10^5$ | $1.5 \times 10^{10}$ | $1.6 \times 10^{13}$ |

`float64`大约存储16位十进制数字，$H_n$和$\mathbf{b}$的元素在存储时会被舍入。由@eq:condition-bound，第16位上的误差可能放大$\kappa$倍，所以我们可以预期大约有$16 - \log_{10}\kappa$位正确数字。对于$n = 10$，这大约是3位，正如@fig:hilbert-digits所发现的。经验法则是：大约损失$\log_{10}\kappa(A)$位数字。
:::

最小二乘的正规方程通过解$A^{\mathsf T}A$来求得。它的奇异值是$\sigma_i^2$，所以$\kappa(A^{\mathsf T}A) = \kappa(A)^2$，正如@sec:conditioning经实验发现的，损失的数字位数翻倍。这正是用数字说明的原因：好的程序用第10章的QR分解或SVD求解最小二乘问题，并且@sec:decomposition中的方法从不形成$A^{\mathsf T}A$。

::: check chk:svd-norms
1. 对$A = \operatorname{diag}(4, -1, 2)$，求$\lVert A \rVert$、$\lVert A \rVert_F$和$\kappa(A)$。
2. 矩阵$Q$是正交矩阵。$\lVert Q \rVert$和$\kappa(Q)$是多少？
3. 一个方程组有$\kappa(A) = 10^{6}$，其数据精确到10位有效数字。你能相信解的多少位数字？
:::
