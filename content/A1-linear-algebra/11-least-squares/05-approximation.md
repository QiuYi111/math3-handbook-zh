---
title: 函数逼近
---

传感器在每个周期记录32次一个周期信号。你想用几个波来描述这个信号：一个常数，加上一些形如$\cos jt$和$\sin jt$的项，并使这一描述尽量接近这32次读数。这是一个最小二乘问题，有$2n + 1$个未知系数。它的矩阵有一个特殊性质：各列向量互相正交，所以正规方程组的矩阵是对角阵，每个系数都只由一个点积给出。

## 把样本看作向量

取整数$N \ge 3$，以及周期$[0, 2\pi)$中均匀分布的$N$个时刻$t_k = 2\pi k/N$，其中$k = 0, 1, \dots, N - 1$。周期为$2\pi$的函数$f$给出它在这些时刻的样本向量
$$ \mathbf{f} = (f(t_0), f(t_1), \dots, f(t_{N-1})) \quad\text{in } \mathbb{R}^N . $$
写出$\cos jt$和$\sin jt$的样本向量的$\mathbf{c}_j$和$\mathbf{s}_j$。然后$\mathbf{c}_0 = \mathbf{1}$是全为一的向量。一个三角多项式
$$ p(t) = A_0 + \sum_{j=1}^{n} (A_j \cos jt + B_j \sin jt) $$
样本向量为$A_0\mathbf{c}_0 + \sum_j (A_j\mathbf{c}_j + B_j\mathbf{s}_j)$。因此，最小二乘法中的最佳$p$是$\mathbf{f}$在$\mathbf{c}_0, \mathbf{c}_1, \mathbf{s}_1, \dots, \mathbf{c}_n, \mathbf{s}_n$张成空间上的投影。在第10章中，函数$1, \cos x, \sin x, \dots$对于由积分定义的内积（@ex:orth-orthonormal-lists）是正交的。它们的样本对于普通的点积（$\mathbb{R}^N$）也是正交的。

证明基于关于圆周上等间距分布的点的一个事实。

::: lemma lem:lsq-sum-zero (一圈内的求和)
设$m$为整数，满足$0 < m < N$。则
$$ \sum_{k=0}^{N-1} \cos(m t_k) = 0 \qquad\text{and}\qquad \sum_{k=0}^{N-1} \sin(m t_k) = 0 . $$
:::

::: proof
设$\mathbf{z}_k = (\cos m t_k, \sin m t_k)$，单位圆上夹角为$m t_k = 2\pi mk/N$的点，设$\mathbf{S} = \mathbf{z}_0 + \dots + \mathbf{z}_{N-1}$。旋转$R$由角度$\theta = 2\pi m/N$将$\mathbf{z}_k$映射到$\mathbf{z}_{k+1}$，并将$\mathbf{z}_{N-1}$映射到夹角为$2\pi m$的点，即$\mathbf{z}_0$。因此$R$交换这些点，且$R\mathbf{S} = \mathbf{S}$，即$(R - I)\mathbf{S} = \mathbf{0}$。矩阵$R - I$的行列式为$(\cos\theta - 1)^2 + \sin^2\theta = 2 - 2\cos\theta$。这不等于0，因为$0 < \theta < 2\pi$。所以$R - I$可逆，且$\mathbf{S} = \mathbf{0}$。矩阵$\mathbf{S}$的两个元素是这两个和。
:::

正弦和为$m = 0$时也为0，对于$-N < m < 0$也是如此，因为$\sin(-x) = -\sin x$和$\cos(-x) = \cos x$，余弦和同样为0。

::: proposition prop:discrete-fourier (采样的正弦和余弦是正交的)
设$N \ge 3$，并设$j$和$l$为整数，满足$0 \le j, l < N/2$。则下标小于$N/2$的向量$\mathbf{c}_0, \mathbf{c}_1, \mathbf{s}_1, \mathbf{c}_2, \mathbf{s}_2, \dots$互相正交，且
$$ \mathbf{c}_0 \cdot \mathbf{c}_0 = N, \qquad \mathbf{c}_j \cdot \mathbf{c}_j = \mathbf{s}_j \cdot \mathbf{s}_j = \frac{N}{2} \quad (1 \le j < N/2) . $$
:::

::: proof
三角函数的乘积公式给出
$$ \begin{aligned} \mathbf{c}_j \cdot \mathbf{c}_l &= \tfrac12 \sum_k \bigl(\cos((j - l)t_k) + \cos((j + l)t_k)\bigr), \\ \mathbf{s}_j \cdot \mathbf{s}_l &= \tfrac12 \sum_k \bigl(\cos((j - l)t_k) - \cos((j + l)t_k)\bigr), \\ \mathbf{s}_j \cdot \mathbf{c}_l &= \tfrac12 \sum_k \bigl(\sin((j + l)t_k) + \sin((j - l)t_k)\bigr). \end{aligned} $$
由于$j$和$l$位于$N/2$之下，因此数字$j + l$和$j - l$严格介于$-N$与$N$之间。由@lem:lsq-sum-zero及其中的注记可知，每个正弦和均为0，所以$\mathbf{s}_j \cdot \mathbf{c}_l = 0$。每个余弦和为0，除非其$t_k$的倍数为0，此时其值为$N$。对于$j \neq l$，既非$j - l$也非$j + l$为0，因此$\mathbf{c}_j \cdot \mathbf{c}_l = \mathbf{s}_j \cdot \mathbf{s}_l = 0$。对于$j = l \ge 1$，仅有$j - l$为0，从而得到$N/2$。对于$j = l = 0$，两者皆为0，故得$\mathbf{c}_0 \cdot \mathbf{c}_0 = N$。
:::

## 傅里叶系数

::: definition def:fourier-coefficient (傅里叶系数)
设$\mathbf{f}$为函数$f$在$N$时刻取值的$t_k$个样本组成的向量。它的离散**傅里叶系数**为
$$ a_0 = \frac{1}{N}\,\mathbf{f} \cdot \mathbf{c}_0, \qquad a_j = \frac{2}{N}\,\mathbf{f} \cdot \mathbf{c}_j, \qquad b_j = \frac{2}{N}\,\mathbf{f} \cdot \mathbf{s}_j \qquad (1 \le j < N/2) . $$
:::

所以$a_0$是各样本的平均值。每个系数是$\mathbf{f}$在由正交向量$\mathbf{v}$之一确定的直线上的投影系数$(\mathbf{f} \cdot \mathbf{v})/(\mathbf{v} \cdot \mathbf{v})$。

::: theorem thm:lsq-best-trigonometric (最佳三角多项式)
设$1 \le n < N/2$。在所有次数不超过$n$的三角多项式$p$中，平方和$\sum_k (f(t_k) - p(t_k))^2$在下面这个多项式中达到最小：
$$ p(t) = a_0 + \sum_{j=1}^{n} (a_j \cos jt + b_j \sin jt) , $$
其系数为$\mathbf{f}$的傅里叶系数；最小的平方和为
$$ \lVert \mathbf{f} \rVert^2 - N a_0^2 - \frac{N}{2}\sum_{j=1}^{n} (a_j^2 + b_j^2) . $$
:::

::: proof
$p$的采样向量遍历$2n + 1$个向量$\mathbf{c}_0, \mathbf{c}_1, \mathbf{s}_1, \dots, \mathbf{c}_n, \mathbf{s}_n$张成的空间$W$。由@prop:discrete-fourier可知，这些向量两两正交，且都非零。将各向量除以自身的长度，再用@prop:orth-projection-formula，就知道$\mathbf{f}$在$W$上的投影是各项$\frac{\mathbf{f} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\,\mathbf{v}$的和，相应的系数是$a_0$、$a_j$和$b_j$。由@thm:best-approximation，投影$\mathbf{p}$是$W$中离原向量最近的点。由于$\mathbf{f} - \mathbf{p}$与$\mathbf{p}$正交，有$\lVert \mathbf{f} - \mathbf{p} \rVert^2 = \lVert \mathbf{f} \rVert^2 - \lVert \mathbf{p} \rVert^2$。又因为各项正交，$\lVert \mathbf{p} \rVert^2$等于各项长度的平方和，即$N a_0^2 + \frac{N}{2}\sum (a_j^2 + b_j^2)$。
:::

::: lean thm:lsq-best-trigonometric
:::

最小二乘矩阵的各列两两正交，所以$A^{\mathsf T}A$是对角矩阵，解正规方程时每个未知数只需做一次除法。还有一个好处：加入次数为$n + 1$的项时，次数不超过$n$的系数保持不变。如果各列不正交，例如@sec:fitting的各次幂$1, t, t^2, \dots$，每加入一列都会改变所有旧的系数。

::: example ex:lsq-square-wave (一个方波)
设$f$为方波：在$(0, \pi)$上取值为$1$，在$(\pi, 2\pi)$上取值为$-1$，在$0$和$\pi$处取值为$0$，并取$N = 32$。则$\lVert \mathbf{f} \rVert^2 = 30$，因为有两个样本为0。该函数是奇函数，$f(-t) = -f(t)$，且样本成对出现，使每个$a_j$都等于0。它还满足$f(t + \pi) = -f(t)$，所以下标$j$为偶数的$b_j$都等于0。其余系数为
$$ b_1 = 1.269, \qquad b_3 = 0.412, \qquad b_5 = 0.234, \qquad b_7 = 0.152 . $$
由@thm:lsq-best-trigonometric，只用不超过$\sin t$的项、不超过$\sin 3t$的项和不超过$\sin 7t$的项时，平方误差和依次为$30 - 16 b_1^2 = 4.23$，然后为$1.51$，再为$0.27$。@fig:fourier-square-wave画出了这三个三角多项式。
:::

::: figure fig:fourier-square-wave {fig=a1-fourier-square-wave width=1}
32个方波样本的最佳三角多项式，分别只用不超过$\sin t$的项、不超过$\sin 3t$的项和不超过$\sin 7t$的项。圆点表示样本。在样本处的平方误差和依次为$4.23$、$1.51$和$0.27$。
:::

这个计算背后的几何图像就是本章开头的那幅图，只是把$\mathbb{R}^3$换成了$\mathbb{R}^{32}$。向量$\mathbf{s}_1/4$和$\mathbf{s}_3/4$两两垂直且长度为1，张成一个平面。$\mathbf{f}$在这个平面上的投影，坐标为$\mathbf{f} \cdot \mathbf{s}_1/4 = 4b_1 = 5.08$和$4b_3 = 1.65$，残差的长度为$\sqrt{1.51} \approx 1.23$。这三个数把$\mathbf{f}$放在一个三维空间里，如@fig:fourier-projection所示。

::: figure fig:fourier-projection {fig=a1-fourier-projection width=0.7}
采样的方波$\mathbf{f}$在$\mathbb{R}^{32}$中，沿三个坐标方向$\mathbf{s}_1/4$、$\mathbf{s}_3/4$和残差方向画出。它在采样的$\sin t$和$\sin 3t$所张成的平面上的投影为$5.08\,\mathbf{s}_1/4 + 1.65\,\mathbf{s}_3/4$，残差与这个平面垂直。
:::

当$N$增大时，系数中的求和变成积分。求和$\frac{2}{N}\sum_k f(t_k)\sin(j t_k)$是积分$f(t)\sin jt$的黎曼和的$\frac{1}{\pi}$倍，步长为$2\pi/N$，因此对于只有少数跳跃间断点的函数，它趋近于$\frac{1}{\pi}\int_0^{2\pi} f(t)\sin jt\,dt$。对方波，这个极限是$4/(\pi j)$，即当$j = 1, 3, 5, 7$时，依次为$1.273$、$0.424$、$0.255$和$0.182$。例子中的系数略小一些。这些极限就是经典的傅里叶系数，即在内积由@ex:orth-orthonormal-lists给出的函数空间中投影的系数。后续各卷中的分析课程会研究无穷级数。

::: pitfall pit:lsq-aliasing
样本无法区分快波和慢波。当$N = 4$时，$\sin 3t$在$0, \tfrac{\pi}{2}, \pi, \tfrac{3\pi}{2}$处的样本为$(0, -1, 0, 1)$，这正是$-\sin t$的样本。一般来说，$\cos((N - j)t)$和$\cos jt$的样本相同。这就是@prop:discrete-fourier把下标限制在$j = N/2$以下的原因。当$j = N/2$时，对偶数$N$，向量$\mathbf{s}_{N/2}$等于$\mathbf{0}$，而$\mathbf{c}_{N/2} = (1, -1, 1, \dots)$的平方长度是$N$，不是$N/2$。
:::

::: check chk:approximation
1. 对于$N = 4$，写出向量$\mathbf{c}_0$、$\mathbf{c}_1$和$\mathbf{s}_1$，并检验它们是否正交。
2. 求样本 $\mathbf{f} = (1, 2, 3, 2)$ 在 $N = 4$ 下的离散傅里叶系数 $a_0$、$a_1$ 和 $b_1$。
3. 为什么加入一个项$\cos(n + 1)t$时，原来的系数保持不变？
:::
