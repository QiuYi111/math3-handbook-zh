---
title: 机器生成有限空间上的层
---

## 层表示为一组矩阵的列表

设 $X$ 是有限拓扑空间。每个点 $x$ 都有最小的开邻域 $U_x$，即包含 $x$ 的所有开集之交。若 $y \in U_x$，则 $U_y \subseteq U_x$。当 $y \in U_x$ 时，从 $x$ 向 $y$ 画箭头，如 @fig:lrs-finite 所示。一个集合是开集，当且仅当没有箭头离开它。

一个关于$X$的层由其在集合$U_x$（@prop:shv-finite）上的取值给出。固定一个素数$p$。对于一个在$\mathbb{F}_p$上取值于有限维向量空间的层$\mathcal{F}$，其数据为

- 为每个点$x$给定一个维数$d_x$，其中$V_x = \mathbb{F}_p^{d_x}$是空间$\mathcal{F}(U_x)$，
- 一个矩阵 $r_{xy} : V_x \to V_y$，对每个 $y \in U_x$ 与 $y \ne x$，有 $d_y$ 行和 $d_x$ 列，

使得 $r_{xz} = r_{yz} \, r_{xy}$ 对所有 $y \in U_x$ 和 $z \in U_y$ 成立，其中 $r_{xx}$ 是恒等映射。点 $x$ 的每个开邻域都包含 $U_x$，因此 $V_x$ 也是 $x$ 处的茎。

::: figure fig:lrs-finite {fig=g13-lrs-finite width=0.95}
两个有限空间。每个点$x$旁边标出该层在$U_x$处的值。左图：将@ex:lrs-two-gluings与它的环$R_1$、$R_2$和$K$粘合而成的空间。右图：包含四个点的圆，以及扭曲层。每张矩阵只有一个元素，其中仅有对应$b$到$d$的那个元素是$-1$。空心圆表示开点。
:::

根据@prop:shv-finite，开集$W$上的截面是一族$(s_x)_{x \in W}$，满足$s_x \in V_x$，且对所有$x \in W$和$y \in U_x$有$r_{xy} s_x = s_y$。所以
$$ \mathcal{F}(W) = \ker \Bigl( \prod_{x \in W} V_x \longrightarrow \prod_{x \in W} \ \prod_{y \in U_x, \, y \ne x} V_y \Bigr) , \qquad (s_x) \longmapsto (r_{xy} s_x - s_y) . $$ {#eq:lrs-kernel}

## 算法

::: algorithm alg:lrs-sections (定义在开集上的截面)
1. 给每个点$x \in W$分配一个$d_x$列的区块，$s_x$的每个元素占一列
2. 对每个$x \in W$和满足$y \ne x$的每个$y \in U_x$：
3. | 对$i = 1, \dots, d_y$：在$x$块的$-1$列中，加上$r_{xy}$块的$i$行与$y$块的$i$列的对应元素。
4. 用行化简求矩阵在$\mathbb{F}_p$上的核空间的一组基
:::

```go file=examples/G13/sheaves/sheaves.go region=sections
at, n := s.offsets(w)
var rows [][]int
for _, x := range w {
    for _, y := range s.Opens[x] {
        if y == x {
            continue
        }
        for i, r := range s.Res[[2]int{x, y}] {
            row := make([]int, n) // the entry i of r s_x - s_y
            copy(row[at[x]:], r)
            row[at[y]+i] = s.P - 1
            rows = append(rows, row)
        }
    }
}
return kernel(rows, n, s.P)
```

函数`kernel`就是模$p$的行化简。该算法正确，因为各行对应@eq:lrs-kernel中的方程。如果$X$有$n$个点，并且处处有$d_x \le d$，那么矩阵最多有$nd$列、最多有$n^2 d$行。于是行化简最多需要$n^2 d \cdot (nd)^2 = n^4 d^3$次乘法（相差一个常数因子）。

::: algorithm alg:lrs-support (节的支撑集)
1. 从一个空列表开始
2. 对每个$x \in W$：若$s$的$x$块中有一个元素在$\mathbb{F}_p$上不等于$0$，就把$x$加入列表
3. 返回列表
:::

```go file=examples/G13/sheaves/sheaves.go region=support
at, _ := s.offsets(w)
var out []int
for _, x := range w {
    germ := v[at[x] : at[x]+s.Dim[x]]
    if slices.ContainsFunc(germ, func(a int) bool { return a%s.P != 0 }) {
        out = append(out, x)
    }
}
return out
```

$x$的块是胚$s_x$，因此该列表是支撑（@def:lrs-support）。

## 计算连通分量个数

::: example ex:lrs-finite-constant (有限空间上的常值层)
设 $\mathcal{F} = \underline{\mathbb{F}_p}$。所有 $V_x$ 都是 $\mathbb{F}_p$，所有矩阵都是 $(1)$。因此，若存在从 $x$ 到 $y$ 的箭头，$W$ 上的截面满足$s_x = s_y$。设 $C_1, \dots, C_c$ 为 $W$ 中的点按箭头沿任意方向首尾相连而分成的类。截面就是给每个类一个数，所以 $\mathcal{F}(W)$ 的维数是 $c$。

这些类就是$W$的连通分量。确实，没有箭头离开一个类，所以每个类都是开集；又因为它是其余各类的补集，所以也是闭集。如果一个类是两个不相交开集$A$和$B$的并，那么就没有箭头连接$A$和$B$，因此其中一个必为空集。

该程序转而求核的维数。测试将它与$60$个随机空间中$c$的值作比较，所有开集上的两个计数都一致。
:::

## 一个圆上有四个点

设$X = \{a, b, c, d\}$并取$U_a = \{a, c, d\}$、$U_b = \{b, c, d\}$、$U_c = \{c\}$和$U_d = \{d\}$，如@fig:lrs-finite右图所示。这个空间模仿了@fig:lrs-twisted的圆。把圆上的两个点分别映到$a$和$b$，把这两个点之间的两段开弧分别映到$c$和$d$。这个映射是连续的：$U_a$和$U_b$的原像是圆去掉一个点，$\{c, d\}$的原像是两段弧的并，就像@ex:lrs-twisted中的$P$和$Q$那样。

::: example ex:lrs-finite-circle (手工计算与机器计算两种层)
所有茎都是 $\mathbb{F}_p$。从 $b$ 到 $d$ 的矩阵是 $(q)$，另外三个是 $(1)$。没有两个箭头首尾相接，所以矩阵之间没有相容性条件。当 $q = 1$ 时是常值层，当 $q = -1$ 时是扭曲层。

*手工计算。* 全局截面是一族元素，满足 $s_c = s_a$、$s_d = s_a$、$s_c = s_b$ 和 $s_d = q s_b$。因此有 $s_a = s_b$ 和 $(q - 1) s_b = 0$。若在 $\mathbb{F}_p$ 中 $q \ne 1$，则唯一的截面是 $0$。

*用机器计算。* 按$a, b, c, d$的顺序，对应$W = X$的矩阵的各行为
$$ \begin{pmatrix} 1 & 0 & -1 & 0 \\ 1 & 0 & 0 & -1 \\ 0 & 1 & -1 & 0 \\ 0 & q & 0 & -1 \end{pmatrix} . $$
它的行列式（相差一个符号）是$1 - q$。对七个开集，程序求得的维数为

| $W$ | $\varnothing$ | $\{c\}$ | $\{d\}$ | $\{c, d\}$ | $U_a$ | $U_b$ | $X$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $q = 1$，每一个 $p$ | $0$ | $1$ | $1$ | $2$ | $1$ | $1$ | $1$ |
| $q = -1$, $p = 3$ | $0$ | $1$ | $1$ | $2$ | $1$ | $1$ | $0$ |
| $q = -1$, $p = 2$ | $0$ | $1$ | $1$ | $2$ | $1$ | $1$ | $1$ |

在$\mathbb{F}_2$中有$-1 = 1$，因此当$p = 2$时，扭曲层就是常值层。对奇数的$p$，维数只在$X$上不同。
:::

::: check chk:lrs-computing
1. $W = U_a$与$W = \{c, d\}$在@ex:lrs-finite-circle中的矩阵尺寸分别是多少？
2. 该算法从未使用条件$r_{xz} = r_{yz} \, r_{xy}$。在一个有三个点的空间上给出违反该条件的矩阵，并说明哪里出错。
3. 设$X = \{s, \eta\}$为@ex:lrs-two-point的空间。给出一个关于$\mathbb{F}_3$的向量空间层及其支撑为$\{s\}$的全局截面。是否存在一个关于该层、支撑为$\{\eta\}$的全局截面？
:::
