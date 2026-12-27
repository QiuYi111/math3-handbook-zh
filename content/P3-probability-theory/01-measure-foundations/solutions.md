---
title: 答案与解法
---

## 自我检测

::: answer chk:pspace-three-models
1. 各位数字以$1, 0, 1$开头的点构成$[0.101_2, 0.110_2) = [5/8, 3/4)$。长度为$1/8$。
2. 如同圆柱：$C(0, 1) \cup C(1, 1)$。如同区间：$[1/4, 1/2) \cup [3/4, 1)$。
3. 第一次出现正面在第$3m$位，概率为$2^{-3m}$。对$m \ge 1$求和得到$(1/8)/(1 - 1/8) = 1/7$。
:::

::: answer chk:pspace-recall
1. $[a, b)$与$[c, d)$的交集是$[\max(a, c), \min(b, d))$。当$\max(a, c) \ge \min(b, d)$时它是空集，而空集以$[a, a)$的形式属于该族。
2. 集合 $\{ X \ne Z \}$ 包含于 $\{ X \ne Y \} \cup \{ Y \ne Z \}$，两个零事件的并集，因此它包含于一个零事件中，并且 $X = Z$ 几乎必然成立。
3. 取$Q = (1/2, 0, 1/2, 0)$。则与均匀分布一样，有$Q(\{1, 2\}) = 1/2$和$Q(\{2, 3\}) = 1/2$。要加入的集合是$\{1, 2\} \cap \{2, 3\} = \{2\}$，其中均匀分布给出$1/4$，而$Q$给出$0$。
:::

::: answer chk:pspace-laws
1. 对于$c \ge 0$，有$\{ X^2 \le c \} = \{ -\sqrt{c} \le X \le \sqrt{c} \}$；对于$c < 0$，该集合为空集。两者都是事件，且半直线$(-\infty, c]$生成Borel集，因此由@prop:pspace-measurable-generator可知$X^2$是随机变量。对于$|X|$，同样使用$\{ |X| \le c \} = \{ -c \le X \le c \}$。
2. $T(U) \ge 3$当且仅当$U < 1/4$，因此$\mathbb{P}(T(U) \ge 3) = 1/4$。
3. 不成立。设$X$在$[0, 1)$上均匀分布，并令$Y = 1 - X$。二者有相同的分布律，但只有$X = 1/2$时才有$X = Y$，而该事件的概率为$0$。
:::

::: answer chk:pspace-generated
1. 这些格子是$\{ X = k \}$，其中$k = 0, 1, 2, 3$。因此$\sigma(X)$有$4$个格子、共$2^4 = 16$个事件。
2. $\{ d_2 = 1 \} = [1/4, 1/2) \cup [3/4, 1)$，它是$(d_1, d_2) = (0, 1)$和$(1, 1)$对应的格子的并集。
3. $X$不是$X^2$的函数：取值$X = 1/2$和$X = -1/2$给出相同的$X^2$，因此事件$\{ X > 0 \}$不在$\sigma(X^2)$中。$X^2$是$X$的函数，且$g(x) = x^2$。
:::

::: answer chk:pspace-line
1. $\mathbb{P}(X < 1) = F(1-) = 0.2$和$\mathbb{P}(X \le 1) = F(1) = 0.5$。由于$F$在$2$处连续，故$\mathbb{P}(2 \le X \le 2.25) = F(2.25) - F(2) = 0.8 - 0.7 = 0.1$。
2. 兰兰的数字$2, 0, 2, 0, \ldots$相加得到$1/2 + 1/8 + 1/32 + \cdots = (1/2)/(1 - 1/4) = 2/3$。因此，康托函数在$3/4$处是$2/3$。
3. 两者都是奇异连续的。$C/2$的分布没有原子，存在于$K/2$上，其长度为$0$。$1 - C$的分布存在于$1 - K = K$上，且是康托尔分布，因为$1 - C = \sum_j 2 (1 - b_j) 3^{-j}$。
:::

::: answer chk:pspace-quantile
1. 累积和为 $1/8, 1/2, 7/8, 1$。对于 $u = 0.5$，首个达到 $u$ 的和是 $1/2$，因此值为 $1$。对于 $u = 0.51$，它是 $7/8$，因此值为 $2$。
2. $F^{-1}(u) = \sqrt{u}$，因此 $\sqrt{U}$ 的分布函数为 $F$。
3. $W$得到偶数数字 $d_2, d_4, \ldots$。对于 $U = 0.375 = 0.011_2$、$V = 0.d_1 d_3 = 0.01_2 = 1/4$ 和 $W = 0.d_2 = 0.1_2 = 1/2$。
:::

::: answer chk:pspace-plan
1. 不对。P1的弱大数定律需要$\mathbb{E}[X_1^2] < \infty$，而这里$\mathbb{E}[X_1^2] = \infty$。
2. 见第七章，在林德伯格条件下。
3. 它们不相等：$X(\omega) = Y(\omega)$只在$\omega = 1/2$时成立。它们的分布相同，因为对$0 \le y \le 1$有$\mathbb{P}(Y \le y) = \mathbb{P}(\omega \ge 1 - y) = y$，且两者都是均匀分布。
:::

## 练习题

::: solution exr:pspace-two-tosses
在乘积模型中，事件$\{ d_1 = a, d_2 = b \}$是圆柱$C(a, b)$，概率为$1/4$。在二进制数字模型中，它是区间$[a/2 + b/4, \, a/2 + b/4 + 1/4)$：四个区间分别为$[0, 1/4)$、$[1/4, 1/2)$、$[1/2, 3/4)$和$[3/4, 1)$，每个区间的长度为$1/4$。在模拟中，四个频率趋于$1/4$，根据强定律。因此，在所有三个模型中，该对在$\{0, 1\}^2$上是均匀分布的。和$d_1 + d_2$取值为$0, 1, 2$，对应的概率为$1/4, 1/2, 1/4$。
:::

::: solution exr:pspace-sigma-heads
这些格子是$\{TT\}$、$\{HT, TH\}$和$\{HH\}$。$8$个事件是$\emptyset$、三个格子、三个两个格子的并集以及$\Omega$。事件“第一次抛掷是正面”是$\{HH, HT\}$。它把格子$\{HT, TH\}$分开了，因此不在$\sigma(X)$中。变量$\mathbf{1}\{X = 1\}$是$g(X)$，其中$g = \mathbf{1}_{\{1\}}$，因此它是$X$的函数。
:::

::: solution exr:pspace-mixture-cdf
1. $F$单调不减且右连续，并趋于$0$和$1$，因为每个$F_i$都如此，且权重之和为$1$。测度$\mu = \sum_i p_i \mu_i$是$F_i$的分布，其中$\mu_i$，其分布函数为$F$，因此由@thm:pspace-law-unique可知它是$X$的分布。对于$g = \mathbf{1}_B$，该公式正是$\mu$的定义。由线性性，它推广到简单$g$；由单调极限，它推广到$g \ge 0$；由$g = g^+ - g^-$，它推广到有界$g$。
2. $F(1.5) = 0.3 + 0.4 \cdot 0.75 = 0.6$和$F(2.5) = 0.7 + 0.3 \, G(1/2) = 0.7 + 0.15 = 0.85$。均值为$0.3 \cdot 1 + 0.4 \cdot 1 + 0.3 \cdot 2.5 = 1.45$。对于二阶矩，对在$[0, 2]$上均匀分布的$U$有$\mathbb{E}[U^2] = 4/3$，且$\mathbb{E}[(2 + C)^2] = 4 + 4 \cdot \tfrac12 + \tfrac38 = 6.375$。因此$\mathbb{E}[X^2] = 0.3 + 0.4 \cdot \tfrac43 + 0.3 \cdot 6.375 = 2.74583\ldots$，且$\operatorname{Var}(X) = 2.74583\ldots - 1.45^2 = 0.64333\ldots$。
:::

::: solution exr:pspace-function-measurable
1. $\{ g(X) \in B \} = \{ X \in g^{-1}(B) \}$，且$g^{-1}(B)$是博雷尔集，因此该事件属于$\sigma(X)$。
2. 设$R$为$g$的值域，$h \colon R \to \mathbb{R}$为其反函数，且在$R$上为Borel函数。则$X = h(g(X))$。对于一个Borel函数$B$，有$h^{-1}(B) = R \cap B'$对于一个Borel函数$B'$，且$\{ X \in B \} = \{ g(X) \in B' \}$，因为$g(X)$始终属于$R$。所以$\sigma(X) \subseteq \sigma(g(X))$。
3. 取$g(x) = x^2$和$X$在$[0, 1]$上均匀分布。则$X = \sqrt{X^2}$，所以$\sigma(X) = \sigma(X^2)$，尽管$g$在$\mathbb{R}$上不是一一对应的。
:::

::: solution exr:pspace-intervals
区间$(a, b]$连同空集构成π系，因为$(a, b] \cap (c, d] = (\max(a, c), \min(b, d)]$或$\emptyset$。它们生成Borel集，因为每个开集都是它们的可数并。因此由@thm:pspace-law-unique得$\mu = \nu$。把$a$和$b$换成有理数时同样成立：这些区间也在交运算下封闭，并且也能把每个开集表示成可数并。

这些区间$(a, a + 1]$也足够了。设$H = F_\mu - F_\nu$。假设说明对所有$a$都有$H(a + 1) = H(a)$，所以$H$具有周期$1$。由于$H(x) \to 0$当$x \to -\infty$时成立，我们得到$H(x) = H(x - n) \to 0$当$n \to \infty$时成立，因此$H = 0$。两个分布函数一致，且$\mu = \nu$。
:::

::: solution exr:pspace-exp-quantile
1. $F(x) = u$给出$F^{-1}(u) = -\lambda^{-1} \log(1 - u)$。变量$1 - U$也在$(0, 1)$上均匀分布，因此$-\lambda^{-1} \log U$与$F^{-1}(U)$同分布，且该分布为$F$。
2. 设$E$为指数分布，$N = \lceil E \rceil$。对于$k = 0, 1, 2, \ldots$，$\mathbb{P}(N > k) = \mathbb{P}(E > k) = e^{-\lambda k}$。因此对$k \ge 1$，有$\mathbb{P}(N = k) = e^{-\lambda (k - 1)} (1 - e^{-\lambda})$，这就是参数为$p = 1 - e^{-\lambda}$的几何分布。
3. 将$U$代入$[0, 1)$，$1 - U$位于$(0, 1]$内，且$-\log(1 - U)$为有限值，$0$在$U = 0$处。公式$-\log U$给出了$+\infty$在$U = 0$处的值。因此，$-\log(1 - U)$是安全的选项。
:::

::: solution exr:pspace-cantor-no-density
1. 在阶段$k$，康托尔集位于$2^k$个长度为$3^{-k}$的区间内，总长度为$(2/3)^k$，当$k$充分大时，小于$\varepsilon$。它们的并集$I_k$具有$\mathbb{P}(C \in I_k) = 1$。在$k$上的交集中包含$K$，长度为$0$，但概率为$1$。绝连续分布对长度为$0$的集合赋予概率$0$，因此康托尔分布不是绝连续的。
2. 在$3$进制中，$3^{-k}$的各位数字是$0, \ldots, 0, 1$，共有$k - 1$个零。@alg:pspace-cantor将权重$k - 1$次减半，并停在数字$1$处，输出为$2^{-k}$。因此$(G(3^{-k}) - G(0))/3^{-k} = (3/2)^k \to \infty$，且没有$L$可行。一个密度$f \le L$会得到$G(y) - G(x) = \int_x^y f \, d\lambda \le L (y - x)$。
3. $\mathbb{P}(C = x) = G(x) - G(x-)$，由概率的连续性（P1，@thm:continuity-of-probability）可得，且这是$0$，因为$G$是连续的。
:::

::: solution exr:pspace-limits-measurable
1. $\{ \sup_n X_n \le c \} = \bigcap_n \{ X_n \le c \}$是每个$c$的事件，集合$[-\infty, c]$生成$[-\infty, \infty]$的Borel集。因此$\sup_n X_n$是随机变量，依据@prop:pspace-measurable-generator，$\inf_n X_n$也是随机变量，依据$-\sup_n (-X_n)$。则$\limsup_n X_n = \inf_m \sup_{n \ge m} X_n$。
2. $\{ T = n \} = \{ X_1 \le 0, \ldots, X_{n-1} \le 0, X_n > 0 \}$和$\{ T = \infty \} = \bigcap_n \{ X_n \le 0 \}$是事件。在可数集合上，若所有子集都是事件，则已足够。
3. $\{ X_T \in B \} = \bigcup_n \big( \{ T = n \} \cap \{ X_n \in B \} \big) \cup \big( \{ T = \infty \} \cap \{ 0 \in B \} \big)$，事件的可数并。最后一个集合是 $\{ T = \infty \}$ 或 $\emptyset$。
:::

::: solution exr:pspace-cantor-self-similar
1. 如同证明@prop:pspace-cantor-law、$C = (2 b_1 + C')/3$一样，$C'$与$b_1$相互独立，且符合$C$的规律。因此$\mathbb{P}(C \in B) = \tfrac12 \mathbb{P}(C'/3 \in B) + \tfrac12 \mathbb{P}((2 + C')/3 \in B)$，根据全概率定律。
2. 设 $m = \mathbb{E}[C]$ 和 $s = \mathbb{E}[C^2]$。第一部分给出 $m = \tfrac12 \cdot \tfrac{m}{3} + \tfrac12 \cdot \tfrac{2 + m}{3} = \tfrac{m + 1}{3}$，所以 $m = 1/2$。它还给出 $s = \tfrac{s}{18} + \tfrac{4 + 4m + s}{18} = \tfrac{s}{9} + \tfrac13$，所以 $s = 3/8$，且 $\operatorname{Var}(C) = 3/8 - 1/4 = 1/8$。
3. 设 $t = \mathbb{E}[C^3]$。则 $t = \tfrac{t}{54} + \tfrac{8 + 12 m + 6 s + t}{54} = \tfrac{t}{27} + \tfrac{65}{216}$，所以 $t = 5/16$。对称性 $1 - C \stackrel{d}{=} C$验证了这一点：$\mathbb{E}[(1 - C)^3] = 1 - 3m + 3s - t = 5/8 - t$必须等于 $t$。
:::

::: solution exr:pspace-completion
设$N$是零事件，且在$N$之外有$X = Y$。那么$\{ Y \in B \} = (\{ X \in B \} \setminus N) \cup (\{ Y \in B \} \cap N)$。第一个集合是事件。第二个集合是零事件$N$的子集，所以它也是事件，因为概率空间是完备的。在这个例子中，$\{2, 3\}$是零事件。映射$Y = \mathbf{1}_{\{2\}}$在它之外等于$X = 0$，但$\{ Y = 1 \} = \{2\}$不在$\mathcal{F}$中。
:::

::: solution exr:pspace-doob-dynkin-vector
每个坐标$Y_i$都是$\sigma(X)$-可测的随机变量，因此$Y_i = g_i(X)$成立，其中$g_i \colon E \to \mathbb{R}$是可测的，由@thm:pspace-doob-dynkin可知。设$g = (g_1, \ldots, g_n)$。对于一个盒子，$g^{-1}(B_1 \times \cdots \times B_n) = \bigcap_i g_i^{-1}(B_i)$属于$\mathcal{E}$。这些盒子生成了$\mathbb{R}^n$的博雷尔集，因此$g$是可测的，由@prop:pspace-measurable-generator可知，且$Y = g(X)$成立。

若$\sigma(Y) = \sigma(X)$，则引理给出$Y = g(X)$和$X = h(Y)$，并有博雷尔$g$和$h$。映射$g$在$X$的像集上是一一对应的：若$g(X(\omega)) = g(X(\omega'))$，则$Y(\omega) = Y(\omega')$，且$h$给出$X(\omega) = X(\omega')$。在像集之外，它未必是一一对应的。对于$X$在$[0, 1]$上一致成立且$Y = X$，函数$g(x) = |x|$有效。
:::

::: solution exr:pspace-decomposition-unique
1. $\mu_{ac}$和$\mu_{sc}$没有原子，因为$\lambda(\{x\}) = 0$。所以对每个$x$有$\mu_d(\{x\}) = \mu(\{x\}) = \mu_d'(\{x\})$。离散测度是其原子的和：对原子构成的可数集合$A$有$\mu_d(B) = \sum_{x \in A \cap B} \mu_d(\{x\})$。所以$\mu_d = \mu_d'$。由于所有测度都是有限的，我们可以相减：$\nu = \mu_{ac} + \mu_{sc} = \mu_{ac}' + \mu_{sc}'$。
2. 设 $M = N \cup N'$，为一个空集。对于一个贝尔集 $B$，部分 $\mu_{ac}$ 和 $\mu_{ac}'$ 在 $B \cap M$ 上消失，而 $\mu_{sc}$ 和 $\mu_{sc}'$ 在 $B \setminus M$ 上消失。因此 $\mu_{sc}(B) = \mu_{sc}(B \cap M) = \nu(B \cap M) = \mu_{sc}'(B)$，且 $\mu_{ac}(B) = \nu(B \setminus M) = \mu_{ac}'(B)$。
:::

::: solution exr:pspace-cylinder-sigma
1. 若$n \le m$，圆柱体$C(a_1, \ldots, a_n)$和$C(b_1, \ldots, b_m)$在$C(b_1, \ldots, b_m)$相交，当$a_i = b_i$对$i \le n$时；否则在$\emptyset$相交。
2. 具有$\emptyset$的圆柱体构成一个π系统，生成$\mathcal{C}$，因此$\mathbb{P} = \mathbb{Q}$由@thm:pspace-law-unique。
3. 设$\mathcal{D}$是由所有满足$D^{-1}(A)$为 Borel 集的$A$组成的族。它是一个 σ-代数，并且包含柱集：柱集的原像都是二进区间。因此$\mathcal{C} \subseteq \mathcal{D}$。反过来，$\Omega$中每个单点集都是包含它的柱集的交，所以它属于$\mathcal{C}$。因此，可数集$\Omega \setminus \Omega'$的每个子集都属于$\mathcal{C}$，$\Omega'$也是如此。设$\mathcal{G}$是由满足$D(B) \in \mathcal{C}$的 Borel 集$B \subseteq [0, 1)$组成的族。由于$D$是到$\Omega'$的双射，有$D(B^c) = \Omega' \setminus D(B)$和$D(\bigcup B_n) = \bigcup D(B_n)$。因此$\mathcal{G}$是一个 σ-代数。它包含二进区间，因为二进区间的像是柱集与$\Omega'$的交。所以$\mathcal{G}$包含全部 Borel 集。最后，对$A \in \mathcal{D}$，$A = D(D^{-1}(A)) \cup (A \setminus \Omega')$属于$\mathcal{C}$。
:::

::: solution exr:pspace-flip-vitali
称 $\omega$ 和 $\omega'$ 在有限多个位置上不同，即 $\omega' = \phi_J(\omega)$ 对于一个有限的 $J$。有限集合 $J$ 的个数是可数的，因此每个类都是可数的。从每个类中选取一个点，令 $V$ 为这些点的集合。那么，对于有限集合 $J$ 的集合 $\phi_J(V)$ 覆盖了 $\Omega$。它们是不相交的：如果 $\phi_J(v) = \phi_{J'}(v')$，则 $v$ 和 $v'$ 等价，因此 $v = v'$ 和 $J = J'$。如果 $\mathbb{P}$ 是不变的，可数可加性将给出 $1 = \sum_J \mathbb{P}(\phi_J(V)) = \sum_J \mathbb{P}(V)$，这等于 $0$ 或 $\infty$。在 $\mathcal{C}$ 上的乘积概率是不变的，因此 $V$ 不在 $\mathcal{C}$ 中。
:::

::: solution exr:pspace-kolmogorov-grundbegriffe
柯尔莫哥洛夫的连续性公理说：如果$A_1 \supseteq A_2 \supseteq \cdots$是交集为空的事件，则$\mathbb{P}(A_n) \to 0$。假设有限可加性。若$\mathbb{P}$是可数可加的，将$A_1$写成集合$A_n \setminus A_{n+1}$的不相交并。则$\mathbb{P}(A_n)$是收敛级数的尾部，因此趋于$0$。反之，设$A_k$是不相交的，其并集为$A$，属于该域。集合$B_n = A \setminus (A_1 \cup \cdots \cup A_n)$递减至$\emptyset$。所以$\mathbb{P}(A) - \sum_{k \le n} \mathbb{P}(A_k) = \mathbb{P}(B_n) \to 0$。

对于无限次试验的序列，依赖于有限次试验的事件域不包含“正面出现频率趋于$1/2$”，这一说法需要可数次操作。柯尔莫哥洛夫扩展定理将一个可数加法概率从一个域扩展到它所生成的σ-代数，即他的“博雷尔域”。只有在这个σ-代数上，随机变量的极限仍然是随机变量。
:::

::: solution exr:pspace-borel-block
设 $Y_j = d_j - \tfrac12$，即 $\pm \tfrac12$，且 $S_n = Y_1 + \cdots + Y_n$。独立性与 $\mathbb{E}[Y_j] = 0$得出 $\mathbb{E}[S_n^4] = n \, \mathbb{E}[Y_1^4] + 3 n (n - 1) \, \mathbb{E}[Y_1^2]^2 \le 3 n^2 / 16$。由切比雪夫不等式，$\mathbb{P}(|S_n / n| > \varepsilon) \le 3 / (16 n^2 \varepsilon^4)$，为收敛级数。由博雷尔-坎特利第一引理，$|S_n / n| > \varepsilon$仅有限次发生，几乎必然。对所有 $m$取 $\varepsilon = 1/m$：$S_n / n \to 0$几乎必然成立，因此数字 $1$的频率趋于 $1/2$。

对于块$11$，设$I_j = d_j d_{j+1}$，其均值为$1/4$。变量$I_2, I_4, I_6, \ldots$使用不相交的数字对$(2, 3), (4, 5), \ldots$，因此它们相互独立且有界。同样的结论也适用于$I_1, I_3, \ldots$。上述论证对任意独立同分布且有界的变量都成立，因此在偶数位和奇数位上的平均值几乎必然收敛于$1/4$。所有$j \le n$上的平均值是这两个平均值的加权平均，权重接近$1/2$，因此在两个零概率事件的并集之外，它几乎必然收敛于$1/4$。
:::

::: solution exr:pspace-cantor-compute
`examples/P3/laws`中的测试`TestCantorCoarse`以种子$7$抽取了$n = 100000$个值：

| $k$ | 平均值 | 方差 | $D_n$ | $2^{-k}$ |
| --- | --- | --- | --- | --- |
| $3$ | $0.4820$ | $0.1251$ | $0.1258$ | $0.1250$ |
| $5$ | $0.4984$ | $0.1248$ | $0.0322$ | $0.0312$ |
| $8$ | $0.5009$ | $0.1245$ | $0.0053$ | $0.0039$ |
| $30$ | $0.4970$ | $0.1250$ | $0.0056$ | $0.0000$ |

兰兰进行$k$次抛掷，在第$k$阶段的每个$2^k$个区间左端点$a$处，将质量$2^{-k}$分配给采样器。在$a$处，其分布函数为$G(a) + 2^{-k}$，因此在这些点上与$G$相差$2^{-k}$。当$n$增大时，$D_n$趋近于这个差距，而不是趋近于$0$。精确的期望值是$(1 - 3^{-k})/2$，它对$k = 3$而言是$0.4815$。$D_n$的随机部分约为$1/\sqrt{n} \approx 0.0032$。因此，$k$必须使$2^{-k}$远小于$1/\sqrt{n}$，即$k > \tfrac12 \log_2 n$减少几个单位。对于$n = 10^5$，这大约是$k \ge 12$。在$k = 8$处，两个误差大小相等，而在$k = 30$处，只剩下随机部分。
:::

::: solution exr:pspace-lean
第一个方向是 Mathlib 中的 Doob-Dynkin 引理 `Measurable.exists_eq_measurable_comp`，要求目标空间为标准 Borel 空间，正如 $\mathbb{R}$所示。第二个方向将一个可测函数 $g$ 与 $X$ 组合，该组合对 $\sigma(X)$ 可测，依据是 `comap_measurable`。

```lean
open MeasureTheory

example {Ω : Type*} (X Y : Ω → ℝ)
    (hY : Measurable[MeasurableSpace.comap X inferInstance] Y) :
    ∃ g : ℝ → ℝ, Measurable g ∧ Y = g ∘ X := by
  exact hY.exists_eq_measurable_comp

example {Ω : Type*} (X : Ω → ℝ) {g : ℝ → ℝ} (hg : Measurable g) :
    Measurable[MeasurableSpace.comap X inferInstance] (g ∘ X) := by
  exact hg.comp (comap_measurable X)
```

Mathlib 通过`StronglyMeasurable.exists_eq_measurable_comp`证明了第一部分，用的是接近@thm:pspace-doob-dynkin证明中三步的归纳法：先处理常数，再处理在集合上拼接的函数，最后处理极限。
:::

::: hint exr:pspace-intervals
对区间$(a, a + 1]$，看两个分布函数的差。假设对这个差给出了什么信息？
:::

::: hint exr:pspace-cantor-self-similar
以第一次抛掷$b_1$为条件。余下的抛掷构成$C$的一个副本。
:::

::: hint exr:pspace-decomposition-unique
先比较两边的原子。再在零测集$N \cup N'$及其补集上比较两边。
:::
