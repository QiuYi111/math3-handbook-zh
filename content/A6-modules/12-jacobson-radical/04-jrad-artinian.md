---
title: 一个Artin环的根
---

## 根是幂零的

::: theorem thm:jrad-artinian-nilpotent (Artin环的根是幂零的)
设$R$为左阿廷环，且$J = J(R)$。则对某个$k$，有$J^k = 0$。因此$J$是$R$中最大的幂零左理想，也是最大的零左理想。
:::

::: proof
链 $J \supseteq J^2 \supseteq J^3 \supseteq \cdots$ 停止，所以存在 $k$ 使 $J^k = J^{k+1} = \cdots$。令 $I = J^k$，于是 $I^2 = I$，并假设 $I \neq 0$。满足 $IL \neq 0$ 的左理想 $L$ 的集合包含 $R$，所以它有极小元 $L$（@def:flen-artinian-module）。由于 $IL \neq 0$，存在 $a \in L$ 使 $Ia \neq 0$。现在 $Ia$ 是 $L$ 中的左理想，且 $I(Ia) = I^2 a = Ia \neq 0$。由极小性，$Ia = L$，所以对某个 $x \in I \subseteq J$，有 $a = xa$。于是 $(1 - x)a = 0$，而由 @thm:jrad-characterizations，$1 - x$ 是单位，所以 $a = 0$。这与 $Ia \neq 0$ 矛盾。所以 $J^k = 0$。

幂零左理想是零的，而由@prop:jrad-nil-in-radical，零左理想包含于$J$。由于$J$是幂零的，它是这两种左理想中最大的。
:::

::: lean thm:jrad-artinian-nilpotent
:::

每个单模都被$J$零化，所以单$R$-模就是单$R/J$-模。下一个定理表明$R/J$是半单的，所以第11章列出了它们。

## 商是半单的

::: theorem thm:jrad-semisimple-quotient (关于根的商)
设$R$为左阿廷环，且$J = J(R)$。

1. $R/J$是一个半单环。
2. $R$恰在$J = 0$时是半单的。
:::

::: proof
1. 环$R/J$是左阿廷环，因为它是$R$的商环（@prop:flen-extension）。设$L/J$是$R/J$的一个幂零左理想，且$L^m \subseteq J$。由@thm:jrad-artinian-nilpotent中的$J^k = 0$，得$L^{mk} \subseteq J^k = 0$，所以$L$是幂零的，且$L \subseteq J$。因此$L/J = 0$，由@thm:artw-no-nilpotent可知$R/J$是半单的。

2. 若$J = 0$，则由1可知$R \cong R/J$是半单的。若$R$是半单的，则由@thm:jrad-artinian-nilpotent可知$J$是幂零左理想，因此由@thm:artw-no-nilpotent得$J = 0$。
:::

::: lean thm:jrad-semisimple-quotient
:::

所以，一个环是半单的当且仅当它是左阿廷环且满足$J(R) = 0$，因为半单环具有有限长度（@cor:ssm-ring-finite）。两个条件都是必需的：$\mathbb{Z}$满足$J = 0$但不是阿廷环，而$T_2(k)$是阿廷环且满足$J \neq 0$。

由@thm:artw-artin-wedderburn和$R/J \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r)$，$R$恰有$r$个同构意义下的单模。三个例子：

- $T_n(k)/J \cong k^n$，所以$T_n(k)$有$n$个单模$S_1, \dots, S_n$。每个单模都是$k$，$a$在其上的作用是它的对角元素$a_{ii}$。
- $\mathbb{F}_p[C_p]/J \cong \mathbb{F}_p$，所以唯一的单模是 $\mathbb{F}_p$，其中 $g$ 作用为 $1$。
- $\mathbb{F}_2[C_6]/J \cong \mathbb{F}_2[t]/(t^3 - 1) \cong \mathbb{F}_2 \times \mathbb{F}_4$，因为 $t^3 - 1 = (t - 1)(t^2 + t + 1)$。所以有两个单模，维数分别为 $1$ 和 $2$。

## 有限维代数

设$A$是域$k$上的有限维代数。则$A$是左阿廷环，因为左理想是子空间。

::: proposition prop:jrad-finite-dimensional (代数的根) {lean="none: the trace test in characteristic 0 needs the traces of powers of nilpotent left multiplications, a long argument that is not in Lean yet"}
设$A$是域$k$上的有限维代数。

1. $x \in J(A)$ 当且仅当对每个 $a \in A$，$ax$ 是幂零的。
2. 若$\operatorname{char} k = 0$，则$x \in J(A)$当且仅当对每个$a \in A$有$\operatorname{tr}(L_{ax}) = 0$，其中$L_y : A \to A$是映射$z \mapsto yz$。
:::

::: proof
1. 若$x \in J(A)$，则由@thm:jrad-artinian-nilpotent可知$ax \in J(A)$是幂零的。反之，若每个$ax$都是幂零的，则$Ax$是零左理想。由@prop:jrad-nil-in-radical可知它属于$J(A)$，且$x = 1 \cdot x \in J(A)$。

2. 若$x \in J(A)$，则$ax$是幂零的，所以$L_{ax}$是幂零的，其迹为$0$。反之，令$I$为所有满足$\operatorname{tr}(L_{ax}) = 0$对一切$a$成立的$x$组成的集合。它是子空间，也是左理想，因为$\operatorname{tr}(L_{a(bx)}) = \operatorname{tr}(L_{(ab)x}) = 0$。令$y \in I$。由于$L_{y^j} = L_y^j$，取$a = y^{j-1}$就得$\operatorname{tr}(L_y^j) = 0$对一切$j \geq 1$成立。设$\mu_1, \dots, \mu_s$是$L_y$在代数闭包中的互异非零特征值，重数分别为$c_1, \dots, c_s$。则$\sum_i c_i \mu_i^j = 0$对$j = 1, \dots, s$成立。矩阵$(\mu_i^j)$是范德蒙德矩阵乘以$\mu_i$的对角矩阵，所以可逆，且每个$c_i = 0$属于$k$。在特征$0$下，这迫使$s = 0$。所以$L_y$是幂零的，且$y^N = L_y^N(1) = 0$对大的$N$成立，因此$y$是幂零的。所以$I$是零的，由@prop:jrad-nil-in-radical得$I \subseteq J(A)$。
:::

第二部分在特征$p$下失效。在$\mathbb{F}_2[C_2]$中，映射$L_1$是平面的恒等变换，其迹为$2 = 0$，而$L_g$交换基$1, g$，其迹为$0$。所以所有迹都为零，而$J = \mathbb{F}_2(1 + g)$是一条直线。

::: algorithm alg:jrad-radical (一个小代数的根) {lean="none: the proof that the method is correct rests on the trace test for the radical, which is not in Lean yet"}
输入：一个$\mathbb{Q}$上的代数$A$，或一个小域$\mathbb{F}_p$，由其结构常数$e_i e_j = \sum_l c_{ijl} e_l$给出。输出：$J(A)$的一组基。

1. 在 $\mathbb{Q}$ 上：构造矩阵 $T_{ij} = \operatorname{tr}(L_{e_i e_j})$，并返回核 $\{ x : Tx = 0 \}$ 的一组基
2. 在 $\mathbb{F}_p$ 上：列出 $A$ 中是幂零的元素 $x$；对每个 $a \in A$，保留使 $ax$ 为幂零的元素，或在 $A$ 为交换时保留全部；返回所保留集合的一组基。
3. 验证结果是一个子空间、一个双边理想且是幂零的。
:::

由于$\operatorname{tr}(L_{ax})$关于$a$和$x$是线性的，步骤1只需$a = e_i$和$\operatorname{tr}(L_{e_i x}) = \sum_j T_{ij} x_j$。函数`RadicalQ`对`examples/A6/radical`执行步骤1：

```go file=examples/A6/radical/radical.go region=trace
// T[i][j] = tr(L_{e_i e_j}), the sum over k of the e_k-coefficient
// of (e_i e_j) e_k.
t := make([][]*big.Rat, a.N)
for i := range a.N {
    t[i] = zeroRat(a.N)
    for j := range a.N {
        for k := range a.N {
            prod := a.Mul(a.Table[i][j], unitRat(a.N, k))
            t[i][j].Add(t[i][j], prod[k])
        }
    }
}
basis := kernelQ(t) // the x with T x = 0
```

函数 `RadicalFp` 在所有 $p^{\dim A}$ 个元素中搜索，对 $\mathbb{F}_p$ 执行步骤 2。在维数 $N$ 中，元素 $y$ 是幂零的当且仅当 $y^{N+1} = 0$。

```go file=examples/A6/radical/radical.go region=search
all := a.Elements()
comm := a.Commutative()
var rad [][]int
for _, x := range all {
    if !a.IsNilpotent(x) {
        continue // each element of J(A) is nilpotent
    }
    in := true
    if !comm { // else r x is nilpotent with x
        for _, r := range all {
            if !a.IsNilpotent(a.Mul(r, x)) {
                in = false
                break
            }
        }
    }
    if in {
        rad = append(rad, x)
    }
}
```

对于$T_4(\mathbb{Q})$，该程序找到$\dim J = 6$。对于对称群$S_3$，它找到$\dim J(\mathbb{F}_3[S_3]) = 4$，且维度为$1$的$J(\mathbb{F}_2[S_3])$，由群的和张成。因此，半单商$\mathbb{F}_2[S_3]/J$的维度为$5$，而$\mathbb{F}_3[S_3]/J$的维度为$2$。

::: check chk:jrad-artinian
1. 求使 $J^k = 0$ 对 $R = \mathbb{Z}/72$ 成立的最小 $k$，并求 $R$ 的单模。
2. 计算 $\operatorname{tr}(L_1)$、$\operatorname{tr}(L_g)$ 和 $\operatorname{tr}(L_{g^2})$ 在 $\mathbb{F}_3[C_3]$ 中的值。@prop:jrad-finite-dimensional 的第2部分在那里成立吗？
:::
