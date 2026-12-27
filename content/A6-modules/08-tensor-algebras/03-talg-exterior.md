---
title: 环上的外代数
---

## 为零的平方

@prop:wedge-construction的构造对每个交换环都成立。A2 是在任意位置除去含有两个相同因子的张量所得出的商；这里用相邻因子的平方，由@eq:talg-anticommute，它们生成同一个理想。设$J$为$T(M)$中由平方$x \otimes x$生成的理想，其中$x \in M$。至于$I$，$J$是它的各分次部分$J_k$（次数为$k$）之和，且$J_0 = J_1 = 0$。

::: definition def:talg-exterior-algebra (环上的外代数)
模$M$的外代数是$\Lambda(M) = T(M)/J$。我们用$x_1 \wedge \dots \wedge x_k$表示$x_1 \otimes \dots \otimes x_k$所在的类。次数为$k$的部分是外幂$\Lambda^k(M) = T^k(M)/J_k$。
:::

::: lean def:talg-exterior-algebra
:::

在$\Lambda(M)$中我们有$x \wedge x = 0$。将$(x + y) \wedge (x + y) = 0$展开得到
$$ x \wedge y = -\, y \wedge x \qquad (x, y \in M) . $$ {#eq:talg-anticommute}
因此交换相邻因子会改变符号，出现重复因子则结果为$0$。

::: pitfall pit:talg-characteristic-two (在特征 2 中，反对易更弱)
不要用@eq:talg-anticommute来定义$\Lambda(M)$。在$\mathbb{F}_2$上，关系$x \otimes y + y \otimes x$变成$x \otimes y - y \otimes x$，所以该商是$S(M)$，其中$x^2 \neq 0$。陷阱在于$2$不是单位：对$M = \mathbb{Z}$，该商是$\mathbb{Z}[x]/(2x^2)$，其中$x^2 \neq 0$，而$\Lambda(\mathbb{Z}) = \mathbb{Z} \oplus \mathbb{Z}$。
:::

一个$k$-线性映射$f$如果满足$f(x_1, \dots, x_k) = 0$当两个相邻输入相等，就称为交替的。这样的$f$在$J_k$上为零，因此给出$\Lambda^k(M)$上的一个线性映射。

## 环上的行列式

公式@eq:det-formula只用到和与积，所以它在交换环上定义了$\det A$。它对列是$n$-线性的，并且是交替的：如果第$i$列和第$j$列相等，就把每个偶置换$\sigma$与$(i\ j) \circ \sigma$配对。配对的两项乘积相同、符号相反，因此相互抵消。

::: theorem thm:talg-exterior-basis (外幂的基)
设$M$是以$e_1, \dots, e_n$为基的自由模。对$\{1, \dots, n\}$的子集$S = \{s_1 < \dots < s_k\}$，令$e_S = e_{s_1} \wedge \dots \wedge e_{s_k}$，其中$e_\varnothing = 1$。则$\Lambda^k(M)$是以所有满足$|S| = k$的$e_S$为基的自由模。因此$\Lambda^k(M)$的秩为$\binom{n}{k}$，对$k > n$有$\Lambda^k(M) = 0$，而$\Lambda(M)$的秩为$2^n$。
:::

::: proof
由 @lem:talg-words 知，$e_{i_1} \wedge \dots \wedge e_{i_k}$ 张成。具有重复下标的项为 $0$，其余项由 @eq:talg-anticommute 得到 $\pm e_S$。关于线性无关性，设 $L_S(x_1, \dots, x_k)$ 为以 $s_1, \dots, s_k$ 为行、$x_1, \dots, x_k$ 为列的矩阵的行列式。它是交替的，因此是 $\Lambda^k(M)$ 上的线性形式，在 $T = S$ 时为 $L_S(e_T) = 1$，且在 $T \neq S$ 时为 $0$。将 $L_S$ 应用于关系 $\sum_T c_T e_T = 0$，得到 $c_S = 0$。
:::

::: lean thm:talg-exterior-basis
:::

同样的张成论证表明：若$M$有$n$个生成元，则当$k > n$时$\Lambda^k(M) = 0$。

## 三个字母

::: example ex:talg-lambda-r3 (用子集描述$R^3$的外代数)
设$M = R^3$。由@thm:talg-exterior-basis，$\Lambda(R^3)$以$8$个乘积为基，
$$ 1, \quad e_1, e_2, e_3, \quad e_{12}, e_{13}, e_{23}, \quad e_{123} , $$
它们对$\{1, 2, 3\}$的每个子集各有一个。若$S$和$T$有公共元素，则$e_S \wedge e_T = 0$。若没有，就用相邻交换把因子排好序；每一对满足$s > t$的$s \in S$和$t \in T$需要一次交换，所以
$$ e_S \wedge e_T = (-1)^{N(S, T)} e_{S \cup T} , \qquad N(S, T) = |\{(s, t) \in S \times T : s > t\}| . $$ {#eq:talg-subset-sign}
例如 $e_2 \wedge e_{13} = -e_{123}$ 和 $e_3 \wedge e_{12} = e_{123}$（@fig:talg-exterior）。
:::

::: figure fig:talg-exterior {fig=a6-talg-exterior width=0.95}
(a) $\Lambda(R^3)$中的乘积$e_S \wedge e_T$；空格为$0$，而形如$\pm e_{S \cup T}$的格取@eq:talg-subset-sign的符号。(b) 把子集画成正方体的顶点。
:::

于是矩阵的列$x$与$y$张成的$x \wedge y$在$\Lambda^2(R^3)$中的系数，是该矩阵的全部$2 \times 2$子式。

## 直和与三个级数

::: proposition prop:talg-exterior-sum (直和的外代数) {lean="none: Mathlib has no splitting of the exterior algebra of a direct sum into tensor products of exterior powers"}
设$M$和$N$是有限秩自由模。则对每个$k$，
$$ \Lambda^k(M \oplus N) \cong \bigoplus_{i + j = k} \Lambda^i(M) \otimes \Lambda^j(N) , $$
其中$(x_1 \wedge \dots \wedge x_i) \otimes (y_1 \wedge \dots \wedge y_j) \mapsto x_1 \wedge \dots \wedge x_i \wedge y_1 \wedge \dots \wedge y_j$。
:::

::: proof
取$M$的基$e_1, \dots, e_m$和$N$的基$e_{m+1}, \dots, e_{m+n}$。把$S$分成$A = S \cap \{1, \dots, m\}$和$B = S \setminus A$。则$e_A \otimes e_B \mapsto e_A \wedge e_B = e_S$，所以由@thm:tnsm-free和@thm:talg-exterior-basis，一组基映到另一组基。
:::

它对所有模$M$和$N$都成立 [@bourbaki1989]。一个幂级数同时记录了三个代数的秩（@fig:talg-hilbert）。

::: proposition prop:talg-hilbert-series (希尔伯特级数) {lean="none: the proof needs the ranks of the graded parts and identities of power series, a long computation that is not in Lean yet"}
设$M$是秩为$n$的自由模。对$A^k = T^k(M)$、$S^k(M)$和$\Lambda^k(M)$，幂级数$\sum_k (\operatorname{rank} A^k)\, t^k$分别是
$$ \frac{1}{1 - nt} , \qquad \frac{1}{(1 - t)^n} , \qquad (1 + t)^n . $$ {#eq:talg-hilbert}
:::

::: proof
秩依次为$n^k$、$\binom{n+k-1}{k}$和$\binom{n}{k}$（由@lem:talg-words、@thm:talg-polynomials、@thm:talg-exterior-basis）。在$1/(1 - t)^n = (1 + t + t^2 + \dots)^n$中，$t^k$的系数统计次数为$k$的单项式的个数。另外两个分别是几何级数和二项式定理。
:::

::: figure fig:talg-hilbert {fig=a6-talg-hilbert width=0.85}
$R^2$的$T^k$、$S^k$和$\Lambda^k$在$k \leq 4$时的秩：依次是$1/(1 - 2t)$、$1/(1 - t)^2$和$(1 + t)^2$中相应幂的系数。
:::

::: check chk:talg-exterior
1. 在$\Lambda(\mathbb{Z}^3)$中，计算$(e_1 + e_3) \wedge (e_2 - e_1)$和$e_{13} \wedge e_2$。
2. 求$\Lambda^2(\mathbb{Z}^4)$的秩，以及偶数部分$\bigoplus_k \Lambda^{2k}(\mathbb{Z}^4)$的秩。
3. 证明在$\mathbb{Z}$上$\Lambda^2(\mathbb{Z}/6) = 0$。
:::
