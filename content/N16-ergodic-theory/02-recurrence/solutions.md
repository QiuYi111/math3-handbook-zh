---
title: 答案与解法
---

## 自我检测

::: answer chk:prc-opening
1. 模 $2$ 时，矩阵为 $A = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$，且 $A^2 = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$，$A^3 = I$。周期是 $3$。
2. 当每个像素都落在一个原先颜色相同的位置时，图片就恢复原状。像素不必回到自己的位置。单色图片一步后就恢复。
:::

::: answer chk:prc-poincare
1. 第$N\mu(B) \le 1$步。当$\mu(X) = \infty$时，测度相等的两两不相交集合给不出任何界。
2. 每个点在每个时刻$n \ge 1$都回到自身，并且$B = \emptyset$。
3. 没有。点$T^n x$在$[0, \frac12)$中，当且仅当$x$的第$n + 1$位二进制数字是$0$。如果$x \in [0, \frac12)$的轨道从不返回，那么$x$的数字就会是$0, 1, 1, 1, \dots$。于是$x = \frac12$，它不在该集合中。
:::

::: answer chk:prc-return
1. $T^4$是恒等映射，且对$n = 1, 2, 3$，$A$与$T^{-n}A$不相交。因此$r_A = 4$在$A$上成立，积分是$4 \cdot \frac18 = \frac12$。曾经进入$A$的点是四个区间$[\frac j4, \frac j4 + \frac18)$中的点，其测度为$\frac12$。
2. 对$00$，有$e_0 = 1 + \frac12 e_1 + \frac12 e_0$和$e_1 = 1 + \frac12 e_0$，所以$e_0 = 6$。对$01$，要等平均$2$次抛掷才出现第一个$0$，然后要等$2$次才出现第一个$1$，共$4$次。两者的平均返回时间都是$4$。
3. 由 Kac 定理，$\int_A \big( \frac{1}{\mu(A)} - r_A \big) \, d\mu = 1 - 1 = 0$。被积函数非负，因此在$A$上几乎处处为$0$。
:::

::: answer chk:prc-towers
1. $B = [0, \frac14) \cup [\frac12, \frac34)$，而$T^{-1}B$是圆周的其余部分。该定理不适用，因为角度为$\frac14$的旋转不是遍历的。
2. 若$k = 0$，集合$B$将包含$A = E_0$。集合$A$中的点$x$可以在少于$n$步后再次进入$B$，例如当$Tx \in A$时。于是$B$和$T^{-1}B$不相交。
:::

::: answer chk:prc-return-bounds
1. 不是。由$2j + 1$位数字组成的$9 \cdot 10^{2j}$个数构成一个不含该集合元素的区块，而$j$可以任意大。
2. 对二倍映射，对每个$n \ge 1$都有$\mu(A \cap T^{-n}A) = \frac14$，因为这个集合由两个二进制数字确定。所以$R_A$包含所有$n \ge 1$。在第二种情形中，对偶数$n$有$T^{-n}A = A$，而对奇数$n$，$T^{-n}A$与$A$不相交。所以$R_A$由偶数组成。
:::

::: answer chk:prc-vdw
1. $T^{jn}x$与$x$的距离等于$jn\alpha$到最近整数的距离。它不依赖$x$。因此所有点对同一个$n$都满足：对$1 \le j \le k$，$jn\alpha$比$\varepsilon$更接近整数。只要$n\alpha$比$\frac\varepsilon k$更接近整数就够了。
2. $W(r, 2) = r + 1$，因为相同颜色的两个数构成一个等差数列，而$r$个数可以有不同的颜色。$W(1, k) = k$。
:::

::: answer chk:prc-infinite
1. 除去一个零测集，$D = \{ y \ne 0 \}$，并且$C$是零测集。对$y \ne 0$，映射把点在所在行移动$y$。集合$\{ 0 \le x < y \}$和$\{ y < x \le 0 \}$是游荡集，它们在所有$T^n$下的像填满$\{ y \ne 0 \}$。
2. 是的，对于$0 \le i < j$，我们有$T^{-i}W \cap T^{-j}W = T^{-i}(W \cap T^{-(j-i)}W) = \emptyset$。
:::

::: answer chk:prc-computing
1. 在$01$之后，状态是$01$。在$t = 1$时，一半的质量在$10$，另一半在$11$。在$t = 2$时，状态$10$把$\frac14$送到$00$，把$\frac14$送到$01$；状态$11$把$\frac14$送到$10$，把$\frac14$送到$11$。所以$P(r = 2) = \frac14$，这部分质量被拿走。在$t = 3$时，状态$00$和$10$各把$\frac18$送到$01$，所以$P(r = 3) = \frac14$。
2. $1, \dots, m$的着色是良好的，因此其中每个等差数列都有两种颜色。一个新的数列必须包含$m + 1$，且这是它的末项。
:::

## 解答

::: solution exr:prc-permutation
设$\ell$为$x \in A$的循环长度，则$T^{j\ell}x = x$对所有$j \ge 1$成立。因此$x$会无穷多次回到$A$。不需要零测集。

对于$A = \{x\}$，我们有$r_A(x) = \ell$。@eq:prc-kac中的积分是$\ell \cdot \frac1n$。曾经进入$A$的点就是循环中的$\ell$个点，其测度为$\frac{\ell}{n}$。对于循环上不在$A$中的点，$r_A$是到达$x$所需的步数；在循环外，$r_A = \infty$。
:::

::: solution exr:prc-doubling
设$x \in A$的二进制数字为$0, d_2, d_3, \dots$。则$T^n x \in A$当且仅当$d_{n+1} = 0$。所以$r_A(x) = n$当且仅当$d_2 = \dots = d_n = 1$且$d_{n+1} = 0$。这些是对独立数字的$n$个条件，因此$\mu_A(r_A = n) = 2^{-n}$。期望值是$\sum_{n \ge 1} n 2^{-n} = 2 = 1/m(A)$，正如Kac定理所说。
:::

::: solution exr:prc-integers
集合$T^{-n}B$仍然两两不交，并且与$B$测度相同。步骤$N \mu(B) \le \mu(X)$对于$\mu(X) = \infty$没有给出任何结果。集合$A = \{0\}$是一个反例：$0$永远不会返回。

$x$的轨道是$x, x + 1, x + 2, \dots$。因此，$x$无穷多次回到$A$，当且仅当$A$在$x$上方有无穷多个元素。对每个$x \in A$，这成立当且仅当$A$是空集或没有上界。
:::

::: solution exr:prc-cat-square
由@thm:prc-kac，平均数是$1/m(S) = 16$。

对于$(x, y) \in S$，我们有$2x + y < \frac34$和$x + y < \frac12$，因此不需要对$1$取模。所以$T(x, y) \in S$当且仅当$2x + y < \frac14$，这时$x + y < \frac14$也成立。这些点构成一个直角三角形，两条直角边为$\frac18$和$\frac14$。它的面积是$\frac{1}{64}$，即$m(S) = \frac{1}{16}$的四分之一。所以平均数$16$来自许多较早的返回和一些较晚的返回。
:::

::: solution exr:prc-soon-sharp
设$X = \mathbb{Z}/N$，给每个点赋予测度$\frac1N$，并设$Tx = x + 1$和$A = \{0\}$。则$T^{-n}A = \{-n\}$，并且当$1 \le n < N$时，它与$A$不交。所以@prop:prc-soon中的第一个$n$可以大到$1/\mu(A)$。
:::

::: solution exr:prc-induced-ergodic
设$E \subseteq A$有正测度，并设$T_A^{-1}E = E$在去掉一个零测集后成立。我们证明$\mu_A(E) = 1$。设$F = \bigcup_{n \ge 0} E_n(E)$为这样的点的集合：它们首次进入$A$时落在$E$中。由@lem:prc-entry的第一部分得
$$ T^{-1}F = \bigcup_{n \ge 1} E_n(E) \cup T_A^{-1}E , \qquad F = \bigcup_{n \ge 1} E_n(E) \cup E . $$
所以$T^{-1}F = F$在去掉一个零测集后成立。这个系统是遍历的，因此由@thm:mps-ergodic-forms，$\mu(F)$等于$0$或$1$。因为$E \subseteq F$，它等于$1$。集合$E_n(E)$（$n \ge 1$）与$A$不交，所以$F \cap A = E$。因此$\mu(E) = \mu(F \cap A) = \mu(A)$。
:::

::: solution exr:prc-differences
选取$N$，满足$N \mu(A) > 1$。集合$T^{-n_1}A, \dots, T^{-n_N}A$的测度都是$\mu(A)$。如果它们两两的交集都是零测集，那么它们的并集的测度将是$N\mu(A) > 1$。所以存在$i < j$，使得$T^{-n_i}A \cap T^{-n_j}A = T^{-n_i}(A \cap T^{-(n_j - n_i)}A)$的测度为正。这也是$A \cap T^{-(n_j - n_i)}A$的测度。
:::

::: solution exr:prc-vdw-finite
假设对于某些$r$和$k$，每个$N$都有一个$c_N$种颜色的$1, \dots, N$染色，其中不包含某一颜色中的$k$项等差数列。无穷多个$c_N$对$1$赋予相同的颜色。在这些中，无穷多个对$2$赋予相同的颜色，依此类推。设$c(m)$为第$m$步得到的颜色。这是所有正整数的一个染色。对于每个$m$，存在某个$c_N$满足$N \ge m$，它与$c$在$1, \dots, m$上一致。

由@thm:prc-vdw，染色$c$中有一个同色的$k$项等差数列。设$m$为它的末项。一个与$c$在$1, \dots, m$上一致的染色$c_N$有同一个等差数列，这就产生矛盾。
:::

::: solution exr:prc-colorings
设$c_i$为$i$的颜色。必要时交换颜色，可得$c_5 = \mathrm{R}$。

*情形$c_4 = \mathrm{R}$。* 等差数列$3, 4, 5$和$4, 5, 6$迫使$c_3 = c_6 = \mathrm{B}$。剩下的条件是：$c_2, c_8$不能都是R（由$2, 5, 8$），$c_1, c_7$不能都是R（由$1, 4, 7$），$c_7, c_8$不能都是B（由$6, 7, 8$），$c_1, c_2$也不能都是B（由$1, 2, 3$）。若$c_8 = \mathrm{R}$，则$c_2 = \mathrm{B}$、$c_1 = \mathrm{R}$和$c_7 = \mathrm{B}$。若$c_8 = \mathrm{B}$，则$c_7 = \mathrm{R}$、$c_1 = \mathrm{B}$和$c_2 = \mathrm{R}$。由此得到RBBRRBBR和BRBRRBRB。

*情形$c_4 = \mathrm{B}$。* 若$c_3 = \mathrm{R}$，则由$1, 3, 5$和$3, 5, 7$推出$c_1 = c_7 = \mathrm{B}$，并且$1, 4, 7$都是B。所以$c_3 = \mathrm{B}$。于是$c_2 = \mathrm{R}$（由$2, 3, 4$），$c_8 = \mathrm{B}$（由$2, 5, 8$），$c_6 = \mathrm{R}$（由$4, 6, 8$），$c_7 = \mathrm{B}$（由$5, 6, 7$），$c_1 = \mathrm{R}$（由$1, 4, 7$）。由此得到RRBBRRBB。

检查$1, \dots, 8$中的$12$个等差数列可知，三种染色都是好的。交换颜色后，共有六种。
:::

::: solution exr:prc-waiting
对于$n \ge 1$和$x \in X$，$r_A(x) = n$当且仅当$Tx$的轨道首次进入$A$的时刻为$n - 1$。所以$\{ x \in X : r_A(x) = n \} = T^{-1}E_{n-1}$。由@eq:prc-kac-tail，它的测度是$\mu(E_{n-1}) = \mu(A \cap \{ r_A \ge n \})$。由于系统是遍历的，$r_A < \infty$几乎处处成立（@thm:mps-ergodic-forms）。因此
$$ \int_X r_A \, d\mu = \sum_{n \ge 1} n \, \mu( A \cap \{ r_A \ge n \} ) = \int_A \sum_{n = 1}^{r_A} n \, d\mu = \frac12 \int_A r_A (r_A + 1) \, d\mu . $$
各项非负，因此可以把求和与积分交换（@prop:mct-series）。两边都可能等于$\infty$。

对于单词$000$，右边是$12$。现在从$x$的第一次投掷之后开始数。这时单词在$r_A + 2$次投掷后完成，这对应@ex:prc-coin中的$14$次投掷。
:::

::: solution exr:prc-aperiodic
*集合$F_i$。* 由于空间是标准的，我们可以取$X$为紧度量空间的Borel子集（@def:mps-standard）。设$U_1, U_2, \dots$是它的开集的一个可数基。选取$N > \frac{n}{\varepsilon}$，并令
$$ F_i = U_i \setminus \bigcup_{1 \le j < N} T^{-j}U_i . $$
对于$x \in F_i$和$1 \le j < N$，点$T^j x$不在$U_i$中，所以$F_i \cap T^{-j}F_i = \emptyset$。若$x$不是周期的，则点$Tx, \dots, T^{N-1}x$与$x$都不同。所以某个$U_i$包含$x$，而不包含它们中的任何一个，且$x \in F_i$。因此，$F_i$几乎覆盖了$X$。

一个几乎每个轨道都会进入的小集合。设$i(x)$为最小的$i$，使得$T^m x \in F_i$对无穷多个$m$成立。几乎每一个$x$都属于某个$F_i$，并无限次返回该集合（@thm:prc-poincare），因此$i(x)$几乎处处存在。此外$i(Tx) = i(x)$。设
$$ A = \bigcup_{i \ge 1} \{ x \in F_i : i(x) = i \} . $$
设$0 \le a < b < N$，并假设$x \in T^{-a}A \cap T^{-b}A$。当$i = i(x) = i(T^a x) = i(T^b x)$时，$T^a x$和$T^b x$都在$F_i$中。但$F_i \cap T^{-(b-a)}F_i = \emptyset$。所以$A, T^{-1}A, \dots, T^{-(N-1)}A$两两不交，并且$\mu(A) \le \frac1N < \frac\varepsilon n$。若$i(x) = i$，则$x$的轨道无穷多次访问$F_i$，每次访问都是对$A$的访问。所以几乎每个$x$都进入$A$。

*塔。* @thm:prc-rokhlin的证明只用到关于$A$的两个事实：即$\mu(A) < \frac{\varepsilon}{n}$，以及几乎每个点都进入$A$。所以证明不用修改就能给出塔。
:::

::: solution exr:prc-conservative
*第1部分。* 设$T$是保守的，且$A \in \mathcal{B}$。如@thm:prc-poincare的证明所示，集合$B = A \setminus \bigcup_{n \ge 1} T^{-n}A$是游荡的。所以$\mu(B) = 0$。$A$中只返回有限多次的点都在$\bigcup_{n \ge 0} T^{-n}B$中，这是一个零测集。反过来，设$W$是游荡的。$W$中的点都不回到$W$。由假设，几乎每个$W$中的点都会返回，所以$\mu(W) = 0$。

*第2部分。* 设$T$是可逆的。对$E \in \mathcal{B}$，设$O(E) = \bigcup_{n \in \mathbb{Z}} T^n E$。这个集合满足$T O(E) = O(E)$。令$D$为游荡集$W_1, W_2, \dots$的并集，并令
$$ P_i = W_i \setminus \bigcup_{j < i} O(W_j) , \qquad W = \bigcup_{i \ge 1} P_i . $$

集合$T^n W$两两不交。为此，只需不存在$x \in W$和$T^n x \in W$满足$n \ge 1$。设$x \in P_i$和$T^n x \in P_j$。若$i = j$，则$x$和$T^n x$都在游荡集$W_i$中，这是不可能的。若$i < j$，则$T^n x \in O(W_i)$；若$i > j$，则$x \in O(W_j)$。$P_j$和$P_i$的定义排除了这种情况。

$T^n W$的并集是$O(W)$。它包含$D$：若$W_j \subseteq O(W)$对所有$j < i$成立，则对这些$j$有$O(W_j) \subseteq O(W)$，并且$W_i \subseteq P_i \cup \bigcup_{j < i} O(W_j) \subseteq O(W)$。反向包含：由定理的第1部分，$W \subseteq D$和$T^{-1}D = D$在去掉一个零测集后成立。映射$T$和$T^{-1}$把零测集映成零测集，所以对每个$n \in \mathbb{Z}$，$T^n D = D$在去掉一个零测集后成立。因此$O(W) \subseteq D$在去掉一个零测集后成立。
:::

::: solution exr:prc-divergence
设$W$是游荡的，且$0 \le n \le N$。映射$T^{N-n}$保持$\mu$，所以
$$ \int_W f(T^n x) \, d\mu = \int_X (1_W \cdot f \circ T^n) \circ T^{N-n} \, d\mu = \int_{T^{-(N-n)}W} f(T^N x) \, d\mu . $$
集合$T^{-(N-n)}W$与$0 \le n \le N$互不相交。我们将方程相加得到
$$ \int_W \sum_{n=0}^{N} f(T^n x) \, d\mu \le \int_X f(T^N x) \, d\mu = \int_X f \, d\mu < \infty . $$
对于$N \to \infty$，左边的和几乎处处趋于$\infty$。由单调收敛性（@thm:mct-monotone），若$\mu(W) > 0$，左边会趋于$\infty$。因此$\mu(W) = 0$。该映射不必可逆。
:::

::: solution exr:prc-cat-period
我们对模 $N$进行矩阵运算。矩阵 $A$的迹为 $3$，行列式为 $1$，因此 $A^2 = 3A - I$。由归纳法可知，$A$的每一幂次均属于集合 $R = \{ aI + bA : a, b \in \mathbb{Z}/N \}$。该集合至多有 $N^2$个元素，其中包含零矩阵。$A$的某一个幂次是可逆的且满足 $N \ge 2$，因此它不为零。

设$p$为周期。幂$A, A^2, \dots, A^p$互不相同，因为$A^i = A^j$与$i < j$相乘得$A^{j-i} = I$，所以$j - i \ge p$。因此$p \le N^2 - 1$。
:::

::: solution exr:prc-boshernitzan
设 $H = \mathcal{H}^\beta(X) < \infty$。对每个 $\delta > 0$，该空间可被直径至多为 $\delta$的可数个集合覆盖，因此是可分的。故 $x \mapsto d(T^n x, x)$是一个博雷尔函数。设 $Z$为满足 $x$且具有 $n^{1/\beta} d(T^n x, x) \to \infty$的点的集合，并假设 $\mu(Z) > 0$。选取 $K > 0$，使其满足 $K^{-\beta}(H + 1) < \frac13 \mu(Z)$。

*$Z$的很大一部分。* 对$x \in Z$，存在一个$p$，使得对所有$n \ge p$都有$n^{1/\beta} d(T^n x, x) \ge K$。对给定的$p$，满足条件的$x \in Z$所成集合随$p \to \infty$增大到$Z$。因此存在一个$p$，使集合$A$满足$\mu(A) \ge \frac12 \mu(Z)$。$Z$中没有周期点，因为周期点对无穷多个$n$都有$d(T^n x, x) = 0$。因此对每个$x \in A$，满足$1 \le n < p$的距离$d(T^n x, x)$有正的最小值。因此存在$\delta > 0$，使集合$A'$（即满足$1 \le n < p$且$d(T^n x, x) \ge \delta$的$x \in A$）满足$\mu(A') \ge \frac13 \mu(Z)$。

*一个覆盖。* 根据$\mathcal{H}^\beta$的定义，存在由集合$U_1, U_2, \dots$构成的$X$的一个覆盖，这些集合的直径为$\rho_i < \delta$和$\sum_i \rho_i^\beta \le H + 1$。我们可以取闭集，因为一个集合与其闭包的直径相同。令$B_i = A' \cap U_i$。

*Kac的定理.* 假设 $\mu(B_i) > 0$。由 @thm:prc-kac 可知，返回时间 $r$ 到 $B_i$ 在 $B_i$ 上的积分至多为 $1$。因此存在一个点 $x \in B_i$ 满足 $r = r(x) \le 1/\mu(B_i)$。$x$ 和 $T^r x$ 都在 $U_i$ 中，所以 $d(T^r x, x) \le \rho_i < \delta$。由 $A'$ 的选取可知，这排除了 $r < p$。因此 $r \ge p$，且
$$ K \le r^{1/\beta} d(T^r x, x) \le \mu(B_i)^{-1/\beta} \rho_i . $$
因此 $\mu(B_i) \le K^{-\beta} \rho_i^\beta$。若 $\mu(B_i) = 0$ 成立，则同样成立。我们对 $i$ 求和，得到 $\mu(A') \le K^{-\beta}(H + 1) < \frac13 \mu(Z)$，矛盾。所以 $\mu(Z) = 0$。
:::

::: solution exr:prc-gallai
*第一部分。* 我们沿用@lem:prc-minimal-return的证明，用一个群代替$T$的幂。设$G$为所有$T_j$的幂的乘积组成的群，其指数属于$\mathbb{Z}$。该群可数，且其元素两两交换。

*$G$的一个极小集。* 设$U_1, U_2, \dots$是$X$的可数个开集构成的基，并令$Y_0 = X$。若该集合非空，令$Y_i = Y_{i-1} \setminus \bigcup_{g \in G} gU_i$；否则令$Y_i = Y_{i-1}$。集合$Y_i$是闭集、非空且递减，并且对所有$g \in G$有$gY_i = Y_i$。因此$M = \bigcap_i Y_i$也具有这些性质。对$x \in M$，轨道$Gx$在$M$中稠密：假设它与$U_i$不相交。则$x$在$Y_{i-1} \setminus \bigcup_g gU_i$中，所以$M \subseteq Y_i$也不与$U_i$相交。

设$U \subseteq M$在$M$中是开集且非空。每个轨道都与$U$相交，因此集合$g^{-1}U$覆盖了$M$。由紧致性可知存在$g_1, \dots, g_q \in G$使得$M = g_1^{-1}U \cup \dots \cup g_q^{-1}U$成立。

*命题.* 对于$l \ge 0$，对于$R_1, \dots, R_l \in G$以及每个非空开集$U \subseteq M$，存在一个$n \ge 1$，使得$U \cap R_1^{-n}U \cap \dots \cap R_l^{-n}U$非空。

我们对$l$进行归纳，对于$l = 0$无需证明。设$l \ge 1$，且设$S_j = R_j R_l^{-1}$对于$1 \le j < l$。我们构造非空开集$V_s$，数$n_s \ge 1$和$a_s \in \{ g_1, \dots, g_q \}$，满足$V_s \subseteq a_s^{-1}U$对于$s \ge 0$，且$R_j^{n_s}V_s \subseteq V_{s-1}$对于$s \ge 1$和$1 \le j \le l$。设$V_0 = g_1^{-1}U$和$a_0 = g_1$。若给定$V_{s-1}$，则对$S_1, \dots, S_{l-1}$的结论给出一个$n_s \ge 1$，使得
$$ W = V_{s-1} \cap S_1^{-n_s}V_{s-1} \cap \dots \cap S_{l-1}^{-n_s}V_{s-1} $$
不是空集。开集$R_l^{-n_s}W$与某个$a_s^{-1}U$相交。令$V_s$为其交集。对于$y \in V_s$，点$w = R_l^{n_s}y$在$W \subseteq V_{s-1}$中，且$R_j^{n_s}y = S_j^{n_s}w$在$V_{s-1}$中，对$j < l$成立。

$a_0, \dots, a_q$中有两个相等，设$a_s = a_t = a$等于$s < t$。令$n = n_{s+1} + \dots + n_t$和$y \in V_t$。则对所有$1 \le j \le l$有$R_j^n y \in V_s \subseteq a^{-1}U$，且$y \in a^{-1}U$。所以$z = ay$在$U$中，$R_j^n z = a R_j^n y$对所有$j$都在$U$中。这就证明了该命题。

现在设$U$是$M$中的一个半径为$\frac\varepsilon2$的球。命题$T_1, \dots, T_l$给出一个$x \in U$和一个$n \ge 1$，对所有$j$满足$T_j^n x \in U$。因此$d(T_j^n x, x) < \varepsilon$。

*第二部分。* 设$F = \{ f_1, \dots, f_l \}$。着色是空间$\Sigma$中的一个点$c$，该空间由所有从$\mathbb{Z}^d$到一个含$r$个符号的集合的函数组成。对$s \ne s'$∈$\Sigma$，令$d(s, s') = 2^{-m}$，其中$m$是在满足$s(v) \ne s'(v)$的点$v$上$\max_i |v_i|$的最小值。在该度量下，收敛意味着每个位置上的符号从某一时刻起保持不变。通过对角线论证，$\Sigma$是紧的。此外，$d(s, s') < 1$当且仅当$s(0) = s'(0)$。

对于$f \in \mathbb{Z}^d$设$(T_f s)(v) = s(v + f)$。这些映射是$\Sigma$上的同胚，并且互相交换。令$X$为$\{ T_a c : a \in \mathbb{Z}^d \}$的闭包。它具有紧致性，且每个$T_f$将其映射到自身。关于$T_{f_1}, \dots, T_{f_l}$在$X$和$\varepsilon = 1$上的第1部分给出$x \in X$和$n \ge 1$。
$$ x(nf_j) = (T_{f_j}^n x)(0) = x(0) , \qquad 1 \le j \le l . $$
某个$T_a c$在有限多个位置$nf_1, \dots, nf_l$上与$x$一致。因此对所有$j$都有$c(a + nf_j) = x(nf_j) = x(0)$，且$a + nF$只有一种颜色。
:::

::: solution exr:prc-vdw-compute
该包的函数`Longest`扩展了如@alg:prc-vdw所示的着色。它仅在顺序$0, 1, 2, \dots$中赋予新颜色，从而消除了仅颜色名称不同的着色情况。对新颜色的测试是程序的这一部分：

```go file=examples/N16/recurrence/recurrence.go region=ends
n := len(c)
for d := 1; (k-1)*d < n; d++ {
    j := 1
    for j < k && c[n-1-j*d] == c[n-1] {
        j++
    }
    if j == k {
        return true
    }
}
return false
```

最长的着色方式有$8$、$26$和$34$个位置，因此是$W(2, 3) = 9$、$W(3, 3) = 27$和$W(2, 4) = 35$。对于$r = 2$和$k = 3$，分别是 RRBBRRBB、RBRBBRBR 和 RBBRRBBR，如@exr:prc-colorings所示。对于$r = k = 3$，有$8$，例如 RRBBRRBGBGGRGRRBRBBGRGGBGB。对于$r = 2$和$k = 4$，有$14$，例如 RRBRRRBBBRBRRBRRRBBBRBRRBRRRBBBRBB。

对于不同的长度，颜色的名称很重要，因此函数`Mixed`会为每个数字尝试两种颜色，并用$3$测试R，用$k$测试B。最小的$N$是$18$对应$k = 4$，$22$对应$k = 5$，以及$32$对应$k = 6$。
:::

::: solution exr:prc-lean
有限集合的排列构成一个有限群。所以$\sigma$具有有限阶$n \ge 1$，且$\sigma^n$是单位元。数$n$对所有$x$都成立。

```lean
import Mathlib.GroupTheory.OrderOfElement
import Mathlib.Data.Fintype.Perm

theorem exists_return {α : Type*} [Finite α] (σ : Equiv.Perm α) (x : α) :
    ∃ n : ℕ, 1 ≤ n ∧ (σ ^ n) x = x :=
  ⟨orderOf σ, orderOf_pos σ, by rw [pow_orderOf_eq_one, Equiv.Perm.one_apply]⟩
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
