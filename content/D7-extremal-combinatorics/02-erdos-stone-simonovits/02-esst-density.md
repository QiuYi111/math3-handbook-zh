---
title: 密度与平均值
---

设 $k \ge 2$。图是一个 2-正则超图，本节中没有任何内容使用 $k = 2$。从现在起，我们研究 k 正则超图。我们用 $\mathcal{G}$表示宿主超图，用 $\mathcal{H}$表示禁止的超图，其有 $v(\mathcal{H})$个顶点和 $e(\mathcal{H})$条边。

$\mathcal{H}$在$\mathcal{G}$中的一个副本是一个与$\mathcal{H}$同构的超图，其顶点是$\mathcal{G}$的顶点，其边是$\mathcal{G}$的边。该顶点集可以包含$\mathcal{G}$的更多边，因此副本不一定是诱导的。如果$\mathcal{G}$包含$\mathcal{H}$的一个副本，我们就说$\mathcal{G}$包含$\mathcal{H}$。否则，$\mathcal{G}$是$\mathcal{H}$-free的。

::: definition def:esst-hypergraph-density (超图的图兰密度)
设$k \ge 2$，$\mathcal{H}$是一个$k$一致超图，且至少有一条边。数$\operatorname{ex}(n, \mathcal{H})$是不含$\mathcal{H}$的$k$一致超图在$n$个顶点上所能有的最大边数。**超图$\mathcal{H}$的图兰密度**是
$$ \pi(\mathcal{H}) = \lim_{n \to \infty} \frac{\operatorname{ex}(n, \mathcal{H})}{\binom{n}{k}} . $$
设$\mathcal{F}$是$k$一致超图的一个非空族，其中每个超图至少有一条边。用不含$\mathcal{F}$中任何元素的超图，以同样的方式定义$\operatorname{ex}(n, \mathcal{F})$和$\pi(\mathcal{F})$。
:::

一个有$n \ge k$个顶点的$k$一致超图的密度，等于它的边数除以$\binom{n}{k}$。当$k = 2$时，就回到@def:tur-turan-density。极限存在的原因与那里相同。

::: proposition prop:esst-density-exists (商不会增加)
设$\mathcal{F}$是$k$一致超图的一个非空族，其中每个超图至少有一条边。对每个$n \ge k$，
$$ \frac{\operatorname{ex}(n + 1, \mathcal{F})}{\binom{n+1}{k}} \le \frac{\operatorname{ex}(n, \mathcal{F})}{\binom{n}{k}} . $$
所以极限$\pi(\mathcal{F})$存在，且$\pi(\mathcal{F}) \le \operatorname{ex}(n, \mathcal{F})/\binom{n}{k}$对每一个$n \ge k$成立。
:::

::: proof
设$\mathcal{G}$是不含$\mathcal{F}$的超图，有$n + 1$个顶点和$e = \operatorname{ex}(n + 1, \mathcal{F})$条边。依次去掉每个顶点，得到$n + 1$个有$n$个顶点的超图。每个超图都不含$\mathcal{F}$，因此至多有$\operatorname{ex}(n, \mathcal{F})$条边。$\mathcal{G}$的一条边，当被去掉的顶点不是它的$k$个顶点之一时才会保留下来，因此它一共保留$n + 1 - k$次。所以
$$ (n + 1 - k) \, e \le (n + 1) \operatorname{ex}(n, \mathcal{F}) . $$ {#eq:esst-average}
由于$(n + 1 - k) \binom{n+1}{k} = (n + 1) \binom{n}{k}$，两边相除就得到这个不等式。$[0, 1]$中不增的数列有极限，且该极限不超过它的每一项。
:::

从所有$n$元集到整体的这一步是一个平均过程：将$\mathcal{G}$的密度看作它在$n$个顶点上的诱导子超图密度的平均值。更一般地，设$k \le m \le n$，$\mathcal{G}[M]$是$\mathcal{G}$在$M$个顶点组成的集合$m$内的边所构成的超图。每条边都落在$\binom{n}{m}$个集合中的$\binom{n-k}{m-k}$个里，所以
$$ \frac{e(\mathcal{G})}{\binom{n}{k}} = \frac{1}{\binom{n}{m}} \sum_{\lvert M \rvert = m} \frac{e(\mathcal{G}[M])}{\binom{m}{k}} . $$ {#eq:esst-mean}

::: example ex:esst-k4 (从小情形的界估计$K_4$)
不含$K_4$的图，在5个顶点时最多有$t_3(5) = 8$条边，在8个顶点时最多有$t_3(8) = 21$条边。所以
$$ \pi(K_4) \le \frac{8}{10} = \frac{4}{5} \qquad \text{and} \qquad \pi(K_4) \le \frac{21}{28} = \frac{3}{4} . $$
真值是$\frac{2}{3}$。这些界不需要了解大图：只要对8个顶点做有限次检查，就能得到对所有$n \ge 8$都成立的结论。
:::

@fig:esst-average显示三个图的比值如何下降。对$K_3$和$K_4$，比值下降到正的极限。对星图$K_{1,3}$，极值图的每个顶点度数都是2，所以当$n \ge 3$时，$\operatorname{ex}(n, K_{1,3}) = n$，从而比值$2/(n-1)$下降到0。

::: figure fig:esst-average {fig=d7-esst-average width=1}
$\operatorname{ex}(n, H)/\binom{n}{2}$对$4 \le n \le 30$与$H = K_4$，以及对$K_3$与星图$K_{1,3}$的取值。这些值分别是$t_3(n)$、$\lfloor n^2/4 \rfloor$和$n$，除以$\binom{n}{2}$。虚线表示极限$2/3$和$1/2$。星图的极限是$0$，即横轴。
:::

::: pitfall pit:esst-below-limit (极值图的密度高于极限)
比值从上方下降到$\pi(\mathcal{H})$。所以对每个$n \ge k$，$\operatorname{ex}(n, \mathcal{H}) \ge \pi(\mathcal{H}) \binom{n}{k}$，并且从不小于它。例如$\operatorname{ex}(8, K_4) = 21 > \frac{2}{3} \cdot 28 \approx 18.7$。一个密度略高于$\pi(\mathcal{H})$的超图，在$n$较小时不一定包含$\mathcal{H}$。
:::

## 超饱和

按定义，密度为$\pi(\mathcal{H}) + \varepsilon$且$n$很大的超图含有一个$\mathcal{H}$的副本。事实上，它含有所有可能副本中的正比例。这个现象称为**超饱和**。证明只用一个想法：对固定的$m$，许多$m$元集都过于稠密，每个这样的集合都给出一个副本。

::: theorem thm:esst-supersaturation (超饱和)
设$k \ge 2$，$\mathcal{H}$是一个$k$一致超图，有$v$个顶点且至少有一条边，并设$\varepsilon > 0$。存在$\delta > 0$和$n_0$（它们依赖于$\mathcal{H}$和$\varepsilon$），使得每个在$n \ge n_0$个顶点上有至少$(\pi(\mathcal{H}) + \varepsilon) \binom{n}{k}$条边的$k$一致超图$\mathcal{G}$，都至少含有$\delta n^v$个$\mathcal{H}$的副本。
:::

::: proof
记$\pi = \pi(\mathcal{H})$。由极限的定义，存在满$\operatorname{ex}(m, \mathcal{H}) \le (\pi + \frac{\varepsilon}{2}) \binom{m}{k}$的$m \ge v$。取满足条件的最小的$m$，这样$m$只依赖于$\mathcal{H}$和$\varepsilon$。设$n \ge n_0 = m$。

*许多稠密集。* 称$M$的$m$个顶点组成的集合是*稠密的*，如果$\mathcal{G}[M]$的密度大于$\pi + \frac{\varepsilon}{2}$；令$\alpha$为那些稠密的$m$-集的集合。稠密集的密度至多为1，其他集合至多为$\pi + \frac{\varepsilon}{2}$。由@eq:esst-mean，
$$ \pi + \varepsilon \le \alpha \cdot 1 + (1 - \alpha) \left( \pi + \frac{\varepsilon}{2} \right) \le \alpha + \pi + \frac{\varepsilon}{2} . $$
所以$\alpha \ge \frac{\varepsilon}{2}$。

*多份副本。* 一个丰富的集合$M$内部包含超过$\operatorname{ex}(m, \mathcal{H})$条边，因此$\mathcal{G}[M]$中包含$\mathcal{H}$的一个副本。一个副本有$v$个顶点，所以它恰好位于恰好$\binom{n-v}{m-v}$个大小为$m$的集合内。副本的数量至少为
$$ \frac{\varepsilon}{2} \cdot \frac{\binom{n}{m}}{\binom{n-v}{m-v}} = \frac{\varepsilon}{2} \cdot \frac{\binom{n}{v}}{\binom{m}{v}} \ge \frac{\varepsilon}{2 \, v^v \binom{m}{v}} \, n^v , $$
因为当$n \ge v$时，有$\binom{n}{m} \binom{m}{v} = \binom{n}{v} \binom{n-v}{m-v}$和$\binom{n}{v} \ge (n/v)^v$。取$\delta = \varepsilon / (2 \, v^v \binom{m}{v})$。
:::

::: example ex:esst-rich (有8个顶点的图中的稠密集)
@fig:esst-supersaturation中的图有8个顶点和19条边，所以它的密度是$19/28 \approx 0.679$。设$\mathcal{H} = K_3$，$m = 4$，且$\operatorname{ex}(4, K_3) = 4$。一个有4个顶点、5条或6条边的集合含有一个三角形。由@eq:esst-mean，4元集的平均边数是$6 \cdot 19/28 \approx 4.07$，所以有些4元集至少有5条边。图把这些集合数了出来。
:::

::: figure fig:esst-supersaturation {fig=d7-esst-supersaturation width=1}
4个顶点的稠密集。（a）一个有8个顶点和19条边的图：$K_{4,4}$，两部分为$\{1, 2, 3, 4\}$和$\{5, 6, 7, 8\}$，边为$12$、$23$和$56$。（b）每个4顶点集合用一个点表示，共70个点，按边数放在相应的列中。平均值是$57/14 \approx 4.07$。有5条或6条边的20个集合被标出，它们每个都含有一个三角形。
:::

证明中的数$\delta$很小。对于三角形，@prop:tur-triangle-count要好得多，@exr:esst-delta-triangle比较了两者。后面我们只需要$\delta$为正。

::: check chk:esst-density
1. 设$\operatorname{ex}(7, \mathcal{H}) = 20$，其中$\mathcal{H}$是3一致超图。你能得到$\operatorname{ex}(8, \mathcal{H})$和$\pi(\mathcal{H})$的哪些界？
2. 为什么@thm:esst-supersaturation的证明需要$m \ge v$？
3. 一个有$n$个顶点的图的密度为$\pi(H) + \varepsilon$。为什么它对常数$c$（只依赖于$H$）至多含有$c \, n^{v(H)}$个$H$的副本？
:::
