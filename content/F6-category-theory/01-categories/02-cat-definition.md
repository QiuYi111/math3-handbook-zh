---
title: 范畴与交换图
---

@sec:cat-opening 发现了四本书的箭头共有的三个事实：箭头可以复合，复合满足结合律，每个对象都有恒等态射。本节把这三个事实作为定义，并用前几本书中的范畴来验证这个定义。

## 定义

::: definition def:cat-category (范畴)
一个**范畴**$\mathcal{C}$由以下数据构成。

1. 一个类$\operatorname{ob} \mathcal{C}$，其元素是$\mathcal{C}$的*对象*。
2. 对任意两个对象$X$和$Y$，一个集合$\mathcal{C}(X, Y)$，其元素是从$X$到$Y$的**态射**。我们记$f \colon X \to Y$为$f \in \mathcal{C}(X, Y)$，并把$X$称为$Y$的*源*，把……称为的*目标*$f$.
3. 对每三个对象 $X$、$Y$ 和 $Z$，有一个*复合*，把 $f \colon X \to Y$ 和 $g \colon Y \to Z$ 映到态射 $g \circ f \colon X \to Z$。
4. 对于每个对象$X$，有一个态射$1_X \colon X \to X$，即$X$的**恒等态射**。

这些数据满足两个公理。

1. 结合律：$h \circ (g \circ f) = (h \circ g) \circ f$ 对所有 $f \colon W \to X$、$g \colon X \to Y$ 和 $h \colon Y \to Z$ 成立。
2. 恒等律：$1_Y \circ f = f$ 和 $f \circ 1_X = f$ 对所有 $f \colon X \to Y$ 成立。

我们还要求不同的对 $(X, Y)$ 对应的集合 $\mathcal{C}(X, Y)$ 互不相交，以便每个态射都有一个源和一个目标。
:::

::: lean def:cat-category
:::

集合 $\mathcal{C}(X, Y)$ 是从 $X$ 到 $Y$ 的**同态集**。许多书写作 $\operatorname{Hom}(X, Y)$，不清楚时用范畴的名称作下标。态射也叫*箭头*，本章的大多数范畴中，它们是某种映射。对象的类可能太大，不能构成集合，例如所有集合的类就是这样。@sec:cat-size 会再回到这个问题。

复合$g \circ f$仅在$f$的目标是$g$的源时定义。它读作“$g$后接$f$”，对于函数而言：先$f$，再$g$。我们还写$gf$表示$g \circ f$。Mathlib采用另一种顺序：它的`f ≫ g`是我们所说的$g \circ f$。

## 交换图

公理是关于态射的等式，而图示最能展现这些等式。一个图示是由点表示对象、箭头表示态射的图画。

::: definition def:cat-commutative-diagram (交换图) {lean="none: this library has only the commutative square, not a commutative diagram of any shape"}
一个范畴中的图是由一些对象及其之间的态射构成的，画成点和箭头。一个**交换图**是这样一个图，其中任意两条起点相同、终点也相同的箭头路径，其复合结果相同。
:::

当图是交换图时，我们说这个图*交换*。包含 $f \colon X \to Y$、$g \colon Y \to Z$ 和 $h \colon X \to Z$ 的三角形交换，当 $h = g \circ f$ 成立。包含 $f \colon A \to B$、$g \colon B \to D$、$u \colon A \to C$ 和 $v \colon C \to D$ 的正方形交换，当 $g \circ f = v \circ u$ 成立。在对象处的长度为零的路径就是恒等态射，所以在交换图中，回路 $e \colon X \to X$ 必须是 $1_X$，除非我们声明排除该回路。

@fig:cat-axioms 用交换图画出这两条公理。左图中，从 $W$ 到 $Z$ 经由两种复合的两条路径，就是结合律的两边。这条公理说整个图交换。右图中，每个三角形的一边都是恒等态射。

::: figure fig:cat-axioms {fig=f6-cat-axioms width=0.95}
用交换图表示范畴的公理。左图：结合律，$h \circ (g \circ f) = (h \circ g) \circ f$；两条弯折的箭头是 $g \circ f$ 和 $h \circ g$，长箭头是它们的共同值。右图：恒等律 $1_Y \circ f = f$ 和 $f \circ 1_X = f$。程序对两个和三个元素的集合之间的所有函数都验证了这两条法则。
:::

结合律有一个好处：$n$ 个态射的复合不需要加括号。证明与群中 $n$ 个元素相乘的证明（A3）是同一个归纳，因为它只用到结合律。因此我们写作 $h \circ g \circ f$ 和 $f_n \circ \dots \circ f_1$。

## 前几本书中的范畴

下列每一项都是一种范畴。在每一种范畴中，复合运算为函数的复合，恒等元素为恒等函数。两个公理则因为对函数成立（F1）而成立。需要证明的只是：两个态射的复合仍是态射，且恒等函数是态射。

::: example ex:cat-concrete (具有结构的集合的范畴)
1. $\mathsf{Set}$：对象都是集合，从 $X$ 到 $Y$ 的态射是函数 $X \to Y$。
2. $\mathsf{Grp}$：群与群同态。同态的复合仍是同态，因为$g(f(ab)) = g(f(a) f(b)) = g(f(a)) g(f(b))$。
3. $\mathsf{Ab}$：阿贝尔群与群同态。
4. $\mathsf{Ring}$：带有 $1$ 的环及环同态，环同态把 $1$ 映到 $1$（A4）。$\mathsf{CRing}$：交换环及环同态。
5. $\mathsf{Vect}_K$：域 $K$ 上的向量空间及 $K$-线性映射（A1）。更一般地，$\mathsf{Mod}_R$：环 $R$ 上的模及模同态（A4）。
6. $\mathsf{Top}$：拓扑空间与连续映射。连续映射的复合仍是连续的，因为 $(g \circ f)^{-1}(U) = f^{-1}(g^{-1}(U))$ (G1)。
7. $\mathsf{Pos}$：偏序集及单调映射，即满足“当 $x \le y$ 时，有 $f(x) \le f(y)$”的映射 $f$。
8. $\mathsf{Mon}$：幺半群及幺半群同态，它们保持乘积，并把 $1$ 映到 $1$。
:::

@def:cat-category 中的互不相交条件隐藏着一个小问题。在 $\mathsf{Set}$ 中，从 $\mathbb{Z}$ 到 $\mathbb{Z}$ 的函数 $x \mapsto x^2$ 与从 $\mathbb{Z}$ 到 $\mathbb{N}$ 的函数 $x \mapsto x^2$ 取值相同。但它们是不同的态射，因为目标不同。所以 $\mathsf{Set}$ 中的一个态射是一个函数连同它的目标。F1 已经规定目标是一个函数的一部分，所以实际上没有变化。

::: pitfall pit:cat-same-underlying (同一个映射可以是两个态射)
态射带着它的源和目标；在具有结构的集合的范畴中，它还带着该结构。实数 $\mathbb{R}$ 的恒等函数是 $\mathsf{Top}$ 中从带有通常拓扑的 $\mathbb{R}$ 到带有平凡拓扑的 $\mathbb{R}$ 的态射。它与恒等态射 $1_{\mathbb{R}}$ 是不同的态射，并且在 $\mathsf{Top}$ 中没有逆，因为返回的恒等函数不连续。
:::

一个对象的恒等态射由公理唯一确定，所以第 4 项中的数据并不是真正的选择。

::: proposition prop:cat-identity-unique (恒等态射唯一)
设$X$是某范畴中的一个对象。若$e \colon X \to X$和$e' \colon X \to X$都满足恒等法则，则$e = e'$。
:::

::: proof
将两个式子合起来：$e' \circ e = e$，因为$e'$是恒等式；且$e' \circ e = e'$，因为$e$是恒等式。所以$e = e'$。
:::

::: lean prop:cat-identity-unique
:::

这就是群只有一个单位元的证明，而且只用到箭头。它是本书中第一个在所有范畴中都成立的证明。

## 用机器检验公理

有限范畴可以用表格表示。给对象编号$0, \dots, n - 1$，给态射编号$0, \dots, m - 1$。把源、目标和恒等态射存成列表，把复合存成一张$m \times m$表，两端不匹配的地方留空。包`fincat`以这种方式存储范畴，并逐一检查所有情形来验证公理。

::: algorithm alg:cat-check (检查有限范畴的公理)
1. 检查每个源和目标都是对象，并且$x$的恒等态射从$x$指向$x$
2. 每一对态射$(g, f)$
3. | 检查$g \circ f$有定义当且仅当$f$的目标是$g$的源
4. | 若有定义，检查$g \circ f$是否从$f$的源指向$g$的目标
5. 对每个态射$f \colon x \to y$，检查$1_y \circ f = f$和$f \circ 1_x = f$
6. 对于每一个可组合的三元组$(h, g, f)$，检查$h \circ (g \circ f) = (h \circ g) \circ f$
:::

::: lean alg:cat-check
:::

```go file=examples/F6/fincat/fincat.go region=check
for _, f := range append(append([]int{}, c.Src...), c.Tgt...) {
    if f < 0 || f >= c.Objects {
        return errors.New("fincat: a morphism has no object as its source or target")
    }
}
for x, i := range c.Id { // the identity of x goes from x to x
    if c.Src[i] != x || c.Tgt[i] != x {
        return fmt.Errorf("fincat: the identity of %d does not go from %d to %d", x, x, x)
    }
}
for g := 0; g < m; g++ { // composites exist exactly for matching ends
    for f := 0; f < m; f++ {
        h := c.Comp[g][f]
        if c.Tgt[f] != c.Src[g] {
            if h != None {
                return fmt.Errorf("fincat: %s ∘ %s is defined, but the ends do not match", c.Name(g), c.Name(f))
            }
            continue
        }
        if h < 0 || h >= m || c.Src[h] != c.Src[f] || c.Tgt[h] != c.Tgt[g] {
            return fmt.Errorf("fincat: %s ∘ %s has the wrong source or target", c.Name(g), c.Name(f))
        }
    }
}
for f := 0; f < m; f++ { // identity laws
    if c.Comp[c.Id[c.Tgt[f]]][f] != f || c.Comp[f][c.Id[c.Src[f]]] != f {
        return fmt.Errorf("fincat: an identity law fails at %s", c.Name(f))
    }
}
for h := 0; h < m; h++ { // associativity: h ∘ (g ∘ f) = (h ∘ g) ∘ f
    for g := 0; g < m; g++ {
        if c.Tgt[g] != c.Src[h] {
            continue
        }
        for f := 0; f < m; f++ {
            if c.Tgt[f] != c.Src[g] {
                continue
            }
            if c.Comp[h][c.Comp[g][f]] != c.Comp[c.Comp[h][g]][f] {
                return fmt.Errorf("fincat: associativity fails at %s, %s, %s", c.Name(h), c.Name(g), c.Name(f))
            }
        }
    }
}
```

有$m$个态射时，最后一步最多做$m^3$次检验，对下一节的小范畴来说很快。程序报告第一处失败。测试`TestNotACategory`给它两张有错的表。第一张表中，关系$0 \le 1 \le 2$缺少$0 \le 2$，所以少了一个复合。第二张表中，$1_1 \circ u$被设为$v$，检查报告身份律在$u$处失效。

::: check chk:cat-definition
1. 在$\mathsf{Grp}$中，$\mathbb{Z}/3$的恒等态射是什么？为什么它是同态？
2. 一个三角形在其第三边上标有$f \colon X \to Y$、$g \colon Y \to X$和$1_X$。在什么情况下它会交换？
3. 从$\mathbb{R}$到$\{0\}$的常值映射，以及从$\mathbb{R}$到$\{0, 1\}$且取值为$0$的常值映射：它们是$\mathsf{Set}$中的同一个态射吗？
:::
