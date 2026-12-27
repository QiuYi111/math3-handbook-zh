---
title: 练习
---

::: exercise exr:ms-axioms-practice {level=1}
判断下列函数中哪些是度量。对每个不是度量的函数，指出它不满足哪一条规则，并给出不满足该规则的点。

1. $d(x, y) = |x^3 - y^3|$在$\mathbb{R}$上。
2. $d(x, y) = |x - 2y|$在$\mathbb{R}$上。
3. $d(x, y) = \sqrt{|x - y|}$在$\mathbb{R}$上。
4. $d(x, y) = |x_1 - y_1|$在$\mathbb{R}^2$上。
5. $d(x, y) = |\log(x / y)|$ 在正实数上。
:::

::: exercise exr:ms-sequence-distances {level=1}
设$x_k = 2^{1-k}$和$z_k = (-1)^{k+1} 2^{1-k}$对于$k \ge 1$，因此得$x = (1, \tfrac12, \tfrac14, \dots)$和$z = (1, -\tfrac12, \tfrac14, \dots)$。

1. 计算 $d_1(x, 0)$、$d_2(x, 0)$ 和 $d_\infty(x, 0)$，其中 $0$ 是零序列。
2. 计算 $d_1(x, z)$、$d_2(x, z)$ 和 $d_\infty(x, z)$。
3. 判断序列$1/k$、$(-1)^k$和$1/k^2$分别属于空间$\ell^1$、$\ell^2$和$\ell^\infty$中的哪些。
:::

::: exercise exr:ms-hamming-practice {level=1}
1. 计算 $d_H(\mathtt{1100110}, \mathtt{1010101})$ 和 $d_H(\mathtt{GATTACA}, \mathtt{GACTATA})$。
2. 列出$\{0, 1\}^3$中与$\mathtt{101}$距离恰好为2的所有词。
3. 有多少个$\{0, 1\}^4$位于以$\mathtt{0000}$为中心、半径为2的闭球内？
4. 对$\{0, 1\}^n$中的词$u$和$v$，令$u \oplus v$为这样的词：当且仅当$u$和$v$在该位置不同时，该位置为1。证明$d_H(u, v)$等于$u \oplus v$中1的个数。
:::

::: exercise exr:ms-p-adic-practice {level=1}
1. 计算 $|\tfrac{3}{40}|_p$ 对于 $p = 2$、$3$、$5$ 和 $7$ 的值，并验证这四个数与 $|\tfrac{3}{40}|$ 的乘积为 1。
2. 计算 $|2^{10} - 1|_2$、$|2^{10} - 1|_3$ 和 $|2^{10} - 1|_{11}$。
3. 列出满足$0 \le x \le 100$和$|x - 1|_5 \le \tfrac{1}{25}$的整数$x$。
4. 证明对每个整数 $n$ 和每个素数 $p$，都有 $|n|_p \le 1$。
:::

::: exercise exr:ms-truncated-metric {level=2}
设$(X, d)$为一个度量空间。

1. 证明 $d'(x, y) = \min(d(x, y), 1)$ 是 $X$ 上的一个度量。
2. 证明$d''(x, y) = d(x, y) / (1 + d(x, y))$是$X$上的度量。利用$t \mapsto t/(1 + t)$在$[0, \infty)$上递增，并证明$\frac{a + b}{1 + a + b} \le \frac{a}{1 + a} + \frac{b}{1 + b}$对$a, b \ge 0$成立。
3. 证明$X$在$d'$和$d''$下有界。证明对每个半径$r \le 1$，$d'$与$d$有相同的开球，并把$d''$中半径为$r < 1$的每个球写成$d$中的一个球。
4. 对$X = \mathbb{R}$，证明$d$和$d'$不能像@eq:ms-comparable中那样
:::

::: exercise exr:ms-quadrilateral {level=2}
设$(X, d)$为一个度量空间。

1. 证明：对$X$中的所有$x$、$x'$、$y$和$y'$，$|d(x, y) - d(x', y')| \le d(x, x') + d(y, y')$成立。
2. 用对$n$的数学归纳法证明多边形不等式$d(x_0, x_n) \le d(x_0, x_1) + d(x_1, x_2) + \dots + d(x_{n-1}, x_n)$。
3. 由第一部分推导出@prop:ms-reverse-triangle。
:::

::: exercise exr:ms-ball-diameters {level=2}
1. 在平面上，计算以原点为中心的三个闭单位球$d_1$、$d_2$和$d_\infty$在三种度量下的直径。将九个数值填入一个表格中。
2. 证明在每个度量空间中$\operatorname{diam} \overline{B}(x, r) \le 2r$。
3. 证明闭球$\overline{B}(0, r)$在$\ell^\infty$中的直径恰好为$2r$，并给出一个度量空间及其半径为1的闭球，该闭球的直径为0。
:::

::: exercise exr:ms-railway {level=2}
设$P$为平面的原点，$\lVert x \rVert$为欧几里得长度。当$d(x, y) = \lVert x - y \rVert$、$x$和$y$共线时，令$P$；否则令$d(x, y) = \lVert x \rVert + \lVert y \rVert$。

1. 证明对所有$\lVert x - y \rVert \le d(x, y) \le \lVert x \rVert + \lVert y \rVert$，$x$和$y$成立。
2. 证明$d$是一个度量。在三角不等式$d(x, z) \le d(x, y) + d(y, z)$中，先考虑$P$、$x$和$z$共线的情况，再考虑它们不共线的情况。
3. 设 $x \ne P$。描述以 $r \le \lVert x \rVert$ 和 $r > \lVert x \rVert$ 为中心的球 $B(x, r)$，并描述以 $B(P, r)$ 为中心的球。
:::

::: exercise exr:ms-chord-arc {level=2}
设$u$和$w$是单位球面$S^2$上的两点，设$\theta = d(u, w)$为它们的大圆距离。

1. 证明 $\lVert u - w \rVert = 2 \sin(\theta / 2)$，其中 $\lVert u - w \rVert$ 是弦的长度。
2. 由此推出$\tfrac{2}{\pi}\, \theta \le \lVert u - w \rVert \le \theta$，从而说明$S^2$上的两个度量可以像@eq:ms-comparable中那样按可比因子比较。
3. 在两种度量下，计算$S^2$的直径。
:::

::: exercise exr:ms-isometry-practice {level=2}
1. 证明：对离散度量，集合上每个到自身的双射都是等距映射。
2. 证明：每一个有限度量空间到自身的等距嵌入都是满射。
3. 证明：$\{0, 1\}^n$ 中交换位置的映射，以及在固定位置集合上翻转比特的映射，对于汉明距离而言是等距变换。找出由这些映射及其复合构成的 $\{0, 1\}^2$ 的 8 个等距变换。
:::

::: exercise exr:ms-edit-compute {level=2 compute=true}
使用 Go 包 `examples/N3/editdist`，或编写自己的程序，完成以下任务。

1. 计算 $d_E(\mathtt{intention}, \mathtt{execution})$ 和 $d_E(\mathtt{sunday}, \mathtt{saturday})$。
2. 扩展程序，使其还能返回最短的编辑列表。从$D(m, n)$开始，每次回溯到使递归式@eq:ms-edit-recursion取最小值的节点，并记录每一步的编辑。为第1部分的两对字符串输出对应的编辑列表。
3. 将程序修改为每次只保留表格中的两行，从而使用与$n$成正比的内存。为什么这个版本不会直接给出第二部分的列表？
:::

::: exercise exr:ms-hamming-lean {level=2 lean=true}
在 Mathlib 中，`hammingDist x y`是两个函数`x y : ι → β`在有限类型`ι`上的汉明距离；长度为$n$、字母表为$\{0, 1\}$的词是一个函数`Fin n → Bool`。用 Lean 证明这些词的汉明距离满足三角不等式和对称性，并证明$d_H(u, u) = 0$。
:::

::: lean exr:ms-hamming-lean
:::

::: exercise exr:ms-lp-spaces {level=3}
设$1 < p < \infty$，令$q$满足$\tfrac1p + \tfrac1q = 1$。对实数序列$x$，令$\lVert x \rVert_p = (\sum_k |x_k|^p)^{1/p}$，并令$\ell^p$为满足$\lVert x \rVert_p$有限的序列组成的集合。

1. 证明$ab \le \frac{a^p}{p} + \frac{b^q}{q}$对$a, b \ge 0$成立（杨不等式）。一种方法：固定$b > 0$，把右边减左边看作关于$a$的函数并求其最小值。
2. 证明$\sum_k |x_k y_k| \le \lVert x \rVert_p \lVert y \rVert_q$对$x \in \ell^p$和$y \in \ell^q$成立（Hölder不等式）。将其化为$\lVert x \rVert_p = \lVert y \rVert_q = 1$的情形，并对每一项应用第1部分。
3. 证明$\lVert x + y \rVert_p \le \lVert x \rVert_p + \lVert y \rVert_p$对$x, y \in \ell^p$成立（闵可夫斯基不等式）。写出$|x_k + y_k|^p \le |x_k|\, |x_k + y_k|^{p-1} + |y_k|\, |x_k + y_k|^{p-1}$，对$k \le N$求和，并对这些有限和应用第2部分。
4. 可得$d_p(x, y) = \lVert x - y \rVert_p$是$\ell^p$上的一个度量。结合$\ell^1$和$\ell^\infty$，对每个$1 \le p \le \infty$都构成一个度量空间$\ell^p$。
5. 证明：当$1 \le p \le r \le \infty$时，有$\ell^p \subseteq \ell^r$和$\lVert x \rVert_r \le \lVert x \rVert_p$。从$\lVert x \rVert_p = 1$开始，此时对每个$k$都有$|x_k| \le 1$。
:::

::: exercise exr:ms-sequence-ultrametric {level=3}
设$\Omega$为所有序列$x = (x_1, x_2, \dots)$组成的集合，其中每个$x_k$等于0或1。对$x \ne y$，令$d(x, y) = 2^{-m}$，其中$m$是使$x_k \ne y_k$成立的最小$k$；并令$d(x, x) = 0$。

1. 证明$d$是$\Omega$上的超度量，满足$d(x, y) \le \tfrac12$。
2. 设$m \ge 1$。证明闭球$\overline{B}(x, 2^{-m})$由前$m - 1$项与$x$相同的序列组成。证明它是两个不相交、半径为$2^{-m-1}$的闭球的并，并像@fig:ms-p-adic-tree那样把这些球画成二叉树。
3. 设 $f(x) = \sum_k 2x_k / 3^k$。证明当 $d(x, y) = 2^{-m}$ 时，有 $3^{-m} \le |f(x) - f(y)| \le 3^{1-m}$。推得 $f$ 是单射的。
4. 证明$\ell^\infty$在$\Omega$上的子空间度量是离散度量。
:::

::: exercise exr:ms-indel-distance {level=3}
对于字符串$s$和$t$，设$L(s, t)$为最长公共子序列的长度。这是一个字母依次出现在$s$中（不一定相邻）且也依次出现在$t$中的字符串。设$d_{ID}(s, t)$为将$s$通过插入和删除操作（不进行替换）变为$t$所需的最少次数。

1. 证明$d_{ID}(s, t) = m + n - 2 L(s, t)$，其中$m$和$n$分别是$s$和$t$的长度。
2. 证明 $d_{ID}$ 是 $\Sigma^*$ 上的一个度量。
3. 证明$d_E \le d_{ID} \le 2\, d_E$，并找出具有$d_{ID} = 2\, d_E \ne 0$的字符串。
4. 写出对应于@eq:ms-edit-recursion的$d_{ID}$的递推关系，并计算$d_{ID}(\mathtt{flaw}, \mathtt{lawn})$。
:::

::: exercise exr:ms-hamming-perfect {level=3}
对$\{0, 1\}^7$中的词$x = x_1 x_2 \dots x_7$，计算以下三个比特
$$ s_1 = x_1 + x_3 + x_5 + x_7 , \quad s_2 = x_2 + x_3 + x_6 + x_7 , \quad s_3 = x_4 + x_5 + x_6 + x_7 , $$
每项都对 2 取模。$i$出现在$s_j$中，当且仅当$i$的取值为$2^{j-1}$的那个二进制位是 1。设$C$为满足$s_1 = s_2 = s_3 = 0$的所有词组成的集合。

1. 证明$C$有16个词：比特$x_3$、$x_5$、$x_6$和$x_7$可以自由选择，它们决定了其余部分。
2. 设$\oplus$如@exr:ms-hamming-practice中所述，证明当$c, c' \in C$时，$c \oplus c'$属于$C$。由此推出$C$的最小距离等于非零码字中 1 的最少个数。
3. 证明$C$中不存在恰有一个 1 或恰有两个 1 的词，并找出一个含三个 1 的码字。所以最小距离是 3。
4. 证明$C$在$e = 1$时达到@thm:ms-packing-bound的覆盖界，从而$\{0, 1\}^7$中每个词都恰好与一个码字距离为 1。
5. 证明：若码字在位置$i$处有一位被翻转，则收到的词满足$s_1 + 2s_2 + 4s_3 = i$。纠正收到的词$\mathtt{1111010}$。
:::

::: exercise exr:ms-kuratowski {level=4 source=kuratowski1935}
设$(X, d)$为一个度量空间，固定一点$a \in X$。对每个$x \in X$，定义函数$f_x \colon X \to \mathbb{R}$为$f_x(z) = d(z, x) - d(z, a)$。

1. 证明 $|f_x(z)| \le d(x, a)$ 对每个 $z$ 成立，因此得 $f_x \in B(X)$。
2. 证明 $d_\infty(f_x, f_y) = d(x, y)$ 对所有 $x, y \in X$ 成立。对于下界，取 $z = y$。
3. 由此得出，$x \mapsto f_x$是$X$到赋予了一致距离的$B(X)$中的等距嵌入。
4. 当$X$有界时，较简单的映射$x \mapsto d(\cdot, x)$也是$X$在$B(X)$中的等距嵌入。
5. 推导出每个具有$n$个点的度量空间与$\mathbb{R}^n$中的度量$d_\infty$所定义的子空间是等距的。
:::

::: exercise exr:ms-ostrowski {level=4 source=ostrowski1916}
一个绝对值$\mathbb{Q}$是定义在$\mathbb{Q}$到$[0, \infty)$上的函数$x \mapsto \lVert x \rVert$，满足$\lVert x \rVert = 0$仅对$x = 0$、$\lVert xy \rVert = \lVert x \rVert \lVert y \rVert$和$\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$成立。平凡绝对值在每个$x \ne 0$处取值为1。证明：每一个非平凡绝对值都是$|x|^\alpha$与$0 < \alpha \le 1$，或$|x|_p^\alpha$，其中$p$为素数，且存在某个$\alpha > 0$。

1. 证明对每个整数 $n \ge 1$，都有 $\lVert 1 \rVert = \lVert -1 \rVert = 1$ 和 $\lVert n \rVert \le n$。推得绝对值由其在整数 $n \ge 2$ 处的取值唯一确定。
2. 设$m, n \ge 2$为整数。将$m^k$以$n$为底写出，并证明$\lVert m \rVert^k \le (1 + k \log m / \log n)\, n \max(1, \lVert n \rVert)^{k \log m / \log n}$。取$k$次方根，并令$k \to \infty$趋于$\lVert m \rVert \le \max(1, \lVert n \rVert)^{\log m / \log n}$。
3. 假设 $\lVert n_0 \rVert > 1$ 对某个整数 $n_0$ 成立。证明对每个 $n \ge 2$ 都有 $\lVert n \rVert > 1$，然后证明 $\lVert n \rVert^{1/\log n}$ 与 $n$ 无关。得出 $\lVert x \rVert = |x|^\alpha$，并从 $\lVert 2 \rVert \le 2$ 推出 $\alpha \le 1$。
4. 假设对每个整数$n$都有$\lVert n \rVert \le 1$。用二项式定理展开$(x + y)^k$，证明$\lVert x + y \rVert \le \max(\lVert x \rVert, \lVert y \rVert)$。证明：满足$\lVert n \rVert < 1$的整数$n$恰好是某个素数$p$的倍数，并由此推出满足$\lVert p \rVert = p^{-\alpha}$的$\lVert x \rVert = |x|_p^\alpha$。
:::
