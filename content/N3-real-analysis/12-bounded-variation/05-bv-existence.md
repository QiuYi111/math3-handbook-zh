---
title: 存在性与性质
---

一个步进积分器需要$f$在跳跃处连续，而一个光滑积分器适用于每个黎曼可积的$f$。对于一般的积分器，我们对$\alpha$要求更少，而对$f$要求更多：要求$\alpha$有界变差和$f$连续。这一对条件构成了本章的背景。

## 存在性

::: theorem thm:bv-rs-exists (积分的存在性)
设$f$在$[a, b]$上连续，且$\alpha \in BV[a, b]$成立。则$\int_a^b f \, d\alpha$存在。
:::

::: proof
首先设$\alpha$为递增的。设$\omega(\delta)$为$|f(u) - f(v)|$在$|u - v| \le \delta$上的上确界，当$\delta$趋近于$0$时由@thm:mcont-heine-cantor得出。在长度不超过$\delta$的一段区间上，有$M_i - m_i \le \omega(\delta)$，所以
$$ U(f, \alpha, P) - L(f, \alpha, P) = \sum_i (M_i - m_i) \Delta \alpha_i \le \omega(\operatorname{mesh}(P)) \big( \alpha(b) - \alpha(a) \big) . $$
这与网格趋于$0$，而@prop:bv-darboux-criterion给出了积分。对于$\alpha \in BV[a, b]$，@thm:bv-jordan写出$\alpha = \alpha(a) + p - n$，其中$p$和$n$递增。关于$p$和$n$的积分存在，常数积分器给出$0$，且总和与积分器成线性关系。所以$\int f \, d\alpha = \int f \, dp - \int f \, dn$存在。
:::

证明对递增的$\alpha$给出了更多内容：无论采用何种分段点，其和都趋近于积分，误差在$\omega(\operatorname{mesh}(P)) (\alpha(b) - \alpha(a))$之内。

## 界与作为函数的积分

::: proposition prop:bv-rs-bound (积分的上下界)
设$f$和$g$在$[a, b]$上连续，且$\alpha \in BV[a, b]$。

1. $\big| \int_a^b f \, d\alpha \big| \le \lVert f \rVert_\infty \, V_a^b(\alpha)$.
2. 如果$\alpha$是递增的且$f \le g$，那么$\int_a^b f \, d\alpha \le \int_a^b g \, d\alpha$。
3. 如果$\alpha$是递增的，则存在$\xi \in [a, b]$满足$\int_a^b f \, d\alpha = f(\xi) \big( \alpha(b) - \alpha(a) \big)$。
:::

::: proof
1. 每个和都满足$|S(f, \alpha, P, t)| \le \sum |f(t_i)| \, |\Delta \alpha_i| \le \lVert f \rVert_\infty V(\alpha, P) \le \lVert f \rVert_\infty V_a^b(\alpha)$，极限亦然。
2. $g - f \ge 0$对递增的$\alpha$的和是非负的，其极限也是非负的。
3. 设$m$和$M$分别为$f$的最小值和最大值。由第2部分可知，$\int f \, d\alpha$位于$m (\alpha(b) - \alpha(a))$与$M (\alpha(b) - \alpha(a))$之间。若$\alpha(b) = \alpha(a)$，则任意$\xi$均可。否则，商$\int f \, d\alpha / (\alpha(b) - \alpha(a))$位于$[m, M]$内，根据介值定理可得$\xi$。
:::

第一部分说明，对于固定的$\alpha \in BV[a, b]$，该映射
$$ \Lambda_\alpha(f) = \int_a^b f \, d\alpha $$ {#eq:bv-functional}
是一个从$C[a, b]$到$\mathbb{R}$的有界线性映射，具有最大范数，其中$\lVert \Lambda_\alpha \rVert \le V_a^b(\alpha)$在@def:nsp-operator-norm的意义下成立。有界线性映射是连续的，因此$f_n \to f$一致地给出$\int f_n \, d\alpha \to \int f \, d\alpha$。@sec:bv-riesz表明，$C[a, b]$上的每一个有界线性泛函都具有这种形式。

::: proposition prop:bv-rs-additive (区间上的可加性)
设$f$连续且$\alpha \in BV[a, b]$，且$a < c < b$。则
$$ \int_a^b f \, d\alpha = \int_a^c f \, d\alpha + \int_c^b f \, d\alpha . $$
:::

::: proof
由@prop:bv-additive可知，$\alpha$在$[a, c]$和$[c, b]$上具有有界变差，因此三个积分由@thm:bv-rs-exists存在。取包含$c$的$[a, b]$的划分$P$，其标签任意，且网格趋于$0$。每个$S(f, \alpha, P, t)$都是在$[a, c]$上的一个黎曼-斯蒂尔杰和与在$[c, b]$上的一个黎曼-斯蒂尔杰和之和，两者具有相同的网格界。取极限。
:::

## 分部积分法

::: theorem thm:bv-parts (分部积分法)
设 $f, \alpha \colon [a, b] \to \mathbb{R}$。若 $\int_a^b f \, d\alpha$存在，则 $\int_a^b \alpha \, df$存在，且
$$ \int_a^b f \, d\alpha + \int_a^b \alpha \, df = f(b) \alpha(b) - f(a) \alpha(a) . $$ {#eq:bv-parts}
:::

::: proof
设 $P = \{x_0, \dots, x_m\}$带标签 $t_i$，并置入 $t_0 = a$和$t_{m+1} = b$。我们将 $S(\alpha, f, P, t) = \sum_{i = 1}^{m} \alpha(t_i) \big( f(x_i) - f(x_{i-1}) \big)$按值 $f(x_i)$合并，使用分部求和法：
$$ f(b) \alpha(b) - f(a) \alpha(a) - S(\alpha, f, P, t) = \sum_{i = 0}^{m} f(x_i) \big( \alpha(t_{i+1}) - \alpha(t_i) \big) . $$
为了验证这一点，注意 $f(x_0) = f(a)$ 和 $f(x_m) = f(b)$，并比较两边每个 $f(x_i)$ 的系数。点 $a = t_0 \le t_1 \le \dots \le t_{m+1} = b$ 构成 $[a, b]$ 的一个划分 $Q$，一旦去掉重复的点，这些重复的点给出零项。点 $x_i$ 位于 $[t_i, t_{i+1}]$ 中，所以它是一个标签，而右侧是 $S(f, \alpha, Q, x)$。因为 $t_{i+1} - t_i \le x_{i+1} - x_{i-1}$ 对于 $1 \le i \le m - 1$，而 $t_1 - t_0 \le x_1 - x_0$ 和 $t_{m+1} - t_m \le x_m - x_{m-1}$，$Q$ 的网眼至多是 $P$ 网眼的两倍。当 $P$ 的网眼趋于 $0$ 时，$Q$ 的网眼也如此，而右侧趋于 $\int f \, d\alpha$。所以和 $S(\alpha, f, P, t)$ 趋于 $f(b) \alpha(b) - f(a) \alpha(a) - \int f \, d\alpha$。
:::

对于递增的$f$和$\alpha$与$f(a) = \alpha(a) = 0$，该公式是关于面积的一个陈述（@fig:bv-parts）。曲线$t \mapsto (\alpha(t), f(t))$将矩形$[0, \alpha(b)] \times [0, f(b)]$分成两部分。曲线下方的部分面积为$\int f \, d\alpha$，其左侧部分的面积为$\int \alpha \, df$。

::: figure fig:bv-parts {fig=n3-bv-parts width=0.6}
曲线$t \mapsto (\alpha(t), f(t))$是$\alpha(t) = 2t - t^2/2$和$f(t) = t^2/2 + t/4$对应的参数曲线，参数$t \in [0, 2]$。曲线下方区域的面积为$\int_0^2 f \, d\alpha = 1$，曲线左侧区域的面积为$\int_0^2 \alpha \, df = 4$。两块区域正好拼成面积为$\alpha(2) f(2) = 2 \cdot 2.5 = 5$的矩形。
:::

取@thm:bv-rs-exists，该定理给出了存在性的第二种情形：若$f$有界变差且$\alpha$连续，则$\int f \, d\alpha$存在。当$f$和$\alpha$都光滑时，@prop:bv-smooth-integrator把@eq:bv-parts化为 N1 中的分部积分公式（@thm:integration-by-parts）。

## 换元法

::: proposition prop:bv-change-variables (换元法)
设$\varphi \colon [c, d] \to [a, b]$连续、严格递增且为满射。若$\int_a^b f \, d\alpha$存在，则
$$ \int_c^d (f \circ \varphi) \, d(\alpha \circ \varphi) = \int_a^b f \, d\alpha . $$
:::

::: proof
$[c, d]$上带标签$\tau_i$的标记分割$s_0 < \dots < s_m$，通过这个分割映为$[a, b]$上带标签$t_i = \varphi(\tau_i)$的标记分割$x_i = \varphi(s_i)$，两个黎曼-斯蒂尔切斯和逐项相等。由于$\varphi$一致连续，当$s$的网格趋于零时，其像的网格也趋于$0$。所以$[c, d]$上的和趋于$\int_a^b f \, d\alpha$。
:::

积分器与参数无关。起作用的只有各点的顺序和$\alpha$的取值；自变量的递增变换不改变任何东西。

::: check chk:bv-existence
1. 用@eq:bv-parts从@eq:bv-floor-sum算出$\int_0^3 \lfloor x \rfloor \, dx$。
2. 设$\alpha$在$[0, 1]$上递增，且$\alpha(1) - \alpha(0) = 2$。证明$\big| \int_0^1 \sin(e^x) \, d\alpha \big| \le 2$。
3. 利用@prop:bv-rs-additive和@prop:bv-smooth-integrator证明$\int_{-1}^{1} x \, d|x| = 1$，并用@eq:bv-parts检验答案。
:::
