---
title: 阿当斯方法
---

设$y$求解初值问题@eq:osm-ivp在$\mathbb{R}^{d}$中，步长为$h$，取点$t_n = t_0 + nh$，并得到$y(t_n)$的近似值$y_n$。我们记作$f_n = f(t_n, y_n)$。单步法在使用完这些信息后会遗忘$f_{n - 1}, f_{n - 2}, \dots$。阿德姆斯法保留这些信息。它们从微分方程的积分形式出发。
$$ y(t_{n + k}) = y(t_{n + k - 1}) + \int_{t_{n + k - 1}}^{t_{n + k}} f(t, y(t)) \, dt , $$ {#eq:lmm-integral}
用已知值$f$中的函数值将被积函数替换为一个多项式。

## 阿达姆斯-巴什福特方法

假设$y_n, \dots, y_{n + k - 1}$已知，因此$f_n, \dots, f_{n + k - 1}$成立。设$p$为次数不超过$k - 1$的多项式，且在$j = 0, \dots, k - 1$（@eq:itp-problem）处满足$p(t_{n + j}) = f_{n + j}$。将$p$代入@eq:lmm-integral作为被积函数。在变量$s = (t - t_n)/h$下，节点为$0, 1, \dots, k - 1$，以这些节点的拉格朗日基函数$\ell_0, \dots, \ell_{k - 1}$（@eq:itp-lagrange）构造插值函数为$p(t_n + sh) = \sum_j f_{n + j} \ell_j(s)$。所以
$$ y_{n + k} = y_{n + k - 1} + h \sum_{j = 0}^{k - 1} \beta_j f_{n + j} , \qquad \beta_j = \int_{k - 1}^{k} \ell_j(s) \, ds . $$ {#eq:lmm-ab}
这是 **Adams-Bashforth 方法**，共 $k$ 步。它是显式的：$y_{n + k}$ 由已知值给出。@fig:lmm-adams-interpolant 展示了 $k = 3$ 的思路。利用三个过去时刻的 $f$ 值构造插值函数，并将其延伸至下一步，该函数下的面积即为增量。

::: figure fig:lmm-adams-interpolant {fig=c1-lmm-adams-interpolant width=0.75}
兰兰与本所用的 Adams-Bashforth 方法，取$k = 3$、$h = 1$。二次插值$p$（强调色）在$t_n$、$t_{n + 1}$和$t_{n + 2}$处插值$g(t) = f(t, y(t))$（灰色）。$p$ 在 $[t_{n + 2}, t_{n + 3}]$ 上的阴影面积是$h (5 f_n - 16 f_{n + 1} + 23 f_{n + 2})/12$，即增量$y_{n + 3} - y_{n + 2}$。
:::

取$k = 3$时，基函数为$\ell_0(s) = \frac{1}{2} (s - 1)(s - 2)$、$\ell_1(s) = -s (s - 2)$和$\ell_2(s) = \frac{1}{2} s (s - 1)$。令$u = s - 2$，则
$$ \beta_0 = \int_0^1 \tfrac{1}{2} u (u + 1) \, du = \tfrac{5}{12} , \quad \beta_1 = -\int_0^1 u (u + 2) \, du = -\tfrac{16}{12} , \quad \beta_2 = \int_0^1 \tfrac{1}{2} (u + 1)(u + 2) \, du = \tfrac{23}{12} . $$
对$k = 1, 2, 4$的相同计算得到下表的前几行。对$k = 1$而言，插值函数是常数$f_n$，该方法称为欧拉法。权重之和为1，因为常数$f = 1$被精确插值，且其在步长上的积分等于$h$。

| 方法 | 公式 |
| --- | --- |
| AB1 | $y_{n + 1} = y_n + h f_n$ |
| AB2 | $y_{n + 2} = y_{n + 1} + \frac{h}{2} (3 f_{n + 1} - f_n)$ |
| AB3 | $y_{n + 3} = y_{n + 2} + \frac{h}{12} (23 f_{n + 2} - 16 f_{n + 1} + 5 f_n)$ |
| AB4 | $y_{n + 4} = y_{n + 3} + \frac{h}{24} (55 f_{n + 3} - 59 f_{n + 2} + 37 f_{n + 1} - 9 f_n)$ |
| AM1 | $y_{n + 1} = y_n + h f_{n + 1}$ |
| AM2 | $y_{n + 1} = y_n + \frac{h}{2} (f_{n + 1} + f_n)$ |
| AM3 | $y_{n + 2} = y_{n + 1} + \frac{h}{12} (5 f_{n + 2} + 8 f_{n + 1} - f_n)$ |
| AM4 | $y_{n + 3} = y_{n + 2} + \frac{h}{24} (9 f_{n + 3} + 19 f_{n + 2} - 5 f_{n + 1} + f_n)$ |

该程序用精确分数计算权重。它构建`math/big`中的拉格朗日基函数，再对其积分，得到任意$k$对应的表格。我们按阶数命名这些方法，如表所示：ABp 有$p$步。

```go file=examples/C1/multistep/multistep.go region=adams-bashforth
nodes := make([]int, p) // f is interpolated at t_n, ..., t_{n+p-1}
for j := range nodes {
    nodes[j] = j
}
return adams("AB"+itoa(p), p, nodes) // and the interpolant is integrated over [t_{n+p-1}, t_{n+p}]
```

## Adams-Moulton 方法

Adams-Bashforth 方法的插值用在其节点之外，这是插值最不精确的地方（@thm:itp-error）。具有$k$步的 **Adams-Moulton 方法**把新点也作为节点加入。其插值$p$的次数至多为$k$，节点为$t_n, \dots, t_{n + k}$，且
$$ y_{n + k} = y_{n + k - 1} + h \sum_{j = 0}^{k} \beta_j f_{n + j} , \qquad \beta_j = \int_{k - 1}^{k} \ell_j(s) \, ds , $$ {#eq:lmm-am}
现在用$k + 1$个节点$0, \dots, k$的基函数。$f_{n + k} = f(t_{n + k}, y_{n + k})$ 依赖于未知的$y_{n + k}$，所以方法是隐式的。当$k = 1$时，它是梯形法；隐式欧拉法则是只有一个节点$t_{n + 1}$的情形。下表列出了 AMp：阶数为$p$、步数为$p - 1$的方法（$p = 1$时为一步）。

```go file=examples/C1/multistep/multistep.go region=adams-moulton
k := max(p-1, 1)
nodes := make([]int, p) // f is interpolated at the p points t_{n+k-p+1}, ..., t_{n+k}, the new one included
for j := range nodes {
    nodes[j] = k - p + 1 + j
}
return adams("AM"+itoa(p), k, nodes)
```

$y_{n + k}$的方程形式为$z = g + h \beta_k f(t_{n + k}, z)$，其中$g$已知。如同@prop:osm-implicit-solvable中那样，当$h \lvert \beta_k \rvert L < 1$时，该方程恰好有一个解，不动点迭代收敛到它。牛顿法对更大的$h$也适用。

## 局部误差

一步的误差来自插值的误差。假设$y_n, \dots, y_{n + k - 1}$的值是精确的，$y_{n + j} = y(t_{n + j})$。那么$f$的值就是$y'$的值，新值的误差是$y'$的插值误差的积分。

::: proposition prop:lmm-adams-coefficients (Adams 方法的误差) {lean="none: the proof needs the error of polynomial interpolation, which this library has not stated yet"}
设$y$为标量解，且$y_n, \dots, y_{n + k - 1}$的值精确。若$y \in C^{k + 1}$，则 Adams-Bashforth 方法@eq:lmm-ab给出
$$ y(t_{n + k}) - y_{n + k} = \gamma_k h^{k + 1} y^{(k + 1)}(\xi) , \qquad \gamma_k = \frac{1}{k!} \int_{k - 1}^{k} s (s - 1) \cdots (s - k + 1) \, ds , $$
其中$\xi \in (t_n, t_{n + k})$。若$y \in C^{k + 2}$，且$y_{n + k}$满足@eq:lmm-am，则$y(t_{n + k}) - y_{n + k} - h \beta_k (f(t_{n + k}, y(t_{n + k})) - f_{n + k}) = \gamma_{k + 1}^{*} h^{k + 2} y^{(k + 2)}(\xi)$，其中$\gamma_{k + 1}^{*} = \frac{1}{(k + 1)!} \int_{k - 1}^{k} s (s - 1) \cdots (s - k) \, ds$。特别地，当$y$是次数至多为$k$的多项式时，Adams-Bashforth 方法是精确的；当$y$的次数至多为$k + 1$时，Adams-Moulton 方法是精确的。
:::

::: proof
以 Adams-Bashforth 方法为例。由于这些值精确，$f_{n + j} = y'(t_{n + j})$，且$p$在$g = y'$上插值。用@eq:lmm-integral减去@eq:lmm-ab，得在$[t_{n + k - 1}, t_{n + k}]$上$y(t_{n + k}) - y_{n + k} = \int (g - p) \, dt$。由@thm:itp-error，得$g(t) - p(t) = g^{(k)}(\xi_t) \, \ell(t) / k!$，其中节点多项式为$\ell(t) = \prod_{j < k} (t - t_{n + j})$。在最后一步中，$\ell$没有零点，所以保持同一符号。商$(g - p)/\ell$在那里连续，并且介于$g^{(k)}/k!$在$[t_n, t_{n + k}]$上的最小值与最大值之间。由积分中值定理，存在介于这两个值之间的$c$，使$\int (g - p) = c \int \ell$成立；再由介值定理，存在某个$\xi$，使$c = g^{(k)}(\xi)/k!$成立。最后$g^{(k)} = y^{(k + 1)}$，且$\int \ell \, dt = h^{k + 1} \int_{k - 1}^{k} s (s - 1) \cdots (s - k + 1) \, ds$。Adams-Moulton 的情形相同，只是多一个节点$t_{n + k}$；左边多出的一项是因为$f_{n + k}$是由$y_{n + k}$算出的，而不是由$y(t_{n + k})$算出的。
:::

所以，用$k$个$f$的过去值的方法，其局部误差为$O(h^{k + 1})$；使用相同$k$的隐式方法的局部误差为$O(h^{k + 2})$。AB1 到 AB4 的常数为$\gamma_1, \dots, \gamma_4 = \frac{1}{2}, \frac{5}{12}, \frac{3}{8}, \frac{251}{720}$，AM1 到 AM4 的常数为$\gamma^{*} = -\frac{1}{2}, -\frac{1}{12}, -\frac{1}{24}, -\frac{19}{720}$。阶数相同时，隐式方法的常数更小：2 阶时小 5 倍，3 阶时小 9 倍，4 阶时约小 13 倍。@fig:lmm-adams-errors 在$y' = y \cos t$、$y(0) = 1$上测量了这一点，解为$e^{\sin t}$。这些直线的斜率为$-1$到$-4$，所以 ABp 和 AMp 以阶数$p$收敛。与单步方法一样，全局误差比局部误差低$h$的一阶幂；@sec:lmm-equivalence证明了这一点。

::: figure fig:lmm-adams-errors {fig=c1-lmm-adams-errors width=0.8}
在$t = 1$处，对$y' = y \cos t$、$y(0) = 1$，AB1 至 AB4（实线）和 AM1 至 AM4（虚线）的误差随步数$n$的变化，初始值来自经典 Runge-Kutta 方法。同色线条的阶数相同（$p = 1, 2, 3, 4$），斜率为$-p$。当$n = 320$时，AB4 和 AM4 的误差分别为$7.2 \cdot 10^{-11}$和$5.5 \cdot 10^{-12}$。
:::

## 预测–校正

隐式方法每一步都需要求解器。好的初值能让求解很快，而同阶的显式方法就能给出这样的初值。这就是**预测–校正方法**的思想。由 ABp 和 AMp 组成的一步分为四个部分，按字母命名：

1. P（预测）：由过去的值通过 ABp 得到的 $y^{P}$。
2. E（求值）：$f^{P} = f(t_{n + k}, y^{P})$
3. C（校正）：由 AMp 得到$y^{C}$，其中用$f^{P}$代替未知的$f_{n + k}$。
4. E（求值）：$f_{n + k} = f(t_{n + k}, y^{C})$，这是供后续步骤使用的值。

这个 PECE 方案是对校正方程做一次不动点迭代，从预测值开始。它是显式的，每步需要计算$f$两次。若过去的值精确，预测值的误差为$O(h^{p + 1})$。于是$f^{P}$与精确值相差$O(h^{p + 1})$，校正方程以因子$h \beta_k$使用它。所以$y^{C}$与校正方程的解相差$O(h^{p + 2})$，该组合的阶数为$p$，误差几乎等于校正方程的误差。

```go file=examples/C1/multistep/multistep.go region=pece
yp := append([]float64(nil), ys[m-1]...) // P: y^P = y_{m-1} + h sum beta*_j f_{m-p+j}
for j := 0; j < p; j++ {
    for i := range yp {
        yp[i] += h * bp[j] * fs[m-p+j][i]
    }
}
fp := f(t, yp)                           // E
yc := append([]float64(nil), ys[m-1]...) // C: y^C = y_{m-1} + h (sum beta_j f_{m-kc+j} + beta_kc f^P)
for j := 0; j < kc; j++ {
    for i := range yc {
        yc[i] += h * bc[j] * fs[m-kc+j][i]
    }
}
for i := range yc {
    yc[i] += h * bc[kc] * fp[i]
}
ys = append(ys, yc)
fs = append(fs, f(t, yc)) // E
```

这一对方法还能自行估计误差，且不增加额外开销。设$C^{*} = \gamma_p$和$C = \gamma_p^{*}$分别为 ABp 和 AMp 的常数。对于精确的过去值，
$$ y(t_{n + k}) - y^{P} \approx C^{*} h^{p + 1} y^{(p + 1)} , \qquad y(t_{n + k}) - y^{C} \approx C h^{p + 1} y^{(p + 1)} . $$
相减得：$y^{C} - y^{P} \approx (C^{*} - C) h^{p + 1} y^{(p + 1)}$。所以
$$ y(t_{n + k}) - y^{C} \approx \frac{C}{C^{*} - C} \, (y^{C} - y^{P}) . $$ {#eq:lmm-milne}
这是 Milne 装置。该因子在$p = 2$时为$-\frac{1}{6}$，在$p = 4$时为$-\frac{19}{270}$。两个同阶结果之差可用来估计误差，如同第 10 章中的步长减半。在一个测试问题上，Go 测试检查该估计值是否在真实局部误差的 0.7 到 1.4 倍之间。代码把它与容差比较，并接受或拒绝这一步。

## 与 Runge-Kutta 方法的代价比较

四阶经典龙格-库塔方法每步需要对$f$进行四次求值。AB4方法只需一次，而四阶PECE对方法需两次。当求值占主导成本时，例如在多体行星轨道或由大规模模拟给出的$f$情况下，效率可提升2到4倍。代价是该方法需要$k$个初始值，且步长改变并非免费：过去的数据位于旧网格上。@sec:lmm-practice会返回两个点。首先我们需要一般方法的理论，它将表明并非所有系数组合都有效。

::: pitfall pit:lmm-start-order
初始值$y_1, \dots, y_{k - 1}$必须与方法同样精确。如果 AB4 用欧拉步启动，初始值的误差$O(h^{2})$会破坏之后所有值的四阶精度。使用阶数为$p$的 Runge-Kutta 方法，或在少数起步步中用阶数为$p - 1$的方法，都能保持阶数。
:::

::: check chk:lmm-adams
1. 证明：对每个$k$，@eq:lmm-ab的权重$\beta_j$之和为 1。
2. 对$y' = -y$，取$h = 0.1$、$y_0 = 1$和$y_1 = e^{-0.1}$，做一步 AB2。比较$y_2$与$e^{-0.2}$。
3. 在二阶 PECE 步中，$y^{P} = 1.2340$，$y^{C} = 1.2316$。估计$y^{C}$的误差。
:::
