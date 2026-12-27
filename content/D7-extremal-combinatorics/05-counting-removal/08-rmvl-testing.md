---
title: 只有几个问题的检验
---

一个网络有十亿个顶点，我们想知道它是否包含三角形。要确定这一点，必须检查其中很大一部分。但假设较弱的回答就够了：这个网络是不含三角形的，还是*远离*不含三角形？那么固定数量的随机顶点就够了，且这个数量与网络的大小无关。

::: definition def:rmvl-far (远非一个性质)
图的一个性质是包含某个图及其所有与其同构的图的图集 $\mathcal{P}$。设 $\varepsilon > 0$。在 $n$ 个顶点上的图 $G$ 是 $\varepsilon$-远偏离 $\mathcal{P}$，如果在相同顶点上的 $\mathcal{P}$ 中没有一个图与 $G$ 的编辑距离不超过 $\varepsilon n^2$。
:::

**性质检验**要求一种随机算法，它查看$G$的少数顶点，把$\mathcal{P}$中的图与距$\mathcal{P}$$\varepsilon$远的图分开。对于介于两者之间的图，任何答案都可以。检验查看$q$个随机顶点以及它们的所有顶点对，其中$q$依赖于$\varepsilon$，但不依赖于$n$。它必须以至少$\frac{2}{3}$的概率给出正确答案。如果它以概率1接受$\mathcal{P}$中的每个图，它就是*单侧错误*的；否则就是*双侧错误*的。

::: algorithm alg:rmvl-tester (不含三角形的图的检验)
输入：图$G$，有$n \ge 1$个顶点，和一个整数$q \ge 3$。

1. 独立、均匀地选取$G$的顶点$v_1, \dots, v_q$
2. 对所有$i < j < k$：若$v_i v_j$、$v_j v_k$和$v_i v_k$都是边，返回“拒绝”
3. 接受
:::

::: theorem thm:rmvl-tester (检验是有效的)
对于每一个$\varepsilon > 0$，都存在一个数$q$，使得@alg:rmvl-tester对所有图$G$具有以下两个性质。

1. 如果$G$不含三角形，检验会接受。
2. 如果$G$距不含三角形$\varepsilon$远，检验以至少$\frac{2}{3}$的概率拒绝。
:::

::: proof
第一部分显然成立，因为检验只在看到三角形时才拒绝。

设$\delta$为对$\varepsilon$的@thm:rmvl-triangle-removal的个数，设$s = \lceil \frac{1}{5 \delta} \rceil$，$q = 3s$。设$G$有$n$个顶点，且距不含三角形$\varepsilon$远。那么删去至多$\varepsilon n^2$条边都不能使$G$不含三角形，所以$G$有超过$\delta n^3$个三角形。三个独立的随机顶点构成三角形的概率大于$\frac{6 \delta n^3}{n^3} = 6 \delta$，因为每个三角形有6种排列顺序。把这$q$个顶点分成$s$组，每组三个。各组相互独立。所以没有任何一组构成三角形的概率至多为$(1 - 6 \delta)^s \le e^{-6 \delta s} \le e^{-6/5} < \frac{1}{3}$。
:::

难的不是检验本身，而是这样一个事实：需要删去很多条边的图，有很多三角形。

::: example ex:rmvl-test (完全三部图)
设$G$是以$A$、$B$、$C$为三个顶点类、大小分别为$a \le b \le c$的完全三分图。删除$A$与$B$之间的$ab$条边后，它变成无三角形图。删除更少的边不够。对每一类的顶点从0开始编号，并对$i < a$和$j < b$取编号为$i$、$j$和$(i + j) \bmod c$的三角形。这$ab$个三角形没有公共边。

设$a = 0.1 n$和$b = c = 0.45 n$。则$ab = 0.045 n^2$，因此对每个$\varepsilon < 0.045$，$G$与无三角形图的距离至少为$\varepsilon$。三个随机顶点构成三角形的概率为$6 \cdot 0.1 \cdot 0.45^2 = 0.1215$。分成9组三元组时，证明中的界给出$1 - 0.8785^9 \ge 0.68$，因此这里$q = 27$就够了。检验会查看样本中的所有三元组；只要样本与三个类都相交，它就会发现一个三角形。这一概率为
$$ 1 - 0.9^q - 2 \cdot 0.55^q + 0.1^q + 2 \cdot 0.45^q . $$
当$q = 11$时，它已经大于$\frac{2}{3}$。@fig:rmvl-tester比较了两者。
:::

::: figure fig:rmvl-tester {fig=d7-rmvl-tester width=0.72}
检验拒绝图@ex:rmvl-test的概率，随采样顶点数$q$的变化。实心点：检验查看样本中的所有三元组。空心点：只查看$\frac{q}{3}$组三元组，如同证明中那样。虚线位于$\frac{2}{3}$。
:::

## 双侧检验

有些性质可以被检验，但不能做到单侧错误。边数是第一个例子。一个样本能以很小的误差显示它。

::: proposition prop:rmvl-sample (样本的密度)
设$G$是一个有$n \ge 1$个顶点和$m$条边的图。从$q \ge 2$中独立、均匀地选取$v_1, \dots, v_q$，令$X$为$\binom{q}{2}$个数对$i < j$中满足$v_i v_j$是边的那些数对所占的部分。那么对每个$\eta > 0$
$$ \mathbb{P}\left( \left\lvert X - \frac{2m}{n^2} \right\rvert \ge \eta \right) \le 2 e^{-q \eta^2 / 2} . $$
:::

::: proof
对于$i < j$，数对$(v_i, v_j)$是$n^2$个数对之一，其中有$2m$个是边。因此$\mathbb{E} X = \frac{2m}{n^2}$。改变一个$v_i$时，只有$q - 1$个与$i$有关的数对可能变化，所以$X$最多变化$\frac{q-1}{\binom{q}{2}} = \frac{2}{q}$。这些界平方和为$q \cdot \frac{4}{q^2} = \frac{4}{q}$。有界差分不等式（@thm:expo-bounded-differences）给出$\mathbb{P}(X - \mathbb{E}X \ge \eta) \le e^{-2 \eta^2 q / 4}$，另一侧也有相同的界。
:::

对于$\eta = \frac{1}{10}$和$q = 359$，右边小于$\frac{1}{3}$。因此，359个顶点足以使任意规模图的密度在概率$\frac{2}{3}$下精确到$0.1$，@exr:rmvl-edge-test据此构建了一个检验。

## 陈述的结果

还有四个定理沿着同一方向走得更远。我们不加证明地陈述它们，本书中也没有任何证明用到它们。

1. *诱导删除*。对每个有$h$个顶点的图$H$和每个$\varepsilon > 0$，都存在一个$\delta > 0$，具有如下性质：一个有$n$个顶点的图，若至多包含$\delta n^h$个$H$的诱导副本，则至多改动$\varepsilon n^2$对顶点，就能使它不再含有诱导副本。Alon、Fischer、Krivelevich 和 Szegedy 于2000年证明了这一点[@alonfischer2000]。这里还可以添加边，而且一对不规则的部分不能不小心地清空。
2. *遗传性质*。一个性质是遗传的，如果一个图包含其所有诱导子图。例子包括二部图、完美图以及不含诱导 $H$ 的图。N. Alon 和 A. Shapira 证明了每个遗传性质都可以用单侧错误进行检测 [@alonshapira2008]。检测方法是随机选取一个 $q$ 个顶点，如果诱导子图具有该性质，则接受。
3. *更好的界*。对图$H$，图删除引理中的$\frac{1}{\delta}$可以取为2的塔，高度不超过$C \log \frac{1}{\varepsilon}$（当$\varepsilon \le \frac{1}{2}$时），其中$C$依赖于$H$。这是 J. Fox 的定理[@fox2011]。用正则性引理证明只能得到高度为$\frac{1}{\varepsilon}$的幂的界。
4. *超图*。设$\mathcal{H}$是一个$k$-一致超图，有$h$个顶点且至少有一条边，设$\varepsilon > 0$。存在一个$\delta > 0$，具有如下性质：一个有$n$个顶点、至多包含$\delta n^h$个$\mathcal{H}$副本的$k$-一致超图，删除至多$\varepsilon n^k$条边后就不含$\mathcal{H}$。W. T. Gowers[@gowers2007]以及 B. Nagle、V. Rödl 和 M. Schacht[@naglerodlschacht2006]利用超图的正则性引理证明了这一点。它像@thm:rmvl-triangle-removal给出 Roth 定理那样，给出 Szemerédi 定理。

::: pitfall pit:rmvl-far-close (“不远”不等于“不含”)
只含一个三角形的图不是无三角形图，但如果$n$很大，检验几乎总是接受它。这并不是检验的错误。该图与无三角形图的距离不到$\varepsilon$，所以检验在那里没有义务。
:::

::: check chk:rmvl-testing
1. 一个有$n$个顶点的图有$n$个边不相交的三角形，且没有其他三角形。对哪些$\varepsilon$，它与无三角形图的距离至少为$\varepsilon$？当$n$很大时，检验会说什么？
2. 性质“图至少有一条边”是遗传的吗？性质“图没有边”是遗传的吗？
3. 在@prop:rmvl-sample中，$q$必须多大，才能以概率$\frac{2}{3}$保证误差不超过$\frac{1}{100}$？
:::
