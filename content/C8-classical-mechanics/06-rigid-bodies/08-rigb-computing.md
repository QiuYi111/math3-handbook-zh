---
title: 计算旋转
---

一个简短的程序可以解本章的方程。旋转$R$需要小心处理，因为它必须保持在群中。

## 欧拉方程

::: algorithm alg:rigb-euler (欧拉方程的两个检验)
1. 输入：转动惯量$I_1, I_2, I_3 > 0$，初始值$\boldsymbol{\Omega}_0$，步长$h > 0$和步数$n$
2. 用@eq:rigb-integrals计算$\boldsymbol{\Omega}_0$的$E$和$\lvert\mathbf{M}\rvert^2$
3. 对于$k = 0, 1, \dots, n - 1$：
4. $\quad$用@alg:foe-rk4走一步，求出$\boldsymbol{\Omega}' = \mathbb{I}^{-1}(\mathbb{I}\boldsymbol{\Omega} \times \boldsymbol{\Omega})$的$\boldsymbol{\Omega}_{k+1}$
5. $\quad$计算$\boldsymbol{\Omega}_{k+1}$的$E$和$\lvert\mathbf{M}\rvert^2$，并记录最大的变化量
6. 返回$\boldsymbol{\Omega}_0, \dots, \boldsymbol{\Omega}_n$和最大的两个变化量
:::

Go 包`rigidbody`在`EulerStep`中有这一步。取$I = (1, 2, 3)$时，$\boldsymbol{\Omega}_0 = (1, 1, 1)$和$h = 10^{-3}$这两条：两个常数在时间$100$内的变化都小于$10^{-11}$。取$h = 0.1$时能量变化$3.3 \cdot 10^{-5}$，取$h = 0.05$时变成$1.0 \cdot 10^{-6}$。这些测试看不出沿极线的误差，那是时间上的误差。

## 群内的一步

用龙格-库塔法对$R' = R\hat{\boldsymbol{\Omega}}$的九个元素走一步时，是将矩阵相加。矩阵相加的结果一般不再是旋转，所以结果会离开$SO(3)$。取$h = 0.1$，经过时间$100$，$R^{\mathsf T}R - I$的一个元素会增长到$4.4 \cdot 10^{-4}$。更好的办法是相乘。

::: algorithm alg:rigb-lie-step (群中的一步)
1. 输入：转动惯量、$\boldsymbol{\Omega}_k$、$R_k \in SO(3)$和步长$h > 0$
2. 从$\boldsymbol{\Omega}_k$出发，用@alg:rigb-euler走一步，步长为$h/2$，求出$\bar{\boldsymbol{\Omega}}$；再从$\bar{\boldsymbol{\Omega}}$出发走同样一步，求出$\boldsymbol{\Omega}_{k+1}$
3. 设定$\mathbf{w} = h\bar{\boldsymbol{\Omega}}$和$r = \lvert\mathbf{w}\rvert$
4. 若$r > 0$，设$\alpha = \frac{\sin r}{r}$和$\beta = \frac{1 - \cos r}{r^2}$；若$r = 0$，设$\alpha = 1$和$\beta = \frac12$
5. 设 $R_{k+1} = R_k\bigl(I + \alpha\hat{\mathbf{w}} + \beta\hat{\mathbf{w}}^2\bigr)$
6. 返回 $\boldsymbol{\Omega}_{k+1}$ 和 $R_{k+1}$
:::

由@prop:lgp-rodrigues可知，第5步中的因子是旋转$e^{\hat{\mathbf{w}}}$，@alg:lgp-exp对一般群计算的就是它。所以$R_{k+1}$是若干旋转的乘积，只有舍入才可能把它移出$SO(3)$。函数`Exp`计算这个因子，用$1 - \cos r = 2\sin^2(r/2)$计算，$r$较小时不丢失有效数字。

```go file=examples/C8/rigidbody/rigidbody.go region=lie
// LieStep moves w and R by the time h: R is multiplied by the rotation with
// the angular velocity w(t + h/2) of the middle of the step.
func LieStep(I, w Vec, r Mat, h float64) (Vec, Mat) {
    mid := EulerStep(I, w, h/2)
    r = r.Mul(Exp(Vec{h * mid[0], h * mid[1], h * mid[2]}))
    return EulerStep(I, mid, h/2), r
}
```

当$\boldsymbol{\Omega}$为常数时，这一步是精确的。一般情形下误差为$O(h^3)$。为说明这一点，设$S(\tau) = R(t_0)^{\mathsf T}R(t_0 + \tau)$，其中$t_0$取步长的中点；再设$S(\tau) = I + \tau\hat{\boldsymbol{\Omega}} + \frac12\tau^2(\hat{\boldsymbol{\Omega}}^2 + \hat{\boldsymbol{\Omega}}') + O(\tau^3)$，取$t_0$处的值。简单计算可得$S(h/2) = S(-h/2)e^{h\hat{\boldsymbol{\Omega}}} + O(h^3)$。旋转不改变此前各步误差的大小，所以固定时间内走$n$步，误差为$O(nh^3) = O(h^2)$。

向量$R_k\mathbb{I}\boldsymbol{\Omega}_k$应为常数，因此用它检验$R$。起始取$(1, 1, 1)$，时间到$100$时，最大误差为$8.6 \cdot 10^{-3}$（$h = 0.1$）；时间$2.1 \cdot 10^{-3}$时，最大误差为$h = 0.05$。走$10^5$步、$h = 0.01$后，$R^{\mathsf T}R - I$的每个元素都小于$10^{-12}$。

## 单位四元数

第二种方法使用$\rho$的双重覆盖@thm:lgp-su2-so3。设$R(t) = \rho(q(t))$，其中$q$是单位四元数，并把$\boldsymbol{\Omega}$看作纯四元数。因为$d\rho_1(\mathbf{w}) = 2\hat{\mathbf{w}}$，所以方程$R' = R\hat{\boldsymbol{\Omega}}$变为$q' = \frac12q\,\boldsymbol{\Omega}$。步骤5变为$q_{k+1} = q_k\bigl(\cos\frac r2 + \sin\frac r2\,\frac{\mathbf{w}}{r}\bigr)$；当$r = 0$时，因子为$1$。将$q_{k+1}$除以其长度，可消除长度带来的舍入误差。四元数$q$与$-q$给出相同的旋转，因此不要逐项比较两个四元数。函数`QuatStep`完成这一步。

## 顶部

::: algorithm alg:rigb-top (欧拉角中的拉格朗日陀螺)
1. 输入：$I_1$，$I_3$，$mgl$，初始的$\varphi, \theta, \psi$满足$0 < \theta < \pi$，速率$\theta'$，$\varphi'$，$\psi'$，步长$h > 0$和步数$n$
2. 用@eq:rigb-top-integrals计算常数$M_3$和$M_z$，如果$\lvert M_z\rvert = \lvert M_3\rvert$，就停止
3. 重复$n$次：对$(\varphi, \theta, \psi, \theta')$执行一步@alg:foe-rk4，使用@eq:rigb-top-rates和$I_1\theta'' = -U_{\mathrm{eff}}'(\theta)$
4. 返回状态，以及$E_*$的最大变化量
:::

由@prop:rigb-top-reduction可知，角$\theta$始终夹在两个圆之间，因此在精确运动中$\sin\theta$不会接近$0$。如果$\lvert M_z\rvert$接近$\lvert M_3\rvert$，转轴就可能接近竖直方向，所以那里的步长必须很小。对于静止的陀螺，在物体坐标系中使用@eq:rigb-heavy，并用@alg:rigb-lie-step。

::: check chk:rigb-computing
1. 为什么@alg:rigb-lie-step第5步中的新因子必须放在$R_k$的右边？
2. 计算四元数$q_{k+1}$，对应$\mathbf{w} = \pi\mathbf{e}_3$和$q_k = 1$。它是哪种旋转？
3. 一个程序把$E$和$\lvert\mathbf{M}\rvert^2$保存到$10^{-12}$。这是否说明$\boldsymbol{\Omega}(100)$有理由支持$10^{-12}$？
:::
