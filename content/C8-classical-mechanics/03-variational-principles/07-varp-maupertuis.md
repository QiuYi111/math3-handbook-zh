---
title: 莫佩尔蒂原理与费马原理
---

哈密顿原理固定运动的时间。一个更早的原理固定能量，而让时间自由。我们对每个与时间无关的拉格朗日量证明这一原理，并将它与光学中的费马原理进行比较。

## 约化作用

::: definition def:varp-reduced-action (约化作用)
设$L$是$TQ$上与时间无关的光滑拉格朗日量，并设$p_i = \partial L/\partial v^i$。光滑曲线$\gamma \colon [a, b] \to Q$的约化作用为
$$ S_0(\gamma) = \int_a^b \sum_i p_i \, (q^i)' \, dt = \int_\gamma \sum_i p_i \, dq^i , $$ {#eq:varp-reduced-action}
其中$p_i$在$(\gamma, \gamma')$处取值。
:::

::: lean def:varp-reduced-action
:::

数$\sum_i p_i v^i$是$L$在$v$处沿纤维方向$v$的导数，因此与坐标卡无关。利用能量函数（@def:lagm-energy-function），写成$H_L = \sum_i p_i v^i - L$的形式，它等于$L + H_L$。对自然系统，它等于$\lvert v \rvert_g^2$，即动能的两倍。

::: theorem thm:varp-maupertuis (莫佩尔蒂原理) {lean="none: the proof varies the time interval together with the curve on a manifold, which is not done in Lean"}
设$\gamma \colon [a, b] \to Q$是能量为$E$的运动。设$\gamma_s \colon [a_s, b_s] \to Q$（对$\lvert s \rvert < \varepsilon$）是一族曲线，满足$\gamma_0 = \gamma$，起点都是$\gamma(a)$，终点都是$\gamma(b)$，且在每个时刻的能量都是$E$。设$a_s$和$b_s$关于$s$光滑，满足$a_s < b_s$；并设$\gamma_s(a_s + u(b_s - a_s))$关于（$(s, u)$）光滑，对$0 \le u \le 1$成立。则$S_0(\gamma_s)$在$s = 0$处的导数为$0$。
:::

::: proof
写出$\theta(s) = b_s - a_s$和$\beta_s(u) = \gamma_s(a_s + u\,\theta(s))$。在每一个$\gamma_s$上，$S_0$的被积函数是$L + E$。所以
$$ S_0(\gamma_s) = A(s, \theta(s)) + E\,\theta(s) , \qquad A(s, \theta) = \int_0^1 L\big(\beta_s, \tfrac1\theta \beta_s'\big) \, \theta \, du . $$ {#eq:varp-maupertuis-split}
固定$\theta = \theta(0) = b - a$时，数$A(s, \theta)$是曲线$t \mapsto \beta_s((t - a)/\theta)$在$[a, b]$上的作用量。这些曲线是$\gamma$的固定端点变分。所以由@thm:varp-hamilton-principle，在$s = 0$处有$\partial_s A = 0$。固定$s = 0$时，在$v = \beta_0'/\theta$条件下，
$$ \frac{\partial}{\partial\theta} \big( L(\beta_0, \tfrac1\theta \beta_0')\,\theta \big) = L - \sum_i p_i v^i = -E . $$
所以$\partial_\theta A = -E$在$\theta = b - a$。函数$S_0(\gamma_s)$在$s = 0$的导数是$0 - E\theta'(0) + E\theta'(0) = 0$。
:::

这就是**莫佩尔蒂原理**。正如注释所说，它的名称比它的正确表述更早。雅可比要求用能量定律从积分中消去时间[@jacobi1866，第6讲]，这个推论正是这样做的。

::: corollary cor:varp-maupertuis-jacobi (约化作用是一个长度) {lean="none: it follows from the principle of Maupertuis, which is not in Lean"}
设$\gamma$是$Q_E$中的光滑曲线，在自然系统中的能量为$E$。则$S_0(\gamma)$等于$\gamma$关于雅可比度量$g_E$的长度。曲线$\gamma$是运动，当且仅当对所有@thm:varp-maupertuis族，$S_0(\gamma_s)$在$s = 0$处的导数为$0$。
:::

::: proof
由能量可得$\lvert\gamma'\rvert_g = \sqrt{2(E - U)}$。因此$S_0(\gamma) = \int \lvert\gamma'\rvert_g^2 \, dt = \int \sqrt{2(E - U)}\,\lvert\gamma'\rvert_g \, dt$，即关于$g_E$的长度。若$\gamma$是运动，就用该定理。反之，设$S_0$在$\gamma$处取驻值，且$\sigma_s$是$\gamma$的固定端点变分。当$\lvert s \rvert$很小时，它是正则的，并留在$Q_E$内。给$\sigma_s$赋予新时间$\tau = \int_a^t \lvert\sigma_s'\rvert_g/\sqrt{2(E - U(\sigma_s))} \, dt$。它关于$(s, t)$光滑，且关于$t$的导数为正；因此$\sigma_s$具有能量$E$。所以加上时间平移后，新曲线是该定理所用的一族曲线。它们的约化作用等于$\sigma_s$关于$g_E$的长度。因此$\gamma$使这个长度取驻值，再由@thm:varp-jacobi-metric得到结论。
:::

## 费马原理

费马原理指出，光走时间最短的路径。它给出了折射定律。设光在$v_1$中的速度为$y > 0$，在$v_2$中的速度为$y < 0$。在每种介质内，最快路径是一段直线。

::: proposition prop:varp-snell (折射定律)
设$A = (0, a)$、$B = (d, -b)$满足$a, b, d > 0$。在从$A$经$(x, 0)$到$B$的所有两段路径中，恰有一条耗时最短。它满足$0 < x < d$；它与竖直方向的夹角$\alpha_1$、$\alpha_2$满足
$$ \frac{\sin\alpha_1}{v_1} = \frac{\sin\alpha_2}{v_2} . $$ {#eq:varp-snell}
:::

::: lean prop:varp-snell
:::

证明见@exr:varp-snell。取$a = b = 1$、$d = 2$、$v_1 = 1$、$v_2 = 0.75$，光线在$x = 1.270505$处穿过界面（@fig:varp-refraction）。两正弦值分别为$0.785794$和$0.589345$，比值为$4/3$。所用时间为$3.267251$，而沿直线的时间为$3.299832$。

::: figure fig:varp-refraction {fig=c8-varp-refraction width=0.65}
当直线上方速度为$1$、下方速度为$0.75$时，从$A$到$B$的最快路径。路径在慢介质中向法线弯折。虚线段更短，但耗时更长。
:::

在速度为$v(\mathbf{x})$的介质中，光沿曲线传播的时间为$\int \lvert d\mathbf{x}\rvert/v$。平面内单位质量的约化作用为$\int \sqrt{2(E - U)}\,\lvert d\mathbf{x}\rvert$。所以能量为$E$的轨道，就是光速与$1/\sqrt{2(E - U)}$成正比的介质中的光线。物体运动快的地方，光速慢。莫佩尔蒂由$v\,\lvert d\mathbf{x}\rvert$之和推出折射定律，因此他必须认为光在较密介质中更快[@maupertuis1744]。

约翰·伯努利在1697年用同样的类比研究最速降线[@bernoulli1697]。小球在深度$y$处的速度为$\sqrt{2gy}$。设一种介质由薄层组成，光在其中具有这个速度。由@eq:varp-snell，比值$\sin\alpha/\sqrt y$在各层中都相同。结合$\sin\alpha = 1/\sqrt{1 + y'^2}$，这就是首次积分$y(1 + y'^2) = \text{const}$。@exr:varp-bernoulli符合他的路径。

::: pitfall pit:varp-fixed (什么保持不变)
各原理的区别在于所比较的曲线不同。固定时间、能量自由的一族曲线检验的是哈密顿作用量，而不是约化作用量。

| 原理 | 固定 | 驻定 |
| --- | --- | --- |
| 哈密顿 | 终点与时间 | $\int L \, dt$ |
| 莫佩尔蒂原理 | 端点与能量 | $\int \sum_i p_i \, dq^i$ |
| 费马 | 端点 | $\int \lvert d\mathbf{x}\rvert/v$ |
:::

::: check chk:varp-maupertuis
1. 求自由质点$m$在移动距离$d$时以速度$v$运动的$S_0$和$S$，并用$d$、$m$、能量$E$和时间$T$表示。
2. 能量为$E$的自由点从$A$移动到$B$。在@thm:varp-maupertuis中，允许哪些变分曲线？它们的各是什么？
3. 光从速度$0.75$的水中射入速度$1$的空气中。对于水中的哪些入射角$\alpha_1$，@eq:varp-snell关于$\alpha_2$无解？
:::
