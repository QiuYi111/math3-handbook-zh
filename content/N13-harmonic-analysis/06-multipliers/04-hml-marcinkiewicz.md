---
title: 马尔钦凯维奇的乘数定理
---

即使符号的变差是无限的，只要它分散在各个八度上，它仍可以是乘子。在每个八度中，我们使用上一节的论证，而利特伍德和帕莱的精细分解把各个八度拼接起来。这些部分几乎相互独立，因此各八度的常数不会相加。

::: theorem thm:hml-marcinkiewicz (马钦斯基) {lean="none: new; Mathlib has no Littlewood-Paley theory"}
设$1 < p < \infty$。设$m$是定义在$\mathbb{R}$和$A \ge 0$上的函数，且满足$|m| \le A$，并且在每个区间$[2^j, 2^{j+1}]$和$[-2^{j+1}, -2^j]$、$j \in \mathbb{Z}$上，$m$的变化量至多为$A$。则$m \in \mathcal{M}_p(\mathbb{R})$和
$$ \lVert m \rVert_{\mathcal{M}_p} \le C_p A , $$ {#eq:hml-marcinkiewicz}
其中$C_p$仅依赖于$p$。
:::

这就是**马尔钦凯维奇的乘子定理**。@fig:hml-variation展示了一个满足该定理的符号，尽管它在$[0, 1]$上的变差是无限的。在证明中，我们把$m$在一个八度上写成在点$t_i$处切割所得各项之和，系数为$\delta_i$。$|\delta_i|$之和至多为$A$，但其项数没有上界。我们使用带权重$|\delta_i|$的柯西-施瓦茨不等式，使结果中只出现这个和。

::: figure fig:hml-variation {fig=n13-hml-variation width=0.9}
定义符号$m(\xi) = 2 - 2^{-j} \xi$，其中$2^j \le \xi < 2^{j+1}$，$j \in \mathbb{Z}$。在每个八度中，它从$1$降到$0$，再跳回$1$。因此它在$[2^j, 2^{j+1}]$上的变差为$2$，在$[2^{-k}, 1]$上的变差为$2k$。
:::

::: proof
*准备。* 函数$m$几乎处处等于$m 1_{(0, \infty)}$与$m 1_{(-\infty, 0)}$之和，且反射$\xi \mapsto -\xi$依照规则4保持范数。因此我们可以假设$m(\xi) = 0$对$\xi \le 0$成立。对于区间$I$，定义算子$S_I$，其符号为$1_I$。令$I_j = [2^j, 2^{j+1})$。

*简单符号。* 设 $k \ge 1$。对于 $|j| \le k$，将 $I_j$ 除以点 $t_{j,i} = 2^j (1 + i 2^{-k})$、$0 \le i \le 2^k$，分成 $2^k$ 等份。设 $m_k(\xi) = m(t_{j,i})$ 对于 $t_{j,i} \le \xi < t_{j,i+1}$，且 $m_k = 0$ 在这些 $I_j$ 之外。如同证明 @prop:hml-bounded-variation 中所述，$m_k \to m$ 几乎处处成立。根据规则 5，只需将 $\lVert m_k \rVert_{\mathcal{M}_p}$ 有界地限制在 $C_p A$ 内，且 $C_p$ 与 $k$ 无关。

一个八度。设$\delta_{j,0} = m(2^j)$和$J_{j,0} = I_j$。对于$1 \le i < 2^k$，设$\delta_{j,i} = m(t_{j,i}) - m(t_{j,i-1})$和$J_{j,i} = [t_{j,i}, 2^{j+1})$。在$I_j$上我们有
$$ m_k = \sum_i \delta_{j,i} \, 1_{J_{j,i}} , \qquad \sum_i |\delta_{j,i}| \le |m(2^j)| + A \le 2A . $$ {#eq:hml-steps}
设 $f \in L^2 \cap L^p$、$f_j = S_{I_j} f$ 和 $g_j = S_{I_j} T_{m_k} f$。由于 $J_{j,i} \subset I_j$，我们有 $g_j = \sum_i \delta_{j,i} S_{J_{j,i}} f_j$。由柯西-施瓦茨不等式
$$ |g_j|^2 \le \Big( \sum_i |\delta_{j,i}| \Big) \sum_i |\delta_{j,i}| \, |S_{J_{j,i}} f_j|^2 \le 2A \sum_i \big| S_{J_{j,i}} \big( |\delta_{j,i}|^{1/2} f_j \big) \big|^2 . $$ {#eq:hml-weights}

*所有八度音程。* 这些成对的$(j, i)$构成一个有限列表。@lem:hlp-intervals对于音程$J_{j,i}$和函数$|\delta_{j,i}|^{1/2} f_j$给出
$$ \Big\lVert \Big( \sum_j |g_j|^2 \Big)^{1/2} \Big\rVert_p \le (2A)^{1/2} C \Big\lVert \Big( \sum_j \sum_i |\delta_{j,i}| \, |f_j|^2 \Big)^{1/2} \Big\rVert_p \le 2AC \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p , $$
其中$C$只依赖于$p$。符号$m_k$是有限个切割之和，因此由@prop:hml-polygon得$T_{m_k} f \in L^2 \cap L^p$。令$F = S_{(0, \infty)} f$。用@thm:hlp-sharp中的算子$D_j$，对$|j| \le k$有$D_j F = f_j$和$D_j T_{m_k} f = g_j$，对$|j| > k$有$D_j T_{m_k} f = 0$。该定理关于$F$的上界、关于$T_{m_k} f$的下界以及关于$F$的@prop:hml-polygon合起来给出
$$ \lVert T_{m_k} f \rVert_p \le C \Big\lVert \Big( \sum_j |g_j|^2 \Big)^{1/2} \Big\rVert_p \le CA \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p \le CA \lVert F \rVert_p \le CA \lVert f \rVert_p . $$
所有常数都不依赖于$k$。
:::

若$m$在$\xi \ne 0$处有连续导数，则它在$[2^j, 2^{j+1}]$上的变差为$\int_{2^j}^{2^{j+1}} |m'| \, d\xi$。所以，只要满足下面的条件，该条件就成立：
$$ |m(\xi)| \le A , \qquad |\xi \, m'(\xi)| \le A \qquad (\xi \ne 0) , $$ {#eq:hml-line-condition}
因为这时积分至多为$A \log 2$。

::: example ex:hml-marcinkiewicz (直线上的四个符号)
1. *符号.* 设 $m = \varepsilon_j$ 对应 $2^j \le |\xi| < 2^{j+1}$，其中任意 $\varepsilon_j \in \{1, -1\}$。在一个闭合八度内的变化至多为 $2$，在末端存在跳跃。因此所有这些符号的范数均小于一个常数 $C_p$。
2. *虚数幂。* 设 $m(\xi) = |\xi|^{is}$ 与 $s \in \mathbb{R}$。则有 $|m| = 1$ 和 $|\xi m'(\xi)| = |s|$。因此范数至多为 $C_p (1 + |s|)$。
3. *光滑切割。* 设 $m(\xi) = \frac{1}{1 + \xi^2}$。在 $\mathbb{R}$ 上的变化为 $2$，因此 @prop:hml-bounded-variation 足够。
4. 一个啁啾声。设 $m(\xi) = e^{i\xi^2}$。则 $|\xi m'(\xi)| = 2\xi^2$，其无界。该定理对此说 nothing，且由 @prop:hml-chirp可知，符号不是 $p \ne 2$ 的乘子。
:::

这个条件不是必要的：符号$e^{i|\xi|}$的@ex:hml-wave不满足它。但像范数一样，它在缩放下是不变的。对$|m|$和$|m'|$的界不具有不变性，因此不够。根据规则4，它会对所有光滑的$m$给出相同的界，只要$|m| \le 1$和$m'$有界，因此对$\chi(\xi / R) e^{i\xi^2}$也成立，其中$0 \le \chi \le 1$是一个光滑截断函数，$\chi(0) = 1$。对于$p \ne 2$，规则5与$R \to \infty$矛盾，违背了@prop:hml-chirp。

::: check chk:hml-marcinkiewicz
1. $m(\xi) = \sin(\log |\xi|)$是否满足定理的条件？$m(\xi) = \sin \xi$呢？
2. 证明中在哪里用到了“点的个数不影响结果”这一事实，其中点是$t_{j,i}$？
3. 对哪些$a \in \mathbb{R}$，由在$|\xi| \le 1$上取$m(\xi) = |\xi|^a$、在$|\xi| > 1$上取$m(\xi) = 1$所定义的函数满足该条件？
:::
