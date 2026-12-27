---
title: 正规空间
---

正规空间有第 7 章的定理。Urysohn 引理构造一个连续函数，它在一个闭集上取 $0$，在另一个闭集上取 $1$；Tietze 定理把连续函数从闭集扩张出去。所以我们想要许多正规空间的例子。本节给出四大类。

::: theorem thm:sax-compact-normal (紧致豪斯多夫空间)
紧致豪斯多夫空间是正常的。
:::

::: proof
豪斯多夫空间是$T_1$空间。设$F$和$G$为不相交的闭集。两者由@thm:tcpt-closed-subset可知都是紧集。对每个$y \in G$，@thm:tcpt-compact-closed给出不相交的开集$U_y \supseteq F$和$V_y \ni y$。有限多个集合$V_{y_1}, \dots, V_{y_k}$覆盖$G$。令$U = U_{y_1} \cap \dots \cap U_{y_k}$和$V = V_{y_1} \cup \dots \cup V_{y_k}$。则$U \supseteq F$和$V \supseteq G$是开集，且它们不相交，因为$V_{y_i}$不包含$U_{y_i}$。
:::

::: lean thm:sax-compact-normal
:::

证明两次使用了紧性：一次在@thm:tcpt-compact-closed中用于$F$的点，另一次在此处用于$G$的点。林德洛夫空间提供可数覆盖，代替了有限覆盖。可数个开集的并仍是开集，但可数个开集的交未必是，因此证明需要一个新的步骤。

::: theorem thm:sax-lindelof-normal (正则 Lindelöf 空间)
一个正则的 Lindelöf 空间是正常的。
:::

::: proof
设 $F$ 和 $G$ 是 $X$ 的不相交闭集。对每个 $x \in F$，@prop:sax-regular-nbhd 给出开集 $U \ni x$，其中 $\overline{U}$ 与 $G$ 不相交。这些集合与 $X \setminus F$ 构成 $X$ 的开覆盖，所以其中可数个 $U_1, U_2, \dots$ 覆盖 $F$。同样，开集 $V_1, V_2, \dots$ 覆盖 $G$，且每个 $\overline{V_n}$ 都不含 $F$。令
$$U_n' = U_n \setminus (\overline{V_1} \cup \dots \cup \overline{V_n}), \qquad V_n' = V_n \setminus (\overline{U_1} \cup \dots \cup \overline{U_n}).$$
这些集合是开集。集合 $U_n'$ 的并 $U'$ 包含 $F$，因为没有 $\overline{V_k}$ 与 $F$ 相交；同样，集合 $V_m'$ 的并 $V'$ 包含 $G$。假设点 $z$ 同时属于 $U_n'$ 和 $V_m'$，比如 $n \le m$。那么 $z \in U_n \subseteq \overline{U_n}$，而 $\overline{U_n}$ 已从 $V_m'$ 中除去，这是不可能的。$m \le n$ 的情形相同。所以 $U'$ 和 $V'$ 不相交。
:::

::: lean thm:sax-lindelof-normal
:::

由 @prop:sax-sorgenfrey 和 @thm:sax-second-countable，Sorgenfrey 直线和每个第二可数正则空间都是 Lindelöf 空间。Sorgenfrey 直线是正则的：基本集 $[a, b)$ 是闭集，因为它的补集是开集 $(-\infty, a)$ 和 $[b, \infty)$ 的并，所以 @prop:sax-regular-nbhd 在 $V = \overline{V} = [x, b)$ 时成立。因此 Sorgenfrey 直线是正规的。

::: theorem thm:sax-metric-normal (度量空间)
一个度量空间是正常的。
:::

::: proof
一个度量空间是豪斯多夫空间，因此它是一个$T_1$空间。根据@cor:mcont-closed-sets的第3部分，不相交的闭集位于不相交的开集中。
:::

::: lean thm:sax-metric-normal
:::

N3 中的证明使用开集 $\{ x : d(x, F) < d(x, G) \}$ 和 $\{ x : d(x, G) < d(x, F) \}$。最后一类没有度量。良序集具有 @def:tsp-order-topology 给出的序拓扑，$[0, \omega_1)$ 也是如此。

::: proposition prop:sax-well-ordered-normal (良序集)
一个良序集以其序拓扑而言是正常的。
:::

::: proof
当 $a < b$ 时，我们用 $(a, b]$ 表示满足 $a < z \le b$ 的点 $z$ 的集合。它是开集：它等于 $(a, b^+)$，其中 $b^+$ 是 $b$ 之后的最小点；当 $b$ 是最大点时，它就是 $a$ 之后的点组成的开射线。序拓扑是 Hausdorff 空间，所以 $X$ 是 $T_1$ 空间。

设 $F$ 和 $G$ 是不相交的闭集。设 $a \in F$。如果 $a$ 是 $X$ 的最小点，令 $U_a = \{ a \}$，它是开集。否则，开集 $X \setminus G$ 包含 $a$，所以它包含区间 $(y_a, a]$，其中 $y_a < a$，我们令 $U_a = (y_a, a]$。同样，对 $b \in G$ 令 $V_b = \{ b \}$ 或 $V_b = (z_b, b]$，这个集合不含 $F$。令 $U$ 为集合 $U_a$ 的并，$V$ 为集合 $V_b$ 的并。

假设点 $c$ 属于 $U_a$ 又属于 $V_b$。那么 $a \ne b$；不妨设 $a < b$。于是 $c \le a < b$，所以 $b$ 不是最小点，且 $z_b < c$。因此 $a \in (z_b, b]$，但这个集合不含 $F$。$b < a$ 的情形相同，只需交换 $F$ 和 $G$。所以 $U$ 和 $V$ 是不相交的开集，分别包含 $F$ 和 $G$。
:::

::: lean prop:sax-well-ordered-normal
:::

所以 $[0, \omega_1)$ 和 $[0, \omega_1]$ 是正规的。对 $[0, \omega_1]$，这也可由 @thm:sax-compact-normal 得出，因为它是紧的。空间 $[0, \omega_1)$ 不紧，也不是 Lindelöf：满足 $\alpha < \omega_1$ 的集合 $[0, \alpha)$ 覆盖它，而它们的可数族有一个可数上确界 $\gamma$，所以会漏掉 $\gamma$。它没有度量，因为由 @prop:tcpt-omega-one，它是序列紧的但不紧。

::: check chk:sax-normal
1. 证明 Lindelöf 空间的闭子空间是 Lindelöf 空间。
2. 在$\mathbb{R}$中给出两个距离为$0$的不相交闭集，再给出两个分别包含它们的不相交开集。
3. 在证明@thm:sax-lindelof-normal时，为何要从$U_n$中去掉$\overline{V_1} \cup \dots \cup \overline{V_n}$，而不是去掉所有集合$\overline{V_k}$的并集？
:::
