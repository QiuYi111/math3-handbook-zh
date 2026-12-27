---
title: 计算莫比乌斯函数
---

递推法可以在任意有限偏序集上求出$\mu$，但公式更好用。对除数格，乘积定理给出数论中经典的莫比乌斯函数。对子空间格和划分格，我们用两种方式数映射，再取逆。划分格再次给出了第八章的连通图。

## 约数

::: theorem thm:mob-divisor (因数的莫比乌斯函数) {lean="none: needs the divisibility order as a locally finite poset type"}
按整除关系对正整数进行排序，设$a \mid b$。则$\mu(a, b) = \mu(b/a)$，其中当$\mu(m) = (-1)^r$是$m$个不同质数的乘积时，有$r$；当质数的平方整除$m$时，有$\mu(m) = 0$。
:::

::: proof
映射$d \mapsto d/a$把区间$[a, b]$同构地映到$[1, b/a]$，后者正是$m = b/a$的因数格。所以$\mu(a, b) = \mu(1, m)$。写成$m = p_1^{e_1} \cdots p_r^{e_r}$。由@ex:mob-divisors-product可知，$D_m$是各条链$C_{e_i}$的直积，$1$和$m$分别对应向量$(0, \dots, 0)$和$(e_1, \dots, e_r)$。再由@thm:mob-product，$\mu(1, m)$等于各个$\mu_{C_{e_i}}(0, e_i)$的乘积。当$e_i = 1$时，这个因子等于$-1$。当$e_i \ge 2$时，它等于$0$。
:::

函数$\mu(m)$是数论中的[莫比乌斯函数]{.idx}。A. F. 莫比乌斯在1832年用它来反演幂级数@mobius1832。对$n$的因数@thm:mob-inversion-below，该定理给出经典的[莫比乌斯反演公式]{.idx}：
$$ g(n) = \sum_{d \mid n} f(d) \text{ for all } n \ge 1 \quad \text{if and only if} \quad f(n) = \sum_{d \mid n} \mu(n/d) \, g(d) \text{ for all } n \ge 1 . $$ {#eq:mob-classical}
和$\sum_{d \mid n} \mu(d)$是在区间$[1, n]$上对$\mu(1, d)$求和，当$n > 1$时，由@eq:mob-recursion可知其值为 0。也可以从公式看出这一点：$n$的无平方因子因数是它的$r$个质因数的若干子集的乘积，而当$r \ge 1$时，$\sum_k \binom{r}{k} (-1)^k = 0$。

::: proposition prop:mob-totient-sum (欧拉函数)
对每一个$n \ge 1$，$\sum_{d \mid n} \varphi(d) = n$。因此
$$ \varphi(n) = \sum_{d \mid n} \mu(d) \, \frac{n}{d} = n \prod_{p \mid n} \Bigl( 1 - \frac{1}{p} \Bigr) , $$
其中乘积遍历整除$n$的素数。
:::

::: proof
将数字$k \in [n]$按$d = n/\gcd(k, n)$排序，即$n$的约数。写出$k = (n/d) j$。然后$\gcd(k, n) = n/d$当且仅当$1 \le j \le d$和$\gcd(j, d) = 1$。因此有$\varphi(d)$个数字$k$取值为$d$，而$\varphi(d)$在$d \mid n$上的和为$n$。

由@eq:mob-classical取$f = \varphi$和$g(n) = n$，得$\varphi(n) = \sum_{d \mid n} \mu(n/d) \, d$，这正是变换$d \mapsto n/d$之后的第一个公式。只有无平方因子的$d$才有贡献，而$\mu(d)/d$是对每个满足$p \mid d$的素数$-1/p$取乘积。因此，对无平方因子约数求和$\mu(d)/d$，就得到乘积$\prod_{p \mid n} (1 - 1/p)$。
:::

::: lean prop:mob-totient-sum
:::

## 子空间

在$L_n(p)$中，区间$[U, W]$带有$\dim W - \dim U = k$，与$L_k(p)$同构。要看到这一点，取$U$的一个基，并将其扩充为$W$的一个基。这$k$个新向量张成一个子空间$Y$，具有$U \cap Y = \{\mathbf{0}\}$和$U + Y = W$。映射$Z \mapsto Z \cap Y$将$[U, W]$映射到$Y$的子空间，而$X \mapsto U + X$则将其还原。两者都保持顺序，且对每个$Z \supseteq U$，$U + (Z \cap Y) = Z$成立，因为向量$z \in Z$与$u + y$、$u \in U$以及随后的$y \in Y$相等，从而得到$y = z - u \in Z$。因此，$\mu(U, W)$仅依赖于$k$，我们计算$\mu(\{\mathbf{0}\}, \mathbb{F}_p^k)$。

::: theorem thm:mob-subspace (子空间的莫比乌斯函数) {lean="none: needs the subspace lattice and Gaussian binomials, long"}
设$U \subseteq W$和$\mathbb{F}_p^n$是子空间，满足$\dim W - \dim U = k$。则
$$ \mu(U, W) = (-1)^k p^{\binom{k}{2}} . $$
:::

::: proof
设$V = \mathbb{F}_p^k$，且$X = \mathbb{F}_p^m$对某个$m \ge k$成立。对$V$的子空间$W$，设$g(W)$是把$W$中每个向量都映到$\mathbf{0}$的线性映射$V \to X$的个数，设$f(W)$是核恰为$W$的这类映射的个数。则$g(W) = \sum_{Z \supseteq W} f(Z)$。把$W$都映为零的线性映射，由它在把$W$的一组基扩充为$V$的基后新添的$k - \dim W$个向量上的取值决定，因此$g(W) = p^{m (k - \dim W)}$。核为$\{\mathbf{0}\}$的映射把一组基映为线性无关的向量组，因此$f(\{\mathbf{0}\}) = (p^m - 1)(p^m - p) \cdots (p^m - p^{k-1})$，这由@eq:qan-independent得出。

由$\{\mathbf{0}\}$处的@thm:mob-inversion-above（其中$x = p^m$和$a_j$是$\mu(\{\mathbf{0}\}, W)$对“维数为$j$的$W$”求和），
$$ \prod_{i=0}^{k-1} (x - p^i) = \sum_{j=0}^{k} a_j \, x^{k - j} . $$
q-二项式定理@eq:qan-q-binomial在$q = p$处成立，把$x$换成$-1/x$并乘以$x^k$，就把左边写成$\sum_j (-1)^j p^{\binom{j}{2}} \binom{k}{j}_p x^{k-j}$。两边都是关于$x$的$k$次多项式，且在无穷多个值$x = p^m$处与$m \ge k$相等。因此对应系数相等，得到$a_j = (-1)^j p^{\binom{j}{2}} \binom{k}{j}_p$。当$j = k$时，只有一个子空间$W = V$，即$\mu(\{\mathbf{0}\}, V) = a_k = (-1)^k p^{\binom{k}{2}}$。
:::

当$p = 2$、$k = 3$时，在@fig:mob-subspace上，$\mu(\{\mathbf{0}\}, W)$的取值为$1$，在 7 条直线上为$-1$，在 7 个平面上为$2$，在顶端为$-8$。总和为$1 - 7 + 14 - 8 = 0$，正如它必然如此。

## 集合划分

同样的思路也适用于$\Pi_n$，只不过要用所有映射代替线性映射。映射$h : [n] \to [x]$有核：即$[n]$的一个集合划分，其块是各非空集合$h^{-1}(c)$。

::: theorem thm:mob-partition-lattice ($\Pi_n$的莫比乌斯函数) {lean="none: rests on prop:mob-partition-intervals"}
在$\Pi_n$中，$\mu(\hat{0}, \hat{1}) = (-1)^{n-1} (n - 1)!$。更一般地，设$\sigma \le \tau$，并设$\tau$的各个块共包含$c_1, \dots, c_m$个$\sigma$的块。则
$$ \mu(\sigma, \tau) = \prod_{j=1}^{m} (-1)^{c_j - 1} (c_j - 1)! . $$ {#eq:mob-partition-mu}
:::

::: proof
设$x \ge 1$为整数。对$\pi \in \Pi_n$，设$g(\pi)$为在每个$\pi$的块上取常值的映射$h : [n] \to [x]$的个数，设$f(\pi)$为核恰好是$\pi$的这类映射的个数。映射恰在每个$\pi$的块上取常值，当且仅当其核比$\pi$粗，因此$g(\pi) = \sum_{\tau \ge \pi} f(\tau)$。设$\lvert \tau \rvert$为$\tau$的块数。在每个$\tau$的块上取常值的映射，就是给每个块选一个值，因此$g(\tau) = x^{\lvert \tau \rvert}$。核为$\hat{0}$的映射是单射，因此$f(\hat{0}) = x^{\underline{n}}$。由@thm:mob-inversion-above在$\hat{0}$处的结论，
$$ x^{\underline{n}} = \sum_{\tau \in \Pi_n} \mu(\hat{0}, \tau) \, x^{\lvert \tau \rvert} . $$ {#eq:mob-falling}
两边都是关于$x$的多项式，且在每个正整数处取值相同，因此它们相等。只有$\tau = \hat{1}$有一个块，所以$\mu(\hat{0}, \hat{1})$是$x (x - 1) \cdots (x - n + 1)$中$x$的系数。这个系数是$(-1)(-2) \cdots (-(n - 1)) = (-1)^{n-1} (n - 1)!$。

对于一般公式，@prop:mob-partition-intervals给出$[\sigma, \tau] \cong \Pi_{c_1} \times \dots \times \Pi_{c_m}$。对每个因式应用@thm:mob-product和第一部分。
:::

@fig:mob-opening中的值如下：$-1$是$\mu(\hat{0}, \tau)$在一对元素处的值，$2$是三元素带处的值，$1$是两对元素处的值，$-6$是最顶端的值。按$\tau$的块数$k$把@eq:mob-falling的项分组，并与D1的公式$x^{\underline{n}} = \sum_k (-1)^{n-k} c(n, k) \, x^k$比较。在满足$k$块的$\tau$上，$\mu(\hat{0}, \tau)$的和是$(-1)^{n-k} c(n, k)$，这是一个带符号的第一类斯特林数。

## 连通图

一个图在$[n]$上有一种顶点划分，即按其连通分量划分。对$[n]$的集合划分$\sigma$，设$a(\sigma)$为在$\sigma$的不同块之间没有边的图的个数，设$c(\sigma)$为连通分量恰好是$\sigma$的各个块的图的个数。一个图在$\sigma$的不同块之间没有边，当且仅当它的连通分量划分细化了$\sigma$。所以
$$ a(\sigma) = \sum_{\tau \le \sigma} c(\tau) , \qquad a(\sigma) = \prod_{B \in \sigma} 2^{\binom{\lvert B \rvert}{2}} , $$
因为块内的边是自由的。

::: proposition prop:mob-connected-graphs (用反演计算连通图) {lean="none: rests on the partition lattice"}
在$[n]$个节点上连通图的数量是
$$ c_n = \sum_{\tau \in \Pi_n} (-1)^{\lvert \tau \rvert - 1} (\lvert \tau \rvert - 1)! \prod_{B \in \tau} 2^{\binom{\lvert B \rvert}{2}} . $$ {#eq:mob-connected}
:::

::: proof
连通图就是满足$c(\hat{1})$的图。由@thm:mob-inversion-below在$\hat{1}$处的结论，$c(\hat{1}) = \sum_\tau a(\tau) \, \mu(\tau, \hat{1})$。区间$[\tau, \hat{1}]$由@prop:mob-partition-intervals可知同构于$\Pi_{\lvert \tau \rvert}$，因此由@thm:mob-partition-lattice可知$\mu(\tau, \hat{1}) = (-1)^{\lvert \tau \rvert - 1} (\lvert \tau \rvert - 1)!$。
:::

对于$n = 4$，划分$\hat{1}$给出$64$。4个类型为$3 + 1$的分区和3个类型为$2 + 2$的分区给出$-(4 \cdot 8 + 3 \cdot 4) = -44$。含有一个对子的6个分区给出$2 \cdot 6 \cdot 2 = 24$，并且$\hat{0}$给出$-6$。因此$c_4 = 64 - 44 + 24 - 6 = 38$，如@fig:lbl-opening所示。`ConnectedByInversion`在`examples/D2/poset`中，@eq:mob-connected一直取到$n = 6$。

和@eq:mob-connected是第 8 章指数公式的另一种看法。设$G(x) = \sum_n 2^{\binom{n}{2}} x^n/n!$。把$[n]$分成$k$个块，各块大小为$b_1, \dots, b_k$，且这些块按给定的顺序排列，这样的分法有$\binom{n}{b_1, \dots, b_k}$种；而每个分成$k$块的分法有$k!$种排列方式。所以@eq:mob-connected中项数为$k$块的那些项，加起来等于$n!$乘以$x^n$在下面这个式子中的系数：
$$ \frac{(-1)^{k-1} (k - 1)!}{k!} \bigl( G(x) - 1 \bigr)^k = \frac{(-1)^{k-1}}{k} \bigl( G(x) - 1 \bigr)^k . $$
$k$的和是$\log G(x)$，即@thm:lbl-connected-graphs。同样的论证适用于任何其对象为连通部分集合的类。

::: check chk:mob-computing
1. 按整除关系计算$\mu(4, 360)$和$\mu(3, 105)$。
2. 当$\dim U = 1$且$\dim W = 4$时，求$L_5(3)$中的$\mu(U, W)$。
3. 用@eq:mob-partition-mu求$\Pi_6$中的$\mu(\sigma, \hat{1})$和$\mu(\hat{0}, \sigma)$，其中$\sigma = \{1, 2\} \{3\} \{4, 5, 6\}$。
:::
