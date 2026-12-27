---
title: 在两个函数之间
---

## 一个非线性方程

一群鱼生活在湖中$U$。鱼随机游动，游到岸边的鱼会丢失。种群以速率$\mu (1 - u)$增长，其中$u$是密度。在稳态时
$$ -\Delta u = \mu \, u (1 - u) \ \text{ in } U , \qquad u = 0 \ \text{ on } \partial U . $$ {#eq:emx-logistic}
是否存在正解？在小湖中，我们预计鱼都会丢失。方程不是线性的，但我们常常可以猜测位于解下方和上方的函数。

设$f \colon \mathbb{R} \to \mathbb{R}$在有界区间上为利普希茨函数，且设$U$有界。*弱解*是指满足下式的
$$ -\Delta u = f(u) \ \text{ in } U , \qquad u = 0 \ \text{ on } \partial U $$ {#eq:emx-semilinear}
是一个有界函数$u \in H_0^1(U)$，且对所有$v \in H_0^1(U)$，$\int_U \nabla u \cdot \nabla v \, dx = \int_U f(u) \, v \, dx$成立。有界函数$\underline u \in H^1(U)$称为@eq:emx-semilinear的*弱下解*，如果$\underline u \le 0$在$\partial U$上成立，且对所有满足$v \ge 0$的$v \in H_0^1(U)$，$\int_U \nabla \underline u \cdot \nabla v \, dx \le \int_U f(\underline u) \, v \, dx$成立。*弱上解*$\bar u$满足方向相反的对应不等式。

::: theorem thm:emx-iteration (介于弱下解与弱上解之间的解)
设$U$有界，设$f$在有界区间上是利普希茨连续的，设$\underline u \le \bar u$是@eq:emx-semilinear的弱亚解且是弱超解。则存在位于$\underline u$与$\bar u$之间的弱解$u_{\min} \le u_{\max}$，且每个满足$\underline u \le u \le \bar u$的弱解$u$位于$u_{\min}$与$u_{\max}$之间。
:::

::: proof
*迭代过程。* 设$J$为一个有界区间，包含$\underline u$和$\bar u$的取值，设$K > 0$为$f$在$J$上的利普希茨常数。函数$g(s) = f(s) + Ks$在$J$上单调递增，弱意义下：$s \le t$蕴含$g(s) \le g(t)$。设$u_0 = \underline u$，设$u_{k+1} \in H_0^1(U)$为线性方程的弱解。
$$ -\Delta u_{k+1} + K u_{k+1} = g(u_k) . $$ {#eq:emx-iterates}
由@thm:ewk-existence第2部分可知它存在，只要$u_k$的值属于$J$，因为此时$g(u_k)$有界。

*迭代值逐渐增大。* 我们通过归纳法证明几乎处处成立$\underline u \le u_k \le u_{k+1} \le \bar u$。我们与@cor:emx-solvability的第一部分进行比较，针对$-\Delta + K$。首先设$k = 0$。在弱意义下有$-\Delta \underline u + K \underline u \le g(\underline u) = -\Delta u_1 + K u_1$。在边界上$\underline u \le u_1$，因为$0 \le (\underline u - u_1)_+ \le \underline u_+ + (u_1)_-$，且右边属于$H_0^1(U)$（见@prop:esb-zero-rules的第2、3部分）。所以$u_0 = \underline u \le u_1$。若$u_{k-1} \le u_k$，则$g(u_{k-1}) \le g(u_k)$，比较可得$u_k \le u_{k+1}$。若$u_k \le \bar u$，则$g(u_k) \le g(\bar u)$。上解满足$-\Delta \bar u + K \bar u \ge g(\bar u)$，且在$\partial U$上仍有$u_{k+1} \le \bar u$，如前所述。因此$u_{k+1} \le \bar u$。

*极限。* 序列$u_k(x)$单调递增，且对几乎所有$x$有界，因此有极限$u(x)$。由控制收敛定理，在$L^2(U)$中有$u_k \to u$和$g(u_k) \to g(u)$。对梯度，将@eq:emx-iterates中的两个方程相减，并用$u_{k+1} - u_{j+1}$作检验函数：
$$ \lVert \nabla (u_{k+1} - u_{j+1}) \rVert^2 \le \lVert g(u_k) - g(u_j) \rVert \, \lVert u_{k+1} - u_{j+1} \rVert \longrightarrow 0 \qquad (j, k \to \infty) . $$
所以$(u_k)$是$H_0^1(U)$中的柯西序列，且在$u_k \to u$中收敛。在@eq:emx-iterates的弱形式中，每一项都收敛。结果为$-\Delta u + K u = g(u)$，即$-\Delta u = f(u)$。

*最小解。* 设$v$是满足$\underline u \le v \le \bar u$的弱解。若$u_k \le v$，则$g(u_k) \le g(v)$，由比较可得$u_{k+1} \le v$。所以$u \le v$，且$u = u_{\min}$。同样，从$u_0 = \bar u$出发的迭代递减到$u_{\max}$。
:::

这被称为**单调迭代**。在等式两边同时加上$K$不改变解，但它使$g$单调递增。函数$u_{\min}$和$u_{\max}$可以不同。

N9中的工具给出了解的两个导数。

::: proposition prop:emx-classical (有界弱解是经典解)
设$f$在$\mathbb{R}$上属于类$C^1$，且$u \in H^1(U)$在$U$中以弱意义有界，满足$-\Delta u = f(u)$。则$u$在$U$上属于类$C^2$，在零测集上作改变后，方程在每一点成立。
:::

::: proof
对于$n = 1$，函数$u'$的弱导数是$-f(u)$，两次积分可得结果。令$n \ge 2$，令$\Phi$为@def:pgn-phi的基本解。

*一个导数。* 设 $B$ 为一个球，包含 $\bar B \subset U$，$g = f(u)$ 在 $B$ 内，$g = 0$ 在外部。则 $g$ 有界。设 $p(x) = \int \Phi(z) g(x - z) \, dz$。设 $p_j$ 为光滑化函数 $g_j \to g$ 的势函数。在 $0$ 附近，函数 $\Phi$ 和 $\partial_i \Phi$ 在 $L^s$ 中对 $1 \le s < \frac{n}{n-1}$ 成立，且 $g_j \to g$ 在 $L^q$ 中对所有 $q < \infty$ 成立。因此，由 @eq:pgn-derivatives 和霍尔德不等式，$p_j$ 和 $\partial_i p_j$ 在紧集上一致收敛，且 $p$ 属于类 $C^1$。由 @thm:pgn-newtonian 得 $-\Delta p_j = g_j$。我们乘以一个检验函数并取极限：$-\int p \, \Delta \psi \, dx = \int g \psi \, dx$ 对 $\psi \in C_c^\infty(B)$ 成立。对 $u$ 也成立。由 @thm:plp-weyl，函数 $u - p$ 在 $B$ 中是调和的。因此，$u$ 在 $B$ 中属于类 $C^1$。

*二阶导数。* 现在$f(u)$在$B$中属于$C^1$类。设$\eta \in C_c^\infty(B)$在较小的球$B'$中满足$\eta = 1$。由@thm:pgn-newtonian，$\eta f(u)$的势函数属于$C^2$类。如前所述，它与$u$的差在$B'$中是调和的。因此$u$在$B'$中属于$C^2$类，且$-\Delta u = f(u)$在该处成立。
:::

## 湖的大小

第一个特征函数的$\varepsilon \varphi_1$倍是一个好的下解，只要它有界。

::: lemma lem:emx-bounded (第一个特征函数是有界的)
设$U$有界且连通，$\varphi_1 > 0$为第一个特征函数。则$\varphi_1$有界。
:::

::: proof
将$\varphi_1$用$0$延拓为$H^1(\mathbb{R}^n)$中的函数。设$\psi \in C_c^\infty(\mathbb{R}^n)$满足$\psi \ge 0$，且设$\eta = \min (\varphi_1 / \varepsilon, 1)$满足$\varepsilon > 0$。则$\psi \eta \in H_0^1(U)$，且$\nabla \varphi_1 \cdot \nabla \eta \ge 0$。所以用$\psi \eta$作检验得$\int \eta \, \nabla \varphi_1 \cdot \nabla \psi \, dx \le \lambda_1 \int \varphi_1 \psi \eta \, dx$。当$\varepsilon \to 0$时，得$\int \nabla \varphi_1 \cdot \nabla \psi \, dx \le \lambda_1 \int \varphi_1 \psi \, dx$。

因此，每个光滑化函数$\phi = \varphi_1 * \rho_j$在$\mathbb{R}^n$上满足$-\Delta \phi \le \lambda_1 \phi$。函数$\phi(x) \, e^{\sqrt{\lambda_1} s}$作为$(x, s) \in \mathbb{R}^{n+1}$的函数，其拉普拉斯算子为$(\Delta \phi + \lambda_1 \phi) e^{\sqrt{\lambda_1} s} \ge 0$，所以它是次调和的。它在$(x, 0)$处的值不超过它在单位球上的平均值。由 Cauchy–Schwarz 不等式得$\phi(x) \le C \lVert \phi \rVert_{L^2(\mathbb{R}^n)} \le C \lVert \varphi_1 \rVert$，其中$C$只依赖于$n$和$\lambda_1$。对$j \to \infty$，同样的界几乎处处对$\varphi_1$成立。
:::

::: proposition prop:emx-logistic (逻辑斯蒂方程)
设$U$有界且连通，且$\mu > 0$。问题@eq:emx-logistic有弱解$u \ge 0$，且$u \ne 0$，当且仅当$\mu > \lambda_1$。这样的解在$U$上属于$C^2$类，且$0 < u < 1$。
:::

::: proof
*$\mu$较小时。* 由@prop:psv-first，第一个特征函数在$U$中无零点，我们选取$\varphi_1 > 0$。设$u \ge 0$为弱解。用$\varphi_1$检验它的方程，用$u$检验$\varphi_1$的方程。这给出
$$ \lambda_1 \int_U u \varphi_1 \, dx = \int_U \nabla u \cdot \nabla \varphi_1 \, dx = \mu \int_U u \varphi_1 \, dx - \mu \int_U u^2 \varphi_1 \, dx . $$ {#eq:emx-logistic-test}
若$u \ne 0$，则最后一个积分为正，且$(\mu - \lambda_1) \int_U u \varphi_1 \, dx > 0$。所以$\mu > \lambda_1$。

*$\mu$较大时。* 设$\mu > \lambda_1$。常数$\bar u = 1$是上解，因为$f(1) = 0$，且在$\partial U$上$1 \ge 0$。设$\underline u = \varepsilon \varphi_1$。当$\varepsilon > 0$很小时，由@lem:emx-bounded有$\varepsilon \varphi_1 \le 1 - \frac{\lambda_1}{\mu}$，从而有$\lambda_1 \varepsilon \varphi_1 \le \mu \, \varepsilon \varphi_1 (1 - \varepsilon \varphi_1)$。所以$\varepsilon \varphi_1 \in H_0^1(U)$是下解。由@thm:emx-iteration知存在解$u$满足$\varepsilon \varphi_1 \le u \le 1$。

*界的估计。* 设$u \ge 0$且$u \ne 0$为弱解。检验函数$(u - 1)_+ \in H_0^1(U)$给出$\lVert \nabla (u - 1)_+ \rVert^2 = \mu \int_U u (1 - u) (u - 1)_+ \, dx \le 0$。所以$u \le 1$。由@prop:emx-classical，$u$属于$C^2$类。我们有$-\Delta u \ge 0$和$u \ge 0$，所以由@cor:emx-positive得$u > 0$。函数$w = 1 - u \ge 0$满足$-\Delta w + \mu u \, w = 0$。所以$w > 0$，即在$U$中有$w = 0$。第二种情况不可能，因为常数$1$不属于$H_0^1(U)$。
:::

在半径为$r$的圆盘中，有$\lambda_1 = 5.783 / r^2$。所以鱼能存活当且仅当$r > 2.405 / \sqrt\mu$。正解也是唯一的（@exr:emx-logistic-unique）。

::: example ex:emx-logistic (水渠里的鱼)
在$U = (0, 1)$上设$\mu = 20 > \pi^2$。下解为取$\varepsilon \le 1 - \frac{\pi^2}{20} = 0.5065$的$\varepsilon \sin \pi x$，上解为$1$。在$[0, 1]$上，函数$f(s) = 20 s (1 - s)$的导数为$20 - 40 s$，所以$K = 20$是 Lipschitz 常数。@fig:emx-iteration中迭代序列的极限在中间处的值为$0.5887$。
:::

::: figure fig:emx-iteration {fig=n11-emx-iteration width=0.95}
图中为兰兰对@eq:emx-iterates在$(0, 1)$上取$K = 20$且$-u'' = 20 u (1 - u)$时的迭代序列。(a) 从$u_0 = 0.1 \sin \pi x$出发，序列递增。曲线为$k = 0, 2, 4, 6, 8$，极限用虚线表示。(b) 从$u_0 = 1$出发，序列递减。曲线为$k = 0, 1, 2, 4, 8$。
:::

::: pitfall pit:emx-order (顺序是必要的)
在$U = (0, 1)$上设$f(s) = 9\pi^2 s + 1$。此方程无解：检验函数$\sin 3\pi x$会给出$0 = \int_0^1 \sin 3\pi x \, dx = \frac{2}{3\pi}$。但$0$是下解，$\bar u = -\frac{9}{8\pi^2} \big( \cos \frac{4\pi}3 (x - \tfrac12) + \tfrac12 \big)$是上解。它在两端都是$0$，且$-\bar u'' - 9\pi^2 \bar u \ge 1$，因为余弦至少为$-\frac12$。这里$\bar u < 0$在$U$中，次序不对。
:::

::: check chk:emx-iteration
1. 为什么$K = 0$不能用于$f(s) = 20 s (1 - s)$的证明中？
2. 找出$-\Delta u = 1 - u^3$在$U$中满足$u = 0$在$\partial U$上的常数下解和常数上解。由此能推出什么？
3. 对于$\mu < 0$，@prop:emx-logistic第1部分的证明不成立。在哪里？此时对于$u > 1$，$f$具有什么符号？
4. 设$u$是@eq:emx-logistic在$(0, 1)$上、当$\mu = 20$时的解。证明：对每个更大的$\mu$，$u$都是下解。关于解能说明什么？
:::
