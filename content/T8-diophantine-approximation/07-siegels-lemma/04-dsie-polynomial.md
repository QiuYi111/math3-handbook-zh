---
title: 图厄的多项式
---

设$\alpha$为$n \geq 2$次实代数数，并设
$$ f(x) = a_nx^n + a_{n-1}x^{n-1} + \dots + a_0 $$
是它在$\mathbb{Z}$上的最小多项式，其中$a_n \geq 1$，$H = H(f)$。我们要找次数不超过$k$的多项式$P_0, P_1 \in \mathbb{Z}[x]$，使$P_0(x) - \alpha P_1(x)$在$\alpha$处有至少$m$阶零点。

## 计数

未知数是$P_0$和$P_1$的系数，共$2(k + 1)$个。对每个满足$0 \leq j < m$的阶$j$，有一个条件：
$$ \partial_{j0}P(\alpha, \alpha) = 0 . $$
未知数是有理数，且$1, \alpha, \dots, \alpha^{n-1}$在$\mathbb{Q}$上线性无关。所以每个条件是$n$个有理系数线性方程，共$nm$个。只要$2(k + 1) > nm$，即当$k$在$\frac n2m$附近时，就存在非零解。

西格尔引理需要剩下更多未知数：它的指数$M/(N - M)$必须在$m$增大时保持有界。因此我们让出一部分次数$\delta$。当$a_n > 1$时，$\alpha$的幂带分母，下面引理控制它们。

::: lemma lem:dsie-powers (幂的坐标) {lean="none: Mathlib has no bound for the coordinates of the powers of a root"}
对每个整数 $s \geq 0$我们有
$$ a_n^s\alpha^s = u_0 + u_1\alpha + \dots + u_{n-1}\alpha^{n-1} \quad\text{with } u_i \in \mathbb{Z}, \ \lvert u_i\rvert \leq (2H)^s . $$
:::

::: proof
当$s = 0$时成立。设它对$s$成立。乘以$a_n\alpha$，并把$a_n\alpha^n$换成$-(a_0 + \dots + a_{n-1}\alpha^{n-1})$。在$\alpha^i$处的新坐标是$a_nu_{i-1} - u_{n-1}a_i$，其中$u_{-1} = 0$。它是整数，绝对值不超过$2H(2H)^s$。
:::

::: proposition prop:dsie-thue-polynomial (图厄的多项式) {lean="none: Mathlib has Siegel's lemma but no auxiliary polynomials in two variables"}
设$\alpha$为一个次数为$n \geq 2$的实代数数，设$H$如上所述，且设$0 < \delta < 1$。定义
$$ c = (8H)^{n/\delta} . $$ {#eq:dsie-c}
对每个整数$m \geq 1$，存在$P_0, P_1 \in \mathbb{Z}[x]$，不同时为$0$，满足以下性质。

1. $P_0$和$P_1$的次数都不超过$k = \lfloor\frac n2(1 + \delta)m\rfloor$，且$k < nm$。
2. $P_0$与$P_1$的系数绝对值最多为$c^m$。
3. 在$\mathbb{R}[x]$中，$(x - \alpha)^m$整除$P_0(x) - \alpha P_1(x)$。
4. $P_0$和$P_1$在$\mathbb{Q}$上线性无关。
:::

::: proof
由于$\delta < 1$，我们有$\frac n2(1 + \delta)m < nm$，这得出$k < nm$。

*方程。* 设$P_0 = \sum_{i \leq k}g_ix^i$，$P_1 = \sum_{i \leq k}h_ix^i$，未知数为$g_i$和$h_i$。性质3意味着
$$ \sum_{i=j}^k\binom ij(g_i\alpha^{i-j} - h_i\alpha^{i-j+1}) = 0 \qquad (0 \leq j < m) . $$ {#eq:dsie-conditions}
乘以$a_n^{k+1}$，并把每个$a_n^{k+1}\alpha^s$（其中$s \leq k + 1$）写成@lem:dsie-powers的坐标。这些坐标都是整数，绝对值不超过$a_n^{k+1-s}(2H)^s \leq (2H)^{k+1}$。每个$j$给出$n$个整系数方程。二项式系数不超过$2^k$。所以我们有$M = nm$个方程、$N = 2(k + 1)$个未知数，系数是整数，绝对值不超过
$$ A = (4H)^{k+1} \leq (4H)^{nm} . $$

*西格尔引理。* 我们有 $k + 1 > \frac n2(1 + \delta)m$。所以 $N - M > \delta nm$，且 $M/(N - M) < 1/\delta$。另外 $N \leq 2nm \leq 2^{nm}$，因为 $k + 1 \leq nm$ 和 $2t \leq 2^t$ 对每个整数 $t \geq 1$ 成立。由 @lem:dgsc-siegel 可知，存在一个非零的整数解，其绝对值不超过
$$ (NA)^{M/(N-M)} \leq \bigl(2^{nm}(4H)^{nm}\bigr)^{1/\delta} = c^m . $$

*独立性。* 若$P_0$和$P_1$在$\mathbb{Q}$上线性相关，则$P_0 = uR$，$P_1 = vR$，其中$R \neq 0$，$\mathbb{Q}[x]$，$u, v$是有理数，不同时为$0$。于是$P_0 - \alpha P_1 = (u - v\alpha)R$，$u - v\alpha \neq 0$，因为$\alpha$是无理数。所以$(x - \alpha)^m$整除$R$。由于$f$不可约且零点都是单零点，$f^m$整除$R$，而$R$的次数至少为$nm > k$，矛盾。
:::

若$\delta \geq 1$，无用的组合$P_0 = f^m$，$P_1 = 0$也会被允许。常数$c$只依赖于$\alpha$和$\delta$，不依赖于$m$。对$\alpha = \sqrt[3]{2}$，$\delta = \frac1{60}$，它是$16^{180}$，一个有$217$位的数。

## 2 的立方根

::: example ex:dsie-cube-root (在2的立方根处的二重零点)
设$\alpha = \sqrt[3]{2}$，$m = 2$，$k = 3$：八个未知数的六个方程。取$P_0 = \sum g_ix^i$，$P_1 = \sum h_ix^i$时，对$j = 0$的条件是
$$ g_0 + 2g_3 - 2h_2 = 0, \qquad g_1 - h_0 - 2h_3 = 0, \qquad g_2 - h_1 = 0 , $$
由坐标$1$、$\alpha$和$\alpha^2$得出。对于$j = 1$它们是
$$ g_1 - 6h_3 = 0, \qquad 2g_2 - h_1 = 0, \qquad 3g_3 - 2h_2 = 0 . $$
@fig:dsie-unknowns给出了矩阵。解空间的维数为$2$。得到$g_2 = h_1 = 0$，还有两个整数$s, t$可自由选取：
$$ P_0 = 2t(x^3 + 1) + 6sx, \qquad P_1 = 3tx^2 + s(x^3 + 4) . $$ {#eq:dsie-two-parameters}
对于$t = 1$和$s = 0$，该多项式为$P = 2x^3 + 2 - 3x^2y$。我们验证它是否为零：$P(x, \alpha) = 2x^3 - 3\alpha x^2 + \alpha^3 = (x - \alpha)^2(2x + \alpha)$，因为$\alpha^3 = 2$。
:::

::: figure fig:dsie-unknowns {fig=t8-dsie-unknowns width=0.85}
这是$\sqrt[3]{2}$、$m = 2$和$k = 3$的线性方程组。列对应八个未知数，行对应阶数$j = 0$和$j = 1$在$1$、$\alpha$和$\alpha^2$处的坐标项。空单元格表示零。
:::

方程$P = 0$给出$y = P_0(x)/P_1(x)$。对于本例中的多项式，这就是
$$ y = \frac{2x^3 + 2}{3x^2} = x - \frac{x^3 - 2}{3x^2} , $$
$x^3 = 2$的牛顿法的一步。若$P_1(\alpha) \neq 0$，$P_0 - \alpha P_1$的$m$阶零点说明，当$x$接近时$P_0/P_1$接近$\alpha$，误差为$(x - \alpha)^m$阶。由$x = \frac54$，牛顿法给出$\frac{63}{50}$。

对于较大的$m$，程序用精确整数求解该方程组。当$k = \lfloor\frac{3m}2\rfloor$时，方程个数少于未知数个数，表格采用这样的最低次数，并列出程序找到的最短解。

| $m$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $k$ | $1$ | $3$ | $4$ | $6$ | $7$ | $9$ |
| 最大系数 | $1$ | $3$ | $4$ | $24$ | $70$ | $672$ |

对于$m = 3$，该多项式为$x^4 + 4x - (2x^3 + 2)y$。它将$x = \frac54$映射到$y = \frac{635}{504}$，即@sec:dsie-opening的第三个分数。系数远小于$c^m$。对于这个数，方程组有显式解，第10章会用到这些解。对于一般的$\alpha$，则由西格尔引理取而代之。

```go file=examples/T8/auxiliary/dsie_thue.go region=system
// System returns the equations for the coefficients g_0..g_k, h_0..h_k
// of P0, P1. Row (j, e) is lead^(k+1) times coordinate e of order j.
func System(f []int64, m, k int) [][]int64 {
    n := len(f) - 1
    pw := powers(f, k)
    var rows [][]int64
    for j := 0; j < m; j++ {
        for e := 0; e < n; e++ {
            row := make([]int64, 2*(k+1))
            for i := j; i <= k; i++ {
                row[i] = binom(i, j) * pw[i-j][e]
                row[k+1+i] = -binom(i, j) * pw[i-j+1][e]
            }
            rows = append(rows, row)
        }
    }
    return rows
}
```

::: check chk:dsie-polynomial
1. 设 $n = 4$，$m = 10$ 和 $\delta = \frac15$。计算 $k$，即未知数的个数和方程的个数，以及西格尔引理中的指数。
2. 为什么$P = f(x)^m$尽管在$x = \alpha$处对$0$阶近似，却毫无用处？
3. 取$m = 1$和$k = 1$，对应$\sqrt[3]{2}$。求$P$。
:::
