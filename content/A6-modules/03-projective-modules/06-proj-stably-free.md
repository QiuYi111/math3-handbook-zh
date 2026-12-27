---
title: 稳定自由模
---

## 添加一个自由模后变为自由的

::: definition def:proj-stably-free (稳定自由模)
如果存在某个$m$和$n$使$P \oplus R^m \cong R^n$成立，则称左$R$-模$P$为**稳定自由模**。
:::

::: lean def:proj-stably-free
:::

有限秩的自由模是稳定自由模，取$m = 0$即可；而稳定自由模是投射模，因为它是$R^n$的直和项。$I$是@sec:proj-ideal的一个理想，它是投射的，但不是稳定自由的。把@thm:proj-steinitz的第 3 部分用于$I \oplus R^m = R^{(m + 1) - 1} \oplus I$和$R^n = R^{n - 1} \oplus R$，则同构$I \oplus R^m \cong R^n$会要求$n = m + 1$和$I = \lambda R$，而$I$不是主理想。所以这三类是互不相同的：
$$ \text{free of finite rank} \subsetneq \text{stably free} \subsetneq \text{finitely generated projective} , $$
本节说明第一个包含是严格的。

设$R$是交换环。若对某个$b_1, \dots, b_n \in R$有$a_1b_1 + \cdots + a_nb_n = 1$，则称行$a = (a_1, \dots, a_n)$为幺模行。这时，映射$a: R^n \to R$，$v \mapsto a_1v_1 + \cdots + a_nv_n$，是满射；而$r \mapsto rb$，其中$b$是$b_i$组成的列，是它的一个截面，因为$a(rb) = r$。由分裂引理，
$$ \ker a \oplus R \cong R^n . $$ {#eq:proj-unimodular}
所以幺模行的核是稳定自由的。当$n = 2$时，它是自由的，基为$(-a_2, a_1)$（@exr:proj-length-two）。当$n = 3$时，它不一定是自由的。

## 球面上的切向量

设$R = \mathbb{R}[x, y, z]/(x^2 + y^2 + z^2 - 1)$。$R$中的每个元素都是球面$S^2 = \{p \in \mathbb{R}^3 : |p| = 1\}$上的多项式函数，因为$x^2 + y^2 + z^2 - 1$在$S^2$上等于$0$。行$w = (x, y, z)$是幺模的，取$b = w$即可，因为$x^2 + y^2 + z^2 = 1$在$R$中成立。设$K$是$w: R^3 \to R$的核。$K$中的元素$u = (u_1, u_2, u_3)$满足$xu_1 + yu_2 + zu_3 = 0$，所以在球面上每个点$p$处，向量$u(p)$都正交于$p$。因此$K$是球面上切向量场构成的模，其坐标是多项式。

::: proposition prop:proj-sphere (球面的切模) {lean="none: the proof needs the hairy ball theorem, which Mathlib does not have"}
设$R$、$w$、$K$如上。则$R^3 = K \oplus Rw$，所以$K \oplus R \cong R^3$，且$K$是稳定自由模。模$K$不是自由模。
:::

::: proof
第一部分是@eq:proj-unimodular，取$b = w$：每个$v \in R^3$都可写成$(v - (w \cdot v)w) + (w \cdot v)w$，其中第一项属于$K$。

假设$K$是自由的。它是$R^3$的商，因而有限生成，所以$K$的基是有限的，设有$m$个元素。则$R^{m + 1} \cong R^3$，且因交换环有基的个数不变性（@cor:lmod-ibn-commutative），有$m = 2$。设$u$、$v$是$K$的基。每个常向量$c \in \mathbb{R}^3$都属于$R^3 = K \oplus Rw$，所以$c = \alpha u + \beta v + \gamma w$，其中$\alpha, \beta, \gamma \in R$。在球面上的点$p$处，这读作$c = \alpha(p)u(p) + \beta(p)v(p) + \gamma(p)p$。于是三个向量$u(p)$、$v(p)$、$p$张成$\mathbb{R}^3$，特别地$u(p) \neq 0$。那么$p \mapsto u(p)$是$S^2$上的切向量场，处处不为$0$，且其坐标是多项式，所以它是光滑的。毛球定理说明不存在这样的向量场。所以$K$不是自由的。
:::

毛球定理是拓扑学的结果，G3 从庞加莱-霍普夫定理推出它；这里不加证明地使用。@fig:proj-sphere图示了该模。

::: figure fig:proj-sphere {fig=a6-proj-sphere width=0.9}
设$R = \mathbb{R}[x, y, z]/(x^2 + y^2 + z^2 - 1)$。$K$是$(x\ y\ z): R^3 \to R$的核，即球面上多项式切向量场构成的模。映射$r \mapsto r(x, y, z)$使正合列分裂，所以$K \oplus R \cong R^3$，且$K$是稳定自由模。毛球定理表明$K$不是自由模。
:::

同一个模给出了@sec:proj-idempotents中提到的幂等元。用$w$同时表示列$(x, y, z)^{\mathsf{T}}$，并设$e = ww^{\mathsf{T}} \in M_3(R)$。则$e^2 = w(w^{\mathsf{T}}w)w^{\mathsf{T}} = e$，像$eR^3 = Rw$同构于$R$，核是$K$。幂等元$f = \operatorname{diag}(1, 0, 0)$的像也是$R$，核是$R^2$。由于$K \not\cong R^2$，幂等元$e$和$f$在$M_3(R)$中不共轭。

## 奎伦-苏斯林定理

在多项式环$\mathbb{R}[x, y, z]$本身上并不存在这样的例子。Serre 在 1955 年问：域上的多项式环$k[x_1, \dots, x_n]$上的每个有限生成投射模是否都是自由模［@serre1955］。Quillen 和 Suslin 在 1976 年各自独立地用不同方法回答了这个问题［@quillen1976；@suslin1976］。

::: theorem thm:proj-quillen-suslin (奎伦-苏斯林) {lean="none: the Quillen-Suslin theorem is not in Mathlib"}
设$k$是一个域。$k[x_1, \dots, x_n]$上的每一个有限生成的射影模都是自由模。
:::

我们不加证明地陈述它。对$n = 1$，它说的是@thm:proj-pid-free。对更大的$n$，它说明球面上的现象需要关系$x^2 + y^2 + z^2 = 1$。在多项式环中，幺模行是可逆矩阵的第一行，其核是自由模（@exr:proj-unimodular-completion）。

::: check chk:proj-stably-free
1. 在$R = \mathbb{Z}$上，行$(2, 3)$是幺模的吗？求其核的一个基。
2. 证明：对@prop:proj-sphere的模$K$，$R \oplus R \oplus K \cong R^4$成立。
3. 在$R = \mathbb{Z}/6$上，投射模$3R$是稳定自由模吗？
:::
