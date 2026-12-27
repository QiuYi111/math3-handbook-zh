---
title: 粘合
---

## 定理

**概形的粘合数据**是局部环空间的粘合数据，其中每一块都是概形（@sec:lrs-open）。它们由概形$X_i$、开集$U_{ij} \subseteq X_i$及$U_{ii} = X_i$、同构$\varphi_{ij} : U_{ij} \to U_{ji}$及$\varphi_{ii} = \mathrm{id}$和$\varphi_{ji} = \varphi_{ij}^{-1}$构成。对所有$i, j, l$，它们满足*余循环条件*。
$$ \varphi_{ij}(U_{ij} \cap U_{il}) = U_{ji} \cap U_{jl} \quad \text{and} \quad \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \ \text{ on } U_{ij} \cap U_{il} . $$ {#eq:schm-cocycle}
某些$U_{ij}$可能是空的。对于两块的情况，该条件本身成立：在每一个三元组中，有两个下标相等，此时它仅说明$\varphi_{ji} = \varphi_{ij}^{-1}$。

::: theorem thm:schm-glue (方案的粘合)
给定方案的粘合数据 $(X_i, U_{ij}, \varphi_{ij})$。

1. 存在概形$X$和态射$\psi_i : X_i \to X$，具有以下性质。每个$\psi_i$是从$X_i$到$X$的一个开子概形的同构，且集合$\psi_i(X_i)$覆盖$X$。对所有$i, j$，有$\psi_i(U_{ij}) = \psi_i(X_i) \cap \psi_j(X_j)$，并且在$U_{ij}$上有$\psi_i = \psi_j \circ \varphi_{ij}$。概形$X$连同$\psi_i$，在唯一的保持$\psi_i$的同构意义下是唯一的。
2. 对于每个概形$Y$，映射$f \mapsto (f \circ \psi_i)_i$是从态射$X \to Y$到态射族$f_i : X_i \to Y$的双射，其中对所有的$i, j$，都在$U_{ij}$上有$f_i = f_j \circ \varphi_{ij}$。
3. 映射$a \mapsto (\psi_i^\flat(a))_i$是从$\Gamma(X, \mathcal{O}_X)$到满足如下条件的族$a_i \in \Gamma(X_i, \mathcal{O}_{X_i})$所构成的环的同构：对所有$i, j$，都有$a_i|_{U_{ij}} = \varphi_{ij}^\flat(a_j|_{U_{ji}})$。
4. 设$A$为一个环，且每个$X_i$都有一个到$\operatorname{Spec} A$的态射$\pi_i$。若对所有$i, j$，在$U_{ij}$上有$\pi_i = \pi_j \circ \varphi_{ij}$，则恰有一个态射$\pi : X \to \operatorname{Spec} A$，使得对所有$i$都有$\pi \circ \psi_i = \pi_i$。
:::

::: proof
1. @thm:lrs-glue-spaces给出一个局部环空间$X$，连同其$\psi_i$和唯一性。我们来证明$X$是一个概形。设$x \in X$。则对某个$i$和某个$y \in X_i$，有$x = \psi_i(y)$。由于$X_i$是概形，$y$有一个仿射开邻域$U \subseteq X_i$。它的像$\psi_i(U)$在$\psi_i(X_i)$中是开的，因此在$X$中也是开的。它作为局部环空间同构于$U$，所以它是$x$的一个仿射开邻域。
2. 这是@thm:lrs-glue-spaces的第二部分，因为方案的态射都是局部环空间的态射。
3. 取第2部分中的$Y = \operatorname{Spec}\mathbb{Z}[t]$。由@thm:aff-adjunction可知，态射$X \to Y$是$\Gamma(X, \mathcal{O}_X)$中的一个元素，与$\psi_i$的复合是函数的拉回。条件$f_i = f_j \circ \varphi_{ij}$变为$a_i|_{U_{ij}} = \varphi_{ij}^\flat(a_j|_{U_{ji}})$。该映射是环同态，因为每个$\psi_i^\flat$都是同态。
4. 这是$Y = \operatorname{Spec} A$的第2部分。
:::

::: lean thm:schm-glue
:::

由@thm:aff-adjunction可知，第4部分中的$\pi_i$是环同态$A \to \Gamma(X_i, \mathcal{O}_{X_i})$。因此该条件说明过渡映射是$A$-线性的。

## 两条直线的两种粘合方式

设$k$为一个域。取两条直线$X_1 = \operatorname{Spec} k[t]$和$X_2 = \operatorname{Spec} k[u]$，满足$U_{12} = D(t)$和$U_{21} = D(u)$。有两种自然的方式将它们粘合：通过$u = t$和通过$u = 1/t$（@fig:schm-two-gluings）。

::: figure fig:schm-two-gluings {fig=g13-schm-two-gluings width=0.95}
两条直线在原点之外粘合。左图：规则$u = t$把每个点映到它正下方的点，两个原点保持分开，处在同一位置。右图：规则$u = 1/t$把第二条直线转过来，它的原点把第一条直线“闭合”了。
:::

::: example ex:schm-two-origins (两个原点的直线和平面)
1. *直线。*按$u = t$粘合，把结果记作$X$。由@thm:schm-glue，一个整体函数是一对$a(t)$、$b(u)$，满足在$k[t, t^{-1}]$中$a(t) = b(t)$。所以$\Gamma(X, \mathcal{O}_X) = k[t]$。由@cor:aff-canonical-map得到的态射$u_X : X \to \operatorname{Spec} k[t]$把两个原点都映到点$(t)$。它不是单射，所以$X$不是仿射的。$X$中的两条仿射直线交于$D(t)$，它是仿射的。
2. *平面。*把两个$\operatorname{Spec} k[x, y]$的副本沿原点的补集用恒等映射粘合。所得概形中，这两个平面是仿射开集，它们交于去心平面，而它不是仿射的（@prop:aff-punctured）。所以，一个概形的两个仿射开集的交未必是仿射的。
:::

由@thm:schm-glue可知，通过$u = 1/t$的粘合得到$k$上的射影直线。两个方案具有相同的仿射部分和相同的重叠区域。仅在重叠区域的粘合规则上不同。第六章通过“分离”条件排除了第一类情况。

## 射影空间

在 G7 中，$\mathbb{P}^n$被$n + 1$个标准仿射块$U_i$覆盖，$U_i$上的坐标是商$x_j/x_i$（@def:pvar-piece）。我们取这些块，系数在任意环$A$中。为看出余循环条件成立，我们把所有环放进一个大的环中。令
$$ L = A[x_0^{\pm 1}, \dots, x_n^{\pm 1}] , \qquad A_i = A\Bigl[ \frac{x_0}{x_i}, \dots, \frac{x_n}{x_i} \Bigr] \subseteq L . $$ {#eq:schm-pieces}
$n$的商$x_j/x_i$与$j \ne i$在$A$上代数无关，因此$A_i$是$n$个变量的多项式环。对于$i \ne j$，有$x_l/x_j = (x_l/x_i)(x_j/x_i)^{-1}$。所以
$$ A_i\Bigl[\Bigl( \frac{x_j}{x_i} \Bigr)^{-1}\Bigr] = A_j\Bigl[\Bigl( \frac{x_i}{x_j} \Bigr)^{-1}\Bigr] =: A_{ij} \qquad \text{as subrings of } L . $$ {#eq:schm-overlap}

::: definition def:schm-projective-space (环上的射影空间) {lean="none: Mathlib has no projective space over a ring as a scheme"}
设$A$为一个环，且$n \ge 0$。令对$i = 0, \dots, n$有$U_i = \operatorname{Spec} A_i$，令$U_{ij} = D(x_j/x_i) = \operatorname{Spec} A_{ij} \subseteq U_i$，并令$\varphi_{ij} : U_{ij} \to U_{ji}$为$A_{ij}$上恒等映射的态射。**环上的 n 维射影空间**$A$是由这些数据粘合而成的概形$\mathbb{P}^n_A$。它带有一个态射$\mathbb{P}^n_A \to \operatorname{Spec} A$。
:::

*余循环条件*成立，原因如下。集合$U_{ij} \cap U_{il}$是子环$A_{ijl} \subseteq L$的谱，该子环由$A_{ij}$和$A_{il}$生成。这个环对$i$、$j$、$l$是对称的，其中的三个态射都由$A_{ijl}$的恒等映射给出。$A_{ij}$都包含$A$，且转移映射是$A$线性的，因此由@thm:schm-glue的第4部分可得态射$\operatorname{Spec} A$。@fig:schm-p2展示了$n = 2$的三个部分。

::: figure fig:schm-p2 {fig=g13-schm-p2 width=0.95}
由三个仿射平面得到的射影平面。左图：$\mathbb{P}^2(\mathbb{F}_2)$中的点，其中有$U_0$的四个点以及它之外的三个点。右图：各块、重叠部分以及三重交叠部分的环，都作为$L$的子环。
:::

若$A = k$是域，则$k$-态射$\operatorname{Spec} k \to \mathbb{P}^n_k$的集合$\mathbb{P}^n_k(k)$是G7的射影空间。若$A = 0$，则所有$U_i$都为空，且$\mathbb{P}^n_0 = \varnothing$。当$n = 0$时，只有一个部分$\operatorname{Spec} A$。同态$A \to B$给出态射$\mathbb{P}^n_B \to \mathbb{P}^n_A$，它由态射$\operatorname{Spec} B_i \to \operatorname{Spec} A_i$粘合而成。

::: proposition prop:schm-projective-functions (射影空间上的函数) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
设$A$为一个环且$n \ge 0$。则$\Gamma(\mathbb{P}^n_A, \mathcal{O}) = A$。若$n \ge 1$且$A \ne 0$，则$\mathbb{P}^n_A$不是仿射的。
:::

::: proof
由@thm:schm-glue的第3部分，整体函数是一族$a_i \in A_i$，其中$a_i = a_j$在$A_{ij} \subseteq L$中。所以它是一个元素，属于$\bigcap_i A_i$。环$L$是以单项式$x^e = x_0^{e_0} \cdots x_n^{e_n}$（其中$e \in \mathbb{Z}^{n+1}$）为基的自由$A$-模。子模$A_i$由满足对所有$j \ne i$都有$e_j \ge 0$且$e_0 + \dots + e_n = 0$的单项式张成。当$n \ge 1$时，$A_0 \cap A_1$中的元素只含所有$e_j \ge 0$且次数和为$0$的单项式，所以只含单项式$1$。当$n = 0$时，有$A_0 = A$。

设$n \ge 1$，设$\mathfrak{m}$是$A$的一个极大理想，且假设$\mathbb{P}^n_A$是仿射的。则$\mathbb{P}^n_A \to \operatorname{Spec} A$是同构（@cor:aff-canonical-map）。但$U_0 = \operatorname{Spec} A[t_1, \dots, t_n]$在$\mathfrak{m}$处有两个不同的点$(\mathfrak{m}, t_1, t_2, \dots, t_n)$和$(\mathfrak{m}, t_1 - 1, t_2, \dots, t_n)$。
:::

G7在代数闭域上证明了：不可约射影簇上的正则函数是常数（@cor:mrat-constant）。这里我们比较单项式，系数环没有起作用。第7章由分次环$A[x_0, \dots, x_n]$一步构造出$\mathbb{P}^n_A$。

::: check chk:schm-gluing
1. 将两个$\operatorname{Spec} k[t]$的副本沿$U_{12} = U_{21} = \varnothing$粘合。得到什么？它是仿射的吗？
2. 令$A \ne 0$。问：$x_1/x_0$、$x_0/x_1$和$x_2/x_1$中，哪些属于$A_{12}$，哪些是其中的单位？
3. $\Gamma(\mathbb{P}^2_{\mathbb{Z}/6}, \mathcal{O})$是什么？$\mathbb{P}^2_{\mathbb{Z}/6}$有关联吗？
4. 三块$X_1 = X_2 = X_3 = \operatorname{Spec} k[t]$在每对中沿$D(t)$粘合，其中$\varphi_{12}$和$\varphi_{23}$由$t \mapsto t^{-1}$给出。$\varphi_{13}$必须是什么？
:::
