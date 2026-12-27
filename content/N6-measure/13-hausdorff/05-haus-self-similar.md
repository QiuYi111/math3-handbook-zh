---
title: 自相似集
---

回顾N3中的迭代函数系统：度量空间（@def:cmap-ifs）上的收缩映射$f_1, \dots, f_q$。由@thm:cmap-hutchinson可知，存在唯一的非空紧集$F$，满足$F = f_1(F) \cup \dots \cup f_q(F)$，该集合称为吸引子（@def:cmap-attractor）。在本节中，每个$f_i$是$\mathbb{R}^n$上的相似变换，缩放比为$r_i \in (0, 1)$。于是$F$是自身$q$个缩放版本的并集，缩放比例为$r_1, \dots, r_q$，我们称其为自相似结构。康托尔集来源于$x/3$和$x/3 + \frac23$。图@fig:haus-sierpinski展示了谢尔宾斯基三角形，它由三个缩放比为$\frac12$的映射构成。

::: figure fig:haus-sierpinski {fig=n6-haus-sierpinski width=0.8}
左：三角形$T$，其顶点为$(0, 0)$、$(1, 0)$和$(\frac12, \frac{\sqrt3}{2})$，以及它在$f_1(x) = x/2$、$f_2(x) = x/2 + (\frac12, 0)$和$f_3(x) = x/2 + (\frac14, \frac{\sqrt3}{4})$作用下的像。这些像仅在顶点处相交。右：舞台$5$，$T$在所有五种映射的复合作用下的$3^5 = 243$个像。
:::

假设副本 $f_i(F)$ 在 $\mathcal{H}^s$ 测度意义下与 $0 < \mathcal{H}^s(F) < \infty$ 重叠，且重叠部分的测度为 $0$，则 @prop:haus-scaling 导致 $\mathcal{H}^s(F) = \sum_i r_i^s \mathcal{H}^s(F)$，因此 $\sum_i r_i^s = 1$。这提示我们提出下一个定义（@exr:haus-heuristic）。

::: definition def:haus-similarity-dimension (相似维数)
设$r_1, \dots, r_q \in (0, 1)$和$\varphi(s) = r_1^s + \dots + r_q^s$。函数$\varphi$连续且严格递减，具有$\varphi(0) = q \ge 1$和$\varphi(s) \to 0$作为$s \to \infty$。满足$\varphi(s) = 1$的唯一数$s \ge 0$是比例的**相似维数**。
:::

对于$q$相等的比例$r$，方程$q r^s = 1$给出$s = \log q/\log(1/r)$：$\log 2/\log 3 \approx 0.6309$适用于康托尔集，$\log 3/\log 2 \approx 1.5850$适用于谢尔宾斯基三角形。对于比例$\frac12$和$\frac14$，代入$u = 2^{-s}$。则$u + u^2 = 1$，因此$u = (\sqrt5 - 1)/2$和$s = \log\frac{1 + \sqrt5}{2} / \log 2 \approx 0.6942$。@fig:haus-similarity绘制了这三种情况的$\varphi$。

::: figure fig:haus-similarity {fig=n6-haus-similarity width=0.8}
比值$(\frac13, \frac13)$、$(\frac12, \frac14)$和$(\frac12, \frac12, \frac12)$的函数$\varphi(s) = \sum_i r_i^s$。点标出$\varphi(s) = 1$的根，由二分法求得：$0.6309$、$0.6942$和$1.5850$。
:::

通常根没有闭式解，但二分法可以找到它，因为$\varphi$递减。

::: algorithm alg:haus-similarity (相似维数通过二分法求得)
1. 给定比例 $r_1, \dots, r_q \in (0, 1)$ 和容差 $\varepsilon > 0$
2. 设定$lo = 0$和$hi = 1$
3. 当 $\varphi(hi) > 1$
4. | 集合 $hi = 2 \, hi$
5. 当 $hi - lo > \varepsilon$
6. | 集合 $mid = (lo + hi)/2$
7. | 若$\varphi(mid) > 1$设$lo = mid$，否则设$hi = mid$
8. 返回 $(lo + hi)/2$
:::

```go file=examples/N6/hausdorff/hausdorff.go region=bisect
lo, hi := 0.0, 1.0
for phi(hi) > 1 {
    hi *= 2
}
for hi-lo > tol {
    mid := (lo + hi) / 2
    if phi(mid) > 1 {
        lo = mid
    } else {
        hi = mid
    }
}
return (lo + hi) / 2
```

这里 `phi`是 $\varphi$。Go 测试会将本章各集合的根与它们的闭式解进行比对，以 $10^{-12}$。

## 质量分布原理

$\mathcal{H}^s$的上界来自一个良好的覆盖。下界必须对每一个覆盖都成立，而测度通过**质量分布原理**给出它。

::: theorem thm:haus-mass-distribution (质量分布原理)
设$E$是度量空间$X$中的博雷尔集，设$\mu$是$X$的博雷尔集上的测度，且$\mu(E) > 0$。设$s \ge 0$、$b > 0$和$\varepsilon > 0$，并假设对每个满足$\operatorname{diam} U \le \varepsilon$的闭集$U$，都有$\mu(U) \le b \, (\operatorname{diam} U)^s$。那么$\mathcal{H}^s(E) \ge \mu(E)/b$，所以$\dim_H E \ge s$。
:::

::: proof
设 $\delta \le \varepsilon$，设 $\{U_j\}$是$E$的一个δ-覆盖，由闭集构成。则 $\mu(E) \le \sum_j \mu(U_j) \le b \sum_j (\operatorname{diam} U_j)^s$。由 @thm:haus-properties(3) 得 $\mathcal{H}^s_\delta(E) \ge \mu(E)/b$。设 $\delta \to 0$。
:::

对于康托集，其测度是第三章的康托测度 $\mu_c$，其中 $\mu_c(C) = 1$（@prop:omeas-cantor-measure）。康托函数在每个 $C_k$ 区间上上升 $2^{-k}$，因此每个区间具有质量 $2^{-k}$。@fig:haus-mass 表明，短区间几乎不包含这种质量。

::: figure fig:haus-mass {fig=n6-haus-mass width=0.95}
左图：康托函数 $c$，一个区间 $U = [0.6, 0.8]$ 及其质量 $\mu_c(U) = c(0.8) - c(0.6) = \frac34 - \frac12 = \frac14$。右图：长度为 $h$ 的区间的最大质量 $\mu_c([x, x + h])$，以对数坐标表示。点位于直线 $h^{\,s}$ 之下，较大的点位于 $h = 3^{-k}$ 处恰好在该直线上。命题 @prop:haus-cantor 的证明使用了较弱的界 $2 h^{\,s}$（虚线）。
:::

::: proposition prop:haus-cantor
设 $s = \log 2/\log 3$。则 $\frac12 \le \mathcal{H}^s(C) \le 1$，因此 $\dim_H C = \log 2/\log 3$。
:::

::: proof
兰兰给出的$C_k$得到$\mathcal{H}^s_{3^{-k}}(C) \le 2^k 3^{-ks} = 1$，因此$\mathcal{H}^s(C) \le 1$。对于下界，设$U$闭合并包含$0 < \operatorname{diam} U < 1$。取$k \ge 0$与$3^{-k-1} \le \operatorname{diam} U < 3^{-k}$。$C_k$区间之间的间隙长度至少为$3^{-k}$，所以$U$最多与$C_k$的一个区间相交，如@fig:haus-cantor-covers所示。由于$\mu_c$给出$\mathbb{R} \setminus C_k$的测度为$0$，
$$ \mu_c(U) \le 2^{-k} = 3^{-ks} = 2 \, (3^{-k-1})^s \le 2 \, (\operatorname{diam} U)^s . $$
一个点的$\mu_c$-测度为$0$。因此@thm:haus-mass-distribution与$b = 2$和$\varepsilon = \frac12$相乘得到$\mathcal{H}^s(C) \ge \frac12$。
:::

::: figure fig:haus-cantor-covers {fig=n6-haus-cantor-covers width=0.95}
阶段$C_0, \dots, C_4$：$C_k$有$2^k$个长度为$3^{-k}$的区间，且$2^k (3^{-k})^s = 1$。条带$U = [0.62, 0.69]$有$3^{-3} \le \operatorname{diam} U < 3^{-2}$，因此仅与一个$C_2$区间的部分相交，此处为$[\frac69, \frac79]$。
:::

事实上 $\mathcal{H}^s(C) = 1$，这由 @exr:haus-hausdorff 所证明。

## 开放集条件

上面的直观设想需要重叠不多的副本。相似映射$f_1, \dots, f_q$满足**开集条件**，如果存在非空有界开集$V$，使得对每个$i$有$f_i(V) \subseteq V$，并且对$i \ne j$有$f_i(V) \cap f_j(V) = \varnothing$。对康托集取$V = (0, 1)$，对谢尔宾斯基三角形取$T$内部的空心三角形。@fig:haus-koch展示了由比例为$\frac13$的四个映射得到的科赫曲线，其中有一个三角形$V$。

::: figure fig:haus-koch {fig=n6-haus-koch width=0.95}
科赫曲线的阶段$0$、$1$、$2$和$4$，以及在复数表示下的$f_1(z) = z/3$、$f_2(z) = e^{i\pi/3} z/3 + \frac13$、$f_3(z) = e^{-i\pi/3} z/3 + \frac12 + \frac{\sqrt3}{6} i$和$f_4(z) = z/3 + \frac23$的吸引子。阶段$k$有$4^k$段，长度为$(4/3)^k$。开放三角形$V$，其顶点为$0$、$1$和$\frac12 + \frac{\sqrt3}{6} i$，被涂色，在阶段$1$中，它的四个像也均被涂色，它们位于$V$内且互不重叠。
:::

::: theorem thm:haus-self-similar (自相似集的维数)
设$f_1, \dots, f_q$为$\mathbb{R}^n$的相似变换，相似比为$r_i \in (0, 1)$，设$F$为其吸引集，设$s$为相似比的相似维数。

1. $\mathcal{H}^s(F) \le (\operatorname{diam} F)^s < \infty$，所以 $\dim_H F \le s$。
2. 如果满足开集条件，则$\mathcal{H}^s(F) > 0$，因此$\dim_H F = s$。
:::

::: proof
（1）对于一个词 $w = i_1 \dots i_k$，设 $f_w = f_{i_1} \circ \dots \circ f_{i_k}$，为相似比率为 $r_w = r_{i_1} \cdots r_{i_k}$的相似变换。使用 $F = \bigcup_i f_i(F)$ $k$次，$F$是长度为 $k$的 $q^k$个词对应的集合 $f_w(F)$的并集。每个集合的直径为 $r_w \operatorname{diam} F \le \delta_k = (\max_i r_i)^k \operatorname{diam} F$，且 $\sum_w r_w^s = (\sum_i r_i^s)^k = 1$。因此 $\mathcal{H}^s_{\delta_k}(F) \le \sum_w (r_w \operatorname{diam} F)^s = (\operatorname{diam} F)^s$。设 $k \to \infty$。

（2）我们不给出此部分的证明。莫兰证明了由相似部分构成的集合的情形@moran1946，哈钦森则证明了满足开集条件的吸引子的情形@hutchinson1981。该证明将@thm:haus-mass-distribution应用于$F$上的自然测度，使每个$f_w(F)$获得质量$r_w^s$@falconer2014，第9章。
:::

所以，谢尔宾斯基三角形的维数是$\log 3/\log 2 \approx 1.5850$，科赫曲线的维数是$\log 4/\log 3 \approx 1.2619$。没有开集条件时，第（2）部分可能不成立（@exr:haus-hutchinson）。

::: check chk:haus-self-similar
1. 求五个相似映射的相似维数，其比例为$\frac13$。
2. 在证明@prop:haus-cantor中，$k$属于$U = [0.62, 0.69]$，它对$\mu_c(U)$给出了什么界限？
3. 为什么$x/2$和$x/2 + \frac12$在$\mathbb{R}$上满足开集条件？吸引子是什么？
:::
