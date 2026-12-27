---
title: 拟合直线与曲线
---

弹簧在挂上重量时会伸长。你挂上 0、1、2 和 3 单位的重量，并测得长度为 1、2、2 和 4。胡克定律说长度与重量成正比，即长度是$c + dt$乘以重量$t$，但测量值存在误差，没有一条直线能通过所有四个点。你希望找到最符合数据的直线。这个问题称为@eq:lsq-four-points，其解答是直线$y = 0.9 + 0.9t$的@ex:lsq-normal-line。本节以相同的方式拟合直线、多项式、圆和轨道。

## 回归线

::: definition def:regression-line (回归线)
设$(t_1, y_1), \dots, (t_m, y_m)$为平面上的点，并非所有点具有相同的$t_i$。点的**回归线**是直线$y = \hat c + \hat d\,t$，使得$(\hat c, \hat d)$为系统$c + d\,t_i = y_i$的最小二乘解，其中$i = 1, \dots, m$为未知数。
:::

该系统的矩阵的列是$\mathbf{1} = (1, \dots, 1)$和$\mathbf{t} = (t_1, \dots, t_m)$。它们是线性无关的，因为并非所有$t_i$都相等，因此根据@thm:least-squares-unique，回归直线是唯一的。其斜率和截距可以用均值$\bar t = (t_1 + \dots + t_m)/m$和$\bar y = (y_1 + \dots + y_m)/m$表示出简洁的公式。

::: proposition prop:regression-line (回归直线的公式)
点$(t_1, y_1), \dots, (t_m, y_m)$的回归线经过均值点$(\bar t, \bar y)$，其斜率为
$$ \hat d = \frac{\sum_{i=1}^{m} (t_i - \bar t)(y_i - \bar y)}{\sum_{i=1}^{m} (t_i - \bar t)^2}, \qquad \hat c = \bar y - \hat d\,\bar t . $$ {#eq:lsq-regression-line}
残差$r_i = y_i - \hat c - \hat d\,t_i$相加等于$0$。
:::

::: proof
正则方程给出残差$\mathbf{r}$的$\mathbf{1} \cdot \mathbf{r} = 0$和$\mathbf{t} \cdot \mathbf{r} = 0$。第一个方程说明残差之和为0。它是$\sum y_i - m\hat c - \hat d \sum t_i = 0$，除以$m$得到$\hat c + \hat d\,\bar t = \bar y$。因此直线经过$(\bar t, \bar y)$。将第二个方程减去$\bar t$倍的第一个方程，得到$\sum (t_i - \bar t)\,r_i = 0$。在$\hat c = \bar y - \hat d\,\bar t$条件下，残差为$r_i = (y_i - \bar y) - \hat d\,(t_i - \bar t)$，所以
$$ \sum_{i=1}^{m} (t_i - \bar t)(y_i - \bar y) - \hat d \sum_{i=1}^{m} (t_i - \bar t)^2 = 0 . $$
第二个和为正，因为并非所有$t_i$等于$\bar t$，除以它得到$\hat d$。
:::

::: lean prop:regression-line
:::

::: example ex:lsq-regression (弹簧)
对于点$(0, 1)$、$(1, 2)$、$(2, 2)$和$(3, 4)$，均值是$\bar t = 1.5$和$\bar y = 2.25$。偏差$t_i - \bar t$是$-1.5, -0.5, 0.5, 1.5$，偏差$y_i - \bar y$是$-1.25, -0.25, -0.25, 1.75$。所以
$$ \hat d = \frac{1.875 + 0.125 - 0.125 + 2.625}{2.25 + 0.25 + 0.25 + 2.25} = \frac{4.5}{5} = 0.9, \qquad \hat c = 2.25 - 0.9 \cdot 1.5 = 0.9 . $$
残差是 $0.1$、$0.2$、$-0.7$ 和 $0.4$。它们相加为 0，其平方和为 $0.70$。@fig:regression-line画出直线和残差。
:::

::: figure fig:regression-line {fig=a1-regression-line width=0.7}
四个点$(0, 1)$、$(1, 2)$、$(2, 2)$和$(3, 4)$的回归直线$y = 0.9 + 0.9t$。竖直的线段是残差$0.1$、$0.2$、$-0.7$和$0.4$。该直线经过均值点$(\bar t, \bar y) = (1.5, 2.25)$。
:::

“最小二乘”这个名字有个图示。在每一个残差上画一个正方形，残差作为正方形的一条边。平方后的长度$\lVert \mathbf{r} \rVert^2$是所有正方形的总面积，而回归线使这个面积最小。任何其他直线都会产生更大的面积，如@fig:residuals-squares所示，对于直线$y = 1 + 0.8t$，其残差为$0$、$0.2$、$-0.6$和$0.6$。

::: figure fig:residuals-squares {fig=a1-residuals-squares width=0.95}
残差的平方。左图：回归线，总面积 $0.70$。右图：直线 $y = 1 + 0.8t$，总面积 $0.76$。没有一条直线的总面积能小于回归线。
:::

::: example ex:lsq-regression-nonexample (一点在另一点之上)
如果所有 $t_i$ 相等，设为 $t_i = 2$，则列向量 $\mathbf{1}$ 和 $\mathbf{t} = 2\cdot\mathbf{1}$ 是线性相关的。经过点 $(2, \bar y)$ 的每一条直线都是最小二乘拟合，因为其在 $t = 2$ 处的值为 $\bar y$，而均值是通过 @ex:lsq-mean 得到的最佳单个值。因此不存在唯一的回归直线。数据中不含关于斜率的信息。
:::

## 多项式

一条直线可能无法拟合数据。一个含有$d + 1$个未知系数的模型$y = c_0 + c_1 t + \dots + c_d t^d$在未知数上仍是线性的，尽管它在$t$上不是线性的。每个点给出一个方程$c_0 + c_1 t_i + \dots + c_d t_i^d = y_i$，该方程组的矩阵有行$(1, t_i, t_i^2, \dots, t_i^d)$。这是一个[Vandermonde矩阵]{.idx}。

::: proposition prop:lsq-vandermonde (多项式拟合是唯一的)
如果至少有$d + 1$个数$t_1, \dots, t_m$不同，那么具有行$(1, t_i, \dots, t_i^d)$的$m \times (d + 1)$矩阵的列向量线性无关。于是，恰好存在一个次数不超过$d$的多项式，能以最小二乘法拟合点$(t_i, y_i)$。
:::

::: proof
设 $A\mathbf{c} = \mathbf{0}$。则多项式 $c_0 + c_1 t + \dots + c_d t^d$在每一个 $t_i$处的值为 0，因此它至少有 $d + 1$个不同的根。次数不超过 $d$的非零多项式最多有 $d$个根，所以所有 $c_j$都为 0。因此 $N(A) = \{\mathbf{0}\}$，而 @thm:least-squares-unique给出其余部分。
:::

::: algorithm alg:polyfit (多项式拟合)
1. 如果 $m \le d$：停止，点太少
2. 对于$i = 1, \dots, m$和$j = 0, \dots, d$：
3. | $a_{ij} \leftarrow t_i^{\,j}$
4. 用 QR 分解求解$A\mathbf{c} = \mathbf{y}$的最小二乘解（@alg:lsq-qr）
:::

包`lsq`中的 Go 函数`PolyFit`按以下步骤进行。它调用@sec:least-squares-qr中的函数`QR`，它的测试拟合成@ex:lsq-regression的直线。

```go file=examples/A1/lsq/fit.go region=polyfit
if len(t) <= d {
    return nil, ErrTooFewPoints
}
a := qr.Zero(len(t), d+1)
for i, ti := range t {
    p := 1.0
    for j := 0; j <= d; j++ {
        a[i][j] = p // the entry t_i^j of the matrix
        p *= ti
    }
}
return QR(a, y)
```

高次多项式总是至少能完美拟合数据，因为次数为$d$的多项式属于次数为$d + 1$的多项式集合。对于$m$个点和次数为$m - 1$的多项式，平方范德蒙矩阵是可逆的，该多项式经过所有数据点，残差为$\mathbf{0}$。@fig:polyfit-degrees表明，这并不总是我们希望的结果。

::: figure fig:polyfit-degrees {fig=a1-polyfit-degrees width=1}
十组噪声数据点$\sin 2\pi t$在$[0, 1]$上的样本，分别用一次、三次和九次多项式拟合。平方残差之和为$2.48$、$0.18$和$0$。九次多项式经过每一个点，但在它们之间剧烈波动。
:::

::: pitfall pit:lsq-overfitting
残差小并不能证明模型良好。在@fig:polyfit-degrees中的九次拟合具有残差$\mathbf{0}$，但它只是跟随噪声，且在数据点之间预测的值比三次拟合更差。未知数的个数应远低于数据点的数量，并在未用于拟合的数据上测试模型。
:::

## 圆与轨道

一个模型在改变未知量后可能变为线性。以$(a, b)$为圆心、$\rho$为半径的圆是所有满足$(x - a)^2 + (y - b)^2 = \rho^2$的点的集合。该方程在$a$、$b$和$\rho$中不是线性的。将其展开并移项：
$$ 2a\,x + 2b\,y + c = x^2 + y^2, \qquad c = \rho^2 - a^2 - b^2 . $$
现在未知数$a$、$b$和$c$线性出现。每个点$(x_i, y_i)$给出一个方程，左边一行是$(2x_i, 2y_i, 1)$，右边是$x_i^2 + y_i^2$。

::: example ex:lsq-circle (过五个点的圆)
用圆拟合点$(1, 0)$、$(-1, 0)$、$(0, 1)$、$(0, -1)$和$(1, 1)$。该方程组及它的正规方程为
$$ \begin{bmatrix} 2 & 0 & 1 \\ -2 & 0 & 1 \\ 0 & 2 & 1 \\ 0 & -2 & 1 \\ 2 & 2 & 1 \end{bmatrix} \begin{bmatrix} a \\ b \\ c \end{bmatrix} = \begin{bmatrix} 1 \\ 1 \\ 1 \\ 1 \\ 2 \end{bmatrix}, \qquad \begin{bmatrix} 12 & 4 & 2 \\ 4 & 12 & 2 \\ 2 & 2 & 5 \end{bmatrix} \begin{bmatrix} a \\ b \\ c \end{bmatrix} = \begin{bmatrix} 4 \\ 4 \\ 6 \end{bmatrix} . $$
用第一个正规方程减去第二个，得到$8a - 8b = 0$，所以$a = b$。然后由$16a + 2c = 4$和$4a + 5c = 6$给出$a = \tfrac19$和$c = \tfrac{10}{9}$。圆心是$(\tfrac19, \tfrac19)$，且$\rho^2 = c + a^2 + b^2 = \tfrac{92}{81}$，所以$\rho = \sqrt{92}/9 \approx 1.066$。第五个点把圆从经过前四个点的单位圆略微向上、向右拉了一点，如@fig:circle-fit所示。
:::

::: figure fig:circle-fit {fig=a1-circle-fit width=0.6}
由五个点$(\pm 1, 0)$、$(0, \pm 1)$和$(1, 1)$得到的最小二乘圆，圆心为$(\tfrac19, \tfrac19)$，半径为$\sqrt{92}/9 \approx 1.066$。虚线是经过前四个点的单位圆。
:::

这个拟合使误差$x_i^2 + y_i^2 - 2a x_i - 2b y_i - c$很小。每个这样的误差都是$d_i^2 - \rho^2$，其中$d_i$是点到圆心的距离。这不是点到圆的距离$|d_i - \rho|$，所以两种拟合略有不同。把真实距离降到最小，会得到非线性的方程。线性拟合是一个好的初步结果，计算机可以再改进它。

同样的想法可以用来求轨道。行星沿椭圆运动，而椭圆是非经过原点的二次曲线的一种。
$$ a\,x^2 + b\,xy + c\,y^2 + d\,x + e\,y = 1 $$
如果二次曲线不经过原点，每个观测位置$(x_i, y_i)$给出五个未知数$a, b, c, d, e$的一个线性方程。观测超过五组时，最小二乘法可以确定这条二次曲线。这正是高斯在1801年为矮行星谷神星求解的一类问题。注释中讲述了这个故事。@fig:orbit-fit用沿轨道一段的15个模拟观测值拟合了一条二次曲线。

::: figure fig:orbit-fit {fig=a1-orbit-fit width=0.7}
用最小二乘法拟合的二次曲线，由沿绕太阳（太阳在原点）的轨道$r = 2/(1 + 0.25\cos\theta)$150度的15个模拟观测值得到，误差很小。拟合的椭圆（实线）在观测数据所在处与真实轨道（虚线）的偏差不超过$0.02$，在没有数据的远侧偏差最多达$0.09$。
:::

::: check chk:fitting
1. 求点 $(0, 0)$、$(1, 1)$ 和 $(2, 1)$ 的回归直线。
2. 为什么回归线总是经过$(\bar t, \bar y)$？
3. 你使用哪一矩阵将$y = c_0 + c_1 t + c_2 t^2$拟合到点$(-1, 2)$、$(0, 0)$、$(1, 1)$和$(2, 5)$？
4. 写出经过点 $(0, 0)$、$(2, 0)$、$(0, 2)$ 和 $(2, 2)$ 的圆的线性方程组。
:::
