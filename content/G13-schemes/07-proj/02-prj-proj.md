---
title: 分次环的 Proj
---

## 齐次素理想

设$S_\bullet = \bigoplus_{n \ge 0} S_n$为一个环（@def:hsam-graded-ring），它按次数分次。理想$S_+$由所有正次数元素生成。它是$S_\bullet$的**无关理想**。对于$S_\bullet = k[x_0, \dots, x_n]$，它等于$(x_0, \dots, x_n)$，其唯一的零点是向量$0$，而它不是$\mathbb{P}^n$的点。

设$f$是次数为$d \ge 1$的齐次元素。环$S_f$按所有整数分次，$a/f^m$的次数为$\deg a - md$。其中次数为$0$的部分是环
$$ S_{(f)} = \{ a/f^m : m \ge 0, \ a \in S_{md} \} \subseteq S_f . $$ {#eq:prj-degree-zero}

::: definition def:prj-proj (集合 Proj 及其拓扑)
作为集合，$\operatorname{Proj} S_\bullet$由$S_\bullet$的齐次素理想$\mathfrak{p}$组成，且满足$S_+ \not\subseteq \mathfrak{p}$。对于齐次理想$I$和齐次元素$f$，我们定义
$$ V_+(I) = \{ \mathfrak{p} : I \subseteq \mathfrak{p} \} , \qquad D_+(f) = \{ \mathfrak{p} : f \notin \mathfrak{p} \} . $$ {#eq:prj-topology}
$\operatorname{Proj} S_\bullet$的闭集是集合$V_+(I)$。
:::

::: lean def:prj-proj
:::

这是谱的子空间拓扑。齐次理想$\mathfrak{p}$包含一个理想，当且仅当它包含该理想的全部齐次部分。因此，$V_+(I)$是$f \in I$为齐次元素时各集合$V_+(f)$的交，而集合$D_+(f)$构成一组基。其中$f$为*正*次数的情况就够了。设$f$的次数为$0$，且$\mathfrak{p} \in D_+(f)$。存在一个正次数的齐次元素$g$不属于$\mathfrak{p}$，此时$\mathfrak{p} \in D_+(fg) \subseteq D_+(f)$。这由素理想$D_+(f) \cap D_+(g) = D_+(fg)$的定义得出。

要检验齐次理想$\mathfrak{p} \ne S_\bullet$是否为素理想，只需看齐次元素。设$a, b \notin \mathfrak{p}$，并令$a_i$和$b_j$分别为它们的最高次齐次部分，且这些部分不在$\mathfrak{p}$中。$ab$中次数为$i + j$的部分等于$a_ib_j$加上$\mathfrak{p}$中的元素。因此，若$a_ib_j \notin \mathfrak{p}$，则$ab \notin \mathfrak{p}$。

::: example ex:prj-first (三个小环)
1. 设$S_\bullet = A[x]$，其中$x$为$1$次。不包含$x$的齐次素理想是$\mathfrak{q}[x]$，其中$\mathfrak{q}$是$A$的素理想。因此$\operatorname{Proj} A[x] = D_+(x)$，其点就是$\operatorname{Spec} A$的点。环$S_{(x)}$是$A$。
2. 对于$S_\bullet = k[x, y]$，当$k$代数闭时，这些点是理想$0$以及满足$(a : b) \in \mathbb{P}^1(k)$的理想$(bx - ay)$（@fig:prj-homogeneous展示了到圆锥上的此类理想）。
3. 若$S_n = 0$对所有$n \ge 1$成立，则$S_+ = 0$，且$\operatorname{Proj} S_\bullet$是空集。
:::

::: figure fig:prj-homogeneous {fig=g13-prj-homogeneous width=0.95}
$S_\bullet = k[x, y, z]/(xz - y^2)$的齐次素理想。左图：锥$\operatorname{Spec} S_\bullet$。过顶点的直线对应一个齐次素理想，顶点对应素理想$S_+$。右图：在$\operatorname{Proj} S_\bullet$中，每条直线对应圆锥上的一个点，去掉了顶点。一般点对应理想$0$。
:::

## 该方案

::: theorem thm:prj-proj (Proj 是一个方案)
设$S_\bullet$为一个带次数的环，且$f$和$g$分别为次数$d \ge 1$和$e \ge 1$的齐次元素。

1. 映射 $\varphi_f : D_+(f) \to \operatorname{Spec} S_{(f)}$、$\mathfrak{p} \mapsto \mathfrak{p}S_f \cap S_{(f)}$是同胚。
2. 它把$D_+(fg)$映射到$D(g^d/f^e)$上，分式映射$S_{(f)} \to S_{(fg)}$诱导同构$S_{(f)}[(g^d/f^e)^{-1}] \cong S_{(fg)}$。
3. 在$\operatorname{Proj} S_\bullet$上存在一个环层$\mathcal{O}$，对所有这样的$f$满足$\mathcal{O}(D_+(f)) = S_{(f)}$，并取分式映射作为限制映射。配上这个环层，$\operatorname{Proj} S_\bullet$是一个方案。集合$D_+(f)$是仿射开集，其环为$S_{(f)}$。同态$S_0 \to S_{(f)}$给出态射$\operatorname{Proj} S_\bullet \to \operatorname{Spec} S_0$。
:::

::: proof
第一部分。我们构造逆映射。设$\mathfrak{q}$是$S_{(f)}$的一个素理想。对于$n \ge 0$，设
$$ \mathfrak{p}_n = \{ a \in S_n : a^d/f^n \in \mathfrak{q} \} , \qquad \mathfrak{p} = \bigoplus_n \mathfrak{p}_n . $$ {#eq:prj-inverse}
分式$a^d/f^n$的次数为$0$，所以题中的条件有意义。设$a, b \in \mathfrak{p}_n$。$(a + b)^{2d}/f^{2n}$的每一项都含有$a^d$或$b^d$，因此它是$S_{(f)}$中$a^d/f^n$或$b^d/f^n$的倍数。$(a + b)^d/f^n$的平方属于$\mathfrak{q}$，从而$a + b \in \mathfrak{p}_n$。对$c \in S_m$，有$(ca)^d/f^{m + n} = (c^d/f^m)(a^d/f^n) \in \mathfrak{q}$。因此$\mathfrak{p}$是齐次理想。它不包含$f$，因为$f^d/f^d = 1$。若$a \in S_n$和$c \in S_m$满足$ca \in \mathfrak{p}$，同样的乘积关系表明$c$或$a$属于$\mathfrak{p}$。所以$\mathfrak{p}$是$D_+(f)$的一个点。

从$\mathfrak{p} \in D_+(f)$开始。对于$a \in S_n$，分数$a^d/f^n$属于$\mathfrak{p}S_f$当且仅当$a^d \in \mathfrak{p}$，即当$a \in \mathfrak{p}$。因此@eq:prj-inverse将$\mathfrak{p}$还原回来。从$\mathfrak{q}$开始。具有$a \in S_{md}$的元素$h = a/f^m$属于$\mathfrak{p}S_f$当且仅当$a \in \mathfrak{p}$，即当$h^d = a^d/f^{md} \in \mathfrak{q}$，也就是当$h \in \mathfrak{q}$。因此$\varphi_f$是双射的。

对$\mathfrak{p} \in D_+(f)$，$g \notin \mathfrak{p}$当且仅当$g^d/f^e \notin \varphi_f(\mathfrak{p})$。所以$\varphi_f$把$D_+(fg)$满射到$D(g^d/f^e)$上。$\operatorname{Spec} S_{(f)}$的每个基本开集都具有这种形式。确实，把给定元素写成$h = g/f^m$，其中$m \ge 1$，$g \in S_{md}$。则$g^d/f^{md} = h^d$，且$D(h^d) = D(h)$。所以两个拓扑的基相对应。

*第二部分.* 设 $h = g^d/f^e$。在 $S_{(fg)}$中它有反函数 $f^{d + e}/(fg)^d$，因此映射 $S_{(f)}[h^{-1}] \to S_{(fg)}$存在。它是满射，因为对任意 $a$，其次数为 $m(d + e)$。
$$ \frac{a}{(fg)^m} = \frac{a\,g^{m(d - 1)}}{f^{m + me}} \cdot \Big( \frac{g^d}{f^e} \Big)^{-m} . $$ {#eq:prj-fraction}
设$a/f^m \in S_{(f)}$在$S_{fg}$中变成$0$。则$f^Ng^Na = 0$对某个$N$成立，于是$h^N \cdot a/f^m = g^{Nd}a/f^{Ne + m} = 0$。所以该映射是单射。

*第三部分.* 在$D_+(f)$上，令$\mathcal{O}_f$为由$\varphi_f$搬移$\operatorname{Spec} S_{(f)}$的结构层得到的层。根据第二部分，$\mathcal{O}_f$和$\mathcal{O}_g$在$D_+(fg)$上的限制都同构于$\mathcal{O}_{fg}$。在集合$D_+(fgh)$上，这些同构都是分式到$S_{(fgh)}$的映射。因此它们满足粘合条件，@thm:lrs-glue-sheaves给出$\mathcal{O}$。集合$D_+(f)$覆盖$\operatorname{Proj} S_\bullet$，所以这是一个方案。映射$S_0 \to S_{(f)}$与分式相容，并粘合成一个到$\operatorname{Spec} S_0$的态射（@thm:schm-glue）。
:::

::: lean thm:prj-proj
:::

方案$\operatorname{Proj} S_\bullet$称为**分次环的 Proj**。在$\mathfrak{p}$处的局部环由分式$a/s$组成，其中$a$和$s$是同次齐次元素且$s \notin \mathfrak{p}$。

::: pitfall pit:prj-degree-zero (零次元素)
设 $f \in S_0$，则 $D_+(f)$ 是开集，但一般不是 $\operatorname{Spec} (S_f)_0 = \operatorname{Spec} (S_0)_f$。它是 $D(f) \subseteq \operatorname{Spec} S_0$ 的原像，所以它是分次环 $S_f$ 的 $\operatorname{Proj}$。在 $\mathbb{P}^1_{\mathbb{Z}}$ 中，集合 $D_+(2)$ 是 $\mathbb{Z}[1/2]$ 上的射影直线。它的全局函数是 $\mathbb{Z}[1/2]$，但它不是仿射的。函数也可能不同。对 $S_\bullet = \mathbb{Z}[x]/(2x)$ 和 $f = 1$，有 $(S_f)_0 = \mathbb{Z}$，但 $\operatorname{Proj} S_\bullet = D_+(x)$ 是 $\operatorname{Spec} \mathbb{F}_2$。
:::

## 再谈射影空间

::: proposition prop:prj-projective-space (射影空间是一个 Proj) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
设 $A$ 是一个环，设 $n \ge 0$，并设 $S_\bullet = A[x_0, \dots, x_n]$，其中所有 $x_i$ 都在次数 $1$。则 $\operatorname{Proj} S_\bullet$ 是方案 $\mathbb{P}^n_A$ 的@def:schm-projective-space，而 $D_+(x_i)$ 是分片 $U_i$。
:::

::: proof
包含所有 $x_i$ 的素理想都包含 $S_+$。所以集合 $D_+(x_i)$ 覆盖。环 $S_{(x_i)}$ 是 $A[x_0/x_i, \dots, x_n/x_i]$，即 $A_i$ 是 @eq:schm-pieces 的环。作为 $D_+(x_i)$ 和 $D_+(x_j)$ 的一部分，$D_+(x_ix_j)$ 的环都是 $A[x_0^{\pm 1}, \dots, x_n^{\pm 1}]$ 的同一个子环 $S_{(x_ix_j)}$。所以过渡映射是恒等映射，与 @def:schm-projective-space 中一样，从而 @thm:schm-glue 给出同构。
:::

## 分离性，以及何时准紧

::: lemma lem:prj-radical (一个空闭集) {lean="none: the proof is long and is left to a later pass"}
设 $I$ 是 $S_\bullet$ 的齐次理想，且设 $g$ 是正次数的齐次元素。则 $V_+(I) \subseteq V_+(g)$ 当且仅当对某个 $N \ge 1$ 有 $g^N \in I$。
:::

::: proof
若 $g^N \in I$，则每个包含 $I$ 的素理想都包含 $g$。反之，设 $V_+(I) \cap D_+(g)$ 为空，并设 $e = \deg g$。对次数为 $n$ 的齐次 $a \in I$，由 @thm:prj-proj 的第 1 部分，分数 $a^e/g^n$ 不在 $S_{(g)}$ 的任何公共素理想中。所以它们生成理想 $S_{(g)}$。因此有 $1 = a/g^m$，其中 $a \in I \cap S_{me}$，并且对大的 $N$ 有 $g^N = g^{N - m}a \in I$。
:::

::: proposition prop:prj-separated (Proj 是分离的)
1. 映射 $\operatorname{Proj} S_\bullet \to \operatorname{Spec} S_0$ 对每个分次环 $S_\bullet$ 都是分离的。
2. $\operatorname{Proj} S_\bullet$ 准紧，当且仅当存在有限多个正次数的齐次元素 $f_1, \dots, f_r$，使得每个齐次元素 $g \in S_+$ 的某次幂属于 $(f_1, \dots, f_r)$。
:::

::: proof
1. 我们使用由集合$D_+(f)$和@prop:vlc-cover构成的覆盖。交集$D_+(f) \cap D_+(g) = D_+(fg)$是仿射的。由@eq:prj-fraction可知，$S_{(fg)}$中的每一个元素都是$S_{(f)}$中的一个元素与$S_{(g)}$中元素$(g^d/f^e)^{-m} = f^{me}/g^{md}$的乘积。因此$S_{(f)} \otimes_{S_0} S_{(g)} \to S_{(fg)}$是满射的。
2. 若 $\operatorname{Proj} S_\bullet$ 准紧，则它被有限多个 $D_+(f_i)$ 覆盖。反之，若它被有限多个 $D_+(f_i)$ 覆盖，则它是仿射方案的有限并，所以准紧。它们覆盖它当且仅当 $V_+(f_1, \dots, f_r)$ 为空。由 @lem:prj-radical，这就是关于幂的条件。
:::

::: lean prop:prj-separated
:::

对含无穷多个次数为 $1$ 的变量的 $k[x_1, x_2, \dots]$，方案 $\operatorname{Proj}$ 不是准紧的。有限多个正次数的 $f_i$ 只涉及有限多个变量，比如 $x_1, \dots, x_m$，而 $x_{m + 1}$ 的任意次幂都不在 $(x_1, \dots, x_m)$ 中。

::: check chk:prj-proj
1. 设 $S_\bullet = k[x, y]$，其中 $\deg x = 1$ 且 $\deg y = 2$。求 $S_{(x)}$ 和 $S_{(y)}$。
2. 设 $S_\bullet = \mathbb{Z}[x, y]/(xy)$，其中 $x$ 和 $y$ 在次数 $1$。求分片 $D_+(x)$ 和 $D_+(y)$ 以及它们的交集。
3. 在 @thm:prj-proj 第 1 部分的证明中，哪里用到了 $d \ge 1$？
4. 设 $S_\bullet = A[x]$，设 $T_\bullet$ 是 $x$ 的系数为 $0$ 的那些多项式构成的子环。比较 $\operatorname{Proj} S_\bullet$ 和 $\operatorname{Proj} T_\bullet$。
:::
