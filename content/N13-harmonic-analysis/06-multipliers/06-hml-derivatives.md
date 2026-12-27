---
title: 导数
---

导数$\partial^\beta$的符号为$(2\pi i \xi)^\beta$，该符号无界。但这样的符号之商可以有界，从而一个导数可控制另一个导数。例如$\partial_i \partial_j u = T_m \Delta u$与$m = \xi_i \xi_j / |\xi|^2$。我们利用这一点来比较两种表述方式，说明$u$在$L^p$上具有$k$阶导数。

对于$s \in \mathbb{R}$，令$\langle \xi \rangle = (1 + |\xi|^2)^{1/2}$，并令$J_s$是$\mathcal{S}'(\mathbb{R}^n)$上符号为$\langle \xi \rangle^s$的算子。该符号具有缓增增长，且$J_s J_t = J_{s+t}$。所以$J_s$是双射，逆为$J_{-s}$。

::: definition def:hml-bessel-potential (贝塞尔势空间) {lean="none: Mathlib has these operators on tempered distributions but not the spaces for p other than 2"}
设 $1 < p < \infty$ 和 $s \in \mathbb{R}$。**贝塞尔势空间** $H^{s,p}(\mathbb{R}^n)$ 是所有满足 $u \in \mathcal{S}'(\mathbb{R}^n)$ 且具有 $J_s u \in L^p(\mathbb{R}^n)$ 的函数构成的空间。其范数为 $\lVert u \rVert_{H^{s,p}} = \lVert J_s u \rVert_p$。
:::

映射$J_s$是从$H^{s,p}$到$L^p$的等距同构，所以$H^{s,p}$是巴拿赫空间。当$p = 2$时，它就是空间$H^s$，即@def:tdis-sobolev。空间$H^{s,p}$中的函数是满足$f \in L^p$的$J_{-s} f$，而$J_{-s} f$是$f$的贝塞尔势。

::: example ex:hml-bessel-kernel ($n = 1$和$s = 2$的核)
设$G(x) = \pi e^{-2\pi |x|}$在$\mathbb{R}$上。则
$$ \hat G(\xi) = \pi \int_0^\infty \big( e^{-2\pi x (1 + i\xi)} + e^{-2\pi x (1 - i\xi)} \big) \, dx = \frac12 \Big( \frac{1}{1 + i\xi} + \frac{1}{1 - i\xi} \Big) = \frac{1}{1 + \xi^2} . $$ {#eq:hml-bessel-kernel}
所以$J_{-2} f = f * G$，且$\int G \, dx = \hat G(0) = 1$。由@ex:hml-positive，$J_{-2}$在$L^p$上的范数为$1$，对所有$p$成立。函数$u = f * G$满足$u - \frac{1}{4\pi^2} u'' = f$。按本书的尺度，$J_2 = I - \frac{1}{4\pi^2} \Delta$，因为$\Delta$的符号是$-4\pi^2 |\xi|^2$。伸缩$x \mapsto 2\pi x$把它变成$I - \Delta$。
:::

第二种方法使用导数本身。

::: definition def:hml-wkp ($L^p$中的导数) {lean="none: Mathlib has no Sobolev spaces with weak derivatives on Rn for general p"}
设$k \ge 0$为整数，且$1 \le p \le \infty$。空间$W^{k,p}(\mathbb{R}^n)$由函数$u \in L^p(\mathbb{R}^n)$组成，其分布意义下的导数$\partial^\beta u$对$|\beta| \le k$属于$L^p(\mathbb{R}^n)$。其范数为$\lVert u \rVert_{W^{k,p}} = \sum_{|\beta| \le k} \lVert \partial^\beta u \rVert_p$。
:::

::: theorem thm:hml-bessel-potential (这两个空间相等) {lean="none: new; Mathlib has no multiplier theorem on Lp"}
设 $1 < p < \infty$，且设 $k \ge 0$ 和 $n \ge 1$ 为整数。对于 $u \in \mathcal{S}'(\mathbb{R}^n)$，下列条件等价。

1. $u \in H^{k,p}(\mathbb{R}^n)$.
2. $u \in W^{k,p}(\mathbb{R}^n)$.
3. $u \in L^p(\mathbb{R}^n)$ 和 $\partial_j^k u \in L^p(\mathbb{R}^n)$ 用于 $j = 1, \dots, n$。

存在一个仅依赖于$k$、$p$和$n$的常数$C$，使得对这些$u$成立。
$$ \tfrac1C \lVert u \rVert_{H^{k,p}} \le \lVert u \rVert_p + \sum_{j=1}^n \lVert \partial_j^k u \rVert_p \le (n + 1) \lVert u \rVert_{W^{k,p}} \le C \lVert u \rVert_{H^{k,p}} . $$ {#eq:hml-bessel-equivalence}
:::

所以最高阶的纯导数控制所有混合导数和所有中间阶导数。证明把每个运算写成乘子，并检验米赫林条件。为避免写出很长的高阶导数，我们先收集那些各阶导数大小合适的符号。

::: proof
*阶数*。若一个光滑函数$g$在$\mathbb{R}^n$上具有阶数$r \in \mathbb{R}$，当且仅当$|\partial^\gamma g(\xi)| \le C_\gamma \langle \xi \rangle^{r - |\gamma|}$对所有$\xi$和$\gamma$成立。我们使用四个事实。

- 次数不超过$d$的多项式具有阶$d$。
- 如果$g$和$h$的阶分别为$r$和$s$，则$gh$的阶为$r + s$，由乘积法则可知。
- 设$g > 0$的阶为$r$，具有$g \ge c \langle \xi \rangle^r$，$c > 0$，且设$a \in \mathbb{R}$。则$g^a$的阶为$ar$，因为$\partial^\gamma g^a$是若干项$C g^{a - l} \, \partial^{\gamma_1} g \cdots \partial^{\gamma_l} g$的和，这些项具有$\gamma_1 + \dots + \gamma_l = \gamma$。特别地，$\langle \xi \rangle^s = (1 + |\xi|^2)^{s/2}$的阶为$s$。
- 一个阶数为$r \le 0$的函数满足@eq:hml-mikhlin，因为$\langle \xi \rangle^{r - |\gamma|} \le |\xi|^{-|\gamma|}$。由@thm:hml-mikhlin可知，它属于$\mathcal{M}_p$。在$\mathcal{S}$上，@def:fpde-multiplier两种情形的算子一致。两者均从$L^p$连续到$\mathcal{S}'$，因此在$L^p$上一致。

从1到2。设$f = J_k u \in L^p$。对于$|\beta| \le k$，我们有$\partial^\beta u = T_a f$，其中$a(\xi) = (2\pi i \xi)^\beta \langle \xi \rangle^{-k}$。这个函数的阶为$|\beta| - k \le 0$。因此$\lVert \partial^\beta u \rVert_p \le C \lVert f \rVert_p$，这给出了@eq:hml-bessel-equivalence的最后一项不等式。

从 2 到 3。这由定义成立，且得出中间不等式。

从3到1。设$k \ge 1$和$D(\xi) = 1 + \sum_j \xi_j^{2k}$。函数$\sum_j \xi_j^{2k}$在单位球面上是齐次且正的，因此$D \ge c \langle \xi \rangle^{2k}$存在某个$c > 0$。我们将
$$ \langle \xi \rangle^k = b_0(\xi) + \sum_{j=1}^n b_j(\xi) \, \xi_j^k , \qquad b_0 = \frac{\langle \xi \rangle^k}{D} , \quad b_j = \frac{\langle \xi \rangle^k \xi_j^k}{D} . $$ {#eq:hml-split}
由上述事实可知，$b_0$的阶为$k - 2k = -k$，$b_j$的阶为$k + k - 2k = 0$。因此它们全部属于$\mathcal{M}_p$。$\partial_j^k$的符号是$(2\pi i \xi_j)^k$。故
$$ J_k u = T_{b_0} u + (2\pi i)^{-k} \sum_{j=1}^n T_{b_j} \partial_j^k u . $$
右边是$L^p$，其范数至多为$C \big( \lVert u \rVert_p + \sum_j \lVert \partial_j^k u \rVert_p \big)$。对于$k = 0$无需证明。
:::

::: pitfall
对于$p = 1$和$p = \infty$，证明失效，因为$b_j$一般不在$\mathcal{M}_1$中。对于$n \ge 2$和$k \ge 1$，结果也失败了[@stein1970，第五章]。@exr:hml-l1说明了一个原因：$\Delta u \in L^1$无法控制$\partial_1^2 u$在$L^1$中。
:::

同样的论证适用于椭圆方程。若$P(\xi)$是关于$|P(\xi)| \ge c \langle \xi \rangle^k$的多项式，次数为$k$，则$u = T_{1/P} f$在$L^p$中所有阶数不超过$k$的导数在$f \in L^p$时存在。N11将这一结论推广到具有变量系数和定义在域上的方程。

::: check chk:hml-derivatives
1. 对于哪些 $p$ 与 $1 < p < \infty$，成立 $\delta_0 \in H^{-2,p}(\mathbb{R})$？
2. 证明 $\lVert \partial_1 u \rVert_p \le C (\lVert u \rVert_p + \lVert \Delta u \rVert_p)$ 对于 $1 < p < \infty$ 和 $u \in \mathcal{S}(\mathbb{R}^n)$。
3. 哪一步证明使用了$k$是整数这一事实？
:::
