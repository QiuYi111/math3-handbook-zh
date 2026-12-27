---
title: 基本解
---

设 $L = \sum_{|\alpha| \le k} a_\alpha \partial^\alpha$ 是作用在 $\mathbb{R}^n$ 上的常系数微分算子，系数为 $a_\alpha \in \mathbb{C}$。要对许多右端项 $f$ 求解 $L u = f$，只需对 $f = \delta$ 求解一次就够了。

::: definition def:lcvx-fundamental (基本解)
常系数微分算子 $L$ 在 $\mathbb{R}^n$ 上的**基本解**是一个分布 $E \in \mathcal{D}'(\mathbb{R}^n)$，满足 $L E = \delta$。
:::

::: lean def:lcvx-fundamental
:::

由@prop:lcvx-heaviside，$H$是$d/dx$的一个基本解，$\frac12 |x|$是$d^2/dx^2$的一个基本解。若$L h = 0$，则$E + h$也是基本解，例如对$d^2/dx^2$，可取$\frac12 |x| + a x + b$。

## 平面和空间中的拉普拉斯算子

设 $\Delta = \partial_1^2 + \dots + \partial_n^2$。对径向函数 $e(r)$（其中 $r = |x|$），在平面上有 $\Delta e = e'' + e'/r$，在空间中有 $e'' + 2 e'/r$。因此，$\log |x|$ 在 $\mathbb{R}^2$ 上、以及 $1/|x|$ 在 $\mathbb{R}^3$ 上，都在远离 $0$ 的地方调和。两者都是局部可积的，因为在极坐标下，$\int_0^1 r |\log r| \, dr$ 和 $\int_0^1 r^2 \, r^{-1} \, dr$ 都是有限的。δ 来自在 $0$ 处格林公式和高斯公式的边界项。@fig:lcvx-fundamental 展示了这两个函数。

::: figure fig:lcvx-fundamental {fig=n7-lcvx-fundamental width=0.95}
左：$E_2(x) = \frac{1}{2 \pi} \log |x|$在平面内的等值线，是以$0$为圆心的圆。右：沿过$0$的直线，$E_2$与$E_3(x) = -\frac{1}{4 \pi |x|}$在$|x| \le 2$处的取值。两者在$0$处都趋于$-\infty$，$E_3$更快。
:::

::: theorem thm:lcvx-fundamental-laplace (拉普拉斯方程的基本解) {lean="none: Mathlib has no Green formula for the region outside a ball"}
1. 在$\mathbb{R}^2$上，$E_2(x) = \frac{1}{2 \pi} \log |x|$满足$\Delta E_2 = \delta$。
2. 在$\mathbb{R}^3$上，$E_3(x) = - \frac{1}{4 \pi |x|}$满足$\Delta E_3 = \delta$。
:::

::: proof
第一部分：设$\varphi$的支集包含在$B(0, R)$内。由控制收敛定理，
$$ \langle \Delta E_2, \varphi \rangle = \int E_2 \, \Delta \varphi \, dx = \lim_{\varepsilon \to 0} \iint_{D_\varepsilon} E_2 \, \Delta \varphi \, dA , $$
其中$D_\varepsilon$是环形区域$\varepsilon \le |x| \le R$。写出$E = E_2$和$x = (x_1, x_2)$，并令
$$ P = - (E \, \partial_2 \varphi - \varphi \, \partial_2 E) , \qquad Q = E \, \partial_1 \varphi - \varphi \, \partial_1 E . $$
于是，在$D_\varepsilon$上$\partial_1 Q - \partial_2 P = E \Delta \varphi - \varphi \Delta E = E \Delta \varphi$成立。应用@thm:green-general，外圆取逆时针方向，内圆取顺时针方向。在外圆上，$\varphi = 0$及其导数均成立。在圆$(\varepsilon \cos t, \varepsilon \sin t)$上，$P \, dx_1 + Q \, dx_2 = (E \, \partial_r \varphi - \varphi \, \partial_r E) \, \varepsilon \, dt$成立，其中$\partial_r$是沿$x/|x|$方向的导数。所以
$$ \iint_{D_\varepsilon} E \, \Delta \varphi \, dA = - \int_0^{2 \pi} \Big( \frac{\log \varepsilon}{2 \pi} \partial_r \varphi - \frac{\varphi}{2 \pi \varepsilon} \Big) \varepsilon \, dt . $$
第一部分至多为$\varepsilon |\log \varepsilon| \sup |\nabla \varphi| \to 0$。第二部分是$\varphi$在圆上的平均值，它趋于$\varphi(0)$。

第二部分：设$S_\varepsilon$为$\mathbb{R}^3$中的球壳$\varepsilon \le |x| \le R$，其中$E = E_3$，并设$\mathbf{F} = E \nabla \varphi - \varphi \nabla E$。则在$S_\varepsilon$上$\operatorname{div} \mathbf{F} = E \Delta \varphi$成立。由@thm:gauss-general可知，$\iiint_{S_\varepsilon} E \Delta \varphi \, dV$是$\mathbf{F}$从$S_\varepsilon$流出的通量。在内球面上，向外的法向量是$- x/\varepsilon$，$E = -1/(4 \pi \varepsilon)$，且$\partial_r E = 1/(4 \pi \varepsilon^2)$。所以通量为
$$ \iint_{|x| = \varepsilon} \Big( \frac{1}{4 \pi \varepsilon} \partial_r \varphi + \frac{\varphi}{4 \pi \varepsilon^2} \Big) \, dS . $$
第一部分至多为$\varepsilon \sup |\nabla \varphi|$，第二部分是$\varphi$在球面上的平均值，趋近于$\varphi(0)$。
:::

除符号外，这些常数分别是单位圆周长和单位球面积的倒数。@exr:lcvx-heat讨论热算子。

## 卷积与Lu = f的解

对于$u \in \mathcal{D}'(\mathbb{R}^n)$和$f \in C_c^\infty(\mathbb{R}^n)$，卷积是函数
$$ (u * f)(x) = \langle u , f(x - \cdot) \rangle , $$
其中$f(x - \cdot)$是定义在$y \mapsto f(x - y)$上的测试函数。对于$u = u_g$，它是N6中$g * f$的卷积，且$\delta * f = f$。

::: proposition prop:lcvx-solve (求解 Lu = f) {lean="none: Mathlib has no convolution of a distribution and a test function"}
设 $u \in \mathcal{D}'(\mathbb{R}^n)$ 和 $f \in C_c^\infty(\mathbb{R}^n)$。

1. 函数$u * f$是光滑的，且$\partial^\alpha (u * f) = u * \partial^\alpha f = (\partial^\alpha u) * f$。
2. 如果$E$是$L$的一个基本解，则$L (E * f) = f$。
:::

::: proof
第一部分：固定$x$和一个单位向量$e_j$，对$0 < |t| \le 1$令$\theta_t(y) = (f(x + t e_j - y) - f(x - y))/t$。这些函数的支集都在同一个紧集内，并且由中值定理可知，$\partial^\beta \theta_t \to \partial^\beta [(\partial_j f)(x - \cdot)]$一致收敛。所以$\theta_t \to (\partial_j f)(x - \cdot)$在$\mathcal{D}(\mathbb{R}^n)$中成立，且$\partial_j (u * f)(x) = (u * \partial_j f)(x)$。同样，$u * f$连续，再由归纳法可得所有导数。由于$(\partial_j f)(x - y) = - \partial_{y_j} [f(x - y)]$，所以也有$u * \partial_j f = (\partial_j u) * f$。

第二部分：由第一部分可知，$L (E * f) = (L E) * f = \delta * f = f$。
:::

对于$n = 2$和$f \in C_c^\infty(\mathbb{R}^2)$，这表示
$$ u(x) = \frac{1}{2 \pi} \int_{\mathbb{R}^2} \log |x - y| \, f(y) \, dy $$ {#eq:lcvx-log-potential}
是$\Delta u = f$的解。其他每个解都与它相差一个调和函数。

所有常系数算子都有基本解吗？马勒格朗日和埃伦普赖斯各自独立地回答：有 [@malgrange1956; @ehrenpreis1954]。

::: theorem thm:lcvx-malgrange-ehrenpreis (马勒格朗日-埃伦普赖斯) {lean="none: Mathlib has no theorem on fundamental solutions of operators with constant coefficients"}
每个在$\mathbb{R}^n$上的常系数微分算子$L \ne 0$都有一个基本解。
:::

证明使用了 N8 的傅里叶变换和 Hahn-Banach 定理。@exr:lcvx-malgrange1956 讨论常微分算子。

## 网格上的泊松方程

我们用计算机将@eq:lcvx-log-potential与五点差分方程进行对比。

::: algorithm alg:lcvx-poisson (用卷积法求解泊松方程)
1. 给定$f$，其支集包含在正方形$[-1, 1]^2$内，且$N$为偶数；令$h = 2/N$，并设$y_{i j}$为正方形中边长为$h$的$N^2$个单元格的中心
2. 对于$[-2, 2]^2$上步长为$h$的网格中的每个节点$x$，设$u(x) = \frac{h^2}{2 \pi} \sum_{i, j} f(y_{i j}) \log |x - y_{i j}|$
3. 在相同的节点上求$v$，要求它满足：在$[-2, 2]^2$的边界上$v = u$，并且在每个内部节点处满足$v(x + h e_1) + v(x - h e_1) + v(x + h e_2) + v(x - h e_2) - 4 v(x) = h^2 f(x)$；用逐次超松弛法求解
4. 在所有节点上返回$\max |u - v|$
:::

```go file=examples/N7/distrib/distrib.go region=poisson
u := make([][]float64, m+1)
for a := range m + 1 {
    u[a] = make([]float64, m+1)
    for b := range m + 1 {
        x1, x2 := -2+float64(a)*h, -2+float64(b)*h
        s := 0.0
        for i := range n {
            for j := range n {
                y1, y2 := -1+(float64(i)+0.5)*h, -1+(float64(j)+0.5)*h
                s += f(y1, y2) * math.Log(math.Hypot(x1-y1, x2-y2))
            }
        }
        u[a][b] = h * h / (2 * math.Pi) * s
    }
}
```

节点永远不会是单元格中心，所以对数总有定义。程序包的测试对$f(x) = \psi(|x|)$运行该算法。当$N = 16$时，差值为$6.37 \times 10^{-4}$；当$N = 32$时，差值为$1.69 \times 10^{-4}$。当$4$时，差值缩小为原来的约$3.78$分之一，这表明该方法是$2$阶的。

::: check chk:lcvx-fundamental
1. 证明$\frac12 \operatorname{sign} x$是$d/dx$的基本解。哪些函数$c H + d$（其中$c$和$d$是常数）也是？
2. 验证在坐标$x$和$y$下，$\Delta \log |x| = 0$在$\mathbb{R}^2 \setminus \{0\}$上成立。
3. 对于$f \in C_c^\infty(\mathbb{R})$，将$H * f$写成一个积分，并验证其导数为$f$。
:::
