---
title: Jordan 分解
---

根据 Hahn 分解$(P, N)$，$\nu$被分成两个测度。一个只在$P$上取值，另一个只在$N$上取值。

::: definition def:radn-mutually-singular (互相奇异的测度)
若存在集合$E \in \mathcal{A}$，满足$\lambda_1(E) = 0$和$\lambda_2(X \setminus E) = 0$，则$\mathcal{A}$上的两个测度$\lambda_1$和$\lambda_2$**互相奇异**。记作$\lambda_1 \perp \lambda_2$。
:::

所以$\lambda_1$集中在$X \setminus E$上，$\lambda_2$集中在$E$上。这一关系是对称的：集合$X \setminus E$表明$\lambda_2 \perp \lambda_1$。例如$\mathbb{R}$上的$m \perp \delta_0$，取$E = \{0\}$，所以也有$\delta_0 \perp m$。

::: theorem thm:radn-jordan (Jordan 分解)
设$\nu$是$(X, \mathcal{A})$上的有符号测度，有一个 Hahn 分解$(P, N)$。则
$$ \nu^+(A) = \nu(A \cap P) , \qquad \nu^-(A) = -\nu(A \cap N) \qquad (A \in \mathcal{A}) $$ {#eq:radn-jordan}
它们是有限测度，满足$\nu = \nu^+ - \nu^-$和$\nu^+ \perp \nu^-$，并且这样的测度对唯一。若$\nu = \lambda_1 - \lambda_2$成立，其中$\lambda_1$和$\lambda_2$是任意有限测度，则$\nu^+ \le \lambda_1$和$\nu^- \le \lambda_2$。
:::

::: proof
映射$A \mapsto \nu(A \cap P)$可数可加，且$\ge 0$，因为$P$是正集。所以$\nu^+$是有限测度，$\nu^-$也是。由于$A$是$A \cap P$与$A \cap N$的不相交并，$\nu(A) = \nu^+(A) - \nu^-(A)$。又因为$\nu^+(N) = 0$和$\nu^-(P) = 0$，所以$\nu^+ \perp \nu^-$。若$\nu = \lambda_1 - \lambda_2$，则
$$ \nu^+(A) = \lambda_1(A \cap P) - \lambda_2(A \cap P) \le \lambda_1(A \cap P) \le \lambda_1(A) , $$
同样地，$\nu^-(A) \le \lambda_2(A)$成立。@exr:radn-jordan-proof证明了唯一性。
:::

$(\nu^+, \nu^-)$是**有符号测度$\nu$的 Jordan 分解**。由@thm:radn-hahn中的唯一性，它不依赖于$(P, N)$的选取。

::: definition def:radn-total-variation (总变差)
有符号测度$\nu$的**总变差测度**是$|\nu| = \nu^+ + \nu^-$。
:::

于是$|\nu(A)| \le \nu^+(A) + \nu^-(A) = |\nu|(A)$，且集合$A$是$\nu$的零集，当且仅当$|\nu|(A) = 0$。数$|\nu|(X) = \nu(P) - \nu(N)$是$\nu$的总变差。当$\nu$有密度时，它的各部分也有密度。

::: proposition prop:radn-density-parts
设$f$在$\mu$和$\nu = f \cdot \mu$上可积，则$\nu^+ = f^+ \cdot \mu$、$\nu^- = f^- \cdot \mu$和$|\nu| = |f| \cdot \mu$。
:::

::: proof
取哈恩分解$P = \{f \ge 0\}$和$N = \{f < 0\}$。则$\nu^+(A) = \int_{A \cap P} f \, d\mu = \int_A f^+ \, d\mu$，且$\nu^-(A) = -\int_{A \cap N} f \, d\mu = \int_A f^- \, d\mu$。把它们相加，再加上$f^+ + f^- = |f|$。
:::

在@fig:radn-opening中画出了$\nu^+([0, x]) = \int_0^x f^+ \, dm$和$\nu^-([0, x]) = \int_0^x f^- \, dm$的测度，见@fig:radn-jordan。以@sec:radn-signed和$\sin \pi x_0 = \sqrt{1 - 1/(4\pi^2)}$的零点$x_0 \approx 0.551$为基准，总质量为$\nu^+(X) = 3 \sin \pi x_0 + \frac32 x_0 \approx 3.788$和$\nu^-(X) = \nu^+(X) - \frac32 \approx 2.288$。因此$|\nu|(X) \approx 6.076$。

::: figure fig:radn-jordan {fig=n6-radn-jordan width=0.95}
$\nu = f \cdot m$和$f(x) = \pi \cos \pi x + \frac12$在$[0, 3]$上的若尔当分解。曲线$x \mapsto \nu^+([0, x])$和$x \mapsto \nu^-([0, x])$单调递增，且在对方上升处保持不变。它们的差是$F(x) = \sin \pi x + \frac{x}{2}$（虚线），和是$x \mapsto |\nu|([0, x])$，终止于$6.076$。
:::

@fig:radn-jordan中的曲线是 N3 的递增函数$p$和$n$。下一个结论说明，这对$\mathbb{R}$上的每个有符号测度都成立。

::: proposition prop:radn-distribution-jordan (乔丹的两个分解)
设$\nu$是$\mathcal{B}(\mathbb{R})$上的有符号测度，$F(x) = \nu((-\infty, x])$，$a < b$。则$F \in BV[a, b]$，且@thm:bv-jordan中的函数$v$、$p$、$n$分别是$v(x) = |\nu|((a, x])$、$p(x) = \nu^+((a, x])$、$n(x) = \nu^-((a, x])$。
:::

::: proof
设$a = t_0 < \dots < t_k = x$，且$I_i = (t_{i-1}, t_i]$。则
$$ \sum_{i=1}^{k} |F(t_i) - F(t_{i-1})| = \sum_{i=1}^{k} |\nu(I_i)| \le \sum_{i=1}^{k} |\nu|(I_i) = |\nu|((a, x]) . $$
所以$F \in BV[a, b]$，且$v(x) \le |\nu|((a, x])$。反过来，由从上连续，$F$右连续。对@prop:bv-variation-continuous右侧的证明表明$v$右连续，所以$p$和$n$也右连续。由@thm:omeas-stieltjes，它们是$(a, b]$上有限测度$\mu_p$和$\mu_n$的分布函数。因为$F(x) - F(a) = p(x) - n(x)$，有限测度$\nu^+ + \mu_n$和$\mu_p + \nu^-$在每个区间$(s, t] \subseteq (a, b]$上相等。由@thm:salg-uniqueness，它们在$(a, b]$的所有博雷尔集上相等。所以那里$\nu = \mu_p - \mu_n$。$\nu^\pm$在$(a, b]$上的限制是$\nu$的限制的若尔当分解，所以由@thm:radn-jordan得$\nu^+ \le \mu_p$和$\nu^- \le \mu_n$。因此$|\nu|((a, x]) \le p(x) + n(x) = v(x)$。然后由$p - n = F - F(a)$和$p + n = v$得$p$和$n$。
:::

::: check chk:radn-jordan
1. 求$\nu = \delta_0 - 2\delta_1$的$\nu^+$、$\nu^-$和$|\nu|$。
2. $\nu \mapsto |\nu|(X)$是$\mathcal{A}$上有符号测度空间上的范数吗？
3. 设$\nu = f \cdot m$在$[0, 1]$上，且$f(x) = 2x - 1$。求$|\nu|([0, 1])$。
:::
