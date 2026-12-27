---
title: 最值原理
---

本节中，$A$在$\mathcal{H}$上自伴，且有下界$m$，在$Q(A)$上的闭形式为$q$。对$k \ge 1$，令
$$ \mu_k(A) = \inf_{L} \, \sup \Big\{ \frac{q(u)}{\lVert u \rVert^2} : u \in L , \ u \ne 0 \Big\} , $$ {#eq:mmax-mu}
其中$L$遍历$Q(A)$的$k$维子空间；若没有这样的子空间，则取$\mu_k(A) = \infty$。令$\Sigma = \inf \sigma_{ess}(A)$，若$\sigma_{ess}(A) = \emptyset$则取$\Sigma = \infty$。

由@thm:qfrm-representation和@prop:spub-integral的第3部分，以及$q(u) = \int (t - m) \, d\mu_u(t) + m \lVert u \rVert^2$，即
$$ q(u) = \int t \, d\mu_u(t) \qquad (u \in Q(A)) . $$ {#eq:mmax-form-measure}
由于$\mu_u(\Omega) = \lVert E(\Omega) u \rVert^2$，这就得到关于$t \in \mathbb{R}$的两个不等式。若$u \in \operatorname{ran} E((-\infty, t])$，则$\mu_u$集中在$[m, t]$上，所以$\int s^2 \, d\mu_u(s) < \infty$、$u \in D(A)$和$q(u) \le t \lVert u \rVert^2$。若$u \in Q(A)$且$E((-\infty, t)) u = 0$，则$\mu_u$集中在$[t, \infty)$上，且$q(u) \ge t \lVert u \rVert^2$。

由@def:essp-essential可知，在$\Sigma$以下只有有限重数的孤立特征值。任何$t < \Sigma$以下都只有有限个特征值，因为若在$[m, t]$中有聚点，由@prop:essp-characterization的第3部分，该聚点会在$\sigma_{ess}(A)$中。因此把它们按升序排列，计入重数，
$$ \lambda_1 \le \lambda_2 \le \cdots < \Sigma , $$ {#eq:mmax-list}
一个有限或无限的列表。对于$t < \Sigma$，$E((-\infty, t])$是对应特征值$\le t$的特征投影之和（第@prop:spub-spectrum-support部分的第2点），因此其秩是具有$j$的$\lambda_j \le t$的数量，而$E((-\infty, t))$的秩则是具有$\lambda_j < t$的数量。

::: theorem thm:mmax-min-max (最值原理)
设$A$为自伴且有下界，其谱列表为@eq:mmax-list。对每一个$k \ge 1$：

1. 如果列表至少有$k$个条目，则$\mu_k(A) = \lambda_k$，且@eq:mmax-mu中的下确界在$\lambda_1, \ldots, \lambda_k$的$k$个正交特征向量的张成空间上取得；
2. 如果列表的条目少于$k$个，则$\mu_k(A) = \Sigma$。

所以$\mu_1(A) \le \mu_2(A) \le \cdots$，$\mu_1(A) = \inf \sigma(A)$，且当$k \to \infty$时，$\mu_k(A) \to \Sigma$。
:::

::: proof
*两个界。* 设 $t \in \mathbb{R}$。若 $\operatorname{ran} E((-\infty, t])$的维数至少为 $k$，取其一个维数为 $k$的子空间 $L$。则 $L \subset D(A) \subset Q(A)$ 和 $q(u) \le t \lVert u \rVert^2$ 在 $L$上成立，因此 $\mu_k(A) \le t$。若 $\operatorname{ran} E((-\infty, t))$的维数小于 $k$，令 $L \subset Q(A)$的维数为 $k$。从 $L$到该像空间的线性映射 $u \mapsto E((-\infty, t)) u$有非零核，因此存在某些 $u \in L$、$u \ne 0$，使得 $E((-\infty, t)) u = 0$ 且 $q(u) \ge t \lVert u \rVert^2$。所以对每一个这样的 $L$的上确界至少为 $t$，且 $\mu_k(A) \ge t$。

*第1部分。* 设$t = \lambda_k$。$E((-\infty, \lambda_k])$的秩至少为$k$，$E((-\infty, \lambda_k))$的秩至多为$k - 1$，因为低于$\lambda_k$的只有$\lambda_1, \ldots, \lambda_{k-1}$。由这两个界得$\mu_k(A) = \lambda_k$。在特征向量的张成空间$L$上，当$u = \sum_j c_j e_j$时$q(u) = \sum_j \lambda_j |c_j|^2 \le \lambda_k \lVert u \rVert^2$，所以$L$的上确界为$\lambda_k$。

*第二部分.* 这个列表有 $K < k$ 项。对于 $t < \Sigma$，$E((-\infty, t))$ 的秩至多为 $K$，因此 $\mu_k(A) \ge t$，且 $\mu_k(A) \ge \Sigma$。若 $\Sigma < \infty$，则 $\Sigma \in \sigma_{ess}(A)$，这是闭合的。对于 $t > \Sigma$ 和 $\varepsilon = t - \Sigma$，区间 $(\Sigma - \varepsilon, \Sigma + \varepsilon)$ 包含于 $(-\infty, t]$，且 $E((\Sigma - \varepsilon, \Sigma + \varepsilon))$ 的秩为无穷大（由 @prop:essp-characterization 的第2部分可知）。所以 $\mu_k(A) \le t$，且 $\mu_k(A) \le \Sigma$。

*其余部分。* $\lambda_k$递增，且始终小于$\Sigma$，所以$\mu_k$递增。若列表为空，则$\sigma(A) \subset [\Sigma, \infty)$，$\mu_1 = \Sigma = \inf \sigma(A)$；否则$\mu_1 = \lambda_1 = \inf \sigma(A)$。若列表有限，则对充分大的$k$有$\mu_k = \Sigma$。若列表无限，如上所示，每个$t < \Sigma$以下只有有限个$\lambda_j$。所以对充分大的$k$有$\lambda_k \ge t$，且$\lambda_k \to \Sigma$，当$\Sigma = \infty$时也成立。
:::

这是**半有界算子的极小-极大原理**。在紧算子情形下，它表现为@thm:cst-min-max：对一个紧自伴$T$，将其作用于$-T$，该对象具有$\sigma_{ess}(-T) \subset \{0\}$，其$\mu_k(-T)$是$T$的正特征值并改变符号，或等价于$0$。在有限维情形下，它表现为@thm:man-courant-fischer。公式@eq:mmax-mu不涉及特征向量：在$Q(A)$中任意一组$k$个线性无关的函数可对$\mu_k(A)$进行上界估计，而$\mu_k(A) < \Sigma$意味着$A$至少有$k$个特征值低于$\Sigma$（@fig:mmax-principle）。

::: figure fig:mmax-principle {fig=n12-mmax-principle width=0.95}
$A = -\frac{d^2}{dx^2} - 6 \operatorname{sech}^2 x$的极小极大值。（a）谱：特征值$-4$和$-1$，以及本质谱$[0, \infty)$。（b）$\mu_k(A)$随$k$的变化：$\mu_1 = -4$和$\mu_2 = -1$是特征值，且对每个$k \ge 3$都有$\mu_k = \Sigma = 0$。
:::

紧支撑光滑函数比整个形式域中的函数更适合做试函数；任何形式核都可以用。

::: proposition prop:mmax-core (形式核上的极小极大原理)
设$C$为$q$的形式核。则对任意$k \ge 1$，
$$ \mu_k(A) = \inf_{L \subset C, \ \dim L = k} \, \sup \Big\{ \frac{q(u)}{\lVert u \rVert^2} : u \in L , \ u \ne 0 \Big\} . $$
:::

::: proof
称右边为 $\mu_k^C$。由于 $C \subset Q(A)$、$\mu_k^C \ge \mu_k(A)$。反过来，设 $L \subset Q(A)$ 的维数为 $k$，具有正交归一基 $u_1, \ldots, u_k$ 以及在 @eq:mmax-mu 中的上确界 $s$。对于 $\delta > 0$，选择 $v_j \in C$，使得 $\lVert v_j - u_j \rVert_q < \delta$ 以 @def:qfrm-closed 的范数形式出现。对于 $c \in \mathbb{C}^k$ 与 $|c| = 1$，设 $u = \sum_j c_j u_j$ 和 $v = \sum_j c_j v_j$。那么 $\lVert u \rVert = 1$，且由柯西-施瓦茨不等式得 $\lVert v - u \rVert \le \lVert v - u \rVert_q \le \sqrt{k} \, \delta$。因此对于 $\delta < k^{-1/2}$，$v \ne 0$ 以及 $v_j$ 张成 $C$ 的一个子空间 $L'$，其维数为 $k$。结合 $M = \max_j \lVert u_j \rVert_q$、$\lVert u \rVert_q \le \sqrt k M$ 和
$$ \big| \lVert v \rVert_q^2 - \lVert u \rVert_q^2 \big| \le \sqrt k \, \delta \big( 2\sqrt k M + \sqrt k \, \delta \big) , \qquad \big| \lVert v \rVert^2 - 1 \big| \le \sqrt k \, \delta \big( 2 + \sqrt k \, \delta \big) . $$
由$q(w) = \lVert w \rVert_q^2 - (1 - m) \lVert w \rVert^2$，当$\delta \to 0$时，商$q(v) / \lVert v \rVert^2$趋于$q(u) \le s$，且对$c$一致成立。取$\varepsilon > 0$。当$\delta$很小时，$L'$上的上确界至多为$s + \varepsilon$，并且$\mu_k^C \le s + \varepsilon$。对$L$取下确界，再令$\varepsilon \to 0$，得$\mu_k^C \le \mu_k(A)$。
:::

由@thm:qfrm-representation的第2部分，$C = D(A)$是形式核，于是$q(u) = \langle u, A u \rangle$。所以可以在$D(A)$中选试函数，如@ex:mmax-gaussian中的氢原子例子。对$-\Delta_U$，集合$C_c^\infty(U)$由@def:qfrm-dirichlet-laplacian可知是形式核。不是形式核的稠密子空间可能给出其他数值（@exr:mmax-core）。

::: check chk:mmax-principle
1. 设$A$为$x$在$L^2(0, 1)$上的乘法运算。求$\Sigma$及所有$\mu_k(A)$，并证明@eq:mmax-mu中的下确界永不达到。
2. 设$A$有紧预解式。证明$\mu_k(A) \to \infty$。
:::
