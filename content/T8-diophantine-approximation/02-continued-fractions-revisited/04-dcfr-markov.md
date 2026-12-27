---
title: 马尔可夫方程
---

谱的前三个值具有相同的形式：
$$ \sqrt5 = \sqrt{9 - \tfrac{4}{1^2}}, \qquad \sqrt8 = \sqrt{9 - \tfrac{4}{2^2}}, \qquad \frac{\sqrt{221}}{5} = \sqrt{9 - \tfrac{4}{5^2}} . $$
$1, 2, 5$之后是哪些数？马尔可夫在方程
$$ x^2 + y^2 + z^2 = 3xyz . $$ {#eq:dcfr-markov}

::: definition def:dcfr-markov-number (马尔可夫数)
一个**马尔可夫数**是方程@eq:dcfr-markov的一个正整数解中的一项。
:::

正整数解称为马尔可夫三元组。我们按其各项按$x \leq y \leq z$的顺序写出。方程是对称的，所以这样做不损失一般性。

## 解的树

固定两项，例如$x$和$y$。则$z$是$X^2 - 3xyX + x^2 + y^2$的一个根，另一个根是$3xy - z$。所以每个三元组$(x, y, z)$都有三个邻居：把其中一项换成其二次方程的另一个根。T1用了较小的邻居。我们需要全部三个。

::: theorem thm:dcfr-markov-tree (马尔可夫三元组之树) {lean="none: Mathlib has no Markov equation; an exercise proves the descent step"}
设$x \leq y \leq z$是一个马尔可夫三元组，它既不是$(1, 1, 1)$，也不是$(1, 1, 2)$。

1. 我们有$x < y < z$。把$z$换成$3xy - z$所得的邻居，其最大项为$y$。把$y$换成$3xz - y$、把$x$换成$3yz - x$所得的邻居，最大项分别是这两个数，并且$z < 3xz - y < 3yz - x$。
2. 在互为邻居的两个三元组之间连一条边。那么所有马尔可夫三元组构成一棵树，以$(1, 1, 1)$为根。它的前几个三元组是$(1,1,1)$、$(1,1,2)$、$(1,2,5)$，从$(1, 2, 5)$起，每个三元组恰有两个最大项更大的邻居。
:::

证明的思路是下降。恰有一个邻居的最大项更小，所以每个三元组都有一条向下的路，而且它必定终止于根。

::: proof
由@thm:oly-markov-tree，$x < y < z$，且$(x, y, 3xy - z)$是一个最大项为$y$的三元组。对另外两个邻居，有$3xz - y \geq 3z - y > 2z$和$(3yz - x) - (3xz - y) = (y - x)(3z + 1) > 0$。这证明了第一部分。

第二部分中，三元组中最大的项称为它的高度。三元组$(1, 1, 1)$的三个邻居都是$(1, 1, 2)$，即同一个三元组。三元组$(1, 1, 2)$的邻居是$(1, 1, 1)$，以及两次$(1, 2, 5)$，因为$3\cdot1\cdot2 - 1 = 5$。由第一部分，其他每个三元组恰有一个高度更小的邻居和两个高度更大的邻居。

从任意一个三元组出发，不断走到更小的邻居。高度是正整数而且不断减小，所以这条路必定终止，并且只能终止于$(1, 1, 1)$。所以该图是连通的。假设它有一个环。取环上高度最大的一个三元组。两个不同的邻居高度不会相同，所以它在环上的两个邻居都更低，而且彼此不同。但没有任何三元组有两个更小的邻居。所以没有环，该图是一棵树。
:::

@fig:dcfr-markov-tree展示了树的五个层次。

::: figure fig:dcfr-markov-tree {fig=t8-dcfr-markov-tree width=1.0}
从$(1, 2, 5)$开始的马尔可夫三元组树。一个子节点替换最小的项，另一个子节点替换中间的项。新的最大项用粗体表示。两条较粗的路径分别包含带项$1$的三元组（上方）和带项$2$的三元组（下方）。
:::

两条较粗的路径中，上方路径包含含$1$的三元组：马尔可夫数$1, 2, 5, 13, 34, 89, \dots$是每隔一个的斐波那契数。下方路径包含含$2$的三元组，而$1, 5, 29, 169, 985, \dots$是每隔一个的佩尔数（@exr:dcfr-edges）。

因为每个三元组只出现一次，程序不需要记录已经出现过的三元组列表。最大项在每一步都会增大，所以当某条分支超过界限时，我们可以停止该分支。

```go file=examples/T8/spectrum/spectrum.go region=tree
// Triple is a solution x <= y <= z of x^2 + y^2 + z^2 = 3xyz.
type Triple struct{ X, Y, Z int64 }

// Children returns the two neighbors of t with a larger largest entry. The
// triple t must be (1, 2, 5) or a triple above it in the tree.
func (t Triple) Children() [2]Triple {
    return [2]Triple{
        {t.X, t.Z, 3*t.X*t.Z - t.Y},
        {t.Y, t.Z, 3*t.Y*t.Z - t.X},
    }
}

// Triples returns the triples with largest entry at most bound, each once.
func Triples(bound int64) []Triple {
    var out []Triple
    for _, t := range []Triple{{1, 1, 1}, {1, 1, 2}} {
        if t.Z <= bound {
            out = append(out, t)
        }
    }
    stack := []Triple{{1, 2, 5}}
    for len(stack) > 0 {
        t := stack[len(stack)-1]
        stack = stack[:len(stack)-1]
        if t.Z > bound {
            continue
        }
        c := t.Children()
        out, stack = append(out, t), append(stack, c[0], c[1])
    }
    return out
}
```

::: example ex:dcfr-markov-numbers (不超过1000的马尔可夫数)
程序找出最大项不超过$1000$的$13$个三元组。马尔可夫数为
$$ 1, 2, 5, 13, 29, 34, 89, 169, 194, 233, 433, 610, 985 . $$
对于$m = 1, 2, 5, 13, 29$，$\sqrt{9 - 4/m^2}$的值是$2.2361$、$2.8284$、$2.9732$、$2.9961$、$2.9992$。下一个对应于$m = 34$的值是$2.9994$。
:::

## 马尔可夫定理

::: theorem thm:dcfr-markov (马尔可夫指出) {lean="none: Mathlib has no Lagrange spectrum"}
拉格朗日谱中小于$3$的数恰好是形如$\sqrt{9 - 4/m^2}$的数，其中$m$是马尔可夫数。马尔可夫谱在小于$3$时具有相同的元素。每一个满足$1/k(\xi) < 3$的$\xi$都是二次无理数。
:::

这是**马尔可夫关于谱的定理**。他在两篇研究不定二次型的论文中证明了该定理[@markov1879; @markov1880]。完整证明见@aigner2013第9章。由@prop:dcfr-period可知，周期$2, 2, 1, 1, 1, 1$给出$m = 13$的值，而$2, 2, 2, 2, 1, 1$给出$m = 29$的值。我们只用该定理来描述这幅图。

马尔可夫数有无穷多个，因此小于$3$且趋近于它的值也有无穷多个。在$3$处出现了新情况：不可数多个数满足$1/k(\xi) = 3$（@exr:dcfr-uncountable）。

## 一个未解之题

每个马尔可夫数$m > 2$都是某个三元组的最大项：如果$m$出现在含有更大项的三元组中，就一直向下走，直到它成为最大项。那么，它是否唯一确定这个三元组？对于$m \leq 1000$，列表中有$13$个数和$13$个三元组，所以确实唯一确定。认为这对所有$m$都成立的猜想称为唯一性猜想，Aigner 认为它出自 Frobenius 1913 年的一篇论文[@aigner2013]。截至2026-12-24，该猜想仍未解决。素数幂的情形已经得到证明[@langtan2007]，@exr:dcfr-prime-power给出了一个证明。

::: check chk:dcfr-markov
1. 求$(2, 5, 29)$的三个邻点。
2. 从$(5, 29, 433)$到$(1, 1, 1)$往下走。
3. 把$\sqrt{9 - 4/m^2}$在$m = 5$处的值写成带根号的分数，并与@ex:dcfr-constants比较。
4. 证明不存在循环时，为什么需要保证没有两个相邻的节点高度相同？
:::
