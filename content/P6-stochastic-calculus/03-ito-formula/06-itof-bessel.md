---
title: 贝塞尔过程
---

设$B$是$\mathbb{R}^d$中的布朗运动，其中$d \ge 2$，并从$x \ne 0$出发（@def:bmc-brownian-rd）。它到原点的距离$\lvert B \rvert$本身是一个过程，可用伊藤公式写成某个方程的解。函数$\lvert x \rvert$只在$0$之外光滑，所以第一个问题是$B$是否会到达$0$。径向调和函数给出了答案：
$$ \Delta \ln \lvert x \rvert = 0 \;\; (d = 2) , \qquad \Delta \lvert x \rvert^{2 - d} = 0 \;\; (d \ge 3) , $$
在$\mathbb{R}^d \setminus \{0\}$上，如同用$\partial_i \lvert x \rvert = x_i / \lvert x \rvert$进行的简短计算所示。这些是@eq:ctm-radial的函数$h$。令$S_\rho = \inf \{ t : \lvert B_t \rvert = \rho \}$。

::: proposition prop:itof-polar (点是极点)
设$d \ge 2$，$0 < a < \lvert x \rvert < b$，并令$h$如上所述，把它写成$\lvert y \rvert$的函数。则
$$ \mathbb{P}_x (S_a < S_b) = \frac{h(b) - h(\lvert x \rvert)}{h(b) - h(a)} , $$ {#eq:itof-annulus}
几乎必然地 $B_t \ne 0$ 对所有 $t \ge 0$ 成立。
:::

::: proof
应用@prop:itof-harmonic与$U = \mathbb{R}^d \setminus \{0\}$及环形区域$D = \{ a < \lvert y \rvert < b \}$，其退出时间是$\sigma = S_a \wedge S_b$。由此得到$\sigma < \infty$几乎必然成立，且$h(\lvert x \rvert) = \mathbb{E}_x h(\lvert B_\sigma \rvert) = q \, h(a) + (1 - q) \, h(b)$成立并满足$q = \mathbb{P}_x(S_a < S_b)$；解出$q$。现在令$a \to 0$固定为$b$。对于$d = 2$，有$q = \ln(b/\lvert x \rvert) / \ln(b/a) \to 0$；对于$d \ge 3$，有$q = (\lvert x \rvert^{2-d} - b^{2-d}) / (a^{2-d} - b^{2-d}) \to 0$。要先到达$0$而非$S_b$，路径必须先击中每一个半径为$a$的球面，因此对所有$a$都有$\mathbb{P}_x(B \text{ hits } 0 \text{ before } S_b) \le q$，且它是$0$。一条连续路径在$[0, t]$上有界，故当$b \to \infty$时，$S_b \to \infty$成立，且$B$永远不会击中$0$。
:::

这是@prop:ctm-recurrence的第3部分，@eq:itof-annulus是其第1部分；P4用Dynkin公式和截断函数证明了这两部分，这里的论证是用局部鞅语言表述的同一论证。伊藤公式还说明了如下内容：由于$B$始终留在$U = \mathbb{R}^d \setminus \{0\}$内，而$\lvert x \rvert$在$C^2$中，并满足$\nabla \lvert x \rvert = x/\lvert x \rvert$和$\Delta \lvert x \rvert = (d - 1)/\lvert x \rvert$，所以@thm:itof-ito适用于$R = \lvert B \rvert$：
$$ R_t = \lvert x \rvert + W_t + \int_0^t \frac{d - 1}{2 R_s} \, ds , \qquad W_t = \sum_{i=1}^d \int_0^t \frac{B^i_s}{R_s} \, dB^i_s . $$ {#eq:itof-bessel}
$W$是一个连续局部鞅，满足$W_0 = 0$，且由@prop:itoi-stopping(2)和$\langle B^i, B^j \rangle_t = \delta_{ij} t$可知，
$$ \langle W \rangle_t = \sum_{i, j} \int_0^t \frac{B^i_s B^j_s}{R_s^2} \, d\langle B^i, B^j \rangle_s = \int_0^t \sum_i \frac{(B^i_s)^2}{R_s^2} \, ds = t . $$
第4.2节证明：满足$\langle W \rangle_t = t$的连续局部鞅是布朗运动。本章只用到二次变差。

::: definition def:itof-bessel (贝塞尔过程)
设 $d \ge 2$，设 $B$为在 $\mathbb{R}^d$中的布朗运动，从 $x \ne 0$出发。过程 $R_t = \lvert B_t \rvert$是 **维数为 $d$的贝塞尔过程**，从 $\lvert x \rvert$出发。它满足 @eq:itof-bessel，记为 $dR_t = dW_t + \frac{d - 1}{2 R_t} \, dt$。其平方 $R^2$是 **维数为 $d$的平方贝塞尔过程**，由 @ex:itof-powers的第2部分可知，
$$ d(R_t^2) = 2 R_t \, dW_t + d \, dt = 2 \sqrt{R_t^2} \, dW_t + d \, dt . $$ {#eq:itof-squared-bessel}
:::

方程$d(\lvert B_t \rvert^2) = 2 \sum_i B^i_t \, dB^i_t + d \, dt$也适用于$x = 0$和$d = 1$，因为$\lvert x \rvert^2$处处光滑。漂移$(d - 1)/(2R)$将$R$推向远离$0$，且在高维情况下推力更强。@fig:itof-bessel展示了由相同噪声驱动的$d = 2$、$3$和$5$的路径。

::: figure fig:itof-bessel {fig=p6-itof-bessel width=0.95}
维数为$d = 2$、$3$和$5$的贝塞尔过程从$R_0 = 1$开始于$[0, 2]$，由$\mathbb{R}^5$中的一个布朗运动构建：其首次$d$坐标到$0$的距离。维度越高，远离$0$的漂移$(d - 1)/(2R)$越大，且所有路径都不会到达$0$。虚线表示$\sqrt{1 + d t}$，即$R_t^2$的均值的平方根。
:::

::: example ex:itof-annulus (在三维空间中离开一个环域)
设$d = 3$、$\lvert x \rvert = 1$、$a = \frac12$和$b = 4$，且$h(\rho) = 1/\rho$。由@eq:itof-annulus，
$$ \mathbb{P}_x(S_{1/2} < S_4) = \frac{h(4) - h(1)}{h(4) - h(\frac12)} = \frac{\frac14 - 1}{\frac14 - 2} = \frac37 = 0.4286 . $$
答案与$x$的方向无关。@fig:itof-annulus描绘了经过$0$的一个平面中的情形。Go 程序用@alg:itof-annulus中的球面行走模拟离开过程：从$100000$条路径中求得$0.4290$，标准误差为$0.0016$。在维数$2$时，同一个环域给出$\ln 4 / \ln 8 = \frac23$；在维数$5$时给出$63/511 = 0.1233$。维数越高，内球越难到达。
:::

::: figure fig:itof-annulus {fig=p6-itof-annulus width=0.55}
@ex:itof-annulus的平面示意图：起点到$0$的距离为$1$，内球半径为$\frac12$，外球半径为$4$，以及一条先到达内球的路径。在维数$3$时，该事件的概率为$\frac37$。
:::

::: algorithm alg:itof-annulus (通过球面行走离开环形区域)
从到$0$距离为$\rho$的一点出发，环域内包含该点的最大球的半径为$\min(\rho - a, b - \rho)$。由旋转不变性，路径离开该球时，落点在该球面上均匀分布。函数`Annulus`按这种方式逐点跳跃，并在距两个球面之一不超过$10^{-6}$处停止。

```go file=examples/P6/itoformula/itoformula.go region=annulus
for {
    rho := 0.0
    for _, v := range x {
        rho += v * v
    }
    rho = math.Sqrt(rho)
    step := math.Min(rho-a, b-rho) // the radius of the largest ball
    if step < eps {
        if rho-a < b-rho {
            inner++
        }
        break
    }
    var q float64 // a uniform direction from d normals
    for j := 0; j < d; j += 2 {
        u[j], u[j+1] = s.Normals()
    }
    for j := 0; j < d; j++ {
        q += u[j] * u[j]
    }
    q = math.Sqrt(q)
    for j := range x {
        x[j] += step * u[j] / q
    }
}
```
:::

三维中的逆距离为第一章的@ex:qvs-inverse-norm，其局部鞅性质留待本节说明。

::: proposition prop:itof-inverse-strict (逆距离是严格局部鞅)
设 $d = 3$ 和 $\lvert x \rvert = 1$。则 $N_t = 1/\lvert B_t \rvert$ 是一个连续局部鞅，满足 $N_t = 1 - \sum_i \int_0^t B^i_s \lvert B_s \rvert^{-3} \, dB^i_s$，且为超级鞅。其期望为 $2\Phi(1/\sqrt t) - 1$，因此是一个严格局部鞅。
:::

::: proof
函数$1/\lvert y \rvert$在$U = \mathbb{R}^3 \setminus \{0\}$上属于$C^2$，且$\partial_i (1/\lvert y \rvert) = -y_i/\lvert y \rvert^3$，并在那里是调和的，即$\lvert y \rvert^{2-d}$中$d = 3$的情形。由@prop:itof-polar，每条路径几乎必然停留在$U$内；在不满足此事的零测集上，把$B$重新定义为常数。@thm:itof-ito给出$N$的公式：它是连续适应过程的随机积分，因而是连续局部鞅；停时$T_n = \inf \{ t : \lvert B_t \rvert \le 1/n \}$将其局部化，且$N^{T_n} \le n$。由于$N \ge 0$，由@prop:qvs-supermartingale知它是上鞅。它的均值为@eq:qvs-inverse-norm-mean，在$t = 1$处等于$0.6827$，在$t = 4$处等于$0.3829$。鞅的均值恒定，所以$N$不是鞅。
:::

停时过程$N^{T_n}$是有界鞅，但$N$不是鞅。@exr:itof-inverse-l2说明得更多：$N$在$L^2$中有界，因而一致可积，所以即使一致可积，局部鞅也不一定是鞅。由@sec:itof-exponential末尾的注记，$N = \mathcal{E}(L)$满足$L = -\sum_i \int B^i \lvert B \rvert^{-2} \, dB^i$：它是一个严格局部鞅的随机指数。

::: check chk:itof-bessel
1. 计算 $\Delta \lvert x \rvert$ 在 $\mathbb{R}^d$ 上关于 $0$ 的导数，并检验 @eq:itof-bessel 的漂移 $(d - 1)/(2R)$。
2. 对于$d = 3$、$\lvert x \rvert = 2$、$a = 1$和$b = 4$，计算$\mathbb{P}_x(S_1 < S_4)$。
:::
