---
title: 能量
---

我们希望把所有顶点分成若干部分，使几乎所有的部分对都是正则的。一个数——能量——将用来衡量进展。

## 正则划分

设$\mathcal{P} = \{V_1, \dots, V_k\}$是顶点集$V$的一个划分。我们考虑全部$k^2$个有序对$(V_i, V_j)$，允许$i = j$。在矩阵中，它们就是$k^2$个块。$(V_i, V_j)$的块占矩阵的份额$\lvert V_i \rvert \, \lvert V_j \rvert / n^2$。我们把这个数称为这对的*权*。所有对的权之和为1。

::: definition def:szrl-regular-partition (正则划分)
设$\varepsilon > 0$。有$n$个顶点的图的顶点集的一个划分$\mathcal{P} = \{V_1, \dots, V_k\}$称为参数为$\varepsilon$的**正则划分**，或*$\varepsilon$-正则*的，如果
$$ \sum_{(i, j) \in I} \lvert V_i \rvert \, \lvert V_j \rvert \le \varepsilon n^2 , $$
其中$I$是满足$(V_i, V_j)$不为$\varepsilon$-正则的有序对$(i, j)$的集合。
:::

所以坏块至多占矩阵的份额$\varepsilon$。$(V_i, V_i)$也要算进去。分成单个顶点的划分对每个$\varepsilon > 0$都是$\varepsilon$-正则的，因为它的每个块只有一个格子。

如果$\mathcal{Q}$的每一部分都是$\mathcal{P}$的某一部分的子集，则称划分$\mathcal{Q}$*细化*划分$\mathcal{P}$。几个划分的*公共细化*由从每个划分中各取一部分所得的所有非空交集组成。

## 能量

::: definition def:szrl-energy (划分的能量)
有$n \ge 1$个顶点的图的顶点集的一个划分$\mathcal{P} = \{V_1, \dots, V_k\}$的**能量**是
$$ q(\mathcal{P}) = \sum_{i=1}^k \sum_{j=1}^k \frac{\lvert V_i \rvert \, \lvert V_j \rvert}{n^2} \, d(V_i, V_j)^2 . $$
:::

能量是矩阵中所有灰度值的平方的平均值。所以
$$ 0 \le q(\mathcal{P}) \le 1 . $$ {#eq:szrl-energy-range}

为什么用平方？由@eq:szrl-density-mean，对每个划分，密度本身的加权平均值都是$d(V, V)$。它不能显示进展。当块把稠密区域和稀疏区域分开时，平方的平均值就大。

::: example ex:szrl-checkerboard (从1/4到1/2)
设$(A, B)$为@fig:szrl-regular-pair中的第二对，其中$A = A_1 \cup A_2$和$B = B_1 \cup B_2$各分成两半。对$(A_1, B_1)$和$(A_2, B_2)$的密度为1，另外两对的密度为0。我们只看这个块，并把它面积取为1。分割前的能量为$\left( \frac{1}{2} \right)^2 = \frac{1}{4}$。分割后有四个面积为$\frac{1}{4}$的块，能量为$\frac{1}{4} \left( 1^2 + 0^2 + 0^2 + 1^2 \right) = \frac{1}{2}$。能量翻倍了，平均密度仍为$\frac{1}{2}$。这是平均$\frac{1}{2}$可能达到的最大值，因为对每个密度$d$都有$d^2 \le d$。
:::

@fig:szrl-energy把能量表示为面积。权为$w$、密度为$d$的块对应一个矩形，边长为$w$和$d^2$。

::: figure fig:szrl-energy {fig=d7-szrl-energy width=1}
能量是一个面积。条形的宽度是一块物体的重量，其高度是$d^2$。（a）密度为$\frac{1}{2}$的一块物体：面积是$0.25$。（b）把它分成四个相等的部分，密度分别为$0.8$、$0.6$、$0.4$和$0.2$：面积是$0.30$。（c）把它分成四个相等的部分，密度分别为$1$、$1$、$0$和$0$：面积是$0.50$。虚线的高度是$0.25$。平均密度总是$\frac{1}{2}$。
:::

## 细化一对

下一个引理给出了一个块内能量变化的精确公式。

::: lemma lem:szrl-energy-pair (细化过程中的能量)
设$A$和$B$为非空顶点集，且满足$d = d(A, B)$。将$A$分成非空部分$A_1, \dots, A_r$，将$B$分成非空部分$B_1, \dots, B_s$。则
$$ \sum_{i, j} \lvert A_i \rvert \, \lvert B_j \rvert \, d(A_i, B_j)^2 = \lvert A \rvert \, \lvert B \rvert \, d^2 + \sum_{i, j} \lvert A_i \rvert \, \lvert B_j \rvert \, \big( d(A_i, B_j) - d \big)^2 . $$ {#eq:szrl-energy-pair}
特别地，如果一个划分$\mathcal{Q}$细化$\mathcal{P}$，则$q(\mathcal{Q}) \ge q(\mathcal{P})$。
:::

::: proof
设$w_{ij} = \lvert A_i \rvert \, \lvert B_j \rvert$和$d_{ij} = d(A_i, B_j)$。所有$w_{ij}$的总和是$\lvert A \rvert \, \lvert B \rvert$，且$\sum w_{ij} d_{ij} = e(A, B) = \lvert A \rvert \, \lvert B \rvert \, d$。所以
$$ \sum_{i,j} w_{ij} (d_{ij} - d)^2 = \sum_{i,j} w_{ij} d_{ij}^2 - 2d \cdot \lvert A \rvert \, \lvert B \rvert \, d + d^2 \lvert A \rvert \, \lvert B \rvert = \sum_{i,j} w_{ij} d_{ij}^2 - \lvert A \rvert \, \lvert B \rvert \, d^2 . $$
对于最后一个结论，将它应用于$\mathcal{P}$的每一对部分，并以$\mathcal{Q}$中位于这些部分内部的部分作细分。在@eq:szrl-energy-pair的最后一个和式中，每一项都不为负。对所有配对求和，再除以$n^2$。
:::

在这个例子中，最后一个和式是$4 \cdot \frac{1}{4} \cdot \left( \frac{1}{2} \right)^2 = \frac{1}{4}$，它表示能量的增长。如果一对部分不是正则的，它的见证会指出在哪里切割，如@fig:szrl-boost所示。

::: figure fig:szrl-boost {fig=d7-szrl-boost width=0.95}
一个不规则对及其见证。（a）一对$(A, B)$，两边各有32个顶点，密度为$d = 0.408$，以随机顺序排列。（b）$X$的行和$Y$的列排在最前，各12个。图框标出了这一对。（c）四个块的密度。若块的面积为1，则其能量在切割前为0.167，切割后为0.195。
:::

假设$(A, B)$不是$\varepsilon$-正则的，其见证为$(X, Y)$。我们将$A$分成$X$和$A \setminus X$，将$B$分成$Y$和$B \setminus Y$，并舍去空集。在@eq:szrl-energy-pair的最后一个和式中，$(X, Y)$所对应的项是
$$ \lvert X \rvert \, \lvert Y \rvert \, \big( d(X, Y) - d \big)^2 > \varepsilon \lvert A \rvert \cdot \varepsilon \lvert B \rvert \cdot \varepsilon^2 = \varepsilon^4 \lvert A \rvert \, \lvert B \rvert . $$ {#eq:szrl-gain}
所以，一个权重为$w$的不规则对，能使能量增长超过$\varepsilon^4 w$。下一个引理同时对所有不规则对进行切割。

::: lemma lem:szrl-energy-boost (能量提升)
设$0 < \varepsilon \le 1$，设$\mathcal{P} = \{V_1, \dots, V_k\}$是顶点集$V$的一个划分，设$I$是满足$(V_i, V_j)$不是$\varepsilon$-正则的有序对$(i, j)$组成的集合。则存在$\mathcal{P}$的一个细化$\mathcal{Q}$，至多有$k \, 2^{k+1}$个部分，并且
$$ q(\mathcal{Q}) \ge q(\mathcal{P}) + \varepsilon^4 \sum_{(i, j) \in I} \frac{\lvert V_i \rvert \, \lvert V_j \rvert}{n^2} . $$ {#eq:szrl-boost}
特别地，如果$\mathcal{P}$不是$\varepsilon$-正则的，则$q(\mathcal{Q}) > q(\mathcal{P}) + \varepsilon^5$。
:::

::: proof
计划：我们为每个不规则对选取一个见证，并用所有接触某一部分的见证来切割这一部分。一个切割不会破坏另一个切割带来的增益，因为能量在细化时不会下降。

对$I$中每个满足$i \le j$的对，选取见证$X_{ij} \subseteq V_i$，$Y_{ij} \subseteq V_j$。对$(j, i)$也在$I$中，且$(Y_{ij}, X_{ij})$是它的见证，因为$d(X, Y) = d(Y, X)$。每个部分$V_i$对每个$j \ne i$至多包含一个所选集合，对$j = i$至多包含两个所选集合。所以这样的集合至多有$k + 1$个。将$V_i$划分为若干类：若两个顶点对这组集合中的每一个要么都在其中、要么都不在其中，则它们属于同一类。类至多有$2^{k+1}$个，且每个所选集合都是若干类的并。令$\mathcal{Q}$由所有部分中的非空类组成。它至多有$k \, 2^{k+1}$个部分。

固定一对$(i, j) \in I$，其见证为$(X, Y)$。$\mathcal{Q}$中属于$V_i$的部分细分了由$X$和$V_i \setminus X$构成的划分，属于$V_j$的部分细分了由$Y$和$V_j \setminus Y$构成的划分。我们从$(V_i, V_j)$出发，先到这些至多四个块，再到$\mathcal{Q}$的块。由@lem:szrl-energy-pair和@eq:szrl-gain，$\lvert A \rvert \, \lvert B \rvert \, d(A, B)^2$在$(V_i, V_j)$内部各块上的和，第一步至少增长$\varepsilon^4 \lvert V_i \rvert \, \lvert V_j \rvert$，第二步不下降。对于不在$I$中的一对，它不下降。对所有配对求和，再除以$n^2$。这就是@eq:szrl-boost。若$\mathcal{P}$不是$\varepsilon$-正则的，则$I$上的和大于$\varepsilon$。
:::

一步之中，$k$个部分可以变成$k \, 2^{k+1}$个部分。这就是@sec:szrl-bounds中出现巨大数字的原因。

::: check chk:szrl-energy
1. 一个图的顶点集被分成$V_1$和$V_2$，两者大小相等，并且$d(V_1, V_1) = d(V_2, V_2) = 0.2$和$d(V_1, V_2) = 0.6$。求它的能量，以及只有一个部分的划分的能量。
2. 为什么@lem:szrl-energy-boost的证明中说“至多四个块”，而不是“四个”？
3. 哪些$V$的划分对应的能量等于$d(V, V)^2$？
:::
