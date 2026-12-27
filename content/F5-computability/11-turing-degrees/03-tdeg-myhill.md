---
title: 迈希尔同构定理
---

两个$1$-等价的集合之间只差数字的重命名，并且这个重命名是可计算的。证明是F2（@thm:dfn-cantor）中的"来回"法，只是用归约代替了序关系。

从 $A$ 到 $B$ 的一个可计算同构是一个可计算的双射 $h \colon \mathbb{N} \to \mathbb{N}$，满足对所有 $x$ 都有 $x \in A \iff h(x) \in B$。它的逆也是可计算的：要找到 $h^{-1}(y)$，只需搜索满足 $h(x) = y$ 的 $x$。

::: theorem thm:tdeg-myhill-isomorphism (迈希尔同构定理) {lean="none: the proof builds the isomorphism by a back and forth construction, and it is long"}
若$A \le_1 B$和$B \le_1 A$，则从$A$到$B$存在一个可计算同构。
:::

::: proof
设$f$是$A$到$B$的一个一一归约，且$g$是$B$到$A$的一个归约。我们为每个域中的$x$构建有限单射映射$h_0 \subseteq h_1 \subseteq \cdots$，满足$x \in A \iff h_k(x) \in B$。令$h_0 = \emptyset$。

*正向* 在第$2n + 1$步，令$x$为不在$h = h_{2n}$定义域内的最小数。置$x_0 = x$和$y_0 = f(x_0)$。当$y_j$在$h$的值域中时，令$x_{j + 1} = h^{-1}(y_j)$和$y_{j + 1} = f(x_{j + 1})$。对每个$j$，都有$x \in A \iff y_j \in B$：当$j = 0$时成立，因为$f$是归约；也由$h$和$f$的性质得到$y_j \in B \iff x_{j + 1} \in A \iff y_{j + 1} \in B$。这些数$x_0, x_1, \dots$互不相同。否则，取最小的$j$，使$x_j = x_i$对某个$i < j$成立。则$i \ge 1$，因为$x_0$不在定义域中而$x_j$在定义域中。所以$y_{i - 1} = h(x_i) = h(x_j) = y_{j - 1}$；又因$f$是单射，$x_{i - 1} = x_{j - 1}$，这与$j$的选择矛盾。$h$的定义域是有限的，所以有某个$y_m$不在值域中。令$h_{2n + 1} = h \cup \{ (x, y_m) \}$。

*回向* 在第$2n + 2$步，对$B$、$A$、$g$和$h^{-1}$做同样的操作，取不在$h_{2n + 1}$值域中的最小数。

设$h$是$h_k$的并集。如同@thm:dfn-cantor，步骤$2n + 1$将$0, \dots, n$置于定义域中，步骤$2n + 2$将$0, \dots, n$置于值域中。因此$h$与$x \in A \iff h(x) \in B$之间是一一对应的关系。它是可计算的：要找到$h(x)$，只需执行至步骤$2x + 1$的操作。
:::

第四步遵循一条链。在围棋中，其过程如下，其中`inv`是$h$的逆运算：

```go file=examples/F5/priority/simple.go region=forth
y := f(x)
chain := []int{y}
for {
    x1, used := inv[y]
    if !used {
        break
    }
    y = f(x1) // h(x1) was the old y; now y = f(x1), and x1 ∈ A ⟺ y ∈ B ⟺ x ∈ A
    chain = append(chain, y)
}
```

设$A$为偶数集，$B$为$3$的倍数集。映射`F`、$f(x) = x + \lfloor x / 2 \rfloor$，以及`G`、$g(y) = 2y$（若$3 \mid y$），$g(y) = 2y + 1$（否则），都是单射归约。@fig:tdeg-back-and-forth展示了`BackForth`的前$10$步。在第$3$步取得值$f(1) = 1$，因为第$2$步匹配了$h(3) = 1$。于是链继续到$f(3) = 4$，并到达$h(1) = 4$。

::: figure fig:tdeg-back-and-forth {fig=f5-tdeg-back-and-forth width=1.0}
偶数（顶部，阴影部分）和$3$的倍数（底部，阴影部分）的`BackForth`的前$10$步。实线表示第四步，虚线表示前一步，每条线标注其步数。步骤$3$遵循链$f(1) = 1 = h(3)$、$f(3) = 4$。
:::

::: proposition prop:tdeg-creative-iso (所有创造性集合都是$K$的复制品。) {lean="none: the proof needs Myhill's theorems, which this library has not stated yet"}
每一个创造性集合都与$K$可计算同构。特别地，这对$K_0$以及$\mathrm{Thm}_T$成立，这些属于@prop:tdeg-theory-creative。
:::

::: proof
设$C$具有创造性。则$K \le_1 C$由@thm:tdeg-myhill-creative得出，且$C \le_1 K$，因为$C$是可枚举的（@exr:rice-k-complete）。应用@thm:tdeg-myhill-isomorphism。
:::

::: check chk:tdeg-myhill
1. 找出一个从偶数集到奇数集的可计算同构。
2. 为什么正向步需要$f$是单射？
3. $\{ 0 \}$和$\{ 0, 1 \}$是否可计算同构？
:::
