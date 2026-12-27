---
title: Bonnet–Myers定理
---

## 直径

连通流形$M$的*直径*是$\operatorname{diam} M = \sup_{p, q} d(p, q)$。

::: theorem thm:svar-bonnet-myers (邦内特与迈尔斯)
设$M$是维度为$n \ge 2$的完备连通黎曼流形，并设$k > 0$是一个正数，满足（后文条件见本定理陈述）
$$ \operatorname{Ric}(v, v) \ge (n - 1) k \, |v|^2 \qquad \text{for all } v \in TM . $$ {#eq:svar-ric-bound}
则$M$是紧致的，并且$\operatorname{diam} M \le \dfrac{\pi}{\sqrt{k}}$。
:::

这是**邦内-迈尔定理**。

::: proof
*计划：沿$n - 1$推一条最短测地线，方向垂直。二阶变分之和包含里奇曲率。*

设 $p, q \in M$ 与 $L = d(p, q) > 0$。由 @thm:hori-hopf-rinow 知，存在一条单位速度的测地线 $\gamma \colon [0, L] \to M$，从 $p$ 到 $q$，且为最短曲线。设 $E_2, \dots, E_n$ 为沿 $\gamma$ 的平行场，对每个 $t$ 构成 $\gamma'(t)^\perp$ 的一组正交归一基。场 $V_i(t) = \sin\frac{\pi t}{L} E_i(t)$ 在两端处均为 $0$（@fig:svar-field）。由 @eq:rcur-averages 得 $\sum_i K(E_i, \gamma') = \operatorname{Ric}(\gamma', \gamma')$。因此
$$ \begin{aligned} \sum_{i=2}^{n} I(V_i, V_i) &= \int_0^L \Big( (n - 1) \frac{\pi^2}{L^2} \cos^2\frac{\pi t}{L} - \operatorname{Ric}(\gamma', \gamma') \sin^2\frac{\pi t}{L} \Big) dt \\ &\le (n - 1) \frac{L}{2} \Big( \frac{\pi^2}{L^2} - k \Big) . \end{aligned} $$ {#eq:svar-myers-sum}
由于$\gamma$最短，由@cor:svar-minimum知每个$I(V_i, V_i) \ge 0$都满足。因此$\frac{\pi^2}{L^2} \ge k$，即$L \le \frac{\pi}{\sqrt{k}}$。这对所有$p$和$q$都成立。所以$M$有界，再由@thm:hori-hopf-rinow知它是紧致的。
:::

::: figure fig:svar-field {fig=g8-svar-field width=0.95}
沿长度为$L$的测地线构造的场$V = \sin\frac{\pi t}{L} E(t)$，其中$E$是沿测地线的平行单位场。虚线是当$s$很小时的曲线$\exp(sV)$。
:::

这个界必须是对所有$M$都适用的同一个正数：仅条件$\operatorname{Ric} > 0$还不够（@sec:svar-sharp）。证明只沿最短测地线使用这个界（@exr:svar-myers-ricci）。

## 基本群

::: corollary cor:svar-finite-group (有限基本群)
在@thm:svar-bonnet-myers的假设下，基本群$\pi_1(M)$是有限的。
:::

::: proof
设$\pi \colon \tilde{M} \to M$是万有覆盖（@thm:covr-universal），其度量使$\pi$为局部等距（@prop:rmet-covering-metric）。由@cor:hori-covering-complete，$\tilde{M}$是完备的。局部等距保持$\operatorname{Ric}$，所以$\tilde{M}$满足@eq:svar-ric-bound。由该定理，$\tilde{M}$是紧致的。$\pi$在一点上方的纤维在$\tilde{M}$中是闭的且离散，因此是有限的。由@thm:covr-deck-group，$\pi_1(M)$同构于覆盖变换群，而这样的映射由纤维中一个点的像唯一确定。所以$\pi_1(M)$是有限的。
:::

::: corollary cor:svar-betti (第一个贝蒂数)
设$M$为一维数为$n \ge 2$的紧致连通黎曼流形，且对所有$v \ne 0$有$\operatorname{Ric}(v, v) > 0$。则$\pi_1(M)$为有限值，且$b_1(M) = 0$。
:::

::: proof
$TM$的单位向量构成一个紧集。因此在该集合上$\operatorname{Ric}$有正的最小值，我们称之为$(n - 1)k$。由@cor:svar-finite-group可知$\pi_1(M)$是有限的。从有限群到$\mathbb{R}$的同态是$0$。所以$H^1(M; \mathbb{R}) \cong \operatorname{Hom}(\pi_1(M), \mathbb{R}) = 0$由@prop:coh-h1-hom，且由@thm:drc-de-rham可知该群是de Rham上同调的首上同调群。
:::

::: example ex:svar-no-metric (没有正 Ricci 曲率度量的流形)
群$\pi_1(S^1 \times S^{n-1})$（$n \ge 2$）、$\pi_1(T^n) = \mathbb{Z}^n$都是无限的（@prop:fgrp-product）。所以这些紧致流形没有满足$\operatorname{Ric} > 0$的度量。对$S^1 \times N$也一样，其中$N$是任意紧致连通流形。对曲面，$\operatorname{Ric} = Kg$。所以具有$K > 0$的紧致连通曲面有有限基本群；由曲面列表（@thm:cw-rado，G5不加证明地给出，@thm:cw-classification和@prop:cw-surface-groups），它只能是$S^2$或$\mathbb{R}P^2$。
:::

第12章用微分形式证明了$b_1(M) = 0$，并讨论了$\operatorname{Ric} \ge 0$。

::: check chk:svar-bonnet-myers
1. 一个维度为$4$的完备连通流形，在单位向量上具有$\operatorname{Ric} \ge 12$。限制其直径。
2. 为什么需要$n \ge 2$？
3. $S^2 \times \mathbb{R}$具有$\operatorname{Ric} \ge 0$且不紧致。哪个假设不成立？
:::
