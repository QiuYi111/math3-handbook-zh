---
title: 有限群的商
---

什么样的空间以平面上点的点对 $\{ p, -p \}$ 为点？它上面的函数是平面上的函数 $f$，满足 $f(p) = f(-p)$。当 $\operatorname{char} k \ne 2$ 时，满足此性质的多项式就是不含奇次项的那些多项式，所以它们构成环 $k[x^2, xy, y^2]$。这是锥的环。所以平面模去 $\pm 1$ 应当是锥 $xz = y^2$（@fig:vspc-quotient）。

::: figure fig:vspc-quotient {fig=g7-vspc-quotient width=0.95}
从平面到锥面 $xz = y^2$ 的映射 $(s, t) \mapsto (s^2, st, t^2)$，附有实点。平面的一半覆盖锥面的一个锥瓣，其边缘的两半被粘合。另一个锥瓣来自具有虚坐标的点。
:::

## 不变量环

设 $X$ 是仿射簇，$G$ 是经由 $X$ 的簇自同构作用的有限群。则 $G$ 通过 $(gf)(p) = f(g^{-1}p)$ 作用在 $A = k[X]$ 上。*不变量* 是子代数 $A^G = \{ f \in A : gf = f \text{ for all } g \in G \}$ 中的元素，也就是在每个轨道上取常值的函数。

::: theorem thm:vspc-quotient (有限群的商) {lean="none: Mathlib has invariant rings, but not their finite generation for a finite group acting on an affine algebra, nor the quotient variety"}
设有限群$G$作用于仿射簇$X$，且设$A = k[X]$。

1. 环$A^G$是仿射代数，而$A$是它上的有限代数。
2. 设$Y$是环$A^G$对应的仿射簇，设$\pi : X \to Y$是由包含映射$A^G \subseteq A$诱导的态射。则$\pi$是满射，其纤维是$G$的轨道。
3. 一个集合$V \subseteq Y$是开集当且仅当$\pi^{-1}(V)$是开集。对于开集$V$，函数$f : V \to k$是正则的当且仅当$f \circ \pi$在$\pi^{-1}(V)$上是正则的。
4. 设$\varphi : X \to T$是到带函数空间的一个态射，且它在每条轨道上取常值。存在唯一的态射$\psi : Y \to T$满足$\varphi = \psi \circ \pi$。
:::

带有映射$\pi$的簇$Y$称为 **有限群作用的商**，记作$X/G$。无需对特征做任何限制。

::: proof
1. 每一个$a \in A$都是多项式$\prod_{g \in G} (T - ga)$的零点。它具有首项系数$1$，其系数是不变量。设$A = k[a_1, \dots, a_n]$，令$B \subseteq A^G$为由$a_1, \dots, a_n$的多项式系数生成的$k$-代数。则$A = B[a_1, \dots, a_n]$是@prop:intx-tower生成的有限生成$B$-模。环$B$是诺特环，因此$B$-子模$A^G$是$A$中的有限生成模。模和代数$B$的生成元共同生成$k$-代数$A^G$。$A$关于$B$的生成元也生成$A$关于$A^G$的代数。
2. 设$\mathfrak{n}$是$q \in Y$的极大理想。由@thm:intx-lying-over可知，$A$中存在一个位于$\mathfrak{n}$之上的素理想，而包含它的极大理想也位于$\mathfrak{n}$之上。这个极大理想对应点$p$，满足$\pi(p) = q$。不变量在每条轨道上取常值，所以$\pi$在每条轨道上取常值。设$p$和$p'$位于不同的轨道上。它们的轨道是不相交的有限集，所以由中国剩余定理（@thm:rcrt-crt），存在$f \in A$，使它在$Gp$上取值为$1$，在$Gp'$上取值为$0$。函数$F = \prod_{g \in G} gf$是不变量，且满足$F(p) = 1$和$F(p') = 0$。所以$\pi(p) \ne \pi(p')$。
3. 态射$\pi$是连续的。设$\pi^{-1}(V)$是开集。由于$\pi$是有限的，它把闭集映成闭集（@prop:vdim-finite）。$X \setminus \pi^{-1}(V)$的像是$Y \setminus V$，因为$\pi$是满射。所以$V$是开集。现在设$f \circ \pi$在$\pi^{-1}(V)$上是正则的。只需在主开集$D(h) \subseteq V$（满足$h \in A^G$）上检验$f$。在其上有$f \circ \pi = a/h^m$，其中$a \in A$。函数$f \circ \pi$在每条轨道上取常值，所以对一切$g \in G$，$ga/h^m = a/h^m$在$A_h$中成立。因此存在$r \ge 0$，使对一切$g$，$h^r(ga - a) = 0$都成立。所以$a' = h^ra$是不变量，并且$f = a'/h^{m + r}$在$D(h)$上是正则的。反之亦显然，因为$\pi$是态射。
4. 由于$\pi$的纤维是轨道，因此存在唯一的映射$\psi$。对于开集$W \subseteq T$，集合$\pi^{-1}(\psi^{-1}(W)) = \varphi^{-1}(W)$是开集，所以由第3部分，$\psi^{-1}(W)$是开集。对于$f \in \mathcal{O}_T(W)$，函数$f \circ \psi \circ \pi = f \circ \varphi$是正则的，所以由第3部分，$f \circ \psi$是正则的。
:::

所以$X/G$是带有商拓扑的轨道集合，它的正则函数是$X$上在每条轨道上取常值的正则函数。如果$X$是正规的，那么$X/G$也是正规的。确实，设$f \in k(X/G)$在$A^G$上是整的。作为$k(X)$的元素，它在$A$上是整的，所以$f \in A$，且$f$作为函数是不变的。

## 对角作用

设$n \ge 1$，且$\operatorname{char} k \nmid n$，设$\omega \in k$是$1$的一个本原$n$次根。设$G$是阶为$n$的循环群，它通过$(x, y) \mapsto (\omega x, \omega^{-1}y)$作用在$\mathbb{A}^2$上。单项式$x^ay^b$乘以$\omega$的一个幂，其指数为$\pm(a - b)$。所以一个多项式是不变的，当且仅当它的每个单项式都满足$a \equiv b \pmod n$。这些单项式是$x^n$、$y^n$和$xy$的乘积。令$u = x^n$，$v = y^n$，$w = xy$，则不变量是满足$uv = w^n$的$k[u, v, w]$，所以$\mathbb{A}^2/G$是曲面

$$ uv = w^n \quad \text{in } \mathbb{A}^3 . $$ {#eq:vspc-an}

当$n = 2$时，它是锥面。当$n = 3$时，证明不存在其他方程的是@exr:vspc-cyclic-three。

设有限阿贝尔群线性作用于$\mathbb{A}^n$，且$\operatorname{char} k$不整除它的阶。在适当的坐标下，它通过对角矩阵作用。记该群为$\mathbb{Z}/n_1 \times \dots \times \mathbb{Z}/n_r$，并设因子$i$的生成元把$x_j$乘以$\omega_i^{w_{ij}}$，其中$\omega_i$是$1$的一个本原$n_i$次根。对所有$i$，当$\sum_j w_{ij}a_j \equiv 0 \pmod{n_i}$成立时，单项式$x^a$是不变的。

::: proposition prop:vspc-noether-bound (生成元的次数) {lean="none: Mathlib has no bound by the group order on the degrees of generators of invariant rings, so Noether's bound has no statement there"}
对于这样一个阶为$N$的群作用，不变环由次数不超过$N$的不变单项式生成。
:::

::: proof
不变量是不变单项式的线性组合。设$x^a$是次数为$d > N$的不变单项式。把它写成$d$个变量的乘积，并令$m_e$为其中前$e$个变量的乘积。单项式的*权重*是元素为$\sum_j w_{ij}a_j \bmod n_i$的向量。可能的权重共有$N$种，所以单项式$m_1, \dots, m_{N + 1}$中有两个权重相同，记为$m_e$和$m_{e'}$，满足$e < e'$。于是$m_{e'}/m_e$是不变单项式，次数至少为$1$、至多为$N$，并且整除$x^a$。商是不变的，次数更小。对$d$作归纳，即得结论。
:::

::: algorithm alg:vspc-invariants (一个对角群不变量的生成元)
输入是列表$n_i$和矩阵$w_{ij}$。列出次数为$1, 2, \dots, N$的不变单项式。若当前单项式不被之前保留的单项式整除，就保留它。
:::

```go file=examples/G7/gluing/gluing.go region=invariants
order := 1
for _, m := range n {
    order *= m
}
var kept [][]int
for d := 1; d <= order; d++ {
    for _, a := range monomials(len(w[0]), d) {
        old := func(b []int) bool { return divides(b, a) }
        if invariant(a, n, w) && !slices.ContainsFunc(kept, old) {
            kept = append(kept, a)
        }
    }
}
return kept
```

如果保留的单项式$m$整除不变单项式$m'$，那么$m'/m$是不变的，所以不需要$m'$。对于上述群和$n = 5$，程序返回指数$(1, 1)$、$(5, 0)$和$(0, 5)$。对于$n = 1$，程序返回$(1, 0)$和$(0, 1)$。

在特征$2$下，矩阵$-1$是单位矩阵，平面模去$\pm 1$的商仍是平面。锥面不是这个商，但根据@ex:vspc-cone-normal，它仍是正规曲面。

::: check chk:vspc-quotients
1. 设$G = \{ \pm 1 \}$通过$t \mapsto -t$作用在$\mathbb{A}^1$上，其中$\operatorname{char} k \ne 2$。则$\mathbb{A}^1/G$是什么？
2. $x, y$中的哪些单项式，借助原始三次单位根$\omega$，生成$(x, y) \mapsto (\omega x, \omega y)$的不变量？
3. 所有$c \in k$、$c \ne 0$组成的群作用于$\mathbb{A}^2$的方式为$(cx, cy)$。不变量是什么？它们能分离轨道吗？
:::
