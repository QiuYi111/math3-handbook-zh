---
title: 线丛
---

一个次数为$d$的形式不是$\mathbb{P}^n$上的函数，因为$F(cx) = c^dF(x)$。但在每一页$x_i \ne 0$上，商$F/x_i^d$是一个函数。在两页的重叠部分，两个函数相差一个因子$(x_j/x_i)^d$。因此，形式是这样一个函数：当我们翻页时，其值按照一个已知规则发生变化。

## 过渡函数

::: definition def:vspc-line-bundle (线丛) {lean="none: Mathlib has no varieties as spaces with functions with morphisms between them, so algebraic line bundles have no statement there"}
设$X$是一个代数簇。$X$上的**代数线丛**是一个代数簇$\mathcal{L}$，带有态射$\pi : \mathcal{L} \to X$，使得每个纤维$\mathcal{L}_p = \pi^{-1}(p)$都是$k$上的$1$维向量空间。此外，还必须存在$X$的一个有限开覆盖，由非空开集$U_i$组成，并有同构$\Phi_i : \pi^{-1}(U_i) \to U_i \times \mathbb{A}^1$，把每个$\mathcal{L}_p$线性地映到$\{ p \} \times k$上。

$\mathcal{L}$的一个*截面*是满足$\pi \circ s = \mathrm{id}_X$的态射$s : X \to \mathcal{L}$。$X$上的线丛同构，是指一个簇的同构，它对每个$p$都把$\mathcal{L}_p$线性地映到$\mathcal{L}'_p$上。
:::

在$U_i \cap U_j$上我们有
$$ \Phi_i \circ \Phi_j^{-1}(p, v) = (p, g_{ij}(p) \, v) $$ {#eq:vspc-transition}
有一个没有零点的函数$g_{ij}$。它是正则的，因为$g_{ij}(p)$是$(p, 1)$的像的第二个坐标。$g_{ij}$是*过渡函数*，它们满足
$$ g_{ii} = 1 , \qquad g_{ij} \, g_{jl} = g_{il} \quad \text{on } U_i \cap U_j \cap U_l . $$ {#eq:vspc-cocycle}
截面$s$在$U_i$上由一个正则函数$s_i$给出，满足$\Phi_i(s(p)) = (p, s_i(p))$。所以$\mathcal{L}$的截面就是一族函数$s_i \in \mathcal{O}_X(U_i)$，满足
$$ s_i = g_{ij} \, s_j \quad \text{on } U_i \cap U_j . $$ {#eq:vspc-section}
它们构成一个关于$k$的向量空间。平凡丛$X \times \mathbb{A}^1$的所有$g_{ij} = 1$都相同，其截面是$X$上的正则函数。

::: proposition prop:vspc-transition (由过渡函数构造丛) {lean="none: Mathlib has no algebraic line bundles on varieties, so bundles from transition functions have no statement there"}
设$U_1, \dots, U_r$是变种$X$的一个由非空开集构成的覆盖。

1. 在$U_i \cap U_j$上无零点的正则函数$g_{ij}$若满足@eq:vspc-cocycle，就是某个线丛的过渡函数。
2. 具有过渡函数$g_{ij}$和$g_{ij}'$的线丛彼此同构，当且仅当存在在$U_i$上无零点的正则函数$h_i$，满足$g_{ij}' = h_i \, g_{ij} \, h_j^{-1}$对所有$i, j$成立。
:::

::: proof
1. 用$\varphi_{ji}(p, v) = (p, g_{ij}(p)v)$把代数簇$U_j \times \mathbb{A}^1$从第$j$页粘到第$i$页。条件@eq:vspc-triple就是@eq:vspc-cocycle。根据@thm:vspc-gluing的第2部分，到$U_j$的投影给出态射$\pi : \mathcal{L} \to X$。纤维上的线性结构不依赖于所选的页。$\mathcal{L}$是分离的，理由与我们在@thm:vspc-normalization中对$\tilde{X}$所用的理由相同：在每个$U_i$上，空间$U_i \times \mathbb{A}^1$是分离的，而$X$也是分离的。
2. 同构$\theta$在$U_i$上由$\Phi_i' \circ \theta \circ \Phi_i^{-1}(p, v) = (p, h_i(p)v)$给出，其中正则函数$h_i$没有零点。由$\Phi_i' \circ \Phi_j'^{-1} = (\Phi_i' \theta \Phi_i^{-1})(\Phi_i \Phi_j^{-1})(\Phi_j' \theta \Phi_j^{-1})^{-1}$可以读出公式。反过来，满足该公式的函数$h_i$定义了各页上的映射，且在重叠处一致。
:::

任何两个在$X$上的线丛都有一个公共覆盖：取两个覆盖对应的集合的交集。在公共覆盖上，乘积$g_{ij}g_{ij}'$再次满足@eq:vspc-cocycle，且它们定义了*张量积*$\mathcal{L} \otimes \mathcal{L}'$。由第2部分可知，其类与选择无关。这些类构成一个群：平凡丛是单位元，而$g_{ij}^{-1}$给出逆元。这就是**代数簇的皮卡群**$X$，记作$\operatorname{Pic}(X)$。

## 射影空间上的向量丛

::: definition def:vspc-twist (束 $\mathcal{O}(d)$)
设$n \ge 1$，$d \in \mathbb{Z}$。$\mathbb{P}^n$上的线丛$\mathcal{O}(d)$有开覆盖$U_i = \{ x_i \ne 0 \}$，过渡函数为$g_{ij} = (x_j/x_i)^d$。
:::

::: lean def:vspc-twist
:::

在$\mathbb{P}^1$上，取$t = x_1/x_0$和$s = 1/t$时，我们只需要过渡函数$g_{01} = t^d$。$\mathcal{O}(1)$的截面是一对满足$s_0(t) = t \, s_1(1/t)$的多项式。因此$s_0(t) = a + bt$，$s_1(s) = as + b$，并且有两个线性无关的截面。若$(a, b) \ne (0, 0)$，该截面恰有一个零点，即点$[b : -a]$。

::: proposition prop:vspc-sections (截面是形态。) {lean="none: this library has only the gluing rule for the sections from forms, not the isomorphism"}
设 $n \ge 1$ 和 $d \in \mathbb{Z}$。对于 $F \in S_d$，函数 $s_i = F/x_i^d$ 是 $\mathcal{O}(d)$ 在 $\mathbb{P}^n$ 上的一个截面，这给出了从 $S_d$ 到截面空间的同构。特别地，若 $d < 0$，则 $\mathcal{O}(d)$ 除了 $0$ 外没有截面。
:::

::: proof
函数$F/x_i^d$在$U_i$上是正则的，并且满足@eq:vspc-section。如果它们全为$0$，那么$F = 0$。反过来，设$(s_i)$是一个截面。在域$k(x_0, \dots, x_n)$中，有$x_i^ds_i = x_i^d(x_j/x_i)^ds_j = x_j^ds_j$。所以$F = x_i^ds_i$不依赖于$i$。在$U_i$上的正则函数，是一个形式的商，其中分母是$x_i$的一个同次幂。因此，$F$是一个多项式除以$x_0$的幂所得的商，同时也是除以$x_1$的幂所得的商。由于$x_0$和$x_1$是唯一分解整环$S$中两个不同的素元，$F$是一个多项式。它是$d$次齐次的，所以$F \in S_d$；若$d < 0$，则$F = 0$。
:::

当$n = 1$时，若$d \ge 0$，该空间的维数为$d + 1$。$\mathcal{O}(d)$的一个非$0$的截面计重数共有$d$个零点（@fig:vspc-bundles）。

::: figure fig:vspc-bundles {fig=g7-vspc-bundles width=0.95}
$\mathcal{O}(1)$和$\mathcal{O}(2)$在$\mathbb{P}^1$上的截面，两页都画出了实点。图上方的$s_0 = 1 - t$与$s_1 = s - 1$有公共零点$t = s = 1$。图下方的$s_0 = t - t^2$与$s_1 = s - 1$。
:::

我们可以不依赖该命题，第二次数出截面的个数。设第$U_0$页上的多项式为$\sum p_et^e$，第$U_1$页上的多项式为$\sum q_es^e$，二者的次数都不超过$M$。规则$s_0(t) = t^ds_1(1/t)$是关于系数的线性方程组：对幂$t^e$，得到$p_e = q_{d - e}$，其中下标超出$0, \dots, M$的系数取为$0$。

::: algorithm alg:vspc-sections (过渡函数的部分内容)
输入：$d$，一个上界$M \ge d$满足$M \ge 0$，以及一个素数$p$。对出现的每个$t$的幂，在$\mathbb{F}_p$上写一个方程。返回解空间的维数$2(M + 1) - r$，其中$r$是该方程组的秩。
:::

```go file=examples/G7/gluing/gluing.go region=sections
var rows [][]int
for e := min(0, d-M); e <= max(M, d); e++ { // the power t^e
    row := make([]int, 2*(M+1))
    if 0 <= e && e <= M {
        row[e] = 1 // the coefficient p_e
    }
    if i := d - e; 0 <= i && i <= M {
        row[M+1+i] = p - 1 // minus the coefficient q_i
    }
    rows = append(rows, row)
}
return 2*(M+1) - rank(rows, p)
```

取$M = 10$和$p = 7$，程序对$0 \le d \le 6$返回$d + 1 = \dim S_d$，对$-6 \le d < 0$返回$0$。

## 曲线上的线丛

设$C$为一个光滑射影曲线，$D$是$C$上的一个除子。设$u$是$p \in C$处的一个统一化参数。则$D$是$u^{n_p(D)}$在$p$附近的除子，其中$n_p(D)$是$p$在$D$中的系数：去掉$u$的有限多个其他零点和极点以及$D$上的点。因此存在一个有限开覆盖$U_i$，以及在$U_i$上非零的$f_i \in k(C)$，满足$\operatorname{div} f_i = D$。$f_i$是$D$的局部方程。函数$f_i/f_j$在$U_i \cap U_j$的每一点处的阶为$0$，因此在这些点上是正则且无零点。线丛$\mathcal{O}(D)$的过渡函数为
$$ g_{ij} = \frac{f_i}{f_j} . $$ {#eq:vspc-divisor-bundle}
它的截面就是第八章中的空间$L(D)$。事实上，$s_i = g_{ij}s_j$意味着对所有$i$，$f = s_i/f_i$都是$k(C)$中的同一个元素；而$s_i = ff_i$在$U_i$上正则，当且仅当$\operatorname{div} f + D \ge 0$在$U_i$上成立。

::: theorem thm:vspc-picard (线丛是除子类) {lean="none: Mathlib has no algebraic line bundles on smooth projective curves and no map from divisors to them, so this isomorphism has no statement there"}
设$C$是光滑射影曲线。映射$D \mapsto \mathcal{O}(D)$诱导群同构$\operatorname{Cl}(C) \to \operatorname{Pic}(C)$。
:::

::: proof
*良定义，且是同态。*$D$的两个局部方程组可以在公共覆盖上比较。于是$f_i' = h_if_i$，其中$h_i$是正则且无零点的，所以$g_{ij}' = h_ig_{ij}h_j^{-1}$，两个线丛同构。若$f_i$和$e_i$分别是$D$和$E$的局部方程，那么$f_ie_i$是$D + E$的局部方程。所以$\mathcal{O}(D + E) \cong \mathcal{O}(D) \otimes \mathcal{O}(E)$。

*核。* 若$D = \operatorname{div} f$，则对所有$i$可取$f_i = f$，且$\mathcal{O}(D)$平凡。反之，设$\mathcal{O}(D)$平凡。则$1 = h_i(f_i/f_j)h_j^{-1}$在$U_i$上以无零点的正则函数$h_i$表示。因此，对所有$i$，$h_if_i = h_jf_j$是单个元素$f \in k(C)$，且$\operatorname{div} f = \operatorname{div} f_i = D$在$U_i$上成立。所以$D$是主理想的。这表明该映射在$\operatorname{Cl}(C)$上有定义且单射。

*满射的。* 设$\mathcal{L}$在覆盖$U_1, \dots, U_r$下的过渡函数为$g_{ij}$。由于$C$是不可约的，所有交集均非空，且$g_{ij}$是$k(C)$中的非零元素。令$f_i = g_{i1}$。由@eq:vspc-cocycle可知$g_{ij}f_j = g_{ij}g_{j1} = g_{i1} = f_i$在某个非空开集上成立，因此在$k(C)$中成立。故$f_i/f_j = g_{ij}$在$U_i \cap U_j$上无零点也无极点，且在$\operatorname{div} f_i = \operatorname{div} f_j$处如此。因此存在一个除子$D$，使得对所有$i$都有$D = \operatorname{div} f_i$在$U_i$上成立。向量丛$\mathcal{O}(D)$的过渡函数为$f_i/f_j = g_{ij}$，且$\mathcal{O}(D) \cong \mathcal{L}$。
:::

在$\mathbb{P}^1$上，设$D = d \, q$，其中$q = [0 : 1]$，得到点$x_0 = 0$。局部方程为：$f_0 = 1$在$U_0$上，$f_1 = (x_0/x_1)^d$在$U_1$上。因此$f_0/f_1 = (x_1/x_0)^d$，且$\mathcal{O}(D) = \mathcal{O}(d)$。由@prop:cdiv-line-classes可知，$\mathbb{P}^1$上的每个除子都等价于这样的$D$。所以$\mathbb{P}^1$上的每个线丛都同构于唯一的$\mathcal{O}(d)$，且$\operatorname{Pic}(\mathbb{P}^1) \cong \mathbb{Z}$。同样的结论适用于$\mathbb{P}^n$，其中$n \ge 1$（@exr:vspc-picard-pn）。

::: check chk:vspc-line-bundles
1. 设$\mathcal{O}(3)$在$\mathbb{P}^1$上的一个截面在第一页为$s_0 = t^2 - t$。求$s_1$。该截面的零点是什么？
2. 证明 $\mathcal{O}(d) \otimes \mathcal{O}(e) \cong \mathcal{O}(d + e)$。
3. 一个线丛具有无零点的截面。证明它是平凡的。
:::
