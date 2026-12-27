---
title: 紧算子
---

@sec:nsp-operators的积分算子将$C[a, b]$的单位球映射为一个有界等度连续的家族，根据阿泽拉-阿斯科利定理，该家族是相对紧致的。本节命名这类线性映射，并证明积分算子具有这一性质。

::: definition def:asc-compact-operator (紧算子)
设$V$和$W$为赋范空间，设$B = \{ x \in V : \lVert x \rVert \le 1 \}$为$V$的闭单位球。线性映射$T \colon V \to W$是**紧算子**，当集合$T(B)$在$W$中是相对紧的。
:::

::: lean def:asc-compact-operator
:::

由定义可立即推出三个事实。第一，紧算子是有界的，因为相对紧集是有界的，且$\lVert Tx \rVert \le \sup T(B)$对所有满足$\lVert x \rVert \le 1$的成立。第二，有界集$A \subseteq V$包含于某个球$rB$中，所以$T(A) \subseteq r T(B)$也是相对紧集。第三，由@prop:asc-relatively-compact可知，$T$是紧算子当且仅当对$V$中每个有界序列$(x_n)$，序列$(T x_n)$都有一个在$W$中收敛的子列。极限不必形如$Tx$。

::: example ex:asc-compact-operators (紧致且不紧致)
1. 值域$T(V)$有限维的有界线性映射$T$称为 [有限秩算子]{.idx}。它是紧算子。集合$T(B)$在有限维空间$T(V)$中有界，它在该空间中的闭包是闭的且有界，所以由@cor:nsp-finite-dim知它是紧的。
2. 无限维赋范空间$V$上的恒等映射不是紧的，因为$V$的闭单位球不是紧的（@cor:nsp-compact-ball）。
3. 在$\ell^2$上，设$D(x_1, x_2, x_3, \dots) = (x_1, x_2/2, x_3/3, \dots)$。对满足$\lVert x \rVert_2 \le 1$的，像$y = Dx$满足$|y_n| \le 1/n$。满足对每个$n$都有$|y_n| \le 1/n$的$y \in \ell^2$构成的集合，由@exr:cpt-l2-tails可知是紧集，因为$\sum 1/n^2$收敛。所以$D$是紧集。无权的映射$x \mapsto (x_1, x_2, x_3, \dots)$是恒等映射，它不是紧的。
:::

## 积分算子

设$k$是在正方形$[a, b]^2$上的连续函数，设$T$为积分算子。
$$ (Tf)(x) = \int_a^b k(x, y) f(y) \, dy . $$ {#eq:asc-integral-operator}

::: theorem thm:asc-integral-operator (积分算子是紧算子。)
积分算子@eq:asc-integral-operator在$C[a, b]$上（以上确界范数衡量）是紧算子，且$\lVert T \rVert \le (b - a) \max |k|$。
:::

::: proof
设$B$为$C[a, b]$的闭单位球，令$M = \max |k|$。对每个$f \in B$和每个$x$，都有$|Tf(x)| \le (b - a) M$。所以$T(B)$是有界集，由此得到$\lVert T \rVert$的界。正方形是紧集，所以由@thm:mcont-heine-cantor知$k$一致连续。设$\varepsilon > 0$，取$\delta > 0$，使得当$|x - x'| < \delta$时，对所有$y$都有$|k(x, y) - k(x', y)| < \varepsilon$。对满足$|x - x'| < \delta$的$f \in B$，
$$ |Tf(x) - Tf(x')| \le \int_a^b |k(x, y) - k(x', y)| \, |f(y)| \, dy \le (b - a) \varepsilon . $$
数$\delta$与$f$无关，所以$T(B)$在全体上等度连续。由@thm:asc-arzela-ascoli知，$T(B)$在$C[a, b]$中是相对紧的。
:::

这个证明只用到$|f| \le 1$和$k(x, \cdot) f$的积分。所以它说明：$T$把满足$|f| \le 1$且按 N1 意义可积的有界函数，映成$C[a, b]$中的相对紧集。粗略的函数有光滑的像，@fig:asc-integral-operator说明了这一点，其核为
$$ k(x, y) = \min(x, y) - xy \qquad (0 \le x, y \le 1) . $$
对于这个核，函数$u = Tf$满足$-u'' = f$且$u(0) = u(1) = 0$。设$s_n(y)$为$\sin(n \pi y)$的符号，即具有$n$段的方波。$s_n$中任意两个都在某点相差$2$，所以$(s_n)$没有一致收敛的子列。像$T s_n$是光滑的，最大值为$1/(8n^2)$，并且一致收敛于$0$。

::: figure fig:asc-integral-operator {fig=n3-asc-integral-operator width=1}
核为$\min(x, y) - xy$的积分算子，其定义域为$[0, 1]^2$。(a) 方波$s_2$和$s_5$，其中$s_n(y)$是$\sin(n \pi y)$的符号。任意两个方波都在某处相差$2$，所以没有子列一致收敛。把跳跃处改成圆角会使它们连续，图形不变。(b) 像$T s_1$、$T s_2$和$T s_5$，其中$s_1 = 1$和$T s_1(x) = x(1 - x)/2$。这些像都是光滑的，它们的最大值$\tfrac18$、$\tfrac1{32}$和$\tfrac1{200}$趋于$0$。
:::

## 紧算子的极限

从$V$到$W$的紧算子构成空间$L(V, W)$中的一子集，该空间由@def:nsp-operator-norm组成。两个紧算子的和仍是紧算子。当$W$完备时，以算子范数收敛的紧算子序列的极限也是紧算子。

::: proposition prop:asc-compact-limit (紧算子的极限)
设$V$为赋范空间，$W$为巴拿赫空间。设$T_n \colon V \to W$为紧算子，且$T \in L(V, W)$满足$\lVert T_n - T \rVert \to 0$。则$T$为紧算子。
:::

::: proof
由@prop:asc-relatively-compact第2部分，只需证明$T(B)$全有界。设$\varepsilon > 0$，取$n$满足$\lVert T_n - T \rVert < \varepsilon/2$。集合$T_n(B)$相对紧，因此全有界，它有有限的$\varepsilon/2$-网$\{ w_1, \dots, w_m \}$。设$x \in B$。有某个$w_j$使$\lVert T_n x - w_j \rVert < \varepsilon/2$，且$\lVert Tx - T_n x \rVert < \varepsilon/2$。于是$\lVert Tx - w_j \rVert < \varepsilon$，而点$w_j$构成$T(B)$的一个有限$\varepsilon$-网。
:::

::: lean prop:asc-compact-limit
:::

这给出了@thm:asc-integral-operator的第二个证明。把$[a, b]$按点$x_i = a + i(b - a)/m$（$i = 0, \dots, m$）分段，令$\varphi_i$为满足$\varphi_i(x_i) = 1$的帽子函数，它在每一段上线性，并在其余的点处为零。则$\sum_i \varphi_i = 1$在$[a, b]$上成立，且$\varphi_i(x) \ne 0$只在$|x - x_i| < (b - a)/m$时成立。核
$$ k_m(x, y) = \sum_{i = 0}^{m} k(x_i, y) \varphi_i(x) $$
给出算子$T_m$，其取值是$m + 1$个函数$\varphi_i$之和，所以$T_m$是有限秩的。对每个$(x, y)$，数$k_m(x, y) - k(x, y) = \sum_i (k(x_i, y) - k(x, y)) \varphi_i(x)$的绝对值不超过$\omega_k((b - a)/m)$，其中$\omega_k$是$k$的连续模（@def:mcont-modulus）。定理中的界给出$\lVert T_m - T \rVert \le (b - a) \, \omega_k((b - a)/m) \to 0$。所以由@prop:asc-compact-limit知，$T$是紧的。

一个在无限维空间上的紧算子没有有界逆。假设$T \colon V \to W$是紧且双射，其有界逆为$S$。则$B = S(T(B))$属于集合$S(\overline{T(B)})$，该集合是紧集，因为它是紧集的连续像。因此$B$是紧集的闭子集，故为紧集，与@cor:nsp-compact-ball矛盾。因此，积分方程$Tf = g$——一类方程——无法由有界映射$g \mapsto f$求解。$g$的微小变化可能导致$f$的巨大变化，正如@exr:asc-no-inverse所示。二类方程$f - \lambda Tf = g$表现得要好得多。对于小的$\lambda$，第八章通过压缩映射法求解了它们。N7中的弗雷德霍姆备择定理处理每一个$\lambda$，利用$T$的紧性。

::: check chk:asc-compact-operators
1. 映射$(x_1, x_2, \dots) \mapsto (x_1, 0, 0, \dots)$在$\ell^2$上是否是紧致的？它的秩是多少？
2. 设$k(x, y) = xy$在$[0, 1]^2$上。描述积分算子$T$的值域，并说明为什么不必用 Arzelà-Ascoli 定理即可知$T$是紧的。
3. 在$\ell^2$上，映射$(x_1, x_2, x_3, \dots) \mapsto (0, x_1, x_2, \dots)$是紧致的吗？
:::
