---
title: 层化
---

本节以最佳方式把每个预层变成层，方法是取其上同调空间的连续截面。本节在有限空间上计算了结果，给出了摩天楼层，并证明阿贝尔群层构成阿贝尔范畴。

## 预层的层

::: definition def:shv-sheafification (层化)
预层$F$（定义在$X$上）的**层化**指的是层$F^{\#}$连同态射$\eta \colon F \to F^{\#}$，使得到层$G$的每个态射$\varphi \colon F \to G$都恰好是$\psi \circ \eta$，其中$\psi \colon F^{\#} \to G$是唯一的。
:::

::: lean def:shv-sheafification
:::

$F$的两个层化是通过恰好一个保持$\eta$的同构而同构的，正如每一个普遍性质所保证的那样。叶空间给出了这样一个例子。

::: theorem thm:shv-sheafification (层化)
设$F$是$X$上的预层，设$F^{\#}(U)$是$\pi \colon \operatorname{Et}(F) \to X$在$U$上的连续截面集合，且设$\eta_U(s) = \hat{s}$。那么$(F^{\#}, \eta)$是$F$的层化，且对每个$x \in X$，$\eta_x \colon F_x \to F^{\#}_x$都是双射。因此$\mathsf{Sh}(X)$是$\mathsf{PSh}(X)$的反射子范畴（@def:adj-reflective）。
:::

::: proof
由@prop:shv-continuous，$F^{\#}$是层。由@thm:shv-etale-equivalence的证明，连续截面$\sigma$在每个点$x$附近都与某个$\hat{s}$一致，所以$\eta_x$是满射。若$\hat{s}$和$\hat{t}$在$x$处有相同的芽，则$[s]_x = \hat{s}(x) = \hat{t}(x) = [t]_x$，所以$\eta_x$是单射。

设$\varphi \colon F \to G$以$G$为层。映射$\varphi_x$构成一个映射$\operatorname{Et}(F) \to \operatorname{Et}(G)$，该映射在$X$上连续，因为它将$s$的基本集映射到$\varphi_U(s)$的基本集。将截面与该映射复合得到$F^{\#} \to G^{\#}$，且$G^{\#} \cong G$由@thm:shv-etale-equivalence得出。这是一个态射$\psi$到$\psi \circ \eta = \varphi$。若$\psi'$是另一个这样的态射，则$\psi_x \circ \eta_x = \psi'_x \circ \eta_x$，因此对每个$x$有$\psi_x = \psi'_x$。所以$\psi_U(\sigma)$与$\psi'_U(\sigma)$具有相同的初值，且由@prop:shv-germs-equal可知它们相等。由@thm:adj-universal-arrows知，$F \mapsto F^{\#}$是包含的左伴随函子。
:::

::: lean thm:shv-sheafification
:::

特别地，$\eta$是同构当且仅当$F$是层，并且一个预层与它的层化有相同的茎。

## 有限空间上的层化

在有限空间上，$F_x = F(U_x)$。在$U$上的连续截面$\sigma$在包含$U_x$的$x$的某个邻域内等于某个$\hat{s}$。所以对$y \in U_x$有$\sigma(y) = s|_{U_y}$，且取值$g_x = \sigma(x)$满足$g_x|_{U_y} = g_y$。反过来，具有这一性质的族在每个$U_x$上都是$\hat{g}_x$，所以是连续的。因此
$$ F^{\#}(U) = \{ (g_x)_{x \in U} : g_x \in F(U_x), \ g_x|_{U_y} = g_y \text{ for all } x \in U, \ y \in U_x \} , \qquad \eta_U(s) = (s|_{U_x})_{x \in U} . $$ {#eq:shv-finite-sheafify}
这是取值在$F(U_x)$中的@prop:shv-finite所对应的层。函数`Sheafify`逐点列出这些族，并返回映射$\eta$。

::: algorithm alg:shv-sheafify (有限空间上的层化) {lean="none: its spec is the description of sheaves on a finite space by families on the least open sets, which has no Lean form yet"}
1. 对每个开集 $U$
2. | 按顺序对$X$的点$x$，在$U$之外令$g_x = -1$，并在$U$之内对每个$g_x \in F(U_x)$逐一尝试
3. | 当$g_x|_{U_y} = g_y$或$g_y|_{U_x} = g_x$对它适用的每个先前点$y \in U$都成立时，保留$g_x$
4. | 完整族是$F^{\#}(U)$，限制到$V$集时，将$V$之外的项设为$-1$
5. 让$\eta_U$把$s \in F(U)$送到家庭$(s|_{U_x})_{x \in U}$
:::

```go file=examples/F6/sheaf/sheaf.go region=sheafify
g := make([]int, s.N)
var walk func(x int)
walk = func(x int) {
    if x == s.N {
        where[i][key(g)] = len(sections[i])
        sections[i] = append(sections[i], append([]int(nil), g...))
        return
    }
    if u>>x&1 == 0 {
        g[x] = -1
        walk(x + 1)
        return
    }
    for t := 0; t < p.Stalk(x); t++ {
        g[x] = t
        if p.compatible(g, u, x) {
            walk(x + 1)
        }
    }
}
walk(0)
```

测试对$3$个点上的每种$29$拓扑，在三个预层上运行该函数。每种情况下，结果都通过@alg:shv-check，茎不变；当预层是层时，$\eta$在每个开集上都是双射。

::: example ex:shv-sheafify (三种层化)
1. *跨度空间。* 对于取值为$\{0, 1\}$的常值预层$P$，@eq:shv-finite-sheafify给出@fig:shv-sheafification的集合。唯一的变化出现在$\{a, b\}$上：其中$2$个常量变成了全部$4$个对。
2. *离散空间。* 在离散空间$\{p, q\}$上，取值为$\{0, 1\}$的常值预层$P$有$P^{\#}(\{p, q\}) = \{0, 1\}^2$，共$4$个元素，正如@prop:shv-discrete所要求的那样。
3. *截面太多。* 对于@ex:shv-non-sheaves上的预层$F$，其中$F(\{p, q\}) = \{0, 1\}$，所有茎都是单点。所以$F^{\#}$在每个开集上都是单点，而$\eta$在整体截面上不是单射。
:::

::: figure fig:shv-sheafification {fig=f6-shv-sheafification width=0.95}
跨度空间上的常值预层及其层化。左图：常值预层$P$，其中$U \ne \varnothing$时$P(U) = \{0, 1\}$，而$P(\varnothing)$是一个点，非空开集之间的限制映射是恒等映射。这些集合分别有$1$、$2$、$2$、$2$和$2$个元素，而用$\{a\}$和$\{b\}$覆盖$\{a, b\}$时粘合失败。右图：层化$P^{\#}$分别有$1$、$2$、$2$、$4$和$2$个元素。这里$P^{\#}(\{a, b\})$是所有$4$个对的集合，而$P^{\#}(X) = \{0, 1\}$，因为$X$是包含$c$的最小开集。单位$P \to P^{\#}$在除$\{a, b\}$以外的每个开集上都是双射。
:::

前两个例子是某个在每个空间中都成立的事实。

::: proposition prop:shv-constant (常预备层的层) {lean="none: identifying the sheafification of the constant presheaf with the sheaf of locally constant maps needs the universal property of sheafification for this pair, which is long"}
对每个集合$A$，常值预层$P_A$的层化是常值层$\underline{A}$。若$U$有$n$个连通分量，且每个分量都是开集，则$\underline{A}(U) \cong A^n$。
:::

::: proof
由@sec:shv-etale，$\operatorname{Et}(P_A) = X \times A$，其中$A$是离散的。它在$U$上的连续截面是连续映射$U \to A$，即局部常值函数。这样的函数在每个连通集上都是常量，而连通分量是开集，所以它就是在每个分量上选一个值。
:::

在$3$个点上的全部$29$种拓扑中，程序对具有$k$个连通分量的开集$U$找到了$|\underline{\{0, 1\}}(U)| = 2^k$。

## 摩天楼层

::: definition def:shv-skyscraper (摩天楼层)
设$x \in X$，设$A$是一个集合。**摩天楼层**$x_\ast A$在$x \in U$时取值为$x_\ast A(U) = A$，在$x \notin U$时取值为一个单点集。它的限制映射是$A$上的恒等映射以及到单点的映射。
:::

::: lean def:shv-skyscraper
:::

它是层：开集$U$的覆盖，其中$x \in U$，有一个成员$U_i$包含$x$。到$U_i$的限制是$A$的恒等映射，所以满足局部性，相容族粘合后就在那里取它的那一项。它在$y$处的茎是$A$，当且仅当$y$附近的每个开集都包含$x$，也就是当$y$在$\{x\}$的闭包中时；否则是单点。@fig:shv-skyscraper展示了两个例子。在谢尔宾斯基空间中，$\{1\}$是开集，$1_\ast A$在两个点处的茎都是$A$。

::: figure fig:shv-skyscraper {fig=f6-shv-skyscraper width=0.95}
摩天楼层。左图：$\mathbb{R}$上位于$0$处的摩天楼层，取值为$A$：当$0 \in U$时$F(U) = A$，当$0 \notin U$时$F(U)$是一个点。它的茎在$0$处是$A$，在每个$x \ne 0$处都是单点。右图：跨度空间上位于$a$处的摩天楼层，其中$|A| = 3$。集合$F(\varnothing)$、$F(\{a\})$、$F(\{b\})$、$F(\{a, b\})$、$F(X)$分别有$1$、$3$、$1$、$3$和$3$个元素。茎在$a$和$c$处是$A$，在$b$处是单点，因为$\{a\}$的闭包是$\{a, c\}$。
:::

## 阿贝尔群的层

阿贝尔群层连同群预层的态射构成范畴$\mathsf{Sh}(X, \mathsf{Ab})$。$F^{\#}$的构造保持了群结构，因为茎是阿贝尔群，且芽逐点相加。

::: theorem thm:shv-abelian (阿贝尔群的层构成阿贝尔范畴)
范畴$\mathsf{Sh}(X, \mathsf{Ab})$是阿贝尔范畴（@def:abc-abelian）。$\varphi \colon F \to G$的核是$U \mapsto \ker \varphi_U$，它的余核是预层$U \mapsto G(U) / \varphi_U(F(U))$的层化。核、余核和像都与取茎交换，并且一个序列正合，当且仅当它在每个茎处都正合。
:::

::: proof
态射的和逐截面取，且$U \mapsto F(U) \times G(U)$是层，即直和。若$\varphi(s)$在覆盖的每个集合上都是$0$，则由局部性它是$0$，所以核$\ker \varphi_U$构成层，并且它是$\mathsf{Sh}(X, \mathsf{Ab})$中的核。预层商$Q$是预层中的余核。层化是左伴随，所以保持余极限（@thm:adj-preserves-limits），而$Q^{\#}$是层中的余核。茎是滤余极限。阿贝尔群的滤余极限和有限极限都在底层集合上计算，所以由@thm:lim-filtered-commute它们可以交换，且余极限与余极限可以交换。结合$Q_x \cong Q^{\#}_x$，$\varphi$的核与余核的茎分别是$\ker \varphi_x$和$G_x / \varphi_x(F_x)$。

设$\varphi$是单态射，所以它的核是$0$。从$F$到$G \to \operatorname{coker} \varphi$的核的典范态射在每个茎上都是双射，因为这对阿贝尔群成立。所以由@thm:shv-stalks-iso，它是同构。对偶地，满态射是它自己的核的余核。正合性把像与核作比较，而两者都与取茎交换，所以@thm:shv-stalks-iso在茎上判定它。
:::

::: lean thm:shv-abelian
:::

::: example ex:shv-abelian (层的核与余核)
1. 一个核。设$S$为$\mathbb{R}$的开集上的光滑函数层，$\partial \colon S \to S$为导数，是阿贝尔群的层的态射。导数为$0$的光滑函数在每个连通分支上为常数，因此$\ker \partial = \underline{\mathbb{R}}$。
2. 一个没有层化的余核。一个开集$\mathbb{R}$是若干两两不相交的开区间之并，且在每个区间上，光滑函数都有光滑的原函数。因此每个$\partial_U$都是满射，预层余核为$0$，且$0 \to \underline{\mathbb{R}} \to S \to S \to 0$在每个开集上都正合。
3. 一个层化后的余核。在@prop:shv-exponential中，$\exp$的预层余核在每个小圆盘上为$0$，而在$\mathbb{C} \setminus \{0\}$上不为$0$。在$\mathsf{Sh}(X, \mathsf{Ab})$中的余核是它的层化，即$0$。
:::

余核需要层化：预层商不一定是一个层，即使每个茎映射都是满射。

::: proposition prop:shv-exponential (指数函数只在局部是满射。) {lean="none: local logarithms give exactness on stalks, but the proof that the identity of the punctured complex plane has no continuous logarithm needs a winding argument, which is long"}
在$X = \mathbb{C} \setminus \{0\}$上，阿贝尔群的层构成的序列$0 \to \underline{2 \pi i \mathbb{Z}} \to C(-, \mathbb{C}) \to C(-, \mathbb{C}^\times) \to 0$（其中映射为包含映射和$f \mapsto \exp \circ f$）正合。映射$C(X, \mathbb{C}) \to C(X, \mathbb{C}^\times)$不是满射。
:::

::: proof
这个映射是从加法到乘法的同态。它的核由取值于$2 \pi i \mathbb{Z}$的连续函数组成，这些函数是局部常值的。在茎上它是满射：对$g \in C(U, \mathbb{C}^\times)$和$x \in U$，$g$把$x$附近的一个小圆盘映入以$g(x)$为中心、半径为$|g(x)|$的圆盘。在这个圆盘上，$w \mapsto \log g(x) + \operatorname{Log}(w / g(x))$给出一个连续对数；在右半平面上它取主值对数$\operatorname{Log}$。假设$\exp \circ f = z$在$X$上成立。则$f(e^{it}) - it \in 2 \pi i \mathbb{Z}$关于$t \in [0, 2 \pi]$连续，因而是常数。在$t = 0$和$t = 2 \pi$处它分别取$f(1) = f(1) - 2 \pi i$，矛盾。
:::

所以，预层余核在每个小圆盘上为$0$，而在$X$上不为$0$。它的层化为$0$，因为它的茎为$0$，并且序列正合，尽管$\exp$在全局截面上不是满射。

::: check chk:shv-sheafification
1. $\mathbb{R}$上有界连续函数预层的层化是什么？
2. 在 span 空间中，$(a_\ast A)(\{b\})$是什么？$a_\ast A$在$c$处的茎是什么？
3. 如果阿贝尔群的层的态射在每个茎上都是满射，它是否在$\mathsf{Sh}(X, \mathsf{Ab})$中是满态射？
:::
