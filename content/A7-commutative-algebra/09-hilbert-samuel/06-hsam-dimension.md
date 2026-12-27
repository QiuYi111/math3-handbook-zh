---
title: 维数定理
---

三角形的一边尚待处理：维数为$d$的环有一个由$d$个生成元生成的定义理想。第7章已作为高度定理的逆命题证明了这一点。该证明用到极小素理想、符号幂和素理想回避，不涉及希尔伯特函数，所以下面的论证不存在循环论证。

::: theorem thm:hsam-dimension (局部环的维数定理)
设$(A, \mathfrak{m}, k)$是诺特局部环。则
$$ \dim A = d(A) = \delta(A) . $$
:::

::: proof
由@prop:hsam-dim-le-d和@prop:hsam-d-le-delta得$\dim A \le d(A) \le \delta(A)$，且这些数有限。只需再证$\delta(A) \le \dim A$。设$d = \dim A$。这是$\mathfrak{m}$的高度，因为$A$的每个素理想都包含$\mathfrak{m}$。由@thm:kpit-converse，存在$x_1, \dots, x_d \in \mathfrak{m}$，使得在包含$\mathfrak{q} = (x_1, \dots, x_d)$的素理想中$\mathfrak{m}$极小。所有素理想都包含$\mathfrak{m}$，因此$\mathfrak{m}$是$\mathfrak{q}$上方唯一的素理想。所以$\mathfrak{q}$是由$d$个生成元生成的定义理想，且$\delta(A) \le d$。当$d = 0$时，这说明$\mathfrak{q} = 0$是定义理想。
:::

::: lean thm:hsam-dimension
:::

这就是**局部环的维数定理**。它有三方面用途：定义理想给出维数的上界，素理想链给出维数的下界，而计数则给出精确值。对$R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$，@prop:hsam-hypersurface-lengths的计数次数为$r$，所以$\dim R = r$。对过原点的超曲面$R/(f)$，计数次数为$r - 1$，因为两个二项式系数之差消去了最高次项。

该定理也解释了@sec:hsam-opening的观察结果。设$S$是一个带格的环，包含$S_0 = k$，由$S_1$中的有限多个元素生成，令$A$为其在$S_+$处的局部化。根据@lem:hsam-vertex和@eq:hsam-sum，有$\ell(A/\mathfrak{m}^n) = \sum_{i < n} H_S(i)$。若$P_S = 0$，则对充分大的$n$，有$S_n = 0$，因此$A$具有有限长度，且$\dim A = 0$成立。该级数则为一个多项式，具有阶为$0$的极点。若$P_S \ne 0$，则@lem:hsam-difference给出
$$ \dim A = d(A) = \deg P_S + 1 , $$ {#eq:hsam-vertex-dimension}
由@thm:hsam-hilbert可知，这是$c$，即在$t = 1$处$\operatorname{HS}_S(t)$的极点的阶。对于扭三次曲线$P_S = 3n + 1$，该曲线上的锥面是曲面：它在顶点处的局部环的维数为$2$。

由中山引理，$\mathfrak{m}$由$\dim_k \mathfrak{m}/\mathfrak{m}^2$个元素生成，且不能由更少的元素生成（A6，@prop:jrad-minimal-generators）。因此
$$ \dim A = \delta(A) \le \dim_k \mathfrak{m}/\mathfrak{m}^2 . $$ {#eq:hsam-embedding}
取等号的环是第11章的主题。

## 模

::: corollary cor:hsam-module-dimension (模的增长)
设$M \ne 0$是有限生成的$A$-模，其零化子为$I = \{a \in A : aM = 0\}$。则$d(M) = \dim A/I$。
:::

::: proof
放入 $B = A/I$。则 $M$ 是一个 $B$-模，且 $\mathfrak{m}$ 的幂与 $B$ 的极大理想在其中的作用方式相同。设 $u_1, \dots, u_s$ 生成 $M$。满射 $B^s \to M$ 给出 $\ell(M/\mathfrak{m}^nM) \le s\,\ell(B/\mathfrak{m}^nB)$，因此 $d(M) \le d(B)$。映射 $B \to M^s$、$b \mapsto (bu_1, \dots, bu_s)$ 是单射，因为只有 $0 \in B$ 能杀死 $M$ 的全部元素。由 @lem:hsam-additive 得到 $d(B) \le d(M^s) = d(M)$。现在由 @thm:hsam-dimension 得到 $d(B) = \dim B$。
:::

::: lean cor:hsam-module-dimension
:::

## 完备化

::: corollary cor:hsam-completion (完备化保持维数)
设$\hat{A}$是$A$的$\mathfrak{m}$-进完备化。则$\dim \hat{A} = \dim A$，且$A$与$\hat{A}$具有相同的希尔伯特-塞缪尔函数。
:::

::: proof
由@thm:acmp-noetherian，环$\hat{A}$是诺特环。由@prop:acmp-local，它是局部环，极大理想为$\mathfrak{m}\hat{A}$，其$n$次幂为$\mathfrak{m}^n\hat{A}$。由@prop:acmp-complete
$$ \hat{A}/\mathfrak{m}^n\hat{A} \cong A/\mathfrak{m}^n \qquad \text{for all } n \ge 1 . $$
$\hat{A}/\mathfrak{m}^n\hat{A}$的每个$\hat{A}$-子模都是$A$-子模，反之亦然，因为映射$A \to \hat{A}/\mathfrak{m}^n\hat{A}$是满射。因此对所有$n$，长度$d(\hat{A}) = d(A)$相等。由@thm:hsam-dimension得维数相等。
:::

::: lean cor:hsam-completion
:::

因此$\dim k[[x_1, \dots, x_r]] = r$，且$\dim \mathbb{Z}_p = 1$。完备化中，节点$y^2 = x^2(1 + x)$在$k$中当$2 \ne 0$时分裂为两支，但其维数保持为$1$。

## 一个方程

::: proposition prop:hsam-hypersurface (除以一个元素)
设$(A, \mathfrak{m}, k)$为诺特局部环，且$f \in \mathfrak{m}$。

1. $\dim A - 1 \le \dim A/(f) \le \dim A$.
2. $\dim A/(f) = \dim A - 1$成立当且仅当$f$不包含于任何满足$\dim A/\mathfrak{p} = \dim A$的素理想$\mathfrak{p}$中。
3. 若$f$是非零因子，则$\dim A/(f) = \dim A - 1$。
:::

::: proof
1. $A/(f)$的素理想就是$A$中包含$f$的素理想，这给出第二个不等式。对第一个不等式，设$B = A/(f)$和$j = \delta(B)$。令$y_1, \dots, y_j \in \mathfrak{m}$映射为$B$的一个定义理想的生成元。则$A/(y_1, \dots, y_j, f)$是阿廷环。于是$\delta(A) \le j + 1$，且对$A$和$B$有@thm:hsam-dimension，从而得到结论。
2. 若这样的$\mathfrak{p}$包含$f$，则$\dim A/(f) \ge \dim A/\mathfrak{p} = \dim A$。反之，设$\dim A/(f) = \dim A$。$A/(f)$中这么长的链从$A$的一个包含$f$的素理想$\mathfrak{p}$出发，且$\dim A/\mathfrak{p} = \dim A$。结合第1部分即得结论。
3. 满足$\dim A/\mathfrak{p} = \dim A$的素理想$\mathfrak{p}$是极小的，因为更小的素理想会给出更长的链。极小素理想是$A$的相伴素理想（@thm:pdec-ass-supp），所以其中每个元素都是零因子（@thm:pdec-zero-divisors）。因此$f \notin \mathfrak{p}$，第2部分适用。
:::

::: lean prop:hsam-hypersurface
:::

第3部分的逆命题不成立。设$A$是$k[x, y]/(x^2, xy)$在原点处的局部环。它唯一的极小素理想是$(x)$，且$\dim A = 1$。元素$y$是零因子，因为$xy = 0$，但它不在$(x)$中，且$\dim A/(y) = 0$。假设$f \in \mathfrak{m}$也很重要。若$f$是单位，则商环是零环，维数为$-\infty$。

::: check chk:hsam-dimension
1. 求$k[x, y, z]/(xy, xz)$在原点处的局部环的维数，以及它分别对$x$、$y$和$x - y$的商环的维数。
2. 设$f, g \in k[x, y, z]$在原点处为零。证明$k[x, y, z]/(f, g)$在原点处的局部环的维数至少为$1$。
3. @eq:hsam-embedding对节点给出了$\dim A$的什么上界？是否取等号？
:::
