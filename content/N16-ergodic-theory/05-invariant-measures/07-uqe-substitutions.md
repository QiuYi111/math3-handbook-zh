---
title: 替换
---

从$0$开始，不断将每个$0$替换为$01$，将每个$1$替换为$10$（@fig:uqe-substitution）。得到$0, 01, 0110, 01101001, \dots$。每个词都以前一个词开头，因此它们有极限，即无限序列$t_0t_1t_2\ldots$，称为 **Thue-Morse 序列**。符号$t_n$是$n$的二进制表示中 1 的个数的奇偶性，因为$t_{2n} = t_n$和$t_{2n+1} = 1 - t_n$。词$00$或$010$的频率是多少？

::: figure fig:uqe-substitution {fig=n16-uqe-substitution width=0.95}
Thue-Morse 代换的五个步骤，以条形表示，白色代表$0$，彩色代表$1$。每一行的每个单元格在下一行中替换为两个宽度减半的单元格。
:::

::: definition def:uqe-substitution (代入法)
设$\mathcal{A}$为有限符号集，其元素称为字母。**词上的代换**是一个映射$\zeta$，它把每个字母映为$\mathcal{A}$上的非空词。它对词的作用为$\zeta(w_0 \dots w_{l-1}) = \zeta(w_0) \dots \zeta(w_{l-1})$。其矩阵$Q$的元素$Q_{ab}$是$a$在$\zeta(b)$中出现的次数。若$Q$是原始矩阵，则此代换是本原的：即$Q$的某个幂只含正元素。
:::

设$\lvert w \rvert$为$w$的长度，设$\lvert w \rvert_u$为$u$在$w$中出现的次数。由$\lvert \zeta(w) \rvert_a$构成的向量是矩阵$Q$乘以由$\lvert w \rvert_b$构成的向量。因此$Q^n$是映射$\zeta^n$的矩阵。若$Q^{n_0} > 0$，则对每个$n \ge n_0$都有$Q^n > 0$，因为$Q$没有零列$0$：于是每个字母在每个词$\zeta^n(b)$中都出现。我们至少取两个字母。那么对每个$b$，$\zeta^{n_0}(b)$至少含两个字母，因此词$\zeta^n(b)$的长度无界增长。

::: definition def:uqe-substitution-system (代换的系统)
设$\zeta$是至少含两个字母的本原代换。其语言$L$是对某个字母$a$和某个$n \ge 0$，在$\zeta^n(a)$中出现的所有词组成的集合。$\zeta$的**代换系统**是由所有有限子词都属于$L$的双边序列$x \in \mathcal{A}^{\mathbb{Z}}$构成的集合$X_\zeta$，并带有移位$\sigma$。
:::

集合$X_\zeta$在$\sigma(X_\zeta) = X_\zeta$下封闭。由紧致性，它非空：把$L$中越来越长的词的中点放在位置$0$。

::: theorem thm:uqe-substitution (本原代换)
设$\zeta$是至少含两个字母的本原代换。

1. $X_\zeta$上的移位$\sigma$是极小的：$X_\zeta$是$\sigma$的极小集。
2. 它是唯一遍历的。不变测度$\mu$满足：对每个$u \in L$，$\mu([u]) > 0$。
3. 字母$a$对应的数$\mu([a])$构成$Q$的正特征向量，其和为$1$。
:::

::: proof
*每个词都会很快返回。* 设$u \in L$出现在$\zeta^n(a)$中。令$k = n + n_0$。对每个$N \ge k$和每个字母$c$，词$\zeta^{N}(c) = \zeta^n(\zeta^{N - n}(c))$包含$\zeta^n(a)$，因此$u$在其中出现。设$\Lambda$为词$\zeta^k(c)$的最大长度。我们断言：对每个满足$\lvert z \rvert \ge 2\Lambda$的$z \in L$，$u$都在其中出现。同理，对所有足够大的$i$，$z$在$\zeta^i(b)$中出现。这是一行块$\zeta^k(c)$，每块长度不超过$\Lambda$。因此$z$包含一个完整的块，从而$u$成立。

*极小性。* 设$Y \subseteq X_\zeta$非空，且在$\sigma(Y) \subseteq Y$下封闭。设$y \in Y$和$x \in X_\zeta$。对每个$j$，词$x_{-j} \dots x_j$属于$L$，因而出现在$y_0 y_1 y_2 \dots$中。于是存在某个$\sigma^i y$，满足$i \ge 0$，使它在从$-j$到$j$上与$x$一致。所以$x \in Y$，从而$Y = X_\zeta$。

*字母。* 设$r$为$Q$的 Perron 根。由@thm:man-perron-frobenius分别对$Q$及其转置应用，存在向量$v > 0$满足$Qv = rv$，以及向量$\ell > 0$，使对每个$y$满足$\ell \cdot Qy = r \ell \cdot y$。将$v$缩放至和为$1$，将$\ell$缩放至$\ell \cdot v = 1$。映射$Q$把子空间$\ell \cdot y = 0$映到自身。它在该子空间上的所有特征值的模都小于$r$，因为$Q$是本原的，而$r$是单重特征值。因此在该子空间上$r^{-n}Q^n y \to 0$，且对每个$y$都有$r^{-n} Q^n y \to (\ell \cdot y) \, v$。对于字母$b$对应的向量$y$，$Q^n y$的坐标是数$\lvert \zeta^n(b) \rvert_a$，并且$\ell \cdot y > 0$。因此对每个字母$b$，$a$在$\zeta^n(b)$中的占比趋于$v_a$。

*词。* 设$l \ge 2$，设$\mathcal{A}_l$为$L$中长度为$l$的词组成的集合。它们作为我们的新字母。对$w \in \mathcal{A}_l$，设$\zeta_l(w)$为从位置$0, 1, \dots, \lvert \zeta(w_0) \rvert - 1$开始的、$\zeta(w)$中长度为$l$的词构成的行。它们可放入$\zeta(w)$，因为$\zeta(w_1), \dots, \zeta(w_{l-1})$合起来至少有$l - 1$个字母。由归纳法，$(\zeta_l)^n(w)$是从$\zeta^n(w)$上开始的、在第一个块$\zeta^n(w_0)$内的长度为$l$的词构成的行。由第一步，存在$N$，使得无论$w$是什么，$\zeta^N(w_0)$都包含每个$u \in \mathcal{A}_l$。因此$\zeta_l$是本原的，字母的步骤对它适用。它给出数$p_u > 0$，使得对每个$w$，$u$在行$(\zeta_l)^n(w)$中的占比趋于$p_u$。该行中至多有$l - 1$个词不在$\zeta^n(w_0)$内。由第一步，对大的$i$，$\zeta^i(b)$是一行，含至少两个长于$l$的块，且每块都包含$b$。因此$b$是某个$w \in \mathcal{A}_l$的首字母，且对每个$b$，占比$\lvert \zeta^n(b) \rvert_u / \lvert \zeta^n(b) \rvert$趋于$p_u$。对$l = 1$，这就是字母的步骤，其中$p_a = v_a$。

*任意位置。* 设$u \in \mathcal{A}_l$和$\varepsilon > 0$。取$n$足够大，使对每个块$z' = \zeta^n(b)$都有$\lvert \lvert z' \rvert_u - p_u \lvert z' \rvert \rvert \le \varepsilon \lvert z' \rvert$和$l \le \varepsilon \lvert z' \rvert$。设$\Lambda'$为最长块的长度。如前，词$z \in L$由若干完整的块组成，两端各有一部分块。$u$在$z$中的出现次数为：完整块内部的次数，加上每个完整块至多$l$次，再加上从两端部分开始的至多$2\Lambda'$次。所以
$$ \big\lvert \lvert z \rvert_u - p_u \lvert z \rvert \big\rvert \le 3 \varepsilon \lvert z \rvert \qquad \text{if } \lvert z \rvert \ge \frac{4\Lambda'}{\varepsilon} . $$ {#eq:uqe-any-place}

*唯一遍历性。* 设$x \in X_\zeta$。对$z = x_0 x_1 \dots x_{N + l - 2}$，满足$\sigma^n x \in [u]$的$n < N$的个数是$\lvert z \rvert_u$。因此@eq:uqe-any-place说明$A_N 1_{[u]} \to p_u$在$X_\zeta$上一致成立。对满足$i \in \mathbb{Z}$的$1_{[u]} \circ \sigma^i$，其平均值最多相差$\frac{2 \lvert i \rvert}{N}$。这些函数的线性组合在$C(X_\zeta)$中稠密，如@thm:uqe-periodic-dense的证明中那样。因此对每个$f \in C(X_\zeta)$，其平均值一致收敛到常数。由@thm:erg-unique-uniform中的逆命题，$\sigma$是唯一遍历的。我们对$A_N 1_{[u]} \to p_u$积分，得到$\mu([u]) = p_u$。这就证明了 2 和 3。
:::

对长度为$l$的词，我们以同样的方式使用$\zeta_l$的矩阵$Q_l$。

::: example ex:uqe-thue-morse (Thue-Morse 序列中的词)
设 $\zeta(0) = 01$ 和 $\zeta(1) = 10$。$Q$ 的所有项都是 $1$，因此 $\zeta$ 是原始的，且两个字母的频率均为 $\frac12$。对于 $l = 2$，$00, 01, 10, 11$ 的行是 $(01, 10)$、$(01, 11)$、$(10, 00)$ 和 $(10, 01)$。Perron 根为 $2$。方程 $Q_2 p = 2p$ 表示 $2p_{00} = p_{10}$、$2p_{11} = p_{01}$、$2p_{01} = p_{00} + p_{01} + p_{11}$ 和 $2p_{10} = p_{00} + p_{10} + p_{11}$。满足总和为 $1$ 的解是 $p_{00} = p_{11} = \frac16$ 和 $p_{01} = p_{10} = \frac13$。单词 $000$ 和 $111$ 不出现，因为一个块 $01$ 或 $10$ 的两个字母不同。所以 $001$ 的频率是 $p_{00} = \frac16$，$100$、$110$ 和 $011$ 也具有相同的频率。那么 $010$ 具有 $p_{01} - p_{011} = \frac16$，$101$ 也具有它。这些都是长度为 $3$ 的单词。
:::

::: example ex:uqe-fibonacci (斐波那契词)
设$\zeta(a) = ab$和$\zeta(b) = a$。词$\zeta^n(a)$为$a, ab, aba, abaab, \dots$，它们的长度是斐波那契数。矩阵$Q$的各行是$(1, 1)$和$(1, 0)$，且$Q^2$为正。Perron 根是$r = \frac{1 + \sqrt5}{2}$，特征向量为$(r, 1)$。所以$a$的频率是$\frac{r}{r + 1} = \frac1r = 0.6180\ldots$。@fig:uqe-perron展示了字母计数向量如何转向这个方向。
:::

::: figure fig:uqe-perron {fig=n16-uqe-perron width=0.95}
斐波那契代换中，$a$和$b$分别出现在$\zeta^n(a)$和$\zeta^n(b)$中的计数值。左图：$n \le 6$的向量和佩龙（Perron）向量的直线。右图：$a$在$n \le 12$中的占比从两侧趋于$\frac1r$，无论起始字母是哪个。
:::

::: check chk:uqe-substitutions
1. 代换$0 \to 01$、$1 \to 1$是原始的吗？哪些双向序列的所有有限词，都在某个$\zeta^n(a)$中出现的词的范围内？
2. 在斐波那契代换系统中，每个$b$的邻居都是$a$和$a$。由此求出$\mu([ab])$、$\mu([ba])$和$\mu([aa])$。
3. 在小金-莫尔斯系统中，$\mu([0110])$是多少？利用$\mu([011]) = \frac16$。
:::
