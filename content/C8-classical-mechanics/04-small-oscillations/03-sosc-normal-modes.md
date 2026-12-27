---
title: 简正模式
---

方程$T_0q'' + U_0q = 0$把所有坐标耦合在一起。本节找一组坐标，使这些方程分解成$n$个独立的方程。

## 同一形状的运动

我们寻找一种运动，其中所有坐标同步摆动：$q(t) = \cos(\nu t)\,s$，其中列向量$s \ne 0$固定。把它代入@eq:sosc-linear，得到
$$ U_0s = \nu^2\,T_0s . $$ {#eq:sosc-generalized}
所以$\lambda = \nu^2$必须是下面方程的根
$$ \det(U_0 - \lambda T_0) = 0 , $$ {#eq:sosc-secular}
这是关于$\lambda$的$n$次多项式方程。矩阵$T_0^{-1}U_0$一般不对称，但根都是实数，并且有足够多的列$s$。

::: theorem thm:sosc-normal-modes (简正模式)
设$T_0$和$U_0$是实对称$n \times n$矩阵，且$T_0$是正定的。那么存在实数$\lambda_1 \le \lambda_2 \le \dots \le \lambda_n$以及$\mathbb{R}^n$的一组基$s_1, \dots, s_n$，使得
$$ s_j \cdot T_0s_k = \begin{cases} 1 & \text{if } j = k , \\ 0 & \text{if } j \ne k , \end{cases} \qquad U_0s_k = \lambda_k\,T_0s_k . $$ {#eq:sosc-orthogonal}
数$\lambda_k$是@eq:sosc-secular的根，按重数计。令$q = \sum_k y_ks_k$，则二次部分为
$$ T_2 = \tfrac12\sum_k (y_k')^2 , \qquad U_2 = \tfrac12\sum_k \lambda_ky_k^2 , $$ {#eq:sosc-diagonal}
且方程$T_0q'' + U_0q = 0$变为（当$k = 1, \dots, n$时）方程$y_k'' = -\lambda_ky_k$。若$U_0$是正定的，则所有$\lambda_k$都是正的。
:::

::: lean thm:sosc-normal-modes
:::

你将在@exr:sosc-normal-modes中证明这一点。思路是使用$x \cdot T_0y$作为内积。用Cholesky因子$C$将$T_0 = CC^{\mathsf T}$写成分解形式。在坐标$x = C^{\mathsf T}q$下，动能为$\frac12\lVert x'\rVert^2$，而势能具有对称矩阵
$$ A = C^{-1}U_0C^{-\mathsf T} . $$ {#eq:sosc-reduced}
谱定理（@thm:spectral-real）给出了$A$的一组标准正交特征向量基，而$C^{-\mathsf T}$将它变换回基$s_1, \dots, s_n$。

与@thm:inv-simultaneous-diagonal比较：两个可对角化算子只有在可交换时才有共同的特征向量基。两个二次型则不必可交换。但若没有正定形式，该定理可能失效：$\frac12(x^2 - y^2)$和$xy$没有共同的对角基（@exr:sosc-two-forms）。

@fig:sosc-ellipses展示了双摆的该定理。沿$s_1$和$s_2$，两个椭圆的切线互相平行，因为$U_0s$和$T_0s$在那里是法向量。

::: figure fig:sosc-ellipses {fig=c8-sosc-ellipses width=0.95}
双摆的椭圆$q \cdot T_0q = 1$（动能）和$q \cdot U_0q = 1$（势能）。(a) 在角度$q = (\theta_1, \theta_2)$下。沿$s_1$或$s_2$的每条虚线与两个椭圆相交于切线平行的点。(b) 在坐标$y_1, y_2$下，第一个椭圆是单位圆，第二个椭圆的轴沿坐标轴，半轴分别为$1/\nu_1$和$1/\nu_2$。
:::

## 三种简正模式

方程$y'' = -\lambda y$有三种解：
$$ y = \begin{cases} A\cos(\nu t - \delta) & \text{if } \lambda = \nu^2 > 0 , \\ a + bt & \text{if } \lambda = 0 , \\ ae^{\kappa t} + be^{-\kappa t} & \text{if } \lambda = -\kappa^2 < 0 . \end{cases} $$ {#eq:sosc-three-kinds}

::: definition def:sosc-normal-mode (简正模式)
线性化系统的**简正模式**是形如$q(t) = A\cos(\nu t - \delta)\,s$的运动，其中$\nu > 0$、$U_0s = \nu^2T_0s$，且$s \ne 0$。列向量$s$就是该模式的形状。
:::

::: lean def:sosc-normal-mode
:::

::: definition def:sosc-normal-frequency (简正频率)
@eq:sosc-secular的正根$\lambda_k$对应的数$\nu_k = \sqrt{\lambda_k}$称为该系统在平衡点处的**简正频率**。别称是特征频率。
:::

::: lean def:sosc-normal-frequency
:::

::: definition def:sosc-zero-mode (零模)
**零模**是满足$U_0s = 0$的列向量$s \ne 0$。此时$\lambda = 0$是@eq:sosc-secular的一个根，并且对任意数$a$和$b$，$q(t) = (a + bt)s$都是线性化系统的一个运动。
:::

::: lean def:sosc-zero-mode
:::

由@eq:sosc-congruence可知，频率与坐标系无关：若$\tilde{q} = Jq$，则$\det(U_0 - \lambda T_0) = (\det J)^2\det(\tilde{U}_0 - \lambda\tilde{T}_0)$。该模式的周期为$2\pi/\nu$。

若$U_0$是正定的，则线性化系统的每个运动都是$n$个简正模式的叠加。由@eq:sosc-diagonal可知，每个模式保持自己的能量$\frac12(y_k'^2 + \nu_k^2y_k^2)$，能量不会从一个模式转移到另一个模式。初始条件确定振幅：由@eq:sosc-orthogonal、$y_k(0) = s_k \cdot T_0q(0)$和$y_k'(0) = s_k \cdot T_0q'(0)$给出。

若两个根相等，即$\lambda_k = \lambda_{k+1}$，则$s_k$和$s_{k+1}$的任意组合仍是某个模式的形状。例如球面摆，它可以在任意竖直平面内摆动。

若某个$\lambda_k$为负，则在线性系统中，沿$s_k$的小幅初始位移会像$e^{\kappa t}$那样增长。双摆中一根杆朝上的两个平衡点就是这种情况。第4.1节的两个结果不涵盖它们。但线性化有特征值$\kappa > 0$，所以它们在非线性系统中也不稳定（@exr:lzn-unstable-not-stable）。

::: pitfall pit:sosc-zero-mode (零模不是振荡)
当$\lambda = 0$时，解为$a + bt$；当$b \ne 0$时，它不具有周期性，而且无界。整个系统可能稳定，也可能不稳定，如@pit:sosc-flat所示。
:::

## 计算

当$n = 2$时，方程@eq:sosc-secular是二次方程。对于更大的$n$，我们按证明的思路进行：化为一个对称矩阵，并使用A1中的雅可比方法（@alg:jacobi-eigen）。

::: algorithm alg:sosc-normal-modes (简正模式)
1. 输入：对称的$n \times n$矩阵$T_0$和$U_0$，其中$T_0$是正定的，以及容差$\varepsilon > 0$
2. 用$T_0 = CC^{\mathsf T}$计算Cholesky因子$C$；若失败，则停止：$T_0$不是正定的
3. 解$CB = U_0$求$B$，并解$CA = B^{\mathsf T}$求$A$
4. 用@alg:jacobi-eigen计算$A$的特征值$\lambda_1 \le \dots \le \lambda_n$和标准正交特征向量$x_1, \dots, x_n$
5. 对$k = 1, \dots, n$：解$C^{\mathsf T}s_k = x_k$求$s_k$
6. 对$k = 1, \dots, n$：若$\lambda_k > \varepsilon$，则令$\nu_k = \sqrt{\lambda_k}$；若$\lvert\lambda_k\rvert \le \varepsilon$，则报告一个零模；否则报告一个增长解
7. 返回$\lambda_k$、$s_k$以及第6步的报告
:::

第3步得到矩阵@eq:sosc-reduced：$B = C^{-1}U_0$，且$B^{\mathsf T} = U_0C^{-\mathsf T}$，因为$U_0$是对称的。所有方程组都是三角形的。包`examples/C8/modes`包含第2步到第5步的代码，矩阵按行存储。

```go file=examples/C8/modes/modes.go region=modes
c, err := Cholesky(t)
if err != nil {
    return nil, nil, err
}
a := zero(len(u))
for i, row := range u { // the rows of B^T, for C B = U
    a[i] = lower(c, row)
}
a = transpose(a)
for i, row := range a { // C A = B^T, and A is symmetric
    a[i] = lower(c, row)
}
lambda, s = Jacobi(a)
for k, x := range s {
    s[k] = upper(c, x)
}
```

计算出的零根很少恰好为$0$。它可能算成$-10^{-17}$，没有实平方根。所以第6步需要容差$\varepsilon$，它是$A$的范数的一个小倍数。

::: check chk:sosc-normal-modes
1. 求出数$\lambda_1, \lambda_2$，以及$T_0 = I$和$U_0 = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$的形状。
2. 一个$n = 2$的系统有$\lambda_1 = 0$和$\lambda_2 = 4$。写出线性化系统的所有运动。哪些是周期运动？
3. 证明：当$\lambda_j \ne \lambda_k$时，由$U_0s_j = \lambda_jT_0s_j$和$U_0s_k = \lambda_kT_0s_k$可推出$s_j \cdot T_0s_k = 0$。
:::
