---
title: 条件数
---

测量数据带有误差，所以你用的向量$\mathbf{b}$不是真实向量。如果$\mathbf{b}$稍微变化一点，最小二乘解$\hat{\mathbf{x}}$会变化多少？取列向量$(1, 0, 0)$和$(0, \varepsilon, 0)$，其中$\varepsilon > 0$很小。对$\mathbf{b} = (b_1, b_2, b_3)$的最小二乘解是$\hat{\mathbf{x}} = (b_1, b_2/\varepsilon)$。当$\varepsilon = 10^{-6}$时，把$b_2$改变$10^{-6}$会使$\hat x_2$改变$10^{-6}/\varepsilon$，这个变化量是$1$。第二列很短，要达到$\mathbf{b}$，解必须很大。本节衡量对任意$A$的影响。

## $A$能延伸多远

对于一个$m \times n$矩阵$A$和一个非零的$\mathbf{x}$（属于$\mathbb{R}^n$），比值$\lVert A\mathbf{x} \rVert / \lVert \mathbf{x} \rVert$表示$A$把$\mathbf{x}$拉伸了多少倍。用$\sigma_{\max}$和$\sigma_{\min}$表示它在所有非零$\mathbf{x}$上取到的最大值和最小值。这两个值都存在，第13章把它们算作$A$的最大和最小奇异值。如果各列线性无关，那么当$\mathbf{x} \neq \mathbf{0}$时$A\mathbf{x} \neq \mathbf{0}$，且$\sigma_{\min} > 0$。这个比值
$$ \kappa(A) = \frac{\sigma_{\max}}{\sigma_{\min}} \ge 1 $$
就是$A$的[条件数]{.idx}。第13章用奇异值定义它，两种定义一致。在上述例子中，$\lVert A\mathbf{x} \rVert^2 = x_1^2 + \varepsilon^2 x_2^2$，所以$\sigma_{\max} = 1$，且当$\varepsilon < 1$时$\sigma_{\min} = \varepsilon$，$\kappa(A) = 1/\varepsilon$。

::: proposition prop:lsq-sensitivity (对数据的敏感性)
设$A$为列线性无关的$m \times n$矩阵，且$\mathbf{b}$在$C(A)$上的投影$\mathbf{p}$不为零。如果$\mathbf{b}$变为$\mathbf{b} + \delta\mathbf{b}$，最小二乘解从$\hat{\mathbf{x}}$变为$\hat{\mathbf{x}} + \delta\hat{\mathbf{x}}$，其中
$$ \frac{\lVert \delta\hat{\mathbf{x}} \rVert}{\lVert \hat{\mathbf{x}} \rVert} \le \kappa(A)\,\frac{\lVert \delta\mathbf{b} \rVert}{\lVert \mathbf{p} \rVert} . $$ {#eq:lsq-sensitivity}
:::

::: proof
由@thm:least-squares-unique可知，解为$(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}$，它是$\mathbf{b}$的线性函数。因此$\delta\hat{\mathbf{x}}$是$\delta\mathbf{b}$的最小二乘解，$A\,\delta\hat{\mathbf{x}}$是$\delta\mathbf{b}$在$C(A)$上的投影。投影的长度不超过原向量，因为$\lVert \delta\mathbf{b} \rVert^2$是投影的长度平方与正交余项的长度平方之和。所以
$$ \sigma_{\min}\lVert \delta\hat{\mathbf{x}} \rVert \le \lVert A\,\delta\hat{\mathbf{x}} \rVert \le \lVert \delta\mathbf{b} \rVert, \qquad \lVert \mathbf{p} \rVert = \lVert A\hat{\mathbf{x}} \rVert \le \sigma_{\max}\lVert \hat{\mathbf{x}} \rVert . $$
由第二个不等式可得$\hat{\mathbf{x}} \neq \mathbf{0}$。将第一个不等式除以$\sigma_{\min}$，将第二个不等式除以$\sigma_{\max}$，再把两式相除。
:::

::: lean prop:lsq-sensitivity
:::

这个界限有两部分。因子$\kappa(A)$来自矩阵：当各列接近线性相关时，它很大，所以很长的$\mathbf{x}$会对应很短的结果$A\mathbf{x}$。比值$\lVert \delta\mathbf{b} \rVert / \lVert \mathbf{p} \rVert$来自数据。若$\mathbf{b}$与$C(A)$的夹角为$\theta$，则$\lVert \mathbf{p} \rVert = \lVert \mathbf{b} \rVert \cos\theta$，所以残差大的不良拟合会使界限变得更差。上面的例子达到了这一定界：$\hat{\mathbf{x}} = (1, 0)$对应$\mathbf{b} = (1, 0, 0)$，而$\delta\mathbf{b} = (0, \delta, 0)$给出$\lVert \delta\hat{\mathbf{x}} \rVert = \delta/\varepsilon = \kappa(A)\,\lVert \delta\mathbf{b} \rVert / \lVert \mathbf{p} \rVert$。

$A$中的误差也会影响结果。当$A$变化时，上界中有一项$\kappa(A)$，还有一项量级为$\kappa(A)^2\tan\theta$[@trefethenbau1997，第18讲]。当残差较小时，$\tan\theta$较小，由第一项主导。

## 为什么正规方程会损失有效数字

计算机大约能处理16位十进制数字。一个好的方法（如Householder QR）会计算一个问题的精确解，该问题的数据与你的数据只在最后几位不同[@higham2002，第20章]。若残差较小，由@eq:lsq-sensitivity可知，数据约有$10^{-16}$的相对变化时，解可变化$\kappa(A) \cdot 10^{-16}$。所以QR方法大约损失$\log_{10}\kappa(A)$位数字。

正规方程求解的方程组，其矩阵为$A^{\mathsf T}A$；形成和求解该方程组时的舍入误差，相当于对$A^{\mathsf T}A$的扰动。它的条件数是原矩阵条件数的平方：
$$ \kappa(A^{\mathsf T}A) = \kappa(A)^2 . $$
第13章用奇异值分解证明了这一点。因此正规方程大约损失$2\log_{10}\kappa(A)$位数字，是QR方法的两倍。

::: example ex:lsq-condition-lauchli (Läuchli矩阵)
对于@sec:least-squares-qr中的矩阵$A$，它的两列是$(1, \varepsilon, 0)$和$(1, 0, \varepsilon)$。
$$ \lVert A\mathbf{x} \rVert^2 = (x_1 + x_2)^2 + \varepsilon^2(x_1^2 + x_2^2) . $$
对于单位向量$\mathbf{x}$，第一项在$\mathbf{x} = (1, -1)/\sqrt2$处取值为$0$，在$\mathbf{x} = (1, 1)/\sqrt2$处取值为$2$，因为$(x_1 + x_2)^2 \le 2(x_1^2 + x_2^2)$。所以$\sigma_{\min} = \varepsilon$，约为$\sigma_{\max} = \sqrt{2 + \varepsilon^2}$，而$\kappa(A) \approx 1.4/\varepsilon$。当$\varepsilon = 10^{-8}$时，这个值是$1.4 \cdot 10^8$。矩阵$A^{\mathsf T}A$把$(1, 1)$映到$(2 + \varepsilon^2)(1, 1)$，把$(1, -1)$映到$\varepsilon^2(1, -1)$，所以它在这两个正交方向上分别伸长了$2 + \varepsilon^2$倍和$\varepsilon^2$倍。它的条件数约为$2/\varepsilon^2 = 2 \cdot 10^{16}$，大于16位数字能容纳的$10^{16}$，这就是计算出的$A^{\mathsf T}A$为何是奇异的。
:::

@fig:normal-vs-qr展示了这条规则的实际作用。它把次数为1到13的多项式拟合到$[0, 1]$上21个精确数据点，所以残差为0。随着次数增加，各列$1, t, \dots, t^d$越来越接近线性相关，$\kappa(A)$从约4增长到约$10^{10}$。QR的误差约按$\kappa(A) \cdot 10^{-16}$增长，并保持在$10^{-7}$以下。正规方程的误差在对数坐标上增长约快一倍，在接近$\kappa(A) = 10^9$时，计算出的解已没有正确的有效数字。

::: figure fig:normal-vs-qr {fig=a1-normal-vs-qr width=0.75}
多项式拟合（次数1到13，21个精确数据点）中，最小二乘解相对于条件数$\kappa(A)$的相对误差。QR方法保持在$10^{-7}$以下。正规方程损失大约两倍的有效数字，并在接近$\kappa(A) = 10^9$时失效。
:::

::: pitfall pit:lsq-small-residual
残差小并不代表$\hat{\mathbf{x}}$准确。当$\kappa(A)$很大时，存在一个很长的向量$\mathbf{y}$，它的乘积$A\mathbf{y}$却很短，而$\hat{\mathbf{x}} + \mathbf{y}$的残差与$\hat{\mathbf{x}}$几乎相同。因此许多彼此相距很远的向量几乎能同样好地拟合数据，数据无法从中选出答案。换用更好的方法也无济于事。应改进模型，例如像@sec:approximation那样使用正交的列，或收集能区分各列的数据。
:::

::: pitfall pit:lsq-units
条件数取决于单位。如果$A$的一列以千米为单位表示长度，另一列以毫米为单位，那么$\kappa(A)$可能仅仅因为单位不同而很大。把每一列都除以其长度后，$\hat{\mathbf{x}}$只按相同的比例因子缩放，而$\kappa(A)$通常会大大减小。
:::

::: check chk:conditioning
1. 求$A$的条件数$\kappa(A)$，其中两列为$(2, 0, 0)$和$(0, 0.01, 0)$。
2. 对哪个$\mathbf{b}$有$\mathbf{p} = \mathbf{0}$？此时$\hat{\mathbf{x}}$是多少？
3. 若$\kappa(A) = 10^6$，在双精度下，当残差较小时，你可预期从QR方法和正规方程中得到多少个正确数字？
:::
