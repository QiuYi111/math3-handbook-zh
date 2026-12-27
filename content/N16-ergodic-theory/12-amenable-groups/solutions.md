---
title: 答案与解法
---

## 自我检测

::: answer chk:flr-opening
1. 步骤$S$改变$nk$个点中的$2k$个，份额为$\frac2n$。步骤$T$把份额改变$\frac2k$。
2. $B_1 = \{1, a, a^{-1}, b, b^{-1}\}$和$aB_1 = \{a, a^2, 1, ab, ab^{-1}\}$。词$1$和$a$同时在两个集合中。所以恰有六个词只属于其中一个集合，份额为$\frac65$。
:::

::: answer chk:flr-actions
1. 一个集合是不变的，当且仅当$T^{-1}A = A$，所以该作用遍历，当且仅当$T$成立。它不是混合的：$T_{(i,i)}$在无穷多个$(i, i)$上是恒等映射，而对这样的点有$\mu(A \cap A) - \mu(A)^2 > 0$。
2. 我们有$(S_g(S_hx))_k = (S_hx)_{gk} = x_{hgk}$，所以$S_gS_h = S_{hg}$。公式$(S_gx)_h = x_{g^{-1}h}$给出了一个作用。
:::

::: answer chk:flr-means
1. 所有单点的大小都相同，为$p$，并且对每个$k$都有$kp \le m(\mathbb{Z}) = 1$。所以$p = 0$，且$m(\{0, 5\}) = 0$。集合$A$、$A + 1$、$A + 2$大小相同，并且它们的并集为$\mathbb{Z}$，所以$m(A) = \frac13$。
2. @thm:flr-folner证明中的构造，对区间$[0, n)$给出值$1$，对区间$[-n, 0)$给出值$0$。
:::

::: answer chk:flr-groups
1. 是的。它是只移动小于$n$的数的有限对称群的并集。使用@prop:flr-closure的第4部分。
2. 前往地点$2$，更换灯$2$，前往地点$-1$，并更换灯$-1$。结果是$(\{-1, 2\}, -1)$。
:::

::: answer chk:flr-invariant
1. 它是顺从群：整数平移构成一个阿贝尔正规子群，商群有两个元素。不存在不变概率测度，因为所有区间$[k, k + 1)$都会有相同的测度。直线不是紧致的。
2. 每个子列的极限都是$h$的不变概率测度，因此它是$\delta_0$。
:::

::: answer chk:flr-mean-ergodic
1. 所有$g \in \Gamma$的平均值已经等于$\mathbb{E}[f \mid \mathcal{I}_\Gamma]$。它是$f$在轨道上的平均值。
2. $u \circ T_h \circ T_g^{-1}$在$g \in F_n$上的平均值是集合$F_nh^{-1}$上的一个和。因此证明需要很小的$F_nh \triangle F_n$，而这不能由@eq:flr-folner推出。对于阿贝尔群，没有差别。
:::

::: answer chk:flr-pointwise
1. 当$\varepsilon$很小时，区间$v + [0, n)$必须包含$0$，并且我们需要$1 > \lambda n$，即$n \le k$。所以$E = \{-k + 1, \dots, 0\}$有$k$个点。右边是$\frac2\lambda$，比$2k$略大。
2. 在$n$个点的区间上，$x_u - \frac12$的和的四阶矩满足$\frac{n}{16} + \frac{3n(n-1)}{16} \le \frac{3n^2}{16}$。由马尔可夫不等式，$\lvert A_{F_n}f - \frac12 \rvert > \varepsilon$的概率至多为$\frac{3}{16 n^2 \varepsilon^4}$。在$n$上的和是有限的，因此由博雷尔–坎特利第一引理，几乎每个$x$都只会出现有限次。该序列不是有界的：@eq:flr-tempered中的并集包含从$1$到$c_n = \frac{n(n-1)}{2}$的所有整数。因此，有界性足以使定理成立，但对一个函数而言并非必要条件。
:::

::: answer chk:flr-beyond
1. 模$2$有$x_{i,1} = x_{i,0} + x_{i+1,0}$和$x_{i,2} = x_{i,1} + x_{i+1,1} = x_{i,0} + x_{i+2,0}$。对于$i = 0$，这是由$x_{0,0}$、$x_{2,0}$和$x_{0,2}$构成的三角形。
2. 不。我们有$1 + a^3 + (1 + a)^3 = a + a^2 \ne 0$，并且这三个值中一个或两个之和也不等于$0$。因此这三个比特是独立的，测度为$\frac18$。
:::

::: answer chk:flr-computing
1. 单位元的长度为$0$。对于$n = 0$，大小为$1$，而$t, t^{-1}, a$得到长度$1$。对于$n = 1$，大小为$4$。$t, t^{-1}, a$与这三个元素的乘积是单位元（三次）以及六个新元素$t^2$、$t^{-2}$、$at$、$at^{-1}$、$ta$、$t^{-1}a$。因此下一个大小是$10$。
2. 没有逆元时，它只计算所列元素的乘积。对于$\mathbb{Z}$和只有一个元素$1$的列表，它会得到集合$\{0, \dots, n\}$，永远无法到达负整数。
:::

## 练习题

::: solution exr:flr-intervals
步骤$1$从区间中移出一个点并引入一个点。因此份额为$\frac2n$和$\frac{2}{n+1}$，它们趋于$0$。数字$1$生成$\mathbb{Z}$，所以@lem:flr-generators给出了这一结论。区间的起点不起作用。
:::

::: solution exr:flr-finite
设$m$为一个不变平均，设$\delta_g$为$\{g\}$的指示函数。由不变性可知，对所有$g$，$m(\delta_g)$均为同一数值，且对$g$的求和为$m(1) = 1$。因此$m(\delta_g) = \frac{1}{\lvert \Gamma \rvert}$，而$m(\varphi) = \sum_g \varphi(g) \, m(\delta_g)$是通常的平均值。此平均是不变的，所以存在唯一的不变平均。
:::

::: solution exr:flr-sphere
第一个字母有$4$种选择。之后每个字母可以是任意字母，但不能是前一个字母的逆元，因此有$3$种选择。所以对于$n \ge 1$，共有$4 \cdot 3^{n-1}$个单词。再加上空词
$$ \lvert B_n \rvert = 1 + 4 \sum_{k=1}^{n} 3^{k-1} = 1 + 4 \cdot \frac{3^n - 1}{2} = 2 \cdot 3^n - 1 . $$
:::

::: solution exr:flr-diagonal
点$(i, j)$留在正方形内当且仅当$i \le n - 2$和$j \le n - 2$成立。因此有$n^2 - (n - 1)^2 = 2n - 1$个点离开，同样多的点进入。份额为$\frac{2(2n-1)}{n^2}$，略小于沿一个坐标轴走一步的份额$\frac2n$的两倍。
:::

::: solution exr:flr-not-tempered
对于$k < n$，差集$u - v$与$u \in F_n$和$v \in F_k$一起填满从$n^2 - k^2 - k$到$n^2 + n - k^2$的区间。对于$k$，区间从$n^2 - k(k+1)$开始，而$k + 1$的区间结束于$n^2 + n - (k+1)^2 = n^2 - k(k+1) + (n - k - 1)$。因此对于$k + 1 < n$，两个区间相接或相触。$k = 1, \dots, n - 1$的并集是从$n^2 - (n-1)n = n$到$n^2 + n - 1$的区间，含$n^2$个元素。但$\lvert F_n \rvert = n + 1$，且$\frac{n^2}{n+1}$无界。
:::

::: solution exr:flr-tempered-subsequence
我们先选$n_1 = 1$，再依次选$n_2 < n_3 < \cdots$。假设已选好$n_1, \dots, n_j$。集合$U = \bigcup_{i \le j} F_{n_i}^{-1}$是有限的。对每个$n$
$$ \Big\lvert \bigcup_{g \in U} gF_n \Big\rvert \le \lvert F_n \rvert + \sum_{g \in U} \lvert gF_n \setminus F_n \rvert . $$
该和只有有限项，且每一项除以$\lvert F_n \rvert$都趋于$0$。因此对某个$n_{j+1} > n_j$，该和至多为$\varepsilon\lvert F_{n_{j+1}} \rvert$。于是该子列以$C = 1 + \varepsilon$为界，且这对任意事先固定的$\varepsilon > 0$都成立。我们无法达到$C < 1$，因为每个集合$gF_n$都有$\lvert F_n \rvert$个元素。
:::

::: solution exr:flr-subexponential
我们断言$\liminf_n \lvert B_{n+1} \rvert / \lvert B_n \rvert = 1$。若不然，则存在$c > 1$和$n_0$，使得对所有$n \ge n_0$都有$\lvert B_{n+1} \rvert \ge c \lvert B_n \rvert$。那么对$n \ge n_0$有$\lvert B_n \rvert \ge c^{n - n_0}$。由假设，对所有充分大的$n$都有$\lvert B_n \rvert \le c^{n/2}$，这就产生矛盾。

所以沿某个子列有$\lvert B_{n+1} \rvert / \lvert B_n \rvert \to 1$。对于$s \in S$，我们有$sB_n \subseteq B_{n+1}$，且$sB_n$和$B_n$大小相同。所以
$$ \frac{\lvert sB_n \triangle B_n \rvert}{\lvert B_n \rvert} = \frac{2 \lvert sB_n \setminus B_n \rvert}{\lvert B_n \rvert} \le 2 \, \frac{\lvert B_{n+1} \rvert - \lvert B_n \rvert}{\lvert B_n \rvert} , $$
并且沿这个子列趋向于 $0$。由 @lem:flr-generators可知，这是一个 Følner 序列。
:::

::: solution exr:flr-translates
映射$x \mapsto xg_n$是$\Gamma$上的一个双射，并且与$x \mapsto gx$可交换。它把$F_n$映到$F_ng_n$，把$gF_n$映到$gF_ng_n$。所以$\lvert gF_ng_n \triangle F_ng_n \rvert = \lvert gF_n \triangle F_n \rvert$，且$\lvert F_ng_n \rvert = \lvert F_n \rvert$。
:::

::: solution exr:flr-two-rotations
设$\alpha$为无理数。该作用的不变集在旋转$\alpha$下保持不变，而由@thm:mps-rotation可知该旋转是遍历的。因此该集合的测度为$0$或$1$。对于无理数$\beta$，证明相同。

现在设$\alpha$和$\beta$为有理数，且有公分母$q$。使$qx$模$1$落在$[0, \frac12)$中的$x$所成的集合，在加上$\frac1q$的倍数时不变。它的测度为$\frac12$，所以该作用不是遍历的。
:::

::: solution exr:flr-lamplighter
*指数增长。* 对于比特$e_0, \dots, e_{n-1}$，考虑单词$a^{e_0}ta^{e_1}t \cdots a^{e_{n-1}}t$。它至多有$2n$个字母。其值为$(\{ k : e_k = 1 \}, n)$。因此不同的比特给出不同的元素，并且$\lvert B_{2n} \rvert \ge 2^n$。

*没有 Følner 序列。* 设$S = \{t, t^{-1}, a\}$。我们有$B_{n+1} = B_n \cup \bigcup_{s \in S} sB_n$。所以
$$ \frac{\lvert B_{n+1} \rvert}{\lvert B_n \rvert} \le 1 + \sum_{s \in S} \frac{\lvert sB_n \setminus B_n \rvert}{\lvert B_n \rvert} . $$
如果这些球构成 Følner 序列，右边就会趋于$1$。那么对每个$c > 1$，对所有充分大的$n$都会有$\lvert B_{n+1} \rvert \le c\lvert B_n \rvert$，从而有$\lvert B_n \rvert \le K c^n$，其中$K$为某个数。对于$c < \sqrt2$，这与$\lvert B_{2n} \rvert \ge 2^n$矛盾。

可均群有某个 Følner 序列。它不必由球构成，因此并不与@ex:flr-lamplighter矛盾。
:::

::: solution exr:flr-sl2
设$V$为满足$\lvert x \rvert < \lvert y \rvert$的$(x, y) \in \mathbb{Z}^2$所成的集合，$W$为满足$\lvert x \rvert > \lvert y \rvert$的集合。两者都非空，且互不相交。对于$k \ne 0$，有$A^k(x, y) = (x + 2ky, y)$。若$(x, y) \in V$，则$\lvert x + 2ky \rvert \ge 2\lvert y \rvert - \lvert x \rvert > \lvert y \rvert$。所以$A^kV \subseteq W$，同理有$B^kW \subseteq V$。

设$w$是$A$和$B$中的一个约化词，且不为空。我们证明其矩阵不是单位矩阵。

*情形 1。* 该词以$A$的幂开头和结尾：$w = A^{k_1}B^{l_1}A^{k_2} \cdots A^{k_m}$，其指数非零。那么包含关系给出$wV \subseteq W$，所以$w$不是恒等。

*情形 2。* 其他所有词。我们选择$j \ne 0$，使得$A^jwA^{-j}$的约化形式以$A$的幂开头和结尾。如果$w$以$A^k$开头，我们需要$j \ne -k$。如果$w$以$A^k$结尾，我们需要$j \ne k$。这样的$j$存在。由情形 1，$A^jwA^{-j}$不是恒等，所以$w$也不是。

所以$a \mapsto A$，$b \mapsto B$是自由群到$\mathrm{SL}_2(\mathbb{Z})$的单射同态。由@thm:flr-free，该群不可均。
:::

::: solution exr:flr-heisenberg
矩阵的乘积是 $(x, y, z)(x', y', z') = (x + x', \, y + y', \, z + z' + xy')$。元素 $a = (1, 0, 0)$、$b = (0, 1, 0)$ 和 $c = (0, 0, 1)$ 生成该群，因为 $(x, y, z) = b^ya^xc^z$。我们取 $h_n = n^2$，所以 $\lvert F_n \rvert = n^4$。

*步骤$c$。* $c(x, y, z) = (x, y, z + 1)$。只有满足$z = n^2 - 1$的点离开，这些点共有$n^2$个。份额为$\frac{2}{n^2}$。

*步骤$b$。* $b(x, y, z) = (x, y + 1, z)$。满足$y = n - 1$的点离开，这些点共有$n^3$个。份额为$\frac2n$。

*步骤$a$。* $a(x, y, z) = (x + 1, y, z + y)$。有$n^3$个点因$x = n - 1$而离开。一个点因$x < n - 1$而离开，当且仅当$z + y \ge n^2$；对每个$x$和$y$，这对应$y$个$z$值。因此总共少于$n^3 + n \cdot \frac{n(n-1)}{2} < \frac32 n^3$个点因$n \ge 2$而离开。份额小于$\frac3n$。

三个份额都趋于$0$。高度必须比$n$增长得更快：因为$h_n = n$时，步骤$a$会改变一个不趋于$0$的份额。
:::

::: solution exr:flr-ledrappier-patterns
根据规则，方阵的每一行由下面一行及其最后一位决定（@alg:flr-ledrappier）。因此底行的$2n - 1$位和最右一列决定了整个模式，至多有$2^{2n-1}$种模式。位置$(i, 0)$与$0 \le i < n$、位置$(n - 1, j)$与$1 \le j < n$的值分别为$a^i$和$a^{n-1}(1 + a)^j$。它们的次数$0, 1, \dots, 2n - 2$不同，所以它们的任何子集之和都不等于$0$。由@prop:flr-ledrappier的证明，这$2n - 1$位是独立且公平的。因此每种选择都会出现，概率为$2^{-(2n-1)}$。

*熵。*设$Q_n = [0, n)^2$。对$m \ge 0$，设$\xi_m$为按$[-m, m]^2$上的各位所成的划分。则$\xi_m^{Q_n}$是边长为$n + 2m$的正方形上按模式所成的划分。由于每次平移都保持$\mu$，故其熵为$(2n + 4m - 1)\log 2$。由@thm:kse-entropy-rules的第2、3、4、6部分得证。
$$ H(\zeta^{Q_n}) \le H(\xi_m^{Q_n}) + \sum_{u \in Q_n} H(T_u^{-1}\zeta \mid T_u^{-1}\xi_m) = (2n + 4m - 1)\log 2 + n^2 H(\zeta \mid \xi_m) . $$
我们除以$n^2$，并令$n \to \infty$。因此，对每个$m$，$\frac{1}{n^2}H(\zeta^{Q_n})$的上极限至多为$H(\zeta \mid \xi_m)$。划分$\xi_m$生成$X$的σ-代数，所以由同一定理的第5和第7部分得$H(\zeta \mid \xi_m) \to 0$。
:::

::: solution exr:flr-uniform
假设对某个$f \in C(X)$，收敛不一致。那么存在$\varepsilon > 0$、$n_1 < n_2 < \cdots$以及点$x_k \in X$，使得
$$ \Big\lvert A_{F_{n_k}}f(x_k) - \int f \, d\mu \Big\rvert \ge \varepsilon \qquad \text{for all } k . $$
如同@thm:flr-invariant-measure的证明，存在一个子列，使得对每个$u \in C(X)$，$A_{F_{n_k}}u(x_k)$沿该子列有极限$\int u \, d\nu$，这里是一个概率测度$\nu$。界@eq:flr-almost-invariant在每一点成立，因此$\nu$是不变的。故得$\nu = \mu$。但对$u = f$，该极限与$\int f \, d\mu$相差至少$\varepsilon$。矛盾。
:::

::: solution exr:flr-lindenstrauss
*1. 在群上。* 设$a : \Gamma \to [0, \infty)$在有限集之外为$0$，且$\lambda > 0$、$R \ge 1$。设$E$为所有$v \in \Gamma$组成的集合，其中存在某个$n \le R$满足$\sum_{u \in F_nv} a(u) > \lambda \lvert F_n \rvert$。对每个$v \in E$，选取这样的$n = n(v)$。集合$F_{n(v)}v$与$a \ne 0$处的有限集相交，所以$E$是有限集。我们逐个选取集合$F_{n(v)}v$，每次都在与已选集合不相交的集合中，选取$n(v)$最大的那个。这样得到互不相交的集合$F_{n_1}v_1, \dots, F_{n_k}v_k$。

对$v \in E$，集合$F_{n(v)}v$与某个满足$n_i \ge n(v)$的$F_{n_i}v_i$相交。所以存在$gv = g'v_i$，其中$g \in F_{n(v)} \subseteq F_{n_i}$且$g' \in F_{n_i}$，并且$v \in F_{n_i}^{-1}F_{n_i}v_i$。因此
$$ \lvert E \rvert \le \sum_{i=1}^{k} \lvert F_{n_i}^{-1}F_{n_i} \rvert \le C \sum_{i=1}^{k} \lvert F_{n_i} \rvert \le \frac C\lambda \sum_{i=1}^{k} \; \sum_{u \in F_{n_i}v_i} a(u) \le \frac C\lambda \sum_{u} a(u) . $$

*从群到系统。* 设$f \ge 0$，并设$E_R$为所有$x$组成的集合，其中存在某个$n \le R$使得$A_{F_n}f(x) > \lambda$。对$N \ge 1$，令$D_N = F_N \cup F_RF_N$。固定$x$，对$u \in D_N$令$a(u) = f(T_ux)$，对其余的$u$令$a(u) = 0$。设$v \in F_N$且$T_vx \in E_R$。那么对某个$n \le R$，$f(T_{gv}x)$在$g \in F_n$上的和大于$\lambda \lvert F_n \rvert$。这是$a$在$F_nv \subseteq F_RF_N$上的和，所以$v \in E$。我们对$\lvert E \rvert$的这个界在$x$上积分，得到
$$ \lvert F_N \rvert \, \mu(E_R) \le \frac C\lambda \lvert D_N \rvert \, \lVert f \rVert_1 . $$
现在 $\lvert D_N \rvert \le \lvert F_N \rvert + \sum_{g \in F_R} \lvert gF_N \setminus F_N \rvert$，所以 $\lvert D_N \rvert / \lvert F_N \rvert \to 1$ 对于 $N \to \infty$。然后令 $R \to \infty$。

*2.* 设$P$为到$\mathcal{I}_\Gamma$上的条件期望，设$D$为$L^2$中不变函数与所有满足$V_hu - u$且$u$有界的函数所张成的空间。如同@thm:flr-pointwise的证明，$D$在$L^1$中稠密。对$f = V_hu - u$，我们在每一点有$\lvert A_{F_n}f \rvert \le \sup \lvert u \rvert \cdot \lvert hF_n \triangle F_n \rvert / \lvert F_n \rvert \to 0$，且$Pf = 0$。所以对$g \in D$，几乎处处有$A_{F_n}g \to Pg$。对$f \in L^1$和$\varepsilon > 0$，取$g \in D$满足$\lVert f - g \rVert_1 < \varepsilon$。几乎处处
$$ \limsup_{n \to \infty} \lvert A_{F_n}f - Pf \rvert \le \sup_n A_{F_n}\lvert f - g \rvert + \lvert P(f - g) \rvert . $$
由弱估计可知，在测度至多为 $(C + 1)\varepsilon / \lambda$ 的集合上，右边大于 $2\lambda$。这里 $\varepsilon$ 是任一正数，因此左边几乎处处为 $0$。
:::

::: solution exr:flr-intermediate
*1.* 我们对词的长度归纳。空词无需证明。我们有$b^2(0w) = 0a^2(w)$和$b^2(1w) = 1c^2(w)$，对$c$和$d$同理。因此四个平方都是恒等映射。接下来，由较短词的假设，有$bc(0w) = 0a^2(w) = 0w = d(0w)$和$bc(1w) = 1cd(w) = 1b(w) = d(1w)$。还有$cd(0w) = 0a(w) = b(0w)$、$cd(1w) = 1db(w) = 1c(w) = b(1w)$，以及$db(0w) = 0a(w) = c(0w)$、$db(1w) = 1bc(w) = 1d(w) = c(1w)$。取逆得到$cb = d$、$dc = b$、$bd = c$。

一个元素属于$H$当且仅当它的词含有偶数个字母$a$。因此$H$由$b, c, d$和$aba, aca, ada$生成。我们发现
$$ b \mapsto (a, c) , \quad c \mapsto (a, d) , \quad d \mapsto (1, b) , \quad aba \mapsto (c, a) , \quad aca \mapsto (d, a) , \quad ada \mapsto (b, 1) . $$
所以$g_0$和$g_1$在$G$中。这个映射是同态，因为$gh(0w) = 0g_0(h_0(w))$。它是单射，因为$g_0$和$g_1$决定了$g$。

*2.* 用$\lvert a \rvert$表示$a$的重量，其余类推。由$\eta^3 + \eta^2 + \eta = 2$可得
$$ \eta(\lvert a \rvert + \lvert b \rvert) = \lvert a \rvert + \lvert c \rvert , \qquad \eta(\lvert a \rvert + \lvert c \rvert) = \lvert a \rvert + \lvert d \rvert , \qquad \eta(\lvert a \rvert + \lvert d \rvert) = \lvert b \rvert . $$
例如 $\lvert a \rvert + \lvert c \rvert = 2 - \eta^3 - \eta^2 = \eta$。所有权重均为正数，且 $\lvert b \rvert = \lvert c \rvert + \lvert d \rvert$是 $\lvert b \rvert, \lvert c \rvert, \lvert d \rvert$中的最大值。因此，这三个数值中每一个都不超过其余两个的和。

取一个重量最小且到$g$的词，并在这些词中取字母最少的。相邻的两个字母绝不相等，否则可以消去。它们也绝不可能是$b, c, d$中两个不同的字母，因为第三个字母的重量不超过这两个字母之和。因此字母$a$与$b, c, d$中的字母$x_1, \dots, x_m$交替出现，并且至少有$m - 1$个字母$a$。设$g \in H$。由第1部分中的配对和三个重量方程，每个$x_i$对$g_0$和$g_1$合起来给出重量为$\eta(\lvert a \rvert + \lvert x_i \rvert)$的字母。所以
$$ \lVert g_0 \rVert + \lVert g_1 \rVert \le \eta \sum_{i=1}^{m} (\lvert a \rvert + \lvert x_i \rvert) \le \eta(\lVert g \rVert + \lvert a \rvert) . $$

设$V(n)$为满足$\lVert g \rVert \le n$的$g \in G$的个数。所有重量至多为$1$，所以$\lvert B_n \rvert \le V(n)$。对每个$g \in G$，$g$和$ag$中有一个属于$H$。若$\lVert g \rVert \le n$，则该元素的重量至多为$n + \lvert a \rvert$，所以它的配对满足$\lVert g_0 \rVert + \lVert g_1 \rVert \le \eta(n + 2\lvert a \rvert) \le \eta n + 1$。最后一步注意$0.8 < \eta < 0.82$，所以$2\eta\lvert a \rvert < 2 \cdot 0.82 \cdot 0.49 < 1$。配对唯一决定该元素。我们按$\lVert g_0 \rVert$的整数部分$i$对配对排序，得到
$$ V(n) \le 2 \sum_{0 \le i \le \eta n + 1} V(i + 1) \, V(\eta n + 1 - i) . $$
设 $\lambda = \limsup_n V(n)^{1/n}$。它是有限的，因为每个字母都有正权重，且 $\lambda \ge 1$。对于 $c > \lambda$，存在一个 $K$，使得对所有实数 $r \ge 0$都有 $V(r) \le K c^r$。因此 $V(n) \le 2(\eta n + 2) K^2 c^{\eta n + 2}$，进而得到 $\lambda \le c^\eta$。这适用于每一个 $c > \lambda$，所以 $\lambda \le \lambda^\eta$。由于 $\eta < 1$和 $\lambda \ge 1$，我们得到 $\lambda = 1$。所以 $\lvert B_n \rvert$的增长速度比每个指数函数都慢。

*3. 群是无限的。* 元素$a$不在$H$中，所以$H$是真子群。由第1部分的配对，对$g = b, c, d, aba$，$g_1$的值为$c, d, b, a$。所以$g \mapsto g_1$把$H$映满$G$。这对有限的$G$是不可能的。

*子群$N$。* 在$G / N$中有$b = 1$，所以$c = d$。商群由$a$和$d$生成，满足$a^2 = d^2 = 1$。元素$(ad)^2 = (ada)d$的配对为$(b, b)$，所以$(ad)^4 = 1$。具有这样两个生成元的群至多有$8$个元素。

元素$d$的配对为$(1, b)$。对$g \in G$，取$h \in H$使得$h_1 = g$。则$hdh^{-1}$的配对为$(1, gbg^{-1})$。元素$gbg^{-1}$生成$N$，所以$H$的像包含$\{1\} \times N$。用$a$共轭，它交换两个坐标。所以像包含$N \times \{1\}$，从而包含$N \times N$。

*增长。* 设$\gamma(n) = \lvert B_n \rvert$和$\beta(n) = \lvert B_n \cap N \rvert$。每个$N$的陪集都有一个长度至多为某个$q$的元素，所以$\gamma(n) \le 8\beta(n + q)$。子群$M = N \times N$在$G \times G$中指数有限。设$r_1, \dots, r_k$为从各个集合$Mg$中各取一个元素，使得对$M$有$1$。把$M$中的一个元素写成由$G \times G$的生成元$(s, 1)$和$(1, s)$构成的乘积$s_1 \cdots s_l$。设$\rho_i$为$Ms_1 \cdots s_i$中选定的元素。则该乘积可写成$\prod_i \rho_{i-1}s_i\rho_i^{-1}$的形式，其中$\rho_0 = \rho_l = 1$，且每个因子属于$M$的一个有限子集。该子集中的每个元素都是$H$中一个长度至多为某个$Q \ge 1$的元素所成的配对。

一对在$M$中的元素，其两部分长度最多为$n$，就是这样一个具有$l \le 2n$的乘积。因此，它是$H$中一个长度不超过$2nQ$的元素与$\gamma(2nQ) \ge \beta(n)^2$的配对。由$n = 2m$和$m \ge q$可得
$$ \gamma(4Qm) \ge \beta(2m)^2 \ge \frac{\gamma(2m - q)^2}{64} \ge \frac{\gamma(m)^2}{64} . $$
由于$G$是无限的，存在$m_0 \ge q$使得$\gamma(m_0) \ge 128$。由归纳法，对所有$k \ge 0$有$\gamma\big( (4Q)^k m_0 \big) \ge 64 \cdot 2^{2^k}$。半径$(4Q)^k m_0$只按$2^k$的幂增长。所以对充分大的$n$，有$\gamma(n) \ge 2^{c n^\alpha}$，其中$c > 0$和$\alpha = \log 2 / \log(4Q)$是某些常数。这大于$n$的任意幂。
:::

::: solution exr:flr-shares
@alg:flr-ball-growth的程序给出了这些数值。在每个球中，三个元素$t$、$t^{-1}$和$a$分得相同的份额。

| $n$ | $\lvert B_n \rvert$ | 份额 | | $n$ | $\lvert B_n \rvert$ | 份额 | |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $0$ | $1$ | $2$ | | $7$ | $278$ | $\frac{78}{139}$ | $0.5612$ |
| $1$ | $4$ | $1$ | | $8$ | $490$ | $\frac{134}{245}$ | $0.5469$ |
| $2$ | $10$ | $\frac45$ | $0.8000$ | $9$ | $850$ | $\frac{226}{425}$ | $0.5318$ |
| $3$ | $22$ | $\frac{8}{11}$ | $0.7273$ | $10$ | $1457$ | $\frac{762}{1457}$ | $0.5230$ |
| $4$ | $44$ | $\frac{7}{11}$ | $0.6364$ | $11$ | $2474$ | $\frac{636}{1237}$ | $0.5141$ |
| $5$ | $84$ | $\frac{13}{21}$ | $0.6190$ | $12$ | $4167$ | $\frac{2114}{4167}$ | $0.5073$ |
| $6$ | $155$ | $\frac{18}{31}$ | $0.5806$ | | | | |

份额下降得很慢。由@exr:flr-lamplighter，三个份额不可能都趋于$0$；而它们在这里相等，所以我们预期极限为正。该表格不能证明这一点。
:::

::: solution exr:flr-lean
```lean
import Mathlib.Data.Int.Interval
import Mathlib.Data.Finset.SymmDiff
import Mathlib.Algebra.Order.Ring.Rat
import Mathlib.Tactic

open scoped symmDiff

theorem share_interval (n : ℕ) (hn : 1 ≤ n) :
    ((((Finset.Ico (0 : ℤ) n).image (· + 1)) ∆ Finset.Ico (0 : ℤ) n).card : ℚ)
      / (Finset.Ico (0 : ℤ) n).card = 2 / n := by
  have h : ((Finset.Ico (0 : ℤ) n).image (· + 1)) ∆ Finset.Ico (0 : ℤ) n
      = {0, (n : ℤ)} := by
    ext x
    simp only [Finset.mem_symmDiff, Finset.mem_image, Finset.mem_Ico,
      Finset.mem_insert, Finset.mem_singleton]
    constructor
    · rintro (⟨⟨y, hy, rfl⟩, h⟩ | ⟨h, h'⟩)
      · omega
      · by_contra hx
        exact h' ⟨x - 1, by omega, by omega⟩
    · rintro (rfl | rfl)
      · exact Or.inr ⟨by omega, by rintro ⟨y, hy, h⟩; omega⟩
      · exact Or.inl ⟨⟨n - 1, by omega, by omega⟩, by omega⟩
  have h0 : (0 : ℤ) ≠ n := by omega
  rw [h, Finset.card_pair h0, Int.card_Ico]
  simp
```
集合$(F + 1) \triangle F$是$\{0, n\}$：点$0$离开，点$n$进入。该代码已使用 Lean 4.36.0 和 Mathlib 验证。
:::
