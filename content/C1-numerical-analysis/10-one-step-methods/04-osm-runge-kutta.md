---
title: 龙格-库塔方法
---

海恩法每步只需两个$f$值，不用求$f$的导数，就能达到2阶。龙格-库塔法在一步之内若干个点（称为阶段）上计算$f$，再把这些斜率组合起来，使该步与解的泰勒多项式一致到$h$的高次幂。

## 阶段与表式

::: definition def:osm-runge-kutta (龙格-库塔法)
设$s \ge 1$，$A = (a_{ij})$是一个$s \times s$矩阵，$b, c \in \mathbb{R}^{s}$。具有$s$个阶段和这些系数的**龙格-库塔方法**取步长为
$$ k_i = f\Big( t_n + c_i h, \; y_n + h \sum_{j = 1}^{s} a_{ij} k_j \Big) \quad (i = 1, \dots, s) , \qquad y_{n + 1} = y_n + h \sum_{i = 1}^{s} b_i k_i . $$ {#eq:osm-runge-kutta}
若对$j \ge i$有$a_{ij} = 0$，该方法就是[显式]{.idx}的，否则是[隐式]{.idx}的。点$Y_i = y_n + h \sum_j a_{ij} k_j$是[阶段值]{.idx}$i$，$k_i$是它对应的斜率。
:::

::: lean def:osm-runge-kutta
:::

在显式方法 $k_1 = f(t_n, y_n)$ 中，每个 $k_i$ 仅使用 $k_1, \dots, k_{i - 1}$，因此斜率是依次计算的。隐式方法需要求解一个关于 $k_1, \dots, k_s$ 的方程组；@sec:osm-implicit 处理最简单的情况。我们始终假设 $c_i = \sum_j a_{ij}$：各阶段的时间 $t_n + c_i h$ 与从 $y_n$ 到 $Y_i$ 的步长相匹配。

系数以**但克表**的形式写出：
$$ \begin{array}{c|ccc} c_1 & a_{11} & \cdots & a_{1s} \\ \vdots & \vdots & & \vdots \\ c_s & a_{s1} & \cdots & a_{ss} \\ \hline & b_1 & \cdots & b_s \end{array} \qquad\qquad \begin{array}{c|cccc} 0 & & & & \\ \frac{1}{2} & \frac{1}{2} & & & \\ \frac{1}{2} & 0 & \frac{1}{2} & & \\ 1 & 0 & 0 & 1 & \\ \hline & \frac{1}{6} & \frac{1}{3} & \frac{1}{3} & \frac{1}{6} \end{array} $$ {#eq:osm-tableau}
对显式方法，对角线上及其上方的零不写出。欧拉法的表为$s = 1$，$c_1 = 0$，$a_{11} = 0$，$b_1 = 1$。海恩法的表为$c = (0, 1)$，$a_{21} = 1$和$b = (\frac{1}{2}, \frac{1}{2})$。[中点法]{.idx}的表为$c = (0, \frac{1}{2})$，$a_{21} = \frac{1}{2}$和$b = (0, 1)$：它先走半步欧拉，再用半步处的斜率走一整步。

@eq:osm-tableau右边的表是**经典龙格-库塔法**，即RK4，由库塔提出[@kutta1901]：
$$ \begin{aligned} k_1 &= f(t_n, y_n), & k_2 &= f(t_n + \tfrac{1}{2} h, y_n + \tfrac{1}{2} h k_1), \\ k_3 &= f(t_n + \tfrac{1}{2} h, y_n + \tfrac{1}{2} h k_2), & k_4 &= f(t_n + h, y_n + h k_3), \end{aligned} \qquad y_{n + 1} = y_n + \frac{h}{6} (k_1 + 2 k_2 + 2 k_3 + k_4) . $$ {#eq:osm-rk4}

```go file=examples/C1/ode/ode.go region=rk4
k1 := f(t, y)
k2 := f(t+h/2, axpy(y, h/2, k1))
k3 := f(t+h/2, axpy(y, h/2, k2))
k4 := f(t+h, axpy(y, h, k3))
z := make([]float64, len(y))
for i := range y {
    z[i] = y[i] + h/6*(k1[i]+2*k2[i]+2*k3[i]+k4[i])
}
return z
```

当$f$不依赖$y$时，这一步为$y_n + \frac{h}{6} (g(t_n) + 4 g(t_n + \frac{1}{2} h) + g(t_n + h))$，即$\int g$的辛普森公式。例：@fig:osm-stages给出对$y' = t - y^{2}$（$y(0) = 1$）取$h = 1$的一步。斜率分别为$k_1 = -1$；$k_2 = f(\frac{1}{2}, 0.5) = 0.25$；$k_3 = f(\frac{1}{2}, 1.125) = -0.765625$；$k_4 = f(1, 0.234375) = 0.9450684$。它们的加权平均为$-0.1810303$，所以$y_1 = 0.8189697$，而精确解为$y(1) = 0.8333834$。即使步长这么大，误差也只有$0.014$。

::: figure fig:osm-stages {fig=c1-osm-stages width=0.8}
在方向场上，用$h = 1$对$y' = t - y^{2}$从$y(0) = 1$出发走一步经典龙格-库塔法。四个阶段点及其斜率$k_1, \dots, k_4$（短线段），以及从$y_0 = 1$沿加权平均$(k_1 + 2 k_2 + 2 k_3 + k_4)/6$到$y_1 = 0.819$的一步。解（警示色）到达$0.833$。
:::

任何显式表的程序都逐行计算阶段值。

```go file=examples/C1/ode/ode.go region=explicit-rk
s := len(T.B)
k := make([][]float64, s)
for i := 0; i < s; i++ {
    yi := append([]float64(nil), y...) // the stage value Y_i
    for j := 0; j < i; j++ {
        for m := range yi {
            yi[m] += h * T.A[i][j] * k[j][m]
        }
    }
    k[i] = f(t+T.C[i]*h, yi) // the slope k_i = f(t + c_i h, Y_i)
}
z := append([]float64(nil), y...)
for i := 0; i < s; i++ {
    for m := range z {
        z[m] += h * T.B[i] * k[i][m]
    }
}
return z
```

若$f$以常数$L$满足利普希茨条件，则由对$i$的归纳法，显式方法的各个斜率都是$y_n$的利普希茨函数。因此增量函数$\Phi = \sum_i b_i k_i$是利普希茨函数，其常数在$h \to 0$时趋于$L \sum_i \lvert b_i \rvert$，于是@thm:osm-convergence适用。

## 阶条件

::: theorem thm:osm-order-conditions (阶条件) {lean="none: the proof compares Taylor expansions in h of the method and of the solution up to order 4, and it is long"}
设显式龙格-库塔法对所有$i$满足$c_i = \sum_j a_{ij}$。它对所有$f$具有至少1、2或3阶，当且仅当在函数有足够多的连续导数时，前1、2或4行中的条件成立：
$$ \begin{aligned} &\textstyle \sum_i b_i = 1 , \\ &\textstyle \sum_i b_i c_i = \frac{1}{2} , \\ &\textstyle \sum_i b_i c_i^{2} = \frac{1}{3} , \qquad \sum_{i, j} b_i a_{ij} c_j = \frac{1}{6} , \\ &\textstyle \sum_i b_i c_i^{3} = \frac{1}{4} , \quad \sum_{i, j} b_i c_i a_{ij} c_j = \frac{1}{8} , \quad \sum_{i, j} b_i a_{ij} c_j^{2} = \frac{1}{12} , \quad \sum_{i, j, k} b_i a_{ij} a_{jk} c_k = \frac{1}{24} . \end{aligned} $$ {#eq:osm-order-conditions}
它至少有4阶当且仅当八个条件都成立。
:::

::: proof
我们证明到3阶为止；4阶情形是同样的计算再多一步[@hairer1993，第II.2节]。给@sec:osm-ivp增加一个额外的分量$t$，并取$c_i = \sum_j a_{ij}$，则该方法对自治系统和原系统给出相同的值。所以设$y' = f(y)$。在$y = y(t_n)$处记$f$、$f' = \partial f / \partial y$和$f''$（一个双线性映射），并从$y_n = y(t_n)$开始这一步。

*解。* 由$y' = f(y)$得到$y'' = f' f$和$y''' = f''(f, f) + f' f' f$，所以
$$ y(t_n + h) = y + h f + \tfrac{1}{2} h^{2} f' f + \tfrac{1}{6} h^{3} \big( f''(f, f) + f' f' f \big) + O(h^{4}) . $$
*方法。* 每个斜率为$k_j = f + O(h)$，所以$Y_i - y = h c_i f + O(h^{2})$，进而$k_j = f + h c_j f' f + O(h^{2})$。代入$Y_i - y = h \sum_j a_{ij} k_j$：
$$ Y_i - y = h c_i f + h^{2} \Big( \sum_j a_{ij} c_j \Big) f' f + O(h^{3}) . $$
对$f$在$y$处应用泰勒定理，得到$k_i = f + f'(Y_i - y) + \frac{1}{2} f''(Y_i - y, Y_i - y) + O(h^{3})$，即
$$ k_i = f + h c_i f' f + h^{2} \Big( \sum_j a_{ij} c_j \Big) f' f' f + \tfrac{1}{2} h^{2} c_i^{2} f''(f, f) + O(h^{3}) . $$
所以 $y_{n + 1} = y + h \sum_i b_i k_i$ 等于
$$ y + h \Big( \sum_i b_i \Big) f + h^{2} \Big( \sum_i b_i c_i \Big) f' f + h^{3} \Big( \sum_{i, j} b_i a_{ij} c_j \Big) f' f' f + \tfrac{1}{2} h^{3} \Big( \sum_i b_i c_i^{2} \Big) f''(f, f) + O(h^{4}) . $$
若第一行的条件成立，各项与$y(t_n + h)$一致到$h^{p}$阶，并且$\tau_{n + 1} = O(h^{p + 1})$。

*必要性。* 对于$y' = k t^{k - 1}$，从$y(t_n)$出发，取$t_n = 0$，加到$h \sum_i b_i k (c_i h)^{k - 1}$，而精确解加上$h^{k}$。所以$\tau_{n + 1} = h^{k} (1 - k \sum_i b_i c_i^{k - 1})$，而阶条件$p \ge k$要求$\sum_i b_i c_i^{k - 1} = 1/k$。对于$y' = y$，斜率向量$k_1, \dots, k_s$是$(I - hA)^{-1} \mathbf{1} \, y_n$，其中$\mathbf{1}$是全1向量，所以
$$ y_{n + 1} = \big( 1 + h b^{\mathsf T} \mathbf{1} + h^{2} b^{\mathsf T} A \mathbf{1} + h^{3} b^{\mathsf T} A^{2} \mathbf{1} + \dots \big) y_n , $$
而精确解给出$e^{h} y_n$。再由$A \mathbf{1} = c$，阶3要求$b^{\mathsf T} A c = \sum_{i, j} b_i a_{ij} c_j = \frac{1}{6}$。
:::

四阶条件来自$y''''$中的四个新项：$f'''(f, f, f)$、$f''(f' f, f)$、$f' f''(f, f)$和$f' f' f' f$。每个这样的项都是一个基本微分项，并对应一棵有根树。Butcher找到了普遍的规则：该方法具有$p$阶，当且仅当对每棵至多有$p$个顶点的有根树，都有一个条件成立[@butcher1963]。阶1到8的条件数目分别为$1, 2, 4, 8, 17, 37, 85, 200$。@exr:osm-rooted-trees推演了这一规则。

例：三阶Heun法具有$c = (0, \frac{1}{3}, \frac{2}{3})$、$a_{21} = \frac{1}{3}$、$a_{32} = \frac{2}{3}$和$b = (\frac{1}{4}, 0, \frac{3}{4})$。这些条件成立：$\frac{1}{4} + \frac{3}{4} = 1$、$\frac{3}{4} \cdot \frac{2}{3} = \frac{1}{2}$、$\frac{3}{4} \cdot \frac{4}{9} = \frac{1}{3}$和$b_3 a_{32} c_2 = \frac{3}{4} \cdot \frac{2}{3} \cdot \frac{1}{3} = \frac{1}{6}$。

::: theorem thm:osm-rk4-order (经典方法的阶为4) {lean="none: the proof compares Taylor expansions in h of the method and of the solution up to order 4, and it is long"}
经典龙格-库塔方法@eq:osm-rk4的阶为4。
:::

::: proof
这里 $c = (0, \frac{1}{2}, \frac{1}{2}, 1)$ 和 $b = (\frac{1}{6}, \frac{1}{3}, \frac{1}{3}, \frac{1}{6})$。向量 $A c$ 的分量是 $(A c)_i = \sum_j a_{ij} c_j$，即 $(0, 0, \frac{1}{4}, \frac{1}{2})$。同样地，$A c^{2} = (0, 0, \frac{1}{8}, \frac{1}{4})$ 和 $A A c = (0, 0, 0, \frac{1}{4})$。现在验证 @eq:osm-order-conditions：
$$ \begin{gathered} \textstyle \sum b_i = 1, \quad \sum b_i c_i = \frac{1}{6} + \frac{1}{6} + \frac{1}{6} = \frac{1}{2}, \quad \sum b_i c_i^{2} = \frac{1}{12} + \frac{1}{12} + \frac{1}{6} = \frac{1}{3}, \\ \textstyle b^{\mathsf T} A c = \frac{1}{12} + \frac{1}{12} = \frac{1}{6}, \quad \sum b_i c_i^{3} = \frac{1}{24} + \frac{1}{24} + \frac{1}{6} = \frac{1}{4}, \quad \sum b_i c_i (A c)_i = \frac{1}{24} + \frac{1}{12} = \frac{1}{8}, \\ \textstyle b^{\mathsf T} A c^{2} = \frac{1}{24} + \frac{1}{24} = \frac{1}{12}, \quad b^{\mathsf T} A A c = \frac{1}{24} . \end{gathered} $$
八个条件都成立，因此由@thm:osm-order-conditions可知，阶至少为4。对于$y' = y$，一步乘以$1 + h + \frac{1}{2} h^{2} + \frac{1}{6} h^{3} + \frac{1}{24} h^{4}$，它与$e^{h}$在$h^{5}$项上不同，所以阶正好是4。
:::

## 需要多少个阶段

::: proposition prop:osm-butcher-barrier (Butcher障碍) {lean="none: the proof needs Butcher's theory of rooted trees for the order conditions, which Mathlib does not have"}
具有$s$个阶段的显式龙格-库塔方法的阶至多为$s$。当$p \ge 5$时，阶为$p$的显式方法至少需要$p + 1$个阶段[@butcher1964]。
:::

第一个命题的证明是@exr:osm-stage-barrier：对于$y' = y$，一步把$y_n$乘以一个关于$h$的次数至多为$s$的多项式。阶4以下，阶数可以等于阶段数，所以RK4很划算。阶5需要6个阶段，阶7和阶8分别需要9个和11个阶段[@butcher2016]。

要检验一个程序的阶，对一列步长$h, h/2, h/4, \dots$，计算在固定时刻的误差$e(h)$。若$e(h) \approx C h^{p}$，则$\log_2 (e(h) / e(h/2)) \approx p$。@fig:osm-order-check对六种方法在$y' = y \cos t$上做了这个检验。

::: figure fig:osm-order-check {fig=c1-osm-order-check width=0.8}
$t = 2$处的误差，针对$y' = y \cos t$、初值$y(0) = 1$，以步数$n = 10, 20, \dots, 320$为横轴，在对数坐标上表示。这些方法是欧拉法和隐式欧拉法（阶1）、Heun法和梯形法（阶2）、三阶Heun法和经典龙格-库塔法。由最后两步测得的阶分别为$1.00$、$1.00$、$2.00$、$2.00$、$2.96$和$4.00$。
:::

::: pitfall pit:osm-order-smooth
阶是对光滑$f$和小$h$成立的结论。如果$f$或其前几阶导数在区间内跳跃，例如模型发生切换时，测得的阶会下降，常常降到1或2。这时程序应停下，并在跳跃处重新启动。
:::

::: check chk:osm-runge-kutta
1. 写出中点法的Butcher表，并检验阶2的条件。
2. 具有$c = (0, 1)$、$a_{21} = 1$、$b = (1, 0)$的表阶为2吗？
3. 误差$4.1 \cdot 10^{-6}$和$2.6 \cdot 10^{-7}$是对步长$h$和$h/2$测得的。它们表明阶是多少？
:::
