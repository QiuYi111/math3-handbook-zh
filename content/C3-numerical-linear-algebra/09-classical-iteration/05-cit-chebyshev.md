---
title: 切比雪夫加速
---

在本节中，$A$是对称的，其特征值位于区间$[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$内且满足$0 < \lambda_{\mathrm{lo}} < \lambda_{\mathrm{hi}}$。我们记作$\kappa = \lambda_{\mathrm{hi}}/\lambda_{\mathrm{lo}}$。

## 理查森迭代法

::: definition def:cit-richardson (理查森迭代法)
步长为$\alpha > 0$的**理查森迭代**为$x_{k+1} = x_k + \alpha (b - A x_k)$。其迭代矩阵为$I - \alpha A$。
:::

C1在@ex:itm-richardson中遇到过这种方法。它对应分裂$M = \alpha^{-1} I$。每步只需计算一次与$A$的乘积。

::: algorithm alg:cit-richardson (一个理查森迭代步)
1. $r \leftarrow b - A x$
2. $x \leftarrow x + \alpha r$
:::

```go file=examples/C3/classical/classical.go region=richardson
r := Residual(A, b, x)
for i := range x {
    x[i] += alpha * r[i]
}
```

::: proposition prop:cit-richardson-optimal (最佳步长)
$I - \alpha A$的谱半径为$\max(\lvert 1 - \alpha \lambda_{\min} \rvert, \lvert 1 - \alpha \lambda_{\max} \rvert)$。它在$\alpha = 2/(\lambda_{\min} + \lambda_{\max})$处最小，此时谱半径为$(\kappa - 1)/(\kappa + 1)$，其中$\kappa$对应区间$[\lambda_{\min}, \lambda_{\max}]$。
:::

::: proof
特征值$1 - \alpha \lambda$位于$1 - \alpha \lambda_{\max}$与$1 - \alpha \lambda_{\min}$之间。对于$\alpha \le 2/(\lambda_{\min} + \lambda_{\max})$，较大的绝对值是$1 - \alpha \lambda_{\min}$，它随$\alpha$减小。对于较大的$\alpha$，它是$\alpha \lambda_{\max} - 1$，且随情况增大。由此得到$\alpha$和$1 - \alpha \lambda_{\min} = (\lambda_{\max} - \lambda_{\min}) / (\lambda_{\max} + \lambda_{\min})$的值。
:::

@fig:cit-richardson给出了$7 \times 7$网格上三种步长$\alpha$的情形。

::: figure fig:cit-richardson {fig=c3-cit-richardson width=0.85}
$7 \times 7$网格的5点矩阵所对应的$I - \alpha A$有49个特征值，这些特征值填满$[0.304, 7.696]$。当$\alpha = 0.15$时，谱半径为0.954。最佳步长$\alpha = 0.25$使这组特征值以0为中心，并给出0.924。当$\alpha = 0.28$时，谱半径为1.155，迭代发散。
:::

对于模型问题，$\kappa \approx 4/(\pi h)^{2}$，所以理查森法的最佳步长与雅可比法一样慢。事实上，此处两者是同一种方法，因为$D = 4I$。

## 多项式加速

任何方法若通过固定线性组合，用$x_0$和残差$r_0, \dots, r_k$构造$x_{k+1}$，其误差为$e_k = x_k - x^{*} = p_k(A) e_0$，其中$p_k$是次数至多为$k$的多项式，且$p_k(0) = 1$。对于理查森法，$p_k(\lambda) = (1 - \alpha \lambda)^{k}$。由于$A$是对称的，
$$ \lVert e_k \rVert_2 \le \max_{\lambda_{\mathrm{lo}} \le \lambda \le \lambda_{\mathrm{hi}}} \lvert p_k(\lambda) \rvert \, \lVert e_0 \rVert_2 . $$
所以我们希望在$[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$上取值最小的多项式，且满足$p(0) = 1$。映射$y(\lambda) = (\lambda_{\mathrm{hi}} + \lambda_{\mathrm{lo}} - 2\lambda)/(\lambda_{\mathrm{hi}} - \lambda_{\mathrm{lo}})$把$[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$映到$[-1, 1]$，把0映到$\sigma = (\lambda_{\mathrm{hi}} + \lambda_{\mathrm{lo}})/(\lambda_{\mathrm{hi}} - \lambda_{\mathrm{lo}}) > 1$。根据切比雪夫多项式的最小性质（@thm:bap-chebyshev-minimal，@exr:cit-chebyshev-optimal），最优选择是
$$ p_k(\lambda) = \frac{T_k(y(\lambda))}{T_k(\sigma)} , \qquad \max_{\lambda_{\mathrm{lo}} \le \lambda \le \lambda_{\mathrm{hi}}} \lvert p_k(\lambda) \rvert = \frac{1}{T_k(\sigma)} . $$ {#eq:cit-chebyshev-p}
@fig:cit-chebyshev将此多项式与五个理查森步骤进行比较。

::: figure fig:cit-chebyshev {fig=c3-cit-chebyshev width=0.8}
满足$p(0) = 1$的两个五次多项式，定义在区间$[1, 9]$（阴影部分）上。取最佳步长$1/5$的五步理查森迭代得到$(1 - t/5)^{5}$，它在$t = 9$处的绝对值达到0.328。缩放后的切比雪夫多项式$T_5((10 - 2t)/8)/T_5(5/4)$在区间上至多为$1/T_5(5/4) = 1/16.015625 = 0.0624$。
:::

## 切比雪夫迭代法

多项式$p_k$不是固定因式的乘积，但满足三项递推关系。由此得到一个只需两个向量的迭代法。

::: definition def:cit-chebyshev-iteration (切比雪夫迭代法)
设$\gamma = 2/(\lambda_{\mathrm{lo}} + \lambda_{\mathrm{hi}})$，$\sigma = (\lambda_{\mathrm{hi}} + \lambda_{\mathrm{lo}})/(\lambda_{\mathrm{hi}} - \lambda_{\mathrm{lo}})$。**切比雪夫迭代**为$x_1 = x_0 + \gamma r_0$，以及
$$ x_{k+1} = \omega_{k+1} \bigl( x_k + \gamma r_k - x_{k-1} \bigr) + x_{k-1} , \qquad k \ge 1 , $$
其中$r_k = b - A x_k$、$\omega_2 = 1/\bigl( 1 - 1/(2\sigma^{2}) \bigr)$和$\omega_{k+1} = 1/\bigl( 1 - \omega_k/(4\sigma^{2}) \bigr)$。
:::

::: theorem thm:cit-chebyshev-semi (切比雪夫半迭代)
切比雪夫迭代具有$e_k = p_k(A) e_0$，其中$p_k$来自@eq:cit-chebyshev-p。所以
$$ \lVert e_k \rVert_2 \le \frac{\lVert e_0 \rVert_2}{T_k(\sigma)} \le 2 \Bigl( \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} \Bigr)^{k} \lVert e_0 \rVert_2 . $$
:::

::: proof
设 $c_k = T_k(\sigma)$，则 $c_{k+1} = 2\sigma c_k - c_{k-1}$。注意 $y(\lambda) = \sigma (1 - \gamma \lambda)$。将递推式 $T_{k+1}(y) = 2y T_k(y) - T_{k-1}(y)$（@def:bap-chebyshev-t）除以 $c_{k+1}$，得
$$ p_{k+1}(\lambda) = \frac{2\sigma c_k}{c_{k+1}} (1 - \gamma \lambda) p_k(\lambda) - \frac{c_{k-1}}{c_{k+1}} p_{k-1}(\lambda) . $$
设 $\omega_{k+1} = 2\sigma c_k / c_{k+1}$。则 $c_{k-1}/c_{k+1} = \omega_{k+1} - 1$，所以
$$ p_{k+1}(\lambda) = \omega_{k+1} \bigl( p_k(\lambda) - \gamma \lambda p_k(\lambda) - p_{k-1}(\lambda) \bigr) + p_{k-1}(\lambda) . $$
由于$r_k = -A e_k$，@def:cit-chebyshev-iteration的误差满足同样的递推关系，只需把$\lambda$换成$A$。误差的初值是$p_0 = 1$和$p_1(\lambda) = 1 - \gamma \lambda = y(\lambda)/\sigma$。参数也一致：$\omega_2 = 2\sigma^{2}/(2\sigma^{2} - 1)$；又由$c_{k-1}/c_k = \omega_k / (2\sigma)$，
$$ \omega_{k+1} = \frac{2\sigma c_k}{2\sigma c_k - c_{k-1}} = \frac{1}{1 - \omega_k/(4\sigma^{2})} . $$
关于上界，由@eq:bap-chebyshev-outside给出$T_k(\sigma) \ge \frac{1}{2} (\sigma + \sqrt{\sigma^{2} - 1})^{k}$，以及$\sigma + \sqrt{\sigma^{2} - 1} = (\sqrt{\kappa} + 1)/(\sqrt{\kappa} - 1)$，与@thm:itm-cg-chebyshev的证明中一样。
:::

在$[1, 9]$上，我们有$\sigma = 5/4$、$\kappa = 9$，以及每步的速率$1/(\sigma + \sqrt{\sigma^{2} - 1}) = 1/2$，而理查森法为$(\kappa - 1)/(\kappa + 1) = 0.8$。步数从$\kappa$量级降至$\sqrt{\kappa}$量级。

::: algorithm alg:cit-chebyshev (带预条件子的切比雪夫迭代$M$)
1. $\gamma \leftarrow 2/(\lambda_{\mathrm{lo}} + \lambda_{\mathrm{hi}})$, $\sigma \leftarrow (\lambda_{\mathrm{hi}} + \lambda_{\mathrm{lo}})/(\lambda_{\mathrm{hi}} - \lambda_{\mathrm{lo}})$, $x_{\mathrm{old}} \leftarrow x$
2. 对于$k = 1, 2, \dots$
3. | $z \leftarrow M^{-1} (b - A x)$
4. | 若$k = 1$，$\omega \leftarrow 1$；若$k = 2$，$\omega \leftarrow 1/(1 - 1/(2\sigma^{2}))$；否则$\omega \leftarrow 1/(1 - \omega/(4\sigma^{2}))$
5. | $(x_{\mathrm{old}}, x) \leftarrow (x, \ \omega (x + \gamma z - x_{\mathrm{old}}) + x_{\mathrm{old}})$
:::

```go file=examples/C3/classical/classical.go region=chebyshev
gamma := 2 / (lo + hi)
sigma := (hi + lo) / (hi - lo)
old, x := make([]float64, n), make([]float64, n)
omega := 1.0
for k := 1; k <= maxit; k++ {
    r := Residual(A, b, x)
    if k > 1 {
        hist = append(hist, Norm(r)/nb)
        if hist[len(hist)-1] <= tol {
            return x, k - 1, hist
        }
    }
    z := prec(r)
    switch k {
    case 1:
        omega = 1
    case 2:
        omega = 1 / (1 - 1/(2*sigma*sigma))
    default:
        omega = 1 / (1 - omega/(4*sigma*sigma))
    }
    for i := range x {
        next := omega*(x[i]+gamma*z[i]-old[i]) + old[i]
        old[i], x[i] = x[i], next
    }
}
```

使用预条件子$M$时，迭代在$M^{-1} A$上进行，区间$[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$必须包含$M^{-1} A$的特征值。对于雅可比法，$M = D$和$M^{-1} A = I - G_J$。当$G_J$在$[-\rho_J, \rho_J]$内有实特征值时，取$\lambda_{\mathrm{lo}} = 1 - \rho_J$和$\lambda_{\mathrm{hi}} = 1 + \rho_J$，于是$\gamma = 1$和$\sigma = 1/\rho_J$。

从$\omega_2$开始，参数$\omega_k$递减到$\omega = 1/(1 - \omega/(4\sigma^{2}))$的不动点，即@eq:cit-omega-opt中的$2/(1 + \sqrt{1 - \rho_J^{2}}) = \omega_{\mathrm{opt}}$（@exr:cit-chebyshev-omegas）。每步的速率是$1/(\sigma + \sqrt{\sigma^{2} - 1}) = \rho_J / (1 + \sqrt{1 - \rho_J^{2}})$，等于$\sqrt{\omega_{\mathrm{opt}} - 1}$。这正是@sec:cit-opening中表格给出的切比雪夫速率0.9063。雅可比法的切比雪夫加速在步数上比SOR大约慢2倍。但它不需要排序，每步都可并行，而且适用于任何已知特征值区间的对称分裂。

该方法需要端点$\lambda_{\mathrm{lo}}$和$\lambda_{\mathrm{hi}}$。$\lambda_{\mathrm{hi}}$估计得不好可能导致发散，$\lambda_{\mathrm{lo}}$估计得不好则会使其变慢。第12章的共轭梯度法无需知道该区间就能获得同样的速率，C1也用同一个多项式证明了它的界（@thm:itm-cg-chebyshev）。

::: check chk:cit-chebyshev
1. 对一个特征值填满$[2, 10]$的对称矩阵，若其中包含 2 和 10，其最佳 Richardson 迭代步长是多少？迭代收敛速率是多少？
2. 在同一区间内，$\sigma$以及切比雪夫（Chebyshev）每步的收敛速率是多少？
3. 为什么切比雪夫迭代需要两个较早的向量，而理查森迭代只需要一个？
:::
