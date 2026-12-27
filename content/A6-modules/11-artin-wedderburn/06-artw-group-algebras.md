---
title: 手工计算群代数
---

## 有理数和实数上的循环群

对有限群$G$和满足$\operatorname{char} k \nmid |G|$的域$k$，马斯克定理指出$k[G]$是半单的[@maschke1899]。第10章已陈述此定理，A8给出了证明。于是由@thm:artw-artin-wedderburn，$k[G]$是若干矩阵环的乘积。本节通过手工计算和使用`examples/A6/wedderburn`中的程序，求出小群的这个乘积。

对于循环群，@thm:ssm-cyclic-group给出$\mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}[x]/(\Phi_d)$。由于$\Phi_d$是$\zeta_d$的最小多项式（@thm:cycl-irreducible），每个因式都是一个域：
$$ \mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}(\zeta_d) , \qquad n = \sum_{d \mid n} \varphi(d) . $$ {#eq:artw-qcn}
所有$n_i$都等于$1$，且$D_i$是域。对于$n = 12$，各次数为$1, 1, 2, 2, 2, 4$（@fig:artw-qcn）。域$\mathbb{Q}(\zeta_3)$和$\mathbb{Q}(\zeta_6)$相等，因为$\zeta_6 = -\zeta_3^2$。尽管如此，它们仍是两个因式，对应两个不同构的单模：生成元$g$在$C_{12}$中，在一个模上作用为$\zeta_3$，在另一个模上作用为$\zeta_6$。因此在@thm:artw-artin-wedderburn中，$D_i$可以重复。

::: figure fig:artw-qcn {fig=a6-artw-qcn width=1.0}
环$\mathbb{Q}[C_{12}]$是六个域$\mathbb{Q}(\zeta_d)$的乘积，每个域对应$12$的一个因子$d$，其中$\zeta_1 = 1$、$\zeta_2 = -1$和$\zeta_4 = i$。每个方框的宽度为其次数$\varphi(d)$，各宽度之和为$12$。
:::

在$\mathbb{R}$上，多项式$x^n - 1$的实根为$1$，当$n$为偶数时还有$-1$。其余根成对出现$\zeta, \bar\zeta$，每对对应一个不可约因式$x^2 - 2\cos(2\pi j/n) x + 1$，并且模这样的因式时，$\mathbb{R}[x]$为$\mathbb{C}$。由中国剩余定理（@thm:rcrt-crt），
$$ \mathbb{R}[C_n] \cong \mathbb{R}^a \times \mathbb{C}^b , \qquad a + 2b = n , $$
当$n$为奇数时，取$a = 1$；当$n$为偶数时，取$a = 2$。例如，$\mathbb{R}[C_{12}] \cong \mathbb{R}^2 \times \mathbb{C}^5$。每个因式$\mathbb{Q}(\zeta_d)$（其中$d \geq 3$不小于 3）给出$\varphi(d)/2$个$\mathbb{C}$因式@eq:artw-qcn。

## 对称群 $S_3$

设$S_3$置换$k^3$的坐标，设$V = \{ v \in k^3 : v_1 + v_2 + v_3 = 0 \}$，取$k^3$的标准基$b_1, b_2, b_3$，以及$V$的基$u_1 = b_1 - b_2$、$u_2 = b_2 - b_3$。对于对换$t = (1\,2)$和$3$-循环$c = (1\,2\,3)$，我们得到$tu_1 = -u_1$、$tu_2 = u_1 + u_2$、$cu_1 = u_2$和$cu_2 = -u_1 - u_2$。因此
$$ \rho(t) = \begin{bmatrix} -1 & 1 \\ 0 & 1 \end{bmatrix} , \qquad \rho(c) = \begin{bmatrix} 0 & -1 \\ 1 & -1 \end{bmatrix} , \qquad \rho(tc) = \begin{bmatrix} 1 & 0 \\ 1 & -1 \end{bmatrix} . $$
另外两个模的维数都是$1$。在平凡模上，对所有$g$都有$\varepsilon(g) = 1$；在符号模上，$g$的作用为$\operatorname{sgn}(g) = \pm 1$。

::: proposition prop:artw-cs3 ($S_3$的群代数) {lean="none: the isomorphism needs explicit matrices for the representation of dimension 2 and a dimension count, a long computation that is not in Lean yet"}
设 $k$为 $\mathbb{Q}$、$\mathbb{R}$或 $\mathbb{C}$。映射 $\theta : x \mapsto (\varepsilon(x), \operatorname{sgn}(x), \rho(x))$是同构。
$$ k[S_3] \cong k \times k \times M_2(k) . $$
平凡模、符号模和$2$维模是单的$k[S_3]$-模，且$6 = 1^2 + 1^2 + 2^2$。
:::

::: proof
映射$\theta$是环同态，因为$\varepsilon$、$\operatorname{sgn}$和$\rho$都保持乘积。设$e_1 = \tfrac{1}{6} \sum_g g$、$e_2 = \tfrac{1}{6} \sum_g \operatorname{sgn}(g) g$和$e_3 = 1 - e_1 - e_2 = \tfrac{1}{3}(2 - c - c^2)$。对于$v \in V$，向量$w = \sum_g gv$被$c$固定，所以$w_1 = w_2 = w_3$，并且$w = 0$，因为$w \in V$。因此$\rho(\sum_g g) = 0$。同样，$w = \sum_g \operatorname{sgn}(g) gv$满足$hw = \operatorname{sgn}(h) w$，所以$c$固定$w$和$w = 0$。结合$\sum_g \operatorname{sgn}(g) = 0$，得到
$$ \theta(e_1) = (1, 0, 0) , \qquad \theta(e_2) = (0, 1, 0) , \qquad \theta(e_3) = (0, 0, I) . $$
矩阵$I$、$\rho(t)$、$\rho(c)$、$\rho(tc)$线性无关：把它们看成向量$(a_{11}, a_{12}, a_{21}, a_{22})$，其行列式为$-3 \neq 0$。所以$\rho$把$k[S_3]$映满到$M_2(k)$，而$\theta(e_3 x) = (0, 0, \rho(x))$填满第三个因子。由$\theta(e_1)$和$\theta(e_2)$，映射$\theta$是满射。两边维数都是$6$，所以$\theta$是同构。乘积的简单模是$k$、$k$和$k^2$（@thm:artw-artin-wedderburn），它们就是上述三个模。
:::

在$\mathbb{C}$上，这就是@fig:artw-opening所画的图。证明还表明$V$是单的，因为$M_2(k)$在$k^2$上的作用没有不变直线。幂等元需要用到$1/6$，所以在$\mathbb{F}_2$和$\mathbb{F}_3$上失效。在$\mathbb{F}_3$上，行列式$-3$也是$0$，所以这四个矩阵不再构成基。事实上，$\mathbb{F}_2[S_3]$和$\mathbb{F}_3[S_3]$都不是半单的（@sec:artw-nilpotent）。

## 四元数群

设$Q_8 = \{\pm 1, \pm i, \pm j, \pm k\}$为四元数群（@def:cos-quaternion），并记为$z = -1 \in Q_8$。在$\mathbb{R}[Q_8]$中，元素$z$是基向量，而非数$-1$。它与$z^2 = 1$处于中心位置，幂等元$\tfrac{1}{2}(1 \pm z)$将代数分为两部分（@fig:artw-rq8）。

::: proposition prop:artw-rq8 ($Q_8$的实群代数) {lean="none: the isomorphism needs the quaternion representation and a dimension count, a long computation that is not in Lean yet"}
$\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$。所以$\mathbb{R}[Q_8]$有五个单模：四个维数为$1$，一个维数为$4$$\mathbb{H}$。
:::

::: proof
设$e_{\pm} = \tfrac{1}{2}(1 \pm z)$。这些是中心幂等元，满足$e_+ + e_- = 1$和$e_+ e_- = 0$，因此作为环有$\mathbb{R}[Q_8] = \mathbb{R}[Q_8] e_+ \times \mathbb{R}[Q_8] e_-$。从$Q_8$到四元数的映射$g \mapsto g$可延拓为代数映射$\psi : \mathbb{R}[Q_8] \to \mathbb{H}$，它把$z$映为数$-1$。它是满射，因为$1, i, j, k$都在像中，且$\psi(e_+) = 0$。现在$e_-(zg) = -e_- g$，所以$\mathbb{R}[Q_8] e_-$由$e_-$、$e_- i$、$e_- j$、$e_- k$张成。因此$\psi$把这个维数不超过$4$的因子映到$\mathbb{H}$上，并且它是同构。

另一个因子是$\mathbb{R}[Q_8] e_+ \cong \mathbb{R}[Q_8/\langle z \rangle]$，因为$g \mapsto g\langle z \rangle$是满射，核为$\mathbb{R}[Q_8] e_-$。商为$C_2 \times C_2$，由$i$和$j$的像生成。它的四个符号特征$\chi$满足$\chi(i), \chi(j) \in \{\pm 1\}$，给出映射$\mathbb{R}[C_2 \times C_2] \to \mathbb{R}^4$。其矩阵是$4 \times 4$的符号矩阵，各行正交，因而可逆，所以$\mathbb{R}[Q_8] e_+ \cong \mathbb{R}^4$。
:::

::: figure fig:artw-rq8 {fig=a6-artw-rq8 width=0.85}
$\mathbb{R}[Q_8]$的五个因子。幂等元$e_+$给出四个$\mathbb{R}$的拷贝，对应$i$和$j$的符号的每一种选择。幂等元$e_-$给出$\mathbb{H}$，其维数为$4$。
:::

正方形的二面体群$D_4$的阶也是$8$，而@exr:artw-d4-q8表明$\mathbb{R}[D_4] \cong \mathbb{R}^4 \times M_2(\mathbb{R})$。所以这两个实群代数不同：$M_2(\mathbb{R})$含有非零幂零元$E_{12}$，而$\mathbb{R}^4 \times \mathbb{H}$没有。在$\mathbb{C}$上，这一差异消失，如下一个定理所示。

## 平方和

::: theorem thm:artw-sum-of-squares (平方和)
设$G$为有限群。则$\mathbb{C}[G] \cong M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C})$，其中$r$是$G$的共轭类个数，并且
$$ |G| = n_1^2 + \dots + n_r^2 . $$ {#eq:artw-sum-of-squares}
类和$z_C = \sum_{g \in C} g$每个共轭类$C$对应一个，构成$\mathbb{C}[G]$的中心的一组基。
:::

::: proof
由马斯克定理，$\mathbb{C}[G]$是半单$\mathbb{C}$-代数。由@cor:artw-closed知，对某个$r$，它是$\prod_{i=1}^{r} M_{n_i}(\mathbb{C})$，且$|G| = \sum n_i^2$。$M_n(\mathbb{C})$的中心是$\mathbb{C} I$（@prop:rng-matrix-center），所以乘积的中心维数为$r$。设$x = \sum_g a_g g$。对$h \in G$，有$hxh^{-1} = \sum_g a_g \, hgh^{-1}$。由于$G$张成$\mathbb{C}[G]$，$x$属于中心当且仅当它与每个$h \in G$可交换。因为$G$是一组基，这当且仅当对所有$g$和$h$都有$a_{hgh^{-1}} = a_g$，即$g \mapsto a_g$在每个共轭类上为常数（@def:act-conjugacy-class）。类和构成这些$x$的一组基，所以$r$等于共轭类个数。
:::

::: lean thm:artw-sum-of-squares
:::

平凡模给出一个$n_i = 1$。对于$S_3$，它有$3$个类，$6 = 1 + n_2^2 + n_3^2$迫使$1 + 1 + 4$。群$D_4$和$Q_8$都有$5$个类，大小分别为$1, 1, 2, 2, 2$。于是$8 = 1 + n_2^2 + \dots + n_5^2$迫使$8 = 1 + 1 + 1 + 1 + 4$，所以
$$ \mathbb{C}[D_4] \cong \mathbb{C}[Q_8] \cong \mathbb{C}^4 \times M_2(\mathbb{C}) . $$
这两个群不同构，因为$D_4$有$5$个阶为$2$的元素，而$Q_8$只有一个（@fig:artw-dimensions）。因此复群代数不能确定群。

::: figure fig:artw-dimensions {fig=a6-artw-dimensions width=0.95}
群 $D_4$ 和 $Q_8$。左边是它们共轭类的大小 $1, 1, 2, 2, 2$。右边是 $\mathbb{C}[G]$ 的块：四个 $1 \times 1$ 块和一个 $2 \times 2$ 块。两行一致，尽管 $D_4$ 有 $5$ 个阶为 $2$ 的元素，而 $Q_8$ 有 $1$ 个。
:::

## 两种算法

@thm:artw-sum-of-squares的证明从共轭类出发给出群代数的中心。它在$\mathbb{Q}$上也成立。

::: algorithm alg:artw-center (群代数的中心) {lean="none: the proof that the method is correct needs that the class sums form a basis of the center of the group algebra, which is not in Lean yet"}
输入：有限群$G$的乘法表。输出：$\mathbb{Q}[G]$的中心的一组基。

1. 将 $G$ 分成共轭类 $C_1, \dots, C_r$
2. 对每个$j$，构造类和$z_j = \sum_{g \in C_j} g$
3. 返回 $z_1, \dots, z_r$
:::

`Center`的`examples/A6/wedderburn`方法按上述算法进行。它还验证每个类和与每个$h \in G$都可交换，并验证$r$是中心的维数（以秩计算）：

```go file=examples/A6/wedderburn/wedderburn.go region=center
var sums []Elem
for _, c := range g.Classes() {
    z := g.Zero()
    for _, a := range c {
        z[a].SetInt64(1) // the coefficients are constant on the class
    }
    for h := range g.Elems {
        if !Equal(g.Prod(g.Basis(h), z), g.Prod(z, g.Basis(h))) {
            panic("wedderburn: a class sum is not central")
        }
    }
    sums = append(sums, z)
}
if g.CenterDim() != len(sums) {
    panic("wedderburn: the center has the wrong dimension")
}
return sums
```

对于阿贝尔群$G = C_{n_1} \times \dots \times C_{n_k}$，环$\mathbb{Q}[G]$是交换的，所以它的所有因子都是域。每个因子$K$由$G$的像张成，而该像是$K^\times$的有限子群。这个子群是循环的（@prop:fab-field-cyclic），设其阶为$d$，则$K = \mathbb{Q}(\zeta)$，其中$\zeta \in K$是$d$次本原单位根。由于$\Phi_d$不可约（@thm:cycl-irreducible），$K \cong \mathbb{Q}(\zeta_d)$。数一数环映射$\mathbb{Q}[G] \to \mathbb{C}$。它们就是群映射$G \to \mathbb{C}^\times$，把$C_{n_i}$的每个生成元映到$n_i$次单位根。所以它们构成一个与$G$同构的群，而像的阶为$d$的映射个数，等于阶为$d$的元素个数。另一方面，每个这样的映射都经由一个域$\mathbb{Q}(\zeta_d)$分解，而它在$\mathbb{C}$中有$\varphi(d)$个嵌入。所以$\mathbb{Q}(\zeta_d)$出现$a_d$次，其中$a_d \varphi(d)$是$G$中阶为$d$的元素个数。

::: algorithm alg:artw-blocks (小群代数的块) {lean="none: the proof needs the splitting of the rational group algebra of a cyclic group by cyclotomic polynomials, a long argument that is not in Lean yet"}
一个阿贝尔群 $G = C_{n_1} \times \dots \times C_{n_k}$，或 $G = S_3$。输出 $\mathbb{Q}[G]$的因数。

1. 如果$G$是阿贝尔群：对于每个$d$，令$a_d$为阶为$d$的元素个数除以$\varphi(d)$，并返回因子$\mathbb{Q}(\zeta_d)^{a_d}$
2. 若$G = S_3$：由式$e_1 = \tfrac{1}{6} \sum_g g$、$e_2 = \tfrac{1}{6} \sum_g \operatorname{sgn}(g) g$和$e_3 = 1 - e_1 - e_2$得出，返回块$\mathbb{Q}[S_3] e_i$
3. 验证结果：对于阿贝尔群$G$，$a_d$也是阶为$d$的循环子群的个数，因为每个这样的子群有$\varphi(d)$个生成元；对于$G = S_3$，各维数之和为$|G|$
:::

函数`AbelianQ`执行第1步。对于$C_3 \times C_3$，它返回$\mathbb{Q} \times \mathbb{Q}(\zeta_3)^4$，因为$8$个元素的阶为$3$和$\varphi(3) = 2$。对于第3步，它分别计算循环子群，并将两个度数的排序列表$\varphi(d)$进行比较。`CyclicQ`将排序后的度数与`Dims`中的`examples/A6/semisimple`的度数进行比较。

```go file=examples/A6/wedderburn/wedderburn.go region=abelian
order := 1
for _, n := range ns {
    order *= n
}
count := map[int]int{} // count[d] = the number of elements of order d
for x := range order {
    count[elemOrder(x, ns)]++
}
blocks := map[int]int{}
for d, c := range count {
    if c%phi(d) != 0 {
        panic("wedderburn: phi(d) does not divide the count")
    }
    blocks[d] = c / phi(d)
}
err := sameDegrees(degrees(blocks), degrees(cyclicSubgroups(ns)))
if err != nil {
    panic(err)
}
return blocks
```

函数`S3Blocks`执行第2步。它验证$e_i$是中心正交幂等元，并求出块的维度$1, 1, 4$作为秩：

```go file=examples/A6/wedderburn/wedderburn.go region=s3
e[0], e[1], e[2] = g.Zero(), g.Zero(), g.Basis(0)
for a, p := range g.Elems {
    e[0][a].SetFrac64(1, 6)
    e[1][a].SetFrac64(int64(sign(p)), 6)
}
for a := range e[2] {
    e[2][a].Sub(e[2][a], new(big.Rat).Add(e[0][a], e[1][a]))
}
total := 0
for i := range 3 {
    for j := range 3 {
        want := g.Zero()
        if i == j {
            want = e[i]
        }
        if !Equal(g.Prod(e[i], e[j]), want) {
            panic("wedderburn: the idempotents are not orthogonal")
        }
    }
    for h := range g.Elems {
        if !Equal(g.Prod(g.Basis(h), e[i]), g.Prod(e[i], g.Basis(h))) {
            panic("wedderburn: an idempotent is not central")
        }
    }
    dims[i] = g.LeftRank(e[i])
    total += dims[i]
}
if dims != [3]int{1, 1, 4} || total != g.Order() {
    panic("wedderburn: the blocks of Q[S_3] are not 1, 1, 4")
}
return e, dims
```

::: check chk:artw-group-algebras
1. 写出$\mathbb{Q}[C_8]$和$\mathbb{R}[C_8]$作为域的乘积。
2. 一个阶为$10$的群有$\mathbb{C}[G] \cong \mathbb{C}^2 \times M_2(\mathbb{C})^2$个共轭类，它有多少个共轭类？$G$是阿贝尔群吗？
3. 为何没有阶为$12$的群恰好有$2$个共轭类？
:::
