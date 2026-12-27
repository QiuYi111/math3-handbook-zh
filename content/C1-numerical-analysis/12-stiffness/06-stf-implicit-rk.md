---
title: 隐式龙格-库塔方法
---

第二个障碍对线性多步法成立。具有满矩阵 $A$ 的龙格-库塔方法可以不受它的限制：它们可以任意阶 A-稳定。构造它们最简单的方法是配点法，它把节点的选择转化为一种方法。

## 配点法

::: definition def:stf-collocation (配点法)
设 $c_1, \dots, c_s$ 是 $[0, 1]$ 中互不相同的数。以这些节点构造的**配点法**取一个次数至多为 $s$ 的多项式 $u$，使得
$$ u(t_0) = y_0 , \qquad u'(t_0 + c_i h) = f\big( t_0 + c_i h, \, u(t_0 + c_i h) \big) \quad (i = 1, \dots, s) , $$ {#eq:stf-collocation}
并令 $y_1 = u(t_0 + h)$。
:::

::: lean def:stf-collocation
:::

这个多项式在步长的 $s$ 个节点处满足微分方程。配点法是一种龙格-库塔方法。设 $\ell_1, \dots, \ell_s$ 为这些节点的拉格朗日基函数，次数为 $s - 1$。由于 $u'$ 的次数至多为 $s - 1$，它等于自己的插值多项式：$u'(t_0 + \tau h) = \sum_j k_j \ell_j(\tau)$，其中 $k_j = u'(t_0 + c_j h)$。分别从 0 积分到 $c_i$，以及从 0 积分到 1：
$$ u(t_0 + c_i h) = y_0 + h \sum_{j = 1}^{s} a_{ij} k_j , \qquad y_1 = y_0 + h \sum_{j = 1}^{s} b_j k_j , \qquad a_{ij} = \int_0^{c_i} \ell_j(\tau) \, d\tau , \quad b_j = \int_0^{1} \ell_j(\tau) \, d\tau . $$ {#eq:stf-collocation-tableau}
那么，条件 @eq:stf-collocation 就是该表的 @eq:osm-runge-kutta 的阶段方程。$b_j$ 是节点 $c_j$ 在 $[0, 1]$ 上的插值求积公式的权重。取 $s = 1$ 和 $c_1 = 1$ 得到隐式欧拉法。取 $c_1 = \frac{1}{2}$ 得到隐式中点法则 $y_1 = y_0 + h f(t_0 + \frac{1}{2} h, \frac{1}{2} (y_0 + y_1))$。取 $s = 2$ 以及节点 0 和 1，得到梯形法。

在测试方程上，配点法的稳定性函数有闭式表达。设
$$ M(\tau) = \prod_{i = 1}^{s} (\tau - c_i) , \qquad D(z) = \sum_{j = 0}^{s} M^{(j)}(0) \, z^{s - j} , \qquad N(z) = \sum_{j = 0}^{s} M^{(j)}(1) \, z^{s - j} . $$ {#eq:stf-mnd}

::: theorem thm:stf-collocation-order (配点法的稳定性函数与阶数) {lean="none: the proof needs the stability function of a collocation method as a quotient of two polynomials, and it is long"}
以 $c_1, \dots, c_s$ 为节点的配点法的稳定性函数为 $R = N/D$，且
$$ R(z) - e^{z} = -\frac{z^{s + 1}}{D(z)} \int_0^{1} e^{z (1 - \tau)} M(\tau) \, d\tau . $$ {#eq:stf-collocation-error}
若$\int_0^{1} M(\tau) \tau^{m} \, d\tau = 0$对$m = 0, \dots, r - 1$成立，则$R(z) = e^{z} + O(z^{s + r + 1})$，因此该方法在测试方程上的阶为$s + r$。
:::

::: proof
设$y_0 = 1$和$v(\tau) = u(t_0 + \tau h)$，是关于$\tau$的次数不超过$s$的多项式。在$y' = \lambda y$上，条件@eq:stf-collocation表示为$v'(c_i) = z v(c_i)$。因此$v' - z v$的次数不超过$s$，且在$s$个节点处为零，故$v' - z v = \kappa M$为常数$\kappa$。对于$z \ne 0$，该方程的多项式解为
$$ v = -\kappa \sum_{j = 0}^{s} \frac{M^{(j)}}{z^{j + 1}} , $$
我们代入 $\frac{d}{d\tau} - z$ 来验证：和式逐项相消，剩下 $\kappa M$，因为 $M^{(s + 1)} = 0$。然后由 $v(0) = -\kappa D(z)/z^{s + 1} = 1$ 得到 $\kappa = -z^{s + 1}/D(z)$，以及 $R(z) = v(1) = -\kappa N(z)/z^{s + 1} = N(z)/D(z)$。对于误差，$d(\tau) = v(\tau) - e^{z \tau}$ 满足 $d' - z d = \kappa M$，其中 $d(0) = 0$，所以 $d(1) = \kappa \int_0^{1} e^{z (1 - \tau)} M(\tau) \, d\tau$，即 @eq:stf-collocation-error。展开 $e^{z (1 - \tau)} = \sum_m z^{m} (1 - \tau)^{m}/m!$。由假设，含 $m < r$ 的项都为零，所以积分等于 $O(z^{r})$。由于 $D(0) = M^{(s)}(0) = s! \ne 0$，前面的因子为 $O(z^{s + 1})$。
:::

测试方程上的阶数就是该方法在每个光滑问题上的阶数：如果配点法的节点给出阶数为 $s + r$ 的求积公式，那么该方法的阶数为 $s + r$ [@hairer1993，第 II.7 节]。非线性问题的证明需要更多工具，这里直接引用原文献的结论。最好的节点使 $M$ 与所有次数小于 $s$ 的多项式正交。

## 高斯方法

有 $s$ 级的**高斯方法**是节点取 $s$ 次勒让德多项式的零点并移到 $[0, 1]$ 上的配点法。于是 $M$ 与次数小于 $s$ 的多项式正交，由 @thm:stf-collocation-order 可知，该方法的阶数为 $2 s$，这是 $s$ 级方法能达到的最高阶数。$b_j$ 是高斯求积 @def:qdr-gauss 在 $[0, 1]$ 上的权重，由 @prop:qdr-gauss-weights-positive 可知它们是正的。一级高斯方法就是隐式中点法则。两级时，$c_{1, 2} = \frac{1}{2} \mp \frac{\sqrt{3}}{6}$，其表格式和稳定性函数为
$$ \begin{array}{c|cc} \frac{1}{2} - \frac{\sqrt{3}}{6} & \frac{1}{4} & \frac{1}{4} - \frac{\sqrt{3}}{6} \\ \frac{1}{2} + \frac{\sqrt{3}}{6} & \frac{1}{4} + \frac{\sqrt{3}}{6} & \frac{1}{4} \\ \hline & \frac{1}{2} & \frac{1}{2} \end{array} \qquad\qquad R(z) = \frac{1 + \frac{1}{2} z + \frac{1}{12} z^{2}}{1 - \frac{1}{2} z + \frac{1}{12} z^{2}} . $$ {#eq:stf-gauss2}
J. C. Butcher 在 1964 年研究了这些方法 [@butcher1964a]。

::: theorem thm:stf-gauss-a-stable (高斯方法是 A-稳定的) {lean="none: the proof needs the stability function of the Gauss methods and the zeros of the Legendre polynomials, and it is long"}
对每一个$s \ge 1$，具有$s$个阶段的高斯方法是A-稳定的。其稳定性函数为$R(z) = D(-z)/D(z)$，且对所有实数$y$有$\lvert R(i y) \rvert = 1$。
:::

::: proof
设 $\operatorname{Re} z \le 0$ 且 $D(z) \ne 0$，并设 $v$ 为 @thm:stf-collocation-order 的证明中的配点多项式。则
$$ \lvert v(1) \rvert^{2} - \lvert v(0) \rvert^{2} = \int_0^{1} 2 \operatorname{Re} \big( \overline{v(\tau)} \, v'(\tau) \big) \, d\tau . $$
被积函数是关于$\tau$的实系数多项式，次数不超过$2 s - 1$。使用$s$个节点的高斯求积法对这类多项式是精确的（@thm:qdr-gauss-exact），因此该积分等于
$$ \sum_{j = 1}^{s} b_j \, 2 \operatorname{Re} \big( \overline{v(c_j)} \, v'(c_j) \big) = 2 \operatorname{Re} z \sum_{j = 1}^{s} b_j \lvert v(c_j) \rvert^{2} \le 0 , $$
因为 $v'(c_j) = z v(c_j)$ 且 $b_j > 0$。所以 $\lvert R(z) \rvert = \lvert v(1) \rvert \le 1$。这在 $\mathbb{C}^{-}$ 上成立，除了 $D$ 的有限多个零点。如果 $R$ 在 $\mathbb{C}^{-}$ 中有极点，那么 $\lvert R \rvert$ 会在 $\mathbb{C}^{-}$ 的邻近点无界，所以 $R$ 在那里没有极点；再由连续性，在整个 $\mathbb{C}^{-}$ 上 $\lvert R \rvert \le 1$。

高斯节点是对称的，$c_{s + 1 - i} = 1 - c_i$，因此 $M(1 - \tau) = (-1)^{s} M(\tau)$。对 $j$ 次求导并代入 $\tau = 0$ 得到 $M^{(j)}(1) = (-1)^{s - j} M^{(j)}(0)$。然后得到 $N(z) = \sum_j M^{(j)}(0) (-z)^{s - j} = D(-z)$。由于 $D$ 有实系数，$D(-i y)$ 是 $D(i y)$ 的复共轭，因此 $\lvert R(i y) \rvert = 1$。
:::

这个证明是一个能量论证：在 $\operatorname{Re} \lambda \le 0$ 的测试方程上，精确解的 $\lvert y \rvert^{2}$ 不会增长，而高斯求积保持了这一性质。代价是当 $s$ 为偶数时 $R(\infty) = 1$，当 $s$ 为奇数时 $-1$，所以高斯方法不是 L-稳定的，@fig:stf-l-stability 表明它们对快分量的阻尼很差。

## Radau IIA 方法

有 $s$ 级的 **Radau IIA 方法**是配点法，其节点是下式的零点：
$$ M(\tau) = \frac{s!}{(2 s - 1)!} \, \frac{d^{s - 1}}{d\tau^{s - 1}} \Big( \tau^{s - 1} (\tau - 1)^{s} \Big) . $$ {#eq:stf-radau-nodes}
分部积分$s - 1$次可得$M$与次数不超过$s - 2$的多项式正交。边界项为零，因为$\tau^{s - 1} (\tau - 1)^{s}$在0处有$s - 1$阶零点，在1处有$s$阶零点。由罗尔定理可知，这些零点都是实数，位于$(0, 1]$内，且最后一个零点为$c_s = 1$。因此由@thm:stf-collocation-order可知，该方法的阶数为$2 s - 1$。只有一个阶段时，它是隐式欧拉法。有两个阶段时，$c = (\frac{1}{3}, 1)$，且
$$ \begin{array}{c|cc} \frac{1}{3} & \frac{5}{12} & -\frac{1}{12} \\ 1 & \frac{3}{4} & \frac{1}{4} \\ \hline & \frac{3}{4} & \frac{1}{4} \end{array} \qquad\qquad R(z) = \frac{1 + \frac{1}{3} z}{1 - \frac{2}{3} z + \frac{1}{6} z^{2}} . $$ {#eq:stf-radau2}
三阶段法具有五阶精度。它是Go程序所使用的方法，也是Hairer和Wanner[@hairer1996，第IV.8节]的代码Radau5所使用的方法。

::: proposition prop:stf-radau-l-stable (Radau IIA方法) {lean="none: the proof needs the nodes of the Radau IIA methods for every s, from the zeros of a Jacobi polynomial, and it is long"}
对每一个$s$，Radau IIA方法对所有$j$都有$a_{sj} = b_j$，所以$y_1$等于最后一个阶段的值，且$R(\infty) = 0$。$s = 1$和$s = 2$的方法是A-稳定的，因此也是L-稳定的。
:::

::: proof
由于$c_s = 1$，由@eq:stf-collocation-tableau可得$a_{sj} = \int_0^{1} \ell_j = b_j$，且有$y_1 = u(t_0 + c_s h)$。$z^{s}$在$N$中的系数是$M(1) = 0$，因此$N$的次数至多为$s - 1$；而$z^{s}$在$D$中的系数是$M(0) = \prod_i (-c_i) \ne 0$，因为所有节点都是正数。因此当$z \to \infty$时，$R(z) \to 0$。对于$s = 1$，$R(z) = 1/(1 - z)$和@prop:stf-trapezoid-a-stable成立。对于$s = 2$，@eq:stf-radau2的极点为$2 \pm i \sqrt{2}$，位于右半平面，且
$$ \lvert D(i y) \rvert^{2} - \lvert N(i y) \rvert^{2} = \Big( 1 + \frac{y^{2}}{9} + \frac{y^{4}}{36} \Big) - \Big( 1 + \frac{y^{2}}{9} \Big) = \frac{y^{4}}{36} \ge 0 , $$
其中$D$和$N$分别是@eq:stf-radau2的分母和分子。因此$\lvert R(i y) \rvert \le 1$，而由@prop:stf-maximum-principle可得A-稳定性。
:::

兰兰方法对每一个$s$都是A稳定的，通过更长的论证，使用相同的测试[@hairer1996，第四章第五节]。@fig:stf-implicit-regions展示了四种隐式方法的区域。对于梯形方法和高斯方法，其区域恰好是闭合的左半平面。对于隐式欧拉法和兰兰方法，其区域更大：不稳定区域是右半平面的一个有界部分，在该区域内精确解会增长。

::: figure fig:stf-implicit-regions {fig=c1-stf-implicit-regions width=0.95}
四种隐式方法的区域（阴影部分），窗口为$[-3, 7] \times [-5, 5]$。隐式欧拉法的不稳定集是$\lvert z - 1 \rvert < 1$。梯形法和两阶段高斯法的区域都是$\operatorname{Re} z \le 0$。两阶段Radau IIA法的不稳定集在实轴上到达6，并向上延伸到$3.9$，环绕极点$2 \pm i \sqrt{2}$。
:::

## 一步的代价

对于含$n$个方程的系统，$s$个阶段就是$s n$个未知量，它们由非线性方程耦合在一起。记$Z_i = Y_i - y_0$为阶段值$Y_i = y_0 + h \sum_j a_{ij} k_j$。于是
$$ Z_i = h \sum_{j = 1}^{s} a_{ij} f(t_0 + c_j h, y_0 + Z_j) \qquad (i = 1, \dots, s) . $$ {#eq:stf-stage-system}
不动点迭代法在刚性问题上失效，原因在于@sec:osm-implicit：它仅在$h$乘以利普希茨常数较小时收敛，而这正是我们希望避免的步长限制。牛顿法用于@eq:stf-stage-system时需要整个系统的雅可比矩阵，这是一个由$s$个阶段的$\partial f/\partial y$雅可比矩阵构成的$s n$维矩阵。简化牛顿法将所有雅可比矩阵替换为一个矩阵$J \approx \partial f/\partial y (t_0, y_0)$。迭代矩阵则为$I - h A \otimes J$，其块结构为$\delta_{ij} I - h a_{ij} J$。该矩阵在整个步长过程中保持不变，因此只需进行一次约$\frac{2}{3} (s n)^{3}$代价的LU分解即可服务于所有迭代步骤，且$J$甚至可以跨多个步长保留。程序构建该矩阵，并迭代直到修正量达到舍入误差水平。

```go file=examples/C1/stiff/stiff.go region=radau-iia
J := jac(t, y)
M := make([][]float64, s*n) // I - h (A kron J)
for i := 0; i < s; i++ {
    for p := 0; p < n; p++ {
        M[i*n+p] = make([]float64, s*n)
        for j := 0; j < s; j++ {
            for q := 0; q < n; q++ {
                M[i*n+p][j*n+q] = -h * m.A[i][j] * J[p][q]
            }
        }
        M[i*n+p][i*n+p]++
    }
}
Z := make([]float64, s*n) // the stage increments Z_i = Y_i - y, from 0
evals := 0
for it := 0; it < 10; it++ {
    F := make([][]float64, s)
    for j := 0; j < s; j++ {
        Y := make([]float64, n)
        for p := range Y {
            Y[p] = y[p] + Z[j*n+p]
        }
        F[j] = f(t+m.C[j]*h, Y)
    }
    evals += s
    G := make([]float64, s*n) // minus the residual of Z = h (A kron I) F
    for i := 0; i < s; i++ {
        for p := 0; p < n; p++ {
            g := Z[i*n+p]
            for j := 0; j < s; j++ {
                g -= h * m.A[i][j] * F[j][p]
            }
            G[i*n+p] = -g
        }
    }
    d := solve(M, G)
    small := true
    for i := range Z {
        Z[i] += d[i]
        if math.Abs(d[i]) > 1e-12*(1+ode.Norm(y)) {
            small = false
        }
    }
    if small {
        z := make([]float64, n)
        for p := range z {
            z[p] = y[p] + Z[(s-1)*n+p] // the method is stiffly accurate: y_1 = Y_s
        }
        return z, evals, true
    }
}
```

生产代码更进一步。拉达乌IIA方法具有三个阶段时，其矩阵$A$有一个实特征值和一对复特征值。通过基变换，将$I - h A \otimes J$分解为一个实系统和一个复系统，尺寸分别为$n$，其计算成本约为完整尺寸为$3 n$的系统的一第五 [@hairer1996, 第IV.8节]。我们的函数`Radau`控制步长的逐步加倍：它将一步与两步半步进行比较，并通过$2^{5} - 1$上的差值来估计误差。这种方法简单且安全，但每接受一步需花费三步。在罗伯逊问题中，当相对容差为$10^{-6}$时，它需要@fig:stf-robertson的23步。

::: check chk:stf-implicit-rk
1. 求$s = 1$且节点为$c_1 = \theta$的配置法表。
2. 查证@eq:stf-mnd可知$c = (\frac{1}{3}, 1)$给出了$R$的@eq:stf-radau2。
3. 在求解罗伯逊问题时，三阶段的Radau IIA方法每一步有三个未知数，牛顿矩阵的大小为3×3。
:::
