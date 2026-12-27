---
title: 自然变换
---

源和目标相同的两个函子可以逐对象比较。自然变换就是这样的比较，它与每个态射都相容。它精确化了A2中对从空间到其二重对偶的映射所用的“自然”一词。

## 定义

::: definition def:fnt-natural (自然变换)
设 $F, G \colon \mathcal{C} \to \mathcal{D}$ 为函子。一个**自然变换** $\alpha \colon F \Rightarrow G$ 为 $\mathcal{C}$ 中的每个对象 $X$ 分配一个 $\mathcal{D}$ 中的态射 $\alpha_X \colon F(X) \to G(X)$，使得对 $\mathcal{C}$ 中的每个态射 $f \colon X \to Y$，
$$ G(f) \circ \alpha_X = \alpha_Y \circ F(f) . $$
态射$\alpha_X$是$\alpha$在$X$处的分量。这个方程是$f$的自然性方块。
:::

::: lean def:fnt-natural
:::

@fig:fnt-naturality的左半部分画出了这个方块。先向右再向下，或者先向下再向右，得到相同的态射$F(X) \to G(Y)$。分量是逐个对象选定的，而方块把这些选择联系在一起。

::: figure fig:fnt-naturality {fig=f6-fnt-naturality width=0.9}
左图：态射$f \colon X \to Y$关于$\alpha \colon F \Rightarrow G$的自然性方块。右图：单元素映射$\eta_X \colon X \to \mathcal{P}(X)$，$x \mapsto \{x\}$，从$\mathsf{Set}$的恒等函子到幂集函子的方块。两条路径都把$x$送到$\{f(x)\}$。程序对元素个数不超过三的集合之间的每个映射检验这个方块。
:::

图的右半部分是第一个例子。单元素映射$\eta_X \colon X \to \mathcal{P}(X)$构成一个自然变换$\eta \colon 1_{\mathsf{Set}} \Rightarrow \mathcal{P}$，因为$\mathcal{P}(f)(\{x\}) = \{f(x)\} = \eta_Y(f(x))$。第二个例子来自群论。

::: proposition prop:fnt-abelianization-natural (商映射是自然的)
商映射$q_G \colon G \to G/G'$构成一个从$\mathsf{Grp}$的恒等函子到$G \mapsto G/G'$函子的自然变换，其中@ex:fnt-functors被视为一个指向$\mathsf{Grp}$的函子。
:::

::: proof
设$f \colon G \to H$是一个同态，$\bar f$是由此诱导的映射$gG' \mapsto f(g)H'$。则$\bar f(q_G(g)) = f(g) H' = q_H(f(g))$对每个$g \in G$成立。
:::

::: lean prop:fnt-abelianization-natural
:::

自然性是一个强条件。从$\mathsf{B}G$的恒等函子到自身的自然变换是满足$g a = a g$的所有$a \in G$，对任意$g$成立，因此它们构成$G$的中心。对于$S_3$，存在一个，即单位。大多数映射族并非自然的。

## 双重对偶

A2定义了求值映射$E_V \colon V \to V^{**}$，$E_V(v)(\varphi) = \varphi(v)$，并证明了当$V$是有限维时它是同构（A2，@thm:dual-double-dual）。二重对偶是一个协变函子$\mathsf{Vect}_K \to \mathsf{Vect}_K$：它把对偶空间函子应用两次，并把$T$送到$T'' = (T')'$。

::: theorem thm:fnt-double-dual (二重对偶是自然的)
映射$E_V$构成一个从$\mathsf{Vect}_K$的恒等函子到二重对偶函子的自然变换$E$。在有限维空间上，每个$E_V$都是同构。
:::

::: proof
设$T \colon V \to W$为线性，$v \in V$和$\varphi \in W^{*}$。则
$$ T''(E_V(v))(\varphi) = E_V(v)(T'(\varphi)) = (\varphi \circ T)(v) = \varphi(T v) = E_W(T v)(\varphi) . $$
所以 $T'' \circ E_V = E_W \circ T$。第二个论断是A2定理。
:::

::: lean thm:fnt-double-dual
:::

@fig:fnt-double-dual画出了映射$\mathbb{Q}^2 \to \mathbb{Q}^3$的方块，程序在向量和线性泛函上检验它。

::: figure fig:fnt-double-dual {fig=f6-fnt-double-dual width=0.6}
线性映射$A \colon \mathbb{Q}^2 \to \mathbb{Q}^3$的方块$A'' \circ E_V = E_W \circ A$。程序对测试向量$v$，以及定义在$\mathbb{Q}^3$上的线性泛函$\varphi$的网格，检验两条路径给出的数$\varphi(Av)$相同。
:::

有限维空间也与其对偶同构，但没有任何一种同构的选择是自然的。要比较$V$和$V^{*}$，两个方向各需要一个函子，而$V \mapsto V^{*}$是反变的。在同构上有一种协变形式：把$T \colon V \to W$送到$(T')^{-1} \colon V^{*} \to W^{*}$。那么一族自然的映射$\theta_V \colon V \to V^{*}$必须对每个同构$T \colon V \to W$满足$\theta_W \circ T = (T')^{-1} \circ \theta_V$，即$T' \circ \theta_W \circ T = \theta_V$。

::: theorem thm:fnt-no-natural-dual (没有与对偶的自然同构)
设$\mathcal{V}$是$\mathbb{Q}$上有限维向量空间及其同构构成的范畴。不存在一族同构$\theta_V \colon V \to V^{*}$，使得对$\mathcal{V}$中每个同构$T \colon V \to W$，都有$T' \circ \theta_W \circ T = \theta_V$。
:::

::: proof
假设这样的族存在。取$V = W = \mathbb{Q}$和$T(x) = 2x$。对于$\psi \in V^{*}$，$T'(\psi) = \psi \circ T = 2\psi$。所以对于$v \in V$，
$$ T'(\theta_V(T v)) = 2\, \theta_V(2v) = 4\, \theta_V(v) . $$
自然性给出 $4\, \theta_V(v) = \theta_V(v)$，因此对每一个 $v$都有 $\theta_V(v) = 0$。那么 $\theta_V$不是同构，矛盾。
:::

::: lean thm:fnt-no-natural-dual
:::

证明使用一个空间和一个标量。以双线性形式$B(v, w) = \theta_V(v)(w)$而言，自然性表示：对每个同构$T$，有$B(Tv, Tw) = B(v, w)$；标量$2$使$B$乘以$4$。这正是A2注释中关于映射$V \to V^{*}$"依赖于基"的精确表述。

## 行列式

设$n \ge 1$。一般线性群给出一个函子$\mathrm{GL}_n \colon \mathsf{CRing} \to \mathsf{Grp}$。它将$R$映射到环$R$上可逆的$n \times n$矩阵组成的群$\mathrm{GL}_n(R)$，并将环同态$f$映射为把$f$作用于每个矩阵元素的映射。单位群给出一个函子$\mathsf{CRing} \to \mathsf{Grp}$，$R \mapsto R^{\times}$，其中$f$映到它在单位群上的限制。

::: proposition prop:fnt-determinant (行列式是自然的)
映射$\det_R \colon \mathrm{GL}_n(R) \to R^{\times}$构成从$\mathrm{GL}_n$到单位函子的自然变换。
:::

::: proof
每一个$\det_R$都是群同态，根据$\det(AB) = \det A \det B$，其值域在$R^{\times}$中，因为$\det A \det A^{-1} = 1$。行列式是矩阵元素的整数系数多项式，是A1的排列和。环同态$f$保持加法、乘法和整数。因此$f(\det A) = \det f(A)$，其中$f(A)$将$f$应用于各个元素。
:::

::: lean prop:fnt-determinant
:::

@fig:fnt-determinant画出$f \colon \mathbb{Z} \to \mathbb{Z}/5$的正方形。

::: figure fig:fnt-determinant {fig=f6-fnt-determinant width=0.6}
约简$f \colon \mathbb{Z} \to \mathbb{Z}/5$的行列式方块$\det \circ \mathrm{GL}_2(f) = f^{\times} \circ \det$。先约简矩阵元素再取行列式，所得的$\mathbb{Z}/5$中的单位与先取行列式再约简的结果相同。该程序对$\mathrm{GL}_2(\mathbb{Z})$中所有元素在$-3$到$3$之间的矩阵都验证了这一点。
:::

## 自然同构

::: definition def:fnt-natural-iso (自然同构)
一个自然变换$\alpha \colon F \Rightarrow G$是**自然同构**，当且仅当每个分量$\alpha_X$都是同构。然后我们写$F \cong G$。
:::

::: lean def:fnt-natural-iso
:::

二重对偶映射在有限维向量空间上是自然同构。检验同构时逐个对象进行，其逆映射也是自然的，无需额外工作。

::: theorem thm:fnt-componentwise-iso (自然同构的逆)
设$\alpha \colon F \Rightarrow G$为一个自然变换。则$\alpha$是自然同构当且仅当存在一个自然变换$\beta \colon G \Rightarrow F$，使得$\beta_X \circ \alpha_X = 1_{F(X)}$和$\alpha_X \circ \beta_X = 1_{G(X)}$对每个$X$成立。
:::

::: proof
如果这样的$\beta$存在，那么每个$\alpha_X$都有逆$\beta_X$。反之，设每个$\alpha_X$都是同构，并设$\beta_X = \alpha_X^{-1}$。对于$f \colon X \to Y$，将方块$G(f) \circ \alpha_X = \alpha_Y \circ F(f)$左边与$\alpha_Y^{-1}$组合，右边与$\alpha_X^{-1}$组合。这得到$\alpha_Y^{-1} \circ G(f) = F(f) \circ \alpha_X^{-1}$，正是$\beta$的自然性方块。
:::

::: lean thm:fnt-componentwise-iso
:::

## 列出自然变换

在有限范畴之间的函子之间，可以列出自然变换。对每个对象，从有限集合$\mathcal{D}(F(x), G(x))$中选一个分量，并保留所有使每个方块都交换的选择。

::: algorithm alg:fnt-natural (列出从 F 到 G 的自然变换。)
1. 对每个对象$x$，选择$a_x \in \mathcal{D}(F(x), G(x))$
2. | 若对每个$f \colon x \to y$有$G(f) \circ a_x = a_y \circ F(f)$，输出$(a_x)$
:::

::: lean alg:fnt-natural
:::

```go file=examples/F6/functors/functors.go region=natural
var out [][]int
a := make([]int, C.Objects)
var choose func(x int)
choose = func(x int) {
    if x == C.Objects {
        for f := range C.Src {
            s, t := C.Src[f], C.Tgt[f]
            if D.Comp[G.Mor[f]][a[s]] != D.Comp[a[t]][F.Mor[f]] {
                return // the naturality square of f does not commute
            }
        }
        out = append(out, append([]int{}, a...))
        return
    }
    for _, m := range D.Hom(F.Ob[x], G.Ob[x]) {
        a[x] = m
        choose(x + 1)
    }
}
choose(0)
```

搜索会尝试每一种选择，因此其时间是各集合大小的乘积。测试`TestCenterAsNaturalTransformations`列出了从$\mathsf{B}G$的恒等函子到自身的自然变换：对$S_3$有$1$个，对$\mathbb{Z}/4$有$4$个，即中心的阶数。函数`SetNats`统计两个映入有限集的函子之间自然变换的个数，其中每个分量是有限集之间的映射。

::: check chk:fnt-natural
1. 写出自然变换$\eta \colon 1_{\mathsf{Set}} \Rightarrow \mathcal{P}$关于映射$f \colon \{1, 2\} \to \{a\}$和元素$1$的自然性方块。
2. 恒等映射族 $X \to X$ 是否是从 $1_{\mathsf{Set}}$ 到自身的自然变换？映射族 $X \to \{\ast\}$ 是否是从 $1_{\mathsf{Set}}$ 到值为 $\{\ast\}$ 的常值函子的自然变换？
3. 计算行分别为$(2, 1)$和$(1, 1)$的矩阵关于$f \colon \mathbb{Z} \to \mathbb{Z}/5$的行列式方块的两条路径。
:::
