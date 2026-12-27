---
title: 分数理想与因式分解
---

为了分解理想，我们需要用理想来做除法。像$\tfrac12 P$这样的商不再属于环内，因此我们允许分母。本节中，$A$是一个整环，其分式域为$K$。

::: definition def:dede-fractional (分数理想)
$A$的一个**分数理想**是一个$A$-子模$I$ ⊆ $K$，使得对某个非零的$a \in A$，有$aI \subseteq A$。当对某个$\alpha \in K$有$I = \alpha A$时，称它是主分数理想。
:::

::: lean def:dede-fractional
:::

$A$的理想是分数理想，此时$a = 1$。$K$的有限生成子模是分数理想：取一个公分母即可。若$A$是诺特环，则反之亦然，因为$I \cong aI$是$A$的理想。乘积$IJ$是所有有限和，每项形如$\alpha\beta$，其中$\alpha \in I$、$\beta \in J$。分数理想的乘积、和与交仍是分数理想。

::: definition def:dede-invertible (可逆理想)
一个分数理想$I$是一个**可逆理想**，当且仅当存在一个分数理想$J$，使得$IJ = A$。
:::

::: lean def:dede-invertible
:::

对于非零分式理想$I$，设
$$ I^{-1} = \{\beta \in K : \beta I \subseteq A\} . $$ {#eq:dede-inverse}
这是一个分数理想，因为对每个非零$\alpha \in I$都有$\alpha I^{-1} \subseteq A$，并且$\alpha$的适当倍数是非零的$A \cap I$中的元素。总有$II^{-1} \subseteq A$。若$IJ = A$，则$J = I^{-1}$：我们有$J \subseteq I^{-1}$，且$I^{-1} = I^{-1}IJ \subseteq AJ = J$。例如在$\mathbb{Z}[\sqrt{-5}]$中，等式$P^2 = (2)$给出$P^{-1} = \tfrac12 P$。

::: lemma lem:dede-invertible (可逆理想是有限生成的投射模)
设$I$是$A$的一个可逆分数理想。则$I$是有限生成的投射$A$-模。
:::

::: proof
由$1 \in II^{-1}$，存在$\alpha_i \in I$和$\beta_i \in I^{-1}$，使得$\alpha_1\beta_1 + \dots + \alpha_n\beta_n = 1$。对$\alpha \in I$，有$\alpha = \sum_i (\alpha\beta_i)\alpha_i$，且$\alpha\beta_i \in A$。所以$\alpha_i$生成$I$。映射$I \to A^n$、$\alpha \mapsto (\alpha\beta_i)_i$与$A^n \to I$、$(c_i)_i \mapsto \sum_i c_i\alpha_i$复合后得到$I$的恒等映射。所以$I$是$A^n$的直和因子，从而是投射模（A6，@thm:proj-equivalent）。
:::

::: lean lem:dede-invertible
:::

反之，非零的投射分数理想$I$是可逆的。每个同态$f \colon I \to A$都是乘以某个$I^{-1}$中的元素，因为$f(\alpha)/\alpha$对所有非零的$\alpha \in I$都相同。因此，对偶基（A6，@exr:proj-dual-basis）给出$\alpha_i \in I$和$\beta_i \in I^{-1}$，使得$\sum_i \alpha_i\beta_i = 1$。

::: theorem thm:dede-invertible (用可逆理想刻画 Dedekind 环)
一个整环$A$是 Dedekind 环，当且仅当$A$的每个非零分数理想都是可逆的。
:::

::: proof
*Dedekind 环可逆。* 设$I \ne 0$是一个分数理想。由于$A$是诺特环，$I$由某些$\alpha_1, \dots, \alpha_n$生成，我们取它们非零。假设理想$II^{-1}$不等于$A$。那么它含于某个极大理想$\mathfrak{m}$，且$\mathfrak{m} \ne 0$，因为$II^{-1} \ne 0$。所以由@prop:dede-local，$A_{\mathfrak{m}}$是一个离散赋值环。将生成元排序，使$v_{\mathfrak{m}}(\alpha_1)$取最小值。则对所有$i$，有$\alpha_i/\alpha_1 \in A_{\mathfrak{m}}$。取公分母，有$\alpha_i/\alpha_1 = a_i/s$，其中$a_i \in A$且$s \in A \setminus \mathfrak{m}$。因此对所有$i$，有$(s/\alpha_1)\alpha_i = a_i \in A$，即$s/\alpha_1 \in I^{-1}$。于是$s = \alpha_1 \cdot (s/\alpha_1) \in II^{-1} \subseteq \mathfrak{m}$，矛盾。

*可逆蕴含 Dedekind。* 每个非零理想都由@lem:dede-invertible有限生成，所以$A$是诺特环。

设$\alpha \in K$在$A$上整。则$I = A[\alpha]$是有限生成$A$-模，因此是非零分数理想，且$I^2 = I$，因为它是环。乘以$I^{-1}$得$I = A$。所以$\alpha \in A$，且$A$是整闭的。

设$\mathfrak{p}$是非零素理想，$\mathfrak{m} \supseteq \mathfrak{p}$是极大理想。则$J = \mathfrak{m}^{-1}\mathfrak{p} \subseteq \mathfrak{m}^{-1}\mathfrak{m} = A$是理想，且$\mathfrak{p} = \mathfrak{m}J$。由于$\mathfrak{p}$是素理想，故$\mathfrak{m} \subseteq \mathfrak{p}$或$J \subseteq \mathfrak{p}$。在第二种情形下，$\mathfrak{m}^{-1}\mathfrak{p} \subseteq \mathfrak{p}$，乘以$\mathfrak{p}^{-1}$得$\mathfrak{m}^{-1} \subseteq A$。于是$A = \mathfrak{m}\mathfrak{m}^{-1} \subseteq \mathfrak{m}$，这是不可能的。所以$\mathfrak{p} = \mathfrak{m}$是极大理想，且$\dim A \le 1$。
:::

::: lean thm:dede-invertible
:::

因此，Dedekind 环的非零分数理想在乘法下构成阿贝尔群。在这个群中，包含关系就是整除关系：对非零理想$I \subseteq J$，有$I = JC$，其中理想$C = J^{-1}I \subseteq A$。

## 理想分解的唯一性

::: theorem thm:dede-factorization (理想分解的唯一性)
设$A$是一个戴德金环。

1. $A$的每个非零理想都是非零素理想的乘积$\mathfrak{p}_1 \cdots \mathfrak{p}_r$，其中$r \ge 0$，且这些因子在次序之外是唯一的。
2. 每个非零分数理想都可写成非零素理想的乘积$I = \prod_{\mathfrak{p}} \mathfrak{p}^{n_{\mathfrak{p}}}$，其中的指数$n_{\mathfrak{p}} \in \mathbb{Z}$唯一，且除有限个外均为$0$。这里$n_{\mathfrak{p}} = v_{\mathfrak{p}}(I)$，其中
$$ v_{\mathfrak{p}}(I) = \min\{v_{\mathfrak{p}}(\alpha) : \alpha \in I, \ \alpha \ne 0\} . $$ {#eq:dede-ideal-valuation}
:::

::: lean thm:dede-factorization
:::

空积是$A$。对于域，$A$是唯一的非零分数理想，定理也不再给出更多内容。

::: proof
1. *存在性。* 假设有某个非零理想不是这种乘积。由于$A$是诺特环，这类理想中存在极大者，记为$I$。因为$A$是空积，所以$I \ne A$，从而对某个极大理想$\mathfrak{m} \ne 0$，有$I \subseteq \mathfrak{m}$。于是$I \subseteq \mathfrak{m}^{-1}I \subseteq A$。若$\mathfrak{m}^{-1}I = I$，乘以$I^{-1}\mathfrak{m}$得$A = \mathfrak{m}$，这是不可能的。所以$\mathfrak{m}^{-1}I$严格大于$I$，且它是非零素理想的乘积。于是$I = \mathfrak{m} \cdot \mathfrak{m}^{-1}I$也是，矛盾。

   *唯一性。* 设$\mathfrak{p}_1 \cdots \mathfrak{p}_r = \mathfrak{q}_1 \cdots \mathfrak{q}_s$。若$r = 0$，乘积为$A$，所以$s = 0$。若$r > 0$，乘积不是$A$，所以$s > 0$。则$\mathfrak{p}_1$包含$\mathfrak{q}_1 \cdots \mathfrak{q}_s$，从而包含某个$\mathfrak{q}_j$。两者都是极大理想，所以$\mathfrak{p}_1 = \mathfrak{q}_j$。乘以$\mathfrak{p}_1^{-1}$，并对$r$归纳。

2. 选取非零的$a \in A$，使得$aI \subseteq A$。则由第1部分，$I = (aI)(a)^{-1}$是两个素理想乘积之商。$I$的两个这样的表达式，各乘以一个公共的素理想乘积后，在第1部分中成为相等的乘积。所以指数唯一。为得到该公式，在$\mathfrak{p}$处局部化。对素理想$\mathfrak{q} \ne \mathfrak{p}$，有$\mathfrak{q} \not\subseteq \mathfrak{p}$，所以$\mathfrak{q}A_{\mathfrak{p}} = A_{\mathfrak{p}}$。因此$IA_{\mathfrak{p}} = (\mathfrak{p}A_{\mathfrak{p}})^{n_{\mathfrak{p}}} = \{\alpha \in K : v_{\mathfrak{p}}(\alpha) \ge n_{\mathfrak{p}}\}$。$I$的元素在$A_{\mathfrak{p}}$上生成$IA_{\mathfrak{p}}$，所以$I$上的最小值为$n_{\mathfrak{p}}$。
:::

对于非零的$\alpha \in K$，我们有$v_{\mathfrak{p}}(\alpha A) = v_{\mathfrak{p}}(\alpha)$，因此$v_{\mathfrak{p}}(\alpha) \ne 0$仅对有限个$\mathfrak{p}$成立。指数将理想算术转化为整数算术。对于非零的分数理想$I$和$J$以及每一个非零素理想$\mathfrak{p}$：
$$ v_{\mathfrak{p}}(IJ) = v_{\mathfrak{p}}(I) + v_{\mathfrak{p}}(J), \quad v_{\mathfrak{p}}(I + J) = \min(v_{\mathfrak{p}}(I), v_{\mathfrak{p}}(J)), \quad v_{\mathfrak{p}}(I \cap J) = \max(v_{\mathfrak{p}}(I), v_{\mathfrak{p}}(J)) . $$ {#eq:dede-exponents}
$I \subseteq J$ 也恰好成立，当且仅当 $v_{\mathfrak{p}}(I) \ge v_{\mathfrak{p}}(J)$ 对所有 $\mathfrak{p}$ 成立，因为两者都说明 $IJ^{-1}$ 是 $A$ 的理想。$I + J$ 和 $I \cap J$ 的规则随之成立，因为它们分别是包含两者且最小的分数理想和位于两者之间的最大的分数理想。

在$\mathbb{Z}[\sqrt{-5}]$中，该定理解释了@eq:dede-six。理想$(6)$以一种方式为$P^2QQ'$，而@fig:dede-factorization说明了数$6$的两种分解如何将同样的四个因子分组。

::: figure fig:dede-factorization {fig=a7-dede-factorization width=0.8}
$(6)$在$\mathbb{Z}[\sqrt{-5}]$中的两棵树。从中间的四个素因子$P, P, Q, Q'$向上看，它们被分为$(2) = P^2$和$(3) = QQ'$。向下看，它们被分为$(1 + \sqrt{-5}) = PQ$和$(1 - \sqrt{-5}) = PQ'$。两种分组最终都归结为$(6)$。
:::

## 近似与两个生成元

::: proposition prop:dede-crt (指定余数与指定赋值)
设$A$是一个戴德金环，$\mathfrak{p}_1, \dots, \mathfrak{p}_r$是不同的非零素理想。

1. 对$a_i \in A$和整数$n_i \ge 0$，存在$a \in A$，使得对所有$i$都有$a \equiv a_i \pmod{\mathfrak{p}_i^{n_i}}$。
2. 设$I$为一个非零的分式理想。存在一个非零的$\alpha \in I$，使得对所有$i$都有$v_{\mathfrak{p}_i}(\alpha) = v_{\mathfrak{p}_i}(I)$。
:::

::: proof
1. 这些$\mathfrak{p}_i$是不同的极大理想，因此幂次$\mathfrak{p}_i^{n_i}$两两互素（A4，@lem:rcrt-coprime-product）。应用中国剩余定理（A4，@thm:rcrt-crt）。
2. 将$I$乘以$A$的一个非零元素后，可假设$I \subseteq A$。把整除$I$的素理想加入列表，并令$n_i = v_{\mathfrak{p}_i}(I)$。若列表为空，则$I = A$，此时$\alpha = 1$即可。否则选取$a_i \in \mathfrak{p}_i^{n_i}$满足$a_i \notin \mathfrak{p}_i^{n_i + 1}$。这是可行的，因为两个素理想的幂次不同，由唯一分解性可知。由第1部分，存在$\alpha \in A$，使对所有$i$都有$\alpha \equiv a_i \pmod{\mathfrak{p}_i^{n_i + 1}}$。于是$\alpha$属于$\mathfrak{p}_i^{n_i}$而不属于$\mathfrak{p}_i^{n_i + 1}$，因此$\alpha \ne 0$且$v_{\mathfrak{p}_i}(\alpha) = n_i$。对其他所有素理想$v_{\mathfrak{p}}(\alpha) \ge 0 = v_{\mathfrak{p}}(I)$。所以$\alpha A \subseteq I$。
:::

::: lean prop:dede-crt
:::

::: proposition prop:dede-two-generators (两个生成元)
设$A$为 Dedekind 域，$I$为非零分式理想且$\alpha \in I$非零。则存在$\beta \in I$，使得$I = \alpha A + \beta A$成立。
:::

::: proof
只有有限多个素理想$\mathfrak{p}$满足$v_{\mathfrak{p}}(\alpha) \ne v_{\mathfrak{p}}(I)$。由@prop:dede-crt，存在$\beta \in I$，使得在每个这样的素理想处都有$v_{\mathfrak{p}}(\beta) = v_{\mathfrak{p}}(I)$。由@eq:dede-exponents，在每个非零素理想$\mathfrak{p}$处都有$v_{\mathfrak{p}}(\alpha A + \beta A) = \min(v_{\mathfrak{p}}(\alpha), v_{\mathfrak{p}}(\beta)) = v_{\mathfrak{p}}(I)$。因此这两个理想相等。
:::

::: lean prop:dede-two-generators
:::

第一个生成元可以自由选择。在@fig:dede-two-generators中它是$3 \in Q$。

::: figure fig:dede-two-generators {fig=a7-dede-two-generators width=0.62}
理想$Q = (3, 1 + \sqrt{-5})$用填满的点构成的格表示，其两个生成元用箭头标出。环中$3$的倍数被圈出。它们构成格$3\mathbb{Z}[\sqrt{-5}]$，在$Q$中的指数为$3$，第二个生成元位于这个格之外。
:::

## 理想作为格

设$d$为不是平方数的整数。$\mathbb{Z}[\sqrt d]$的非零理想是$\mathbb{Z} \oplus \mathbb{Z}\sqrt d$中指数有限的子格。由A4，@prop:snf-sublattice-count，在交换两个坐标后，它恰有一组基$a$、$b + c\sqrt d$，其中$a, c > 0$且$0 \le b < a$，其指数为$ac$。我们称它为标准形$[a, b, c]$。例如$P = [2, 1, 1]$、$Q = [3, 1, 1]$、$Q' = [3, 2, 1]$和$(2) = [2, 0, 2]$。两个理想的乘积由基元素两两乘积的四个元素在$\mathbb{Z}$上生成，所以计算机可以用行变换来检验$P^2 = (2)$。

::: algorithm alg:dede-lattice (理想 $\mathbb{Z}[\sqrt d]$ 的乘积)
输入：$I$和$J$两个处于标准形的非零理想。输出：$IJ$的标准形。

```go file=examples/A7/dedekind/dedekind.go region=product
w := []Elem{ // the products of the basis elements
    {i.A * j.A, 0},
    {i.A * j.B, i.A * j.C},
    {j.A * i.B, j.A * i.C},
    {i.B*j.B + d*i.C*j.C, i.B*j.C + i.C*j.B},
}
return hermite(w, d) // row operations give the Hermite form
```
:::

::: check chk:dede-fractional
1. 在$\mathbb{Z}[\sqrt{-5}]$中，求一个理想，使它的倍数为$Q^{-1}$。
2. 在$\mathbb{Z}$中，将分数理想$\tfrac{12}{5}\mathbb{Z}$表示为素数幂的乘积。
3. 在整环$k[x, y]$中，对$I = (x, y)$求$I^{-1}$。$I$可逆吗？
:::
