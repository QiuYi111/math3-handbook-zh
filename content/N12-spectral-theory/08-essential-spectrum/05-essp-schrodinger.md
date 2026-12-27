---
title: 衰减的薛定谔算子
---

如果对每个$\varepsilon > 0$，都存在分解$V = V_1 + V_2$，使得$V_1 \in L^2(\mathbb{R}^n)$和$\lVert V_2 \rVert_\infty \le \varepsilon$，我们就记$V \in L^2(\mathbb{R}^n) + L^\infty_\varepsilon(\mathbb{R}^n)$。当$V(x) \to 0$（$|x| \to \infty$）的有界函数$V$属于这一类：取$V_1 = V \chi_{|x| < R}$，其中$R$充分大。对$\gamma > 0$，令$\hat g_\gamma(\xi) = (4\pi^2 |\xi|^2 + \gamma^2)^{-1}$。当$n \le 3$时，它属于$L^2(\mathbb{R}^n)$，变量代换$\xi = \gamma \eta$给出$\lVert \hat g_\gamma \rVert_2 = \gamma^{n/2 - 2} \lVert \hat g_1 \rVert_2$。

::: lemma lem:essp-local-compact (衰减势是相对紧致的)
设$n \le 3$且$V \in L^2(\mathbb{R}^n) + L^\infty_\varepsilon(\mathbb{R}^n)$。则$D(H_0) \subset D(M_V)$，$M_V$相对于$H_0$的相对界为$0$，且$M_V$相对于$H_0$是相对紧的。
:::

::: proof
*步骤1：预解式具有光滑化作用。* 设$f \in L^2$，$u = (H_0 + \gamma^2)^{-1} f$，于是$\hat u = \hat g_\gamma \hat f$。由柯西-施瓦茨不等式和普朗歇尔定理，$\lVert \hat u \rVert_1 \le \lVert \hat g_\gamma \rVert_2 \lVert f \rVert$。由@thm:plch-plancherel，$u$是$\hat u$的逆变换，且$\mathcal{F}^{-1} g(x) = (\mathcal{F} g)(-x)$。由于$\hat u \in L^1 \cap L^2$，@thm:plch-plancherel的第2部分给出$u(x) = \int \hat u(\xi) e^{2\pi i x \xi} \, d\xi$对几乎所有的$x$成立。所以$u$有连续版本，满足$\lVert u \rVert_\infty \le \lVert \hat g_\gamma \rVert_2 \lVert f \rVert$，并且对$h \in \mathbb{R}^n$，
$$ \sup_x |u(x + h) - u(x)| \le \int |e^{2\pi i h \xi} - 1| \, \hat g_\gamma |\hat f| \, d\xi \le \omega(h) \lVert f \rVert , \qquad \omega(h) = \lVert (e^{2\pi i h \xi} - 1) \hat g_\gamma \rVert_2 . $$ {#eq:essp-smoothing}
由控制收敛定理，$\omega(h) \to 0$趋近于$h \to 0$。

*步骤2：相对界。* 在分解中取$\varepsilon = 1$。对$u \in D(H_0)$，步骤1给出$\lVert V u \rVert \le \lVert V_1 \rVert_2 \lVert u \rVert_\infty + \lVert u \rVert \le \lVert V_1 \rVert_2 \gamma^{n/2 - 2} \lVert \hat g_1 \rVert_2 (\lVert H_0 u \rVert + \gamma^2 \lVert u \rVert) + \lVert u \rVert$。所以$D(H_0) \subset D(M_V)$，而因子$\lVert H_0 u \rVert$当$\gamma \to \infty$时趋于$0$，这是因为$n/2 - 2 < 0$。

*步骤3：$V \in L^2$。* 设$\gamma = 1$和$\mathcal{F} = \{ V u : u = (H_0 + 1)^{-1} f, \ \lVert f \rVert \le 1 \}$。我们取$p = 2$，检查@thm:lsp-kolmogorov-riesz的三个条件。由步骤1，$\lVert V u \rVert \le \lVert V \rVert_2 \lVert \hat g_1 \rVert_2$，且$\int_{|x| > R} |V u|^2 \le \lVert \hat g_1 \rVert_2^2 \int_{|x| > R} |V|^2 \to 0$关于$f$一致。取$\tau_h w(x) = w(x + h)$，
$$ \tau_h (V u) - V u = (\tau_h V)(\tau_h u - u) + (\tau_h V - V) u , \qquad \lVert \tau_h (V u) - V u \rVert \le \lVert V \rVert_2 \, \omega(h) + \lVert \tau_h V - V \rVert_2 \lVert \hat g_1 \rVert_2 . $$
由普朗歇尔定理，$\lVert \tau_h V - V \rVert_2 = \lVert (e^{2\pi i h \xi} - 1) \hat V \rVert_2$，由控制收敛定理，它趋于$0$。所以$\mathcal{F}$完全有界，$V (H_0 + 1)^{-1}$是紧的。

*步骤4：一般情形。* 取$\varepsilon > 0$和$V = V_1 + V_2$如上。由步骤3，单位球在$V_1 (H_0 + 1)^{-1}$下的像被有限个半径为$\varepsilon$的球覆盖。由于$\lVert V_2 (H_0 + 1)^{-1} \rVert \le \varepsilon$，以相同球心、半径为$2\varepsilon$的球覆盖了它在$V (H_0 + 1)^{-1}$下的像。所以$V (H_0 + 1)^{-1}$是紧的，$V (H_0 - i)^{-1} = V (H_0 + 1)^{-1} \cdot (H_0 + 1)(H_0 - i)^{-1}$也是紧的。
:::

::: theorem thm:essp-schrodinger (衰减势的本质谱)
设$n \le 3$，$V \in L^2(\mathbb{R}^n) + L^\infty_\varepsilon(\mathbb{R}^n)$为实函数。则$H = -\Delta + V$在$H^2(\mathbb{R}^n)$上自伴且有下界，且$\sigma_{ess}(H) = [0, \infty)$。$H$在$(-\infty, 0)$中的谱由有限重数的特征值组成，这些特征值只能聚于$0$。
:::

::: proof
由引理可知，$M_V$关于$0$是对称的，因此$H$在$D(H_0) = H^2(\mathbb{R}^n)$上是自伴算子，并且以@thm:krel-kato-rellich为下界。对于$n = 3$，这成立为@thm:krel-kato。由引理及@thm:essp-weyl的第2部分，得$\sigma_{ess}(H) = \sigma_{ess}(H_0) = [0, \infty)$（@ex:essp-parts）。因此，$\sigma(H) \cap (-\infty, 0)$中的每一个点都在$\sigma_d(H)$中。由@prop:essp-characterization的第3部分可知，这些特征值的极限点位于$[0, \infty)$，且作为负数的极限，它也位于$(-\infty, 0]$。由于$H$有下界，每个区间$(-\infty, -\delta]$满足$\delta > 0$的情形仅有限个。
:::

@sec:essp-opening的sech²势阱有界，且属于$L^2(\mathbb{R})$，所以它的谱是$[0, \infty)$加上有限重数的负特征值，这些负特征值只能在$0$处聚集。当$-n(n + 1) \operatorname{sech}^2 x$时，这样的负特征值恰好有$n$个（@exr:essp-sech-family）。

::: example ex:essp-hydrogen (氢)
令$V(x) = -1/|x|$定义在$\mathbb{R}^3$上。对$R > 0$，令$V_1 = V \chi_{|x| < R}$和$V_2 = V \chi_{|x| \ge R}$。由极坐标得$\lVert V_1 \rVert_2^2 = 4\pi R$，且$\lVert V_2 \rVert_\infty = 1/R$。所以$V \in L^2 + L^\infty_\varepsilon$，且$\sigma_{ess}(-\Delta - 1/|x|) = [0, \infty)$。第10章求出了$k \ge 1$的负特征值$-\frac{1}{4k^2}$，重数为$k^2$。这些特征值聚集在$0$，正如定理所允许的（@fig:essp-coulomb）。
:::

::: figure fig:essp-coulomb {fig=n12-essp-coulomb width=0.95}
(a) 势能$-1/r$随$r = |x|$的变化，以及$k = 1, \ldots, 8$对应的能级$-\frac{1}{4k^2}$，这些能级密集在$0$以下。 (b) 同样的能级以点的形式标在能量轴上，粗线是本质谱$[0, \infty)$。随着能级趋近$0$，重数$k^2$增大。
:::

对于有$N$个电子、核电荷为$Z$的原子，算符在$L^2(\mathbb{R}^{3N})$中是$H = \sum_j (-\Delta_j - Z/|x_j|) + \sum_{i < j} 1/|x_i - x_j|$。势能并非在$\mathbb{R}^{3N}$的所有方向上都衰减：当其他电子远离时，项$Z/|x_1|$仍然很大。Hunziker–van Winter–Zhislin定理指出$\sigma_{ess}(H) = [\Sigma, \infty)$，其中$\Sigma$是具$N - 1$个电子的离子的最低能量。C14卷对此进行讨论。

::: check chk:essp-schrodinger
1. $V(x) = (1 + |x|)^{-1/4}$是否在$L^2(\mathbb{R}^3) + L^\infty_\varepsilon(\mathbb{R}^3)$中？是否在$L^2(\mathbb{R}^3)$中？
2. 在$\mathbb{R}$上设$V = c \chi_{[-1, 1]}$，其中$c > 0$。为什么$\sigma(H) = [0, \infty)$？
:::
