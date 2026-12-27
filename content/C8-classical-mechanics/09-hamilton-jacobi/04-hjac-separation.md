---
title: 分离变量法
---

对于一维问题，一个积分就能解哈密顿-雅可比方程。自由度更多时，没有通用方法。但对某些系统，在适当选取的坐标下，方程会分裂成$n$个单变量问题[@landau1976, §48]。

## 基本想法

我们寻找形如$S(q, P) = S_1(q^1, P) + \dots + S_n(q^n, P)$的解。这就是**加法分离变量法**。每个$S_j$只依赖于一个位置，但可以依赖于所有参数$P$。于是$p_j = \partial S/\partial q^j$是它自身的位置和参数的函数$w_j(q^j, P)$。

::: proposition prop:hjac-separation (分离)
设$I_1, \dots, I_n$为开区间，$V \subseteq \mathbb{R}^n$为开集。设$w_j(q^j, P)$在$I_j \times V$上光滑，$K$在$V$上光滑，并且
$$ H\bigl( q, w_1(q^1, P), \dots, w_n(q^n, P) \bigr) = K(P) , \qquad \det\Bigl( \frac{\partial w_i}{\partial P_j} \Bigr) \ne 0 $$ {#eq:hjac-separated}
对所有$q \in I_1 \times \dots \times I_n$和$P \in V$成立。选取$c_j \in I_j$。于是
$$ S(q, P) = \sum_{j = 1}^n\int_{c_j}^{q^j}w_j(s, P)\,ds $$ {#eq:hjac-quadratures}
是定常方程的完全积分。这样的函数$w_j$在局部存在，有两种情况。

1. $H$是一个链：$H = H_1$，其中$H_j = H_j(q^j, p_j, H_{j + 1})$（对$j < n$和$H_n = H_n(q^n, p_n)$），并且所考虑的点处所有偏导数$\partial H_j/\partial p_j$都不等于$0$。参数是$H_j$在$P_j$处的取值，以及$K = P_1$。
2. $n = 2$和$H = (A_1 + A_2)/(B_1 + B_2)$，其中函数为$A_j(q^j, p_j)$和$B_j(q^j)$，并且在所考虑的点处满足$B_1 + B_2 \ne 0$和$\partial A_j/\partial p_j \ne 0$。参数为$E$、常数$\beta$，以及满足以下方程的$w_1$、$w_2$：
$$ A_1(q^1, w_1) - E\,B_1(q^1) = \beta , \qquad A_2(q^2, w_2) - E\,B_2(q^2) = -\beta . $$ {#eq:hjac-quotient}
:::

::: proof
由微积分基本定理$\partial S/\partial q^j = w_j$，且$S$是光滑的。因此@eq:hjac-separated给出@eq:hjac-kp，函数$S$的混合偏导数矩阵为$(\partial w_i/\partial P_j)$。

*情形1.* 由@thm:implicit-function，方程$H_n(q^n, w_n) = P_n$有光滑解$w_n(q^n, P_n)$。同样地，$H_j(q^j, w_j, P_{j + 1}) = P_j$给出$w_j(q^j, P_j, P_{j + 1})$。在$p_i = w_i$对所有$i$成立的条件下，我们得到对所有$j$有$H_j = P_j$，以及$H = P_1$。矩阵$(\partial w_i/\partial P_j)$是上三角矩阵，其对角线元素为$1/(\partial H_j/\partial p_j) \ne 0$。

*情形2.* 由同一定理，函数$w_j$存在。把方程@eq:hjac-quotient相加得$A_1 + A_2 = E(B_1 + B_2)$，因此$H = E$。当$a_j = \partial A_j/\partial p_j$时，矩阵的两行分别为$(B_1/a_1, 1/a_1)$和$(B_2/a_2, -1/a_2)$。其行列式为$-(B_1 + B_2)/(a_1a_2) \ne 0$。
:::

::: lean prop:hjac-separation
:::

一个不出现在$H$中的坐标$q^j$立刻分离：$w_j = P_j$是常数。该命题给出的是充分条件，并非判别方法。在$\mathbb{R}^n$中的自由粒子以及多个振子之和，在直角坐标下都可分离。

## 中心场

::: example ex:hjac-central (极坐标中的中心场)
在运动平面内，质量为$m$、势能为$U(r)$的质点满足
$$ H = \frac1{2m}\Bigl( p_r^2 + \frac{p_\theta^2}{r^2} \Bigr) + U(r) , \qquad p_r = mr' , \quad p_\theta = mr^2\theta' . $$
这是一个链，其中$H_2 = p_\theta$。因此$w_\theta = M$是角动量，并且
$$ w_r = \pm\sqrt{2m(E - U(r)) - \frac{M^2}{r^2}} , \qquad S = M\theta + \int w_r\,dr . $$ {#eq:hjac-central}
根号下是$2m(E - U_{\mathrm{eff}}(r))$，其中有效势为（@def:nwtn-effective-potential）。当$r$增大时，$w_r > 0$，并且由@eq:hjac-jacobi-stationary，在$P = (E, M)$和$K = E$下得到
$$ \int\frac{m\,dr}{w_r} = t + \text{const} , \qquad \theta - \int\frac{M\,dr}{r^2w_r} = \text{const} . $$ {#eq:hjac-central-motion}
:::

@fig:hjac-separation画出了@ex:nwtn-running-elements的运行轨道的两个动量，其中$m = 1$、$U = -1/r$、$E = -0.28$和$M = 1.2$。

::: figure fig:hjac-separation {fig=c8-hjac-separation width=0.95}
运行轨道的分离动量。（a）曲线$p_r^2 = 2(E + 1/r) - M^2/r^2$位于转折点$r = 1$和$r = 18/7$之间。（b）动量$p_\theta = 1.2$与$\theta$无关。
:::

## 转折点

我们希望从转折点开始对$w_r$积分。这个点依赖于参数，并且在该点$w_r = 0$。下一个引理说明这不会带来麻烦。

::: lemma lem:hjac-turning (从转折点开始)
设$g(r, P)$光滑，设$\rho(P)$光滑，且在$r = \rho(P)$处满足$g(\rho(P), P) = 0$和$\partial g/\partial r > 0$。设对$\rho(P) < r < R$有$g > 0$。则$F(r, P) = \int_{\rho(P)}^r\sqrt{g(s, P)}\,ds$对$\rho(P) < r < R$光滑，并且
$$ \frac{\partial F}{\partial P_j} = \int_{\rho(P)}^r\frac{\partial g/\partial P_j}{2\sqrt g}\,ds . $$ {#eq:hjac-turning}
:::

::: lean lem:hjac-turning
:::

这可在@exr:hjac-turning中证明。在上转折点处同样成立，只是符号相反。在$r = \rho$附近，函数$F$的表现像$(r - \rho)^{3/2}$。运动在那里转向，并以$-w_r$继续。

## 积分求解运动

对于任意$U$，计算机都能计算积分@eq:hjac-central-motion。在两端，$1/w_r$无穷大。代换
$$ r = \frac{r_{\min} + r_{\max}}2 - \frac{r_{\max} - r_{\min}}2\cos s , \qquad 0 \le s \le \pi , $$ {#eq:hjac-substitution}
去掉了这个奇性，因为$dr/ds$在两端也消失，且消失的速率与$w_r$相同。

::: algorithm alg:hjac-quadrature (中心轨道上的时间与角度)
1. 输入：$m > 0$，$U$，$E$，$M > 0$，转折点$r_{\min} < r_{\max}$满足$U_{\mathrm{eff}} = E$和$U_{\mathrm{eff}}' \ne 0$在其中两点成立，且在两点之间有$U_{\mathrm{eff}} < E$，端点$0 < s_1 \le \pi$，以及步数$N$
2. 令$t = 0$和$\theta = 0$
3. 把$[0, s_1]$分成$N$等份，每份取三个高斯点$s$，及其权重$w$
4. 对每个点：由@eq:hjac-substitution计算$r$，并计算$\dfrac{dr}{ds} = \dfrac{r_{\max} - r_{\min}}2\sin s$和$w_r = \sqrt{2m(E - U(r)) - M^2/r^2}$
5. 把$w\,\dfrac{m}{w_r}\dfrac{dr}{ds}$加到$t$上，把$w\,\dfrac{M}{r^2w_r}\dfrac{dr}{ds}$加到$\theta$上
6. 返回$t$和$\theta$，即从$r_{\min}$到$r(s_1)$的时间和角度
:::

```go file=examples/C8/hamjac/hamjac.go region=quadrature

// Quadrature returns the time and the angle along a central orbit from the
// turning point rmin to the point r(s1), for the mass m, the potential energy
// u, the energy e and the angular momentum mm. It uses n equal steps with
// three Gauss points each.
func Quadrature(m float64, u func(float64) float64, e, mm, rmin, rmax, s1 float64, n int) (t, theta float64) {
    node := [3]float64{-math.Sqrt(0.6), 0, math.Sqrt(0.6)}
    weight := [3]float64{5.0 / 9, 8.0 / 9, 5.0 / 9}
    mid, half := (rmin+rmax)/2, (rmax-rmin)/2
    step := s1 / float64(n)
    for k := 0; k < n; k++ {
        for i, x := range node {
            s := step * (float64(k) + (1+x)/2)
            w := step / 2 * weight[i]
            r := mid - half*math.Cos(s)
            dr := half * math.Sin(s)
            wr := math.Sqrt(2*m*(e-u(r)) - mm*mm/(r*r))
            t += w * m / wr * dr
            theta += w * mm / (r * r * wr) * dr
        }
    }
    return t, theta
}

```

没有高斯点落在其所在段的端点。因此，在我们用到的每个点处都有$w_r > 0$。圆轨道满足$r_{\min} = r_{\max}$，不予考虑。当$s_1 = \pi$时，结果是径向周期的一半，以及一个径向周期内角度的一半。

::: example ex:hjac-quadrature (两个轨道)
对于运行轨道，$s_1 = \pi$和$N = 20$给出$2t = 14.993321$，即@ex:nwtn-running-elements的周期，以及精确到$10^{-12}$的$2\theta = 2\pi$。对于@fig:nwtn-rosette的玫瑰线，取$U = -1/r - 0.05/r^2$、$E = -0.33$和$M = 1.2$，其转折点为$1$和$67/33$。结果为$2t = 11.718283$和$2\theta = 6.513414$。该角度比$2\pi$大$0.230229$，后者是每个径向周期中最接近点的转角。
:::

::: check chk:hjac-separation
1. 写出两个振子的参数和函数$w_j$，其中$H = \frac12(p_1^2 + p_2^2) + \frac12(\nu_1^2(q^1)^2 + \nu_2^2(q^2)^2)$。
2. 平面上的一个点有$H = \frac12(p_x^2 + p_y^2) + by$。分离变量并求出完全积分。
3. 在@prop:hjac-separation的情形1中，为什么$\partial H_j/\partial p_j$必须不等于$0$？对于中心场，在转折点处会发生什么？
:::
