---
title: 下降定理
---

费马下降法不断构造更小的解，直到再也无法构造为止（@prop:dio-descent）。莫德尔的证明则是反向进行：从一个点出发，构造出高度更小的点，直到高度低于某个界限。该论证仅使用群结构和高度，因此我们将其表述为抽象阿贝尔群$\Gamma$的情形。

::: theorem thm:mord-descent (下降定理)
设$\Gamma$是一个阿贝尔群，设$h : \Gamma \to \mathbb{R}$是满足$h(P) \geq 0$对所有$P \in \Gamma$的函数。假设如下。

（a）对每一个实数$B$，集合$\{P \in \Gamma : h(P) \leq B\}$是有限的。

（b）对每一个$Q \in \Gamma$，都存在一个实数$\kappa_Q$，使得$h(P + Q) \leq 2h(P) + \kappa_Q$对所有$P \in \Gamma$成立。

( c ) 存在一个实数 $\kappa$，对所有 $P \in \Gamma$都有 $h(2P) \geq 4h(P) - \kappa$。

（d）商群 $\Gamma/2\Gamma$是有限的。

然后 $\Gamma$是有限生成的。如果 $Q_1, \dots, Q_n$表示 $2\Gamma$的陪集，那么 $\Gamma$由 $Q_1, \dots, Q_n$和有限集合 $S = \{R \in \Gamma : h(R) \leq \kappa + \kappa'\}$生成，其中 $\kappa' = \max_i \kappa_{-Q_i}$。
:::

这就是**下降定理**。常数可以有任意符号。证明表明$S$非空，因此$\kappa + \kappa' \geq 0$实际上成立。

::: proof
固定 $P \in \Gamma$，并放置 $B = \kappa + \kappa'$。证明是一个算法，将 $P$用 $Q_i$ 和 $S$ 表示。

1. 放$P_0 = P$和$j = 0$。
2. 如果$h(P_j) \leq B$，停止。
3. 找出包含$P_j$的$2\Gamma$的陪集，记为$P_j \in Q_{i_j} + 2\Gamma$。选择$P_{j+1}$使得$P_j = Q_{i_j} + 2P_{j+1}$成立。
4. 将$j$加1，转到第2步。

每一步都使高度变小。由（c）再结合（b）与$Q = -Q_{i_j}$，
$$ 4h(P_{j+1}) \leq h(2P_{j+1}) + \kappa = h(P_j - Q_{i_j}) + \kappa \leq 2h(P_j) + \kappa' + \kappa . $$
所以 $h(P_{j+1}) \leq \tfrac12 h(P_j) + \tfrac14 B$。在第3步我们有 $h(P_j) > B$，因此 $\tfrac14 B < \tfrac14 h(P_j)$和
$$ h(P_{j+1}) < \tfrac34 h(P_j) . $$
所以，在算法运行期间，高度$h(P_j)$严格递减。点$P_j$彼此不同，并且位于集合$\{R : h(R) \leq h(P)\}$中，该集合由（a）可知是有限的。因此，算法在某个$m$处停止，满足$h(P_m) \leq B$，即$P_m \in S$。

现在回到链条的前面。将每一个方程$P_j = Q_{i_j} + 2P_{j+1}$代入前一个方程得到
$$ P = Q_{i_0} + 2Q_{i_1} + 4Q_{i_2} + \dots + 2^{m-1}Q_{i_{m-1}} + 2^mP_m . $$
所以$P$属于由$Q_i$和$S$生成的子群。由于$P$是任意的，它们生成$\Gamma$。集合$S$由（a）是有限的，所以$\Gamma$是有限生成的。
:::

一旦知道$2\Gamma$的陪集，该证明就是构造性的。找满足$2P_{j+1} = P_j - Q_{i_j}$的$P_{j+1}$，就是把一个点减半；在曲线上，这相当于解关于$x(P_{j+1})$的四次方程。

## 在导子为37的曲线上做下降

在$y^2 + y = x^3 - x$中，设$\Gamma = \mathbb{Z}P$是由$P = (0, 0)$生成的子群，采用朴素高度。它是无限循环群，正如@sec:mord-statement所证明的，且@sec:mord-height-lemmas的高度引理给出其（b）和（c）。$2\Gamma$的陪集为$2\Gamma$和$P + 2\Gamma$，代表元分别为$O$和$P$。从$20P$开始下降，其高度为$20.34$（@fig:mord-descent）。

- $20P = O + 2 \cdot 10P$，所以 $P_1 = 10P$，高为 $5.08$。
- $10P = O + 2 \cdot 5P$，所以 $P_2 = 5P$，高为 $1.39$。
- $5P = P + 2 \cdot 2P$，因此 $P_3 = 2P$，高度为 0.

高度大致每步减少四倍，正如（c）所预测的那样。证明一旦高度不超过$\kappa + \kappa'$时即停止。我们尚未计算该曲线的这些常数，因此图示将减半过程进行到高度为0为止。

::: figure fig:mord-descent {fig=t4-mord-descent width=0.9}
从$20P$向下到$y^2 + y = x^3 - x$，带有$P = (0, 0)$。每一步减去一个陪集代表元，即$O$或$P$，并进行二分。高度从$20.34$降至$5.08$，$1.39$，最终变为0。
:::

## 为何每一个假设都是必需的

丢弃（a）、（c）或（d）会使定理不成立。在下面的每一个例子中，群不是有限生成的，且恰好有一个假设不成立。

- 群$(\mathbb{Q}, +)$取$h = 0$，满足 (b) 和 (c)，且$\mathbb{Q}/2\mathbb{Q} = 0$。性质 (a) 不成立。
- 群$(\mathbb{Q}, +)$取@def:mord-height的高度$h$，满足 (a) 和 (d)，且 (b) 成立，因为$H(x + y) \leq 2H(x)H(y)$。性质 (c) 不成立，因为$h(2x) \leq h(x) + \log 2$。
- 有限整数序列$v = (v_1, v_2, \dots)$组成的群$\mathbb{Z}^{\infty}$，取$h(v) = \sum_{i \geq 1} i v_i^2$，满足 (a)、(b) 和 (c)。这里$h(2v) = 4h(v)$，但$\Gamma/2\Gamma$是无限的。

对于$E(\mathbb{Q})$，性质（a）至（c）来自朴素高度。性质（a）是@prop:mord-finite-height，性质（b）和（c）是下一节的高度引理。性质（d）需要@sec:mord-weak和@sec:mord-general的算术。

::: check chk:mord-descent
1. 沿$\Gamma = \mathbb{Z}$进行下降，使用$h(n) = n^2$及代表元0和1，从13开始。
2. 在相同设定下，证明（b）成立时使用 $\kappa_Q = 2Q^2$，（c）成立时使用 $\kappa = 0$。
3. 在证明中，为什么需要$h(P_j) > B$来保证$h(P_{j+1}) < \tfrac34 h(P_j)$？
:::
