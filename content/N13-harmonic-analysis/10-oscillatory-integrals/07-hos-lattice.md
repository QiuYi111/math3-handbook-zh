---
title: 格点
---

## 圆问题

设$N(R)$为满足$|k| \le R$的点$k \in \mathbb{Z}^2$的个数。在每个点处放一个边长为$1$的正方形。这些正方形的总面积为$N(R)$。它们位于半径为$R + \frac{\sqrt2}{2}$的圆盘内，并覆盖半径为$R - \frac{\sqrt2}{2}$的圆盘。所以
$$ |N(R) - \pi R^2| \le \pi \big( \sqrt2 \, R + \tfrac12 \big) . $$ {#eq:hos-gauss-bound}
@fig:hos-lattice展示了情况$R = 10$。关于误差项的最佳指数的问题是高斯圆问题。

::: figure fig:hos-lattice {fig=n13-hos-lattice width=0.5}
半径为$10$的圆盘内有$317$个整数点。圆盘的面积为$314.16$。
:::

::: algorithm alg:hos-lattice (数圆盘内的整数点)
输入：整数$R \ge 0$。

1. 从$y = R$开始，计数$0$。让$x$从$0$遍历到$R$。
2. 当$x^2 + y^2 > R^2$时，把$y$减去$1$。于是$x$这一列有$2y + 1$个点。
3. 当$x = 0$时把$2y + 1$加入计数，当$x > 0$时把$2(2y + 1)$加入计数，这样也把$-x$这一列计入。
:::

```go file=examples/N13/oscillatory/oscillatory.go region=lattice
y := r
for x := int64(0); x <= r; x++ {
    for x*x+y*y > r*r {
        y--
    }
    if x == 0 {
        count += 2*y + 1
    } else {
        count += 2 * (2*y + 1)
    }
}
```

计算量为$O(R)$，计数是精确的。

| $R$ | $N(R)$ | $N(R) - \pi R^2$ | $R^{2/3}$ |
| --- | --- | --- | --- |
| $10$ | $317$ | $2.84$ | $4.6$ |
| $100$ | $31417$ | $1.07$ | $21.5$ |
| $1000$ | $3141549$ | $-43.65$ | $100$ |
| $10000$ | $314159053$ | $-212.36$ | $464.2$ |

这些误差远小于$R$，因为存在曲率：只有圆的短段会沿着整数点所在的行延伸。

::: theorem thm:hos-lattice (圆盘内的整数点) {lean="none: new; Mathlib has only the main term for lattice points in bounded sets"}
存在一个常数$C$，对所有$R \ge 1$有$|N(R) - \pi R^2| \le C R^{2/3}$。
:::

我们对圆盘的特征函数$\chi_R$应用泊松求和公式。频率$k = 0$给出$\pi R^2$。函数$\chi_1$的变换大小约为$|\xi|^{-3/2}$，而$\sum_k |k|^{-3/2}$发散。所以我们先把$\chi_R$在尺度$\delta$上磨光。这会截断高于$\frac1\delta$的频率，代价是量级为$R\delta$的误差。最优的$\delta$使两个误差相等。

::: proof
*圆盘的变换。* 我们将证明
$$ |\hat\chi_1(\xi)| \le C \, |\xi|^{-3/2} \qquad (\xi \ne 0) . $$ {#eq:hos-disc}
向量场$x \mapsto \xi \, e^{-2\pi i x \cdot \xi}$的散度为$-2\pi i |\xi|^2 e^{-2\pi i x \cdot \xi}$。圆在$x$处的法向量为$x$。所以由格林公式的流量形式（@prop:green-flux-form）可得
$$ \hat\chi_1(\xi) = -\frac{1}{2\pi i |\xi|^2} \int_{S^1} (\xi \cdot x) \, e^{-2\pi i x \cdot \xi} \, d\sigma(x) . $$
该积分等于$\xi_1 \hat\mu_1(\xi) + \xi_2 \hat\mu_2(\xi)$，其中测度$\mu_j = x_j \sigma$。由@thm:hos-surface-decay在$n = 2$下的情形，其模至多为$C |\xi| \, |\xi|^{-1/2}$。这证明了@eq:hos-disc。由缩放可知，$\chi_r$的变换为$r^2 \hat\chi_1(r\xi)$。

*光滑计数。* 设$\rho \in C_c^\infty(\mathbb{R}^2)$是非负函数，支集在单位圆盘内，且$\int \rho \, dx = 1$。对$0 < \delta \le 1$和$r > 0$，令$N_\delta(r) = \sum_{k \in \mathbb{Z}^2} (\chi_r * \rho_\delta)(k)$。函数$\chi_r * \rho_\delta$属于$C_c^\infty(\mathbb{R}^2)$，其变换为$r^2 \hat\chi_1(r\xi) \, \hat\rho(\delta\xi)$。我们对格点$\mathbb{Z}^2$和$x = 0$应用@thm:psum-lattice。项$k = 0$为$r^2 \hat\chi_1(0) \hat\rho(0) = \pi r^2$。由于$\hat\rho$是施瓦茨函数，故$|\hat\rho(\xi)| \le \frac{C}{1 + |\xi|}$。所以由@eq:hos-disc
$$ |N_\delta(r) - \pi r^2| \le C r^2 \sum_{k \ne 0} (r|k|)^{-3/2} \, \frac{1}{1 + \delta|k|} = C r^{1/2} \sum_{k \ne 0} \frac{|k|^{-3/2}}{1 + \delta|k|} . $$
至多有$C 4^j$个点$k$满足$2^j \le |k| < 2^{j+1}$，它们分别贡献至多$C 2^{j/2}$和至多$C 2^{-j/2} \delta^{-1}$。我们用第一个上界用于$2^j \le \frac1\delta$，用第二个上界用于$2^j > \frac1\delta$。两个几何级数均不超过$C\delta^{-1/2}$。因此
$$ |N_\delta(r) - \pi r^2| \le C \, r^{1/2} \, \delta^{-1/2} \qquad (r > 0, \ 0 < \delta \le 1) . $$ {#eq:hos-smooth-count}

*从上往下看，也从下往上看。* 设 $R \ge 2$ 和 $0 < \delta \le 1$。值 $(\chi_r * \rho_\delta)(x)$ 是 $\chi_r$ 在距离 $x$ 至多为 $\delta$ 的点上的平均值。若 $|x| \le R$，所有这些点都在半径为 $R + \delta$ 的圆盘内。若 $|x| > R$，这些点一个都不在半径为 $R - \delta$ 的圆盘内。所以
$$ \chi_{R - \delta} * \rho_\delta \le \chi_R \le \chi_{R + \delta} * \rho_\delta , \qquad N_\delta(R - \delta) \le N(R) \le N_\delta(R + \delta) . $$ {#eq:hos-sandwich}
现在 @eq:hos-smooth-count 对 $r = R \pm \delta \le 2R$ 求导得到
$$ |N(R) - \pi R^2| \le \pi \big( (R + \delta)^2 - R^2 \big) + C (R/\delta)^{1/2} \le C \big( R\delta + (R/\delta)^{1/2} \big) . $$
这两个项在$\delta = R^{-1/3}$时相等，然后两者都等于$R^{2/3}$。对于$1 \le R \le 2$，该定理成立是因为$N(R) \le 13$。
:::

@fig:hos-lattice-error 表示整数 $R \le 1000$ 的误差。$|N(R) - \pi R^2|$ 与 $R^{2/3}$ 的最大商为 $2.60$，出现在 $R = 72$ 处。这些 $1000$ 误差中，$981$ 为负数。这有直观原因。对于较大的 $R$，泊松和中的 $k$ 项几乎具有因子 $\cos(2\pi R|k| - \frac{3\pi}{4})$，此处我们不予以证明。对于整数 $R$ 和 $|k|$，该因子为 $-\frac{1}{\sqrt2}$。

::: figure fig:hos-lattice-error {fig=n13-hos-lattice-error width=0.9}
整数$R$从$1$到$1000$的误差$N(R) - \pi R^2$，以及曲线$\pm R^{2/3}$（虚线）。
:::

对每个$\varepsilon > 0$，该猜想为$O(R^{1/2 + \varepsilon})$，且尚未解决。Huxley 借助指数和得到指数$\frac{131}{208} = 0.6298$[@huxley2003]（@exr:hos-huxley）。对球的情形，同样的证明也适用（@exr:hos-ball）。

::: check chk:hos-lattice
1. 如果$\chi_1$的变换仅为$O(|\xi|^{-1})$，我们会选择哪一个$\delta$？会得到怎样的界限？
2. 为何不对$\chi_R$本身应用泊松求和？
3. 计算整数点在平方区域$|x_1|, |x_2| \le R$中的个数，其中$R$为整数，并与面积进行比较。
:::
