---
title: 用连分数求解
---

每一个正解都使$x/y$成为$\sqrt d$的良好近似。本节说明这些解恰好是$\sqrt d$的某些渐近分数（收敛项），因此解总是存在。

## 每个解都是收敛项

::: lemma lem:pell-convergent (解就是收敛项)
若$x, y \geq 1$且$x^2 - d y^2 = \pm 1$，则$x/y$是$\sqrt d$的渐近分数$p_n/q_n$，其中$x = p_n$且$y = q_n$。
:::

::: proof
由于$d \geq 2$且$y \geq 1$，得$x^2 \geq d y^2 - 1 \geq y^2$，因此$x \geq y$。于是$x + y\sqrt d \geq y(1 + \sqrt 2) > 2y$，且
$$
\left| \frac{x}{y} - \sqrt d \right| = \frac{1}{y(x + y\sqrt d)} < \frac{1}{2y^2} .
$$
根据勒让德判别准则（@thm:cfr-legendre-criterion），$x/y$是收敛项。$x$与$y$的任一公因数都整除$x^2 - d y^2 = \pm 1$，因此$x/y$已是最简分数，与$p_n/q_n$一样。两个分母都为正，所以$x = p_n$且$y = q_n$。
:::

## 哪些收敛项是解

用@prop:cfr-sqrt-algorithm中的整数递推公式展开$\sqrt d$，从$P_0 = 0$和$Q_0 = 1$开始。完全商为$x_n = (P_n + \sqrt d)/Q_n$，周期长度为$k$。$p_n^2 - d q_n^2$的值可以从表中读出。

::: lemma lem:pell-norm-q (收敛项的范数)
对每一个$n \geq 0$，都有$p_n^2 - d q_n^2 = (-1)^{n+1} Q_{n+1}$。
:::

::: proof
由@thm:cfr-recurrence得$\sqrt d = (x_{n+1} p_n + p_{n-1})/(x_{n+1} q_n + q_{n-1})$。写出$P = P_{n+1}$和$Q = Q_{n+1}$，代入$x_{n+1} = (P + \sqrt d)/Q$，消去分母：
$$
d q_n + (P q_n + Q q_{n-1}) \sqrt d = (P p_n + Q p_{n-1}) + p_n \sqrt d .
$$
由于$\sqrt d$是无理数，$d q_n = P p_n + Q p_{n-1}$和$p_n = P q_n + Q q_{n-1}$。因此
$$
p_n^2 - d q_n^2 = p_n (P q_n + Q q_{n-1}) - q_n (P p_n + Q p_{n-1}) = Q (p_n q_{n-1} - p_{n-1} q_n) ,
$$
再由@prop:cfr-determinant得$p_n q_{n-1} - p_{n-1} q_n = (-1)^{n-1}$。
:::

::: lemma lem:pell-q-one (当 $Q_j = 1$)
对于$j \geq 1$我们有$Q_j > 0$，且$Q_j = 1$当且仅当$k$整除$j$。
:::

::: proof
由@sec:cfr-periodic可知，$x_1 = 1/(\sqrt d - a_0)$有纯周期展开。后面每个$x_j$也有纯周期展开，且由@prop:cfr-galois可知，每个满足$j \geq 1$的$x_j$都是约化的。约化的$x_j$满足$x_j - x_j' = 2\sqrt d/Q_j > 0$，因此$Q_j > 0$。若$Q_j = 1$，则$-1 < x_j' = P_j - \sqrt d < 0$可推出$P_j = a_0$，所以$x_j = a_0 + \sqrt d = 2a_0 + (x_0 - a_0)$。于是$x_j$和$x_0$从第二项起部分商都相同，所以对所有$i \geq 1$有$a_{j+i} = a_i$，从而$k$整除$j$。反之，由@sec:cfr-periodic得$x_k = a_0 + \sqrt d$，所以$Q_k = 1$，并且周期在$k$的每个倍数处重复。
:::

对于$d = 61$，@prop:cfr-sqrt-algorithm的表中列出的分母为
$$
Q_0, Q_1, \dots, Q_{11} = 1, 12, 3, 4, 9, 5, 5, 9, 4, 3, 12, 1 ,
$$
渐近分数给出$n = 0, \dots, 10$时的$p_n^2 - 61 q_n^2 = -12, 3, -4, 9, -5, 5, -9, 4, -3, 12, -1$。数对$(p_{10}, q_{10}) = (29718, 3805)$是$x^2 - 61 y^2 = -1$的解。

::: theorem thm:pell-from-cf (由周期得到解)
设$\sqrt d$的周期长度为$k$。方程$x^2 - d y^2 = \pm 1$的所有正解恰好是满足$j = 1, 2, 3, \dots$的数对$(p_{jk-1}, q_{jk-1})$，并且
$$
p_{jk-1}^2 - d q_{jk-1}^2 = (-1)^{jk} .
$$
:::

::: proof
由@lem:pell-convergent可知，每个正解都是某个$(p_n, q_n)$。由@lem:pell-norm-q和$Q_{n+1} > 0$可知，$p_n^2 - d q_n^2 = \pm 1$等价于$Q_{n+1} = 1$。由@lem:pell-q-one可知，这恰好发生在$n + 1 = jk$时，此时符号为$(-1)^{n+1} = (-1)^{jk}$。
:::

::: theorem thm:pell-existence (拉格朗日)
佩尔方程$x^2 - d y^2 = 1$对每个不是完全平方数的正数$d$都有正整数解。
:::

::: proof
将$j = 2$代入@thm:pell-from-cf：则得$(-1)^{2k} = 1$，所以$(p_{2k-1}, q_{2k-1})$是该方程的解。
:::

若$k$为偶数，则第一个周期就给出$p_{k-1}^2 - d q_{k-1}^2 = 1$。若$k$为奇数，则第一个周期末给出$-1$，第二个周期末给出$+1$。对于$d = 61$，当$k = 11$时，渐近分数（收敛项）$p_{21}/q_{21}$的值是$1766319049/226153980$。@fig:pell-sizes给出了$d \leq 200$中最小解的位数。

::: figure fig:pell-sizes {fig=t1-pell-sizes width=0.95}
当$d \leq 200$取不是完全平方数的数时，$x^2 - d y^2 = 1$的最小正整数解$x_1$的位数。最高纪录为：当$d = 61$时有10位，当$d = 109$时有15位，当$d = 181$时有19位。
:::

::: algorithm alg:pell-fundamental (用连分数求最小解)
1. 给定$d > 0$，不是平方数
2. 用@prop:cfr-sqrt-algorithm计算$a_0$以及$\sqrt d$的周期$a_1, \dots, a_k$
3. 若$k$为奇数，则将周期重复一次，使其有$2k$项
4. 把@thm:cfr-recurrence中的递推式算到倒数第二项
5. 返回最后一个收敛项 $(p, q)$
:::

Go 函数`Fundamental`使用了第7章的包`contfrac`和大整数：

```go file=examples/T1/pell/pell.go region=fundamental
// Fundamental returns the fundamental solution (x, y) of x^2 - d y^2 = 1 for
// d > 0 not a square. With k the length of the period of the square root of
// d, it is the convergent p_{k-1}/q_{k-1} if k is even and p_{2k-1}/q_{2k-1}
// if k is odd.
func Fundamental(d int64) (x, y *big.Int) {
    a0, period := contfrac.Sqrt(d)
    k := len(period)
    a := []int64{a0}
    a = append(a, period...)
    if k%2 == 1 {
        a = append(a, period...)
    }
    p, q := contfrac.Convergents(contfrac.Ints(a[:len(a)-1]))
    return p[len(p)-1], q[len(q)-1]
}
```

这些测试对所有的$d \leq 2000$检验结果是否满足方程，并检验$d = 61$和$d = 109$的值。

::: check chk:pell-from-cf
1. 使用$\sqrt 7 = [2; \overline{1, 1, 1, 4}]$求$x^2 - 7y^2 = 1$的最小正解。
2. 对于$d = 13$，周期长度为5。哪些连分数收敛项满足$x^2 - 13y^2 = -1$，哪些满足$x^2 - 13 y^2 = 1$？
3. 为什么@lem:pell-convergent原样不能处理$x^2 - d y^2 = 2$？
:::
