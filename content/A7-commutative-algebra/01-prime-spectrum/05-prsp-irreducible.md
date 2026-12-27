---
title: 不可约集与一般点
---

设$A = k[x, y]/(xy)$，即两条坐标轴的环。它的谱是两个闭集$V(\bar{x})$和$V(\bar{y})$的并，即$y$轴和$x$轴。直线不会这样分成两块，本节将在素理想中找到二者的区别。

::: definition def:prsp-irreducible (不可约空间与不可约分支)
一个拓扑空间$X$称为**不可约拓扑空间**，如果$X$非空，并且$X$不能写成两个都不等于$X$的闭集的并。$X$的子集配上子空间拓扑后若不可约，就称它为不可约集。$X$的**不可约分支**是不可约集，且不包含于任何更大的不可约集中。
:::

::: lean def:prsp-irreducible
:::

取补集，$X$不可约当且仅当$X \ne \emptyset$，且$X$中任意两个非空开集都相交。于是每个非空开集都稠密。单点集是不可约的。带通常拓扑的平面$\mathbb{R}^2$不可约，因为两个小圆盘可以不相交。

两个事实贯穿整个章节。

1. 若$Y$不可约，则其闭包$\overline{Y}$也不可约。事实上，设$\overline{Y} = F_1 \cup F_2$，其中$F_1$和$F_2$是闭集。则$Y = (Y \cap F_1) \cup (Y \cap F_2)$，所以$Y$落在$F_1$中，不妨设如此，于是$\overline{Y} \subseteq F_1$。
2. 非空链$(Y_j)$中不可约子集的并是不可约的。设$\bigcup_j Y_j \subseteq F_1 \cup F_2$与$F_1$、$F_2$为闭集。每个$Y_j$位于$F_1$或$F_2$中。若某些$Y_k \not\subseteq F_1$，则每个$Y_j \supseteq Y_k$位于$F_2$中，每个$Y_j \subseteq Y_k$也位于其中。因此该并集位于$F_1$或$F_2$中。

由事实2和Zorn引理，每个不可约集都包含于某个不可约分支中，所以$X$是其所有分支的并。由事实1，每个分支都是闭集。

::: definition def:prsp-generic-point (一般点)
设$Z$是拓扑空间中的闭集。点$z \in Z$是$Z$的**一般点**，如果$\{z\}$的闭包是$Z$。
:::

::: lean def:prsp-generic-point
:::

由事实1，有一般点的集合是不可约的。在$\mathbb{R}^2$中，只有单点集有一般点。在谱中，每个不可约闭集都有且只有一个一般点。

::: theorem thm:prsp-irreducible (素理想与不可约闭集)
设$A$是环。$\operatorname{Spec} A$的闭子集$Z$不可约，当且仅当$Z = V(\mathfrak{p})$对某个素理想$\mathfrak{p}$成立。此时$\mathfrak{p} = I(Z)$，且$\mathfrak{p}$是$Z$的唯一一般点。因此$\mathfrak{p} \mapsto V(\mathfrak{p})$是$\operatorname{Spec} A$到$\operatorname{Spec} A$的不可约闭集全体的一一对应。
:::

::: proof
由@eq:prsp-closure-point可知，$V(\mathfrak{p})$是点$\mathfrak{p}$的闭包，所以由事实1它不可约，并且$\mathfrak{p}$是它的一般点。

反过来，设$Z$是不可约闭集，并令$P = I(Z)$。则$P \neq A$，因为$Z \neq \emptyset$。设$fg \in P$。$Z$的每个点都包含$fg$，所以由@prop:prsp-closed-sets得$Z \subseteq V(fg) = V(f) \cup V(g)$。于是$Z$是闭集$Z \cap V(f)$和$Z \cap V(g)$的并。由于$Z$不可约，其中一个是$Z$，不妨设为$Z \subseteq V(f)$。则$f$在$Z$上为零，所以$f \in P$。因此$P$是素理想。由于$Z$是闭集，由@thm:prsp-correspondence得$Z = V(I(Z)) = V(P)$。

若$\mathfrak{q}$是$Z = V(\mathfrak{p})$的一般点，则$V(\mathfrak{q}) = V(\mathfrak{p})$。两者都是根理想，所以由@thm:prsp-correspondence得$\mathfrak{q} = \mathfrak{p}$。这证明了唯一性和$\mathfrak{p} = I(Z)$，双射也随之得到。
:::

::: lean thm:prsp-irreducible
:::

因此，$\operatorname{Spec} A$的点就等同于不可约闭集。$\operatorname{Spec}\mathbb{Z}[x]$中的点$(p)$代表$p$上的纤维，点$(x^2 + 1)$代表曲线，$(0)$代表整个曲面。

## 极小素理想

素理想$\mathfrak{p}$称为$A$的**极小素理想**，如果$A$中没有素理想严格包含于$\mathfrak{p}$。更一般地，若一个素理想包含$I$，且没有更小的素理想包含$I$，则称它为在$I$上极小的素理想。在$I$上极小的素理想，就是$A/I$的极小素理想在$A$中的原像。

::: proposition prop:prsp-minimal-exist (每个素理想都包含一个极小素理想)
设$I$是$A$的理想，$\mathfrak{p}$是包含$I$的素理想。则$\mathfrak{p}$包含一个在$I$上极小的素理想。特别地，$A$的每个素理想都包含$A$的一个极小素理想。
:::

::: proof
设$\Sigma$为满足$I \subseteq \mathfrak{q} \subseteq \mathfrak{p}$的素理想$\mathfrak{q}$的集合，按反包含排序。它包含$\mathfrak{p}$。设$(\mathfrak{q}_j)$是$\Sigma$中的非空链，并令$\mathfrak{q} = \bigcap_j \mathfrak{q}_j$。它包含$I$，不包含$1$。设$ab \in \mathfrak{q}$满足$a \notin \mathfrak{q}$，不妨设$a \notin \mathfrak{q}_k$。则$b \in \mathfrak{q}_k$，所以$b$属于每个$\mathfrak{q}_j \supseteq \mathfrak{q}_k$。每个$\mathfrak{q}_j \subseteq \mathfrak{q}_k$都不包含$a$，因此包含$b$。于是$b \in \mathfrak{q}$，且$\mathfrak{q}$是素理想。它是该链在$\Sigma$中的一个界。由Zorn引理，$\Sigma$在反序下有极大元，即在$\mathfrak{p}$内关于$I$极小的素理想。
:::

::: lean prop:prsp-minimal-exist
:::

::: corollary cor:prsp-minimal-components (极小素理想与不可约分量)
$\operatorname{Spec} A$的不可约分支是对应于$A$的极小素理想$\mathfrak{p}$的集合$V(\mathfrak{p})$，它们的一般点就是这些极小素理想。同样地，$V(I)$的不可约分支是对应于在$I$上极小的素理想$\mathfrak{p}$的集合$V(\mathfrak{p})$。
:::

::: proof
这些分支是闭的且不可约，所以由@thm:prsp-irreducible，每个都具有$V(\mathfrak{p})$的形式，其中$\mathfrak{p}$是素理想。因为$V(\mathfrak{p}) \subseteq V(\mathfrak{q})$当且仅当$\mathfrak{q} \subseteq \mathfrak{p}$，所以集合$V(\mathfrak{p})$是极大的不可约闭集，当且仅当$\mathfrak{p}$是极小的。每个不可约集都包含于其闭包中，而闭包是不可约的。因此，极大的不可约集就是极大的不可约闭集。对于$V(I)$，把这一结论应用于$A/I$和@prop:prsp-functorial。
:::

::: lean cor:prsp-minimal-components
:::

因为每个素理想都包含一个极小的，由@cor:prsp-radical-primes得$\operatorname{nil}(A) = \bigcap \mathfrak{p}$，其中$\mathfrak{p}$取遍极小素理想。

::: example ex:prsp-axes (两条坐标轴)
设$A = k[x, y]/(xy)$。它的素理想是$k[x, y]$中包含$xy$的素理想的像，即包含$x$或$y$的素理想。每个这样的素理想都包含$(x)$或$(y)$，而这两者都是素理想。所以$A$的极小素理想是$(\bar{x})$和$(\bar{y})$。$\operatorname{Spec} A$的分支是$V(\bar{x})$（$y$轴）和$V(\bar{y})$（$x$轴），其一般点是$(\bar{x})$和$(\bar{y})$（@fig:prsp-axes）。根零理想是$(x) \cap (y) = (xy)$模$(xy)$，即$0$，所以$A$是约化的。
:::

::: figure fig:prsp-axes {fig=a7-prsp-axes width=0.85}
$\operatorname{Spec} k[x, y]/(xy)$，由其实点绘制。它有两个不可约分支：坐标轴$y$，即$V(\bar{x})$；坐标轴$x$，即$V(\bar{y})$。它们的一般点$(\bar{x})$和$(\bar{y})$分别位于这两条线上，画成覆盖在直线上的云团。它们在闭点$(\bar{x}, \bar{y})$处相交。
:::

同样的方法适用于由单项式生成的每一个理想。设$I = (xy, xz)$是$k[x, y, z]$中的理想。素理想包含$xy$和$xz$，当且仅当它包含$x$，或者同时包含$y$和$z$。因此，覆盖$I$的极小素理想是$(x)$和$(y, z)$，即一个平面和一条直线，以及$\operatorname{rad}(I) = (x) \cap (y, z) = (xy, xz)$。

## 单项式理想的极小素理想

设$I$是$k[x_1, \dots, x_n]$中由单项式$m_1, \dots, m_r$生成的理想，且这些单项式中没有一个是$1$。单项式$m_j$的支撑集是它所含变量的集合。对于一组变量构成的集合$T$，理想$(x_i : i \in T)$是素理想，因为对它取商，得到其余变量上的多项式环；而多项式环是整环。

素理想$\mathfrak{p}$包含$m_j$，当且仅当它包含支撑集$m_j$中的某个变量。因此，如果$\mathfrak{p} \supseteq I$，那么$\mathfrak{p}$中变量构成的集合$T$与每个支撑集都相交，且$(x_i : i \in T) \subseteq \mathfrak{p}$。所以，覆盖$I$的极小素理想是形如$(x_i : i \in T)$的理想，其中集合$T$与每个支撑集都相交，且具有这一性质的集合中，它本身极小。这些集合就是超图的极小顶点覆盖；在这个超图中，每条边都是一个支撑集。

::: algorithm alg:prsp-components (单项式理想的极小素理想)
输入：单项式$m_1, \dots, m_r$在$n$个变量中的指数向量。输出：覆盖$I = (m_1, \dots, m_r)$的极小素理想，写成变量集合$T$的形式。

1. 如果某个$m_j$是$1$，那么返回空集，即没有任何素理想，因为$I = (1)$。
2. 计算每个$m_j$的支撑集。
3. 按集合大小从小到大的顺序，遍历$\{1, \dots, n\}$的所有子集$T$。若某集合$T$与每个支撑集都相交，并且不包含此前已保留下来的任何集合，就保留它。
4. 返回保留的集合。
:::

若有更小的覆盖包含在$T$内，它会先出现，因此被保留的集合正是极小覆盖。程序要测试$2^n$个子集，适合$n$较小的情况。该程序将变量集合存储为位掩码。

```go file=examples/A7/spec/spec.go region=components
var supports []uint
for _, m := range gens {
    var s uint // the variables that occur in the generator m
    for i, e := range m {
        if e > 0 {
            s |= 1 << i
        }
    }
    if s == 0 {
        return nil // a generator 1: the ideal is the whole ring
    }
    supports = append(supports, s)
}
var kept []uint
for size := 0; size <= n; size++ {
    for S := uint(0); S < 1<<n; S++ {
        if bits.OnesCount(S) != size {
            continue
        }
        covers := true // (x_i : i in S) contains every generator
        for _, s := range supports {
            if s&S == 0 {
                covers = false
                break
            }
        }
        smaller := false // S contains a cover found before, so its prime is not minimal
        for _, T := range kept {
            if T&S == T {
                smaller = true
                break
            }
        }
        if covers && !smaller {
            kept = append(kept, S)
        }
    }
}
```

这些检验分别验证$(xy, xz)$、$(xy)$、$(x^2, xy)$和$(xy, yz, xz)$。最后一个是三个极小素理想$(x, y)$、$(x, z)$和$(y, z)$，即空间的三条坐标轴。

@fig:prsp-spec-plane收集了代数闭域$k$上$\operatorname{Spec} k[x, y]$的所有点：闭点、不可约曲线的通用点，以及平面的一般点$(0)$。第六章证明没有其他点。

::: figure fig:prsp-spec-plane {fig=a7-prsp-spec-plane width=0.85}
代数闭域$k$上的$\operatorname{Spec} k[x, y]$。闭点$(x - a, y - b)$是平面上的点。每条不可约曲线$f = 0$都有一个一般点$(f)$，画成沿曲线的云团。整个平面的一般点$(0)$不属于任何真闭子集。
:::

::: pitfall
实点集可能误导。在$\mathbb{R}[x, y]$中，集合$V(x^2 + y^2)$不可约，一般点为$(x^2 + y^2)$，但它唯一的实点是原点。它还包含闭点，例如$(x - 1, y^2 + 1)$。而$V(x^2 + y^2 + 1)$没有实点，却不是空集。
:::

::: check chk:prsp-irreducible
1. $\operatorname{Spec}\mathbb{Z}/12$是否不可约？求出它的不可约分支。
2. 求$(x^2 y, x y^3)$在$k[x, y]$中的极小素理想。
3. 求$V(y - x^2)$在$\operatorname{Spec}\mathbb{C}[x, y]$中的通用点，以及它的一个闭点。
:::
