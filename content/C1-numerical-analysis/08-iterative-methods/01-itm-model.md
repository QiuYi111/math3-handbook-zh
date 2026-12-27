---
title: 模型问题
---

取一根长度为 1、两端固定的弦，受负载$f(x)$作用。其位移$u$满足$-u'' = f$在$(0, 1)$上，且满足$u(0) = u(1) = 0$。在区间内取$m$个点$x_j = jh$，其中$h = 1/(m + 1)$，并把$u''(x_j)$替换为第六章的二阶中心差分。于是未知量$u_j \approx u(x_j)$满足如下$m$个方程：
$$ \frac{-u_{j - 1} + 2 u_j - u_{j + 1}}{h^{2}} = f(x_j) , \qquad j = 1, \dots, m , \qquad u_0 = u_{m + 1} = 0 . $$ {#eq:itm-1d}
由@prop:qdr-central-error可知，这些方程在$h^{2}$阶上是精确的。在一维情况下，第七章的托马斯算法需$8m$次浮点运算来求解；而在二维和三维情况下，求解这些方程要困难得多。

## 离散拉普拉斯算子

在单位正方形上，泊松方程$-\Delta u = -u_{xx} - u_{yy} = f$在边界上满足$u = 0$，描述了受力的膜，或加热板的稳态温度。使用网格点$(jh, ih)$与$1 \le i, j \le m$，并在每个方向上采用中心差分法。

::: definition def:itm-discrete-laplacian (离散拉普拉斯算子)
设 $m \ge 1$ 和 $h = 1/(m + 1)$。一维 **离散拉普拉斯算子** 是 $m \times m$ 矩阵
$$ A_1 = \frac{1}{h^{2}} \begin{pmatrix} 2 & -1 & & \\ -1 & 2 & \ddots & \\ & \ddots & \ddots & -1 \\ & & -1 & 2 \end{pmatrix} . $$
二维离散拉普拉斯算子是阶数为$n = m^{2}$的矩阵$A_2$，将网格值$u_{ij}$、$1 \le i, j \le m$映射到
$$ (A_2 u)_{ij} = \frac{4 u_{ij} - u_{i - 1, j} - u_{i + 1, j} - u_{i, j - 1} - u_{i, j + 1}}{h^{2}} , $$ {#eq:itm-five-point}
其中当$i$或$j$为 0 或$m + 1$时，有$u_{ij} = 0$。方程组$A_2 u = f$连同$f_{ij} = f(jh, ih)$就是本章的[模型问题]{.idx}。
:::

::: lean def:itm-discrete-laplacian
:::

公式@eq:itm-five-point是五点[差分格式]{.idx}：点处权值为4，其四个邻点处权值为$-1$。若按行编号未知数，且在位置$(i - 1) m + j$处填入$u_{ij}$，则$A_2$为块三对角矩阵：
$$ A_2 = \frac{1}{h^{2}} \begin{pmatrix} T & -I & & \\ -I & T & \ddots & \\ & \ddots & \ddots & -I \\ & & -I & T \end{pmatrix} , \qquad T = \begin{pmatrix} 4 & -1 & & \\ -1 & 4 & \ddots & \\ & \ddots & \ddots & -1 \\ & & -1 & 4 \end{pmatrix} , $$
有$m$个阶为$m$的块。@fig:itm-laplacian展示了$m = 4$的模板及其模式。在第7章的语言中，$A_2$是一个带状矩阵，其带宽为$p = q = m$，且每行至多有五个非零元素。

::: figure fig:itm-laplacian {fig=c1-itm-laplacian width=0.85}
(a) @eq:itm-five-point 的五点差分格式。 (b) $h^{2} A_2$ 在 $m = 4$ 中的非零模式，按行编号：对角线（主对角线）为 4，其他标记项为 $-1$，各线条分隔出 $4 \times 4$ 块。
:::

迭代法不需要将矩阵表示为数组。它需要一个函数来计算$y = A_2 x$。Go方法`Apply`的类型为`Grid`，可直接从网格读取差分核：

```go file=examples/C1/iterative/iterative.go region=laplacian-2d
for i := 0; i < m; i++ {
    for j := 0; j < m; j++ {
        k := i*m + j
        v := 4 * x[k]
        if i > 0 {
            v -= x[k-m] // the neighbour below
        }
        if i < m-1 {
            v -= x[k+m] // the neighbour above
        }
        if j > 0 {
            v -= x[k-1] // the neighbour on the left
        }
        if j < m-1 {
            v -= x[k+1] // the neighbour on the right
        }
        y[k] = s * v
    }
}
```

例：对于$m = 1{,}000$的模型问题有$n = 10^{6}$个未知数，一个乘积大约需要$6n = 6 \cdot 10^{6}$次浮点运算，且仅需两个向量的存储空间。

反例：矩阵$\frac{1}{h^{2}} \operatorname{tridiag}(-1, 2, -1)$在两个角上各加上$-1$后，来自周期弦，它不是@def:itm-discrete-laplacian意义下的离散拉普拉斯算子。该矩阵是奇异的：每行元素之和为 0，所以全 1 向量属于它的核。

## 特征值与特征向量

::: proposition prop:itm-laplacian-eigen (离散拉普拉斯算子的特征值)
设 $h = 1/(m + 1)$。

1. 对于$k = 1, \dots, m$，向量$v_k$，其分量为$(v_k)_j = \sin(jk\pi h)$，是$A_1$的属于特征值$\lambda_k = \frac{4}{h^{2}} \sin^{2} \frac{k\pi h}{2}$的特征向量。这些就是所有的特征值，且$0 < \lambda_1 < \dots < \lambda_m$。
2. 对于$1 \le k, l \le m$，网格函数$v_{kl}$取值为$\sin(jk\pi h) \sin(il\pi h)$是$A_2$的特征向量，对应的特征值为$\lambda_k + \lambda_l$。这些都是$A_2$的所有特征值。
3. $A_1$和$A_2$都是对称正定矩阵，且两者条件数均为$\kappa_2 = \cot^{2} \frac{\pi h}{2}$，因此$\kappa_2 \approx \frac{4}{\pi^{2} h^{2}}$等于$h \to 0$。
:::

::: proof
1. 填入$\theta = k\pi h$。恒等式$\sin((j - 1)\theta) + \sin((j + 1)\theta) = 2 \sin(j\theta) \cos\theta$给出
$$ -\sin((j - 1)\theta) + 2 \sin(j\theta) - \sin((j + 1)\theta) = (2 - 2\cos\theta) \sin(j\theta) = 4 \sin^{2} \tfrac{\theta}{2} \, \sin(j\theta) . $$
对于$j = 1$，第一项是$\sin 0 = 0$，对于$j = m$，最后一项是$\sin((m + 1)k\pi h) = \sin(k\pi) = 0$。因此，该恒等式是$h^{2} A_1 v_k = 4 \sin^{2}(\theta/2) v_k$的第$j$行，对每一个$j$都成立，包括首行和末行，其中$A_1$仅有两个元素。向量$v_k$不为零，因为$(v_k)_1 = \sin(k\pi h) > 0$。角度$k\pi h/2$位于$(0, \pi/2)$内，其中$\sin^{2}$是递增的，所以$m$个特征值互异且为正，它们正是$m \times m$矩阵$A_1$的所有特征值。

2. 五点公式是沿网格一行方向的一维公式$j$与沿一列方向的一维公式$i$之和：$(A_2 u)_{ij} = h^{-2}(2u_{ij} - u_{i, j - 1} - u_{i, j + 1}) + h^{-2}(2u_{ij} - u_{i - 1, j} - u_{i + 1, j})$。对于$u = v_{kl}$，第一部分是固定$i$，把第1项应用于$j$，得到$\lambda_k v_{kl}$；第二部分是$\lambda_l v_{kl}$。$m^{2}$个向量$v_{kl}$相互正交，因为$v_k$是对称矩阵$A_1$对应于不同特征值的特征向量，而$v_{kl}$是$v_k$在$j$中的乘积与$v_l$在$i$中的乘积。因此，它们是$\mathbb{R}^{n}$的一组基，没有其他特征值。

3. 两个矩阵都对称，且特征值为正，所以都是正定矩阵。因此，$\kappa_2$是最大特征值与最小特征值之比。对于$A_1$，这个比值是$\sin^{2}(m\pi h/2) / \sin^{2}(\pi h/2)$。由于$m\pi h/2 = \pi/2 - \pi h/2$，分子是$\cos^{2}(\pi h/2)$，商为$\cot^{2}(\pi h/2)$。对于$A_2$，商为$2\lambda_m / 2\lambda_1$，是同一个数。最后，当$x$很小时，$\cot x \approx 1/x$成立。
:::

::: lean prop:itm-laplacian-eigen
:::

@fig:itm-eigenvectors展示了$m = 7$的三个特征向量。用第五章的语言来说，这些特征向量是离散正弦波，索引$k$表示频率。

::: figure fig:itm-eigenvectors {fig=c1-itm-eigenvectors width=0.95}
图中是$A_1$在$m = 7$、$h = 1/8$下的三个特征向量$v_1$、$v_2$和$v_7$。网格值（带重音）落在曲线$\sin(k\pi x)$上，空心点是边界值0。每个面板下方是$\lambda_k h^{2} = 4 \sin^{2}(k\pi/16)$。平滑的向量对应最小特征值，逐点来回锯齿状变化的向量对应最大特征值。
:::

例：对于初始网格，$m = 64$和$h = 1/65$。$A_2$的最小特征值是$\frac{8}{h^{2}} \sin^{2} \frac{\pi h}{2} \approx 2\pi^{2} \approx 19.7$，最大特征值约为$8/h^{2} \approx 33{,}800$，且为$\kappa_2 = \cot^{2}(\pi/130) \approx 1{,}712$。对于$m = 1{,}000$，$\kappa_2 \approx 4 \cdot 10^{5}$。条件数增长类似于$h^{-2}$：将$h$减半会使它变为原来的4倍。

::: pitfall pit:itm-not-near-singular
条件数大并不意味着$A_2$接近奇异。最小特征值趋向于$2\pi^{2}$，而不是0。$\kappa$的增长来自最大特征值$8/h^{2}$，它属于微分方程并不关心的锯齿形向量。不过，这些特征值确实决定了下文简单迭代的速度。
:::

## 为何不用消元法？

带状Cholesky分解对带宽$p$约需$n p^{2}$次浮点运算，分解因子会在带状区域产生填充（@prop:dls-band-lu，@fig:dls-laplacian-fill）。在二维情况下$p = m = n^{1/2}$：分解因子有$n^{3/2}$个元素，需$n^{2}$次浮点运算；当$m = 1{,}000$时，这相当于8吉字节和$10^{12}$次浮点运算。在三维情况下，带宽为$m^{2} = n^{2/3}$，分解因子有$n^{5/3}$个元素，需$n^{7/3}$次浮点运算。更好的排序可以减少填充，但不能消除填充。

一个迭代方法存储几个长度为 $n$ 的向量，并且每步大约进行 $10n$ 次浮点运算。本章其余部分讨论的是步数。

::: check chk:itm-model
1. 当$m = 100$时，$A_2$有多少个未知数，多少个非零元素？
2. 对于$m = 1$，$A_1$和$A_2$分别是什么？它们的特征值是什么？
3. 把$h$除以10时，$\kappa_2(A_2)$大约增大多少倍？
:::
