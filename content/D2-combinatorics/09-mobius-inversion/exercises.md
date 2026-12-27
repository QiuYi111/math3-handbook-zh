---
title: 练习
---

::: exercise exr:mob-hasse-small {level=1}
1. 画出$D_{30}$和$B_3$的哈斯图，并给出它们之间的同构关系。
2. 列出$D_{12}$中恰有 4 个元素的区间$[s, t]$，并说明其中哪些是链。
3. 找出包含 2 个元素的 $D_{12}$ 的所有反链。
:::

::: exercise exr:mob-mu-small {level=1 lean=true}
1. 在偏序集中，设最小元为$\hat{0}$，两个原子为$a, b$，两个元素$c, d$都同时覆盖$a$和$b$，且$\hat{1}$在$c$和$d$之上；对每个$t$，计算$\mu(\hat{0}, t)$。
2. 设偏序集由$\hat{0}$、一条链$a < b$、一个元素$c$和$\hat{1}$构成，其中$a$和$c$覆盖$\hat{0}$，$\hat{1}$覆盖$b$和$c$。计算$\mu(\hat{0}, \hat{1})$。
3. 用@thm:mob-hall检验两个答案。
:::

::: exercise exr:mob-d36 {level=1}
1. 求$D_{36}$中每个等级的元素个数。
2. 对 36 的 9 个因数$d$，分别用@eq:mob-recursion和@thm:mob-divisor计算$\mu(1, d)$，并验证这些值相加等于 0。
3. 证明区间$[2, 36]$与$D_{18}$是同构的，并求出$\mu(2, 36)$。
:::

::: exercise exr:mob-pi4 {level=1 compute=true}
1. 验证$\Pi_4$有$1, 6, 7, 1$个秩为$0, 1, 2, 3$的元素。
2. 检查@fig:mob-opening中$\mu(\hat{0}, \sigma)$的取值与@eq:mob-partition-mu是否一致，并验证每一秩的取值之和等于$(-1)^{4-k} c(4, k)$。
3. 对$n = 5$和$n = 6$运行`examples/D2/poset`中的`Partitions`和`Mobius`，并比较$\mu(\hat{0}, \hat{1})$与@thm:mob-partition-lattice。
:::

::: exercise exr:mob-mirsky {level=2}
设$P$为有限偏序集，最长链有$k$个元素。对$t \in P$，令$h(t)$为以$t$为最大元素的最长链的个数。

1. 证明若$s < t$，则$h(s) < h(t)$。
2. 由此推出：对$j = 1, \dots, k$，集合$\{t : h(t) = j\}$是覆盖$P$的$k$条反链；并且$P$不能用更少的反链覆盖。
3. 证明一个偏序集若有$mn + 1$个元素，则必存在一个长度为$m + 1$的链，或一个长度为$n + 1$的反链。
:::

::: exercise exr:mob-chains-product {level=2}
1. 求$\mu((i, j), (i', j'))$在$C_a \times C_b$中的所有$(i, j) \le (i', j')$。
2. 证明$C_a \times C_b$的极大链就是從$(0, 0)$到$(a, b)$的格路，并计数。
3. 计算$D_n$的极大链数，其中$n = p_1^{a_1} \cdots p_r^{a_r}$。
:::

::: exercise exr:mob-ie-exactly {level=2}
设$A_1, \dots, A_n$是有限集$U$的子集，设$S_j$为$\lvert A_J \rvert$在大小为$j$的$J \subseteq [n]$上的和。

1. 利用@prop:mob-inclusion-exclusion的证明中关于$f(J)$的公式，证明：$U$中恰属于$k$个集合的元素个数为$\sum_{j \ge k} (-1)^{j-k} \binom{j}{k} S_j$。
2. 求$[5]$的排列中恰好有 2 个不动点的排列数目。
:::

::: exercise exr:mob-totient {level=2 lean=true}
1. 计算 $\varphi(360)$ 与 @prop:mob-totient-sum。
2. 证明 $\sum_{d \mid n} \mu(d)^2 = 2^r$，其中 $r$是 $n$的质因数个数。
3. 设 $g(n) = \sum_{d \mid n} \mu(d) \, \varphi(d)$。证明当 $a \ge 1$ 时，有 $g(p^a) = 2 - p$；当 $\gcd(m, n) = 1$ 时，有 $g(mn) = g(m) g(n)$。
:::

::: lean exr:mob-totient
:::

::: exercise exr:mob-lyndon-six {level=2 compute=true}
1. 列出长度为6的9个二进制Lyndon词。
2. 求$0110100110010110$的Lyndon分解，使用@alg:mob-duval。
3. 对$k = 3$和$n \le 8$运行`examples/D2/poset`中的`LyndonWords`，并将计数与@eq:mob-lyndon比较。
:::

::: exercise exr:mob-zeta-chains {level=2}
设$P$为局部有限的偏序集，且设$\eta = \zeta - \delta$。

1. 证明$2 \delta - \zeta$在$I(P)$中可逆，且$(2 \delta - \zeta)^{-1}(s, t)$是所有从$s$到$t$的链（任意长度）的个数。
2. 在$B_n$中，证明从$\varnothing$到$[n]$的链的数目是第八章的弗比尼数。
3. 在链 $C_n$中，求从 $0$到 $n$的链的数量，用两种方法。
:::

::: exercise exr:mob-partition-egf {level=3}
设$m_n = \mu(\hat{0}, \hat{1})$属于$\Pi_n$，并令$M(x) = \sum_{n \ge 1} m_n x^n/n!$。

1. 证明$\mu(\hat{0}, \sigma) = \prod_{B \in \sigma} m_{\lvert B \rvert}$，不使用@thm:mob-partition-lattice。
2. 使用@eq:mob-recursion和@thm:lbl-exponential-formula证明$\exp M(x) = 1 + x$。
3. 再次推导@thm:mob-partition-lattice。
:::

::: exercise exr:mob-subspace-recursion {level=3}
设 $m_k = \mu(\{\mathbf{0}\}, \mathbb{F}_p^k)$。

1. 证明当$k \ge 1$时$\sum_{j=0}^{k} \binom{k}{j}_p m_j = 0$成立，其中$m_0 = 1$。
2. 将$x = -1$代入@eq:qan-q-binomial，以证明$m_j = (-1)^j p^{\binom{j}{2}}$满足这些方程。
3. 对$k$进行归纳，推出@thm:mob-subspace，并求$\mu(\{\mathbf{0}\}, W)$在$\mathbb{F}_2^4$的各个$W$平面上的和。
:::

::: exercise exr:mob-hall-fubini {level=3}
1. 按长度统计从$\hat{0}$到$\hat{1}$在$\Pi_4$中的链，并验证@eq:mob-hall。
2. 用有序集划分的指数生成函数，按其块数计数，证明$\sum_{i} (-1)^i \, i! \, S(k, i) = (-1)^k$。
3. 一个偏序集的$\hat{0}$、$\hat{1}$、$m$个元素之间，任意两个都不可比。用@eq:mob-hall求$\mu(\hat{0}, \hat{1})$。
:::

::: exercise exr:mob-forests {level=3 compute=true}
森林是不含环的图。对$n = 1, 2, 3, 4$，$[n]$上的森林数$1, 2, 7, 38$。

1. 解释为什么@prop:mob-connected-graphs的论证给出：$[n]$上树的个数等于$\mu(\tau, \hat{1})$乘以$\tau$各块森林数的乘积之和。
2. 用这种方法计算$[4]$上树的个数，并与凯莱公式比较。
3. 对$n \le 6$运行`examples/D2/poset`中的`ConnectedByInversion`，并将其改为根据森林数$1, 2, 7, 38, 291, 2932$来统计树。
:::

::: exercise exr:mob-weisner {level=4 source=weisner1935}
韦斯纳（L. Weisner）于 1935 年研究了格上的求和反演。设$L$为有限格。

1. 设 $a \ne \hat{0}$。证明 $\sum_{x : x \vee a = \hat{1}} \mu(\hat{0}, x) = 0$。
2. 将顺序颠倒以证明当$a \ne \hat{1}$时，$\sum_{x : x \wedge a = \hat{0}} \mu(x, \hat{1}) = 0$。
3. 在$\Pi_n$中取$a = [n - 1] \, \{n\}$的第二种形式。证明$\mu(\hat{0}, \hat{1}) = -(n - 1) \, \mu_{\Pi_{n-1}}(\hat{0}, \hat{1})$，并推出@thm:mob-partition-lattice。
:::

::: exercise exr:mob-hall-generators {level=4 source=hall1936}
P. 霍尔（P. 霍尔）通过对有限群的子群作莫比乌斯反演，统计了生成该群的元素元组。这里给出向量空间的情形。设$V = \mathbb{F}_p^k$和$s \ge 1$。

1. 设$f(W)$为$V$中向量$(\mathbf{v}_1, \dots, \mathbf{v}_s)$所组成的元组中张成$W$的个数。证明$\sum_{Z \subseteq W} f(Z) = p^{s \dim W}$。
2. 推导出 $f(V) = \sum_{j=0}^{k} (-1)^{k-j} p^{\binom{k-j}{2}} \binom{k}{j}_p \, p^{sj}$。
3. 直接证明$f(V) = (p^s - 1)(p^s - p) \cdots (p^s - p^{k-1})$，并验证当$p = 2$、$k = 2$和$s = 3$时两个公式一致。
4. 把子空间换成$n$的因数，证明满足$\gcd(k, n) = 1$的$k \in [n]$的个数为$\sum_{d \mid n} \mu(n/d) \, d$。
:::

::: exercise exr:mob-rota-chromatic {level=4 source=rota1964}
G.-C. Rota 用莫比乌斯函数表示图的色多项式。设$G$是顶点集为$[n]$的图。$G$的$x$色正常着色是映射$h : [n] \to [x]$，使每条边的两端颜色不同；[色多项式]{.idx}$P_G(x)$计数这些映射。$G$的键格$L_G$是$\sigma \in \Pi_n$的集合，其中每个块在$G$中都张成一个连通子图，按加细排序。

1. 对映射$h : [n] \to [x]$，设$\kappa(h)$为由$G$的边$uv$构成的图的连通分支所给出的划分，其中这些边满足$h(u) = h(v)$。证明$\kappa(h) \in L_G$，并且$\kappa(h) \ge \sigma$当且仅当$h$在$\sigma$的各块上保持不变。
2. 证明 $P_G(x)$ 等于 $\sum_{\sigma \in L_G} \mu_{L_G}(\hat{0}, \sigma) \, x^{\lvert \sigma \rvert}$。
3. 对边为$\{1, 2\}$和$\{2, 3\}$的路径，求$L_G$及其莫比乌斯函数，并用$x (x - 1)^2$检验这个公式。
:::

::: exercise exr:mob-crapo {level=4 source=crapo1966}
在有限格中，若$a \wedge y = \hat{0}$且$a \vee y = \hat{1}$，则称$y$是$a$的补元。赫尔曼·克劳普于 1966 年证明：对每个$a$，
$$ \mu(\hat{0}, \hat{1}) = \sum \mu(\hat{0}, y) \, \zeta(y, z) \, \mu(z, \hat{1}) , $$
对$a$的$(y, z)$补元对求和。

1. 用$a = \{1\}$检验$B_3$中的公式。
2. 推出：若某个元素没有补元，则$\mu(\hat{0}, \hat{1}) = 0$。
3. 证明在$D_n$中，元素$p$当$p^2 \mid n$时没有补元，并与@thm:mob-divisor比较。
4. 证明在$\Pi_3$中每个元素都有补元，并用$a = \{1, 2\} \{3\}$检验该公式。
:::
