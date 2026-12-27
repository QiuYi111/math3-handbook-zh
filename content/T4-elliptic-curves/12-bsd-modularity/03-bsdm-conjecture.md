---
title: 这个猜想
---

由@thm:bsdm-continuation可知，函数$L(E, s)$是整函数。第12.1节提示，秩为$r$的曲线在$s = 1$处有阶为$r$的零点。本节陈述这一猜想，并在四条曲线上检验它。

## 解析秩

::: definition def:bsdm-analytic-rank (解析秩)
设$E$是定义在$\mathbb{Q}$上的椭圆曲线。$E$的**解析秩**$r_{\mathrm{an}}$是$L(E, s)$在$s = 1$处的零点阶数：最小的$k \ge 0$使得$L^{(k)}(E, 1) \ne 0$成立。
:::

这个阶是有限的，因为$L(E, s)$不是零函数：由@prop:bsdm-convergence可知，当$s \to +\infty$时它趋于$a_1 = 1$。

根数决定$r_{\mathrm{an}}$的奇偶性。在@eq:bsdm-functional-equation中令$s = 1 + u$。它变为$\Lambda(E, 1 + u) = w(E)\,\Lambda(E, 1 - u)$，因此当$w(E) = 1$时，$\Lambda(E, 1 + u)$是$u$的偶函数；当$w(E) = -1$时则是奇函数。于是它在$u = 0$处的泰勒级数只含偶次幂或只含奇次幂。因子$(\sqrt{N}/2\pi)^s\Gamma(s)$在$s = 1$处全纯且非零，所以$\Lambda$与$L$在该处的零点阶相同。因此
$$ w(E) = (-1)^{r_{\mathrm{an}}} . $$ {#eq:bsdm-parity}
特别地，只要$w(E) = -1$，就有$L(E, 1) = 0$。对 37a 和 5077a，根数为$-1$，所以无需任何计算就有$L(E, 1) = 0$。

## 该陈述

Birch 和 Swinnerton-Dyer 最初对具有复乘的曲线提出该猜想，那时$L(E, s)$的解析延拓已经知道 [@birch1965]。今天，它对$\mathbb{Q}$上的每条曲线都有陈述。它的两部分合称为 **Birch 和 Swinnerton-Dyer 猜想**。

::: remark rem:bsdm-weak (弱形式)
对$\mathbb{Q}$上的每条椭圆曲线$E$，$E(\mathbb{Q})$的秩等于解析秩$r_{\mathrm{an}}$。
:::

强形式还需要四个量。实周期$\Omega_E$是对极小方程（@def:ctor-real-period）将$|\omega|$在$E(\mathbb{R})$上积分。调节子$R_E$是由$E(\mathbb{Q})$的生成元$P_1, \dots, P_r$（模挠元）构成的矩阵$(\tfrac12\langle P_i, P_j \rangle)$的行列式（第4章）。当$r = 0$时$R_E = 1$。Tamagawa 数$c_p$是指标$[E(\mathbb{Q}_p) : E_0(\mathbb{Q}_p)]$，其中$E_0(\mathbb{Q}_p)$是约化后为非奇异点的点所成的子群 [@silverman2009，第 VII 章]。它在好素数处为 1。最后是 Tate-Shafarevich 群 Ш$(E)$；第5章用 2-覆盖构造了它的 2-挠元。T16 用伽罗瓦上同调定义整个群。它是否有限一般未知，所以强形式假定它有限。

::: remark rem:bsdm-strong (强形式)
设$E$是定义在$\mathbb{Q}$上的椭圆曲线，其秩为$r$。则Ш$(E)$是有限的，其阶为$m$，且
$$ \frac{L^{(r)}(E, 1)}{r!} = \frac{m \cdot \Omega_E \cdot R_E \cdot \prod_{p \mid N} c_p}{(\#E(\mathbb{Q})_{\mathrm{tors}})^2} . $$ {#eq:bsdm-strong}
:::

这两种形式都只是注记，因为它们还不是定理。第12.6节列出了已证明的内容。对于第12.1节的四条曲线，每个 Tamagawa 数都是 1 [@cremona1997]。于是@eq:bsdm-strong预测$L^{(r)}(E, 1)/r! = m\,\Omega_E R_E/(\#E(\mathbb{Q})_{\mathrm{tors}})^2$，计算值给出$m$。

## 计算首项系数

欧拉乘积在$s = 1$处无用，但积分@eq:bsdm-lambda-integral能给出快速级数。在$s = 1$处，因子$(\sqrt{N}/2\pi)^s\Gamma(s)$为$A = \sqrt{N}/2\pi$，且
$$ A\,L(E, 1) = \Lambda(E, 1) = (1 + w)\int_1^\infty g(t)\,dt = (1 + w)\sum_{n \ge 1} a_n \frac{e^{-2\pi n/\sqrt{N}}}{2\pi n/\sqrt{N}} . $$
除以$A$，
$$ L(E, 1) = (1 + w)\sum_{n \ge 1} \frac{a_n}{n}e^{-2\pi n/\sqrt{N}} . $$ {#eq:bsdm-l-one}
当$N = 11$时，因子$e^{-2\pi n/\sqrt{N}}$每步减少$e^{-1.89}$，25 项就给出二十位数字。

当$w = -1$时，我们改为对@eq:bsdm-lambda-integral求导。它在$s = 1$处的导数为$2\int_1^\infty g(t)\log t\,dt$。由于$L(E, 1) = 0$，乘积法则给出$\Lambda'(E, 1) = A\,L'(E, 1)$。分部积分给出$\int_1^\infty e^{-xt}\log t\,dt = E_1(x)/x$，其中$E_1$如下，因为$\log 1 = 0$使边界项消失。所以
$$ L'(E, 1) = 2\sum_{n \ge 1} \frac{a_n}{n}E_1\Bigl(\frac{2\pi n}{\sqrt{N}}\Bigr) , \qquad E_1(x) = \int_1^\infty \frac{e^{-xt}}{t}\,dt . $$ {#eq:bsdm-l-prime}
同样的步骤对每个$r$都适用。假设当$k < r$时$w = (-1)^r$且$L^{(k)}(E, 1) = 0$。则$\Lambda^{(r)}(E, 1) = A\,L^{(r)}(E, 1)$，因为莱布尼茨法则中其余各项都含有$L$的低阶导数。对@eq:bsdm-lambda-integral求导$r$次得到$2\int_1^\infty g(t)(\log t)^r\,dt$。一次分部积分把$(\log t)^r$变为$r(\log t)^{r - 1}/(xt)$，所以
$$ \frac{L^{(r)}(E, 1)}{r!} = 2\sum_{n \ge 1}\frac{a_n}{n}G_r\Bigl(\frac{2\pi n}{\sqrt{N}}\Bigr) , \qquad G_r(x) = \frac{1}{(r - 1)!}\int_1^\infty e^{-xt}(\log t)^{r - 1}\frac{dt}{t} . $$ {#eq:bsdm-leading}
当$r = 1$时，这就是@eq:bsdm-l-prime；再加上$G_0(x) = e^{-x}$，也涵盖@eq:bsdm-l-one。

::: algorithm alg:bsdm-l-value (s = 1 处的首项系数)
输入：一个极小 Weierstrass 方程；它的导数$N$；一个阶$r \ge 0$，满足$w = (-1)^r$。
1. $M \gets \lfloor 45\sqrt{N}/2\pi \rfloor + 1$，因此 $e^{-2\pi M/\sqrt{N}} < e^{-45}$
2. 由$a_p$出发，利用@alg:bsdm-ap和@prop:bsdm-local-factor计算$a_1, \dots, a_M$。
3. $S \gets 0$
4. 对于$n = 1, \dots, M$与$a_n \ne 0$：
5. | $x \gets 2\pi n/\sqrt{N}$
6. | $S \gets S + (a_n/n)\,G_r(x)$，经变换$t = e^u$后，用辛普森法则计算$G_r(x)$
7. 返回$2S$，当$L$的零点阶至少为$r$时它等于$L^{(r)}(E, 1)/r!$
:::

换元$t = e^u$给出$G_r(x) = \frac{1}{(r - 1)!}\int_0^\infty e^{-xe^u}u^{r - 1}\,du$，被积函数光滑且衰减很快。函数`Leading`实现了该算法。

```go file=examples/T4/lseries/lvalue.go region=lvalue
// Leading returns 2 * sum of (a_n/n) G_r(2 pi n/sqrt N) over n >= 1, where
// G_0(x) = exp(-x) and G_r(x) is the integral of exp(-xt) (log t)^(r-1)/t
// over [1, infinity), divided by (r - 1)!. When the root number is
// (-1)^r and L(E, s) vanishes to order at least r at s = 1, this is
// L^(r)(E, 1)/r!. For r = 0 it is L(E, 1), and for r = 1 it is L'(E, 1).
func Leading(c ecfp.Curve, N int64, r int) float64 {
    M := terms(N)
    a := Coefficients(c, M)
    fact := 1.0
    for i := 2; i < r; i++ {
        fact *= float64(i)
    }
    s := 0.0
    for n := 1; n <= M; n++ {
        if a[n] == 0 {
            continue
        }
        x := 2 * math.Pi * float64(n) / math.Sqrt(float64(N))
        g := math.Exp(-x)
        if r > 0 {
            g = tail(x, -1, r-1) / fact
        }
        s += float64(a[n]) / float64(n) * g
    }
    return 2 * s
}
```

该算法无法证明低阶导数为零。由@eq:bsdm-parity知，消失阶数$r$满足$(-1)^r = w$。对389a，在$w = 1$时，由模符号的精确计算得到$L(E, 1) = 0$[@cremona1997，第2章]，再由奇偶性得$L'(E, 1) = 0$。对5077a，在$w = -1$时，奇偶性给出$L(E, 1) = 0$。$L'(E, 1) = 0$由Buhler、Gross和Zagier借助第12.6节的定理证明，再由奇偶性得$L''(E, 1) = 0$；而数值计算只看到小于$10^{-15}$的值。

## 对导子37的曲线的检验

::: proposition prop:bsdm-37-check (37a 的强形式，数值上)
设$E$为$y^2 + y = x^3 - x$和$P = (0, 0)$。则$L(E, 1) = 0$，精确到小数点后十位
$$ L'(E, 1) = 0.3059997738 = \Omega_E \cdot \hat{h}(P) , $$
其中$\Omega_E = 5.9869172925$，$\hat{h}(P) = 0.0511114082$。若$E(\mathbb{Q})$由$P$生成，则强形式对$E$在$m = 1$时以此精度成立。试译
:::

::: proof
根数$w = -1$，所以由@eq:bsdm-parity得$L(E, 1) = 0$。取$N = 37$，应用@eq:bsdm-l-prime，用第一步的44项。$n$的因数成对出现，为$d$和$n/d$，所以$d(n) \le 2\sqrt{n}$，且$|a_n| \le d(n)\sqrt{n} \le 2n$。于是每个省略项至多为$4E_1(x) \le 4e^{-x}/x$，其中$x = 2\pi n/\sqrt{37} > 45$。省略项构成几何尾项，大小小于$10^{-20}$。程序给出$L'(E, 1) = 0.3059997738$，舍入误差远小于小数点后第十位。

实周期是第八章中的值。第四章得到$\hat{h}(P) = 0.0511114082$；对$r = 1$，调节子是$1 \times 1$行列式$\tfrac12\langle P, P \rangle = \hat{h}(P)$。乘积为$5.9869172925 \times 0.0511114082 = 0.3059997738$。$E(\mathbb{Q})$的挠是平凡的，且$c_{37} = 1$[@cremona1997]。因此@eq:bsdm-strong对$m = 1$成立。
:::

该命题只是一种计算，并非证明。第12.6节的定理证明37a的秩为1，且Ш$(E)$(E)有限，但未证明其阶。

## 四条曲线

该程序给出以下数字，其中$r$是第12.1节的序号，$L^* = L^{(r)}(E, 1)/r!$和$T = \#E(\mathbb{Q})_{\mathrm{tors}}$。

| 曲线 | $r$ | $w$ | $L^*$ | $\Omega_E$ | $R_E$ | $T$ | $\Omega_E R_E/T^2$ |
|---|---|---|---|---|---|---|---|
| 11a3 | 0 | $+1$ | 0.2538418609 | 6.3460465214 | 1 | 5 | 0.2538418609 |
| 37a | 1 | $-1$ | 0.3059997738 | 5.9869172925 | 0.0511114082 | 1 | 0.3059997738 |
| 389a | 2 | $+1$ | 0.7593165003 | 4.9804251217 | 0.1524601779 | 1 | 0.7593165003 |
| 5077a | 3 | $-1$ | 1.7318499001 | 4.1516879831 | 0.4171435588 | 1 | 1.7318499001 |

调节子来自第12.1节的生成元，$\langle P, Q \rangle = \hat{h}(P + Q) - \hat{h}(P) - \hat{h}(Q)$。它们不为零。每一行中，$L^*$列与最后一列在前十位数字上一致，因此@eq:bsdm-strong预言$m = 1$。

@fig:bsdm-l-graph用函数`Value`描绘$s = 1$附近的$L(E, s)$，该函数的取值由@eq:bsdm-lambda-integral给出。

::: figure fig:bsdm-l-graph {fig=t4-bsdm-l-graph width=0.85}
对秩为0、1、2、3的曲线11a3、37a、389a和5077a，列出$L(E, s)$对实数$s$从$0.7$到$1.5$的值。每幅图在$s = 1$处有重数等于相应秩的零点。秩为1和3时曲线穿过横轴，秩为2时与横轴相切，秩为0时始终位于横轴上方。
:::

::: check chk:bsdm-conjecture
1. 一条曲线具有$w(E) = 1$和$L(E, 1) \ne 0$。弱形式对其秩的预测是什么？
2. 对11a3，计算$\Omega_E/25$并与$L(E, 1)$比较。
3. 当$N$很小时，为什么$n = 1$项起主导作用而在@eq:bsdm-l-one中占主导地位？
:::
