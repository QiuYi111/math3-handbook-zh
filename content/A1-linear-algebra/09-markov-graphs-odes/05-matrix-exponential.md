---
title: 矩阵指数
---

方程$x' = ax$的解是$e^{at}x_0$。能不能把$\mathbf{x}' = A\mathbf{x}$的解写成$e^{tA}\mathbf{x}_0$，即指数上有一个矩阵？公式@eq:dyn-solution需要一组特征向量作为基，但有些矩阵没有特征向量，例如@sec:multiplicities的剪切变换。本节用$e^x$的幂级数来定义每个方阵的指数，并证明对每个$A$，$e^{tA}\mathbf{x}_0$是唯一的解。

除了@sec:linear-odes中列出的事实外，本节还用到微积分中关于级数的三个事实：

- $e^x = \sum_{k=0}^{\infty} x^k/k!$、$\cos x = \sum_{k=0}^{\infty} (-1)^kx^{2k}/(2k)!$和$\sin x = \sum_{k=0}^{\infty} (-1)^kx^{2k+1}/(2k+1)!$对每个实数$x$都成立；
- 若对每个$k$，都有$|u_k| \le v_k$，且$\sum v_k$收敛，则$\sum u_k$收敛；
- 对所有$t$都收敛的幂级数$\sum c_kt^k$，可以逐项求导，其导数为$\sum kc_kt^{k-1}$。

## 定义

::: definition def:matrix-exponential (矩阵指数)
$n \times n$矩阵$A$的**矩阵指数**是
$$ e^{A} = \sum_{k=0}^{\infty} \frac{A^k}{k!} = I + A + \frac{A^2}{2!} + \frac{A^3}{3!} + \cdots , $$ {#eq:dyn-exp}
其中该级数逐项收敛。对实数$t$，用$e^{tA}$表示$tA$的指数。
:::

该级数对每个$A$都收敛。设$m$是$A$中元素的最大绝对值。对$k$归纳，可证$A^k$中每个元素的绝对值至多为$n^{k-1}m^k \le (nm)^k$：$A^{k+1} = A^kA$的一个元素是$n$个乘积的和，每个乘积的绝对值至多为$(nm)^k \cdot m$。所以$t^kA^k/k!$的$(i, j)$位置上那个项的绝对值至多为$(|t|nm)^k/k!$，而这些数加起来等于$e^{|t|nm}$。由第二个事实，@eq:dyn-exp的每个元素都收敛。

::: example ex:dyn-exp-examples (四个指数)
1. 对于对角矩阵$D = \operatorname{diag}(d_1, \dots, d_n)$，它有$D^k = \operatorname{diag}(d_1^k, \dots, d_n^k)$，所以级数给出$e^{tD} = \operatorname{diag}(e^{td_1}, \dots, e^{td_n})$。
2. 对于$N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$，因为$N^2 = 0$，所以级数只有有限项：$e^{tN} = I + tN = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$。
3. 对于$A = \lambda I + N$，矩阵$\lambda I$和$N$可交换，由二项式公式得$A^k = \lambda^kI + k\lambda^{k-1}N$。于是$e^{tA} = \sum_k \frac{t^k\lambda^k}{k!}I + \sum_{k \ge 1} \frac{t^k\lambda^{k-1}}{(k-1)!}N = e^{\lambda t}(I + tN)$。矩阵$A$不能对角化，方程$\mathbf{x}' = A\mathbf{x}$的解里也含$te^{\lambda t}$。
4. 对于$J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$，幂以 4 为周期重复：$J^2 = -I$，$J^3 = -J$，$J^4 = I$。级数中的偶数项给出$(1 - t^2/2! + t^4/4! - \cdots)I = (\cos t)I$，奇数项给出$(\sin t)J$。因此$e^{tJ} = \begin{bmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{bmatrix}$，即旋转角度$t$的旋转矩阵。
:::

第四个例子解释了@prop:dyn-rotation：旋转-缩放矩阵$C = aI + bJ$满足$e^{tC} = e^{at}e^{btJ}$，因为$aI$与$J$可交换。@fig:exp-series展示了级数的部分和如何逼近旋转。

::: figure fig:exp-series {fig=a1-exp-series width=0.65}
$S_N(t) = \sum_{k=0}^{N} t^kJ^k/k!$是$e^{tJ}$的部分和。把它作用在$\mathbf{x}_0 = (1, 0)$上，取$0 \le t \le 2\pi$和$N = 2, 4, 8$以及 16。精确解$e^{tJ}\mathbf{x}_0$是单位圆（用强调色标出）。每个部分和在$t$较小时都沿着圆走，之后随着$N$增大而偏离圆；$S_{16}$只在接近$t = 2\pi$时才偏离。
:::

## 可对角化的矩阵

对可对角化的矩阵，不需要用到级数。和幂一样，它的指数也由特征值决定。

::: theorem thm:exp-diagonal (可对角化矩阵的指数)
若$A = PDP^{-1}$，其中$D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$，则
$$ e^{tA} = Pe^{tD}P^{-1}, \qquad e^{tD} = \operatorname{diag}(e^{\lambda_1 t}, \dots, e^{\lambda_n t}) . $$
:::

::: proof
对每一个 $k$, $A^k = PD^kP^{-1}$（@sec:diagonalization）。因此，部分和满足
$$ \sum_{k=0}^{N} \frac{t^kA^k}{k!} = P\Bigl(\sum_{k=0}^{N} \frac{t^kD^k}{k!}\Bigr)P^{-1} . $$
右边的每个元素都是中间那个求和各项元素的固定线性组合，系数由$P$和$P^{-1}$给出，因此收敛到$e^{tD}$中相应元素的同一个组合。当$N \to \infty$时，两边都收敛，于是$e^{tA} = Pe^{tD}P^{-1}$。$e^{tD}$的值是@ex:dyn-exp-examples中的第一个例子。
:::

::: lean thm:exp-diagonal
:::

::: example ex:dyn-exp-saddle (鞍点的指数)
对于@ex:dyn-saddle中的$A = \begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$，有$P = \begin{bmatrix} 1 & 1 \\ 2 & -2 \end{bmatrix}$和$P^{-1} = \frac14\begin{bmatrix} 2 & 1 \\ 2 & -1 \end{bmatrix}$。于是
$$ e^{tA} = P\begin{bmatrix} e^{3t} & 0 \\ 0 & e^{-t} \end{bmatrix}P^{-1} = \begin{bmatrix} (e^{3t} + e^{-t})/2 & (e^{3t} - e^{-t})/4 \\ e^{3t} - e^{-t} & (e^{3t} + e^{-t})/2 \end{bmatrix} . $$
它的第一列是@ex:dyn-saddle中从$(1, 0)$出发的解。它的行列式为$e^{2t}$，并且满足$2 = \operatorname{tr} A$。
:::

## $\mathbf{x}' = A\mathbf{x}$的解

::: theorem thm:linear-ode (线性系统的解)
对每个实$n \times n$矩阵$A$和每个$\mathbf{x}_0 \in \mathbb{R}^n$，方程$\mathbf{x}' = A\mathbf{x}$满足条件$\mathbf{x}(0) = \mathbf{x}_0$的解只有$\mathbf{x}(t) = e^{tA}\mathbf{x}_0$。
:::

::: proof
$e^{tA}$的每一项是关于$t$的幂级数，对所有$t$都收敛。根据第三条性质，其导数是各项导数构成的级数：
$$ \frac{d}{dt}e^{tA} = \sum_{k \ge 1} \frac{kt^{k-1}A^k}{k!} = A\sum_{k \ge 1} \frac{t^{k-1}A^{k-1}}{(k-1)!} = Ae^{tA} . $$
在右边用$A$做同样的计算，得到$e^{tA}A$，所以$A$与$e^{tA}$可交换。于是$\mathbf{x}(t) = e^{tA}\mathbf{x}_0$满足$\mathbf{x}' = Ae^{tA}\mathbf{x}_0 = A\mathbf{x}$，且$\mathbf{x}(0) = I\mathbf{x}_0 = \mathbf{x}_0$。

矩阵函数的乘积法则对逐项乘积成立，只要保持因子的顺序。首先，$W(t) = e^{tA}e^{-tA}$满足$W' = Ae^{tA}e^{-tA} - e^{tA}Ae^{-tA} = 0$，因为$A$与$e^{tA}$可交换。所以$W$是常数，且$W(t) = W(0) = I$。现在设$\mathbf{x}$为任意解，并令$\mathbf{z}(t) = e^{-tA}\mathbf{x}(t)$。则$\mathbf{z}' = -Ae^{-tA}\mathbf{x} + e^{-tA}A\mathbf{x} = \mathbf{0}$，所以$\mathbf{z}(t) = \mathbf{z}(0) = \mathbf{x}_0$。两边乘以$e^{tA}$：$\mathbf{x}(t) = e^{tA}e^{-tA}\mathbf{x}(t) = e^{tA}\mathbf{x}_0$。
:::

证明表明$e^{-tA}$是$e^{tA}$的逆，所以对每个$A$和$t$，$e^{tA}$都可逆。同样的思路给出$e^{(s+t)A} = e^{sA}e^{tA}$：固定$s$后，两边都是关于$t$的矩阵函数，其列向量都满足$\mathbf{x}' = A\mathbf{x}$，且在$t = 0$处的列向量相同。因此，时间$s + t$的解，就是从时间$s$的解出发、在时间$t$得到的解。矩阵$e^{hA}$把每个状态向前推进时间$h$，而抽样点$\mathbf{x}(0), \mathbf{x}(h), \mathbf{x}(2h), \dots$就是迭代$\mathbf{u}_{k+1} = e^{hA}\mathbf{u}_k$。由@thm:exp-diagonal可知，$e^{hA}$的特征值是$e^{h\lambda_i}$。

::: pitfall pit:dyn-exp-sum ($e^{A+B}$并不总是$e^Ae^B$)
对于数，有$e^{a+b} = e^ae^b$。对于矩阵，当$AB = BA$时此式成立，但一般不成立：@exr:dyn-exp-sum给出了两个$2 \times 2$矩阵，它们满足$e^{A+B} \ne e^Ae^B$。另外，$e^{tA}$不是由数$e^{ta_{ij}}$组成的矩阵。例如，零矩阵的指数是$I$，而不是全为 1 的矩阵。
:::

## 计算矩阵指数

对于较小的$tA$，级数的前几项就能给出全精度的$e^{tA}$。对于较大的$tA$，各项先增大，然后相互抵消。对于数$-20$，$\sum (-20)^k/k!$中最大的一项约为$4 \cdot 10^7$，而$e^{-20} \approx 2 \cdot 10^{-9}$。相对于最大项为$10^{-16}$的舍入误差，就已经比答案还大。[缩放与平方]{.idx}用公式$e^{tA} = (e^{tA/2^s})^{2^s}$避免了这些大项[@molervanloan2003]。

::: algorithm alg:expm (缩放与平方)
1. 选取最小的$s \ge 0$，使$B = tA/2^s$的范数不超过$\max_i \sum_j |b_{ij}| \le \tfrac12$
2. $E \gets I + B + B^2/2! + \dots + B^{12}/12!$
3. 重复 $s$ 次：$E \gets E^2$
4. 返回 $E$
:::

```go file=examples/A1/ode/expm.go region=expm
s := 0
for x := math.Abs(t) * norm(a); x > 0.5; x /= 2 {
    s++ // halve until the norm of tA / 2^s is at most 1/2
}
b := scaled(a, t/math.Ldexp(1, s))
e, term := identity(n), identity(n)
for k := 1; k <= Terms; k++ {
    term = scaled(mul(term, b), 1/float64(k)) // B^k / k!
    addTo(e, term)
}
for range s {
    e = mul(e, e) // e^{2B} = e^B e^B
}
return e
```

$B$的范数至多为$\tfrac12$时，$B^k$的范数至多为$2^{-k}$，且$B^{12}/12!$之后的项对每一项的改变都小于$2^{-12}/13! \approx 4 \cdot 10^{-14}$。每次平方都使时间步长加倍，并需要一次矩阵乘法，所以代价约为$12 + s$次乘法。程序的测试会对照@thm:exp-diagonal、$e^{tJ}$的旋转以及$e^{tN} = I + tN$进行检验。实际程序会用更好的有理函数替代泰勒多项式，并根据范数选取它的次数和$s$[@molervanloan2003]。

::: check chk:dyn-exp
1. 分别对$A = \begin{bmatrix} 2 & 0 \\ 0 & -3 \end{bmatrix}$和$A = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$计算$e^{tA}$。
2. 零矩阵的$e^{0}$是什么，$e^{tI}$又是什么？
3. 证明对可对角化的$A$，$\det e^{tA} = e^{t\operatorname{tr} A}$成立。
:::
