---
title: 线性化
---

在极小值附近，势能看起来像抛物线。如果我们只保留这个抛物线，方程就变成线性方程。本节把这一步讲清楚，并说明这样做丢失了什么。

## 二次项部分

设$p$是自然系统$L = T - U$的一个平衡点。取一个满足$q(p) = 0$的坐标图。函数$U$在$0$处的一阶导数为零，所以它的泰勒多项式从常数项和二次型开始。

::: definition def:sosc-quadratic-parts (二次部分)
设$T_0$和$U_0$是元素为如下形式的对称矩阵
$$ (T_0)_{ij} = g_{ij}(0) , \qquad (U_0)_{ij} = \frac{\partial^2 U}{\partial q^i\partial q^j}(0) . $$
动能和势能在$p$处的二次部分为
$$ T_2(v) = \tfrac12\, v \cdot T_0v , \qquad U_2(q) = \tfrac12\, q \cdot U_0q . $$ {#eq:sosc-quadratic}
函数$L_2(q, v) = T_2(v) - U_2(q)$是$p$处的线性化拉格朗日函数。
:::

::: lean def:sosc-quadratic-parts
:::

这里$q$和$v$是$n$维列向量。矩阵$T_0$总是正定的。矩阵$U_0$只是对称的。

设$\tilde{q} = \chi(q)$是另一个坐标图，满足$\chi(0) = 0$，并令$J = D\chi(0)$。那么
$$ T_0 = J^{\mathsf T}\tilde{T}_0J , \qquad U_0 = J^{\mathsf T}\tilde{U}_0J . $$ {#eq:sosc-congruence}
第一条规则成立，因为$\tilde{v} = Jv$在$p$处。第二条规则，对$U(q) = \tilde{U}(\chi(q))$求二阶导数。包含$\chi$的二阶导数项带有因子$\partial\tilde{U}/\partial\tilde{q}^i$，该因子在$p$处为$0$。

## 线性方程

::: proposition prop:sosc-linearized (线性化系统)
在$(p, 0)$处对场$Z$的线性化是线性系统
$$ q' = v , \qquad T_0v' = -U_0q . $$ {#eq:sosc-first-order}
它的解是拉格朗日函数$L_2$的运动，也就是下面方程的解
$$ T_0q'' + U_0q = 0 . $$ {#eq:sosc-linear}
:::

::: proof
由@eq:lagm-natural-equations，该场是$Z(q, v) = (v, a(q, v))$，其中$G(q)a = -\nabla U(q) - b(q, v)$。这里$G = (g_{ij})$，$\nabla U$是偏导数组成的列，而$b$的每个元素是若干项$b_{jk}(q)v^jv^k$之和。$b$在$(0, 0)$处的导数为$0$，因为$b$关于$v$是二次的。其中$a = 0$。对$G(q)a = -\nabla U(q) - b$在$(0, 0)$处求导。函数$a$沿方向$(\delta q, \delta v)$的导数则是$G(0)\,\delta a = -U_0\,\delta q$的解$\delta a$。由于$G(0) = T_0$，这就是@eq:sosc-first-order。$L_2$的拉格朗日方程是$\frac{d}{dt}(T_0q') = -U_0q$，即@eq:sosc-linear。
:::

::: lean prop:sosc-linearized
:::

因此我们可以线性化运动方程，或者保留$L$的二次部分。第二种方法更简短，因为它不需要运动方程。

::: example ex:sosc-hoop-frequency (滚动环上的珠子)
由@prop:lagm-hoop，半径为$R$的环上的珠子有平衡$q_*$，当$\Omega^2 > g/R$时满足$\cos q_* = g/(R\Omega^2)$。它的方程是$L = \frac12mR^2v^2 - V(q)$的方程，其中$V(q) = -mgR\cos q - \frac12mR^2\Omega^2\sin^2 q$。所以$T_0 = mR^2$，且$U_0 = V''(q_*) = mgR\cos q_* - mR^2\Omega^2\cos 2q_*$。把$g/R = \Omega^2\cos q_*$和$\cos 2q_* = 2\cos^2 q_* - 1$代入其中，结果是$U_0 = mR^2\Omega^2\sin^2 q_*$。线性方程是$x'' = -\Omega^2\sin^2 q_*\,x$，其中$x = q - q_*$，频率为$\Omega\sin q_*$，来自@prop:lagm-hoop。
:::

## 线性方程能判定什么

设$U_0$是正定的。我们将在第4.3节中看到，这时@eq:sosc-linear的所有解都是振荡的叠加。当$n = 1$时，线性化系统是一个中心；对于更大的$n$，@eq:sosc-first-order的所有特征值都是$\pm i\nu$的形式，其中$\nu > 0$。但小的非线性项仍可能在很长时间后把运动推远。

对于一般系统，这种情况会发生。@prop:lzn-center-fails给出了这样一类系统：它们的线性化以中心为平衡，而解却呈螺旋远离。所以线性化不能证明稳定性。在力学中，证明来自能量：如果$U_0$是正定的，则$U$有严格极小值，并且@thm:sosc-lagrange-dirichlet适用于非线性系统本身。

这个近似有多好？令$q = \varepsilon x$。关于$(x, x')$的方程在$x$、$x'$和$\varepsilon$上光滑，并且在$\varepsilon = 0$处就是线性方程。所以在一个固定的有界时间区间内，当$\varepsilon$很小时，$x$与初值相同的@eq:sosc-linear的解很接近（@thm:dep-continuous）。在长时间区间内这可能失效：单摆的周期随振幅增大，所以摆动很多次以后，两种运动会不再同步。

::: pitfall pit:sosc-flat (奇异矩阵 $U_0$)
如果$U_0$不是正定的，一般说来二次部分不能判定稳定性。在$\mathbb{R}$上，取$T = \frac12v^2$，势能$q^4$和$-q^4$都在$0$处有$U_0 = 0$，且满足同一个线性方程$q'' = 0$。第一个有严格极小值，所以$0$是稳定的。对于第二个，$q'' = 4q^3$，并且从任意$q > 0$处静止开始的运动都会远去。
:::

::: check chk:sosc-linearization
1. 求质量为$m$的质点位于@exr:lagm-parabola的导线$y = kx^2$上、在$x = 0$处、坐标为$x$时的$T_0$和$U_0$，然后求频率。
2. 以同一根导线的弧长作为坐标。为什么不用计算就能得到相同的频率？
3. 一个系统的线性化拉格朗日函数为$L_2 = \frac12v^2$。关于这个平衡的稳定性，你能知道什么？
:::
