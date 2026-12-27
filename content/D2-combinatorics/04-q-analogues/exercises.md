---
title: 练习
---

::: exercise exr:qan-small-factorials {level=1}
1. 展开 $[n]_q!$ 得到 $n \le 5$。验证其次数为 $\binom{n}{2}$，各项系数之和为 $n!$，且正反方向读法相同。
2. 证明$[mn]_q = [m]_q \, [n]_{q^m}$对于$m, n \ge 1$成立。
:::

::: exercise exr:qan-recurrence-rows {level=1 compute=true}
1. 用@eq:qan-pascal-1计算@fig:qan-q-pascal的第7行，用于$k \le 3$。
2. 用@eq:qan-pascal-2和`examples/D2/qbinom`中的`Gaussian`来检验$\binom{7}{3}_q$。
:::

::: exercise exr:qan-box-count {level=1}
列出 4 的所有能放进$3 \times 3$这个框的分拆，并在@fig:qan-q-pascal中求$\binom{6}{3}_q$里$q^4$的系数。对 3 的分拆做同样的练习。
:::

::: exercise exr:qan-small-subspaces {level=1 compute=true}
1. 列出$\mathbb{F}_3^2$中所有1维和2维子空间，并用@thm:qan-subspace-count核对它们的个数。
2. 把$\mathbb{F}_2^3$的7个平面写成向量集合，每个平面由一个方程$a_1 x_1 + a_2 x_2 + a_3 x_3 = 0$给出。
3. 对$p = 2$和$n = 5$运行`CountSubspaces`，所在程序为`examples/D2/qbinom`，再与$\binom{5}{k}_2$比较。
:::

::: exercise exr:qan-pascal-rules {level=2 lean=true}
1. 从定义@eq:qan-gaussian出发，用@eq:qan-q-add证明@thm:qan-pascal的两条法则。
2. 把两条法则相减，由此推出$[k]_q \binom{n-1}{k}_q = [n - k]_q \binom{n-1}{k-1}_q$，其中$1 \le k \le n - 1$。
:::

::: exercise exr:qan-vandermonde-proof {level=2}
1. 将词在开头$n$个字母之后切开，以此证明$\binom{m + n}{k}_q = \sum_j q^{(m - j)(k - j)} \binom{m}{j}_q \binom{n}{k - j}_q$。
2. 推导$\sum_{j=0}^{n} q^{j^2} \binom{n}{j}_q^2 = \binom{2n}{n}_q$。$q = 1$处表达了什么？
:::

::: exercise exr:qan-gl2 {level=2 compute=true}
1. 用@eq:qan-gl-order计算$|\mathrm{GL}_2(\mathbb{F}_p)|$在$p = 2, 3, 5$处的值，并用`examples/D2/qbinom`中的`CountGL`核对。
2. 设$\mathrm{SL}_2(\mathbb{F}_p)$是所有行列式为1的$2 \times 2$矩阵。证明：对每个$d \ne 0$，映射$A \mapsto \begin{bmatrix} d & 0 \\ 0 & 1 \end{bmatrix} A$是从行列式为1的矩阵到行列式为$d$的矩阵的双射。由此推出$|\mathrm{SL}_2(\mathbb{F}_p)| = p (p^2 - 1)$。
:::

::: exercise exr:qan-containing-line {level=2}
1. 设$W$是$\mathbb{F}_p^n$中$i$维的子空间。证明：包含$W$的$k \ge i$维子空间共有$\binom{n - i}{k - i}_p$个。仿照@thm:qan-subspace-count的证明，计数形如“$W$的有序基再扩充$\mathbf{v}_1, \dots, \mathbf{v}_k$个线性无关向量”的配对。
2. 设$U$的维数为$k$。证明：满足$U \cap W = \{\mathbf{0}\}$的$W$的$n - k$维子空间共有$p^{k(n - k)}$个。计数满足以下条件的序列：由$n - k$个向量组成，这些向量都与$U$线性无关，并且彼此线性无关。
:::

::: exercise exr:qan-minus-one {level=2}
证明：当$n$为偶数且$k$为奇数时，$\binom{n}{k}_{-1} = 0$；其他情况下，$\binom{n}{k}_{-1} = \binom{\lfloor n/2 \rfloor}{\lfloor k/2 \rfloor}$。在$q = -1$处使用@eq:qan-pascal-1，并对$n$用归纳法。
:::

::: exercise exr:qan-rref-proof {level=3}
1. 把$k \times n$中的矩阵按第$n$列是否含主元分成两类，这里矩阵是在$\mathbb{F}_p$上取$k$个主元的简化行阶梯形矩阵。证明两类分别有$\binom{n-1}{k-1}_p$个和$p^k \binom{n-1}{k}_p$个矩阵。由此证明@eq:qan-pascal-1在$q = p$时对子空间成立。
2. 对$\mathbb{F}_p^n$的子空间$U$，令$U^{\perp}$为所有满足$\mathbf{u} \cdot \mathbf{x} = 0$的$\mathbf{x}$组成的集合，其中$\mathbf{u} \in U$取遍所有向量。证明$\dim U^{\perp} = n - \dim U$和$(U^{\perp})^{\perp} = U$，并由此推出@eq:qan-symmetry在$q = p$时的第一式。
:::

::: exercise exr:qan-cauchy-induction {level=3 lean=true}
设$P_n(x) = \prod_{i=0}^{n-1} (1 + q^i x)$。证明$P_n(x) = (1 + x) \, P_{n-1}(qx)$，再结合它和第一条规则@eq:qan-pascal-1，用归纳法给出@thm:qan-q-binomial-theorem的第二个证明。
:::

::: exercise exr:qan-alternating-sum {level=3 lean=true}
1. 证明 $\sum_{k=0}^{n} (-1)^k q^{\binom{k}{2}} \binom{n}{k}_q = 0$ 对于 $n \ge 1$。
2. 证明：对奇数$n$，有$\sum_{k=0}^{n} (-1)^k \binom{n}{k}_q = 0$。计算$n = 2$和$n = 4$时的和。
:::

::: lean exr:qan-alternating-sum
:::

::: exercise exr:qan-euler-products {level=3}
1. 设 $F(x) = \prod_{i \ge 0} (1 + q^i x) = \sum_k a_k x^k$。证明 $F(x) = (1 + x) F(qx)$，推导 $(1 - q^k) a_k = q^{k-1} a_{k-1}$，并再次证明 @eq:qan-euler-distinct。
2. 用同样的方法，由$G(x) = \prod_{i \ge 0} (1 - q^i x)^{-1}$证明@eq:qan-euler-all。
3. 将@eq:qan-euler-distinct中的$x$换成$-x$，再乘以@eq:qan-euler-all，并推出：对$m \ge 1$，有$\sum_{j + k = m} (-1)^j q^{\binom{j}{2}} / ((q)_j \, (q)_k) = 0$。
:::

::: exercise exr:qan-galois-numbers {level=3 compute=true}
设 $G_n(q) = \sum_{k=0}^{n} \binom{n}{k}_q$，因此 $G_n(p)$ 是 $\mathbb{F}_p^n$ 的所有子空间的个数。

1. 证明$(q^k - 1) \binom{n}{k}_q = (q^n - 1) \binom{n-1}{k-1}_q$。
2. 由@eq:qan-pascal-1推导出$G_{n+1}(q) = 2 G_n(q) + (q^n - 1) G_{n-1}(q)$。
3. 计算$n \le 6$时的$G_n(2)$，并用`CountSubspaces`检验$G_4(2)$。
:::

::: exercise exr:qan-unimodal {level=4 source=sylvester1878b}
设多项式$a_0 + a_1 q + \dots + a_d q^d$的系数为$a_d \ne 0$且非负。若对所有$i$都有$a_i = a_{d-i}$，且系数是单峰的，则称它为对称单峰多项式。

1. 证明：对称单峰多项式可以写成若干多项式$q^i (1 + q + \dots + q^{d - 2i})$的和，各系数非负，其中各项的$0 \le 2i \le d$。
2. 证明两个对称单峰多项式的乘积仍是对称单峰的。由此推得$[n]_q!$是对称单峰的。
3. 商@eq:qan-gaussian不是这种形式的乘积。使用@thm:qan-unimodal和@eq:qan-multinomial-product证明每一个$q$-多重组合数都是对称且单峰的。
:::

::: exercise exr:qan-symmetric-matrices {level=4 compute=true source=macwilliams1969}
设$N_n$为在$\mathbb{F}_2$上可逆的对称$n \times n$矩阵的个数，$M_n$为秩为$n - 1$的对称矩阵的个数。

1. 将对称矩阵写作 $A = \begin{bmatrix} B & \mathbf{b} \\ \mathbf{b}^{\mathsf T} & c \end{bmatrix}$，其中 $B$ 的维度为 $n - 1$。证明 $N_n = 2^{n-1} (N_{n-1} + M_{n-1})$。
2. 用计算机计数来验证 $N_n = 2^{n(n+1)/2} \prod_{i=1}^{\lceil n/2 \rceil} (1 - 2^{1 - 2i})$ 对于 $n \le 5$ 成立，并证明它。
:::

::: exercise exr:qan-q-lucas {level=4}
设复数$\omega$满足$\omega^d = 1$，且对$0 < j < d$有$\omega^j \ne 1$。写成$n = ad + b$，并写成$k = cd + e$，其中$0 \le b, e < d$。证明$q$-Lucas 定理。
$$ \binom{n}{k}_{\omega} = \binom{a}{c} \binom{b}{e}_{\omega} . $$
从$\prod_{i=0}^{d-1} (1 + \omega^i x) = 1 - (-x)^d$和@eq:qan-q-binomial在$q = \omega$处出发。定理对$d = 2$给出了什么结果？
:::
