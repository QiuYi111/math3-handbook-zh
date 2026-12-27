---
title: 不含H的图的容器
---

## 这个引理，一遍又一遍

容器引理把$V$缩小一小部分。只要还有足够多的边，我们就对其容器内的超图再次应用它，如此反复。下面的推论正是这样做的。其中$E$是最后我们保留的边数。

::: corollary cor:hcon-iterate (边数较少的容器)
设$k \ge 2$，设$\mathcal{H}$是$k$-一致超图，其顶点集$V$有$N \ge 1$个元素，又设$E > 0$是实数。设$b$和$r$是正整数，使得
$$ \Delta_\ell(\mathcal{H}) \le \Big( \frac bN \Big)^{\ell - 1} \frac Er \qquad \text{for } \ell = 1, 2, \dots, k . $$ {#eq:hcon-iterate-condition}
则存在从$V$的子集到$V$的子集的函数$f$，使得$\mathcal{H}$的每个独立集$I$都有一个子集$S$，满足
$$ \lvert S \rvert \le 2^{k(k+1)} (k-1)\, \frac{b N}{r} \qquad \text{and} \qquad S \subseteq I \subseteq f(S) , $$
且$\mathcal{H}[f(S)]$的边数少于$E$。
:::

::: proof
我们定义集合$A_0 \supseteq A_1 \supseteq \dots$，它们都包含$I$。令$A_0 = V$。假设已给定$A_j$。若$\mathcal{H}[A_j]$的边数少于$E$，就停止。否则，令$N_j = \lvert A_j \rvert$。由$N_j \le N$和$e(\mathcal{H}[A_j]) \ge E$得
$$ \Delta_\ell(\mathcal{H}[A_j]) \le \Delta_\ell(\mathcal{H}) \le \Big( \frac bN \Big)^{\ell-1} \frac Er \le \Big( \frac{b}{N_j} \Big)^{\ell-1} \frac{e(\mathcal{H}[A_j])}{r} . $$
所以@lem:hcon-container对$\mathcal{H}[A_j]$成立，且使用相同的数$b$和$r$。我们把$V$的序也用于它的子集。集合$I$在$\mathcal{H}[A_j]$中是独立集。由引理得到它的指纹$S_j$和容器$A_{j+1} \subseteq A_j$。

每一步至少去掉$\delta r$个顶点，其中$\delta = 2^{-k(k+1)}$。所以至多有$N/(\delta r)$步。设$S$为所有集合$S_j$的并。则$S \subseteq I$，且
$$ \lvert S \rvert \le (k-1) b \cdot \frac{N}{\delta r} . $$

还需证明最后一个集合$A_j$只依赖于$S$。我们把$I$换成$S$，重复同样的步骤。我们断言各个集合$A_j$相同。这对$A_0$成立。假设它对$A_j$成立。我们有$S_j \subseteq S \subseteq I$。于是@lem:hcon-container的性质3说明，$S$在$\mathcal{H}[A_j]$中的指纹也是$S_j$。那么它也有相同的容器$A_{j+1}$。所以最后这个集合是一个只用到$S$的过程的结果，我们称它为$f(S)$。对其余所有集合$S$，我们规定$f(S) = \emptyset$。
:::

证明说的不止是“存在一个指纹序列”。并集$S$中没有标记能指出哪个元素属于哪一步。性质3说明我们不需要这样的标记。

## 2-密度

我们想对图$H$在$K_n$中所有副本构成的超图使用该推论。这样就需要知道有多少个副本包含给定的$\ell$条边。这取决于$H$的$\ell$条边至少必须覆盖多少个顶点。

::: definition def:hcon-two-density (2-密度)
设$H$是一个满足$v(H) \ge 3$且至少有一条边的图。$H$的**2-密度**是
$$ m_2(H) = \max \Big\{ \frac{e(F) - 1}{v(F) - 2} : F \text{ is a subgraph of } H, \ v(F) \ge 3 \Big\} . $$ {#eq:hcon-two-density}
:::

::: example ex:hcon-two-densities (四个图的2-密度)
*三角形。* 图本身给出$\frac{3-1}{3-2} = 2$。它的其他三顶点子图边数更少。所以$m_2(K_3) = 2$。

*四边形。* 图本身给出$\frac{4-1}{4-2} = \frac32$。三顶点子图至多有两条边，至多给出1。所以$m_2(C_4) = \frac32$。

*图$K_4$。* 它给出$\frac{6-1}{4-2} = \frac52$，而其中的三角形给出2。所以$m_2(K_4) = \frac52$。

*六边形。* 它给出$\frac{6-1}{6-2} = \frac54$。顶点数更少、有$v$个顶点的子图至多有$v - 1$条边，至多给出$\frac{v-2}{v-2} = 1$。所以$m_2(C_6) = \frac54$。
:::

@fig:hcon-two-density画出了这些图，还多画了一个，即第四个图。在第四个图中，最大值来自一个真子图。

::: figure fig:hcon-two-density {fig=d7-hcon-two-density width=1}
五个图及其2-密度。粗边构成一个在@eq:hcon-two-density中达到最大值的子图。在第四个图中，只有三角形达到这个最大值。最后一行给出幂$n^{-1/m_2(H)}$，它就是@thm:hcon-containers中指纹的密度。
:::

若$H$有某个顶点的度数至少为2，则两条边构成的路径给出$m_2(H) \ge \frac{2-1}{3-2} = 1$。若最大度数为1，则有$s \ge 1$条边的子图至少有$2s$个顶点，所以其商至多为$\frac12$。下一个引理解释了为什么要这样定义。

::: lemma lem:hcon-codegrees (包含给定边的副本)
设$H$是没有孤立顶点、且有顶点度数至少为2的图。设$h = v(H)$、$k = e(H)$和$m = m_2(H)$。对$n \ge 1$，令$\mathcal{H}_n$为$k$-一致超图，其顶点是$[n]$中的所有二元组，其边是$K_n$中$H$的各个副本的边集。则
$$ \Delta_\ell(\mathcal{H}_n) \le h^h\, n^{h - 2 - (\ell-1)/m} \qquad \text{for } 1 \le \ell \le k . $$
:::

::: proof
设$T$是$\ell$个二元组的集合，它们位于$H$的某个副本中。$T$中的这些二元组构成一个没有孤立顶点的图$F$，它与$H$的某个子图同构。我们断言
$$ v(F) \ge 2 + \frac{\ell - 1}{m} . $$ {#eq:hcon-span}
对于$\ell = 1$，两边都是2。对于$\ell \ge 2$，有$v(F) \ge 3$，所以由$m$的定义得$\frac{\ell - 1}{v(F) - 2} \le m$。这就是@eq:hcon-span。

每个包含$T$的$H$副本都是在单射$V(H) \to [n]$下$H$的像，且该映射的像包含$V(F)$。对$F$的每个顶点，我们选取$H$中被映到它的顶点。这样的选择至多有$h^{v(F)} \le h^h$种。对于$H$其余$h - v(F)$个顶点，其像的选择各至多有$n^{h - v(F)}$种。所以这样得到的副本至多有$h^h n^{h - v(F)}$个，@eq:hcon-span给出这个界。
:::

## 容器定理

::: theorem thm:hcon-containers (不含$H$的图的容器)
设$H$是一个至少有一个度数不小于2的顶点的图，并设$\varepsilon > 0$。存在只依赖于$H$和$\varepsilon$的常数$C$。对每个$n \ge 1$，存在从$[n]$上的图到$[n]$上的图的函数$f$，它具有两个性质。

1. 每个$[n]$上的不含$H$图$G$都有一个$[n]$上的子图$S$，它至多有$C n^{2 - 1/m_2(H)}$条边，并且满足$S \subseteq G \subseteq f(S)$。
2. 对每个$[n]$上的图$S$，图$f(S)$中$H$的副本少于$\varepsilon n^{v(H)}$个。
:::

::: proof
*孤立顶点。*设$H'$是$H$去掉孤立顶点后得到的图，并设$h' = v(H')$。一个$[n]$个顶点图中的一个$H$副本，由一个$H'$副本和$v(H) - h'$个其他顶点组成。所以一个$H'$副本少于$\varepsilon n^{h'}$个的图，其$H$副本也少于$\varepsilon n^{v(H)}$个。若$n \ge v(H)$，则一个$[n]$上的图不含$H$当且仅当它不含$H'$。若$n < v(H)$，$[n]$上就没有$H$的副本。那么，当$C \ge v(H)^2$时，$S = G$和$f(S) = S$具有这两个性质。@eq:hcon-two-density中的最大值至少为 1，所以它由一条至少含两条边的子图达到。去掉它的孤立顶点，商不会变小。所以$m_2(H') = m_2(H)$。因此，只要对没有孤立顶点的图证明定理就够了。

*数字。* 设$H$没有孤立顶点，且设$h = v(H)$、$k = e(H) \ge 2$、$m = m_2(H) \ge 1$和$c = h^h$。设$\mathcal{H}_n$为@lem:hcon-codegrees的超图。它有$N = \binom n2$个顶点。

首先设$\varepsilon n^2 < c$。如果$S$不含$H$，就取$S = G$和$f(S) = S$。此时有$e(S) \le \frac12 n^2 \le \frac{c}{2\varepsilon}$。对所有其他的图$S$，令$f(S)$为没有边的图。若$C \ge \frac{c}{2 \varepsilon}$，则两个性质都成立，因为$n^{2 - 1/m} \ge 1$。

现在设$\varepsilon n^2 \ge c$。于是，只要取$\varepsilon < 1$，就有$n \ge 2$，这是允许的。我们令
$$ E = \varepsilon n^h , \qquad r = \Big\lfloor \frac{\varepsilon n^2}{c} \Big\rfloor , \qquad b = \big\lceil n^{2 - 1/m} \big\rceil . $$ {#eq:hcon-choice}
这时有$\frac Er \ge c\, n^{h-2}$和$\frac bN \ge \frac{2 b}{n^2} \ge n^{-1/m}$。由@lem:hcon-codegrees，
$$ \Delta_\ell(\mathcal{H}_n) \le c\, n^{h-2} \big( n^{-1/m} \big)^{\ell - 1} \le \Big( \frac bN \Big)^{\ell - 1} \frac Er \qquad (1 \le \ell \le k) . $$
所以@cor:hcon-iterate适用于$\mathcal{H}_n$。一个不含$H$的图$G$在$[n]$上是一个独立集$\mathcal{H}_n$。推论得出$S \subseteq G \subseteq f(S)$，其中$f(S)$包含少于$E = \varepsilon n^h$条$\mathcal{H}_n$的边，即$H$的副本。对于不是指纹的集合$S$，$f(S)$为空且没有副本。

$S$的大小。我们有$r \ge \frac{\varepsilon n^2}{2c}$、$b \le 2 n^{2-1/m}$和$N \le \frac12 n^2$。所以
$$ \lvert S \rvert \le 2^{k(k+1)} (k-1) \cdot \frac{2 n^{2 - 1/m} \cdot \frac12 n^2 \cdot 2c}{\varepsilon n^2} = 2^{k(k+1) + 1} (k-1)\, \frac{c}{\varepsilon}\, n^{2 - 1/m} . $$
这也包括$n$很小的情况，因为$\frac{c}{2\varepsilon}$小于这个界中的因子。
:::

是什么驱动了迭代？每一步中，当前容器至少有$\varepsilon n^h$个$H$的副本，而引理需要的正是这一点。证明没有用到极值数的任何定理。步骤数至多为$N/(\delta r) \le 2^{k(k+1)} c/\varepsilon$，它与$n$无关。@fig:hcon-iteration给出了一个小例子。

::: figure fig:hcon-iteration {fig=d7-hcon-iteration width=1}
程序求得的@cor:hcon-iterate个容器覆盖$[7]$（@ex:hcon-link）中的九个三元组$\{x, y, x + y\}$，其中$b = 4$、$r = 1$和$E = 5$。一个点的高度是容器中三元组的个数，虚线的对应高度为$E = 5$。第一次使用引理时，用七个容器代替了$[7]$个。其中两个仍含有5个三元组（空心点），所以对这两个再各用一次引理。最后的十个容器（实心点）少于5个三元组，并且包含全部61个独立集。
:::

## 两个推论

::: corollary cor:hcon-number (容器的数量)
设$H$和$\varepsilon$如@thm:hcon-containers所述。存在具有如下性质的常数$C'$：对每个$n \ge 2$，都有一个至多包含$n^{C' n^{2 - 1/m_2(H)}}$个$[n]$上的图的列表，每个图中的$H$的副本少于$\varepsilon n^{v(H)}$个；每个$[n]$上的不含$H$图都是列表中某图的子图。
:::

::: proof
对每个$[n]$上至多有$s = C n^{2-1/m_2(H)}$条边的图$S$，取对应的图$f(S)$。由@eq:hcon-number-of-containers，这样的图至多有$\big( \binom n2 + 1 \big)^s \le n^{2s}$个。所以$C' = 2C$就足够了。
:::

对三角形，$2 - \frac{1}{m_2} = \frac32$。这就给出了我们在@sec:hcon-opening中想要的简短列表。

这些容器中$H$的副本很少。它们的边也很少吗？这里需要用到超饱和。记$\pi(H)$为Turán密度（@def:tur-turan-density）。

::: corollary cor:hcon-few-edges (容器的边很少)
设$H$是一个有一个度数至少为2的顶点的图，并设$\varepsilon > 0$。存在常数$C$和$n_0$，使得对每个$n \ge n_0$，都有一个从$[n]$上的图到$[n]$上的图的函数$f$，它满足@thm:hcon-containers的性质1，并且
$$ e(f(S)) \le (\pi(H) + \varepsilon) \binom n2 \qquad \text{for each } S . $$
:::

::: proof
由@thm:esst-supersaturation可知，对于$k = 2$，存在$\delta > 0$和$n_0$，使得每个具有$n \ge n_0$个顶点且至少有$(\pi(H) + \varepsilon) \binom n2$条边的图，都包含至少$\delta n^{v(H)}$个$H$的副本。我们用@thm:hcon-containers代入$\delta$以代替$\varepsilon$。那么$f(S)$的副本少于$\delta n^{v(H)}$个，因此它少于$(\pi(H) + \varepsilon) \binom n2$条边。
:::

::: pitfall pit:hcon-large-constant (常数$C$很大)
对三角形，$k = 3$且$c = 27$。证明给出$C = 2^{13} \cdot 2 \cdot 27/\varepsilon$，这大于$400\,000/\varepsilon$。$[n]$上的图少于$\frac12 n^2$条边，只要$\sqrt n < 2C$，这个数就小于$C n^{3/2}$。所以这个定理对$n < 10^{11}$没有给出任何结论。它是一条关于数的增长的定理，而不是为小的$n$列清单的方法。
:::

::: check chk:hcon-main
1. 计算由4-圈及其一条对角线组成的图的$m_2$。
2. 在@cor:hcon-iterate中，若$\mathcal{H}$少于$E$条边，则$S$和$f(S)$各异。
3. 设 $H = C_4$。哪个幂次的 $n$ 限制了 @thm:hcon-containers 中的指纹？将其与一个不含 4-圈的、具有 $[n]$ 个顶点的图的最大边数进行比较。
:::
