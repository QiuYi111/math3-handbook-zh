---
title: 练习
---

::: exercise exr:snf-two-by-two {level=1}
求每个矩阵在 $\mathbb{Z}$ 上的 Smith 标准形，并求群 $\mathbb{Z}^2 / N$，其中 $N$ 由各列张成。

1. $\begin{pmatrix} 3 & 6 \\ 9 & 12 \end{pmatrix}$.
2. $\begin{pmatrix} 4 & 10 \\ 6 & 14 \end{pmatrix}$.
3. $\begin{pmatrix} 5 & 0 \\ 0 & 7 \end{pmatrix}$.
:::

::: exercise exr:snf-z4-z6-z9 {level=1}
设 $G = \mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/9$。

1. 求$G$的初等因数和不变因子。
2. $G$与$\mathbb{Z}/12 \oplus \mathbb{Z}/18$是否同构？
:::

::: exercise exr:snf-order-60 {level=1}
列出阶为 $60$ 的阿贝尔群（在同构意义下），并用不变因子和初等因子分别表示每个群。
:::

::: exercise exr:snf-cyclic-sums {level=1}
这些模中哪些是循环模？

1. $\mathbb{Z}/6 \oplus \mathbb{Z}/35$ 和 $\mathbb{Z}/6 \oplus \mathbb{Z}/9$，在 $\mathbb{Z}$ 上。
2. $\mathbb{Q}[x]/(x^2 + 1) \oplus \mathbb{Q}[x]/(x - 1)$，在 $\mathbb{Q}[x]$ 上。
3. $\mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x - 1)$，在 $\mathbb{Q}[x]$ 上。
:::

::: exercise exr:snf-order-360 {level=2}
按不变因子列出阶为 $360$ 的阿贝尔群（在同构意义下）。其中有多少个是循环群？
:::

::: exercise exr:snf-qx-two {level=2}
在 $\mathbb{Q}[x]$ 上，对每个矩阵 $A$ 求 $xI - A$ 的 Smith 标准形，并把模 $V_A$ 表示为循环模的直和。

1. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$.
2. $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$.
3. $A = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix}$.
:::

::: exercise exr:snf-stacked-basis {level=2}
设 $N \subseteq \mathbb{Z}^2$ 由 $(3, 1)$ 和 $(1, 3)$ 张成。求 $N \subseteq \mathbb{Z}^2$ 的堆叠基，验证它们确实有用，并求 $\mathbb{Z}^2 / N$。
:::

::: exercise exr:snf-z3-quotient {level=2}
设 $N \subseteq \mathbb{Z}^3$ 由下列矩阵的列张成
$$ A = \begin{pmatrix} 2 & 4 & 4 \\ -6 & 6 & 12 \\ 10 & -4 & -16 \end{pmatrix} . $$
求$\mathbb{Z}^3 / N$的不变因子和初等因子，并验证其阶为$|\det A|$。
:::

::: exercise exr:snf-index-p {level=2}
设 $p$ 是素数。

1. 证明：在 $\mathbb{Z}^n$ 中指数为 $p$ 的子群 $N$ 包含 $p\mathbb{Z}^n$，且 $\mathbb{Z}^n / N \cong \mathbb{Z}/p$。
2. 证明：指数为 $p$ 的子群对应于 $\mathbb{F}_p^n$ 中维数为 $n - 1$ 的子空间，并且这样的子群有 $(p^n - 1)/(p - 1)$ 个。
3. 对 $n = 2$ 的情况，用 @prop:snf-sublattice-count 核对计数。
:::

::: exercise exr:snf-not-pid {level=2}
在 $R = \mathbb{Z}[x]$ 上，证明 $1 \times 2$ 矩阵 $\begin{pmatrix} 2 & x \end{pmatrix}$ 不等价于任何形如 $\begin{pmatrix} d & 0 \end{pmatrix}$ 的矩阵。因此 @thm:snf-smith 在 $\mathbb{Z}[x]$ 上不成立。
:::

::: exercise exr:snf-subgroups-q {level=3}
1. 证明 $\mathbb{Q}$ 的每个有限生成子群都是循环群。
2. 由此推出 $\mathbb{Q}$ 作为 $\mathbb{Z}$-模不是有限生成的。
3. 证明$\mathbb{Q}$中除了$0$之外没有挠元素。@cor:snf-torsion-free中的哪个假设不成立？
:::

::: exercise exr:snf-unimodular-row {level=3}
设 $R$ 是主理想整环，且 $a_1, \dots, a_n \in R$ 的最大公约数为 $1$。证明存在 $R$ 上的可逆 $n \times n$ 矩阵，其第一行为 $(a_1, \dots, a_n)$。对 $\mathbb{Z}$ 上的 $(6, 10, 15)$ 求一个这样的矩阵。
:::

::: exercise exr:snf-hom-count {level=3}
设 $G = \mathbb{Z}/m_1 \oplus \dots \oplus \mathbb{Z}/m_k$ 和 $H = \mathbb{Z}/n_1 \oplus \dots \oplus \mathbb{Z}/n_l$。

1. 证明 $G \to H$ 的同态数是 $\prod_{i, j} \gcd(m_i, n_j)$。利用 @prop:modh-hom-cyclic。
2. 计算 $\mathbb{Z}/4 \oplus \mathbb{Z}/6 \to \mathbb{Z}/6 \oplus \mathbb{Z}/8$ 的同态数。
3. 证明：两个有限阿贝尔群 $G$ 和 $G'$，若对每个素数幂 $q$ 都有 $|\operatorname{Hom}(\mathbb{Z}/q, G)| = |\operatorname{Hom}(\mathbb{Z}/q, G')|$，则二者同构。
:::

::: exercise exr:snf-sublattice-count {level=3}
设 $n \geq 1$。

1. 证明：满足 $\mathbb{Z}^2 / N \cong \mathbb{Z}/n$ 的子群 $N$（作为 $\mathbb{Z}^2$ 的子群）恰好是满同态 $\mathbb{Z}^2 \to \mathbb{Z}/n$ 的核，并且两个这样的映射核相同当且仅当它们相差 $\mathbb{Z}/n$ 的一个自同构。
2. 证明满同态 $\mathbb{Z}^2 \to \mathbb{Z}/n$ 共有 $n^2 \prod_{p \mid n} (1 - 1/p^2)$ 个。
3. 由此推出这些子群的个数为 $n \prod_{p \mid n} (1 + 1/p)$，并在 $n = 4$ 时对照 @ex:snf-index-four 检验。
:::

::: exercise exr:snf-smith1861 {level=4 source=smith1861}
史密斯的论文@smith1861研究整数矩形矩阵。找出文中通过子式的最大公约数定义矩阵不变量的地方，以及证明矩阵可化为对角形式的地方。把这些陈述与@thm:snf-smith和@prop:snf-minors比较。史密斯的证明用到了@thm:snf-smith的证明中的哪些步骤？
:::

::: exercise exr:snf-frobenius1879 {level=4 source=frobenius1879}
弗罗贝尼乌斯[@frobenius1879]把整数矩阵和多项式矩阵放在一起处理。找出他对不变因子的称呼，以及他证明两个同尺寸矩阵等价当且仅当它们有相同不变因子的地方。将其与用模代替矩阵的@thm:snf-uniqueness的证明作比较。
:::

::: exercise exr:snf-kaplansky1949 {level=4 source=kaplansky1949}
卡普兰斯基@kaplansky1949把这样的交换环$R$称为*初等因子环*：其上的每个矩阵$R$都等价于一个对角矩阵，且对角线上的元素依次相互整除。

1. 阅读论文中的定义，验证主理想整环是初等因子环。
2. 若每个由两个生成元生成的理想都是主理想，则称该整环为*贝祖整环*。证明初等因子整环是贝祖整环。利用矩阵 $\begin{pmatrix} a & b \end{pmatrix}$。
:::

::: exercise exr:snf-compute {level=2 compute=true}
使用包 `examples/A4/smith`。

1. 求$6 \times 6$矩阵 $G$ 的史密斯标准形，其元素为 $\gcd(i, j)$。验证不变因子的乘积为 $\det G = \varphi(1)\varphi(2)\cdots\varphi(6) = 32$，其中 $\varphi$ 是欧拉函数。
2. 对 $8 \times 8$ 矩阵做同样的事，并作比较。
3. 随机选取$2 \times 2$矩阵，其元素取自$-10$到$10$，保留满足$\det A \neq 0$的矩阵。估计其中 $\mathbb{Z}^2 / A\mathbb{Z}^2$ 是循环群的比例。将其与 $1/\zeta(4) = 90/\pi^4 \approx 0.924$ 比较，后者是最大公约数为$1$的整数四元组的密度。
:::

## 讨论一下

- 结构定理有两种形式：按不变因子和按初等因子。与朋友讨论哪种形式更容易统计给定阶数的群的数量，哪种形式更容易读出最少生成元的个数。
- @thm:snf-smith的证明只需要每一对元素的最大公因数都能表示成二者的组合。讨论在$\mathbb{Z}[x]$上证明会在哪里失效，以及为什么需要长度$\ell(a)$。
- 在域上每个模都是自由的，结构定理只说明向量空间有维数。请说明：定理在$\mathbb{Z}$上给出了什么新信息，在$F[x]$上又给出了什么。
- 一个小项目：对每个不超过 $200$ 的 $n$，数出阶为 $n$ 的阿贝尔群的个数，并找出群的数量最多的那个 $n$。
