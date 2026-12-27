---
title: 复形与同调
---

## 链复形

在精确序列中，每个映射的像等于下一个映射的核。通常我们只知道像包含于核中，两者之间的差距携带了信息。

::: definition def:exsq-chain-complex (链复形与同调)
左$R$-模上的一个**链复形**$C$，是一列模和同态
$$ \cdots \to C_{k+1} \xrightarrow{d_{k+1}} C_k \xrightarrow{d_k} C_{k-1} \to \cdots $$
对每个$k$，都有$d_k d_{k+1} = 0$。映射$d_k$称为*边界映射*。由于$\operatorname{im} d_{k+1} \subseteq \ker d_k$，可以取商
$$ H_k(C) = \ker d_k / \operatorname{im} d_{k+1}, $$ {#eq:exsq-homology}
称为复形$C$在$k$次的**同调**。复形之间的*链映射*$f: A \to B$是一族同态$f_k: A_k \to B_k$，使得对每个$k$都有$d_k f_k = f_{k-1} d_k$。
:::

::: lean def:exsq-chain-complex
:::

一个复形在$C_k$处精确当且仅当$H_k(C) = 0$。一个链映射将$\ker d_k$映射到$\ker d_k$，并将$\operatorname{im} d_{k+1}$映射到$\operatorname{im} d_{k+1}$，因此它诱导出一个同态$H_k(f): H_k(A) \to H_k(B)$，具有$H_k(f)[x] = [f_k(x)]$。在下面大多数复形中，$C_k = 0$对$k < 0$成立，且对大的$k$成立。

## 圆与三角形

最初的复形来自几何图形。取一个三角形，顶点为$v_0, v_1, v_2$，边为$e_{01}, e_{02}, e_{12}$，其中$e_{ij}$从$v_i$指向$v_j$，还有一个面$f$。令$C_0 = \mathbb{Z}^3$以顶点为基，$C_1 = \mathbb{Z}^3$以边为基，$C_2 = \mathbb{Z}$以$f$为基。一条边的边界是终点减起点；面的边界是它各条边的和，每条边的符号由它绕面的方向决定：
$$ d_1(e_{ij}) = v_j - v_i, \qquad d_2(f) = e_{12} - e_{02} + e_{01}. $$ {#eq:exsq-triangle}
于是$d_1 d_2(f) = (v_2 - v_1) - (v_2 - v_0) + (v_1 - v_0) = 0$，因此这是一个复形。@fig:exsq-triangle展示了这个三角形及其矩阵。若没有面，则$C_2 = 0$，这个复形就是*圆*：三角形的三条边和三个顶点构成一个闭合回路。

::: figure fig:exsq-triangle {fig=a6-exsq-triangle width=0.9}
顶点为$v_0, v_1, v_2$、边为$e_{ij}$（从$v_i$到$v_j$，其中$i < j$）、面为$f$的三角形。它的边界矩阵为$d_1(e_{ij}) = v_j - v_i$和$d_2(f) = e_{12} - e_{02} + e_{01}$。
:::

::: proposition prop:exsq-circle-homology (圆与三角形) {lean="none: the homology needs the cellular chain complex of the circle and its maps, which are not in Lean yet"}
圆有$H_0 \cong \mathbb{Z}$和$H_1 \cong \mathbb{Z}$，其中$H_1$由循环$z = e_{01} + e_{12} - e_{02}$的类生成。填充后的三角形有$H_0 \cong \mathbb{Z}$、$H_1 = 0$和$H_2 = 0$。
:::

::: proof
*0 次。* 映射$d_1$的像由$v_1 - v_0$和$v_2 - v_0$生成，因为$v_2 - v_1$是它们的差。映射$\varepsilon: \mathbb{Z}^3 \to \mathbb{Z}$（$\varepsilon(a v_0 + b v_1 + c v_2) = a + b + c$）是满射，并且把这两个元素都映为零。它的核是$\operatorname{im} d_1$：若$a + b + c = 0$，则$a v_0 + b v_1 + c v_2 = b(v_1 - v_0) + c(v_2 - v_0)$。因此两个复形中都有$H_0 = \mathbb{Z}^3 / \operatorname{im} d_1 \cong \mathbb{Z}$。

*1 次。* 设$x = a e_{01} + b e_{02} + c e_{12}$。则$d_1(x) = -(a + b) v_0 + (a - c) v_1 + (b + c) v_2$，它等于$0$当且仅当$c = a$且$b = -a$。因此$\ker d_1 = \mathbb{Z} z$。对圆，$\operatorname{im} d_2 = 0$且$H_1 = \mathbb{Z} z \cong \mathbb{Z}$。对三角形，$d_2(f) = z$，因此$H_1 = 0$。

*2 次。* 对三角形，$d_2$是单射，因此$H_2 = \ker d_2 = 0$。
:::

圆的$H_1$的生成元是绕圆一周的闭路。填上三角形后，这个闭路成了边界，相应的类就消失了。同调就是这样数洞的；G5 代数拓扑在此基础上展开。

## 由 Smith 标准形求同调

在$\mathbb{Z}$上，有限自由模复形的同调可以由其矩阵的 Smith 标准形读出（A4，@thm:snf-smith）。

::: proposition prop:exsq-homology-smith (从史密斯形式出发的同调) {lean="none: the proof needs the Smith form of a matrix as a product with invertible matrices, which Mathlib does not have"}
设$C$是复形，满足$C_k = \mathbb{Z}^{n_k}$，并设$r_k$是$d_k$的秩。设$s_1, \dots, s_{r_{k+1}}$是$d_{k+1}$的 Smith 标准形中非零的对角元。则
$$ H_k(C) \cong \mathbb{Z}^{\,n_k - r_k - r_{k+1}} \oplus \mathbb{Z}/s_1 \oplus \cdots \oplus \mathbb{Z}/s_{r_{k+1}}. $$ {#eq:exsq-homology-smith}
:::

::: proof
$d_k$的像是一个$\mathbb{Z}^{n_{k-1}}$的子模，因此是自由模（@thm:snf-submodule-free），秩为$r_k$。序列$0 \to \ker d_k \to C_k \to \operatorname{im} d_k \to 0$以自由模结束，所以它分裂（@prop:modh-free-splits）：$C_k = \ker d_k \oplus W$与$W \cong \mathbb{Z}^{r_k}$。由于$\operatorname{im} d_{k+1} \subseteq \ker d_k$，
$$ C_k / \operatorname{im} d_{k+1} \cong H_k(C) \oplus \mathbb{Z}^{r_k}. $$
Smith 标准形给出$C_k$的一组基$e_1, \dots, e_{n_k}$，使得$s_1 e_1, \dots, s_{r_{k+1}} e_{r_{k+1}}$是$\operatorname{im} d_{k+1}$的一组基。由@cor:snf-quotient-of-stacked，左边等于$\mathbb{Z}/s_1 \oplus \cdots \oplus \mathbb{Z}/s_{r_{k+1}} \oplus \mathbb{Z}^{n_k - r_{k+1}}$。用@thm:snf-uniqueness比较两边。$H_k(C)$的挠部分是$\mathbb{Z}/s_i$的和，秩为$n_k - r_{k+1} - r_k$。
:::

若$s_i = 1$，则相应的项为零。数$n_k - r_k - r_{k+1}$是$C$的$k$次*贝蒂数*。

::: algorithm alg:exsq-homology (有限生成自由 ℤ-模上复形的同调) {lean="none: the proof that the method is correct rests on homology from the Smith form, which is not in Lean yet"}
输入：秩$n_0, \dots, n_t$和$d_1, \dots, d_t$的整数矩阵，其中$d_k$有$n_{k-1}$行、$n_k$列。输出：每个$H_k$的贝蒂数和挠部分。

1. 检查矩阵的大小，并对每个$k$检查$d_{k-1} d_k = 0$。
2. 对每个$k$，计算$d_k$的 Smith 标准形。记录它的秩$r_k$和大于$1$的对角元。
3. 对每个$k$，返回贝蒂数$n_k - r_k - r_{k+1}$（其中$r_0 = r_{t+1} = 0$），并把第 2 步中$d_{k+1}$的非零对角元作为$H_k$的挠部分。
:::

`examples/A6/exact`中的第 2、3 步会调用`examples/A4/smith`的 Smith 标准形函数：

```go file=examples/A6/exact/exact.go region=homology
rank := make([]int, top+2) // rank[k] is the rank of d_k
torsion := make([][]int64, top+2)
for k := 1; k <= top; k++ {
    if dims[k] == 0 || dims[k-1] == 0 {
        continue // the zero map has rank 0
    }
    s := smith.Smith(smith.Int{}, smith.Ints(d[k-1]))
    rank[k] = s.Rank
    for _, t := range s.Diagonal() {
        if t.Cmp(big.NewInt(1)) > 0 {
            torsion[k] = append(torsion[k], t.Int64())
        }
    }
}
h := make([]Homology, top+1)
for k := 0; k <= top; k++ {
    h[k] = Homology{Betti: dims[k] - rank[k] - rank[k+1], Torsion: torsion[k+1]}
}
```

测试程序会运行圆、三角形，以及一个各由一个顶点和两个顶点构成的复形：环面，其同调为$H_0 = \mathbb{Z}$、$H_1 = \mathbb{Z}^2$、$H_2 = \mathbb{Z}$；射影平面，其同调为$H_0 = \mathbb{Z}$、$H_1 = \mathbb{Z}/2$、$H_2 = 0$。@exr:exsq-compute-homology要求用笔算出同样的数。若一对矩阵满足$d_1 d_2 \neq 0$，测试会拒绝它们。

## 长正合序列

复形的短正合序列是一对链映射$0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$，使得对每个$k$，$0 \to A_k \to B_k \to C_k \to 0$都是正合的。

::: theorem thm:exsq-long-exact (同调的长正合序列)
复形的短正合序列$0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$给出正合序列
$$ \cdots \to H_k(A) \to H_k(B) \to H_k(C) \xrightarrow{\ \delta\ } H_{k-1}(A) \to H_{k-1}(B) \to H_{k-1}(C) \to \cdots $$ {#eq:exsq-long-exact}
其中未命名的映射是$H(f)$和$H(g)$。
:::

::: proof
对复形$X$，记$\bar X_k = X_k / \operatorname{im} d_{k+1}$，并记$Z_{k-1} X = \ker d_{k-1}$。映射$d_k$把$\operatorname{im} d_{k+1}$映为零，且取值在$\ker d_{k-1}$中，因此诱导出$\bar d_k: \bar X_k \to Z_{k-1} X$。它的核是$\ker d_k / \operatorname{im} d_{k+1} = H_k(X)$，上核是$\ker d_{k-1} / \operatorname{im} d_k = H_{k-1}(X)$。

现在把蛇引理用于各行如下的交换图
$$ \bar A_k \to \bar B_k \to \bar C_k \to 0 \quad \text{and} \quad 0 \to Z_{k-1} A \to Z_{k-1} B \to Z_{k-1} C $$
其中竖直映射为$\bar d_k$。各方块可交换，因为$f$和$g$是链映射。上行是正合的。到$\bar C_k$的映射是满射，因为$g_k$是满射。若$g(b) \in \operatorname{im} d_{k+1}$，设$g(b) = d(g(b'))$，则$g(b - d b') = 0$，所以$b - d b' = f(a)$，且$b$的类是$a$的类的像。下行是正合的。映射$f$是单射；若$b \in Z_{k-1} B$满足$g(b) = 0$，则$b = f(a)$，其中$f(da) = d f(a) = 0$，所以$da = 0$且$a \in Z_{k-1} A$。

由@thm:exsq-snake，序列
$$ H_k(A) \to H_k(B) \to H_k(C) \xrightarrow{\delta} H_{k-1}(A) \to H_{k-1}(B) \to H_{k-1}(C) $$
是精确的。核之间的映射以及余核之间的映射是由$f$和$g$诱导的。$k$和$k + 1$的序列在三个项上重叠，它们共同保证了@eq:exsq-long-exact中每一处的精确性。
:::

::: lean thm:exsq-long-exact
:::

@sec:exsq-snake的四个步骤直接得到$\delta$。对于一个类$[z] \in H_k(C)$，将$z$提升到$y \in B_k$，应用$d$，并用$f(x) = d y$找出$x \in A_{k-1}$；然后$\delta[z] = [x]$。长正合列是同调的主要工具。@exr:exsq-mod-two用它来计算模$2$的同调，A10证明了其在Ext和Tor上的版本。

::: check chk:exsq-homology
1. 计算复形$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$在$C_1 = C_0 = \mathbb{Z}$下的同调。
2. 一个复形有$n_0 = n_1 = n_2 = 2$、$d_1 = 0$和$d_2 = \operatorname{diag}(2, 0)$。求$H_0$、$H_1$和$H_2$。
3. 为什么短正合序列$0 \to A \to B \to C \to 0$作为一个复形，是同调为零的复形？
:::
