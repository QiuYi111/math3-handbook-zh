---
title: 一个部分较少的弱形式
---

这座塔源于强烈的需求：几乎每一对部件都必须是规则的。但要找到一个密集图在误差很小情况下的最大切割，我们只需要知道$e(X, Y)$中的$X, Y \subseteq V$。下一个引理用更少的部件给出了这些数值。

## 对所有集合对的求和

一个划分 $\mathcal{P} = \{V_1, \dots, V_k\}$ 预测了数字 $e(X, Y)$。对于偶数灰色块，其预测是
$$ e_{\mathcal{P}}(X, Y) = \sum_{i=1}^k \sum_{j=1}^k d(V_i, V_j) \, \lvert V_i \cap X \rvert \, \lvert V_j \cap Y \rvert . $$ {#eq:szrl-prediction}

::: theorem thm:szrl-weak (弗里兹与坎南的弱正则性引理)
设$0 < \varepsilon \le 1$，设$\mathcal{P}_0$是具有$n \ge 1$个顶点的图的顶点集$V$的一个划分，分成$m_0$部分。则$\mathcal{P}_0$有一个细化$\mathcal{P}$，其部分数至多为$m_0 \, 4^{1/\varepsilon^2}$。
$$ \lvert e(X, Y) - e_{\mathcal{P}}(X, Y) \rvert \le \varepsilon n^2 $$
对所有集合$X, Y \subseteq V$同时成立。特别地，对$\mathcal{P}_0 = \{V\}$至多有$4^{1/\varepsilon^2}$个部分。
:::

::: proof
计划：现在一个坏对 $(X, Y)$ 就足以证明整个划分。我们用 $X$ 和 $Y$ 剪裁所有部分。然后部分的数量仅增加 4 倍，能量增加 $\varepsilon^2$。

设$\mathcal{P}$为一个划分，设$X, Y \subseteq V$与$\lvert e(X, Y) - e_{\mathcal{P}}(X, Y) \rvert > \varepsilon n^2$。设$\mathcal{Q}$为$\mathcal{P}$、$\{X, V \setminus X\}$和$\{Y, V \setminus Y\}$的公共精化，不含空集。在$\mathcal{P}$的每一部分中，至多有四个部分。对于顶点$u, v$，若$u \in V_i$且$v \in V_j$，则定义$p(u, v) = d(V_i, V_j)$，并在$\mathcal{Q}$的各个部分中取相同的数值$p'(u, v)$。则$e_{\mathcal{P}}(X, Y)$是$p(u, v)$在所有$(u, v) \in X \times Y$上的和。由于$X$和$Y$是$\mathcal{Q}$的部分的并集，$p'(u, v)$在$X \times Y$上的和为$e(X, Y)$。由@lem:szrl-energy-pair应用于$\mathcal{P}$的所有部分对，
$$ q(\mathcal{Q}) - q(\mathcal{P}) = \frac{1}{n^2} \sum_{u, v \in V} \big( p'(u, v) - p(u, v) \big)^2 . $$ {#eq:szrl-energy-distance}
我们仅保留含有$(u, v) \in X \times Y$的项，并使用柯西-施瓦茨不等式（@thm:cauchy-schwarz）：
$$ q(\mathcal{Q}) - q(\mathcal{P}) \ge \frac{1}{n^2} \cdot \frac{\big( e(X, Y) - e_{\mathcal{P}}(X, Y) \big)^2}{\lvert X \rvert \, \lvert Y \rvert} > \frac{1}{n^2} \cdot \frac{\varepsilon^2 n^4}{n^2} = \varepsilon^2 . $$

从$\mathcal{P}_0$开始，只要存在坏对$(X, Y)$，就重复此步骤。经过$s$步后，能量至少为$s \varepsilon^2$。能量至多为1，所以$s \le \frac{1}{\varepsilon^2}$。该过程结束时，得到一个没有坏对的划分，且部分数至多为$m_0 \, 4^s \le m_0 \, 4^{1/\varepsilon^2}$。
:::

这是**弱正则性引理**。对于$\varepsilon = \frac{1}{4}$和$m_0 = 1$，至多有16步，至多$4^{16} = 4\,294\,967\,296$个部分。相同$\varepsilon$下的@prop:szrl-tower的界限是一个超过1000层的塔式结构。

## 几个矩形的和

对于$m_0 = 1$，证明中的$\mathcal{P}$部分由至多$\frac{2}{\varepsilon^2}$个集合$X$和$Y$构成。我们也可以直接使用这些集合。一个*矩形*是定义在$V \times V$上的函数，它在$X \times Y$上取常数值$c$，在其余区域取值为0。

::: proposition prop:szrl-rectangles (几个矩形的和)
设 $0 < \varepsilon \le 1$，设 $G$ 是一个有 $n \ge 1$ 个顶点的图。存在 $s \le \frac{1}{\varepsilon^2}$ 个实数 $c_1, \dots, c_s$ 和集合 $X_1, Y_1, \dots, X_s, Y_s \subseteq V$，使得
$$ \Big\lvert e(X, Y) - \sum_{t=1}^s c_t \, \lvert X \cap X_t \rvert \, \lvert Y \cap Y_t \rvert \Big\rvert \le \varepsilon n^2 \quad \text{for all } X, Y \subseteq V . $$
:::

::: proof
对于定义在$V \times V$上的实值函数$f$，设$f(X, Y)$为其在$X \times Y$上的所有取值之和，设$\lVert f \rVert^2$为所有$f(u, v)^2$的和。令$f_0(u, v) = 1$当$uv$是边时成立，否则为$0$。则有$\lVert f_0 \rVert^2 \le n^2$。假设对某些集合$X$和$Y$有$\lvert f_t(X, Y) \rvert > \varepsilon n^2$。设$c = \frac{f_t(X, Y)}{\lvert X \rvert \, \lvert Y \rvert}$为$f_t$在$X \times Y$上的平均值，设$f_{t+1}$为$f_t$减去在$X \times Y$上取值为$c$的矩形。则
$$ \lVert f_{t+1} \rVert^2 = \lVert f_t \rVert^2 - 2c \, f_t(X, Y) + c^2 \lvert X \rvert \, \lvert Y \rvert = \lVert f_t \rVert^2 - \frac{f_t(X, Y)^2}{\lvert X \rvert \, \lvert Y \rvert} < \lVert f_t \rVert^2 - \varepsilon^2 n^2 . $$
最多有 $\frac{1}{\varepsilon^2}$ 步。最后对所有 $X$ 和 $Y$ 进行 $\lvert f_s(X, Y) \rvert \le \varepsilon n^2$，而 $f_0 - f_s$ 是 $s$ 个矩形的和。
:::

@fig:szrl-weak展示了开口图前五步的图形。矩形有重叠。

::: figure fig:szrl-weak {fig=d7-szrl-weak width=1}
@fig:szrl-opening的图像及其由五个矩形近似的图形。（a）矩阵，顶点按组顺序排列。（b）五个矩形的和，数值较大的部分颜色更深。在每一步中，程序通过优化$X$和$Y$来寻找一个大的$\lvert f_t(X, Y) \rvert$。（c）经过$t$步后的和$\lVert f_t \rVert^2 / n^2$。它从$0.472$开始，即图的密度。
:::

::: pitfall pit:szrl-weak-is-weak (弱引理没有说明的内容)
误差$\varepsilon n^2$相较于整个矩阵来说很小，但相对于单个块而言并不小。如果$\mathcal{P}$有$k > \frac{1}{\sqrt{\varepsilon}}$部分，则每个块大约有$\frac{n^2}{k^2} < \varepsilon n^2$个单元格，而引理对此没有说明。因此，各部分的配对不必是规则的，位于@sec:szrl-regularity末尾的移除引理方案也就无法成立。
:::

::: check chk:szrl-weak
1. @thm:szrl-weak和@prop:szrl-rectangles分别给$\varepsilon = \frac{1}{2}$提供多少部分和多少个矩形？
2. 设$\mathcal{P}$为一个$\varepsilon$-正则划分。证明对所有$X, Y \subseteq V$有$\lvert e(X, Y) - e_{\mathcal{P}}(X, Y) \rvert \le 2 \varepsilon n^2$。
3. 为什么每个划分对应的$e_{\mathcal{P}}(V, V) = e(V, V)$是$\mathcal{P}$？
:::
