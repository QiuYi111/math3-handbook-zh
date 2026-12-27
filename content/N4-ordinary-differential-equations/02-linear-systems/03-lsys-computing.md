---
title: 指数矩阵的计算
---

该级数定义了$e^{tA}$，但这种方法难以得到它的公式。本节给出三种在有限步内完成的方法：通过特征向量、通过若尔当标准型，以及通过凯利-哈密顿定理。第三种方法仅需特征值。

## 特征向量与复特征值

若$A$具有由$\mathbf{v}_1, \dots, \mathbf{v}_n$构成的特征向量基，其对应的特征值为$\lambda_1, \dots, \lambda_n$，则@thm:exp-diagonal可得$e^{tA} = Pe^{tD}P^{-1}$，其中$P$的列向量为$\mathbf{v}_j$和$D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$。就解而言，满足$\mathbf{x}(0) = c_1 \mathbf{v}_1 + \dots + c_n \mathbf{v}_n$的解为
$$ \mathbf{x}(t) = c_1 e^{\lambda_1 t} \mathbf{v}_1 + \dots + c_n e^{\lambda_n t} \mathbf{v}_n . $$ {#eq:lsys-eigen-solution}
每一个特征向量张成一条直线，解在该直线上不会离开，并且在该直线上解的增长或衰减如同 $e^{\lambda_j t}$。

一个实矩阵可以有复特征值。它们成对出现$a \pm ib$，上述公式对复向量也成立。为了得到实解，我们取实部和虚部。

::: proposition prop:lsys-real-pair (一对复特征值)
设$A$为实矩阵，并设$A\mathbf{v} = \lambda\mathbf{v}$，其中$\lambda = a + ib$，$b \ne 0$，且$\mathbf{v} = \mathbf{u} + i\mathbf{w}$，$\mathbf{u}$和$\mathbf{w}$为实向量。则$\mathbf{u}$与$\mathbf{w}$线性无关，它们张成的平面在$A$下不变；在这个平面的基$(\mathbf{u}, \mathbf{w})$下，
$$ A \text{ acts as } M = \begin{bmatrix} a & b \\ -b & a \end{bmatrix}, \qquad e^{tM} = e^{at} \begin{bmatrix} \cos bt & \sin bt \\ -\sin bt & \cos bt \end{bmatrix} . $$ {#eq:lsys-real-pair}
这个平面上的实数解是$e^{at}(\cos(bt)\mathbf{u} - \sin(bt)\mathbf{w})$和$e^{at}(\sin(bt)\mathbf{u} + \cos(bt)\mathbf{w})$，以及它们的组合。
:::

::: proof
$A(\mathbf{u} + i\mathbf{w}) = (a + ib)(\mathbf{u} + i\mathbf{w})$的实部和虚部分别给出$A\mathbf{u} = a\mathbf{u} - b\mathbf{w}$和$A\mathbf{w} = b\mathbf{u} + a\mathbf{w}$，因此该平面不变，且$A[\mathbf{u} \ \mathbf{w}] = [\mathbf{u} \ \mathbf{w}]M$。若$\mathbf{w} = c\mathbf{u}$，其中$c$为实数，则$\mathbf{v} = (1 + ic)\mathbf{u}$和$\mathbf{u}$将是一个实特征向量，对应非实数特征值$\lambda$；而$\mathbf{u} = \mathbf{0}$也以同样方式被排除。因此$\mathbf{u}$和$\mathbf{w}$线性无关。写$M = aI - bK$，其中$K = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$。矩阵$aI$和$K$可交换，且$e^{-btK}$是由@ex:dyn-exp-examples给出的旋转，旋转角为$-bt$，所以由@lem:lsys-exp-commute得@eq:lsys-real-pair。解是$[\mathbf{u} \ \mathbf{w}]e^{tM}$的各列。
:::

这是简单特征值对下A2（@thm:jor-real）的实若尔当标准型。在$(\mathbf{u}, \mathbf{w})$的坐标中，每个解以角速度$b$旋转，长度按因子$e^{at}$变化。

::: example ex:lsys-spiral-exp (一个螺旋)
设 $A = \begin{bmatrix} -1 & -4 \\ 1 & -1 \end{bmatrix}$，其特征值为 $-1 \pm 2i$。对于 $\lambda = -1 + 2i$，$A - \lambda I = \begin{bmatrix} -2i & -4 \\ 1 & -2i \end{bmatrix}$的核由 $\mathbf{v} = (2i, 1)$张成，因此 $\mathbf{u} = (0, 1)$且 $\mathbf{w} = (2, 0)$。在 $P = [\mathbf{u} \ \mathbf{w}]$条件下，$c = \cos 2t$与 $s = \sin 2t$。
$$ e^{tA} = P e^{tM} P^{-1} = e^{-t} \begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix} \begin{bmatrix} c & s \\ -s & c \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1/2 & 0 \end{bmatrix} = e^{-t} \begin{bmatrix} c & -2s \\ s/2 & c \end{bmatrix} . $$
在$t = 0$处，这是$I$，其在$t = 0$处的导数为$-I + \begin{bmatrix} 0 & -4 \\ 1 & 0 \end{bmatrix} = A$，这符合预期。
:::

## 若尔当标准型

如果$A$的特征向量太少，A2就给出若尔当标准型$A = PJP^{-1}$，其中$J$由块$\lambda I + N$组成，在每个块中$N$在对角线上方有1。则$e^{tA} = Pe^{tJ}P^{-1}$，且$e^{tJ}$由各块的指数矩阵组成。对于大小为$m$的块，@thm:jor-exp-block给出
$$ e^{t(\lambda I + N)} = e^{\lambda t} \Big( I + tN + \frac{t^2}{2!} N^2 + \dots + \frac{t^{m - 1}}{(m - 1)!} N^{m - 1} \Big) , $$ {#eq:lsys-jordan-exp}
因为$\lambda I$与$N$可交换，且$N^m = 0$。所以$e^{tA}$的元素是函数$t^k e^{\lambda t}$的线性组合，其中$k$小于关于$\lambda$的最大块的大小。

当$A$只有一个特征值$\lambda$时，完全不需要$P$。矩阵$N = A - \lambda I$由凯利-哈密顿定理是幂零的，因为特征多项式为$(\lambda - x)^n$，且它与$\lambda I$可交换。因此@eq:lsys-jordan-exp成立，其中$N = A - \lambda I$，$m = n$。

::: example ex:lsys-double (二重特征值)
设 $A = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$。迹为 $4$，行列式为 $4$，因此特征多项式为 $(x - 2)^2$。这里 $N = A - 2I = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$具有 $N^2 = 0$，且
$$ e^{tA} = e^{2t}(I + tN) = e^{2t} \begin{bmatrix} 1 + t & t \\ -t & 1 - t \end{bmatrix} . $$
唯一的特征向量是$(1, -1)$的倍数。该直线以外的解包含项$te^{2t}$。
:::

最简单的情况是$\lambda = 0$和$N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$，具有$e^{tN} = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$。解为$x_1 = x_1(0) + t x_2(0)$、$x_2 = x_2(0)$：每个点沿水平线以速度$x_2(0)$移动。这是平面的剪切，如@fig:lsys-jordan-shear所示，同时展示了具有$\lambda < 0$的块的流动。

::: figure fig:lsys-jordan-shear {fig=n4-lsys-jordan-shear width=0.9}
(a)$N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$的流：正方形$[0, 1]^2$及其在$e^{tN}$下于$t = 1$和$t = 2$时的像。轨线是水平直线，轴$x_2 = 0$上的点是平衡点。(b)$\mathbf{x}' = (-I + N)\mathbf{x}$的解。它们都趋于$\mathbf{0}$，并且除特征线上的点外，所有解都转向，沿特征线趋于$\mathbf{0}$。
:::

## Putzer的方法

若尔当标准型需要广义特征向量。下一种方法不需要它们，只用特征值和凯利-哈密顿定理。

::: proposition prop:lsys-putzer (Putzer的方法)
设$\lambda_1, \dots, \lambda_n$为$n \times n$矩阵$A$的特征值，按重数列出，顺序任意。令
$$ P_0 = I, \qquad P_k = (A - \lambda_k I) P_{k - 1} \quad (k = 1, \dots, n) , $$
并设$r_1, \dots, r_n$是三角方程组的解：
$$ r_1' = \lambda_1 r_1, \quad r_1(0) = 1; \qquad r_k' = \lambda_k r_k + r_{k - 1}, \quad r_k(0) = 0 \quad (k = 2, \dots, n) . $$ {#eq:lsys-putzer-system}
然后
$$ e^{tA} = \sum_{k = 0}^{n - 1} r_{k + 1}(t) P_k . $$ {#eq:lsys-putzer}
:::

::: proof
方程@eq:lsys-putzer-system是一阶线性方程，可逐个求解，使用第一章的公式。设$\Phi(t)$为@eq:lsys-putzer的右边。则$\Phi(0) = r_1(0)P_0 = I$。由$P_{k + 1}$的定义得$AP_k = P_{k + 1} + \lambda_{k + 1}P_k$。令$r_0 = 0$。则
$$ \Phi' - A\Phi = \sum_{k = 0}^{n - 1} (\lambda_{k + 1} r_{k + 1} + r_k) P_k - \sum_{k = 0}^{n - 1} r_{k + 1} (P_{k + 1} + \lambda_{k + 1} P_k) = \sum_{k = 0}^{n - 1} r_k P_k - \sum_{k = 1}^{n} r_k P_k = -r_n P_n . $$
现在$P_n = (A - \lambda_n I) \cdots (A - \lambda_1 I)$是$A$在$A$处的特征多项式，符号相反，因此由凯利-哈密顿定理（@thm:minp-cayley-hamilton）得$P_n = 0$。所以$\Phi' = A\Phi$且$\Phi(0) = I$。$\Phi$的每一列满足$\mathbf{x}' = A\mathbf{x}$，且初始值与$e^{tA}$的对应列相同，由@thm:lsys-exp-solution得$\Phi = e^{tA}$。
:::

特征值可能是复数，此时$r_k$和$P_k$为复数，但它们的和为实数。对于$n = 2$，该方法给出闭式公式。这里$r_1 = e^{\lambda_1 t}$，且$r_2$是方程$r_2' = \lambda_2 r_2 + e^{\lambda_1 t}$在$r_2(0) = 0$下的解：
$$ r_2(t) = \frac{e^{\lambda_1 t} - e^{\lambda_2 t}}{\lambda_1 - \lambda_2} \ (\lambda_1 \ne \lambda_2), \qquad r_2(t) = t e^{\lambda_1 t} \ (\lambda_1 = \lambda_2) , $$
且$e^{tA} = e^{\lambda_1 t} I + r_2(t)(A - \lambda_1 I)$。对于$n = 3$，特征值$-\frac12$、$-1$和$-2$对应的三个函数$r_k$画在@fig:lsys-putzer中。

::: figure fig:lsys-putzer {fig=n4-lsys-putzer width=0.75}
特征值$\lambda_1 = -\frac12$、$\lambda_2 = -1$和$\lambda_3 = -2$在Putzer方法中的函数$r_1$、$r_2$和$r_3$。每个$r_k$在$k \ge 2$时从$r_k(0) = 0$开始，在$r_{k - 1}$的补充下增长，然后衰减。该程序用龙格-库塔方法求解@eq:lsys-putzer-system，并与闭式公式核对。
:::

## $2 \times 2$矩阵的闭式公式

对于一个实矩阵$2 \times 2$，Putzer公式的一个对称形式避免了复数。设$\tau = \frac12 \operatorname{tr} A$和$q = \tau^2 - \det A$，并令$B = A - \tau I$。矩阵$A$的特征值为$\tau \pm \sqrt{q}$，由凯利-哈密顿定理可知$B^2 = qI$，因为$B$的迹为$0$，行列式为$-q$。矩阵$e^{tB}$的级数则分解为其偶数项和奇数项，并且有$e^{tA} = e^{\tau t} e^{tB}$：

::: algorithm alg:lsys-expm2 ($2 \times 2$矩阵的指数)
1. $\tau \gets \frac12 \operatorname{tr} A$, $q \gets \tau^2 - \det A$, $w \gets \sqrt{|q|}$
2. 如果 $q > 0$: $c \gets \cosh wt$, $s \gets (\sinh wt)/w$
3. 如果 $q < 0$: $c \gets \cos wt$, $s \gets (\sin wt)/w$
4. 如果 $q = 0$: $c \gets 1$, $s \gets t$
5. 返回 $e^{\tau t}(cI + s(A - \tau I))$
:::

```go file=examples/N4/linear/linear.go region=expm2
tau := (a[0][0] + a[1][1]) / 2
q := tau*tau - (a[0][0]*a[1][1] - a[0][1]*a[1][0])
var c, s float64
switch w := math.Sqrt(math.Abs(q)); {
case w*math.Abs(t) < 1e-8:
    c, s = 1+q*t*t/2, t*(1+q*t*t/6) // the series, for small |q t^2|
case q > 0:
    c, s = math.Cosh(w*t), math.Sinh(w*t)/w
default:
    c, s = math.Cos(w*t), math.Sin(w*t)/w
}
e := math.Exp(tau * t)
return M2{
    {e * (c + s*(a[0][0]-tau)), e * s * a[0][1]},
    {e * s * a[1][0], e * (c + s*(a[1][1]-tau))},
}
```

当$w|t|$很小时，程序用级数的前几项代替情况$q = 0$，因为在那种情况下$\sinh(wt)/w$会丢失有效数字。测试中，程序把这个程序的计算结果与级数本身、以及与A1（@alg:expm）中缩放与平方的方法作比较，比较对象包括鞍点、节点、螺旋点和若尔当块。该公式是精确的，但并不总是最佳的计算方式：当$q > 0$较大时，$c$和$s\,w$都接近$\frac12 e^{wt}$，矩阵中某一项的两项可能相互抵消。Moler和Van Loan[@molervanloan2003]的综述比较了多种计算$e^{tA}$的方法及其失效情况。

::: check chk:lsys-computing
1. 使用$2 \times 2$公式，在$A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$的情况下求$e^{tA}$。
2. 在Putzer方法中，对于哪些矩阵$A$，$P_1 = 0$成立？此时公式给出什么结果？
3. 如果$A$是$3 \times 3$矩阵，只有一个特征值$-1$，并且只有一个线性无关的特征向量，那么$e^{tA}$中会出现$t$的哪些函数？
:::
