---
title: 缓增广义函数的空间
---

$\mathcal{S}(\mathbb{R}^n)$上的泛函，只有当检验函数变化很小时它的值也变化很小时才有用。施瓦茨半范数$\lVert \varphi \rVert_{\alpha, \beta} = \sup |x^\alpha \partial^\beta \varphi|$（@eq:ftr-seminorm）说明了什么叫小变化。对于整数$N \ge 0$，我们把其中有限多个半范数合在一起：
$$ q_N(\varphi) = \sum_{|\alpha| \le N, \, |\beta| \le N} \lVert \varphi \rVert_{\alpha, \beta} . $$ {#eq:tdis-qn}
于是$q_0 \le q_1 \le q_2 \le \cdots$，并且$\varphi_k \to \varphi$在$\mathcal{S}(\mathbb{R}^n)$中当且仅当对每个$N$都有$q_N(\varphi_k - \varphi) \to 0$。因为$(1 + |x|^2)^m$是单项式$x^{2\alpha}$的倍数之和，其中$|\alpha| \le m$，所以存在常数$C_m$，使得
$$ (1 + |x|^2)^m \, |\partial^\beta \varphi(x)| \le C_m \, q_N(\varphi) , \qquad N \ge \max(2m, |\beta|) . $$ {#eq:tdis-weight}

## 定义

第8.1节的两个泛函都能被一个$q_N$控制。对δ函数，$|\varphi(0)| \le \sup |\varphi| = q_0(\varphi)$。对$\mathbb{R}$上的常数$1$，令$m = 1$，由@eq:tdis-weight得$\big| \int \varphi \big| \le C_1 q_2(\varphi) \int \frac{dx}{1 + x^2} = \pi C_1 q_2(\varphi)$。

::: definition def:tdis-tempered (缓增广义函数)
$\mathbb{R}^n$上的**缓增广义函数**是一个线性泛函$T : \mathcal{S}(\mathbb{R}^n) \to \mathbb{C}$，存在常数$C$和整数$N \ge 0$，使得
$$ |T(\varphi)| \le C \, q_N(\varphi) \qquad \text{for all } \varphi \in \mathcal{S}(\mathbb{R}^n) . $$ {#eq:tdis-bound}
$\mathbb{R}^n$上的缓增广义函数构成向量空间$\mathcal{S}'(\mathbb{R}^n)$。
:::

::: lean def:tdis-tempered
:::

这个界与连续性是一回事：$\mathcal{S}(\mathbb{R}^n)$上的线性泛函$T$是缓增的，当且仅当在$\mathcal{S}(\mathbb{R}^n)$中$\varphi_k \to \varphi$蕴含$T(\varphi_k) \to T(\varphi)$。若@eq:tdis-bound成立，则$|T(\varphi_k) - T(\varphi)| \le C q_N(\varphi_k - \varphi) \to 0$。若每一对$C = N = k$都不满足它，则存在$\varphi_k$，使$|T(\varphi_k)| > k \, q_k(\varphi_k)$成立。于是$q_k(\varphi_k) > 0$，且当$k \ge N$时$\theta_k = \varphi_k / (k \, q_k(\varphi_k))$满足$q_N(\theta_k) \le \frac1k$。所以$\theta_k \to 0$，而$|T(\theta_k)| > 1$。

## 缓增广义函数是分布

在@def:lcvx-distribution意义下的$\mathbb{R}^n$分布，是指在$C_c^\infty(\mathbb{R}^n)$上的线性泛函$u$，并且在每个紧集$K$上都有界。对于支撑在$K$中的$\varphi$，$|u(\varphi)|$至多是某个常数乘以范数$p_m(\varphi) = \max_{|\beta| \le m} \sup |\partial^\beta \varphi|$。这里的常数和$m$可能依赖于$K$。

::: lemma lem:tdis-dense (检验函数是稠密的) {lean="none: Mathlib has no density of test functions in the Schwartz space"}
设$\chi \in C_c^\infty(\mathbb{R}^n)$在单位球上满足$\chi = 1$，且设$\varphi \in \mathcal{S}(\mathbb{R}^n)$。则$\varphi_R(x) = \chi(x/R) \, \varphi(x)$在$\mathcal{S}(\mathbb{R}^n)$中当$R \to \infty$趋于$\varphi$。
:::

::: proof
设$R \ge 1$。根据莱布尼茨法则，$\partial^\beta (\varphi_R - \varphi)$是$(\chi(x/R) - 1) \, \partial^\beta \varphi$加上有限个形如$c \, R^{-|\gamma|} (\partial^\gamma \chi)(x/R) \, \partial^{\beta - \gamma} \varphi$的项之和，其中$0 \ne \gamma \le \beta$。所有这些项在$|x| < R$时都为零，且它们的第一因子有常数界。当$|x| \ge R$时，我们有$1 \le |x|^2 / R^2$。因此$|x^\alpha \partial^\beta (\varphi_R - \varphi)(x)|$至多为$\frac{C}{R^2} \sum_{\gamma \le \beta} |x|^2 |x^\alpha \, \partial^{\gamma} \varphi(x)|$，而后者至多为$\frac{C'}{R^2} \, q_N(\varphi)$，其中$N = |\alpha| + |\beta| + 2$。
:::

设$T$以@eq:tdis-bound为界，且$K$位于半径为$R \ge 1$的球内。对于在$K$中有支撑的$\varphi \in C_c^\infty(\mathbb{R}^n)$，有$|x^\alpha \partial^\beta \varphi| \le R^N p_N(\varphi)$当$|\alpha|, |\beta| \le N$成立。因此$|T(\varphi)| \le C' R^N p_N(\varphi)$，且$T$在$C_c^\infty(\mathbb{R}^n)$上的限制是一个分布。该限制不丢失信息：若$T_1 = T_2$在$C_c^\infty(\mathbb{R}^n)$上成立，则对每个$\varphi \in \mathcal{S}(\mathbb{R}^n)$，有$T_1(\varphi) = \lim T_1(\varphi_R) = \lim T_2(\varphi_R) = T_2(\varphi)$，由@lem:tdis-dense可知。所以$\mathcal{S}'(\mathbb{R}^n)$是所有分布空间$\mathcal{D}'(\mathbb{R}^n)$的一个子空间，这是N7所宣布的较小类。测试函数是反向包含的：$C_c^\infty(\mathbb{R}^n) \subset \mathcal{S}(\mathbb{R}^n)$。测试函数越多，对应的泛函越少（@fig:tdis-classes）。

::: figure fig:tdis-classes {fig=n8-tdis-classes width=0.9}
左：检验函数$C_c^\infty$位于施瓦茨空间$\mathcal{S}$内，该空间包含高斯函数$e^{-\pi x^2}$。右：泛函按相反方向嵌套。每个缓增分布都是分布，而$e^x$是一个不是缓增分布的分布。
:::

## 例子

可测函数$g$若对每个$\varphi \in \mathcal{S}(\mathbb{R}^n)$都使$g \varphi$可积，就给出泛函
$$ T_g(\varphi) = \int_{\mathbb{R}^n} g(x) \, \varphi(x) \, dx . $$ {#eq:tdis-function}

::: proposition prop:tdis-examples (函数、测度与主值) {lean="none: this library has only the delta and the functions of `L^p`, not the general measures and the principal value"}
下列都是缓增分布。

1. $T_g$，其中可测函数$g$使得$(1 + |x|^2)^{-m} g$对某个$m$可积。这包括每个$g \in L^p(\mathbb{R}^n)$，其中$1 \le p \le \infty$。若$T_{g_1} = T_{g_2}$，则$g_1 = g_2$几乎处处成立。
2. $\mu(\varphi) = \int \varphi \, d\mu$，其中 Borel 测度$\mu \ge 0$满足：对某个$m$，有$\int (1 + |x|^2)^{-m} \, d\mu < \infty$。这包括每个有限测度，以及点$a$处的 delta 函数$\delta_a(\varphi) = \varphi(a)$。
3. 在$\mathbb{R}$上，主值$\operatorname{pv} \frac1x$，将$\varphi$映射到$\lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx = \int_0^\infty \frac{\varphi(x) - \varphi(-x)}{x} \, dx$。
:::

::: proof
第一部分和第二部分。由@eq:tdis-weight与$\beta = 0$，得$\int |g \varphi| \le C_m \, q_{2m}(\varphi) \int (1 + |x|^2)^{-m} |g| \, dx$。$\mu$的界相同，只是将$|g| \, dx$替换为$d\mu$。若$g \in L^p$，则取$2m > n$。于是$(1 + |x|^2)^{-m}$在极坐标下有界且可积（@thm:cvar-polar），故属于$L^{p'}$，并可应用霍尔德不等式（@thm:lsp-holder）。

设 $T_{g_1} = T_{g_2}$ 和 $g = g_1 - g_2$。则 $g$ 在每个球上可积，且 $\int g \varphi = 0$ 对每个 $\varphi \in C_c^\infty(\mathbb{R}^n)$ 成立。对于如 @lem:tdis-dense 中的 $\chi$，可积函数 $f = \chi(\cdot/R) \, g$ 满足 $\int f(y) \, \rho_\varepsilon(x - y) \, dy = 0$ 对所有 $x$ 和每个光滑核函数 $\rho_\varepsilon$（@def:lsp-mollifier）成立。这些卷积在 $L^1$ 中依 @prop:lsp-mollify 趋于 $f$。因此 $f = 0$ 几乎处处成立，且 $g = 0$ 在半径为 $R$ 的球上几乎处处成立，对每个 $R$。

第3部分：$x \ge \varepsilon$和$x \le -\varepsilon$上的两个积分相加等于$\int_\varepsilon^\infty \frac{\varphi(x) - \varphi(-x)}{x} \, dx$。对实部和虚部分别应用中值定理，被积函数的绝对值最多为$4 \sup |\varphi'|$。对于$x \ge 1$，其绝对值最多为$\frac{2}{x^2} \sup |y \varphi(y)|$。因此极限存在，且其绝对值不超过$4 \sup |\varphi'| + 2 \sup |y \varphi(y)| \le 4 q_1(\varphi)$。
:::

由第1部分可知，我们可以将$g$表示为$T_g$，从现在起我们采用这种写法。函数$\frac1x$在$0$附近不可积，因此采用主值代替。

::: definition def:tdis-temperate-growth (缓增增长)
$\mathbb{R}^n$上的**缓增函数**是一个函数$g : \mathbb{R}^n \to \mathbb{C}$，具有所有阶导数，并且对每个多重指标$\beta$，存在$C$和$m$，使得
$$ |\partial^\beta g(x)| \le C \, (1 + |x|^2)^m \qquad \text{for all } x . $$ {#eq:tdis-temperate}
:::

::: lean def:tdis-temperate-growth
:::

$C$和$m$可以依赖于$\beta$。多项式具有缓增增长，对实$s$而言，$e^{2\pi i a \cdot x}$和$(1 + |x|^2)^{s/2}$也具有缓增增长。$e^{i\pi |x|^2}$也是如此，尽管它的$k$阶导数增长得像$|x|^k$。函数$\sin(e^x)$在$\mathbb{R}$上光滑且有界，但它的导数$e^x \cos(e^x)$不能用多项式来界定。所以它不具有缓增增长。由@prop:tdis-examples的第1部分可知，每个缓增增长函数都是缓增分布。

## 不是缓增分布的分布

函数$e^x$在有界区间上可积，所以$u(\varphi) = \int e^x \varphi(x) \, dx$是$\mathbb{R}$上的分布。我们证明没有缓增分布与$u$在$C_c^\infty(\mathbb{R})$上一致。$u$的缓增延拓不一定由积分给出。因此，我们需要$C_c^\infty(\mathbb{R})$中的检验函数来突破每个界@eq:tdis-bound。

设$\psi \in C_c^\infty(\mathbb{R})$满足$\psi \ge 0$、$\psi \ne 0$，且支撑在$[0, 1]$内；并令$\varphi_k(x) = e^{-k/2} \psi(x - k)$，其中$k = 1, 2, \dots$。在支撑集$|x| \le k + 1$上，所以对每个$N$都有$q_N(\varphi_k) \le C_N e^{-k/2} (k + 1)^N \to 0$。因此在$\mathcal{S}(\mathbb{R})$中$\varphi_k \to 0$。但是
$$ u(\varphi_k) = e^{-k/2} \int e^x \psi(x - k) \, dx = e^{k/2} \int_0^1 e^x \psi(x) \, dx \to \infty . $$ {#eq:tdis-not-tempered}
若缓增的$T$在$C_c^\infty(\mathbb{R})$上满足$T = u$，就会有$T(\varphi_k) \to 0$。@fig:tdis-not-tempered展示了$(0, 1)$上$\psi(x) = e^{4 - 1/(x(1 - x))}$的情形，其中$\int_0^1 e^x \psi = 0.6389$。当$k = 2, 4, 6, 8$时，$u(\varphi_k)$的值依次为$1.7367$、$4.7207$、$12.8323$和$34.8818$。

::: figure fig:tdis-not-tempered {fig=n8-tdis-not-tempered width=0.95}
左：检验函数$\varphi_k(x) = e^{-k/2} \psi(x - k)$，其中$k = 0, \dots, 4$，高度为$e^{-k/2}$。右：乘积$e^x \varphi_k(x)$，其面积$u(\varphi_k)$增长得像$e^{k/2}$。
:::

大的值并不是失败的唯一原因，大小也可能被振荡掩盖。@exr:tdis-not-tempered表明$e^x \cos(e^x)$是缓增的，尽管它在许多点上大到与$e^x$一样。

::: check chk:tdis-definition
1. 在$\mathbb{R}$上，对$T(\varphi) = \varphi'(2)$，在@eq:tdis-bound中求出$C$和$N$。
2. $\log |x|$是$\mathbb{R}$上的缓增分布吗？
3. $e^{-x}$是否具有缓增增长，其中$x \in \mathbb{R}$？$e^{ix^3}$呢？
:::
