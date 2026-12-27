---
title: 极小极大逼近
---

@fig:bap-opening的误差曲线有六个绝对值相等、符号交替的极值点。下面是一个可手算的较小例子。$f(x) = x^2$在$[-1, 1]$上的最佳常数是$\frac{1}{2}$：误差$x^2 - \frac{1}{2}$在$\pm 1$处为$\frac{1}{2}$，在$0$处为$-\frac{1}{2}$；取任何其他常数，都会使其中一个值变大。该误差在三个点上交替出现，我们将会看到，这也使$\frac{1}{2}$成为最佳直线。本节证明，这种交替正是最大范数下最佳逼近的标志。

## 定义与交替条件

::: definition def:bap-minimax (最佳逼近（极小极大逼近）)
设$f \in C[a, b]$且$n \ge 0$。若多项式$p^* \in \mathcal{P}_n$满足$\lVert f - p^* \rVert_\infty = E_n(f)$，则称它为$f$的$n$次**极小极大逼近**。这个名称来自$E_n(f) = \min_{p} \max_{x} \lvert f(x) - p(x) \rvert$。
:::

::: lean def:bap-minimax
:::

由@thm:bap-existence，极小极大逼近存在。若存在点$a \le x_1 < x_2 < \dots < x_m \le b$和符号$\sigma = \pm 1$，使得，则称$e = f - p$在$m$个点上等波纹。
$$ e(x_i) = \sigma \, (-1)^{i} \, \lVert e \rVert_\infty \qquad (i = 1, \dots, m) . $$ {#eq:bap-alternation}

::: theorem thm:bap-equioscillation (等波纹定理) {lean="none: Mathlib has no theory of best uniform approximation by polynomials, and the proof is long"}
设$f \in C[a, b]$且$p \in \mathcal{P}_n$。则$p$是$f$的$n$次极小极大逼近，当且仅当$f - p$在$[a, b]$的$n + 2$个点上等波纹。极小极大逼近是唯一的。
:::

这是**等波纹定理**，也称为切比雪夫交替定理。

::: proof
令$e = f - p$，$E = \lVert e \rVert_\infty$。若$E = 0$，则$f = p \in \mathcal{P}_n$，下面三个命题都成立，所以设$E > 0$。

*充分性。* 设$e$在$x_1 < \dots < x_{n + 2}$处等波纹，并假设某个$q \in \mathcal{P}_n$满足$\lVert f - q \rVert_\infty < E$。在每个$x_i$处，
$$ (q - p)(x_i) = e(x_i) - (f - q)(x_i) , $$
由于$\lvert (f - q)(x_i) \rvert < E = \lvert e(x_i) \rvert$，$(q - p)(x_i)$的符号与$e(x_i)$的符号相同。这些符号在$n + 2$个点处交替，所以$q - p \in \mathcal{P}_n$有$n + 1$个零点，从而$q = p$，这是不可能的。

*必要性。* 设$p$是极小极大逼近。因为$e$一致连续，我们可以依次把$[a, b]$切成闭区间$I_1, \dots, I_N$，在每个区间上$e$的变化量小于$E/2$。若$\lvert e \rvert$在某区间上达到$E$，就称该区间$I_j$为“标记区间”。在标记区间上$\lvert e \rvert > E/2$，所以$e$在其上符号不变；符号相反的两个标记区间不会相接。把标记区间按符号不变分成最长的若干连续组，令$k$为组数。若$k \ge n + 2$，从每组中各取一点$\lvert e \rvert = E$即可得到交替，所以假设$k \le n + 1$。相邻两组之间有一个非标记区间，我们在其中选一点$z_i$，使$i = 1, \dots, k - 1$。该多项式
$$ q(x) = \pm (z_1 - x)(z_2 - x) \cdots (z_{k - 1} - x) $$
次数为$k - 1 \le n$，取合适的符号后，它在每个标记区间上的符号与$e$相同。在标记区间的并集上，$\lvert q \rvert \ge \mu > 0$；在非标记区间上，$\lvert e \rvert \le E' < E$；两者都由极值定理得到。对$0 < \varepsilon < E/(2 \lVert q \rVert_\infty)$，考虑$p + \varepsilon q$。在符号相同的标记区间上，$\varepsilon \lvert q \rvert < E/2 < \lvert e \rvert$，所以$\lvert e - \varepsilon q \rvert = \lvert e \rvert - \varepsilon \lvert q \rvert \le E - \varepsilon \mu$。在非标记区间上，$\lvert e - \varepsilon q \rvert \le E' + \varepsilon \lVert q \rVert_\infty$，当$\varepsilon$足够小时，这小于$E$。所以$\lVert f - (p + \varepsilon q) \rVert_\infty < E$，这与$p$的选择矛盾。

唯一性。设$p$和$q$为极小极大逼近。则$r = (p + q)/2$也是，因为$\lVert f - r \rVert_\infty \le \frac{1}{2} \lVert f - p \rVert_\infty + \frac{1}{2} \lVert f - q \rVert_\infty = E$。必然地，$f - r$在$n + 2$个点上等振荡，即$x_i$。在每一个点上，$\frac{1}{2} \bigl( (f - p)(x_i) + (f - q)(x_i) \bigr) = \pm E$，且两项的绝对值均不超过$E$，因此两项分别等于$\pm E$和$p(x_i) = q(x_i)$。于是$p - q \in \mathcal{P}_n$有$n + 2$个零点，且$p = q$。
:::

一个反例：只在更少的点上等波纹是不够的。对$[0, 1]$上的$f = x^2$，直线$p = x$的误差为$x^2 - x$，它只在一点处取到极值$-\frac{1}{4}$。直线$x - \frac{1}{8}$的误差为$x^2 - x + \frac{1}{8}$，在$0, \frac{1}{2}, 1$处交替取$\frac{1}{8}, -\frac{1}{8}, \frac{1}{8}$，所以它是最佳直线，且$[0, 1]$上的$E_1(x^2) = \frac{1}{8}$。

## 一个下界

充分性论证还说明：只要有交替的符号，即使大小不等，也能给出$E_n(f)$的下界。

::: proposition prop:bap-de-la-vallee-poussin (德拉瓦莱普桑下界) {lean="none: the proof needs the best uniform approximation E_n of f, which Mathlib does not have"}
设$p \in \mathcal{P}_n$，并设$a \le x_1 < \dots < x_{n + 2} \le b$，使$f - p$在各点处均不为零且符号交替。则
$$ \min_{i} \lvert f(x_i) - p(x_i) \rvert \le E_n(f) \le \lVert f - p \rVert_\infty . $$
:::

::: proof
右不等式就是$E_n(f)$的定义。若$q \in \mathcal{P}_n$满足$\lVert f - q \rVert_\infty < \min_i \lvert (f - p)(x_i) \rvert$，则沿用充分性的论证，可得$q - p$在$n + 2$个点处符号交替，从而$q = p$，矛盾。
:::

对于$e^{x}$在$[-1, 1]$和$n = 1$上，选择斜率为$e^{x_i} - (a + b x_i) = (-1)^{i} h$且过$x_0, x_1, x_2 = -1, 0, 1$的直线。然后进行$b = \sinh 1$和$h = (e + e^{-1} - 2)/4 = 0.2715$，这条直线的最大误差为$0.2861$，出现在$x = \log \sinh 1$。因此$0.2715 \le E_1(e^{x}) \le 0.2861$。真值为$0.2788$，其交替点为$-1$、$0.1614$和$1$，属于@fig:bap-norms。

## 例子

*幂函数。* 对$p \in \mathcal{P}_n$，误差$x^{n + 1} - p$是一个次数为$n + 1$的首一多项式。因此由@thm:bap-chebyshev-minimal可知，最佳$p$为$x^{n + 1} - 2^{-n} T_{n + 1}$，在$[-1, 1]$上有$E_n(x^{n + 1}) = 2^{-n}$。误差$2^{-n} T_{n + 1}$在$T_{n + 1}$的$n + 2$个极值点上等振荡，而@thm:bap-equioscillation中的唯一性表明$2^{-n} T_{n + 1}$是唯一具有最小范数的首一多项式。

*偶函数。* 若$f$在$[-1, 1]$上是偶函数，$p$是它的极小极大逼近，则$p(-x)$也是它的极小极大逼近，因为$\lvert f(x) - p(-x) \rvert = \lvert f(-x) - p(-x) \rvert$。由唯一性可知$p$是偶函数。

*绝对值。* 对于$f = \lvert x \rvert$和$n = 2$，候选函数$x^2 + \frac{1}{8}$的误差为$\lvert x \rvert - x^2 - \frac{1}{8}$，在$-1, -\frac{1}{2}, 0, \frac{1}{2}, 1$处等于$-\frac{1}{8}, \frac{1}{8}, -\frac{1}{8}, \frac{1}{8}, -\frac{1}{8}$，并且始终介于这些值之间。共有五个点，因此$x^2 + \frac{1}{8}$既是2次也是3次的极小极大逼近，且$E_2 = E_3 = \frac{1}{8}$。对于6次逼近，@fig:bap-equioscillation显示了由下述算法算出的极小极大逼近的误差。

::: figure fig:bap-equioscillation {fig=c1-bap-equioscillation width=0.9}
6次极小极大逼近$\lvert x \rvert$在$[-1, 1]$上的误差$\lvert x \rvert - p^*(x)$。它在九个点（圆点）处等振荡：$0$、$\pm 0.1954$、$\pm 0.5726$、$\pm 0.8831$和$\pm 1$，比@thm:bap-equioscillation要求的$n + 2 = 8$多，且$E_6 = 0.045929$。
:::

对$n = 2, 4, 6, 8, 10$，乘积$n E_n(\lvert x \rvert)$分别为$0.250$、$0.270$、$0.276$、$0.278$和$0.278$。因此$E_n(\lvert x \rvert)$只像$1/n$那样缓慢下降，这是由于$0$处的尖角。

## 雷梅斯算法

等振荡定理把寻找$p^*$的问题转化为寻找$n + 2$个点的问题。**Remez 算法**[@remez1934]在点和多项式之间交替迭代。

1. 选择一个参考点组$a \le x_0 < x_1 < \dots < x_{n + 1} \le b$，例如把$T_{n + 1}$的$n + 2$个极值点映射到$[a, b]$。
2. 解线性方程组$p(x_i) + (-1)^{i} E = f(x_i)$、$i = 0, \dots, n + 1$，求出 $p$的$n + 1$个系数以及共同误差$E$。
3. 在相邻参考点之间求$f - p$的零点，并在它们所定义的每一个$n + 2$区间内找出$\lvert f - p \rvert$最大的一点。这些点构成新的参考点。
4. 当$\lVert f - p \rVert_\infty - \lvert E \rvert$相比$\lVert f - p \rVert_\infty$很小时停止；否则返回步骤2。

第2步的系统是非奇异的：如果$p(x_i) + (-1)^{i} E = 0$对所有$i$成立，且$E \ne 0$，则$p$在$n + 2$点处符号交替，因此有$n + 1$个零点，所以$p = 0$，进而$E = 0$。第2步之后，$f - p$在参考点处取交替值$(-1)^{i} E$，因此@prop:bap-de-la-vallee-poussin给出
$$ \lvert E \rvert \le E_n(f) \le \lVert f - p \rVert_\infty $$ {#eq:bap-remez-bracket}
在每一步中。该算法能验证自身的精度。当$f$二阶可微时，只要参考点接近最优参考点，算法就以二次速度收敛[@trefethen2019第10章]。

Go函数按以下步骤执行。它在$[a, b]$上对 $p$ 使用切比雪夫基，用二分法求零点，用采样和黄金分割搜索求极值点：

```go file=examples/C1/approx/remez.go region=remez
for it := 0; it < steps; it++ {
    // solve p(x_i) + (-1)^i E = f(x_i), i = 0, ..., n+1, for p and E
    A := make([][]float64, m)
    r := make([]float64, m)
    for i, x := range ref {
        A[i] = append(ChebyshevT(n, s(x)), float64(1-2*(i%2)))
        r[i] = f(x)
    }
    sol := solve(A, r)
    c, lev = sol[:n+1], sol[n+1]
    e := func(x float64) float64 { return f(x) - Clenshaw(c, s(x)) }
    // e changes sign between neighbouring points of the reference: one zero in each gap
    z := []float64{a}
    for i := 0; i+1 < m; i++ {
        z = append(z, bisect(e, ref[i], ref[i+1]))
    }
    z = append(z, b)
    // the new reference: the point of largest |e| between neighbouring zeros
    maxErr = 0
    for i := range ref {
        ref[i] = argmaxAbs(e, z[i], z[i+1])
        maxErr = math.Max(maxErr, math.Abs(e(ref[i])))
    }
    if maxErr-math.Abs(lev) <= rel*maxErr {
        break
    }
}
```

@fig:bap-remez显示了用雷梅斯算法对$f(x) = \sqrt{x + 1}$在$[-1, 1]$上求$n = 4$次逼近的三个步骤。平方根在$-1$处斜率无穷大，因此第一个误差在那里的误差值很不均等。区间@eq:bap-remez-bracket分别为$[0.0224, 0.0798]$、$[0.04808, 0.05407]$和$[0.04904, 0.04907]$，计算结束时$E_4 = 0.049059$。

::: figure fig:bap-remez {fig=c1-bap-remez width=0.95}
对$\sqrt{x + 1}$在$[-1, 1]$上求4次逼近的雷梅斯算法三步，从$T_5$的极值点出发。每个面板显示误差$f - p$（强调色）、均等误差$\pm \lvert E \rvert$（虚线）和参考点（圆点）。(a)$\lvert E \rvert = 0.0224$，最大误差$0.0798$。(b)$0.04808$与$0.05407$的关系。(c)$0.04904$与$0.04907$的关系。
:::

::: pitfall pit:bap-levelled
每一步的均等误差$E$是$E_n(f)$的下界，而不是该步多项式的误差。应报告区间@eq:bap-remez-bracket，并记住：区间上限的准确度取决于第3步中寻找最大误差的搜索。如果粗搜索漏掉了峰值，就会得到错误的区间。
:::

::: check chk:bap-minimax
1. 证明$f \in C[a, b]$的最佳常数近似为$(\max f + \min f)/2$。
2. 在$[0, 1]$上，$f$的某条直线的误差在$0$、$0.5$、$1$处分别取$0.1$、$-0.12$、$0.09$。这对$E_1(f)$说明了什么？
3. 为何雷梅斯算法需要$n + 2$个参考点，而不是$n + 1$个？
:::
