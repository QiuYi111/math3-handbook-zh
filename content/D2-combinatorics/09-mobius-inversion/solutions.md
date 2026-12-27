---
title: 答案与解法
---

## 自我检测

::: answer chk:mob-posets
1. $360 = 2^3 \cdot 3^2 \cdot 5$，所以$D_{360} \cong C_3 \times C_2 \times C_1$，并且极大链的长度为$3 + 2 + 1 = 6$。每条极大链都按某种顺序乘以素数$2, 2, 2, 3, 3, 5$，因此共有$6!/(3! \, 2! \, 1!) = 60$个。
2. $\{2, 3, 5\}$是一个反链。链$1 \mid 2 \mid 6 \mid 30$、$3 \mid 15$和$5 \mid 10$覆盖了$D_{30}$，而一个反链与每条链至多相交一次，因此它至多有 3 个元素。
3. $[2, 24] = \{2, 4, 6, 8, 12, 24\}$。映射$d \mapsto d/2$把它满射到$D_{12}$上。因此，它的 Hasse 图的连线依次为$2$到$4$、$2$到$6$、$4$到$8$、$4$到$12$、$6$到$12$、$8$到$24$以及$12$到$24$。
:::

::: answer chk:mob-lattices
1. $12 \vee 18 = 36$和$12 \wedge 18 = 6$。区间$[2, 36]$是$\{2, 4, 6, 12, 18, 36\}$。
2. 交的块是非空交集$\{1\}, \{2\}, \{3\}, \{4\}$，所以交是$\hat{0}$。在并中，1 与 2 合并，3 与 4 合并，1 与 3 合并，所以并是$\hat{1}$。
3. $\sigma$有3个块，所以$[\sigma, \hat{1}] \cong \Pi_3$乘以@prop:mob-partition-intervals，共有5个这样的$\tau$。
:::

::: answer chk:mob-incidence
1. $\zeta^2(1, 12) = 6$，12 的约数个数。$(\zeta - \delta)^2(1, 12) = 4$，对于链 $1 < d < 12$ 与 $d = 2, 3, 4, 6$。
2. 一个多链是$0 \le u_1 \le \dots \le u_{k-1} \le n$，由$k - 1$个来自$n + 1$个值的多重集合构成。所以$\zeta^k(0, n) = \binom{n + k - 1}{k - 1}$。
3. $(\zeta f)(i, j) = \sum_{i \le u \le j} f(u, j)$。当$j > i$时，只有$u = j$和$u = j - 1$给出不为 0 的项，它们的和是$1 - 1 = 0$。当$j = i$时，和为 1。
:::

::: answer chk:mob-mobius
1. 原子取值$-1$，并且$\mu(\hat{0}, \hat{1}) = -(1 - 3) = 2$。
2. 由乘积定理，$\mu = (-1)^3 = -1$。对$S = \varnothing$和$T = \{1, 2, 3\}$而言，这是$(-1)^{\lvert T \setminus S \rvert}$。
3. $f(\{1, 2, 3\}) = \sum_{K} (-1)^{3 - \lvert K \rvert} 2^{\lvert K \rvert} = (2 - 1)^3 = 1$确实，$g(J) = 2^{\lvert J \rvert}$是$f \equiv 1$在$J$的所有子集上的和。
:::

::: answer chk:mob-computing
1. $360/4 = 90 = 2 \cdot 3^2 \cdot 5$，所以 $\mu(4, 360) = 0$。$105/3 = 35 = 5 \cdot 7$，所以 $\mu(3, 105) = 1$。
2. $k = 3$，所以 $\mu(U, W) = (-1)^3 3^3 = -27$。
3. $\sigma$有 3 个块，所以$\mu(\sigma, \hat{1}) = (-1)^2 2! = 2$。大小为$2, 1, 3$的各块给出$\mu(\hat{0}, \sigma) = (-1)(1)(2) = -2$。
:::

::: answer chk:mob-hall
1. $c_1 = 1$和$c_2 = 3$，分别对应每一种含有一对的划分。所以$-1 + 3 = 2 = (-1)^2 2!$。
2. $00001$，$00011$，$00101$，$00111$，$01011$，$01111$。共有 6 个，由@eq:mob-lyndon得到$(32 - 2)/5 = 6$。
3. $I_4 = (81 - 9)/4 = 18$.
:::

## 练习题

::: solution exr:mob-hasse-small
1. 两种都是立方体。把$\{1, 2, 3\}$的子集$S$映射到素数$2, 3, 5$中下标属于$S$的那些素数的乘积，这个映射是同构$B_3 \to D_{30}$。
2. 区间$[1, 6] = \{1, 2, 3, 6\}$和$[2, 12] = \{2, 4, 6, 12\}$。两者都是方块，不是链。
3. $\{2, 3\}$，$\{3, 4\}$和$\{4, 6\}$。
:::

::: solution exr:mob-mu-small
1. $\mu(\hat{0}, a) = \mu(\hat{0}, b) = -1$，$\mu(\hat{0}, c) = \mu(\hat{0}, d) = -(1 - 2) = 1$，和$\mu(\hat{0}, \hat{1}) = -(1 - 2 + 2) = -1$。
2. $\mu(\hat{0}, a) = -1$，$\mu(\hat{0}, b) = -(1 - 1) = 0$，$\mu(\hat{0}, c) = -1$和$\mu(\hat{0}, \hat{1}) = -(1 - 1 + 0 - 1) = 1$。
3. 第一部分，$c_1 = 1$，$c_2 = 4$和$c_3 = 4$，所以$-1 + 4 - 4 = -1$。第二部分，$c_1 = 1$，$c_2 = 3$和$c_3 = 1$，所以$-1 + 3 - 1 = 1$。
:::

::: solution exr:mob-d36
1. $D_{36} \cong C_2 \times C_2$有$1, 2, 3, 2, 1$个元素，其秩为$0$到$4$。
2. $1, 2, 3, 4, 6, 9, 12, 18, 36$的值是$1, -1, -1, 0, 1, 0, 0, 0, 0$。它们的和为0。
3. $d \mapsto d/2$将$[2, 36]$映射到$D_{18}$。因此$\mu(2, 36) = \mu(18) = 0$。
:::

::: solution exr:mob-pi4
1. 秩 $k$表示划分为 $4 - k$个块的划分，而 $S(4, 4), S(4, 3), S(4, 2), S(4, 1)$是 $1, 6, 7, 1$。
2. 一对给出$-1$，一个含 3 个元素的块给出$2$，两对给出$(-1)^2 = 1$，$\hat{1}$给出$-3! = -6$。各秩的和为$1$、$-6$、$4 \cdot 2 + 3 \cdot 1 = 11$和$-6$。它们分别是$c(4, 4)$、$-c(4, 3)$、$c(4, 2)$和$-c(4, 1)$。
3. 该程序对$24$给出$n = 5$，对$-120$给出$n = 6$，它们分别是$(-1)^4 4!$和$(-1)^5 5!$。
:::

::: solution exr:mob-mirsky
1. 以$s$为终点的最长链，接着接上$t$，就是以$t$为终点、多一个元素的链。
2. 由第 1 部分，$h$值相同的两个元素不能比较，所以每个集合都是反链。$h$的取值落在$1, \dots, k$中，所以这$k$个集合覆盖了$P$。一条含$k$个元素的链与每个反链至多相交一次，因此它需要$k$个不同的反链。
3. 如果没有链含$m + 1$个元素，那么$k \le m$，从而$P$可以被至多$m$个反链覆盖。其中至少有一个反链含至少$(mn + 1)/m > n$个元素。
:::

::: solution exr:mob-chains-product
1. 由@thm:mob-product可知，该值等于两条链上数值的乘积。若$(i', j') = (i, j)$或$(i + 1, j + 1)$成立，则其值为1；若$(i', j')$为$(i + 1, j)$或$(i, j + 1)$，则其值为$-1$；否则为0。
2. 一条最长链从$(0, 0)$到$(a, b)$，每一步都使一个坐标增加1，因此它是一条格路。共有$\binom{a + b}{a}$条。
3. 同理，$C_{a_1} \times \dots \times C_{a_r}$的一条极大链是一个含$a_i$个字母$i$的词。共有$(a_1 + \dots + a_r)!/(a_1! \cdots a_r!)$个。
:::

::: solution exr:mob-ie-exactly
1. 这个数是$\sum_{\lvert J \rvert = k} f(J) = \sum_{\lvert J \rvert = k} \sum_{K \supseteq J} (-1)^{\lvert K \rvert - k} \lvert A_K \rvert$。一个大小为$j$的集合$K$包含$\binom{j}{k}$个大小为$k$的集合$J$，所以和是$\sum_j (-1)^{j-k} \binom{j}{k} S_j$。
2. 设$A_i$是保持$i$不变的排列。则$S_j = \binom{5}{j} (5 - j)! = 120/j!$。该和为$60 - 3 \cdot 20 + 6 \cdot 5 - 10 \cdot 1 = 20$，即$\binom{5}{2} D_3 = 10 \cdot 2$。
:::

::: solution exr:mob-totient
1. $\varphi(360) = 360 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 96$.
2. $\mu(d)^2$对平方自由因数为1，对其他因数为0。平方自由因数是$r$个质数的子集的乘积，共有$2^r$个。
3. $p^a$的因数中满足$\mu \ne 0$的是$1$和$p$，所以$g(p^a) = 1 - \varphi(p) = 2 - p$。若$\gcd(m, n) = 1$，则$mn$的每个因数都可唯一写成$d e$，其中$d \mid m$，$e \mid n$，并且$\mu(de) \varphi(de) = \mu(d) \varphi(d) \, \mu(e) \varphi(e)$。因此，该和分解为乘积。
:::

::: solution exr:mob-lyndon-six
1. $000001$, $000011$, $000101$, $000111$, $001011$, $001101$, $001111$, $010111$, $011111$.
2. $011 \cdot 01 \cdot 0011 \cdot 001011 \cdot 0$。这些因子是 Lyndon 词，且按字典序递减。
3. $n = 1, \dots, 8$的计数为$3, 3, 8, 18, 48, 116, 312, 810$，如@eq:mob-lyndon所示。
:::

::: solution exr:mob-zeta-chains
1. $2 \delta - \zeta = \delta - \eta$的对角线元素为 1，因此由@thm:mob-incidence-inverse可知它可逆。在$[s, t]$上，当$i > \ell$时，幂$\eta^i$为零，且$(\delta - \eta) \sum_{i=0}^{\ell} \eta^i = \delta - \eta^{\ell + 1}$。因此，其逆在$[s, t]$上为$\sum_i \eta^i$，在$(s, t)$处的值为$\sum_i c_i$，即所有链的总数。
2. 一条长度为$i$、从$\varnothing$到$[n]$的链，按顺序将元素分到$i$个非空组中。这是$[n]$的一个有序集合划分，总数为Fubini数$1, 1, 3, 13, 75, \dots$。
3. 从 0 到 $n$的链是其内部元素的一个选择，是 $\{1, \dots, n - 1\}$的一个子集，因此共有 $2^{n-1}$个。由第1部分可知，这个数目是 $\sum_i \binom{n-1}{i-1} = 2^{n-1}$，因为 $\eta^i(0, n) = \binom{n-1}{i-1}$。
:::

::: hint exr:mob-partition-egf
在第一部分中，对$[\hat{0}, \sigma]$和@thm:mob-product使用@prop:mob-partition-intervals。在第二部分中，@eq:mob-recursion给出$\sigma \in \Pi_n$上$\mu(\hat{0}, \sigma)$的和。当$n = 1$时该和为 1，当$n \ge 2$时该和为 0。取各块上权重$m_{\lvert B \rvert}$的乘积，并对$[n]$的所有集合划分求和。由带权重的指数公式的证明，用权重代替计数，结果是$n!$乘以$\exp M(x)$中$x^n$的系数。
:::

::: hint exr:mob-subspace-recursion
在第一部分中，满足$\dim W = j$的区间$[\{\mathbf{0}\}, W]$是$L_j(p)$的副本，共有$\binom{k}{j}_p$个。在第二部分中，因子$1 + q^0 x$在$x = -1$处为零。对于$\mathbb{F}_2^4$的平面，总和为$\binom{4}{2}_2 \cdot 2 = 35 \cdot 2 = 70$。
:::

::: hint exr:mob-hall-fubini
第一部分中的数字是$c_1 = 1$、$c_2 = 13$和$c_3 = 18$，并且$-1 + 13 - 18 = -6$。第二部分中，以$u$标记各块的有序集合划分的级数为$1/(1 - u (\exp x - 1))$，而$u = -1$给出$\exp(-x)$。第三部分的答案是$m - 1$。
:::

::: hint exr:mob-forests
只有当$\sigma$各块内部没有边的图，每个块上的子图都是森林时，它才是森林。以$\hat{1}$的块为连通分量的森林是树。对于$n = 4$，和为$38 - (4 \cdot 7 + 3 \cdot 4) + 2 \cdot 6 \cdot 2 - 6 = 16 = 4^2$。
:::

::: hint exr:mob-weisner
第一部分，写出$\delta(x \vee a, \hat{1}) = \sum_{y \ge x \vee a} \mu(y, \hat{1})$，乘以$\mu(\hat{0}, x)$，并对所有$x$求和。改变求和顺序：$y \ge x \vee a$表示$y \ge a$和$y \ge x$，且$\sum_{x \le y} \mu(\hat{0}, x) = \delta(\hat{0}, y)$在$y \ge a > \hat{0}$时为0。第三部分中，$x$与$x \wedge a = \hat{0}$是$\hat{0}$，$n - 1$对$\{i, n\}$成对，且$[\{i, n\}, \hat{1}] \cong \Pi_{n-1}$。
:::

::: hint exr:mob-hall-generators
在第一部分中，$W^s$中的元组按其张成空间分组。第二部分是@thm:mob-inversion-below，其中用到@thm:mob-subspace和@thm:qan-subspace-count。在第三部分中，列为$\mathbf{v}_i$的$k \times s$矩阵的秩为$k$，所以它的行在$\mathbb{F}_p^s$中线性无关；应用@eq:qan-independent。两个公式都得到$42$。在第四部分中，按$\gcd(k, n)$将$k \in [n]$排序，并在$D_n$中自顶向下求逆。
:::

::: hint exr:mob-rota-chromatic
在$L_G$中照搬@thm:mob-partition-lattice的证明。在$\sigma$的各块上取常值的映射共有$x^{\lvert \sigma \rvert}$个，而满足$\kappa(h) = \hat{0}$的映射是正常着色。对于该路径，$L_G$是$\hat{0}$，划分是$\{1, 2\} \{3\}$和$\{1\} \{2, 3\}$，且$\hat{1}$，对应值为$1, -1, -1, 1$。其和为$x^3 - 2 x^2 + x$。
:::

::: hint exr:mob-crapo
在$B_3$中，$\{1\}$的唯一补集是$\{2, 3\}$，公式给出$1 \cdot (-1) = -1$。在第 2 部分，求和为空。在第 3 部分，$p$的补集$y$需满足$\operatorname{lcm}(p, y) = n$，因此$p^2 \mid y$，进而有$\gcd(p, y) = p$。在第 4 部分，$\{1, 2\} \{3\}$的补集是另外两个含一对的划分，公式给出$1 + 1 = 2$。
:::
