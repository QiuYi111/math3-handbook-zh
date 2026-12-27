---
title: 答案与解法
---

## 自我检查

::: answer chk:vcu-opening
1. 上界是$2M e^{-2Nt^2}$。当$N = 1{,}000$且$t = 0.05$时，它是$2M e^{-5} = 0.01348 M$；当$M \le 74$时，它小于$1$。
2. 对每个$A$，都存在一个概率为$1$的事件，在该事件上$P_N(A) \to P(A)$。当$A$不可数多时，这些事件的公共部分可能是空集。即使只有可数多个集合，收敛也不必是一致的。
3. 当$\emptyset$和$S$时，误差为$0$；当$\{0\}$和$\{1\}$时，误差为$\lvert \frac kN - \frac12 \rvert$。因此上确界是$\lvert \frac kN - \frac12 \rvert$。
:::

::: answer chk:vcu-symmetrization
1. 上确界是$\frac12 \lvert \varepsilon_1 + \varepsilon_2 \rvert$。它等于$1$或$0$，两者各以概率$\frac12$出现，因此$R_2(\mathcal{F}) = \frac12$。
2. 对$\mathcal{F} \cup \{0\}$取上确界，等于$0$和$\sup_f \frac1N \sum_i \varepsilon_i f(X_i)$中较大的那一个，而两者都不超过$\sup_f \lvert \frac1N \sum_i \varepsilon_i f(X_i) \rvert$。
3. 以概率$1$，这些点互不相同。最优集合恰好由满足$\varepsilon_i = 1$的点组成，上确界就是这些点的占比。其均值为$\frac12$。
:::

::: answer chk:vcu-dimension
1. 对半直线，$\Pi(N) = N + 1$。对区间，非空子集由它的第一个点和最后一个点决定，所以$\Pi(N) = \frac{N(N+1)}{2} + 1$。重复的点不会再增加。
2. 若一个集合能被$\mathcal{A}$打碎，它也能被$\mathcal{B}$打碎。因此$\mathcal{A}$的维数不超过$\mathcal{B}$的维数。
3. $\lvert x - c \rvert^2 < r^2$等价于$-\lvert x \rvert^2 + 2 \langle c, x \rangle + r^2 - \lvert c \rvert^2 > 0$。这些函数都在$1$、$x_1$、$x_2$和$\lvert x \rvert^2$的张成空间中，因此维数不超过$4$。真实值是$3$（@exr:vcu-discs）。
:::

::: answer chk:vcu-sauer
1. 当$d = 3$时，界为$176 < 200$；当$d = 4$时，界为$386$。所以$d \ge 4$。
2. 它们是$\emptyset$和$\{1\}, \ldots, \{7\}$。这个集合类能打碎$\emptyset$以及每个单元素集合，但不能打碎任何二元集。这些共是$8$个集合，所以@lem:vcu-pajor取等号成立。
3. $\Pi(6) = 63$是可能的，因为$\sum_{k \le 5} \binom 6k = 63$，并且所有至多含$5$个点的集合组成的类取到这个值。当$N = 7$时，界为$128 - 7 - 1 = 120$，所以$127$是不可能的。
:::

::: answer chk:vcu-uniform
1. 这一步是：把$\mathcal{A}$上的上确界变成有限集合$T$上向量的最大值。这一类本身可以是无限的。
2. $\log 2 + 10 \log(e \cdot 10^5) = 125.8$，因此界是$2 \sqrt{2 \cdot 125.8/10^6} = 0.032$。
3. 都不是。维数是无穷大，所以不存在对所有概率律都成立的速率。但该定理对单个概率律没有说明。
:::

::: answer chk:vcu-covering
1. 分布函数的值之间至少相差$\frac14$，所以可以取$0, \frac14, \ldots, 1$。这个数是$5$。
2. 两个不同的集合距离至少为$1/\sqrt n$，因此个数是$2^n$。这个界至少为$(2 \sqrt n)^{7n}$。
3. 对所有的对使用并集界。一个无限的填充会包含有限的填充，其$k$超过这个界。
:::

::: answer chk:vcu-functions
1. 左边是$\mathbb{E} \sup_t \varepsilon_1 \lvert t \rvert = \mathbb{E} \, \varepsilon_1 = 0$。右边是$\mathbb{E} \sup_t \varepsilon_1 t = 1$。
2. 上确界是一个和：$R_N(\mathcal{F}) \le \frac{BR}{\sqrt N} + b_0 \, \mathbb{E} \big\lvert \frac1N \sum_i \varepsilon_i \big\rvert \le \frac{BR + b_0}{\sqrt N}$，其中$\lvert X_1 \rvert \le R$几乎必然成立。
3. 满足$Y_i \langle w, X_i \rangle < \gamma$的点的个数只会变少，但右边趋于$\infty$。当$\gamma \le 2/\sqrt N$时，这个界什么也说明不了。
:::

::: answer chk:vcu-learning
1. 这些向量取值的集合最多有$M$个元素，每个向量的长度不超过$\sqrt N$。如@eq:vcu-one-sided所示，$R_N(\mathcal{F}) \le \sqrt{2 \log M/N}$，因此界是$2 \sqrt{2 \log M / N}$。
2. 集合$\{X_1, \ldots, X_N\}$在样本上没有误差。对于新点，它以概率$0$输出$1$，所以它的错误概率是$1$。
3. 取点$\varepsilon, 2\varepsilon, \ldots, \lfloor 1/\varepsilon \rfloor \varepsilon$。区间$[a, b]$满足$b - a \ge \varepsilon$时，包含满足$j \ge 1$且使$j \varepsilon \ge a$最小的那个倍数。当$a > 0$时，有$a + \varepsilon \le b$；当$a = 0$时，有$\varepsilon \le b$。
:::

::: answer chk:vcu-computing
1. 当$k = 0, 1, 2, 3$时，$\Pi(k) = 2^k$；此时$d = 3$，$s = 8$。
2. $\frac{i+1}{3} - x$的值为$0.133$、$0.167$和$0.1$，而$x - \frac i3$的值为$0.2$、$0.167$和$0.233$。结果是$0.233$。
3. $3 \sqrt{2 \log 40/10{,}000} = 0.081$.
:::

## 练习题

::: solution exr:vcu-unit-intervals
维数是$2$。对$\{0, \frac12\}$，数$a = 5, -1, \frac14, 0$分出$\emptyset$、$\{0\}$、$\{\frac12\}$和两个点。对$x < y < z$，包含$x$和$z$的区间还包含$y$，所以从不打散三个点。
:::

::: solution exr:vcu-seven
被打散的集合有$d$个点，需要$2^d$个不同的集合，并且$2^3 > 7$。这七个集合$\{1, \ldots, j\}$（$j = 0, \ldots, 6$）打散$\{1\}$。它们不打散任何一对$x < y$，因为没有成员包含$y$而不包含$x$。所以维数是$1$。
:::

::: solution exr:vcu-three-points
除$\{1, 3\}$外的所有子集，所以有$7$个子集。这个类打散$\emptyset$，包括三个单点集和三个二元集，也打散$\{1, 3\}$：迹$\emptyset$、$\{1\}$、$\{3\}$和$\{1, 3\}$分别来自$\emptyset$、$\{1\}$、$\{3\}$和$\{1, 2, 3\}$。它不打散$\{1, 2, 3\}$。所以它打散$7$个集合，引理以等号成立。
:::

::: solution exr:vcu-one-function
1. $\mathbb{E} \, \frac1N \sum_i \varepsilon_i f(X_i) = 0$，因为符号与样本无关，均值为$0$。
2. 上确界是$0$和$\frac12(\varepsilon_1 + \varepsilon_2)$中的较大者。它以概率$\frac14$等于$1$，否则等于$0$。所以$R_2 = \frac14$。
:::

::: solution exr:vcu-pajor
对$\mathcal{A} = \emptyset$无需证明。若$F = \emptyset$且$\mathcal{A} = \{\emptyset\}$，则$\mathcal{A}$打散一个集合$\emptyset$。现在设$F$至少包含一个点$x$，并设引理对$F' = F \setminus \{x\}$成立。设$\mathcal{A}_0$是不含$x$的成员组成的类，设$\mathcal{A}_1$是由成员$A$去掉$x$后得到的集合$A \setminus \{x\}$组成的类。两者都是$F'$的子集类，且$\lvert \mathcal{A} \rvert = \lvert \mathcal{A}_0 \rvert + \lvert \mathcal{A}_1 \rvert$。设$\mathcal{S}_0$和$\mathcal{S}_1$分别为它们所打散的$F'$的子集组成的类。由假设$\lvert \mathcal{A} \rvert \le \lvert \mathcal{S}_0 \rvert + \lvert \mathcal{S}_1 \rvert = \lvert \mathcal{S}_0 \cup \mathcal{S}_1 \rvert + \lvert \mathcal{S}_0 \cap \mathcal{S}_1 \rvert$。

对每个 $B \in \mathcal{S}_0 \cup \mathcal{S}_1$，由于 $x \notin B$，$\mathcal{A}$ 都能打散它。若 $B \in \mathcal{S}_0 \cap \mathcal{S}_1$，那么 $B \cup \{x\}$ 也能被打散。具体来说，不含 $x$ 的子集由 $\mathcal{A}_0$ 给出，含 $x$ 的子集则由 $\mathcal{A}_1$ 给出。上面数出的两类被打散的集合中，第一类不含 $x$，第二类含有这个点，因此两类不会重复计数。于是 $\mathcal{A}$ 至少能打散 $\lvert \mathcal{A} \rvert$ 个集合。
:::

::: solution exr:vcu-powers
1. $\binom Nd = \prod_{j=0}^{d-1} \frac{N - j}{d - j}$，且对$0 \le j < d$有$\frac{N-j}{d-j} \ge \frac Nd$，因为$d(N - j) - N(d - j) = j(N - d) \ge 0$。上界是@eq:vcu-binomial。
2. 给取值于$\{0, 1, \ldots, N\}$的列表$(a_1, \ldots, a_d)$赋予它的各取值去掉$0$后的集合。最多有$d$个点的每个$\{1, \ldots, N\}$的子集，都是某个这样的列表的取值集合。这样的列表共有$(N + 1)^d$个。对$d = 0$，两边都等于$1$。
:::

::: solution exr:vcu-discs
*下界。* 取三边长为$1$的三角形的三个角点。角点附近的小圆盘只包含这个角点，远处的小圆盘什么都不包含，大圆盘包含全部三个角点。以$0.6$为半径、圆心在一条边中点的圆盘包含这条边的两个端点。第三个角点到此处的距离是$\frac{\sqrt3}{2} > 0.6$。

*上界。* 设$x_1, \ldots, x_4$是四个不同的点。条件$\sum_i v_i = 0$和$\sum_i v_i x_i = 0$是关于$v \in \mathbb{R}^4$的三个线性方程，因此有解$v \ne 0$。改变符号可使$\sum_i v_i \lvert x_i \rvert^2 \ge 0$。假设一个圆盘分出的点是满足$v_i > 0$的那些点，并令$f(x) = r^2 - \lvert x - c \rvert^2$。则$f(x_i) > 0$当且仅当$v_i > 0$。所以$\sum_i v_i f(x_i)$的所有项都至少为$0$，且有一项为正，因为$\sum_i v_i = 0$和$v \ne 0$。但$\sum_i v_i f(x_i) = -\sum_i v_i \lvert x_i \rvert^2 \le 0$。所以四个点不会被打散。
:::

::: solution exr:vcu-complement
1. 若$B = A \cap F$，则$F \setminus B = A^c \cap F$。当$B$取遍$F$的所有子集时，$F \setminus B$也取遍所有子集。对增长函数：$\mathbf{1}_{A^c}(x_i) = 1 - \mathbf{1}_A(x_i)$，因此对任意一组点，两种向量的个数相等。
2. 它是$2$。对$x < y$，两条半直线分出$\emptyset$、$\{x\}$和$\{x, y\}$，而$(x, \infty)$分出$\{y\}$。对三个点$x < y < z$，没有一条半直线能分出$\{x, z\}$。
:::

::: solution exr:vcu-tail
把$Z$写成点$x_1, \ldots, x_N$的函数$h$。由上确界法则，$h$是可数类上的上确界，因此可测。若只有$x_k$改变，则对每个$f \in \mathcal{F}$，$P_N f$的改变量为$\frac1N \lvert f(x_k) - f(x_k') \rvert \le \frac1N$，而$Pf$不变。所以$P_N f - Pf$及其绝对值的改变量至多为$\frac1N$，上确界也是如此。@prop:mart-azuma的第2部分取$c_k = \frac1N$时，有$\sum_k c_k^2 = \frac1N$，并以$e^{-Nt^2/2}$给出两边的界。
:::

::: solution exr:vcu-k-intervals
它是$2k$。取按递增顺序排列的$2k$个点，以及一个子集$B$。在$B$中两个相邻的块之间，有一个不在$B$中的点。所以$m$个块至少需要$2m - 1$个点，并且$m \le k$。每个块用一个区间，可以分出$B$。对$2k + 1$个点$x_1 < \cdots < x_{2k+1}$，取$B = \{x_1, x_3, \ldots, x_{2k+1}\}$。包含$B$中两个点的区间，也包含一个不在$B$中的点。所以需要$k + 1$个区间。
:::

::: solution exr:vcu-linear
*上界。* 设$x_1, \ldots, x_{k+1}$是$S$中的不同点。映射$f \mapsto (f(x_1), \ldots, f(x_{k+1}))$是线性的，所以它的像的维数至多为$k$。存在向量$v \ne 0$，使得对所有$f \in L$都有$\sum_i v_i f(x_i) = 0$。改变符号后，某个$v_i$为正。假设$\{f > 0\}$分出的点是满足$v_i > 0$的点。则对这些$i$$v_i f(x_i) > 0$。对其他的点，$v_i \le 0$且$f(x_i) \le 0$，所以$v_i f(x_i) \ge 0$。和就会为正。所以$k + 1$个点不会被打散。

*下界。* 对$k = 0$，该类只有一个成员$\emptyset$，维数为$0$。设$k \ge 1$。在对偶空间$L^*$中，考虑对$x \in S$的取值映射$\delta_x(f) = f(x)$。若对所有$x$都有$\delta_x(f) = 0$，则$f = 0$。所以$\delta_x$张成$L^*$，并且存在点$x_1, \ldots, x_k$，它们的取值映射构成$L^*$的一组基。于是$f \mapsto (f(x_1), \ldots, f(x_k))$是从$L$到$\mathbb{R}^k$的双射。对子集$B$，取$f$，使其在$B$上的取值为$1$，在其余点上的取值为$-1$。
:::

::: solution exr:vcu-radon
1. 条件$\sum_i v_i = 0$和$\sum_i v_i x_i = 0$是关于$v \in \mathbb{R}^{n+2}$的$n + 1$个线性方程。取一个解$v \ne 0$，令$I = \{i : v_i > 0\}$和$J = \{i : v_i \le 0\}$。两者都非空，且$\sigma = \sum_{i \in I} v_i = \sum_{i \in J} (-v_i) > 0$。点$\sum_{i \in I} \frac{v_i}{\sigma} x_i = \sum_{i \in J} \frac{-v_i}{\sigma} x_i$称为$y$，它同时位于两个凸包中。
2. 设半空间$H$分出的点是满足$i \in I$的$x_i$。则$H$是凸集并包含$y$。$H$的补集也是凸集，并且包含满足$i \in J$的$x_i$。所以它包含$y$，矛盾。
3. 对子集$B$，若$e_i \in B$则令$a_i = -1$，否则令$a_i = 1$。若$0 \in B$则令$b = 0$，否则令$b = -\frac12$。则$\langle a, 0 \rangle = 0 \le b$当且仅当$0 \in B$，并且$\langle a, e_i \rangle = a_i \le b$当且仅当$e_i \in B$。
:::

::: solution exr:vcu-sine
1. 对固定的$j$
$$ m x_j = 2^{-j} + \sum_{i<j} (1 - y_i) 2^{i-j} + (1 - y_j) + \sum_{i>j} (1 - y_i) 2^{i-j} . $$
最后一项是偶整数，所以不改变$\sin(\pi m x_j)$。设$\theta$是前两项的和。它至少为$2^{-j}$，至多为$2^{-j} + \sum_{i<j} 2^{i-j} = 2^{-j} + 1 - 2^{1-j} = 1 - 2^{-j}$。所以$0 < \theta < 1$且$\sin(\pi\theta) > 0$。对$y_j = 1$，正弦值是$\sin(\pi\theta) > 0$。对$y_j = 0$，它是$\sin(\pi\theta + \pi) < 0$。
2. $m = 1 + 2 + 4 + 8 = 15$。这些数$m x_j$是$7.5$、$3.75$和$1.875$。每个都小于一个偶数，且与它相差不到$1$，所以这三个正弦值为负。
:::

::: solution exr:vcu-lower
1. 这个类分出满足$\frac{N_j}{N} > \frac1d$的点的集合。对这样的$A$，数$P_N(A) - P(A)$是正项$\frac{N_j}{N} - \frac1d$的和。所有项的和为$0$，所以正项之和等于绝对值和的一半。
2. 对$\lvert Y \rvert^{2/3} \cdot \lvert Y \rvert^{4/3}$取指数$\frac32$和$3$应用赫尔德不等式（@thm:lsp-holder），得到$\mathbb{E} Y^2 \le (\mathbb{E} \lvert Y \rvert)^{2/3} (\mathbb{E} Y^4)^{1/3}$。两边取$\frac32$次幂。这里$\mathbb{E} Y^2 > 0$。对四阶矩，令$p = \frac1d$，则$Y$是$N$个独立的中心化变量$\xi_i$的和，它们取值$1 - p$和$-p$。令$\sigma^2 = \mathbb{E} Y^2 = Np(1 - p)$。在$\mathbb{E}(\sum_i \xi_i)^4$中只剩成对的项，所以$\mathbb{E} Y^4 \le N \, \mathbb{E} \xi_1^4 + 3 (N \, \mathbb{E} \xi_1^2)^2 \le \sigma^2 + 3 \sigma^4$，因为$\lvert \xi_i \rvert \le 1$。由于$p \le \frac12$和$Np \ge 1$，有$\sigma^2 \ge \frac12$。所以$\sigma^2 \le 2 \sigma^4$且$\mathbb{E} Y^4 \le 5 \sigma^4$。
3. 由$\mathbb{E} \lvert Y \rvert \ge \sigma^3/(\sqrt5 \, \sigma^2) = \sigma/\sqrt5 \ge \sqrt{N/(10d)}$的第2部分，由于$\sigma^2 \ge \frac{N}{2d}$。所有$N_j$具有相同的分布。所以第1部分中的均值至少为$\frac12 \cdot d \cdot \frac1N \sqrt{\frac{N}{10d}} = \frac{1}{2\sqrt{10}} \sqrt{\frac dN}$。
4. 集合类$\{\emptyset, S\}$打散每个单点集，所以它的维数是$1$。对$\emptyset$和$S$的误差都是$0$。
:::

::: solution exr:vcu-net
1. 样本遗漏一个集合$A \in \mathcal{A}$，其中包含$P(A) \ge \varepsilon$。根据规则，在每个点上都有$C_k \in \mathcal{C}$个包含$\mathbf{1}_{C_k} \to \mathbf{1}_A$的集合。然后$P(C_k) \to P(A) > \frac\varepsilon2$，当$k$足够大时，集合$C_k$与$A$在$N$个样本点上一致。因此$E_1$发生。这是一个事件，因为$\mathcal{C}$是可数的。
2. 设第一个样本固定且在$E_1$中。设$C$是样本遗漏、满足$q = P(C) > \frac\varepsilon2$的$\mathcal{C}$列表中的第一个集合。$C$中属于$X'$的点数的均值为$Nq$，方差至多为$Nq$。由切比雪夫不等式（@thm:chebyshev-inequality），该点数小于$\frac12 Nq$的概率至多为$\frac{4}{Nq} \le \frac{8}{N\varepsilon} \le \frac12$，因为$N\varepsilon \ge 80 \log 2 > 16$。否则，它至少为$\frac12 Nq \ge \frac14 \varepsilon N$，于是$E_2$发生。因此$\mathbb{P}(E_2) \ge \frac12 \mathbb{P}(E_1)$。
3. 交换不改变$2N$个点的分布。固定这些点，只考虑随机交换。对集合$C$，该事件只取决于$C$在$2N$个点上的模式，这样的模式至多有$\Pi(2N)$种。固定其中一种模式。若某一对的两个点都在$C$中，则$X$永不遗漏$C$。否则，令$h$为一对中恰有一个点在$C$中的对数。该事件要求$h \ge \varepsilon N/4$，并且第二个样本必须包含这$h$个点。这一事件的概率为$2^{-h} \le 2^{-\varepsilon N/4}$。对所有模式用并集界即得结论。
4. 由第2部分、第3部分以及@eq:vcu-sauer得$\mathbb{P}(E_1) \le 2 \, (2eN/d)^d \, 2^{-\varepsilon N/4}$。若$4 \, (2eN/d)^d \le 2^{\varepsilon N/4}$，则此式至多为$\frac12$。由于$4^{1/d} \le 4$，只需$\log \frac{8eN}{d} \le \frac{\log 2}{4} \cdot \frac{\varepsilon N}{d}$。令$u = \varepsilon N/d$，$\ell = \log \frac2\varepsilon \ge \log 2$，则$u \ge 80 \ell$，且$\log \frac{8eN}{d} = \log(4e) + \log u + \ell$。差$\frac{\log 2}{4} u - \log u$在$u \ge 6$时递增。因此只需考虑$u = 80 \ell$的情形，即$\log(4e) + \log 80 + \log \ell + \ell \le 20 \ell \log 2$。当$\ell = \log 2$时，左边为$7.09$，右边为$9.61$。当$\ell$更大时，左边的导数至多为$1 + \frac{1}{\log 2} < 2.5$，右边的导数为$20 \log 2 > 13$。
:::

::: solution exr:vcu-haussler
1. 对$m$用归纳法。当$m = 0$时，只有一个向量，没有边。设$m \ge 1$。设$V_0$和$V_1$分别为满足$(u, 0) \in V$和$(u, 1) \in V$的$u \in \{0, 1\}^{m-1}$的集合。则$\lvert V \rvert = \lvert V_0 \cup V_1 \rvert + \lvert V_0 \cap V_1 \rvert$。最后一位上的边是那些$u \in V_0 \cap V_1$。其余的边是$V_0$或$V_1$中的边。它们都是$V_0 \cup V_1$的边，而同时属于两者的边是$V_0 \cap V_1$的边。类$V_0 \cup V_1$的维数至多为$d$。若$V_0 \cap V_1$非空且能打散$B$，则$V$能打散$B \cup \{m\}$，故其维数至多为$d - 1$。由归纳假设，$V$至多有
$$ d \, \lvert V_0 \cup V_1 \rvert + (d - 1) \lvert V_0 \cap V_1 \rvert + \lvert V_0 \cap V_1 \rvert = d \, \lvert V \rvert $$
边。
2. 对$z > 0$，设$V_z = \{v : w(v) \ge z\}$。端点为$v, v'$的边权为$\min(w(v), w(v')) = \int_0^\infty \mathbf{1}_{v, v' \in V_z} \, dz$。由第1部分，对集合$V_z$求和，所有边的总和至多为$\int_0^\infty d \, \lvert V_z \rvert \, dz = d \sum_v w(v)$。
3. 前$s - 1$个点把指标$1, \ldots, k$分成若干组，每组具有相同的向量，至多有$\Pi(s - 1)$组。最后一个点把一个有$b$个成员的组分成$b_1$个指标，其中$Y_s \in A_i$个属于该组，其余$b_2$个属于其他组。最后一位上的边若存在，其权为$\min(b_1, b_2) \ge b_1 b_2/b$；若不存在，则这个数为$0$。乘积$b_1 b_2$是该组中满足$Y_s \in A_i \mathbin{\triangle} A_j$的指标对$i < j$的个数。每一对的概率至少为$\varepsilon^2$。因此该组的平均权至少为$\frac1b \cdot \frac{b(b-1)}{2} \varepsilon^2 = \frac{\varepsilon^2}{2} (b - 1)$。各组之和至少为$\frac{\varepsilon^2}{2} (k - \Pi(s - 1))$。
4. 点$Y_1, \ldots, Y_s$地位相同，因此每条边的平均权重在各处都相同。由第2部分，总权重至多为$dk$。若$k \le \Pi(s - 1)$，则无需证明。设$k > \Pi(s - 1)$。则
$$ dk \ge s \cdot \frac{\varepsilon^2}{2} \big( k - \Pi(s - 1) \big) \ge 2d \, \big( k - \Pi(s - 1) \big) , $$
且$k \le 2 \Pi(s - 1)$。由于$d \le 4d - 1 \le s - 1 < 4d/\varepsilon^2$，由@eq:vcu-sauer得$k \le 2 (4e/\varepsilon^2)^d$。不存在$\log k$，因为样本不必一次分离所有对：新点只需平均而言分割许多组。
:::

::: solution exr:vcu-table
1. 测试`TestHalfPlaneTable`给出以下均值。上界为$2 \sqrt{2 \log(2c(N))/N}$。

| $N$ | 样本 | 平均值 | 界限 | 平均值乘以$\sqrt N$ |
| --- | --- | --- | --- | --- |
| $10$ | $1{,}000$ | $0.3734$ | $2.043$ | $1.18$ |
| $30$ | $500$ | $0.2251$ | $1.411$ | $1.23$ |
| $100$ | $200$ | $0.1231$ | $0.890$ | $1.23$ |
| $300$ | $50$ | $0.0716$ | $0.568$ | $1.24$ |
| $1{,}000$ | $20$ | $0.0425$ | $0.341$ | $1.34$ |

2. 不是。最后一列始终在$1.18$与$1.34$之间，最后一个均值的标准误差为$0.002$。上界乘以$\sqrt N$后，从第一行到最后一行增大为原来的$1.67$倍。第10章证明均值至多是$1/\sqrt N$的常数倍。
:::

::: solution exr:vcu-lean-line
对三个点，设$B$包含最小点和最大点。若$am \le b$、$aM \le b$且$m < y < M$，则$ay \le b$。

```lean
example :
    (∀ B ⊆ ({0, 1} : Finset ℝ), ∃ a b : ℝ, ∀ x ∈ ({0, 1} : Finset ℝ), x ∈ B ↔ a * x ≤ b) ∧
    ∀ F : Finset ℝ, F.card = 3 → ∃ B ⊆ F, ¬ ∃ a b : ℝ, ∀ x ∈ F, x ∈ B ↔ a * x ≤ b := by
  constructor
  · intro B _
    refine ⟨if (1 : ℝ) ∈ B then -1 else 1, if (0 : ℝ) ∈ B then 0 else -1 / 2, ?_⟩
    intro x hx
    simp only [Finset.mem_insert, Finset.mem_singleton] at hx
    rcases hx with rfl | rfl <;> split_ifs <;> simp [*] <;> norm_num
  · intro F hF
    have hne : F.Nonempty := Finset.card_pos.mp (by omega)
    have two : ({F.min' hne, F.max' hne} : Finset ℝ).card < F.card :=
      Finset.card_le_two.trans_lt (by omega)
    obtain ⟨y, hyF, hy⟩ := Finset.exists_mem_notMem_of_card_lt_card two
    simp only [Finset.mem_insert, Finset.mem_singleton, not_or] at hy
    have low : F.min' hne < y := lt_of_le_of_ne (F.min'_le y hyF) (Ne.symm hy.1)
    have high : y < F.max' hne := lt_of_le_of_ne (F.le_max' y hyF) hy.2
    refine ⟨{F.min' hne, F.max' hne}, ?_, ?_⟩
    · intro x hx
      simp only [Finset.mem_insert, Finset.mem_singleton] at hx
      rcases hx with rfl | rfl
      · exact F.min'_mem hne
      · exact F.max'_mem hne
    · rintro ⟨a, b, h⟩
      have hmin := (h _ (F.min'_mem hne)).1 (by simp)
      have hmax := (h _ (F.max'_mem hne)).1 (by simp)
      have out : ¬ a * y ≤ b := fun hle => by
        have := (h y hyF).2 hle
        simp [hy.1, hy.2] at this
      rcases le_total 0 a with ha | ha <;> nlinarith
```
:::
