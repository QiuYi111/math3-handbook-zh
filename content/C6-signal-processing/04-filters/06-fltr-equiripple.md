---
title: 使最大误差最小
---

I型滤波器的幅度是关于$x = \cos \omega$的多项式。一个次数为$K$的多项式能在一段区间上逼近$1$，在另一段区间上逼近$0$到什么程度？

## 在紧集上的交替现象

C1证明过：在单个区间上，最佳多项式的误差正负交替（@thm:bap-equioscillation）。这对每个紧集都成立，并且对加权情形也成立。

设$r \ge 1$，设$X \subset \mathbb{R}$为紧集且至少包含$r + 1$个点。设$f$和$W$为$X$上的实值连续函数，且$W > 0$。对次数不超过$r - 1$的多项式$p$，它有$r$个系数，令
$$ e(x) = W(x) \big( f(x) - p(x) \big), \qquad \lVert e \rVert = \max_{x \in X} \lvert e(x) \rvert , \qquad E = \min_p \lVert e \rVert . $$ {#eq:fltr-error}
最小值的存在性由@thm:bap-existence给出，该结论适用于$X$上的连续函数，所用范数为$\max_X W \lvert g \rvert$。若$e(x_0), \dots, e(x_r)$的绝对值都等于$\lVert e \rVert$且符号交替，就称$e$在$X$的点$x_0 < x_1 < \dots < x_r$处*交替*。若在$X$上$e = 0$，则任取$r + 1$个点都算。

::: proposition prop:fltr-lower-bound (下界) {lean="none: Mathlib has no de la Vallee Poussin bound for the error of a best polynomial approximation with alternating signs on a compact set"}
设$p$的次数至多为$r - 1$，$e(x_0), \dots, e(x_r)$非零，且在$X$的点$x_0 < \dots < x_r$处符号交替。则$\min_i \lvert e(x_i) \rvert \le E$。
:::

这是@prop:bap-de-la-vallee-poussin的推广，你将在@exr:fltr-lower-bound中证明它。这些点可以位于$X$的不同区间内，因为多项式在间隙中也有定义。

::: theorem thm:fltr-alternation (紧集上的交替定理) {lean="none: Mathlib has no Chebyshev alternation theorem for best uniform approximation by polynomials on a compact set with a weight"}
设$r$、$X$、$f$和$W$如上。次数不超过$r - 1$的多项式$p$具有最小误差$\lVert e \rVert = E$，当且仅当$e$在$X$的$r + 1$个点上交替。这样的多项式恰好有一个。
:::

这是**紧集上的交替定理**。

::: proof
*交替是充分的。* 若$e = 0$，则$E = 0$，且$p$最优。否则，由@prop:fltr-lower-bound得$\lVert e \rVert = \min_i \lvert e(x_i) \rvert \le E$，而由定义有$E \le \lVert e \rVert$。

*交替是必要的。* 设$p$为最优。若$E = 0$，则无需证明；因此设$E > 0$。集合$X_+ = \{ e = E \}$和$X_- = \{ e = -E \}$紧且不相交，且至少有一个非空。从左到右扫描$X_+ \cup X_-$，把它分成若干段，符号改变处开始新的一段。两个集合的距离为正，因此段数$k$有限。若$k \ge r + 1$，则从$r + 1$个连续段中各取一点，就得到交替。

假设$k \le r$。选取数$z_1 < \dots < z_{k-1}$，使每个数都严格位于两个相邻段之间。多项式
$$ q(x) = \pm (z_1 - x)(z_2 - x) \cdots (z_{k-1} - x) $$
的次数为$k - 1 \le r - 1$。它恰好在各段之间变号，因此取合适符号后，在$X_+ \cup X_-$上有$e(x)\, q(x) > 0$。我们证明当$\varepsilon > 0$很小时，$p + \varepsilon q$比$p$更好。其误差为$e - \varepsilon W q$。

集合$X_0 = \{ x \in X : e(x)\, q(x) \le 0 \}$是紧集，在其上$\lvert e \rvert < E$。因此，在$X_0$上有$\lvert e \rvert \le E'$，其中某个$E' < E$。取$\varepsilon$足够小，使$\varepsilon W \lvert q \rvert < E - E'$在$X$上成立。于是在$X_0$上有$\lvert e - \varepsilon W q \rvert < E$。在$X$的其他点上，$e$和$\varepsilon W q$同号且不为$0$。所以
$$ \lvert e - \varepsilon W q \rvert < \max( \lvert e \rvert, \varepsilon W \lvert q \rvert ) \le E . $$
因此在紧集$X$上处处有$\lvert e - \varepsilon Wq \rvert < E$，且其最大值小于$E$。这与$p$的选择矛盾。

*唯一性。* 设$p_1$和$p_2$都最优，误差分别为$e_1$和$e_2$。平均值$\frac12 (p_1 + p_2)$的误差为$\frac12 (e_1 + e_2)$，所以它也最优。在它的$r + 1$个交替点上，$\frac12 (e_1 + e_2) = \pm E$。因为$\lvert e_1 \rvert, \lvert e_2 \rvert \le E$，两者都等于$\pm E$且同号，所以在$r + 1$个点上有$p_1 = p_2$。次数不超过$r - 1$的非零多项式最多有$r - 1$个零点，因此$p_1 = p_2$。若$E = 0$，则在$X$上有$p_1 = f = p_2$，同样的计数仍然适用。
:::

::: example ex:fltr-two-intervals (三抽头滤波器)
取频带$[0, \frac{\pi}{3}]$和$[\frac{2\pi}{3}, \pi]$，且$W = 1$。在变量$x$中，有$X = [-1, -\frac12] \cup [\frac12, 1]$：左边$f = 0$，右边$f = 1$。对于$p(x) = \frac12 + ax$，在$1$和$\frac12$处的误差分别为$\frac12 - a$和$\frac12 - \frac a2$。当$a = \frac23$时，它们大小相等、符号相反。误差$e = f - p$在每个区间上是线性的，因此在端点处最大：

| $x$ | $-1$ | $-\frac12$ | $\frac12$ | $1$ |
| --- | --- | --- | --- | --- |
| $f(x)$ | $0$ | $0$ | $1$ | $1$ |
| $p(x)$ | $-\frac16$ | $\frac16$ | $\frac56$ | $\frac76$ |
| $e(x)$ | $\frac16$ | $-\frac16$ | $\frac16$ | $-\frac16$ |

误差在四个点上交替。次数为1意味着$r = 2$，三个点就够了。因此$p$是一次最佳多项式，也是二次最佳多项式。由@eq:fltr-type-one，抽头为$(\frac13, \frac12, \frac13)$。截止的理想滤波器$(\frac1\pi, \frac12, \frac1\pi)$误差更大，为$\frac12 - \frac1\pi = 0.182$。
:::

对于低通滤波器，$X = [-1, \cos \omega_s] \cup [\cos \omega_p, 1]$，$r = K + 1$。最佳误差至少有$K + 2$个等高的极值点。这样的滤波器称为**等波纹滤波器**。在每个频带上取常权，就确定了两个误差之比：通带取$W = 1$，阻带取$W = \frac{\delta_p}{\delta_s}$，则最大误差之比为$\delta_p : \delta_s$。

## 交换法

C1中的Remez算法寻找交替点。我们在频带内由许多频率组成的有限集$X$上运行它。这个集合是紧集，因此@thm:fltr-alternation适用。

::: algorithm alg:fltr-exchange (交换法)
**输入：** 有限集$X$，其上的值$f(x)$和$W(x)$，以及系数个数$r$。

1. 在$X$中选取$r + 1$个点$x_0 < \dots < x_r$，作为参考点
2. 求次数至多为$r - 1$的多项式$p$和数$\delta$，使$W(x_i) \big( f(x_i) - p(x_i) \big) = (-1)^i \delta$对$i = 0, \dots, r$成立
3. 在$X$上计算$e = W(f - p)$；若$\lVert e \rVert = \lvert \delta \rvert$在容差范围内成立，则停止
4. 保留$X$中满足$\lvert e \rvert \ge \lvert \delta \rvert$的点。把$e$同号的相邻点并成一段，并从每段中取$\lvert e \rvert$最大的点
5. 当剩下的点超过$r + 1$个时，去掉首点或末点中$\lvert e \rvert$较小者；用剩下的点回到步骤2

**输出：**$p$以及误差水平$\lvert \delta \rvert$。
:::

第2步中取$\mu_i = \prod_{j \ne i} \frac{1}{x_i - x_j}$。由$x_0, \dots, x_r$处的拉格朗日插值公式知，$\sum_i \mu_i\, p(x_i)$是$x^r$的系数，因此对次数不超过$r - 1$的多项式，它等于$0$。这使方程中不再出现$p$：
$$ \delta = \frac{\sum_i \mu_i\, f(x_i)}{\sum_i (-1)^i \mu_i / W(x_i)} . $$ {#eq:fltr-level}
$\mu_i$的符号交替，因此分母各项同号，且不为$0$。于是由插值可得$p$。

```go file=examples/C6/filters/exchange.go region=level
m := len(idx)
mu, y := make([]float64, m), make([]float64, m)
num, den, s := 0.0, 0.0, 1.0
for i, a := range idx {
    mu[i] = 1
    for j, b := range idx {
        if j != i {
            mu[i] /= 2 * (x[a] - x[b])
        }
    }
    num += mu[i] * f[a]
    den += mu[i] * s / v[a]
    s = -s
}
d = num / den
```

因子$2$使$\mu_i$保持在合适的范围内，并在$\delta$中约去。切片`v`带有权值。

**方法为何终止。** 设$\delta \ne 0$，并假设第3步不停止。旧的参考点满足$\lvert e \rvert = \lvert \delta \rvert$且符号交替。因此至少有$r + 1$段，第5步结束后剩下$r + 1$个点$x_i'$，其符号交替。其中一点满足$\lvert e(x_i') \rvert = \lVert e \rVert > \lvert \delta \rvert$，因为只要端点处有更小的值，最大值就不会被舍去。设$\delta'$为新的水平，$\mu_i'$为新的乘积。在@eq:fltr-level中，可用$f - p$代替$f$，分子中的和不变。所以
$$ \lvert \delta' \rvert = \frac{\sum_i \lvert \mu_i' \rvert\, \lvert e(x_i') \rvert / W(x_i')}{\sum_i \lvert \mu_i' \rvert / W(x_i')} . $$ {#eq:fltr-level-grows}
这是若干数的加权平均，这些数都至少为$\lvert \delta \rvert$，且其中有一个更大。水平在每一步都增大，因此不会回到同一参考点。有限集的参考点有限，所以方法终止。最后$e$在参考点上交替，由@thm:fltr-alternation，$p$是$X$上的最佳多项式。若第一个参考点给出$\delta = 0$，就换一个参考点。

集合$X$是这些带状区域的一部分。因此$\lvert \delta \rvert$是整个带状区域上最小误差的下界，而$p$在整个带状区域上的最大误差是上界。

::: example ex:fltr-equiripple (33 个和 67 个水龙头)
对于频带为@ex:fltr-kaiser且具有33个抽头的系统，我们有$K = 16$和$r = 17$。经过几步迭代后，电平变为$0.02128$，即$-33.44$dB。误差有18个交替的极值（@fig:fltr-equiripple）。其中四个极值位于频带的端点处。

这些频带关于$\frac{\pi}{2}$对称。因此，当$p(x)$成立时，$1 - p(-x)$也是最佳多项式，由唯一性可得$p(x) + p(-x) = 1$。$p$的所有偶次幂（除常数项$\frac12$外）都为零，系数$a_{16}$也为零。两个端点抽头都是$0$，31个抽头时也是如此。

使用67个抽头时，电平为$-60.99$dB，足以满足我们的规格要求。奇数65和63给出$-58.01$dB。
:::

::: figure fig:fltr-equiripple {fig=c6-fltr-equiripple width=1}
33个抽头的最佳滤波器，用于频率区间至$0.45\pi$及从$0.55\pi$的带通部分。（a）幅度响应。（b）通带中的误差$1 - A$和阻带中的误差$-A$。所有18个极值的高度均为$0.0213$。
:::

::: example ex:fltr-three-methods (三种方法，同一规格)
我们只计算奇数个抽头。对于60分贝，交换法需要67个抽头，窗函数法需要75个抽头，最小二乘法需要83个抽头（@fig:fltr-lengths）。根据@thm:fltr-alternation，不存在65个抽头的类型I滤波器可以实现这一目标。

对于电话，凯泽的经验公式给出40 dB需要99个抽头，而交换法需要87个。其延迟为$43$个采样点，即$5.4$毫秒。
:::

::: figure fig:fltr-lengths {fig=c6-fltr-lengths width=0.72}
三种设计在$0.45\pi$以下和$0.55\pi$以上的频带上的衰减，随抽头数的变化。每种窗的形状按凯泽的经验公式由其长度确定。细线表示60 dB。
:::

::: check chk:fltr-equiripple
1. 在$W = 1$条件下，求$f(x) = x$在$X = [0, 1] \cup [2, 3]$上的最佳常数。误差在何处交替？
2. 一个滤波器在$K = 3$下的加权误差，在$X$的五个递增点上取值为$0.2, -0.1, 0.3, -0.2, 0.15$。那么最小误差$E$是什么？
3. 为什么@thm:fltr-alternation需要$X$至少有$r + 1$个点这一条件？
:::
