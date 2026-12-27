---
title: 多项式环与微分形式
---

## 霍赫希尔德同调

双模 $M$ 也是右 $A^e$-模，其中 $m(a \otimes b) = bma$。$A$ 的**霍赫希尔德同调**是
$$ HH_n(A, M) = \operatorname{Tor}_n^{A^e}(M, A), \qquad HH_n(A) = HH_n(A, A) . $$ {#eq:lieh-homology}
用这个解析 @eq:lieh-bar 时，它就是项为 $M \otimes_k A^{\otimes n}$、微分为下的复形的同调
$$ \begin{aligned} b(m \otimes a_1 \otimes \dots \otimes a_n) = {} & ma_1 \otimes a_2 \otimes \dots \otimes a_n + \sum_{i=1}^{n-1} (-1)^i m \otimes \dots \otimes a_ia_{i+1} \otimes \dots \\ & + (-1)^n a_nm \otimes a_1 \otimes \dots \otimes a_{n-1} . \end{aligned} $$ {#eq:lieh-b-homology}
对于$n = 1$这是$m \otimes a \mapsto ma - am$。因此$HH_0(A) = A/[A, A]$，其中$[A, A]$是所有$ab - ba$的张成空间。对于矩阵而言，这就是迹（@exr:lieh-trace）。

## 多项式环

::: theorem thm:lieh-polynomial (多项式环) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
设 $S = k[x_1, \dots, x_n]$。则对所有 $q$，$HH_q(S)$ 和 $HH^q(S)$ 都同构于 $S \otimes_k \Lambda^q(k^n)$。所以它们是自由的 $S$-模，秩为 $\binom{n}{q}$。
:::

::: proof
我们有 $S^e = S \otimes_k S = k[x_1, \dots, x_n, y_1, \dots, y_n]$，其中 $y_i$ 是第二个因子中的 $x_i$。乘积 $S^e \to S$ 是满射，其核由 $x_1 - y_1, \dots, x_n - y_n$ 生成。这些元素与 $y_1, \dots, y_n$ 同样是一个多项式环的变量，所以它们构成正则序列。由 @thm:exto-koszul-regular，其Koszul复形 $K$ 是 $S$ 的自由 $S^e$-模解析，其中 $K_q = S^e \otimes_k \Lambda^q(k^n)$。在模 $S$ 上，每个 $x_i - y_i$ 都作用为 $0$。所以 $S \otimes_{S^e} K$ 和 $\operatorname{Hom}_{S^e}(K, S)$ 的所有微分都是 $0$。
:::

记 $dx_1, \dots, dx_n$ 为同调情形下 $k^n$ 的基。那么 $HH_q(S)$ 中的元素是*微分形式* $\sum g\,dx_{i_1} \wedge \dots \wedge dx_{i_q}$，其中 $g \in S$，如 @fig:lieh-koszul 所示。$HH^1(S)$ 的基由导子 $\partial/\partial x_i$ 组成。

::: figure fig:lieh-koszul {fig=a10-lieh-koszul width=0.9}
$S = k[x_1, x_2]$ 在 $S \otimes_k S$ 上的Koszul解析，其中 $u_i = x_i - y_i$。与 $S$ 作张量积后，每个 $u_i$ 都是 $0$，各项分别是函数、次数为 $1$ 的形式和次数为 $2$ 的形式。
:::

当这些方程的零点构成光滑簇时，同样成立。设 $A = k[x_1, \dots, x_n]/(f_1, \dots, f_c)$，并假设矩阵 $(\partial f_i/\partial x_j)$ 的 $c$ 阶子式生成理想 $A$。设 $\Omega^1_A$ 是以 $dx_1, \dots, dx_n$ 为生成元、以 $\sum_j (\partial f_i/\partial x_j)\,dx_j = 0$ 为关系的 $A$-模。对 $a \in A$，令 $da = \sum_j (\partial a/\partial x_j)\,dx_j$。

::: theorem thm:lieh-hkr (霍赫希尔德、科斯坦特和罗森堡) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
对于上述$A$而言，该映射
$$ a_0\,da_1 \wedge \dots \wedge da_q \mapsto \sum_{\pi} \operatorname{sgn}(\pi)\, a_0 \otimes a_{\pi(1)} \otimes \dots \otimes a_{\pi(q)} , $$ {#eq:lieh-hkr}
是对 $1, \dots, q$ 的所有置换 $\pi$ 求和得到的，对每个 $q \geq 0$ 都给出一个同构 $\Lambda^q_A(\Omega^1_A) \to HH_q(A)$。
:::

我们不证明这个定理。第一个证明见 [@hochschildkostantrosenberg1962]，光滑代数的证明见 [@loday1998，第3.4节]。

## 一个重数为二的点

代数$A = k[x]/(x^2)$不满足导数的条件，因为$2x$不能生成$A$。

::: proposition prop:lieh-dual-numbers (对偶数) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
设 $A = k[x]/(x^2)$。若 $2 \neq 0$ 在 $k$ 中，则 $HH^0(A), HH^1(A), HH^2(A), \dots$ 的维数为 $2, 1, 1, 1, \dots$。若 $2 = 0$ 在 $k$ 中，则它们的维数为 $2, 2, 2, 2, \dots$。群 $HH_n(A)$ 具有相同的维数。
:::

::: proof
这里 $A^e = k[x, y]/(x^2, y^2)$，维数为 $4$。我们有 $(x - y)(x + y) = 0$。每个理想 $(x - y)$ 和 $(x + y)$ 的维数都是 $2$，其基分别为 $x - y, xy$ 和 $x + y, xy$。因此，$x - y$ 的核的维数是 $4 - 2 = 2$，且包含 $(x + y)$，故它是 $(x + y)$。同样地，$x + y$ 的核是 $(x - y)$。$A^e \to A$ 的核是 $(x - y)$。所以
$$ \cdots \xrightarrow{x - y} A^e \xrightarrow{x + y} A^e \xrightarrow{x - y} A^e \to A \to 0 $$ {#eq:lieh-periodic}
是一个自由解析。在 $A$ 上，元素 $x - y$ 的作用为 $0$，而 $x + y$ 的作用为 $2x$。所以 $\operatorname{Hom}_{A^e}(-, A)$ 给出复形 $A \to A \to A \to \cdots$，其映射为 $0, 2x, 0, 2x, \dots$；与 $A$ 作张量积，则在另一方向得到相同的映射。若 $2 \neq 0$，则 $2x$ 的核与像都是 $kx$，维数为 $1$。若 $2 = 0$，则所有映射都是 $0$。
:::

::: algorithm alg:lieh-hochschild (由结构常数计算霍赫希尔德上同调)
输入：数 $c_{ij}^l$，满足 $e_ie_j = \sum_l c_{ij}^le_l$，其中 $e_1, \dots, e_r$ 是 $A$ 的一组基，以及一个次数 $N$。输出：对 $n \leq N$ 的 $\dim HH^n(A)$。

1. 对 $n \leq N + 1$，给各对 $(I, l)$ 编号，其中 $I$ 是从 $1$ 到 $r$ 的 $n$ 个指标组成的列表。上链 $f$ 是 $e_l$ 在 $f(e_{i_1}, \dots, e_{i_n})$ 中系数的列表。共有 $r^{n+1}$ 个。
2. 对于$n \leq N$，写出$b\colon C^n \to C^{n+1}$由@eq:lieh-b表示的矩阵。
3. 当秩 $r_n$ 和 $r_{-1} = 0$ 返回时，对每个 $n$ 返回 $r^{n+1} - r_n - r_{n-1}$。
:::

矩阵有 $r^{n+2}$ 行，所以这适用于小情形。函数 `Hochschild` 作用于 `examples/A10/lieh` 会给出 $\mathbb{Q}$ 上的结果：

| 代数 | $HH^0$ | $HH^1$ | $HH^2$ | $HH^3$ |
| --- | --- | --- | --- | --- |
| $k \times k$ | 2 | 0 | 0 | 0 |
| $k[x]/(x^2)$ | 2 | 1 | 1 | 1 |
| $k[x]/(x^2 - 1)$ | 2 | 0 | 0 | 0 |
| $M_2(k)$ | 1 | 0 | 0 | 0 |

::: check chk:lieh-forms
1. 计算上三角$2 \times 2$矩阵的$HH_0(A)$。
2. @eq:lieh-hkr对$S = k[x]$和$q = 1$分别给出什么结果？
3. 在特征为$2$的情况下，求$k[x]/(x^2 - 1)$中$\dim HH^n$对所有$n$的值。
:::
