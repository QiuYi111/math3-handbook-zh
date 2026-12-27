---
title: 自伴算子的函数
---

设$A$为自伴算子，其投影值测度为$E$，谱测度为$\mu_x$。第四章定义了对任意博雷尔集$f$（@def:spub-functional-calculus）的$f(A) = \int f \, dE$，并证明了其代数性质（@prop:spub-integral），对于有界$f$，这些性质等同于@thm:spbd-borel-calculus的性质。本节补充当$f(A)$为有界时，函数如何复合，以及$f(A)$在极限情况下的行为。一个集合$N$满足$E(N) = 0$称为$E$-零集，而$\lVert f \rVert_{E, \infty}$（可能为$\infty$）是满足$|f| \le C$在$E$-零集外成立的最小$C$。由于$E(\mathbb{R} \setminus \sigma(A)) = 0$由@prop:spub-spectrum-support得出，故有$\lVert f \rVert_{E, \infty} \le \sup_{\sigma(A)} |f|$。

::: proposition prop:ston-calculus-rules (微积分的规则)
设$f$、$g$和$f_n$是定义在$\mathbb{R}$上的博雷尔函数。

1. $f(A)$有界当且仅当$\lVert f \rVert_{E, \infty} < \infty$。此时$D(f(A)) = \mathcal{H}$，且$\lVert f(A) \rVert = \lVert f \rVert_{E, \infty}$。
2. 若$f$是实值函数，则$f(A)$是自伴算子，其投影值测度为$\Omega \mapsto E(f^{-1}(\Omega))$，且$g(f(A)) = (g \circ f)(A)$。
3. 若$f_n \to f$逐点成立，且对某个博雷尔函数$F$有$|f_n| \le F$，则对每个$x \in D(F(A))$都有$f_n(A) x \to f(A) x$。特别地，有界逐点极限给出强极限：若$\sup_n \sup_\lambda |f_n(\lambda)| < \infty$，则$f_n(A) \to f(A)$强收敛。
:::

::: proof
*第1部分。* 若在一个 $E$-零测集 $N$ 之外有 $|f| \le C$，则对每个 $x$ 都有 $\mu_x(N) = 0$ 和 $\int |f|^2 \, d\mu_x \le C^2 \lVert x \rVert^2$，所以由 @eq:spub-unbounded-norm 得 $D(f(A)) = \mathcal{H}$ 和 $\lVert f(A) x \rVert \le C \lVert x \rVert$。反之，设 $\lVert f(A) x \rVert \le C \lVert x \rVert$ 定义在 $D(f(A))$ 上，并假设 $\{ |f| > C \}$ 不是 $E$-零测集。那么对某个 $m$，$\Omega_m = \{ C < |f| \le m \}$ 也不是。对值域 $E(\Omega_m)$ 中的 $x \ne 0$，$\mu_x$ 集中在 $\Omega_m$ 上，所以 $x \in D(f(A))$ 和 $\lVert f(A) x \rVert^2 = \int_{\Omega_m} |f|^2 \, d\mu_x > C^2 \mu_x(\Omega_m) = C^2 \lVert x \rVert^2$，矛盾。因此在一个 $E$-零测集之外有 $|f| \le C$，而这两个界给出范数。

*第2部分.* 由@prop:spub-integral，$f(A)$是自伴算子。设$\varphi = f$在@lem:spub-image中成立。则$F = f_* E$、$F(\Omega) = E(f^{-1}(\Omega))$是$\mathbb{R}$上的投影值测度，且满足$\int \lambda \, dF(\lambda) = \int f \, dE = f(A)$。由@thm:spub-spectral中的唯一性，$F$是$f(A)$的测度。于是再由@lem:spub-image得$g(f(A)) = \int g \, dF = \int (g \circ f) \, dE = (g \circ f)(A)$，且定义域相同。

*第3部分.* 又有$|f| \le F$，所以$x \in D(F(A))$属于$D(f_n(A))$和$D(f(A))$。由@prop:spub-integral的第4部分和@eq:spub-unbounded-norm，得$\lVert f_n(A) x - f(A) x \rVert^2 = \int |f_n - f|^2 \, d\mu_x$；由控制收敛定理和界$4 F^2$，它趋于$0$。对有界$f_n$，取$F$为常数。
:::

$f(A)$的谱可由$f$和$E$读出。设$f$的$E$-本质值域是满足以下条件的$z \in \mathbb{C}$组成的集合：对每个$\varepsilon > 0$都有$E(\{ \lambda : |f(\lambda) - z| < \varepsilon \}) \ne 0$。对于$L^2(X, \mu)$上的$A = M_g$，其中$E(\Omega) = M_{\chi_\Omega \circ g}$（@ex:spub-multiplication-pvm），它是$f \circ g$（@def:ubd-essential-range）的本质值域。

::: proposition prop:ston-spectral-mapping (谱映射)
对每个博雷尔函数$f$，$\sigma(f(A))$是$f$的$E$-本质值域。若$f$连续，则$\sigma(f(A))$是$f(\sigma(A))$的闭包。
:::

证明见@exr:ston-spectral-mapping。闭包是必要的：取$L^2(\mathbb{R})$上的$A = M_x$和$f = \arctan$，则$f(\sigma(A)) = (-\frac\pi2, \frac\pi2)$，而$\sigma(f(A)) = [-\frac\pi2, \frac\pi2]$。

## 热算子与欧拉方案

设$A \ge 0$，即$\langle x, A x \rangle \ge 0$在$D(A)$上成立，等价于$\sigma(A) \subset [0, \infty)$（@exr:spub-positive）。对$t \ge 0$，由第1部分得$\lVert e^{-tA} \rVert \le 1$。对$u' = -A u$，隐式欧拉格式取步长$t/n$，把$u$换为$(1 + \frac tn A)^{-1} u$；经$n$步后，在范数下收敛到$e^{-tA}$，误差与$t$和$A$都无关。

::: proposition prop:ston-euler (欧拉公式)
设 $A \ge 0$。则 $(1 + \frac tn A)^{-1}$在 $t \ge 0$上有界，且
$$ \sup_{t \ge 0} \lVert ( 1 + \tfrac tn A )^{-n} - e^{-tA} \rVert \le \delta_n = \sup_{s \ge 0} | ( 1 + \tfrac sn )^{-n} - e^{-s} | \to 0 . $$ {#eq:ston-euler}
:::

::: proof
设$r(\lambda) = (1 + \frac tn \lambda)^{-1}$对$\lambda \ge 0$和$r = 0$在$(-\infty, 0)$上成立，且为$E$-零集。则$r(A)$由第1部分有界，且由@prop:spub-integral的第3部分得$(1 + \frac tn A) r(A) = ((1 + \frac tn \lambda) r)(A) = I$与$r(A) (1 + \frac tn A) \subset I$的界限。因此$r(A) = (1 + \frac tn A)^{-1}$，而第1部分给出$\lVert r(A)^n - e^{-tA} \rVert \le \sup_{\lambda \ge 0} |r(\lambda)^n - e^{-t\lambda}| \le \delta_n$。尚需证明$\delta_n \to 0$。设$\varepsilon > 0$和$S = 1/\varepsilon$。两项均属于$[0, (1 + s)^{-1}]$，因为$(1 + \frac sn)^n$随$n$增加，故在$[0, \varepsilon]$中对$s \ge S$成立。对于$s \le S$，$0 \le s - n \log(1 + \frac sn) \le \frac{s^2}{2n}$，由$y - \frac{y^2}{2} \le \log(1 + y) \le y$对$y \ge 0$，以及$|e^{-a} - e^{-b}| \le |a - b|$对$a, b \ge 0$得出。因此$\delta_n \le \max(\varepsilon, \frac{S^2}{2n})$，当$n$充分大时，其值不超过$\varepsilon$。
:::

@exr:ston-euler-rate将此结果进一步细化为$\delta_n \le 1/n$。

::: example ex:ston-heat-contraction (热半群是收缩)
设$H = -\Delta$在$H^2(\mathbb{R}^d)$上且在$T(t) = e^{-tH}$上对$t \ge 0$成立，乘子为$e^{-4\pi^2 t |\xi|^2}$的@eq:ston-free-groups。则$T(t)$是压缩映射，$T(s) T(t) = T(s + t)$，$T(t) u \to u$由$t \to 0$根据@prop:ston-calculus-rules的第3部分得出，且$\lVert (1 - \frac tn \Delta)^{-n} - T(t) \rVert \le \delta_n$对所有$t \ge 0$成立。在维度$1$中，一步$(1 + 4\pi^2 h |\xi|^2)^{-1}$结合$h = t/n$是正核$(2 \sqrt h)^{-1} e^{-|x| / \sqrt h}$的变换，而在每一维中，它都是正贝塞尔核的变换。因此每一步保持函数为正，极限$T(t)$也保持函数为正。
:::

## 乘数与分数次幂

对于$-\Delta$，微积分恰好给出 N8 在$L^2$上仅依赖$|\xi|$的傅里叶乘子（@def:fpde-multiplier），其有界性可用勒贝格测度判断。

::: proposition prop:ston-multiplier (拉普拉斯算子的乘子)
设$m$是$[0, \infty)$上的博雷尔函数。则$m(-\Delta) = \mathcal{F}^{-1} M_{\tilde m} \mathcal{F}$，其中$\tilde m(\xi) = m(4\pi^2 |\xi|^2)$，定义域为$\{ u \in L^2(\mathbb{R}^n) : \tilde m \hat u \in L^2 \}$。它有界当且仅当$m$在$[0, \infty)$的勒贝格零集外有界；此时$m(-\Delta) = T_{\tilde m}$，其中$\lVert m(-\Delta) \rVert = \operatorname{ess\,sup} |m|$。
:::

::: proof
第一条结论是@eq:spub-laplacian-calculus，其定义域来自@ex:spub-multiplication-pvm。由@prop:spub-laplacian，$E(\Omega) = 0$当且仅当集合$\{ \xi : 4\pi^2 |\xi|^2 \in \Omega \}$的勒贝格测度为$0$。在极坐标（@thm:cvar-polar）下，取$\lambda = 4\pi^2 r^2$，该测度是常数乘以$\int_{\Omega \cap (0, \infty)} \lambda^{n/2 - 1} \, d\lambda$，它恰在$\Omega \cap (0, \infty)$为勒贝格零集时为零。所以$E$-零集就是勒贝格零集，即$\lVert m \rVert_{E, \infty} = \operatorname{ess\,sup} |m|$，再由@prop:ston-calculus-rules的第1部分完成证明。
:::

在$L^p$上，当$p \ne 2$时，有界性是个难题，N13 讨论了它。对$A \ge 0$和$0 < s < 1$，设$A^s = f(A)$，其中$f(\lambda) = \lambda^s$定义在$[0, \infty)$上。它是自伴算子，$A^s \ge 0$，且由于$\lambda^{2s} \le 1 + \lambda^2$而有$D(A) \subset D(A^s)$。作代换$u = t\lambda$并分部积分，对$\lambda \ge 0$得
$$ \lambda^s = \frac{s}{\Gamma(1 - s)} \int_0^\infty (1 - e^{-t\lambda}) \, t^{-1-s} \, dt , $$ {#eq:ston-subordination}
因为$\int_0^\infty (1 - e^{-u}) u^{-1-s} \, du = \frac1s \int_0^\infty e^{-u} u^{-s} \, du = \Gamma(1 - s)/s$。这是从属公式：它通过热算子写出$A^s$。

::: proposition prop:ston-fractional (分数次幂)
设$A \ge 0$且$0 < s < 1$。对$x \in D(A)$，
$$ A^s x = \frac{s}{\Gamma(1 - s)} \int_0^\infty (x - e^{-tA} x) \, t^{-1-s} \, dt , $$ {#eq:ston-fractional}
其中积分在范数意义下收敛。对于$A = -\Delta$在$L^2(\mathbb{R}^n)$上，$(-\Delta)^s$是乘子$(2\pi |\xi|)^{2s}$，其定义域为$H^{2s}(\mathbb{R}^n)$（@def:tdis-sobolev）。
:::

证明见@exr:ston-fractional@eq:ston-fractional只需热算子，所以第六章把它用于区域上的狄利克雷拉普拉斯算子，那里没有傅里叶变换。

::: check chk:ston-calculus
1. 设$A \ge 0$且$\sigma(A) = [0, \infty)$，求$\sigma(e^{-A})$和$\sigma(A^{1/2})$。
2. 设 $A \ge 0$ 和 $a = \min \sigma(A)$。利用 @prop:ston-calculus-rules 的第1部分证明 $\lVert e^{-A} \rVert = e^{-a}$。
:::
