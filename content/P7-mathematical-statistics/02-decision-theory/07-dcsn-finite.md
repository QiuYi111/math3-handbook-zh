---
title: 一个有限参数集
---

设$\Theta = \{\theta_1, \ldots, \theta_k\}$。则先验是向量$\pi = (\pi_1, \ldots, \pi_k)$，其中各数$\pi_i \ge 0$，且和为$1$；而一个规则有$k$个风险。

## 风险集合

规则$\delta$的风险向量是$(R(\theta_1, \delta), \ldots, R(\theta_k, \delta))$。**风险集**$S$是所有规则（随机化或非随机化）的风险向量的集合，这些规则的$k$个风险都是有限的。我们假设至少存在一个这样的规则，称之为$\delta_0$。

集合$S \subseteq [0, \infty)^k$是凸集。设$\delta$和$\delta'$的风险向量分别为$s$和$s'$，且$0 \le t \le 1$。核$t \, \delta(x, \cdot) + (1 - t) \, \delta'(x, \cdot)$是这样的规则：以概率$t$选择$\delta$，以概率$1 - t$选择$\delta'$。其风险向量为$t s + (1 - t) s'$。

规则的风险向量为$s$时，其贝叶斯风险为$\langle \pi, s \rangle = \sum_i \pi_i s_i$。若某个$\theta_i$处风险为无穷大，该规则在$S$中没有对应点。但这并不重要。

::: lemma lem:dcsn-risk-set (由风险集合求贝叶斯风险) {lean="none: a statement about the risk set, which Mathlib does not have"}
对$\Theta$上的每个先验$\pi$，都有$r(\pi) = \inf_{s \in S} \, \langle \pi, s \rangle$。
:::

::: proof
左边是更多规则的下确界，因此不超过右边。设$\delta$是满足$r(\pi, \delta) < \infty$的规则。对$N \ge 1$，令$T_N$为所有满足$\max_i L(\theta_i, a) \le N$的$a \in A$组成的集合。令$\delta_N$从$\delta(x, \cdot)$中抽取$a$，若$a \in T_N$则用它，否则从$\delta_0(x, \cdot)$中重新抽取一个动作。于是
$$ R(\theta_i, \delta_N) = \int \int_{T_N} L(\theta_i, a) \, \delta(x, da) \, P_{\theta_i}(dx) + \int \delta(x, A \setminus T_N) \int L(\theta_i, a) \, \delta_0(x, da) \, P_{\theta_i}(dx) . $$
这至多为$N + R(\theta_i, \delta_0) < \infty$，因此$\delta_N$的风险向量在$S$中。令$N \to \infty$。所有损失都有限，所以集合$A \setminus T_N$递减到空集。第一项至多为$R(\theta_i, \delta)$，第二项由控制收敛定理趋于$0$。对满足$\pi_i > 0$的$i$求和：$r(\pi, \delta_N)$的上极限至多为$r(\pi, \delta)$。
:::

## 极小极大定理

设$V = \inf_\delta \max_i R(\theta_i, \delta)$为最小的最大风险。由@eq:dcsn-prior-bound可知，每一个先验都有$r(\pi) \le V$。

::: theorem thm:dcsn-minimax-finite (有限参数集的极小极大定理) {lean="none: Mathlib has only the inequality ProbabilityTheory.iSup_bayesRisk_le_minimaxRisk"}
设$\Theta$有限，且存在风险有限的规则。

1. 存在先验$\pi^*$，满足$r(\pi^*) = V$。因此$V = \max_\pi r(\pi)$，且$\pi^*$是最不利先验。
2. 若$S$是闭集，则存在极小极大规则。每个极小极大规则都是$\pi^*$的贝叶斯规则。
:::

::: proof
*第一部分.* 设$Q = \{y \in \mathbb{R}^k : y_i < V \text{ for all } i\}$。这个集合是开集，是凸集，且非空。它与$S$不相交，因为没有任何规则的最大风险低于$V$。由@thm:hahn-separation-open，存在向量$w \ne 0$和数$c$，使得
$$ \langle w, y \rangle < c \le \langle w, s \rangle \qquad \text{for all } y \in Q , \ s \in S . $$ {#eq:dcsn-separate}
$y \in Q$的一个坐标趋于$-\infty$时，其他坐标保持不变。因此没有$w_i$为负。除以$\sum_i w_i > 0$。则$w$是先验$\pi^*$。令$y \to (V, \ldots, V)$代入@eq:dcsn-separate。得到对所有$s \in S$成立的$V \le c \le \langle \pi^*, s \rangle$，并由@lem:dcsn-risk-set得$r(\pi^*) \ge V$。

*第二部分.* 选择$S$中的$s^{(1)}, s^{(2)}, \ldots$，满足$\max_i s^{(m)}_i \to V$。这些点位于$[0, \infty)^k$的有界部分内。由@thm:bolzano-weierstrass-rn，存在收敛的子列，其极限$s$在$S$中，且满足$\max_i s_i = V$。风险向量为$s$的规则是极小极大规则。若$\delta$是任意极小极大规则，则$r(\pi^*, \delta) \le \max_i R(\theta_i, \delta) = V = r(\pi^*)$，因此$\delta$是$\pi^*$的贝叶斯规则。
:::

若$\mathcal{X}$和$A$有限，则随机化规则是有限的概率表。这些表构成紧凸集，风险向量是表的线性函数。因此$S$是紧集，并且是有限多个非随机化规则的风险向量的凸包。一般情况下$S$不必是闭集，此时可能不存在极小极大规则（@exr:dcsn-not-closed）。

::: example ex:dcsn-coin (两枚硬币，抛掷三次)
一枚硬币出现正面的概率是$\frac13$或$\frac23$。我们抛它三次，数出正面的次数$X$，并说出其中一枚。答错要损失$1$。对$m = 0, 1, 2, 3, 4$，规则“若$X \ge m$则说$\frac23$”的风险向量分别为$(1, 0)$、$(\frac{19}{27}, \frac{1}{27})$、$(\frac{7}{27}, \frac{7}{27})$、$(\frac{1}{27}, \frac{19}{27})$和$(0, 1)$。这些是$S$在@fig:dcsn-risk-set（a）中左下边界上的顶点。满足$m = 2$的规则两种风险相等，它是先验$(\frac12, \frac12)$的贝叶斯规则。由@thm:dcsn-minimax，它是极小极大规则，其值为$V = \frac{7}{27}$。

现在设两个机会为$\frac12$和$\frac34$。采用$m = 2$的规则具有风险$(\frac12, \frac{10}{64})$，采用$m = 3$的规则具有风险$(\frac18, \frac{37}{64})$。连接两点的线段与对角线（@fig:dcsn-risk-set(b)）相交。最小最大规则在机会为$\frac{22}{51}$时使用$m = 3$，否则使用$m = 2$。两种风险均为$\frac{23}{68} = 0.338$。通过该线段的直线垂直于$\pi^* = (\frac{9}{17}, \frac{8}{17})$，即最不利先验。
:::

::: figure fig:dcsn-risk-set {fig=p7-dcsn-risk-set width=1.0 panels=2}
两枚硬币、三次抛掷时的风险集合$S$（阴影部分）。值下方的正方形与$S$相接，一条线把两个集合分开。（a）概率$\frac13$和$\frac23$：它们在角点$(\frac{7}{27}, \frac{7}{27})$相接。（b）概率$\frac12$和$\frac34$：它们在边内部的点$(\frac{23}{68}, \frac{23}{68})$相接，因此极小极大规则是随机化的。
:::

## 每个可采纳的规则都是贝叶斯规则

规则集合$\mathcal{C}$称为**完备类**，如果对$\mathcal{C}$外的每个规则，在$\mathcal{C}$中都有更好的规则。若完备类中没有更小的完备部分，就称它是*极小的*。每个完备类都包含所有可采纳的规则，因为没有任何规则比可采纳规则更好。

::: theorem thm:dcsn-complete-class (有限参数集的完整类定理) {lean="none: Mathlib has no admissible rules and no risk set"}
设$\Theta$有限。

1. 每个风险有限的可采纳规则，都是某个先验的贝叶斯规则。
2. 假设所有规则的风险都有限，且$S$是闭集。则可采纳规则构成完备类，且是极小的。因此贝叶斯规则也构成完备类。
:::

::: proof
*第一部分.* 设可采纳规则$\delta$的风险向量为$s \in S$，并设$Q = \{y : y_i < s_i \text{ for all } i\}$。$Q \cap S$中的点会属于更好的规则。所以两集合不相交。如上一证明，存在先验$\pi$，对所有$s' \in S$有$\langle \pi, s \rangle \le \langle \pi, s' \rangle$。由@lem:dcsn-risk-set，$\delta$是$\pi$的贝叶斯规则。

*第二部分.* 设不可采纳规则$\delta$的风险向量为$s$。集合$K = \{s' \in S : s'_i \le s_i \text{ for all } i\}$是闭的、有界的且非空。因此坐标之和在$K$上取最小值，在某点$s^*$处取得（@thm:bolzano-weierstrass-rn）。设$\delta^*$的风险向量为$s^*$。比$\delta^*$更好的规则，其风险向量会在$K$中且坐标之和更小，这不可能。所以$\delta^*$可采纳。于是$s^* \ne s$，因为$\delta$不可采纳，而$\delta^*$比$\delta$更好。这证明了可采纳规则构成完备类。每个完备类都包含它们，所以它是极小的。最后一句由第一部分得出。
:::

第1部分的逆命题对含零的先验不成立。

::: example ex:dcsn-zero-prior (一个不可采纳的贝叶斯规则)
在三个点上设$P_1 = (\frac12, \frac12, 0)$和$P_2 = (0, \frac12, \frac12)$，损失为$0$或$1$。对先验$(1, 0)$，总说$1$的规则是贝叶斯规则，其风险向量为$(0, 1)$。只在第三点说$2$的规则，风险向量为$(0, \frac12)$，因此更好。若所有$\pi_i$都为正，则贝叶斯风险有限的贝叶斯规则是可采纳的，因为更好的规则贝叶斯风险更小。
:::

对于无限$\Theta$，需要像正态数据均值那样使用贝叶斯规则的极限。

::: check chk:dcsn-finite
1. 在@ex:dcsn-coin(a)中，找出一个先验，使得具有$m = 2$和$m = 3$的规则都是贝叶斯规则。
2. $S$中右上边界上的顶点对应哪些规则（@fig:dcsn-risk-set(a)）？$(1, 1)$是$S$中的点吗？
3. 两个分布$P_1 \ne P_2$的支撑不交。损失为$0$或$1$时，$S$、$V$和最不利先验是什么？
:::
