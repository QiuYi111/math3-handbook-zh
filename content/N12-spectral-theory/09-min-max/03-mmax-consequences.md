---
title: 推论
---

设$A$和$A'$在$\mathcal{H}$上自伴且有下界，其形式分别为$q$和$q'$。若对所有$u \in Q(A')$都有$Q(A') \subset Q(A)$和$q(u) \le q'(u)$，则称$A \le A'$在形式意义下成立。形式域越大，约束越少；极小极大原理由此得到特征值之间的不等式。

::: corollary cor:mmax-monotone (单调性)
1. 若$A \le A'$在形式意义下成立，则对所有$k$有$\mu_k(A) \le \mu_k(A')$。只需在$q'$的一个包含于$Q(A)$的形式核上满足$q \le q'$即可。
2. 如果 $U \subset V$ 是 $\mathbb{R}^n$ 中的开集，则对每一个 $k$ 都有 $\mu_k(-\Delta_V) \le \mu_k(-\Delta_U)$。
:::

证明是@exr:mmax-monotone；对于第2部分，通过$0$的延拓，将$Q_U$映射到$Q_V$，且满足$q_V = q_U$（@prop:qfrm-domain-inclusion）。因此，在每一个振动模式中，区域越大，频率越低。对于矩形$(0, a) \times (0, 1)$，@ex:qfrm-box给出特征值$\pi^2 (j^2 / a^2 + k^2)$，且随着$a$的增大而减小（@fig:mmax-monotone）。

::: figure fig:mmax-monotone {fig=n12-mmax-monotone width=0.95}
（a）矩形$(0, a) \times (0, 1)$，其中$a = 1, 1.5, 2, 3$，每个都包含下一个。（b）矩形的前三个狄利克雷特征值$\mu_1, \mu_2, \mu_3$随$a \in [1, 3]$的变化，除以$\pi^2$。它们递减。当$a = 1$时，$\mu_2 = \mu_3$；当$a = \sqrt{8/3}$时，$\mu_3$的曲线有一个拐角，模态$(j, k) = (1, 2)$让位于$(3, 1)$。
:::

计算低于某一能级的特征值通常比找出这些特征值更容易。

::: definition def:mmax-counting-function (计数函数)
$A$的**特征值计数函数**是$N(\lambda, A) = \dim \operatorname{ran} E((-\infty, \lambda))$，其中$\lambda \in \mathbb{R}$；它取$\{0, 1, 2, \ldots\} \cup \{\infty\}$中的值。
:::

对$\lambda \le \Sigma$，$N(\lambda, A)$是低于$\lambda$的特征值个数，计入重数；对$\lambda > \Sigma$，它是$\infty$（@prop:essp-characterization的第2部分）。记@thm:mmax-min-max，则
$$ N(\lambda, A) = \# \{ k \ge 1 : \mu_k(A) < \lambda \} , $$ {#eq:mmax-counting-mu}
且$N(\cdot, A)$是递增的阶梯函数，左连续。

::: lemma lem:mmax-glazman (格拉兹曼引理)
$N(\lambda, A)$等于满足以下条件的子空间$L \subset Q(A)$的维数的上确界：对所有$u \ne 0$的$u \in L$，有$q(u) < \lambda \lVert u \rVert^2$。
:::

::: proof
称上确界为$d$。若$L$是这样的子空间且$\dim L > N(\lambda, A)$，则如同@thm:mmax-min-max的证明一样，映射$u \mapsto E((-\infty, \lambda)) u$在$L$上的核非零，且其中存在一个$u \ne 0$，它满足$q(u) \ge \lambda \lVert u \rVert^2$由@eq:mmax-form-measure得出。因此$d \le N(\lambda, A)$。反之，设$L$是$\operatorname{ran} E((-\infty, \lambda))$的一个有限维子空间。对于$u \in L$，测度$\mu_u$被$[m, \lambda)$携带，故$u \in D(A)$，而对于$u \ne 0$
$$ \lambda \lVert u \rVert^2 - q(u) = \int_{[m, \lambda)} (\lambda - t) \, d\mu_u(t) > 0 , $$
由于被积函数为正且 $\mu_u \ne 0$。所以 $d \ge \dim L$，且 $d \ge N(\lambda, A)$，当 $N(\lambda, A) = \infty$时也成立。
:::

这是**格拉兹曼引理**：只要$Q(A)$中有$n$个线性无关的函数张成的空间上，形式低于$\lambda$，$A$就至少有$n$个特征值低于$\lambda \le \Sigma$。若在形式意义下$A \le A'$，则$N(\lambda, A') \le N(\lambda, A)$，且对$U \subset V$有$N(\lambda, -\Delta_U) \le N(\lambda, -\Delta_V)$。

::: example ex:mmax-square-second (平方的第二个特征值)
设 $R = (0, 1)^2$、$f(t) = t(1 - t)$ 和 $g(t) = t(1 - t)(2t - 1)$。在 $s$ 中，$s = t - \frac12$ 为偶数，$f$ 为奇数，$g$ 为奇数。
$$ \int_0^1 f^2 = \frac{1}{30} , \quad \int_0^1 f'^2 = \frac13 , \quad \int_0^1 g^2 = \frac{1}{210} , \quad \int_0^1 g'^2 = \frac15 . $$
如同@ex:qfrm-box，$\varphi_1(x, y) = f(x) f(y)$和$\varphi_2(x, y) = g(x) f(y)$位于$Q_R$中。由于$fg$和$f'g'$在$s$中为奇函数，函数$\varphi_1$和$\varphi_2$在$L^2(R)$中以及在$q_R$下均正交，因此在$u = \alpha \varphi_1 + \beta \varphi_2$上成立。
$$ \frac{q_R(u)}{\lVert u \rVert^2} = \frac{|\alpha|^2 q_R(\varphi_1) + |\beta|^2 q_R(\varphi_2)}{|\alpha|^2 \lVert \varphi_1 \rVert^2 + |\beta|^2 \lVert \varphi_2 \rVert^2} \le \max \Big( \frac{2 \cdot \frac13}{\frac1{30}} , \ \frac{\frac15}{\frac1{210}} + \frac{\frac13}{\frac1{30}} \Big) = \max(20, 52) . $$
所以$\mu_1(-\Delta_R) \le 20$和$\mu_2(-\Delta_R) \le 52$，与真实值$2\pi^2 \approx 19.74$和$5\pi^2 \approx 49.35$相比。第二个上界无需了解第一个特征函数。
:::

::: check chk:mmax-consequences
1. 求$(0, 1)$的狄利克雷拉普拉斯算子$A$的计数函数$N(\lambda, A)$（其特征值为$\pi^2 k^2$），并计算$N(100, A)$。
2. 令$A \le A'$以形式的意义成立。从Glazman引理推出$N(\lambda, A') \le N(\lambda, A)$，不借助极小-极大原理。
:::
