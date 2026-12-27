---
title: 证明
---

设$U \ne \mathbb{C}$为一个单连通区域，$a \in U$。证明在$\mathcal{S}_a$家族中寻找所需的映射，该家族由@eq:rmt-family中的$g$：$U$到$\mathbb{D}$的单值全纯映射构成，且满足$g(a) = 0$。选取$|g'(a)|$值最大的一个成员，并证明其是满射的。极值问题的思想源于Fejér和Riesz。

## 这个家庭不为空。

::: proposition prop:rmt-nonempty (第一张地图)
这个家庭$\mathcal{S}_a$不为空。
:::

::: proof
选择$b \in \mathbb{C} \setminus U$。函数$z - b$在$U$上是单射的，并且在那里没有零点。由@prop:rmt-square-root可知，它在$U$上有单射的平方根$h$，且$h(U)$避开$-h(U)$。集合$h(U)$是开集，因此包含一个圆盘$D(h(a), \rho)$，其满足$\rho > 0$。那么$-h(U)$包含$D(-h(a), \rho)$，且$h(U)$避开它：对所有$z \in U$，有$|h(z) + h(a)| \ge \rho$。所以
$$ g_0(z) = \frac{\rho}{h(z) + h(a)} $$
在$U$上全纯且单射，并且$|g_0| \le 1$。它不是常数，因此由最大模原理，$|g_0| < 1$。映射$\varphi_{g_0(a)} \circ g_0$取值于$\mathcal{S}_a$中，因为$\varphi_{g_0(a)}$是圆盘的自同构，它把$g_0(a)$送到$0$（@prop:conf-phi）。
:::

::: lean prop:rmt-nonempty
:::

## 最大的导数

::: proposition prop:rmt-extremal (极值映射) {lean="none: rests on thm:rmt-injective-limit"}
设 $M = \sup \{ |g'(a)| : g \in \mathcal{S}_a \}$。则 $0 < M < \infty$，且存在 $f \in \mathcal{S}_a$，满足 $|f'(a)| = M$。
:::

::: proof
由@prop:rmt-nonempty可知该族有一个成员，且其在$a$处的导数不是$0$（@prop:argp-univalent-derivative），所以$M > 0$。选取$r > 0$满足$\bar D(a, r) \subseteq U$。每个$g \in \mathcal{S}_a$都有$|g| < 1$，所以$|g'(a)| \le 1/r$由柯西估计（@thm:cif-estimates）得出，且$M \le 1/r$。

选择 $g_n \in \mathcal{S}_a$ 与 $|g_n'(a)| \to M$。这个家族 $\mathcal{S}_a$ 被 $1$ 所限制，因此根据蒙特尔定理（@thm:rmt-montel），存在一个子列在局部一致意义下收敛于某个 $f \in H(U)$。根据魏尔斯特拉斯定理，$f'(a)$ 是该子列在 $a$ 处导数的极限，所以 $|f'(a)| = M > 0$。因此 $f$ 不是常数，且 $f \in \mathcal{S}_a$ 由 @thm:rmt-injective-limit 得出。
:::

## 极值映射是满射的

::: proposition prop:rmt-onto (极值映射是满射的) {lean="none: needs the square root trick of Koebe with a computation of the derivative; the proof is long"}
设 $f \in \mathcal{S}_a$ 与 $|f'(a)| = M$。则 $f(U) = \mathbb{D}$。
:::

::: proof
假设某些$c \in \mathbb{D}$不是$f$的取值。那么$c \ne 0$，因为$f(a) = 0$。函数$\varphi_c \circ f$在$U$上是单射的，其值域在$\mathbb{D}$内，且没有零点。由@prop:rmt-square-root可知，它有一个单射的平方根$s$，且满足$s(U) \subseteq \mathbb{D}$，因为$|s|^2 = |\varphi_c \circ f| < 1$。令$w = s(a)$。则$w^2 = \varphi_c(f(a)) = \varphi_c(0) = -c$，且$g = \varphi_w \circ s$属于$\mathcal{S}_a$。

我们表示$f$到$g$。由于$s = \varphi_{-w} \circ g$和$f = \varphi_{-c} \circ s^2$，得$f = Q \circ g$与
$$ Q(\zeta) = \varphi_{-c} \big( \varphi_{-w}(\zeta)^2 \big) . $$ {#eq:rmt-koebe-q}
映射$Q$把$\mathbb{D}$映入$\mathbb{D}$，且$Q(0) = \varphi_{-c}(w^2) = \varphi_{-c}(-c) = 0$。它不单射，因为平方在$\pm \zeta \ne 0$处取相同的值；并且$\varphi_{-w}$是满射。因此$Q$不是绕数，由 Schwarz 引理（@thm:conf-schwarz-lemma）得$|Q'(0)| < 1$。导数也可以直接计算。令@eq:conf-phi-derivative、$|w|^2 = |c|$，
$$ Q'(0) = \varphi_{-c}'(-c) \cdot 2 w \cdot \varphi_{-w}'(0) = \frac{2 w (1 - |w|^2)}{1 - |c|^2} = \frac{2 w}{1 + |c|} , \qquad |Q'(0)| = \frac{2 \sqrt{|c|}}{1 + |c|} < 1 . $$ {#eq:rmt-koebe-derivative}
由链式法则 $f'(a) = Q'(0) \, g'(a)$，得 $|g'(a)| = |f'(a)| / |Q'(0)| > M$。这与 $M$的定义矛盾，因为 $g \in \mathcal{S}_a$。
:::

证明中的$g$图是*科贝步进*：两个圆盘自同构之间的平方根。当像点避开$c$时，它将导数在$a$处放大$\frac{1 + |c|}{2 \sqrt{|c|}}$倍。@fig:rmt-koebe-step展示了区域避开$c = 1/2$的情况。

::: figure fig:rmt-koebe-step {fig=n5-rmt-koebe-step width=1}
$W = \mathbb{D} \setminus [\frac12, 1)$的 Koebe 步遗漏了$c = \frac12$。（a）区域$W$以及圆$|z| = 0.2$和$0.4$。（b）经过$\varphi_c$以及在$(0, \pi)$中取平方根后：上半圆盘，其中$w = \sqrt{-c} = i/\sqrt 2$。（c）经过$\varphi_w$之后：一个位于$\mathbb{D}$中的区域，包含$0$。复合函数在$0$处的导数为$\frac{1 + c}{2 \sqrt c} \approx 1.061$。
:::

## 证明完毕

::: proof (@thm:rmt-riemann-mapping的证明)
由@prop:rmt-extremal知，存在$f \in \mathcal{S}_a$，满足$|f'(a)| = M$；由@prop:rmt-onto知，$f$是满射。所以$f$是$U$到$\mathbb{D}$的双射全纯映照，且由@prop:argp-univalent-derivative知$f' \ne 0$，所以$f$是共形映射。记$f'(a) = M e^{i\theta}$。则$e^{-i\theta} f$是到$\mathbb{D}$的共形映射，将$a$映到$0$，且在$a$处的导数为$M > 0$。由@thm:rmt-uniqueness知其唯一。
:::

该证明还说明了更多。黎曼映射$f$在所有$g \in \mathcal{S}_a$中使$|g'(a)|$取得最大值，并且是$\mathcal{S}_a$中唯一满足$g'(a) = M$的成员。事实上，即使不要求单射，它在所有满足$g(a) = 0$的、从$U$到$\mathbb{D}$的全纯映射$g$中也是极值的：$g \circ f^{-1}$将$\mathbb{D}$映入$\mathbb{D}$并固定$0$，故由 Schwarz 引理得$|g'(a)| \le f'(a)$。

该证明只在取平方根时用到单连通性：在@prop:rmt-nonempty和@prop:rmt-onto中。因此，它证明的内容比所陈述的更多。凡是在其上每个无零点的全纯函数都有平方根的区域$U \ne \mathbb{C}$，都与$\mathbb{D}$共形等价。下一节将用到这一点。

::: check chk:rmt-proof
在@prop:rmt-onto的证明中，设$c = 0.36$。$g$使$a$处的导数提高了多少倍？
:::

