---
title: 高斯求积法
---

一个具有$n$个节点的插值规则，其精度至少为$n - 1$，无论节点如何选取。牛顿-柯特斯规则固定节点，仅选择权重。如果节点也可以自由选取，则共有$2n$个数量需要确定，人们有望在$2n$个单项式上达到精确性$1, x, \dots, x^{2n - 1}$。对于$n = 1$上的$[-1, 1]$，中点法则$2 f(0)$对$1$和$x$是精确的。对于$n = 2$，方程$w_1 + w_2 = 2$、$w_1 x_1 + w_2 x_2 = 0$、$w_1 x_1^{2} + w_2 x_2^{2} = \frac{2}{3}$、$w_1 x_1^{3} + w_2 x_2^{3} = 0$的解为$w_1 = w_2 = 1$、$x_{1,2} = \mp 1/\sqrt{3}$。高斯于1814年发现，节点总是某个正交多项式的零点。

## 规则

设$\omega \ge 0$≥0 是$[a, b]$上的权函数，满足$\int_a^b \omega > 0$，并设$I(f) = \int_a^b \omega f$；$w_j$是这套求积公式的权重。内积$\langle f, g \rangle = \int_a^b \omega f g$给出@def:bap-orthogonal-polynomials的首一正交多项式$p_0, p_1, \dots$。由@prop:bap-zeros-real知，$p_n$的零点都是实数、互不相同，且都位于$(a, b)$内。

::: definition def:qdr-gauss (高斯公式)
权函数为$\omega$、有$n$个节点的高斯公式，是节点$x_1, \dots, x_n$取为$p_n$的零点的插值型公式（@prop:qdr-interpolatory）。**高斯求积**就是用高斯公式做积分。对$[-1, 1]$上$\omega = 1$的情形，若$p_n$是勒让德多项式$P_n$的倍数，就称为高斯-勒让德求积。
:::

::: lean def:qdr-gauss
:::

::: theorem thm:qdr-gauss-exact (高斯公式的精确性)
具有$n$个节点的高斯法则对次数不超过$2n - 1$的每一个多项式都精确成立。
:::

::: proof
设$\deg q \le 2n - 1$。除以$p_n$，得$q = s \, p_n + r$，其中$\deg s \le n - 1$，$\deg r \le n - 1$。于是$\int \omega s p_n = \langle s, p_n \rangle = 0$，因为$p_n$与所有次数更低的多项式正交，所以$I(q) = I(r)$。在节点处$p_n(x_j) = 0$，所以$Q_n(q) = Q_n(r)$。该公式是以$n$个节点构成的插值型公式，因此对$r$精确，于是$Q_n(q) = Q_n(r) = I(r) = I(q)$。
:::

::: lean thm:qdr-gauss-exact
:::

不存在有$n$个节点、对所有次数为$2n$的多项式都精确的公式：把它用于$\prod_j (x - x_j)^{2}$，但@exr:qdr-no-degree-2n并不成立。因此高斯公式的次数最高。

::: proposition prop:qdr-gauss-weights-positive (正权重)
高斯公式的权重都是正的，且$\sum_j w_j = \int_a^b \omega$。
:::

::: proof
多项式$\ell_j^{2}$的次数为$2n - 2$，公式对它精确，因此$\int \omega \ell_j^{2} = \sum_i w_i \ell_j(x_i)^{2} = w_j$。左边为正，因为$\ell_j^{2} \ge 0$，且在任何区间上不恒为零。右边是公式作用于$f = 1$的结果。
:::

::: lean prop:qdr-gauss-weights-positive
:::

所以$\sum_j \lvert w_j \rvert = \int \omega$，与@sec:qdr-interpolatory中的牛顿-柯特斯公式不同，高斯公式不会放大$f$值中的误差。对$n = 3$的高斯-勒让德公式，节点是$0, \pm \sqrt{3/5}$，权重是$\frac{8}{9}, \frac{5}{9}, \frac{5}{9}$。对$\int_{-1}^{1} e^{x}$，$n = 2$和$3$时的公式误差分别为$7.7 \cdot 10^{-3}$和$6.5 \cdot 10^{-5}$；用三个值的辛普森公式误差为$1.2 \cdot 10^{-2}$。

第二个例子：对$[-1, 1]$上的$\omega(x) = (1 - x^{2})^{-1/2}$，正交多项式是@def:bap-chebyshev-t所述的切比雪夫多项式$T_n$。节点是$\cos((2j - 1)\pi/(2n))$，所有权重都等于$\pi/n$。作代换$x = \cos \theta$后，这个高斯-切比雪夫公式就是$\int_0^\pi F(\theta) \, d\theta$的中点法则。

## 误差与收敛

::: theorem thm:qdr-gauss-error (高斯公式误差) {lean="none: the proof needs Hermite interpolation and its error, which Mathlib does not have"}
设$f \in C^{2n}[a, b]$，$\ell(x) = \prod_{j = 1}^{n} (x - x_j)$。则存在$\xi \in [a, b]$，使
$$ I(f) - Q_n(f) = \frac{f^{(2n)}(\xi)}{(2n)!} \int_a^b \omega(x) \, \ell(x)^{2} \, dx . $$ {#eq:qdr-gauss-error}
:::

::: proof
设$H$是次数不超过$2n - 1$、满足$H(x_j) = f(x_j)$和$H'(x_j) = f'(x_j)$的 Hermite 插值多项式（见@thm:itp-hermite）。公式只用到节点处的函数值，所以$Q_n(f) = Q_n(H)$；由@thm:qdr-gauss-exact得$Q_n(H) = I(H)$。因此$I(f) - Q_n(f) = \int \omega (f - H)$。由@eq:itp-hermite-error，把$n + 1$换成$n$个节点，得$f(x) - H(x) = g(x) \ell(x)^{2}$，其中$g(x) = f^{(2n)}(\xi_x)/(2n)!$。所以$g$介于$m = \min f^{(2n)}/(2n)!$和$M = \max f^{(2n)}/(2n)!$之间。因为$\omega \ell^{2} \ge 0$，误差介于$m \int \omega \ell^{2}$和$M \int \omega \ell^{2}$之间。对连续的$f^{(2n)}$用介值定理，存在某个$\xi$，使误差等于$f^{(2n)}(\xi)/(2n)! \cdot \int \omega \ell^{2}$。
:::

对高斯-勒让德公式，$\int_{-1}^{1} \ell^{2} = \frac{2^{2n + 1} (n!)^{4}}{(2n + 1) ((2n)!)^{2}}$[@davis1984]，当$n = 1$时它是$\frac{2}{3}$，当$n = 2$时它是$\frac{8}{45}$。所以两点公式的误差是$f^{(4)}(\xi)/135$，小于辛普森公式的$f^{(4)}(\xi)/90$，而且少用了一个函数值。

误差公式需要$2n$阶导数。正性条件则无需任何导数即可保证收敛。

::: theorem thm:qdr-gauss-convergence (高斯公式的收敛性) {lean="none: the proof needs the best uniform approximation by polynomials, which Mathlib does not have"}
设$[a, b]$有界，且$f$在其上连续。则
$$ \lvert I(f) - Q_n(f) \rvert \le 2 \Bigl( \int_a^b \omega \Bigr) E_{2n - 1}(f) , $$ {#eq:qdr-gauss-convergence}
其中$E_{2n - 1}(f)$是次数不超过$2n - 1$的多项式对函数的最佳一致逼近误差。因此当$n \to \infty$时$Q_n(f) \to I(f)$。
:::

::: proof
设$q$是次数不超过$2n - 1$的最佳逼近多项式。由@thm:qdr-gauss-exact，$I(f) - Q_n(f) = I(f - q) - Q_n(f - q)$。这里$\lvert I(f - q) \rvert \le \int \omega \cdot E_{2n - 1}(f)$，$\lvert Q_n(f - q) \rvert \le \sum_j w_j E_{2n - 1}(f) = \int \omega \cdot E_{2n - 1}(f)$，后者由@prop:qdr-gauss-weights-positive得到。由魏尔斯特拉斯逼近定理，$E_{2n - 1}(f) \to 0$。
:::

第四章之后，就得到了收敛速率。若$f$在伯恩斯坦椭圆$E_\rho$内部解析，且满足$\lvert f \rvert \le M$，则@thm:bap-analytic-decay以$2M \rho^{1 - 2n}/(\rho - 1)$为界限制了$E_{2n - 1}(f)$，因此高斯-勒让德法的误差最多为$8 M \rho^{1 - 2n}/(\rho - 1)$。指数$2n$是度数$2n - 1$的奖励。对于$1/(1 + 16x^{2})$，其极点位于$\pm i/4$和$\rho = 1.28$，每增加一个节点，误差约下降$\rho^{2} = 1.64$。

## 计算节点和权重

@fig:qdr-gauss-nodes展示了$n = 2$到$10$的高斯-勒让德节点。它们靠近两端分布，类似于切比雪夫点。

::: figure fig:qdr-gauss-nodes {fig=c1-qdr-gauss-nodes width=0.95}
$[-1, 1]$上高斯-勒让德公式的节点，$n = 2$（上）到$n = 10$（下），$n = 5$用重音标出。相邻公式的节点相互交错，并向$\pm 1$聚集，那里的间距约为$n^{-2}$量级。
:::

对于几百个节点，牛顿法在$P_n$上很简单且很快。Go函数从$\cos(\pi(i + \frac{3}{4})/(n + \frac{1}{2}))$开始，即第$i$个零点的近似值，通过递推关系@eq:bap-legendre计算$P_n$，并从$P_n'(z) = n(z P_n(z) - P_{n - 1}(z))/(z^{2} - 1)$得到$P_n'$。权重为$w_i = 2/((1 - x_i^{2}) P_n'(x_i)^{2})$[@davis1984]。

```go file=examples/C1/quad/quad.go region=gauss-legendre
x, w = make([]float64, n), make([]float64, n)
for i := 0; i < (n+1)/2; i++ {
    z := math.Cos(math.Pi * (float64(i) + 0.75) / (float64(n) + 0.5))
    var dp float64
    for it := 0; it < 100; it++ {
        p0, p1 := 1.0, z // P_0 and P_1 at z
        for k := 1; k < n; k++ {
            p0, p1 = p1, (float64(2*k+1)*z*p1-float64(k)*p0)/float64(k+1)
        }
        dp = float64(n) * (z*p1 - p0) / (z*z - 1) // P_n'(z) from P_n and P_(n-1)
        dz := p1 / dp
        z -= dz
        if math.Abs(dz) < 1e-16 {
            break
        }
    }
    p0, p1 := 1.0, z // evaluate once more at the final z for the weight
    for k := 1; k < n; k++ {
        p0, p1 = p1, (float64(2*k+1)*z*p1-float64(k)*p0)/float64(k+1)
    }
    dp = float64(n) * (z*p1 - p0) / (z*z - 1)
    x[i], x[n-1-i] = z, -z
    w[i] = 2 / ((1 - z*z) * dp * dp)
    w[n-1-i] = w[i]
}
return x, w
```

Go 测试将$n = 5$的节点与表格比对，精确到$10^{-15}$。对于一般权重，三项递推给出更简洁的方法。

::: proposition prop:qdr-golub-welsch (戈卢布-韦尔施) {lean="none: Mathlib has no orthogonal polynomials for a general weight and no Gauss rules"}
设首一正交多项式满足@eq:bap-three-term，其系数为$\alpha_k$和$\beta_k > 0$，令$J_n$为对角线元素为$\alpha_0, \dots, \alpha_{n - 1}$、非对角线元素为$\sqrt{\beta_1}, \dots, \sqrt{\beta_{n - 1}}$的对称三对角矩阵。则具有$n$个节点的高斯求积公式中的节点是$J_n$的特征值。若$v^{(j)}$是$x_j$的单位特征向量，则权重为$w_j = \bigl( \int \omega \bigr) (v^{(j)}_1)^{2}$。
:::

::: proof
我们证明节点的结论；@exr:qdr-golub-welsch-weights证明了权重。设$\pi_k = p_k/\lVert p_k \rVert$为正交多项式。由@eq:bap-three-term和$\lVert p_k \rVert^{2} = \beta_k \lVert p_{k - 1} \rVert^{2}$得，
$$ x \pi_k(x) = \sqrt{\beta_{k + 1}} \, \pi_{k + 1}(x) + \alpha_k \pi_k(x) + \sqrt{\beta_k} \, \pi_{k - 1}(x) , $$
带有$\pi_{-1} = 0$。对于$k = 0, \dots, n - 1$，这些方程表示$x \pi(x) = J_n \pi(x) + \sqrt{\beta_n} \, \pi_n(x) e_n$，其中$\pi(x) = (\pi_0(x), \dots, \pi_{n - 1}(x))^{T}$。在$\pi_n$的零点$x_j$处，最后一项消失，且$J_n \pi(x_j) = x_j \pi(x_j)$。向量$\pi(x_j)$不为零，因为它的第一个分量是常数$\pi_0 \ne 0$。因此，每一个$n$个不同的节点都是$n \times n$矩阵$J_n$的特征值，而且这些就是该矩阵的所有特征值。
:::

对勒让德多项式，$\alpha_k = 0$且$\beta_k = k^{2}/(4k^{2} - 1)$；当$n = 2$时，矩阵的元素为$0$和$1/\sqrt{3}$，其特征值为$\pm 1/\sqrt{3}$。用第九章的方法求解对称三对角特征值问题需要$O(n^{2})$次运算，而且该方法适用于任何递推关系已知的权重。

收敛定理的一个反例：$f(x) = x^{-1/2} \cos x$在$[0, 1]$上于0点不连续，且高斯-勒让德方法仅收敛到$1/n$（@fig:qdr-singular）。代入$x = t^{2}$得$\int_0^1 2 \cos t^{2} \, dt$，然后8个节点可达到14位数字。

::: figure fig:qdr-singular {fig=c1-qdr-singular width=0.95}
高斯-勒让德法在$n$个节点上对$\int_0^1 x^{-1/2} \cos x \, dx = 1.8090484758$（黑色）的积分误差呈$1/n$趋势，从$0.35$处的$n = 2$降至$6.8 \cdot 10^{-3}$处的$n = 128$。经过代换$x = t^{2}$后，同一积分变为$\int_0^1 2 \cos t^{2} \, dt$（带撇），其误差为$4.4 \cdot 10^{-14}$，出现在$n = 8$处。
:::

::: pitfall pit:qdr-gauss-not-nested
高斯求积法则中，$n$和$2n$节点的点除了可能在0处外没有公共点。一个通过比较$Q_n$和$Q_{2n}$来估计误差的程序会舍去第一个法则的$n$值。嵌套族，例如具有@sec:qdr-adaptive个节点的高斯-克隆罗德法则或具有@sec:qdr-clenshaw-curtis个节点的克莱恩-库尔茨法则，会重复使用这些值。
:::

::: check chk:qdr-gauss
1. 将高斯-勒让德公式从 $[-1, 1]$ 转换到 $[a, b]$：节点和权重是什么？
2. 为何高斯求积的节点必须位于$(a, b)$内部？这又对$f(x) = x^{-1/2} \cos x$有何影响？
3. 求勒让德多项式对应的雅可比矩阵的特征值，使用$n = 3$、$\beta_1 = \frac{1}{3}$和$\beta_2 = \frac{4}{15}$。
:::
