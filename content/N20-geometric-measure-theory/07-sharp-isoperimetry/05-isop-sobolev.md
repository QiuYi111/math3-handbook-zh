---
title: 锐利的索伯列夫不等式
---

$p = 1$的 Sobolev 不等式用$|\nabla u|$的积分来控制$u$在$L^{n/(n-1)}$中的范数。N11 以常数$\frac{1}{2\sqrt n}$证明了它。当$u = 1_E$时，两边分别是$|E|^{(n-1)/n}$和$P(E)$。所以集合情形的常数最佳值已知，余面积公式把它推广到函数。

::: theorem thm:isop-sobolev ($p = 1$ 的尖锐 Sobolev 不等式)
设$u \in BV(\mathbb{R}^n)$。则$u \in L^{n/(n-1)}(\mathbb{R}^n)$，并且
$$ \lVert u \rVert_{n/(n-1)} \le \frac{1}{n \omega_n^{1/n}} \, |Du|(\mathbb{R}^n) . $$ {#eq:isop-sobolev}
当$u = 1_B$且$B$为球时取等号，所以不可能有更小的常数。
:::

::: proof
设$p = \frac{n}{n-1}$和$\kappa = \frac{1}{n \omega_n^{1/n}}$。

*第 1 步：$u \ge 0$。* 设$g \ge 0$，且$\lVert g \rVert_n = 1$。对有限测度的集合$A$，Hölder 不等式给出$\int_A g \le |A|^{1/p}$。集合$t > 0$时$\{u > t\}$具有有限测度。所以由 Tonelli 定理，@thm:isop-inequality和@thm:fper-coarea
$$ \int u g \, dx = \int_0^\infty \int_{\{u > t\}} g \, dx \, dt \le \int_0^\infty |\{u > t\}|^{1/p} \, dt \le \kappa \int_0^\infty P(\{u > t\}) \, dt = \kappa \, |Du|(\mathbb{R}^n) . $$ {#eq:isop-layers}
设 $w = \min(u, m)$ 与 $m > 0$。它有界且可积，因此 $w \in L^p$。若 $w \ne 0$，则取 $g = w^{p-1} / \lVert w \rVert_p^{p-1}$。因为 $(p - 1) n = p$，它具有 $\lVert g \rVert_n = 1$。所以 $\lVert w \rVert_p = \int w g \le \int u g \le \kappa |Du|(\mathbb{R}^n)$。设 $m \to \infty$。

*第 2 步：任意$u$。* 对$t > 0$，集合$\{|u| > t\}$是$\{u > t\}$与$\{u < -t\}$的并。第二个集合的补集是$\{u \ge -t\}$。除可数个$t$外，它与$\{u > -t\}$都只相差一个零集。由@prop:fper-union和@thm:fper-coarea
$$ |D|u||(\mathbb{R}^n) \le \int_0^\infty P(\{u > t\}) \, dt + \int_0^\infty P(\{u > -t\}) \, dt = |Du|(\mathbb{R}^n) . $$ {#eq:isop-absolute-value}
所以@eq:isop-sobolev对$|u|$成立，意味着它对$u$也成立。情形$u = 1_B$是@thm:isop-inequality中的等号情况。
:::

两个不等式是等价的。我们通过集合的不等式证明了函数情形的不等式。若将$u = 1_E$代入@eq:isop-sobolev，则可得到集合情形的不等式。第7.3节的证明也作了相反的步骤：@prop:isop-functions等于@eq:isop-sobolev，适用于非负函数在$C_c^1(\mathbb{R}^n)$中的情形。

| $n$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- |
| 最佳常数 $\frac{1}{n \omega_n^{1/n}}$ | $0.2821$ | $0.2068$ | $0.1677$ |
| N11 的常数 $\frac{1}{2 \sqrt n}$ | $0.3536$ | $0.2887$ | $0.2500$ |

$W^{1,1}(\mathbb{R}^n)$中不是$0$的函数永远不会取等号，因为由@exr:isop-extremal，只有$1_B$的倍数才能取等号。但对这些函数来说，该常数仍是最佳的。取$u_\varepsilon(x) = \min \big( 1, \frac1\varepsilon (1 + \varepsilon - |x|)^+ \big)$，它在半径$1$与$1 + \varepsilon$之间从$1$降到$0$。则$\int |\nabla u_\varepsilon| = \frac{\omega_n}{\varepsilon} \big( (1 + \varepsilon)^n - 1 \big) \to n \omega_n$，且$\lVert u_\varepsilon \rVert_{n/(n-1)} \to \omega_n^{(n-1)/n}$。

对$1 < p < n$时的$\nabla u$在$L^p$中的范数，最佳常数是另一个，并且存在取等号的函数。Talenti 在下一节用重排找到了它 [@talenti1976]。

::: check chk:isop-sobolev
1. 如果$u$使@eq:isop-sobolev取等号，那么@eq:isop-layers中的哪两个不等式必须取等号？
2. 对$n = 2$和锥$u(x) = (1 - |x|)^+$检验@eq:isop-sobolev。
3. 设$u = 1_{B} - 1_{B'}$为两个半径相同且闭包不相交的球。在@eq:isop-sobolev中是否成立等号？
:::
