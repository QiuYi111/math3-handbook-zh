---
title: 忠实且满射的函子
---

一个函子$F \colon \mathcal{C} \to \mathcal{D}$对每一对对象$X$和$Y$，给出一个同态集的映射
$$ \mathcal{C}(X, Y) \to \mathcal{D}(F(X), F(Y)) , \qquad f \mapsto F(f) . $$
一个函子可能通过将两个态射映射到一个而丢失态射，也可能因只命中某些对象之间的态射而遗漏态射。这些对每一对对象的同态集的映射，同时衡量了这两种情况。

## 定义

::: definition def:fnt-full-faithful (忠实的、完整的、满贯忠实的)
一个函子 $F \colon \mathcal{C} \to \mathcal{D}$ 是

1. 一个**忠实函子**当且仅当每个映射$\mathcal{C}(X, Y) \to \mathcal{D}(F(X), F(Y))$是单射；
2. 一个**满函子**当这些映射都是满射时；
3. 一个**忠实的函子**当这些映射都是双射时。
:::

::: lean def:fnt-full-faithful
:::

条件是针对同态集合的映射，一对对象一次。一个忠实函子可以将两个不同的对象映射到同一个对象，而一个满函子可能遗漏某些对象。因此，忠实函子不必在$\mathcal{C}$的所有态射上是单射的。

::: example ex:fnt-full-faithful (忠实且完整)
1. 遗忘函子$\mathsf{Grp} \to \mathsf{Set}$、$\mathsf{Ring} \to \mathsf{Set}$和$\mathsf{Top} \to \mathsf{Set}$是忠实的：具有相同端点和相同映射的两个同态或连续映射是相等的。它们不是满射的。将$0$与$1$互换的映射$\mathbb{Z}/2 \to \mathbb{Z}/2$不是同态。从$\{0, 1\}$上的离散拓扑到$\{0, 1\}$上的 indiscrete 拓扑的恒等映射不是连续的。
2. 包含 $\mathsf{Ab} \to \mathsf{Grp}$ 是忠实的。一个阿贝尔群之间的同态是 $\mathsf{Ab}$ 的态射，因为 $\mathsf{Ab}$ 是一个满子范畴。任何满子范畴的包含都是忠实的。
3. $\pi_0 \colon \mathsf{Top} \to \mathsf{Set}$不是忠实的。$[0, 1]$的恒等映射与取值为$0$的常值映射是不同的映射$[0, 1] \to [0, 1]$。该区间只有一个路径连通分量，因此两者都映射到一个一点集的恒等映射。
4. 自由函子$\mathsf{Set} \to \mathsf{Vect}_K$是忠实的，但不是满射的。不同的基的映射会产生不同的线性映射。但对于非空集合$S$，零映射$K^{(S)} \to K^{(S)}$不是像，因为一个集合映射的像会将每个基向量映射到一个基向量。
:::

例题的第一部分有名称，因为许多范畴都具有这样的函子。

::: definition def:fnt-concrete (具体范畴)
一个**具体范畴**是范畴 $\mathcal{C}$ 并附带一个忠实函子 $U \colon \mathcal{C} \to \mathsf{Set}$。
:::

::: lean def:fnt-concrete
:::

在具体范畴中，从$X$到$Y$的态射，通过$U$，是某些从$U(X)$到$U(Y)$的映射。这使第一章中“带结构的集合”这一说法变得精确（@ex:cat-concrete）。每一个小范畴都是具体的，这是由@exr:cat-freyd-outline第二部分的构造得出的。弗雷德证明了指向空间的同伦范畴不是具体的[@freyd1970]。

## 矩阵与向量空间

第一章的$\mathrm{Mat}_K$范畴以$n \ge 0$为对象，以$m \times n$个$K$上的矩阵作为从$n$到$m$（@def:cat-matrices）的态射。矩阵作用于列向量，这种作用是一个进入$\mathsf{Vect}_K$的函子。

::: proposition prop:fnt-mat-vect (矩阵是线性映射)
将$n$映射到$K^n$，并将一个$m \times n$维矩阵$A$映射到从$K^n$到$K^m$的线性映射$x \mapsto Ax$的规则，是一个忠实的满射函子$\mathrm{Mat}_K \to \mathsf{Vect}_K$。
:::

::: proof
单位矩阵对应恒等映射，且 $(BA)x = B(Ax)$，因此该规则是一个函子。一个线性映射 $T \colon K^n \to K^m$ 等于 $x \mapsto Ax$ 当且仅当对应一个矩阵 $A$：即其列向量为 $T(e_1), \dots, T(e_n)$ (A1, @thm:matrix-of-map)，该证明在任意域 $K$ 上成立。因此每个同态集合的映射都是双射。
:::

::: lean prop:fnt-mat-vect
:::

这个函子不是范畴的同构。一个维度为$n$但不是$K^n$的空间，例如次数小于$n$的多项式空间，并非任何对象的像。但是，每一个有限维空间都同构于某个像，第3章表明，这足以使$\mathrm{Mat}_K$与有限维空间等价。

## 计数同态集合

对于有限范畴，定义是针对每一对对象进行检验：收集态射$x \to y$的像，将其数量与态射$x \to y$和$F(x) \to F(y)$的数量进行比较。

::: algorithm alg:fnt-full-faithful (这是一个函子是忠实的吗？它是满射的吗？)
1. 每一对对象$x, y$的$\mathcal{C}$
2. | 让$I$是$F(f)$的$f \colon x \to y$集合
3. | 若两个态射$x \to y$有相同的像，则$F$不是忠实的
4. | 若$I$的元素个数少于$\mathcal{D}(F(x), F(y))$，则$F$不为满。
:::

::: lean alg:fnt-full-faithful
:::

```go file=examples/F6/functors/functors.go region=faithful
for x := 0; x < C.Objects; x++ {
    for y := 0; y < C.Objects; y++ {
        image := map[int]bool{}
        for _, f := range C.Hom(x, y) {
            if image[F.Mor[f]] {
                faithful = false // two morphisms x → y with the same image
            }
            image[F.Mor[f]] = true
        }
        if len(image) < len(D.Hom(F.Ob[x], F.Ob[y])) {
            full = false // a morphism F(x) → F(y) that is not an image
        }
    }
}
```

测验`TestFullFaithful`检验了两个简单情形。从平行对到$\mathsf{2}$的函子，将两个平行箭头都映射为一个箭头$0 \to 1$，是满的且不忠实的。从$\mathsf{2}$到平行对的函子，将箭头映射为两个平行箭头中的一个，是忠实的且不满的。

::: check chk:fnt-full-faithful
1. 兰兰的遗忘函子$\mathsf{Ring} \to \mathsf{Ab}$是忠实的吗？它是满射的吗？
2. 两个预序范畴之间的函子总是忠实的。为什么？
3. 阿贝尔化函子$\mathsf{Grp} \to \mathsf{Ab}$是忠实的吗？
:::
