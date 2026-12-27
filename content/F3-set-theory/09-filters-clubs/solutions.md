---
title: 答案与解法
---

## 自我检测

::: answer chk:club-filters
1. (a) 是滤子：它是$\langle \{0, 1\} \rangle$。(b) 不是滤子：偶数集和奇数集都是无限的，而它们的交集是空集。(c) 是滤子：它是$\langle E \rangle$，其中$E$是偶数集。(d) 是滤子，即那些使$E \setminus A$有限的集合$A$。性质 4 成立，因为$E \setminus (A \cap B) = (E \setminus A) \cup (E \setminus B)$。它是非主滤子：如果集合$A$满足$\langle A \rangle$等于它，那么这个集合就会属于每个$\omega \setminus \{e\}$（其中$e \in E$），于是$E \setminus A = E$会是无限的。
2. 两个集合的交集是$\{b\}$，所以该滤子是$\langle \{b\} \rangle = \{\{b\}, \{a, b\}, \{b, c\}, \{a, b, c\}\}$。
3. 补集可数的集合$A \subseteq \omega_1$。
:::

::: answer chk:club-ultrafilters
1. 共有三个：$\langle \{a\} \rangle = \{\{a\}, \{a, b\}, \{a, c\}, \{a, b, c\}\}$，以及用同样方法得到的$\langle \{b\} \rangle$和$\langle \{c\} \rangle$。
2. (a) 和 (b) 必须在$U$中：它们都是余有限的，而$U$不包含任何有限集。(c) 和 (d) 则不一定。素数与其余的数都是无限集，所以有的非主超滤子包含素数，有的则包含其余的数。
3. 偶数与奇数的并集是$\omega$，它属于弗雷歇滤子。这两个集合都不是余有限的。
:::

::: answer chk:club-ultrafilter-uses
1. 第一个极限是$0$，即通常意义的极限。第二个是$1$：对$\varepsilon > 0$，满足$|x_n - 1| < \varepsilon$的$n$所成的集合包含所有足够大的偶数，因此包含$U$中的一个集合。对第三个序列，当$4 \mid n$时偶数$n$给出$1$，当$n \equiv 2 \pmod 4$时给出$-1$。所以极限是$1$还是$-1$，取决于$U$是否包含$4$的倍数，而已知条件不能决定这一点。
2. 偶数构成一个颜色为$0$的同色集。一个颜色为$1$的同色集至多有两个元素：三个数中，必有两个同奇偶，它们的和是偶数。
3. 对每个实数$r$，都有$[n \mapsto n] > [r]$，因为满足$n > r$的$n$构成的集合是余有限的。该类是无限大的。
:::

::: answer chk:club-clubs
1. (a) 是俱乐部：它是$0$与可数极限序数的并。(b) 不是俱乐部：它是由后继序数构成的集合，所以不闭合。(c) 是俱乐部：一条尾部。(d) 是俱乐部：这些是$\omega^2$的非零倍数，即正规映射$\alpha \mapsto \omega^2 \cdot (1 + \alpha)$的值域。
2. 它的上确界是可数个可数序数的可数并，因此由@prop:cho-countable-union可知它是可数的，并且小于$\omega_1$。
3. 正则性使$\beta_{n+1}$保持不变，它是$\lambda < \kappa$个序数的上确界，并且低于$\kappa$。条件$\operatorname{cf} \kappa > \omega$使$\alpha = \sup_n \beta_n$低于$\kappa$。
:::

::: answer chk:club-stationary
1. 点$\xi$在对角线交集中，当且仅当$\xi > \alpha + 1$对每个$\alpha < \xi$成立。这对$\xi = 0$成立，对极限序数也成立。它对$\xi = \beta + 1$不成立，此时$\alpha = \beta$。因此答案是$\{0\}$与极限序数的并。
2. 不对，它与可数极限序数的俱乐部不相交。
3. 可数集$A$有上界$\beta < \omega_1$。在$\beta$之上的尾部$C$是俱乐部，所以$S \cap C$是驻集，并且$S \cap C \subseteq S \setminus A$。
:::

::: answer chk:club-fodor
1. 是的，因为对每个$\alpha > 0$，都有$0 < \alpha$。$0$是以所有非零可数序数为自变量的值，这些序数构成俱乐部，所以是驻集。
2. $\omega \cdot 5 = \omega \cdot 4 + \omega$，所以$f(\omega \cdot 5) = 4$。接着，$\omega^2 + \omega = \omega \cdot \omega + \omega$，所以$f(\omega^2 + \omega) = \omega$。最后，$\omega^2 = \omega \cdot \omega$，且$\omega$是极限序数，所以它不是形如$\omega \cdot \beta + \omega$的序数，并且$f(\omega^2) = 0$。
3. 该证明利用$S$是驻集，找到满足$\alpha > 0$的$\alpha \in S \cap C$。又利用$f$是回归函数，得到$\gamma = f(\alpha) < \alpha$，从而把$\alpha$放入$C_\gamma$中。
:::

::: answer chk:club-ulam
1. 性质3. 极限序数与后继序数互不相交，且它们的补集都是不可数的，因此两者都有$\mu = 0$。它们的并集是$\omega_1$减去$\{0\}$，其中包含$\mu = 1$。
2. 并集是所有$\beta > 5$这样的集合。集合$A_{5, n}$可以是空的：如果对每个满足$\beta > 5$的$f_\beta$，都把$5$映到$0$，那么对每个$n \ge 1$都有$A_{5, n} = \emptyset$。
3. 在选择单射$f_\beta$时，对每个$\beta < \omega_1$各取一个。证明的其余部分使用最小元素。
:::

## 练习题

::: solution exr:club-which-filters
1. 一个滤子：主超滤子 $\langle \{3\} \rangle$。
2. 一个理想，是弗雷歇滤子的对偶。它不是一个滤子，因为它包含$\emptyset$。
3. 一个滤子：$10$的倍数集的主滤子。
4. 两者都不是。它不是滤子，因为$\{0, 1\} \cap \{2, 3\} = \emptyset$。它也不是理想，因为它包含$\omega$。
5. 两者都不是。集合$\omega \setminus \{0, 1, 2\}$和$\omega \setminus \{3, 4, 5\}$都是其中的元素，而它们的交集少了六个点。它包含$\omega$，所以不是理想。
:::

::: solution exr:club-three-point
1. 超滤子有$\langle \{a\} \rangle$、$\langle \{b\} \rangle$和$\langle \{c\} \rangle$。每个都包含含其元素的四个集合。前两个包含$\{a, b\}$。
2. $\{a, b\} \cap \{a, c\} = \{a\}$不是成员，因此性质4不成立。
3. $\langle A \rangle$包含$\{a, b\}$当且仅当$A \subseteq \{a, b\}$。所以共有三种：$\langle \{a\} \rangle$、$\langle \{b\} \rangle$和$\langle \{a, b\} \rangle$。
:::

::: solution exr:club-clubs-omega1
1. 一个俱乐部：它是无界的，而由至少$\omega^\omega$的序数构成的上确界至少是$\omega^\omega$。
2. 不是俱乐部。它的元素都是后继序数，而$\omega^2$是元素$\omega \cdot n + 1$的上确界，所以这个集合不闭合。
3. 不是俱乐部。这个集合包含每一个$\omega \cdot \beta + \omega$，因此无界。但$\omega^2$是元素$\omega \cdot (n + 1)$的上确界，而$\omega^2$是一个极限点的极限，所以这个集合不闭合。
4. 一个俱乐部，由@prop:club-fixed-points可知：这些是正规映射$\alpha \mapsto \omega^\alpha$的不动点。
5. 不是俱乐部。它闭合，但有上界$\omega^2 + 1$。
:::

::: solution exr:club-ultrafilter-char
1. 设$U$是一个超滤子。$A_i$的并是$S \in U$，所以由@prop:club-ultrafilter-char的第3部分及对$k$的归纳，存在某个$A_i \in U$。两个不相交的集合不可能都属于$U$，因为它们的交集为空。反之，把$S$分成$A$和$S \setminus A$，再应用该条件。
2. 设$A \cup B \in U$。把$S$分成$A$、$B \setminus A$和$S \setminus (A \cup B)$。恰好有一部分属于$U$，且它不会是最后一部分，因为最后一部分的补集属于$U$。因此$A \in U$，或者$B \setminus A \in U$，从而$B \in U$。
3. 集合族$U_A = \{B \cap A : B \in U\}$由$A$中属于$U$的子集构成，因为对$B \in U$有$B \cap A \in U$。所以它包含$A$而不包含$\emptyset$，并且在$A$内对超集、交集都封闭。若$C \subseteq A$，则或者$C \in U$，或者$S \setminus C \in U$，从而$A \setminus C = (S \setminus C) \cap A \in U_A$。
:::

::: solution exr:club-finite-principal
1. 如果$F = \langle A \rangle$，那么其成员的交集是$A$，且属于$F$。反之，设$K$为交集，其中$K \in F$。每个成员都包含$K$，而每个$K$的超集都属于$F$，所以$F = \langle K \rangle$。
2. 那些使$E \setminus A$有限的集合$A$，其中$E$是偶数集。它是非主滤子，理由见@chk:club-filters。它包含偶数集$E$，而偶数集不是余有限的，所以它不是 Fréchet 滤子。它不是超滤子：它既不包含$4$的倍数集，也不包含这个倍数集的补集，因为$E$减去这两个集合中的任何一个都是无限的。
3. 设$A$是余有限的。由@prop:club-finite-principal可知，有限集$S \setminus A$不属于$U$。因此$A \in U$。
:::

::: solution exr:club-two-clubs
1. 交集是闭集，因为两个集合都闭。为了求上界，设$\beta < \omega_1$。设$c_0$是$C$中大于$\beta$的最小元素，设$d_n$是$D$中大于$c_n$的最小元素，设$c_{n+1}$是$C$中大于$d_n$的最小元素。这些点的上确界$\alpha$是一个可数极限序数。$C \cap \alpha$和$D \cap \alpha$在$\alpha$中都共尾，因此$\alpha \in C \cap D$。
2. $C' \subseteq C$，因为$C$是闭集。设$\alpha$是极限序数，且$\sup (C' \cap \alpha) = \alpha$，并设$\gamma < \alpha$。存在$\delta \in C'$使$\gamma < \delta < \alpha$，且$C \cap \delta$在$\delta$中共尾，所以$C$中有一点位于$\gamma$和$\delta$之间。因此$C \cap \alpha$在$\alpha$中共尾，且$\alpha \in C'$。为求上界，取$C$中位于$\beta$之上的点$c_0 < c_1 < \dots$。它们的上确界在$C'$中。
:::

::: solution exr:club-stationary-unbounded
1. 如果$S$有上界$\beta$，那么尾部$\{\xi : \xi > \beta\}$是与$S$不相交的俱乐部。
2. 设$C$是$\omega_2$中的俱乐部。对每个$\xi < \omega_1$，令$c_\xi$为$C$中满足$\eta < \xi$的所有$c_\eta$之上的最小元素。这样的序数少于$\aleph_2$个，所以它们的上确界小于$\omega_2$，因此$c_\xi$存在。令$\alpha = \sup_{\xi < \omega_1} c_\xi$。于是$\alpha < \omega_2$，因为$\omega_2$是正则的；且$\alpha \in C$，因为$C$是闭的。这些点$c_\xi$在$\alpha$中共尾，所以$\operatorname{cf} \alpha \le \omega_1$。假设可数集$X$在$\alpha$中共尾。对每个$x \in X$，令$\xi_x$为满足$c_\xi > x$的最小$\xi$。这$\xi_x$个可数多的序数有上界$\eta < \omega_1$，于是对每个$x \in X$都有$c_\eta > x$，所以$X$不共尾。因此$\operatorname{cf} \alpha = \omega_1$。
3. 第2部分中的集合$S$@prop:club-cof-omega-stationary与$T$互不相交，且都是驻集。如果俱乐部滤子包含$S$，就会有俱乐部包含于$S$而避开$T$。如果它包含$\omega_2 \setminus S$，就会有俱乐部避开$S$。这两种情况都不可能。
:::

::: solution exr:club-ultralimit
1. 设$L = \lim_U x_n$，$M = \lim_U y_n$。对每个$\varepsilon > 0$，满足$|x_n - L| < \varepsilon / 2$和$|y_n - M| < \varepsilon / 2$的$n$构成的集合属于$U$，在其上$|x_n + y_n - L - M| < \varepsilon$成立。对于乘积，对每个$n$设$|x_n| \le B$。则$|x_n y_n - LM| \le B |y_n - M| + |M| |x_n - L|$；取足够小的$\delta$代替$\varepsilon / 2$，同样的论证也成立。
2. 假设$L > M$，并设$\varepsilon = (L - M)/2$。满足$x_n > L - \varepsilon$和$y_n < M + \varepsilon$的$n$构成的集合属于$U$，所以非空。对这样的$n$，有$y_n < x_n$，矛盾。
3. $n$的集合以$|x_n - L| < \varepsilon$为基准是余有限的，因此属于$U$，依据@exr:club-finite-principal。序列$(-1)^n$在包含偶数的每一个$U$上极限为$1$，在其他情形下极限为$-1$。第9.2节表明这两种极限均存在。
:::

::: solution exr:club-count-filters
1. 该程序找出$0, 1, 3, 7, 15$个滤子和$0, 1, 2, 3, 4$个超滤子。
2. 如果没有交集检验，程序统计的是包含$S$、不含$\emptyset$且对超集封闭的族。它找到这类族的个数分别为$0, 1, 4, 18$和$166$。这些是除空族与$\mathcal{P}(S)$之外的上闭子集族。
3. 对于$S = \{0, 1\}$，这些族是$\{S\}$、$\{S, \{0\}\}$、$\{S, \{1\}\}$和$\{S, \{0\}, \{1\}\}$。最后一个不是滤子，因为$\{0\} \cap \{1\} = \emptyset$。
:::

::: solution exr:club-ultrafilter-exists
集合族$\mathcal{B}$属于$\mathcal{T}$，当且仅当$\mathcal{B}$的每个有限子族都属于$\mathcal{T}$：$F \cup \mathcal{B}$的有限交性质每次只涉及$\mathcal{B}$中的有限个成员。所以$\mathcal{T}$具有有限特征。它包含$\emptyset$，因为$F$具有有限交性质。由 Tukey 引理，它有一个极大成员$\mathcal{B}$。

加入$F$或两个$\mathcal{B}$中元素的交集，或某个成员的超集，都保持$F \cup \mathcal{B}$的有限交性质。由极大性可知，$\mathcal{B}$包含$F$，且对交集与超集封闭。它包含$S$而不包含$\emptyset$，因此是一个滤子。设$A \subseteq S$。若$\mathcal{B} \cup \{A\} \notin \mathcal{T}$，则存在某个$B \in \mathcal{B}$满足$B \cap A = \emptyset$，所以$B \subseteq S \setminus A$且$S \setminus A \in \mathcal{B}$。若$\mathcal{B} \cup \{A\} \in \mathcal{T}$，则由极大性得$A \in \mathcal{B}$。因此$\mathcal{B}$是一个超滤子。
:::

::: solution exr:club-ramsey
1. 设 $X_0 = \omega$。给定一个无限的 $X_k$，令 $h_k = \min X_k$。在两个集合 $\{m \in X_k : m > h_k, c(h_k, m) = i\}$ 对于 $i = 0, 1$ 中，至少有一个是无限的。令 $i_k$ 为 $0$，如果第一个是无限的，否则为 $1$，并令 $X_{k+1}$ 为集合 $i_k$。不作选择。某种颜色 $i$ 等于 $i_k$ 对于无穷多个 $k$。令 $H$ 为具有 $h_k$ 的 $i_k = i$ 的集合。若 $j < k$，则 $h_k \in X_k \subseteq X_{j+1}$，因此 $c(h_j, h_k) = i_j = i$。
2. 在@thm:club-ramsey的证明中，集合$R^0_n, \dots, R^{r-1}_n$将$U$中的集合分成若干类，因此恰好有一个属于$U$，这由@exr:club-ultrafilter-char可知。其余证明相同，只是把$\{n : f(n) = i\}$换成$r$个集合。
3. 若$x_n < x_m$，则将数对$n < m$染成颜色$0$；若$x_n > x_m$，则染成颜色$1$。无限齐次集列出了一个递增或递减子序列的指标。
:::

::: solution exr:club-fodor
设$C$是与$S$不相交的闭无界集，并令$f(\alpha) = \sup (C \cap \alpha)$对$\alpha \in S$成立，其中$\sup \emptyset = 0$。则$f(\alpha) \le \alpha$。假设$f(\alpha) = \alpha > 0$成立。小于后继序数$\gamma + 1$的序数的上确界至多为$\gamma$，因此$\alpha$是极限序数。由于$C$是闭集，于是$\alpha \in C$，但$\alpha \in S$。所以$f$是回归函数。令$\gamma < \kappa$，并令$c$为$C$中大于$\gamma$的最小元素。若$f(\alpha) = \gamma$，则$C$中没有点落在$(\gamma, \alpha)$中，所以$\alpha \le c$。因此，满足$f(\alpha) = \gamma$的$\alpha$组成的集合以$c + 1$为上界，由@exr:club-stationary-unbounded可知它不是平稳集。
:::

::: solution exr:club-ulam
设$U$是$\lambda^+$上这样的超滤子。正如正文所证，$U$不包含大小至多为$\lambda$的集合；并且如果至多$\lambda$个集合的并属于$U$，那么其中有一个集合属于它。每个$\beta < \lambda^+$都满足$|\beta| \le \lambda$。利用选择公理，取单射$f_\beta : \beta \to \lambda$，并令$A_{\alpha, \nu} = \{\beta : \alpha < \beta, f_\beta(\alpha) = \nu\}$（其中$\alpha < \lambda^+$、$\nu < \lambda$）。同一行中的集合两两不交，而一列的并是$\{\beta : \beta > \alpha\}$，它的补集大小至多为$\lambda$。所以对每个$\alpha$，存在某个$A_{\alpha, \nu}$属于$U$；令$\nu_\alpha$是最小的这样的$\nu$。映射$\alpha \mapsto \nu_\alpha$（从$\lambda^+$到$\lambda$）不是单射。两个指标$\alpha \ne \alpha'$如果满足$\nu_\alpha = \nu_{\alpha'}$，就给出$U$中两个不交的集合，矛盾。
:::

::: solution exr:club-tarski
这是一个阅读练习。像第9.7节那样，把每个取值$0$和$1$的测度写成测度为$1$的集合所组成的族。然后把证明的步骤与@thm:club-ultrafilter-exists证明的步骤作比较：哪里出现了滤子链，哪里用链的并集作为上界。
:::

::: solution exr:club-fodor-paper
这是一个阅读练习。把关于集合的每个假设翻译成俱乐部语言和@def:club-stationary的语言。然后找出证明中明确或以其他形式使用对角交集的地方，并与@prop:club-diagonal作比较。
:::

::: solution exr:club-ulam-paper
这是一个阅读练习。像@thm:club-ulam中那样写出测度，像@eq:club-ulam-matrix中那样写出矩阵的集合。检查论证用到了测度的哪些性质：对可数多个集合的可加性、在点上的取值，以及$0$和$1$处的取值。
:::

::: solution exr:club-ramsey-paper
这是一个阅读练习。像第9.3节那样，把文中染色的写法写成定义在$[\omega]^k$上的函数。然后把齐次集的构造与@thm:club-ramsey的证明、以及@exr:club-ramsey中不使用选择公理的证明作比较。
:::
