---
title: 从 A4 沿用下来的内容
---

A4 在交换环上建立了子模、商模、同态和直和。那里的大部分证明从未用到$rs = sr$。本节逐一回顾这些证明，并标出两处用到交换性的地方。

## 不变的构造

从现在起，除非另有说明，模都指左模。A4 第8章的定义适用于任意环上的左模，措辞不变。

- $M$的子模是子群$N$，且对所有$r \in R$和$n \in N$满足$rn \in N$。子模判别法（@prop:modh-submodule-test）的证明相同。${}_R R$的子模就是左理想。
- 商$M/N$是模，作用为$r(m + N) = rm + N$。这是良定义的，因为$N$在作用下封闭。
- 同态$\varphi : M \to N$是满足$\varphi(rm) = r\varphi(m)$的加法映射。它的核和像都是子模。
- 三个同构定理（@thm:modh-isomorphism-theorems）以及$M/N$的子模与$M$中包含$N$的子模之间的对应关系都原样成立。
- 直和$M \oplus N$具有$r(m, n) = (rm, rn)$，内部直和（@prop:modh-internal）以及通过投影检验子空间的条件（@prop:modh-summand）成立。
- 对于右模或双模，同样的说法成立，只是乘积写在另一边。

由子集$S$张成的子模是有限和$r_1 s_1 + \dots + r_k s_k$的集合，其中$r_i \in R$和$s_i \in S$。注意顺序：系数位于左侧。对于$S = \{m\}$，我们得到循环子模$Rm$，且$r \mapsto rm$是到它的同态映射${}_R R \to M$，其核是左理想$\operatorname{Ann}(m) = \{r : rm = 0\}$。因此$Rm \cong R/\operatorname{Ann}(m)$，如同A4所示。

当$M$有限，且环由若干生成元作用于$M$时，可通过对一组元素不断进行求和及生成元作用来计算其张成空间。逐个对每个元素执行此操作，即可列出所有子模。

::: algorithm alg:lmod-submodules (有限模的子模) {lean="none: this library has only one step of the algorithm"}
一个有限阿贝尔群 $M$ 和映射 $g_1, \dots, g_s$ 作用于 $M$，这些映射生成环的作用。输出：$M$ 的子模列表。

1. 从零子模开始列出。
2. 对于列表中的每一个子模$N$和每一个元素$m \notin N$，计算$N \cup \{m\}$的张成：重复添加两个元素的和以及像$g_i(n)$，直到不再出现新元素为止。
3. 若张成是新的，就把它加入列表。某一轮没有加入任何新子模时停止。
:::

函数`Submodules`维护一个队列，存放目前已找到的子模，以及一个映射`found`，把每个子模映到它的元素：

```go file=examples/A6/modules/modules.go region=submodules
for len(queue) > 0 {
    s := queue[0]
    queue = queue[1:]
    in := make([]bool, m.size)
    for _, x := range s {
        in[x] = true
    }
    for x := 0; x < m.size; x++ {
        if in[x] {
            continue
        }
        t := m.Span(append(append([]int(nil), s...), x))
        if k := key(t); found[k] == nil {
            found[k] = t
            queue = append(queue, t)
        }
    }
}
```

每个子模都能被找到，因为它由自己的元素逐个加入后张成。该软件包的测试发现：$\mathbb{Z}/12$有$6$个子模，$\mathbb{Z}/4 \oplus \mathbb{Z}/2$有$8$个子模，$\mathbb{F}_2^2$有无作用的$5$个子模。它还发现$\mathbb{F}_2^2$作为$M_2(\mathbb{F}_2)$上的模有$2$个子模，其中只有$0$和整个空间在所有矩阵作用下封闭。

## 第一次变化：同态仅是群的映射

在A4中，@prop:modh-hom-module用$(r\varphi)(m) = r\varphi(m)$使$\operatorname{Hom}_R(M, N)$成为$R$-模。在非交换环上，这个映射不是一个同态：
$$
(r\varphi)(sm) = rs\,\varphi(m), \qquad s\,(r\varphi)(m) = sr\,\varphi(m),
$$
且当$rs \neq sr$时，二者不同。两个同态的和仍为同态，因此$\operatorname{Hom}_R(M, N)$构成一个阿贝尔群。一般而言，它至多如此。

双模能恢复一部分结构。若$M$是$(R, S)$-双模，则$\operatorname{Hom}_R(M, N)$通过$(s\varphi)(m) = \varphi(ms)$成为左$S$-模。验证很短：
$$
(s\varphi)(rm) = \varphi(rms) = r\varphi(ms) = r(s\varphi)(m),
$$
且$((st)\varphi)(m) = \varphi(mst) = (t\varphi)(ms) = (s(t\varphi))(m)$。作用的一侧发生了改变：$M$上的右作用给出$M$到自身映射上的左作用。同样地，若$N$是$(R, T)$-双模，则$\operatorname{Hom}_R(M, N)$通过$(\varphi t)(m) = \varphi(m)t$成为右$T$-模。

例如，$\operatorname{Hom}_R(R, N) \to N$、$\varphi \mapsto \varphi(1)$ 对 @prop:modh-hom-from-r 的同构在任意环上成立，当 $R$ 通过 $(s\varphi)(r) = \varphi(rs)$ 作用于映射时，它是一个左 $R$-模同构。

## 第二次变化：乘以 r 并不是同态

在交换环上，每个$r$都给出一个同态$\mu_r : M \to M$，$m \mapsto rm$。A4 经常用到这一点，例如定义挠子模和模$M/rM$。在任意环上，
$$
\mu_r(sm) = rsm \quad\text{and}\quad s\mu_r(m) = srm,
$$
所以当$r$与所有$R$可交换，即当$r$属于中心$Z(R)$时，$\mu_r$是左$R$-模同态。对于不属于中心的$r$，$rM$不一定是子模。

::: example ex:lmod-rm (一个不是子模的集合 rM)
设$R = M_2(k)$、$M = R$和$r = e_{11} = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$。则$rM$是第二行为$0$的矩阵集合。它左乘不封闭，因为$\begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} e_{11} = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$。它是右理想，如@sec:lmod-right所示。集合$Mr$是第二列为$0$的矩阵集合，它是左理想。
:::

修正办法是使用理想。对双边理想$I$，有限和$\sum a_i m_i$（其中$a_i \in I$）组成的集合$IM$是子模，因为$r a_i \in I$。于是$M/IM$是环$R/I$上的模。这就是中山引理在第12章中呈现的形式。

::: check chk:lmod-carry-over
1. 让$R = T_2(k)$作用于列$k^2$。求$\operatorname{Ann}(e_1)$和$\operatorname{Ann}(e_2)$。
2. 设$M$是左$M_2(k)$-模。通过$(r\varphi)(m) = r\varphi(m)$定义作用时，$\operatorname{Hom}_{M_2(k)}(M, M)$是$M_2(k)$上的模吗？
3. 哪些元素$r \in \mathbb{H}$能给出左$\mathbb{H}$-模$\mathbb{H}$的同态$m \mapsto rm$？
:::
