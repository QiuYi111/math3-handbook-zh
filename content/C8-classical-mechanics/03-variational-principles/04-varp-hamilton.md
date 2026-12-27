---
title: 哈密顿原理
---

设$(Q, L)$为第二章的拉格朗日系统，函数$L$在$TQ$上光滑，或在$TQ \times J$上光滑（当它依赖于时间时）。其运动是满足每张局部坐标图中拉格朗日方程的曲线。我们现在不借助局部坐标图来描述这些运动[@arnold1989, §13]，[@marsdenratiu1999, 第八章]。

## 作用量

::: definition def:varp-action (作用泛函)
**作用泛函**$(Q, L)$为每条光滑曲线$\gamma \colon [a, b] \to Q$赋予一个数值
$$ S(\gamma) = \int_a^b L(\gamma(t), \gamma'(t), t) \, dt , $$ {#eq:varp-action}
它的作用量。固定端点的$\gamma$的一个变分是指一个光滑映射$(-\varepsilon, \varepsilon) \times [a, b] \to Q$，$(s, t) \mapsto \gamma_s(t)$，满足$\gamma_0 = \gamma$、$\gamma_s(a) = \gamma(a)$和$\gamma_s(b) = \gamma(b)$。如果对每个这样的变分，$S(\gamma_s)$在$s = 0$处的导数都是$0$，则称曲线$\gamma$关于$S$驻定。
:::

::: lean def:varp-action
:::

对于一个自然系统 $L = T - U$，作用量是动能与势能之差的积分，而不是总能量的积分。系统的端点和时间 $a$、$b$ 保持固定，变分曲线不必具有 $\gamma$ 的能量。

::: theorem thm:varp-hamilton-principle (哈密顿原理) {lean="none: the proof joins variations in several charts along one curve on a manifold, which is not done in Lean"}
光滑曲线$\gamma \colon [a, b] \to Q$是$(Q, L)$的运动，当且仅当它关于作用量是驻定的。
:::

这就是**哈密顿原理**。当一张坐标图包含整条曲线时，它就是@thm:varp-euler-lagrange。一般证明把$[a, b]$分成若干段，你在@exr:varp-hamilton-principle中完成这一步。该命题本身不涉及任何坐标图。所以，若一条曲线在某一族坐标图中满足拉格朗日方程，则它在每张坐标图中都满足。这是@thm:lagm-coordinate-free的第二个证明。

## 静止并不意味着最小。

对于振子$x'' = -x$，拉格朗日量为$L = \frac12 v^2 - \frac12 x^2$。设$x$是$[0, T]$上的一条运动，$h$是$C^1$中的函数$h(0) = h(T) = 0$。展开平方，并对$x'h'$分部积分：
$$ S(x + h) = S(x) + \int_0^T (x'h' - xh) \, dt + \tfrac12 I(h) = S(x) + \tfrac12 I(h) , \qquad I(h) = \int_0^T (h'^2 - h^2) \, dt . $$ {#eq:varp-second-variation}
因此$I$的符号决定$x$的作用量是否最小。

::: proposition prop:varp-short-minimum (短时间与长时间的振子行为)
令$h$遍历$[0, T]$上的$C^1$函数，满足$h(0) = h(T) = 0$。

1. 若$T < \pi$，则$I(h) \ge (1 - T^2/\pi^2)\int_0^T h'^2 \, dt$，且对$h \ne 0$有$I(h) > 0$。该运动是唯一作用量最小的曲线。
2. 若$T = \pi$，则$I(h) \ge 0$，等号成立当且仅当$h = c\sin t$。
3. 若$T > \pi$，则$I$同时取正值与负值。运动使作用既非最小也非最大。
:::

::: lean prop:varp-short-minimum
:::

证明是@exr:varp-short-minimum。$T = \pi$这一情形还有一个特别之处：所有满足$x(0) = 0$的运动都有$x(\pi) = 0$。所以在时间$\pi$内有无穷多条运动把$0$连到$0$，而没有运动把$0$连到$1$。

::: example ex:varp-oscillator (时间为 1 和 4 的情形)
当$T$不是$\pi$的整数倍时，从$x(0) = 0$到$x(T) = 1$的运动是$x = \sin t/\sin T$。其作用量为$\frac12\int_0^T \cos 2t \, dt/\sin^2 T = \frac12\cot T$，当$T = 1$时是$0.321046$，当$T = 4$时是$0.431846$。取$h = \sin(\pi t/T)$，则
$$ I(h) = \frac{T}{2} \Big( \frac{\pi^2}{T^2} - 1 \Big) . $$ {#eq:varp-second-variation-sine}
当$T = 1$时这是$4.434802$，当$T = 4$时这是$-0.766299$。所以对$T = 4$，曲线$x + h$有较小的作用量$0.431846 - 0.383150 = 0.048696$，如@fig:varp-action-oscillator所示。
:::

::: figure fig:varp-action-oscillator {fig=c8-varp-action-oscillator width=0.7}
振子的$x + sh$的作用量，取$x = \sin t/\sin T$和$h = \sin(\pi t/T)$。两个图像在$s = 0$处的斜率都等于$0$。该运动在$T = 1$时在该族中作用量最小，在$T = 4$时作用量最大。
:::

::: pitfall pit:varp-least-action (最小作用量的原则)
哈密顿原理常被称为最小作用量原理。运动的作用量是驻定的。当时间小于$\pi$时，振子的作用量最小；时间更长时则不然。并没有定理说自然界会节省作用量。
:::

## 离散作用

哈密顿原理也给出一种数值方法。令$L = \frac12 v^2 - U(q)$定义在$\mathbb{R}$上，固定端点$q(0) = q_a$和$q(T) = q_b$。取$h = T/n$，并取取值$q_0 = q_a, q_1, \dots, q_n = q_b$，离散作用量为
$$ S_h(q_1, \dots, q_{n-1}) = \sum_{j=0}^{n-1} \Big( \frac{(q_{j+1} - q_j)^2}{2h} - h\,\frac{U(q_j) + U(q_{j+1})}{2} \Big) . $$ {#eq:varp-discrete-action}
它是$n - 1$个数的函数，并且
$$ \frac{\partial S_h}{\partial q_j} = -\frac{q_{j+1} - 2q_j + q_{j-1}}{h} - h\,U'(q_j) . $$ {#eq:varp-discrete-gradient}
梯度为零给出$(q_{j+1} - 2q_j + q_{j-1})/h^2 = -U'(q_j)$。这是牛顿方程，其中二阶导数用差商代替。$S_h$的海森矩阵是三对角的：主对角线为$2/h - hU''(q_j)$，相邻对角线为$-1/h$。牛顿法每步求解一个三对角方程组，用类似@alg:bvp-tridiagonal的消元法。

::: algorithm alg:varp-discrete-action (离散作用的驻点)
1. 输入：$U'$，$U''$，端点$q_a$，$q_b$，时间$T > 0$，步数$n \ge 2$，容差$\varepsilon > 0$
2. 设定$h = T/n$和$q_j = q_a + (q_b - q_a)j/n$，适用于$0 \le j \le n$
3. 最多重复$50$次：
4. $\quad$对于$j = 1, \dots, n - 1$：设定$p_j = 2/h - hU''(q_j)$和$r_j = (q_{j+1} - 2q_j + q_{j-1})/h + hU'(q_j)$；如果$j > 1$，则从$p_j$中减去$1/(h^2 p_{j-1})$，并将$r_{j-1}/(h\,p_{j-1})$加到$r_j$上；如果$p_j = 0$，停止并报告失败
5. $\quad$设 $d_n = 0$；对于 $j = n - 1, \dots, 1$：设 $d_j = (r_j + d_{j+1}/h)/p_j$，并将 $d_j$添加至 $q_j$
6. $\quad$若 $\max_j \lvert d_j \rvert \le \varepsilon$，则返回 $q_0, \dots, q_n$
7. 报告失败
:::

$p_j$是海森矩阵的主元。如果最后一轮所有主元均为正，则海森矩阵为正定（@thm:positive-definite-tests），且该点接近函数$S_h$的局部极小值。函数`DiscretePath`返回负主元的个数及这些主元的数值。第4步就是此循环，涉及数组`p`和`r`。

```go file=examples/C8/variational/variational.go region=newton
neg := 0
for j := 1; j < n; j++ {
    p[j] = 2/h - h*d2U(q[j])
    r[j] = (q[j+1]-2*q[j]+q[j-1])/h + h*dU(q[j])
    if j > 1 {
        p[j] -= 1 / (h * h * p[j-1])
        r[j] += r[j-1] / (h * p[j-1])
    }
    if p[j] == 0 {
        return nil, 0, ErrPivot
    }
    if p[j] < 0 {
        neg++
    }
}
```

::: example ex:varp-discrete (从0到1的振子)
对于$U = \frac12 q^2$、$q_a = 0$和$q_b = 1$，相对于$\sin t/\sin T$的最大误差如下。

| $T$ | $n$ | 最大误差 | 负对角元 |
| --- | --- | --- | --- |
| $1$ | $10$ | $6.58 \cdot 10^{-5}$ | $0$ |
| $1$ | $200$ | $1.65 \cdot 10^{-7}$ | $0$ |
| $4$ | $10$ | $3.58 \cdot 10^{-2}$ | $1$ |
| $4$ | $200$ | $9.05 \cdot 10^{-5}$ | $1$ |

经过$20$倍的步数，误差大约减少$400$倍。对于$T = 4$，该方法求得的是运动轨迹，而该轨迹并非作用量的极小值。仅搜索$S_h$更小值的方法将无法找到它。@fig:varp-discrete展示了一个单摆的离散路径。
:::

::: figure fig:varp-discrete {fig=c8-varp-discrete width=0.7}
摆的$q'' = -\sin q$与$q(0) = 0$及$q(2) = 1$。点表示离散作用的静止点（对应$n = 10$），曲线为精确运动。虚线段是第2步的初始猜测。
:::

::: check chk:varp-hamilton
1. 质量为$m$的质点在直线上自由运动，从$0$运动到$d$，所用时间为$T$。求它运动的作用量，并证明它是最小的。
2. 振子可以静止于$x = 0$持续时间$T = 4$。画出一条端点相同但作用量更小的曲线，以及一条作用量更大的曲线。
3. 当常数$c$加到$U$上时，作用量如何变化？哪些曲线现在是驻点？
:::
