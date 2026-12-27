---
title: 线性多步方法
---

Adams 方法把一个过去时刻的$y$与多个$f$值结合起来。其他方法也使用多个$y$值，比如@fig:lmm-opening中的方法。它们都具有同一形式。

## 一般形式

::: definition def:lmm-method (线性多步法)
设$k \ge 1$，$\alpha_0, \dots, \alpha_k$和$\beta_0, \dots, \beta_k$为实数，满足$\alpha_k = 1$和$\lvert \alpha_0 \rvert + \lvert \beta_0 \rvert > 0$。具有$k$步和这些系数的**线性多步方法**按下式由$y_n, \dots, y_{n + k - 1}$计算$y_{n + k}$：
$$ \sum_{j = 0}^{k} \alpha_j y_{n + j} = h \sum_{j = 0}^{k} \beta_j f_{n + j} , \qquad f_{n + j} = f(t_{n + j}, y_{n + j}) . $$ {#eq:lmm-method}
若$\beta_k = 0$，则是显式的，否则是隐式的。它需要$k$个初始值$y_0, \dots, y_{k - 1}$。对函数$y \in C^{1}$，令
$$ L[y, h](t) = \sum_{j = 0}^{k} \big( \alpha_j y(t + jh) - h \beta_j y'(t + jh) \big) . $$ {#eq:lmm-operator}
在第$n + k$步的局部截断误差为$\tau_{n + k} = L[y, h](t_n)$，其中$y$是@eq:osm-ivp的解。
:::

::: lean def:lmm-method
:::

“线性”指的是以线性方式进入的数值 $f_{n + j}$；$f$ 本身可能是非线性的。对 $\alpha_0$ 和 $\beta_0$ 的条件说明该方法恰好有 $k$ 步。如同第10章所述，$\tau_{n + k}$ 是解不满足该方法的程度。如果过去的值是精确的，且该方法是显式的，那么它就是新值的误差 $y(t_{n + k}) - y_{n + k}$，因为 $\alpha_k = 1$。如果对每一个具有足够连续导数的 $f$，都有 $\lvert \tau_{n + k} \rvert \le C h^{p + 1}$，我们就说该方法具有阶数 $p$，如 @def:osm-order 所示。

一些例子，其中 $\alpha$ 和 $\beta$ 从 $j = 0$ 到 $j = k$ 列出：

- 阿达姆斯方法具有 $\alpha = (0, \dots, 0, -1, 1)$。AB2 具有 $\beta = (-\frac{1}{2}, \frac{3}{2}, 0)$。
- 显式中点法则$y_{n + 2} - y_n = 2 h f_{n + 1}$，具有$\alpha = (-1, 0, 1)$和$\beta = (0, 2, 0)$。它用中心差分代替$t_{n + 1}$处的导数。
- 米尔恩-辛普森方法 $y_{n + 2} - y_n = \frac{h}{3} (f_{n + 2} + 4 f_{n + 1} + f_n)$ 在两个步长上对 $y'$ 的积分应用辛普森公式。
- @fig:lmm-opening 中的方法具有 $\alpha = (-5, 4, 1)$ 和 $\beta = (2, 4, 0)$。

该程序对任意系数进行@eq:lmm-method。它收集已知部分，对于隐式方法，通过牛顿法或不动点迭代求解$y_{n + k} = g + h \beta_k f(t_{n + k}, y_{n + k})$。

```go file=examples/C1/multistep/multistep.go region=lmm-step
g := make([]float64, len(start[0])) // the known part sum_{j<k} (h beta_j f_{n+j} - alpha_j y_{n+j})
for j := 0; j < k; j++ {
    for i := range g {
        g[i] += h*b[j]*fs[s+j][i] - a[j]*ys[s+j][i]
    }
}
y := g
if b[k] != 0 {
    y = implicit(f, jac, t, g, h*b[k], ys[s+k-1]) // y = g + h beta_k f(t_{n+k}, y)
}
```

::: definition def:lmm-characteristic (特征多项式)
**多步法的特征多项式** @eq:lmm-method 是 **第一特征多项式** 和 **第二特征多项式**
$$ \rho(\zeta) = \sum_{j = 0}^{k} \alpha_j \zeta^{j} , \qquad \sigma(\zeta) = \sum_{j = 0}^{k} \beta_j \zeta^{j} . $$ {#eq:lmm-rho-sigma}
:::

::: lean def:lmm-characteristic
:::

$\rho, \sigma$ 确定方法，因此我们可以称其为方法 $(\rho, \sigma)$。$k$ 步的阿达姆斯方法具有 $\rho(\zeta) = \zeta^{k} - \zeta^{k - 1}$。显式中点法则和米尔恩-辛普森方法具有 $\rho(\zeta) = \zeta^{2} - 1$，而 @fig:lmm-opening 中的方法具有 $\rho(\zeta) = \zeta^{2} + 4 \zeta - 5 = (\zeta - 1)(\zeta + 5)$。第二个根 $-5$ 将解释爆炸现象。

## 由系数求阶

方法的阶是其系数的一个性质。用泰勒定理将 $L[y, h](t)$ 按 $h$ 的幂次展开。取 $0^{0} = 1$，令
$$ C_0 = \sum_{j = 0}^{k} \alpha_j , \qquad C_q = \sum_{j = 0}^{k} \Big( \frac{j^{q}}{q!} \alpha_j - \frac{j^{q - 1}}{(q - 1)!} \beta_j \Big) \quad (q \ge 1) . $$ {#eq:lmm-constants}

::: theorem thm:lmm-order-conditions (阶条件) {lean="none: the proof needs Taylor expansions with a remainder of y and y' at k + 1 points, and it is long"}
设 $y \in C^{p + 2}$。则
$$ L[y, h](t) = C_0 y(t) + C_1 h y'(t) + \dots + C_{p + 1} h^{p + 1} y^{(p + 1)}(t) + O(h^{p + 2}) . $$ {#eq:lmm-expansion}
方法 @eq:lmm-method 的阶为 $p$，当且仅当 $C_0 = C_1 = \dots = C_p = 0$。在这种情况下，$\tau_{n + k} = C_{p + 1} h^{p + 1} y^{(p + 1)}(t_n) + O(h^{p + 2})$。
:::

::: proof
根据泰勒定理，对每个分量，
$$ y(t + jh) = \sum_{q = 0}^{p + 1} \frac{(jh)^{q}}{q!} y^{(q)}(t) + O(h^{p + 2}) , \qquad h \, y'(t + jh) = \sum_{q = 1}^{p + 1} \frac{j^{q - 1} h^{q}}{(q - 1)!} y^{(q)}(t) + O(h^{p + 2}) . $$
乘以 $\alpha_j$ 和 $\beta_j$，取差并对 $j$ 求和。$h^{q} y^{(q)}(t)$ 的系数是 $C_q$，这就是 @eq:lmm-expansion。若 $C_0 = \dots = C_p = 0$，则得到 $\tau_{n + k} = C_{p + 1} h^{p + 1} y^{(p + 1)}(t_n) + O(h^{p + 2})$，因此阶为 $p$。反之，设 $C_q \ne 0$ 对某个 $q \le p$ 成立，并取满足条件的最小的 $q$。函数 $y(t) = t^{q}/q!$ 解 $y' = t^{q - 1}/(q - 1)!$，且是次数为 $q$ 的多项式。它在 $t = 0$ 处的泰勒展开以 $q$ 项结束，所以展开是精确的，并且 $L[y, h](0) = C_q h^{q}$。它不是 $O(h^{p + 1})$，所以该方法的阶不是 $p$。
:::

这些条件对系数是线性的。一个具有 $k$ 步的方法，在 $\alpha_k = 1$ 之后有 $2k + 1$ 个自由系数；条件 $C_0 = \dots = C_p = 0$ 是 $p + 1$ 个线性方程。因此可以期望：隐式方法的阶为 $2k$，显式方法的阶为 $2k - 1$。@sec:lmm-first-barrier 表明，稳定性不允许这样做。

这些常数是精确的分数，程序用 `math/big` 计算它们，因此零是真正的零，不是舍入误差。`Order` 返回最小的满足 $C_q \ne 0$ 的 $q$ 再减一，并返回 $C_{p + 1}$。

```go file=examples/C1/multistep/multistep.go region=order-constants
C := make([]*big.Rat, qmax+1)
C[0] = new(big.Rat)
for _, a := range m.Alpha {
    C[0].Add(C[0], a)
}
for q := 1; q <= qmax; q++ {
    C[q] = new(big.Rat)
    for j := 0; j <= m.K(); j++ {
        jq := new(big.Rat).SetInt(new(big.Int).Exp(big.NewInt(int64(j)), big.NewInt(int64(q)), nil))
        jq1 := new(big.Rat).SetInt(new(big.Int).Exp(big.NewInt(int64(j)), big.NewInt(int64(q-1)), nil))
        fq := new(big.Rat).SetInt(new(big.Int).MulRange(1, int64(q)))            // q!
        fq1 := new(big.Rat).SetInt(new(big.Int).MulRange(1, int64(q-1)))         // (q-1)!, and 0! = 1
        t := new(big.Rat).Mul(jq.Quo(jq, fq), m.Alpha[j])                        // j^q / q! alpha_j
        C[q].Add(C[q], t.Sub(t, new(big.Rat).Mul(jq1.Quo(jq1, fq1), m.Beta[j]))) // - j^(q-1) / (q-1)! beta_j
    }
}
return C
```

对于米尔恩-辛普森方法，$\alpha = (-1, 0, 1)$和$\beta = (\frac{1}{3}, \frac{4}{3}, \frac{1}{3})$：
$$ \begin{gathered} C_0 = 0 , \quad C_1 = 2 - 2 = 0 , \quad C_2 = 2 - 2 = 0 , \\ C_3 = \tfrac{8}{6} - \tfrac{4}{3} = 0 , \quad C_4 = \tfrac{16}{24} - \tfrac{2}{3} = 0 , \quad C_5 = \tfrac{32}{120} - \tfrac{5}{18} = -\tfrac{1}{90} . \end{gathered} $$
所以它只有两步，阶数却是 4。对于 @fig:lmm-opening 中的方法，$C_0 = C_1 = C_2 = C_3 = 0$ 且 $C_4 = \frac{1}{6}$，所以它的阶为 3。

## 误差常数

常数 $C_{p + 1}$ 取决于系数的尺度：将系数乘以 2 的方法 $2 \rho, 2 \sigma$ 仍是同一个方法。为了比较方法，我们除以 $\sigma(1)$，即 $\beta_j$ 之和。

::: definition def:lmm-error-constant (误差常数)
设方法 @eq:lmm-method 的阶为 $p \ge 1$。其 **误差常数** 为 $C_{p + 1}/\sigma(1)$。
:::

::: lean def:lmm-error-constant
:::

我们将在@sec:lmm-consistency中看到：对于每个阶数至少为 1、且第一特征多项式以 1 为单根的方法，都有$\sigma(1) \ne 0$。对于阿达姆斯方法，$\sigma(1) = 1$，误差常数是 @prop:lmm-adams-coefficients 中的常数 $\gamma_p$ 或 $\gamma_p^{*}$。在阶数相同的方法中，误差常数较小的通常全局误差也较小 [@hairer1993, Section III.2]。下表列出了到目前为止各方法的误差常数，数值由程序计算得出。

| 方法 | $p$ | 误差常数 |
| --- | --- | --- |
| AB1，AB2，AB3，AB4 | 1，2，3，4 | $\frac{1}{2}$，$\frac{5}{12}$，$\frac{3}{8}$，$\frac{251}{720}$ |
| AM1，AM2，AM3，AM4 | 1，2，3，4 | $-\frac{1}{2}$，$-\frac{1}{12}$，$-\frac{1}{24}$，$-\frac{19}{720}$ |
| 后向差分公式 BDF2、BDF3、BDF4 | 2、3、4 | $-\frac{1}{3}$、$-\frac{1}{4}$、$-\frac{1}{5}$ |
| 米尔恩-辛普森 | 4 | $-\frac{1}{180}$ |
| @fig:lmm-opening 中的方法 | 3 | $\frac{1}{36}$ |

## 反向差分公式

阿达姆斯方法插值 $f$。另一种自然的选择是插值 $y$。设 $P$ 是次数至多为 $k$ 的多项式，且对 $j = 0, \dots, k$ 满足 $P(t_{n + j}) = y_{n + j}$，并要求它在新点处满足方程：$P'(t_{n + k}) = f(t_{n + k}, y_{n + k})$。利用节点 $0, \dots, k$ 的拉格朗日基函数，$P(t_n + sh) = \sum_j y_{n + j} \ell_j(s)$，所以该条件可写为
$$ \sum_{j = 0}^{k} \ell_j'(k) \, y_{n + j} = h f_{n + k} . $$ {#eq:lmm-bdf}
除以 $\ell_k'(k)$，得到具有 $k$ 步的**后向差分公式**，记为 BDF$k$。它是隐式的，且 $\sigma(\zeta) = \beta_k \zeta^{k}$ 只有一项。当 $k = 1$ 时，它是隐式欧拉法。当 $k = 2$ 时，$\ell_0'(2) = \frac{1}{2}$，$\ell_1'(2) = -2$，$\ell_2'(2) = \frac{3}{2}$，由此得到
$$ y_{n + 2} - \tfrac{4}{3} y_{n + 1} + \tfrac{1}{3} y_n = \tfrac{2}{3} h f_{n + 2} . $$
若 $y$ 是次数至多为 $k$ 的多项式，其函数值的插值就是 $y$，且 @eq:lmm-bdf 精确成立。所以 $L[y, h] = 0$ 对 $y = 1, t, \dots, t^{k}$ 成立，由 @thm:lmm-order-conditions 的证明可知 $C_0 = \dots = C_k = 0$：BDF$k$ 的阶为 $k$。其误差常数为 $-1/(k + 1)$。

```go file=examples/C1/multistep/multistep.go region=bdf
nodes := make([]int, k+1)
for j := range nodes {
    nodes[j] = j
}
m := Method{Name: "BDF" + itoa(k)}
for j := 0; j <= k; j++ {
    m.Alpha = append(m.Alpha, derivative(lagrange(nodes, j), k)) // l_j'(k)
    m.Beta = append(m.Beta, new(big.Rat))
}
m.Beta[k].SetInt64(1)
return normalize(m)
```

柯蒂斯和赫施菲尔德在 1952 年提出 BDF 方法，用于化学动力学中的刚性问题 [@curtiss1952]，它们至今是大多数刚性求解器的基础。第 12 章会解释原因。这里他们提出一个问题：对每个 $k$，BDF$k$ 的阶都是 $k$，那么为什么程序只用到 $k = 5$ 或 $6$？答案是零稳定性。

::: check chk:lmm-general
1. 写出 AB3 和 BDF2 的$\rho$和$\sigma$。
2. 计算 AB2 的 $C_0, \dots, C_3$，并验证误差常数 $\frac{5}{12}$。
3. 对于哪个$a$，$y_{n + 2} + a y_{n + 1} - (1 + a) y_n = h (f_{n + 1} + f_n)$满足$C_0 = C_1 = 0$？
:::
