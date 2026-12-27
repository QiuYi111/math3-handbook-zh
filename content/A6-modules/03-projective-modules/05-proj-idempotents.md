---
title: 幂等矩阵
---

## 用矩阵表示投射模

有限生成投射模是某个$R^n$的直和因子，而直和因子是幂等自同态的像。对任意环，把$R^n$的元素写成行。由第1章（@thm:lmod-end-free和@sec:lmod-free），$R^n$的自同态是映射$u \mapsto ua$，其中$a \in M_n(R)$。先作$u \mapsto ua$再作$u \mapsto ub$的复合是$u \mapsto uab$。所以自同态$u \mapsto ue$是幂等的，当且仅当$e^2 = e$在$M_n(R)$中成立。

::: theorem thm:proj-idempotent (射影模与幂等矩阵) {lean="none: this library has not stated parts 1 and 3 yet"}
设$R$是一个环。

1. 左$R$-模$P$是有限生成且投射的，当且仅当对某个$n$和某个幂等元$e \in M_n(R)$，有$P \cong R^n e = \{ue : u \in R^n\}$。
2. 设$e \in M_n(R)$是幂等元，则$R^n = R^n e \oplus R^n(1 - e)$。
3. 如果$e \in M_n(R)$是幂等的，且存在可逆的$g \in M_n(R)$使$f = g^{-1}eg$成立，则$f$是幂等的，且$R^n f \cong R^n e$。
:::

::: proof
1. 如果$P$由$n$个元素生成且是投射的，则@thm:proj-equivalent中的形式 4 给出$R^n$的一个幂等自同态，其像同构于$P$；该自同态为$u \mapsto ue$，且满足$e^2 = e$。反之，$R^n e$由$e$的各行生成，并由 2 可知它是$R^n$的直和项，因此它是投射的。

2. 这就是对幂等元$u \mapsto ue$应用的@thm:lmod-summands-idempotents。

3. $f^2 = g^{-1}e^2g = f$。映射$x \mapsto xg$把$R^n e$送到$R^n f$，因为$ueg = ugf$；同样，$x \mapsto xg^{-1}$把$R^n f$送回$R^n e$。这两个映射互为逆映射，且都是$R$-线性的。
:::

在交换环上，我们可以改用列。这时，$eR^n = \{ev : v \in R^n\}$是幂等自同态$v \mapsto ev$的像，定理中以$eR^n$代替$R^n e$仍然成立。对于@sec:proj-ideal的理想$I$，@eq:proj-ideal-idempotent的矩阵$e$满足$eR^2 = \varphi(I) \cong I$。

3 的逆命题不成立。如果 $f = g^{-1}eg$，那么 $x \mapsto xg$ 也把 $R^n(1 - e)$ 映射到 $R^n(1 - f)$，因此共轭幂等元具有同构的像与同构的补元。具有同构像和补元但补元不互为同构的两个幂等元不是共轭的，且 @sec:proj-stably-free 在 $M_3(R)$ 中于环 $R$（球面上多项式函数环）中找到了这样的一个对。反之，当 $e$ 和 $f$ 满足 $R^n e \cong R^n f$ 且 $R^n(1 - e) \cong R^n(1 - f)$（@exr:proj-conjugate）时，它们是共轭的。

## 域上的迹与秩

::: proposition prop:proj-trace-rank (幂等元的迹)
设$k$是一个域，$e \in M_n(k)$是秩为$r$的幂等元。则$e$共轭于有$r$个 1 的$\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$，且$\operatorname{tr} e = r \cdot 1$在$k$中成立。$M_n(k)$中的两个幂等元共轭当且仅当它们的秩相同。
:::

::: proof
按列作用。对列用@thm:proj-idempotent的第 2 部分，得$k^n = ek^n \oplus (1 - e)k^n$和$(1 - e)k^n = \ker e$。在$ek^n$上，映射$e$是恒等映射，因为$e(ev) = ev$；在$\ker e$上它是$0$。先取由$r$个向量组成的$ek^n$的基，再接着取$\ker e$的基。在这个基下，$e$的矩阵是$\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$。迹在共轭下不变，故$\operatorname{tr} e = r \cdot 1$。秩为$r$的两个幂等元都共轭于同一个对角矩阵，因此它们彼此共轭。共轭矩阵的秩相同。
:::

::: lean prop:proj-trace-rank
:::

@fig:proj-idempotent展示了$e = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$证明中的分解。在基$(1, 0)$、$(1, -1)$下，它的矩阵是$\operatorname{diag}(1, 0)$，迹为$1$，秩为$1$。在特征$p$下，迹只能模$p$确定秩：在$\mathbb{F}_2$上，$M_2(\mathbb{F}_2)$的单位矩阵迹为$0$，秩为$2$。

::: figure fig:proj-idempotent {fig=a6-proj-idempotent width=0.85}
幂等元$e = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$把$k^2$投影到它的像，即$(1, 0)$所在的直线，并沿它的核，即$(1, -1)$所在的直线投影。每个$v$都能分解为$v = ev + (v - ev)$，所以$k^2 = \operatorname{im} e \oplus \ker e$。
:::

设$R$是整环，分式域为$K$$e \in M_n(R)$也是$M_n(K)$中的幂等元，它在该处的秩是一个可以计算的数。对于$R = \mathbb{Z}[\sqrt{-5}]$上的矩阵@eq:proj-ideal-idempotent，当$K = \mathbb{Q}(\sqrt{-5})$时，迹为$1$，所以在$K$上的秩为$1$：理想$I$的秩为$1$，这正是理想应有的秩。

## 用机器测试幂等性

::: algorithm alg:proj-idempotent (检验一个幂等矩阵)
输入：一个方阵$e$，元素在$\mathbb{Z}$、$\mathbb{Q}$或$\mathbb{Z}[\sqrt{-5}]$中。输出：是否满足$e^2 = e$；若满足，则输出$e$的迹及它在分式域上的秩。

1. 计算$e^2$，并与$e$逐项比较。若二者不同，则停止。
2. 将对角线元素的和作为迹。
3. 在$\mathbb{Z}$或$\mathbb{Q}$上，通过高斯消元法计算其在$\mathbb{Q}$上的秩。在$\mathbb{Z}[\sqrt{-5}]$上，将每个元素$a + b\sqrt{-5}$替换为$2 \times 2$块$\begin{pmatrix} a & -5b \\ b & a \end{pmatrix}$，计算所得矩阵在$\mathbb{Q}$上的秩，并除以$2$。
:::

::: lean alg:proj-idempotent
:::

第 3 步中的块是乘以$a + b\sqrt{-5}$的映射在$K = \mathbb{Q}(\sqrt{-5})$上关于基$1$、$\sqrt{-5}$的矩阵。所以这个块矩阵就是$e$作为$K^n$的$\mathbb{Q}$-线性映射的矩阵。由于$K$在$\mathbb{Q}$上的维数是$2$，它在$\mathbb{Q}$上的秩是$e$在$K$上秩的两倍。情形$\mathbb{Z}[\sqrt{-5}]$在`examples/A6/projective`中：

```go file=examples/A6/projective/projective.go region=idempotent
if !IsIdempotent[Z5](Sqrt5{}, e) {
    return Idempotent[Z5]{}, ErrNotIdempotent
}
tr := Trace[Z5](Sqrt5{}, e)
rank := RankQ(RealForm(e)) / 2
```

这些测试检查$\mathbb{Q}$上的四个幂等元，其中包括$\begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$以及$M_3(\mathbb{Q})$中一个秩为$2$的幂等元，并拒绝全 1 矩阵。在$\mathbb{Z}[\sqrt{-5}]$上，它们检查@eq:proj-ideal-idempotent的矩阵$e$是幂等的，迹为$1$，秩为$1$，并且$1 - e$是秩为$1$的幂等元。它们还检查$e$的第一行是$-(2, 1 + \sqrt{-5})$，且没有范数为$2$的小元素。

::: check chk:proj-idempotents
1. 证明 $e = \begin{pmatrix} 2 & -2 \\ 1 & -1 \end{pmatrix}$在 $\mathbb{Q}$上是幂等的，并求其迹、像与核。
2. $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$在$M_2(\mathbb{Q})$中是否共轭于一个迹为$1$的幂等元？
3. 在 $\mathbb{Z}/6$ 上，$u \mapsto ue$ 对 $e = \operatorname{diag}(3, 1)$ 的像是什么？它是否是自由的？
:::
