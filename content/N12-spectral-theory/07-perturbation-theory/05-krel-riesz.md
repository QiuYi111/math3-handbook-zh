---
title: 里斯投影与稳定性
---

设$A$为闭集。由@thm:ubd-resolvent-analytic知，$\rho(A)$是开集，且$R(z) = (z - A)^{-1}$在此开集中解析，满足残差恒等式$R(z) - R(w) = (w - z) R(z) R(w)$且具有可交换值。连续算子值函数的曲线积分是黎曼和的范数极限，由$\langle x, (\oint F) y \rangle = \oint \langle x, F y \rangle$可知，因此柯西定理（@thm:cint-general）适用于此类积分。

::: definition def:krel-riesz-projection (瑞斯投影)
设$\Gamma$为圆$|z - z_0| = r$在$\rho(A)$中的部分，方向为逆时针。$A$对于$\Gamma$的**瑞斯投影**是
$$ P_\Gamma = \frac{1}{2\pi i} \oint_\Gamma R(z) \, dz . $$ {#eq:krel-riesz}
:::

对于矩阵，$R(z)$中的$(z - \lambda)^{-1}$提取出$\Gamma$内的特征值$\lambda$，这与柯西积分公式一致。@fig:krel-riesz展示了一个围绕孤立特征值的圆。

::: proposition prop:krel-riesz-projection (瑞斯投影的性质)
设$\Gamma$和$P = P_\Gamma$如@def:krel-riesz-projection所述，设$D$为$\Gamma$内部的开圆盘，并设$\sigma_{in} = \sigma(A) \cap D$，$\sigma_{out} = \sigma(A) \setminus D$。

1. $P^2 = P$，且$P$与每一个$R(w)$可交换。$P$将$D(A)$映射到$D(A)$，具有$A P x = P A x$，且$\operatorname{ran} P \subset D(A)$。
2. 由$\mathcal{H}_1 = \operatorname{ran} P$和$\mathcal{H}_2 = \ker P$可知，$A$是有界算子$A_1 = A|_{\mathcal{H}_1}$与闭算子$A_2 = A|_{D(A) \cap \mathcal{H}_2}$及$\sigma(A_1) = \sigma_{in}$、$\sigma(A_2) = \sigma_{out}$的直和。若$\sigma_{in} = \emptyset$，则$P = 0$。
3. 如果$A$是自伴算子，则$P = E(D \cap \mathbb{R})$是一个正交投影。如果$\sigma_{in} = \{ \lambda \}$，则$P$是到$\ker(A - \lambda)$的投影。
:::

::: proof
$\Gamma$是紧的，$\sigma(A)$是闭集，所以有某个圆环$r - \delta \le |z - z_0| \le r + \delta$包含在$\rho(A)$中。在该圆环内应用柯西定理，半径介于$r - \delta$与$r + \delta$之间的所有圆周都给出相同的$P$。

*第一部分.* 设$\Gamma'$为半径为$r' = r + \delta$的圆。由预解式恒等式和富比尼定理（@thm:fub-fubini），
$$ P^2 = \frac{1}{(2\pi i)^2} \oint_\Gamma \oint_{\Gamma'} \frac{R(z) - R(w)}{w - z} \, dw \, dz = \frac{1}{2\pi i} \oint_\Gamma R(z) \, dz - \frac{1}{2\pi i} \oint_{\Gamma'} R(w) \Big( \frac{1}{2\pi i} \oint_\Gamma \frac{dz}{w - z} \Big) dw , $$
因为对$z$在$\Gamma'$内部有$\frac{1}{2\pi i} \oint_{\Gamma'} \frac{dw}{w - z} = 1$。对$\Gamma'$上的点$w$，它在$\Gamma$外部，内层积分为$0$，所以$P^2 = P$。每个$R(z)$都与$R(w)$可交换，所以$P R(w) = R(w) P$。对$x \in D(A)$和$w \in \rho(A)$，写出$x = R(w) y$；则$P x = R(w) P y \in D(A)$，$(w - A) P x = P y = P (w - A) x$，所以$A P x = P A x$。最后，$A R(z) = z R(z) - I$关于$z$连续。由于$A$是闭算子，可代入积分号内，且$A P = \frac{1}{2\pi i} \oint_\Gamma z R(z) \, dz$有界，所以$\operatorname{ran} P \subset D(A)$。

*第二部分.* 由第一部分，$\mathcal{H} = \mathcal{H}_1 \oplus \mathcal{H}_2$是闭子空间的直和，这些子空间在$A$和每个$R(w)$下都不变，且$A_1$有界。对$w \notin \Gamma$，令
$$ S(w) = \frac{1}{2\pi i} \oint_\Gamma \frac{R(z)}{w - z} \, dz . $$
由于 $(w - A) R(z) = (w - z) R(z) + I$，且 $\frac{1}{2\pi i} \oint_\Gamma \frac{dz}{w - z}$ 是 $0$ 对于 $w$ 在 $\Gamma$ 和 $-1$ 之外的情况，对于 $w$ 在内部的情况，我们得到 $(w - A) S(w) = P$ 对于 $w$ 在外部，$(w - A) S(w) = P - I$ 对于 $w$ 在内部，且 $S(w)$ 与 $A$ 交换，如第一部分所述。因此，$S(w)$ 在 $\mathcal{H}_1$ 上限制时，对于 $w$ 在 $\Gamma$ 之外的情况会反转 $w - A_1$，而 $-S(w)$ 在 $\mathcal{H}_2$ 上的限制会对于 $w$ 在内部的情况反转 $w - A_2$。将 $\Gamma$ 移动到环形区域内部也会覆盖 $\Gamma$ 的点。因此得到 $\sigma(A_1) \subset D$ 和 $\sigma(A_2) \cap D = \emptyset$。由于 $w - A$ 可逆当且仅当 $w - A_1$ 和 $w - A_2$ 可逆，因此得到 $\sigma(A) = \sigma(A_1) \cup \sigma(A_2)$，从而得到 $\sigma(A_1) = \sigma_{in}$ 和 $\sigma(A_2) = \sigma_{out}$。若 $\sigma_{in} = \emptyset$，则 $R$ 在闭圆盘的邻域上是解析的，且由柯西定理得 $P = 0$。

*第三部分.* 由@prop:spub-integral，$\langle x, R(z) x \rangle = \int (z - t)^{-1} \, d\mu_x(t)$，以及$|z - t| \ge \operatorname{dist}(\Gamma, \sigma(A)) > 0$对$z \in \Gamma$和$t \in \sigma(A)$，其中$\mu_x$的支集都在该区域。由富比尼定理和柯西积分公式（@thm:cif-integral-formula），
$$ \langle x, P x \rangle = \int \frac{1}{2\pi i} \oint_\Gamma \frac{dz}{z - t} \, d\mu_x(t) = \int \chi_D(t) \, d\mu_x(t) = \langle x, E(D \cap \mathbb{R}) x \rangle . $$
由极化得$P = E(D \cap \mathbb{R})$。若$\sigma_{in} = \{ \lambda \}$，则$E(D \cap \mathbb{R}) = E(\{ \lambda \})$，由@prop:spub-spectrum-support，它是到$\ker(A - \lambda)$的投影。
:::

::: figure fig:krel-riesz {fig=n12-krel-riesz width=0.95}
(a) 一个自伴算子，谱为$\{ -1 \} \cup [1, 3]$，圆$\Gamma$以孤立的特征值$-1$为心、半径为$\frac12$。这里$P_\Gamma$是到$-1$的特征空间的投影。(b) $A + \beta K$的特征值随$\beta$的变化，其中$A = \operatorname{diag}(-1, 1, 1.5, 2, 2.5, 3)$，对称矩阵$6 \times 6$$K$的所有元素都是$\frac16$，所以$\lVert K \rVert = 1$。阴影带是$\Gamma$内圆盘在实轴上的投影。每个特征值的变化至多为$\lVert \beta K \rVert = \beta$，所以当$\beta < \frac12$时，阴影带内恰有一个特征值。
:::

## 孤立特征值的稳定性

设$A$为闭算子，且$i \in \rho(A)$，并令$W(z) = I + (z - i) R(i)$。由于$(z - A) R(i) = W(z)$在$\mathcal{H}$上，且$R(i)$与$W(z)$可交换，可验证$z \in \rho(A)$当且仅当$W(z)$可逆，此时
$$ R(z) = R(i) \, W(z)^{-1} . $$ {#eq:krel-resolvent-at-i}

::: theorem thm:krel-stability (孤立特征值的稳定性)
设$A_n$和$A$为自伴算子，且$\lVert (A_n - i)^{-1} - (A - i)^{-1} \rVert \to 0$。设$\lambda$是$\sigma(A)$的孤立点，也是重数为$m < \infty$的特征值，并设$\varepsilon > 0$满足$\sigma(A) \cap [\lambda - \varepsilon, \lambda + \varepsilon] = \{ \lambda \}$。则对充分大的$n$，$\sigma(A_n) \cap (\lambda - \varepsilon, \lambda + \varepsilon)$由总重数为$m$的特征值组成，且这些特征值趋于$\lambda$。
:::

::: proof
设$\Gamma$为圆$|z - \lambda| = \varepsilon$，它包含在$\rho(A)$中；设$R_n$和$W_n$属于$A_n$。在紧集$\Gamma$上，$W(z)$可逆且连续，所以$\lVert W(z)^{-1} \rVert \le M$。由于$\lVert W_n(z) - W(z) \rVert \le |z - i| \lVert R_n(i) - R(i) \rVert \to 0$在$\Gamma$上一致，由诺伊曼级数可知，对充分大的$n$，$W_n(z)$可逆，且$W_n(z)^{-1} \to W(z)^{-1}$在$\Gamma$上一致。由@eq:krel-resolvent-at-i，$\Gamma \subset \rho(A_n)$，$R_n(z) \to R(z)$在$\Gamma$上一致。所以 Riesz 投影满足$\lVert P_n - P \rVert \to 0$。

如果两个投影$P_n$和$P$满足$\lVert P_n - P \rVert < 1$，则它们的值域维数相同。事实上，若$\dim \operatorname{ran} P_n > \dim \operatorname{ran} P$，则$P$限制在$\operatorname{ran} P_n$上有非零核，核中的单位向量$x$满足$\lVert (P_n - P) x \rVert = \lVert x \rVert = 1$；另一种情况只需交换角色。由@prop:krel-riesz-projection的第 3 部分，$\dim \operatorname{ran} P = m$，所以对充分大的$n$有$\dim \operatorname{ran} P_n = m$。由第 2 部分，$\sigma(A_n) \cap (\lambda - \varepsilon, \lambda + \varepsilon)$是$A_n$在$m$维空间$\operatorname{ran} P_n$上的谱，所以它由总重数为$m$的特征值组成。取更小的$\varepsilon$可推出它们趋于$\lambda$。
:::

::: check chk:krel-riesz
1. 设$A = \operatorname{diag}(1, 2, 5)$和$\Gamma$为圆$|z - 1| = 2$。由@eq:krel-riesz求出$P_\Gamma$。
2. 设 $A_n = A + \frac1n K$，其中 $K$有界且对称。证明 $\lVert (A_n - i)^{-1} - (A - i)^{-1} \rVert \le \frac1n \lVert K \rVert$。
:::
