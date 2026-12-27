---
title: 伽罗瓦连接
---

偏序集之间的伴随关系是最简单的伴随关系，而且这种关系早于范畴论。在偏序集中，两个对象之间至多存在一个态射，因此@def:adj-adjunction中的自然性条件自动成立，三角恒等式也自动成立。偏序集之间的伴随关系只是两个单调映射之间的一种条件，不需要额外数据。

::: definition def:adj-galois (伽罗瓦连接)
设$P$和$Q$为偏序集。$P$与$Q$之间的**伽罗瓦连接**是一对单调映射$f \colon P \to Q$和$g \colon Q \to P$，使得
$$ f(x) \le y \iff x \le g(y) $$ {#eq:adj-galois}
对所有 $x \in P$ 和 $y \in Q$ 成立。我们称 $f$ 为下伴随，称 $g$ 为上伴随。有些书籍使用反向顺序的映射 $f$ 和 $g$，满足 $y \le f(x) \iff x \le g(y)$。这样的配对是 $P$ 与相反偏序集 $Q^{\mathrm{op}}$ 之间的伽罗瓦连接。
:::

::: lean def:adj-galois
:::

伽罗瓦连接就是范畴$P$与范畴$Q$之间的伴随$f \dashv g$。单位表示$x \le g(f(x))$，余单位表示$f(g(y)) \le y$。下面是三个例子。

1. *向下取整与向上取整。* 设$i \colon \mathbb{Z} \to \mathbb{R}$为包含映射。对$n \in \mathbb{Z}$和$r \in \mathbb{R}$，$n \le r$当且仅当$n \le \lfloor r \rfloor$，$r \le n$当且仅当$\lceil r \rceil \le n$。因此$\lceil - \rceil \dashv i \dashv \lfloor - \rfloor$。
2. *映射。* 对于集合的映射$f \colon X \to Y$，有$f_\ast \dashv f^\ast \dashv \forall_f$，见@sec:adj-gallery。
3. *闭包。* 设$X$为一个拓扑空间，设$\mathcal{F}$为其闭集构成的偏序集，设$j \colon \mathcal{F} \to \mathcal{P}(X)$为包含关系。对子集$A$和闭集$C$，有$\overline{A} \subseteq C$当且仅当$A \subseteq C$，因为$\overline{A}$是包含$A$的最小闭集。因此，闭包是$j$的左伴随。

有两个经典的连接反转了顺序。设$k$是一个域。对$k[x_1, \dots, x_n]$中的一组多项式$S$，令$V(S) \subseteq k^n$为它们的公共零点集；对集合$A \subseteq k^n$，令$I(A)$为在$A$上取值为零的多项式集合。那么$A \subseteq V(S)$当且仅当$S \subseteq I(A)$。这两个条件都表示：$S$中的每个多项式都在$A$的每个点处取值为零。类似地，设$L/K$是一个域扩张，$E$是中间域，$H$是$L$上保持$K$不变的由自同构构成的群。那么$E$包含在$H$的不动域中，当且仅当$H$中的每个元素都固定$E$。这就是伽罗瓦理论的联系，A5 会研究它，伽罗瓦连接也因此得名。

## 封闭元素

::: proposition prop:adj-galois-closure (伽罗瓦连接的闭元素)
设$f \colon P \to Q$和$g \colon Q \to P$构成一个伽罗瓦连接，且设$c = g \circ f$。

1. $f \circ g \circ f = f$ 和 $g \circ f \circ g = g$。
2. $c$是单调的，$x \le c(x)$和$c(c(x)) = c(x)$对每个$x$成立。
3. 满足$c(x) = x$的元素$x$恰好是$g(y)$中的元素；满足$f(g(y)) = y$的元素$y$恰好是$f(x)$中的元素。映射$f$和$g$分别限制在这两个集合上，得到彼此互逆的序同构。
4. $g(y)$是满足$f(x) \le y$的最大$x$，$f(x)$是满足$x \le g(y)$的最小$y$。因此，$f$和$g$互相决定。
:::

::: proof
1. 在$g(y)$处的单位元给出$g(y) \le g(f(g(y)))$，余单位给出$f(g(y)) \le y$。由于$g$是单调的，所以$g(f(g(y))) \le g(y)$，从而$g \circ f \circ g = g$。同理，由于$f$是单调的且$x \le g(f(x))$，可得$f(x) \le f(g(f(x)))$；再由$f(x)$处的余单位，得到$f(g(f(x))) \le f(x)$。
2. $c$是单调映射的复合，$x \le c(x)$是单位，且$c(c(x)) = g(f(g(f(x)))) = g(f(x))$由第1部分得出。
3. 如果$c(x) = x$，则$x = g(f(x))$属于$g$的像。反过来，由第1部分可得$c(g(y)) = g(y)$。第二个命题就是把$f$与$g$互换后得到的。对于闭的$x$，有$g(f(x)) = x$；对于$y = f(x')$，有$f(g(y)) = y$。所以$f$和$g$是两个集合之间的互逆双射，并且都是单调的。
4. 由@eq:adj-galois可知，满足$f(x) \le y$的$x$组成的集合，就是满足$x \le g(y)$的$x$组成的集合，其中最大的元素是$g(y)$。第二个命题的含义与此相同。
:::

::: lean prop:adj-galois-closure
:::

由第4部分可知，单调映射至多有一个上伴随和一个下伴随；对偏序集来说，这就是@thm:adj-unique。在偏序集中，极限是最大下界，余极限是最小上界。所以@thm:adj-preserves-limits说明：下伴随保持所有存在的最小上界，上伴随保持所有最大下界。例如，$f^\ast$保持并和交，因为它在两侧都有伴随；而$f_\ast$保持并，却不一定保持交。对于完备格，逆命题成立，且不需要大小条件。

::: proposition prop:adj-galois-meets (两个完备格之间的伴随关系)
设$P$和$Q$为完备格，设$g \colon Q \to P$为保持所有最大下界的单调映射。那么$g$有一个下伴随。
$$ f(x) = \bigwedge \{ y \in Q : x \le g(y) \} . $$
:::

::: proof
设$T_x = \{ y : x \le g(y) \}$。由于$g$保持最大下界，所以$g(f(x)) = \bigwedge_{y \in T_x} g(y)$。又因为$x$是这些元素的下界，所以$x \le g(f(x))$。如果$f(x) \le y$，则$x \le g(f(x)) \le g(y)$。如果$x \le g(y)$，则$y \in T_x$，所以$f(x) \le y$。映射$f$是单调的，因为$x \le x'$推出$T_{x'} \subseteq T_x$。
:::

::: lean prop:adj-galois-meets
:::

空间的闭包就是一个例子。$X$的闭集构成一个完备格，包含映射$j$保持交，上述公式给出$\overline{A}$是包含$A$的闭集的交。于是@prop:adj-galois-closure给出了 G1 中 Kuratowski 闭包公理的两条，即@thm:tsp-closure-axioms，也就是$A \subseteq \overline{A}$和$\overline{\overline{A}} = \overline{A}$；还给出了$\overline{A} \subseteq \overline{B}$当$A \subseteq B$时成立。另外两条公理成立，是因为$\varnothing$是闭集，且两个闭集的并仍是闭集。$\mathcal{P}(X)$的闭元素就是闭集。@fig:adj-closure用一个三元素的空间说明了这一点。

::: figure fig:adj-closure {fig=f6-adj-closure width=0.85}
$3$点空间的子集上的 Kuratowski 闭包，作为闭包算子。空间$X = \{1, 2, 3\}$的开集是$\varnothing$、$\{1\}$、$\{1, 2\}$和$X$，所以它的闭集是$X$、$\{2, 3\}$、$\{3\}$和$\varnothing$。左图：$X$的子集按 Hasse 图排列，闭集已标出。右图：左边每个子集$A$都有一条箭头，指向右边它的闭包$\operatorname{cl}(A)$。闭包是闭集到所有子集的包含映射的左伴随：对每个闭集$C$，$\operatorname{cl}(A) \subseteq C$当且仅当$A \subseteq C$。程序计算$\operatorname{cl}(A)$为包含$A$的最小闭集，对所有配对检验伴随关系，并检验$\operatorname{cl}$是否单调、扩张、幂等，且满足$\operatorname{cl}(\varnothing) = \varnothing$和$\operatorname{cl}(A \cup B) = \operatorname{cl}(A) \cup \operatorname{cl}(B)$。
:::

对于一个映射$f \colon X \to Y$的像，$X$的闭集是那些$f^{-1}(B)$，即整个纤维的并集。$Y$的闭集是那些$f(A)$，即$f$的像的子集。@prop:adj-galois-closure的第3部分说明这两个族相互对应，而@fig:adj-galois以从三个点到三个点的映射为例展示了这种对应关系。在伽罗瓦理论中，第3部分是主定理的第一半：闭子群对应于闭中间域。第二半指出，对于有限伽罗瓦扩张，每一个子群和每一个中间域都是闭的。

::: figure fig:adj-galois {fig=f6-adj-galois width=0.85}
两个有限偏序集之间的伽罗瓦连接，其中闭元素被标出。映射$f \colon \{1, 2, 3\} \to \{a, b, c\}$结合$f(1) = f(2) = a$和$f(3) = b$，给出从$\{1, 2, 3\}$的子集到$\{a, b, c\}$的子集的直接像$f_\ast$，以及返回的逆像$f^\ast$。每个幂集均以哈斯图表示，包含关系向上延伸。$f_\ast$是$f^\ast$的左伴随。左侧标出的集合是$A$中的$f^\ast f_\ast (A) = A$，右侧标出的集合是$B$中的$f_\ast f^\ast (B) = B$。程序验证对所有$64$对，$f_\ast(A) \subseteq B$当且仅当$A \subseteq f^\ast(B)$成立，并且每侧均有$4$个标出的集合。它还验证$f_\ast$是从左侧标出集合到右侧标出集合的双射，其逆映射为$f^\ast$。
:::

## 单调映射伴随的算法

第@prop:adj-galois-closure部分是一个算法。对于有限偏序集，包`galois`以偏序关系存储偏序集，即一个布尔表`Leq`，并以值列表的形式存储单调映射。函数`LeftAdjoint`查找每个集合$\{ y : x \le G(y) \}$的最小元素，函数`RightAdjoint`查找每个集合$\{ x : F(x) \le y \}$的最大元素。

::: algorithm alg:adj-galois (有限偏序集之间单调映射的下伴随)
1. 对每个$x \in P$
2. | 设$\ell$为$T_x = \{ y \in Q : x \le G(y) \}$的第一个元素，对于每一个后续的$y \in T_x$，只要满足$y \le \ell$，就令$\ell = y$；若$T_x$为空，停止：不存在下伴随。
3. | 若某些 $y \in T_x$ 具有 $\ell \not\le y$，则停止：$T_x$ 没有最小元素，且不存在下伴随
4. | 放 $F(x) = \ell$
5. 检验 @eq:adj-galois 对所有 $x$ 和 $y$ 成立；若不成立，则 $G$ 不是单调的，且不存在下伴随。
:::

::: lean alg:adj-galois
:::

第2步把$Q$遍历一次，并保留一个候选元素。若$T_x$有最小元素，循环遇到它时候选元素就成为这个最小元素，此后不再改变。第3步检验该候选元素是否小于等于$T_x$中的所有元素。每一步对每个$x$做$O(|Q|)$次比较，第5步需要$O(|P| \, |Q|)$次，所以整个算法需要$O(|P| \, |Q|)$的时间。以下是这个循环。

```go file=examples/F6/galois/galois.go region=left
for x := 0; x < P.N; x++ {
    least := -1
    for y := 0; y < Q.N; y++ {
        if !P.Leq[x][G[y]] {
            continue // y is not in the set {y : x ≤ G(y)}
        }
        if least == -1 || Q.Leq[y][least] {
            least = y
        }
    }
    if least == -1 {
        return nil, false // the set is empty
    }
    for y := 0; y < Q.N; y++ {
        if P.Leq[x][G[y]] && !Q.Leq[least][y] {
            return nil, false // the set has no least element
        }
    }
    F[x] = least
}
if !IsGalois(P, Q, F, G) {
    return nil, false // G is not monotone
}
```

函数`Closure`返回闭包算子$c = G \circ F$，以及它的所有闭元素组成的列表。

```go file=examples/F6/galois/galois.go region=closure
c = make([]int, len(F))
for x := range F {
    c[x] = G[F[x]]
    if c[x] == x {
        closed = append(closed, x)
    }
}
```

这些测试检验本节的三个实例。`TestFloor`取从$-5$到$5$的整数，以及从$-5$到$5$的四分之一倍数$k/4$，作为两条链。它把下取整作为上伴随、把上取整作为包含关系的下伴随。`TestImages`取$300$个随机映射，各映射在最多有$4$个元素的集合之间进行，并求出$f_\ast$和$\forall_f$作为$f^\ast$的两个伴随。`TestKuratowski`对$3$个点上的每一种拓扑（共$29$种），求出作为闭集包含关系的下伴随的闭包，并验证库拉托夫斯基公理。`TestFixedPoints`检验@prop:adj-galois-closure的第3部分对随机映射的情况。`TestNoAdjoint`检验在链$0 < 1 < 2$上，常值映射$1$没有上伴随，也没有下伴随，因为它不保持最小元或最大元。

::: check chk:adj-galois
1. 设$m \colon \mathbb{Z} \to \mathbb{Z}$为乘以$3$的映射。求$m$的上伴随，并判断$m$是否有下伴随。
2. 在链$0 < 1 < 2$上，哪些单调映射$\{0, 1, 2\} \to \{0, 1, 2\}$有上伴随？用@prop:adj-galois-meets的对偶来考虑。
3. 对于如@fig:adj-galois中的$f$，列出$\{1, 2, 3\}$和$\{a, b, c\}$的闭集，并验证$f_\ast$不保持$\{1\}$与$\{2\}$的交集。
:::
