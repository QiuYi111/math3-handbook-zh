---
title: 闭集、闭包与内点
---

本节中$X$是一个拓扑空间。

::: definition def:tsp-closed (闭集)
若$X \setminus F$是开集，则称$F \subseteq X$是$X$的**闭集**。此时也称$F$是**闭集**。
:::

::: lean def:tsp-closed
:::

由德摩根定律，空集与$X$都是闭集，任意多个闭集的交集是闭集，有限多个闭集的并是闭集。一个集合可以既是开集又是闭集，如离散空间中的每个集合；也可以两者都不是，如$[0, 1)$在$\mathbb{R}$中。在余有限拓扑中，闭集是$X$和有限集。

::: definition def:tsp-closure (闭性)
集合$A \subseteq X$的**闭包**$\overline{A}$是所有包含$A$的闭集的交集。
:::

::: lean def:tsp-closure
:::

::: definition def:tsp-interior (内部)
$A$的**内部**$\operatorname{int} A$是所有包含在$A$中的开集的并。
:::

::: lean def:tsp-interior
:::

::: definition def:tsp-boundary (边界)
$A$的**边界**是$\partial A = \overline{A} \setminus \operatorname{int} A$。
:::

::: lean def:tsp-boundary
:::

所以$\overline{A}$是包含$A$的最小闭集，$\operatorname{int} A$是包含在$A$中的最大开集。集合$F$是闭集当且仅当$\overline{F} = F$；$U$是开集当且仅当$\operatorname{int} U = U$。取补集可以把两者互相转化：$X \setminus \overline{A} = \operatorname{int}(X \setminus A)$，因为闭集$F \supseteq A$的补集是包含在$X \setminus A$中的开集。@fig:tsp-closure-interior展示了平面上一个集合的这三种集合。

::: figure fig:tsp-closure-interior {fig=g1-tsp-closure-interior width=1.0}
集合$A$是一个开圆盘，从圆心到圆周去掉了一道切口，上方有一根细须，另有一个点$q$。它的内部是去掉切口的圆盘。它的闭包补上了切口和圆周。它的边界是圆周、切口、细须以及$q$。
:::

::: definition def:tsp-limit-point (聚点)
若每个包含$x$的开集都含有$A$中异于$x$的点，则称点$x \in X$是$A$的**极限点**。
:::

::: lean def:tsp-limit-point
:::

::: proposition prop:tsp-closure-limit-points (闭包与极限点)
点$x$属于$\overline{A}$，当且仅当每个包含$x$的开集都与$A$相交。因此，$\overline{A}$是$A$与其极限点集的并集。
:::

::: proof
点$x$不在$\overline{A}$中，当且仅当某个闭集$F \supseteq A$避开$x$，即当开集$U = X \setminus F$包含$x$却避开$A$。这证明了第一个结论。如果$x \in A$或$x$是聚点，则每个关于$x$的开集都与$A$相交。反之，如果$x \in \overline{A}$和$x \notin A$，则每个关于$x$的开集都在$A$中与$x$以外的点相交。
:::

::: lean prop:tsp-closure-limit-points
:::

在度量空间中，这是@thm:mtop-closure-limits。在不离散拓扑中，每个非空集合的闭包是$X$。在西尔皮尼克空间$\overline{\{1\}} = \{0, 1\}$中，因为包含$0$的唯一开集是整个空间，所以$\overline{\{0\}} = \{0\}$。

## 闭包算子

::: definition def:tsp-kuratowski (库拉托夫斯基闭包算子)
集合$X$上的**库拉托夫斯基闭包算子**是映射$c$，它把每个集合$A \subseteq X$映成集合$c(A) \subseteq X$，并对所有$A, B \subseteq X$满足四个性质。

1. $c(\varnothing) = \varnothing$.
2. $A \subseteq c(A)$.
3. $c(c(A)) = c(A)$.
4. $c(A \cup B) = c(A) \cup c(B)$.
:::

::: lean def:tsp-kuratowski
:::

::: theorem thm:tsp-closure-axioms (闭包算子与拓扑) {lean="none: this library has only that the closure is a Kuratowski operator, not that such an operator gives a topology"}
1. 在每一个拓扑空间中，映射$A \mapsto \overline{A}$是一个库拉托夫斯基闭包算子。
2. 设$c$是定义在$X$上的库拉托夫斯基闭包算子。则满足$c(F) = F$的集合$F$恰好构成在$X$上唯一一个拓扑中的闭集，该拓扑中的闭包运算为$c$。
:::

::: proof
第一部分中，空集是闭集，因此它的闭包就是它本身。性质2由定义成立，性质3成立是因为$\overline{A}$是闭集。若$A \subseteq B$，则每个包含$B$的闭集也包含$A$，所以$\overline{A} \subseteq \overline{B}$。由此得到$\overline{A} \cup \overline{B} \subseteq \overline{A \cup B}$。集合$\overline{A} \cup \overline{B}$是闭集且包含$A \cup B$，从而得到另一部分包含关系。

第二部分，首先$c$保持包含关系：如果$A \subseteq B$，则$c(B) = c(A \cup B) = c(A) \cup c(B) \supseteq c(A)$。设$\mathcal{F}$为所有满足$c(F) = F$的集合$F$的家族。它包含$\varnothing$，由性质1可知，且包含$X$，因为$X \subseteq c(X) \subseteq X$。它在有限并集下封闭，由性质4可知。设$F$为$\mathcal{F}$中一个成员家族$F_i$的交集。对每个$i$，都有$c(F) \subseteq c(F_i) = F_i$，所以$c(F) \subseteq F$，且由性质2得$F \subseteq c(F)$。由德摩根定律，$\mathcal{F}$中各成员的补集构成一个拓扑，而$\mathcal{F}$是它的闭集家族。

在这个拓扑中，$c(A)$由性质3封闭且包含$A$，所以$\overline{A} \subseteq c(A)$。每一个闭的$F \supseteq A$都有$c(A) \subseteq c(F) = F$，所以$c(A) \subseteq \overline{A}$。一个闭包为$c$的拓扑，其闭集是具有$c(F) = F$的集合，因此就是这个拓扑。
:::

一个拓扑可以通过其开集、闭集或闭包算子来定义。

## 十四集合

写出$c(A) = \overline{A}$和$k(A) = X \setminus A$，并以词语形式写出这些映射，使得$ck A = \overline{X \setminus A}$成立。然后$\operatorname{int} A = kck A$，因为$X \setminus \overline{X \setminus A} = \operatorname{int} A$。

::: theorem thm:tsp-fourteen (库拉托夫斯基十四集定理)
闭包与补集，对拓扑空间中的一个集合$A$，无论按何种顺序、重复多少次操作，最多能得到14个不同的集合。在$\mathbb{R}$中，集合$A = (0, 1) \cup (1, 2) \cup \{3\} \cup ([4, 5] \cap \mathbb{Q})$恰好产生14个不同的集合。
:::

::: proof
记$i = kck$为内部。首先，对每个开集$U$有$cicU = cU$。确实，$icU \subseteq cU$给出$cicU \subseteq ccU = cU$。又因为$U = iU \subseteq icU$，$U \subseteq cU$和$i$保持包含关系，所以$cU \subseteq cicU$。任取$B$，集合$iB$是开集，所以$ciciB = ciB$。用$c$和$k$表示，这就是$ckckckck = ckck$。将此式两边作用于$kB$，并用$kk B = B$，就得到$ckckckc = ckc$。

每个出现的集合都可写成$wA$，其中词$w$由$c$和$k$组成。由于$kk$是恒等变换，且$cc = c$，我们可以把$w$缩短，直到其中的字母交替出现。八个或更多字母的交替词都含有七个连续字母$ckckckc$，我们把这七个字母替换为$ckc$。剩下的有：空词、长度从1到6的每种长度各两个交替词，以及$kckckck$。这样共有14个词。
:::

@fig:tsp-fourteen展示了定理中集合$A$的14个集合，@exr:tsp-fourteen-distinct证明它们互不相同。

::: figure fig:tsp-fourteen {fig=g1-tsp-fourteen width=1.0}
由库拉托夫斯基的集合$A$经闭包$c$与补集$k$运算生成的十四个集合。左列从$A$出发，右列从$kA$出发。点线表示$(4, 5)$中的有理点，虚线表示其中的无理点，空心圆点表示缺失的点。
:::

## 有限空间中的轨道

在有限空间中，每个点$x$都有一个最小开集$U_x$，它是包含$x$的有限多个开集的交集。由@prop:tsp-closure-limit-points可知，$x \in \overline{A}$当且仅当$U_x$与$A$相交。因此，闭包容易计算，集合的轨道也同样容易计算：它是通过闭包和补集操作从该集合出发所得到的所有集合的家族。

::: algorithm alg:tsp-orbit (一个集合在闭包和补集作用下的轨道)
1. 给定一个有限空间，由其集合$U_x$给出，并给定集合$A$
2. 把$A$放进列表$L$
3. 对于每组集合$B$中的$L$，按顺序
4. | 计算$\overline{B} = \{ x : U_x \cap B \ne \varnothing \}$和$X \setminus B$；若它们不在$L$中，就把它们分别加到$L$的末尾
5. 返回 $L$
:::

由@thm:tsp-fourteen可知，该列表最多有14个成员。Go程序包将点集$0, \dots, n - 1$存储为数字的二进制位，因此并集是按位或运算。循环为：

```go file=examples/G1/finitetop/finitetop.go region=orbit
for i := 0; i < len(queue); i++ {
    for _, b := range [2]uint32{s.Closure(queue[i]), s.Complement(queue[i])} {
        if !contains(queue, b) {
            queue = append(queue, b)
        }
    }
}
```

在@sec:tsp-bases的计数下，程序遍历了六个点的所有 209 527 种拓扑结构及其每组结构。在$n \le 6$个点的情况下，最大的轨道有$2n$个成员。首个出现 14 组轨道的空间有七个点（@exr:tsp-count-compute）。

::: check chk:tsp-closed
1. 求$\{1\}$和$\{0\}$在西尔皮尼克空间中的闭包、内点和边界。
2. 证明$\partial A$是闭集，并且证明$\partial A = \overline{A} \cap \overline{X \setminus A}$。
3. 在$\mathbb{R}$中，找出一个集合$A$，满足$\overline{\operatorname{int} A} \ne \overline{A}$。
:::
