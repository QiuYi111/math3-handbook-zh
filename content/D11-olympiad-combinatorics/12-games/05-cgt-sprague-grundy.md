---
title: 斯普拉格-格伦迪定理
---

有多个堆的尼姆游戏，是由多个单堆游戏并列组成的。许多游戏都按这种方式拆分。在第6节的凯利斯游戏中，一步可以把一排保龄球瓶分成两排，此后两排就成为彼此独立的游戏。要解决这类游戏，我们需要知道各部分怎样组合。本节说明，每一部分的作用都像一个尼姆堆，而各部分通过尼姆和来组合。

## 游戏的和

::: definition def:cgt-sum (游戏的和)
设$G$和$H$为公平游戏。**游戏的和**$G + H$的一个局面是一对数$(x, y)$，由$G$的一个局面$x$和$H$的一个局面$y$组成。一步选择两个游戏中的一个，并在那里走一步。所以，$(x, y)$的后继局面是形如$(x', y)$的数对（其中$x'$是$x$的后继局面），以及形如$(x, y')$的数对（其中$y'$是$y$的后继局面）。
:::

一个局面$(x, y)$是终局局面，当且仅当$x$和$y$都是终局局面。更多个游戏的和也按同样的方式定义，而$k$堆的尼姆游戏就是$k$个单堆游戏的和。这个和仍然是有限的，因为每一步都会缩短其中某一部分里最长的对局。

$x$和$y$的结果并不决定$(x, y)$的结果。两个尼姆堆，分别有1颗和2颗石子，都是N位置。它们的和仍是N位置，因为从2颗变为1颗会得到两个相等的堆。两个各有2颗石子的堆也是N位置，但它们的和却是P位置。因此，我们对每个部分需要比其P或N标签更细致的信息。

## 格鲁迪值

::: definition def:cgt-mex (最小不出现值)
有限自然数集$S$的 **mex**（最小缺失数）是不属于$S$的最小自然数。记作$\operatorname{mex} S$。
:::

这个名字意为“最小排除值”。例如，$\operatorname{mex} \{0, 1, 3\} = 2$、$\operatorname{mex} \{1, 2\} = 0$和$\operatorname{mex} \emptyset = 0$。mex 由良序原理保证存在，因为不在 $S$ 中的自然数构成一个非空集合。

::: definition def:cgt-grundy (Grundy 值)
设$x$为有限公平游戏的一个位置。$x$的**Grundy值**是
$$ \mathcal{G}(x) = \operatorname{mex} \{ \mathcal{G}(y) : y \text{ an option of } x \} . $$ {#eq:cgt-grundy}
:::

这个定义是递归的，其合理性与@thm:cgt-zermelo中标签的定义相同：$x$的每个选项$y$的最长走法都更短，因此其值会先被定义。终局位置的值为$\operatorname{mex} \emptyset = 0$。@fig:cgt-mex展示了一个由其图给出的游戏，图中每个顶点都标有对应的值。

::: figure fig:cgt-mex {fig=d11-cgt-mex}
一个标记位于一个顶点上，移动是将其沿箭头滑动。每个顶点上的数字是它的Grundy值，即其箭头指向的终点数值的mex。顶部顶点有指向数值3、1和0的箭头，因此它的值为2。阴影顶点的值为0，它们是P位置。
:::

一堆$n$颗石子的尼姆游戏有选项$0, 1, \dots, n - 1$。由归纳法可知其值为$0, 1, \dots, n - 1$，因此这堆石子的值是$n$。在减法游戏中，当规则为$S = \{1, 2\}$时，其值为$0, 1, 2, 0, 1, 2, \dots$，即$n$除以3的余数。

两个事实可直接从mex得出。设$\mathcal{G}(x) = g$。

1. 对于每一个$h < g$，$x$中的某个选项的值为$h$。
2. $x$ 的任何选项都不具有 $g$ 的值。

有些选项的值可能大于$g$。从这个意义上说，值为$g$的位置就像尼姆游戏中一个有$g$颗石子的堆：它可以移到任意更小的堆，而额外的选项并不会改变这一点。值的第一个用途是作为标签。

::: lemma lem:cgt-grundy-zero (值 0 表示 P)
一个位置$x$是P位置，当且仅当$\mathcal{G}(x) = 0$。
:::

::: proof
设$P$为值为0的位置集合。若$\mathcal{G}(x) = 0$，则由事实2可知，没有任何选项的值为0，因此没有移动能从$P$到达$P$。若$\mathcal{G}(x) > 0$，则由事实1可知，存在某个选项的值为0，且有移动可进入$P$。由第1节的论证可知，$P$是P位的集合。
:::

::: lean lem:cgt-grundy-zero
:::

## 定理

::: theorem thm:cgt-sprague-grundy (斯普拉格-格伦迪定理)
对于$G$中的位置$x$和$H$中的位置$y$，
$$ \mathcal{G}(x, y) = \mathcal{G}(x) \oplus \mathcal{G}(y) . $$ {#eq:cgt-sprague-grundy}
:::

::: proof
我们对最长玩法长度之和进行强归纳，从$x$和$y$中取最长玩法的长度之和。每个$(x, y)$的选项的和都更小，因此该公式对其成立。设$a = \mathcal{G}(x)$、$b = \mathcal{G}(y)$和$s = a \oplus b$。我们证明$(x, y)$的每个选项的值都不是$s$，且每个$t < s$都是某个选项的值。则 mex 为$s$。

没有一个选项的值是$s$。取一个选项$(x', y)$。由归纳法可知其值为$\mathcal{G}(x') \oplus b$。由事实2得$\mathcal{G}(x') \ne a$，所以$\mathcal{G}(x') \oplus b \ne a \oplus b$，因为我们能约去$b$。选项$(x, y')$在游戏角色互换后是相同的。

每一项$t < s$均被达到。设$t < s$，且设$u = t \oplus s$。考虑$t$与$s$首次不同的位置。由于$t < s$，$s$在该位为数字1，而$t$在该位为数字0，因此该位是$u$的最高位。由于$s = a \oplus b$在该位为数字1，故$a$与$b$中恰好有一个在该位有数字1；设为$a$。则$a \oplus u < a$成立，如同@thm:cgt-bouton的证明所示。由事实1可知，$x$有一个选项$x'$，满足$\mathcal{G}(x') = a \oplus u$。由归纳法，
$$ \mathcal{G}(x', y) = a \oplus u \oplus b = s \oplus u = t . $$
如果$b$的数字部分不同，同样的论证可得另一种选项$(x, y')$，其值为$t$。
:::

R. P. 斯普拉格于1935年证明了这个定理@sprague1935，P. M. 格伦迪于1939年再次发现了它@grundy1939。借助@lem:cgt-grundy-zero，该定理可以解决所有和游戏：若干个值分别为$g_1, \dots, g_k$的游戏之和是P位置，当且仅当$g_1 \oplus \dots \oplus g_k = 0$。布顿定理就是每一部分都是尼姆堆的情形，此时$\mathcal{G}(n) = n$。

这里就是解释其著名的定理的形式。若两个位置$x$和$x'$（可能属于不同的游戏），满足：对于每一个 impartial 游戏的位置$z$，和$x + z$与$x' + z$具有相同的标签，则称这两个位置等价。根据该定理和@lem:cgt-grundy-zero，$x + z$是P位当且仅当$\mathcal{G}(x) = \mathcal{G}(z)$。因此，位置$x$等价于一个包含$\mathcal{G}(x)$颗石子的Nim堆。每一个有限 impartial 游戏的位置，在所有组合中，都如同一个Nim堆一样表现。

定理还给出了制胜的一步。在总和$s$非零的和局中，选出一个值$g$满足$g \oplus s < g$的部分，把它走到值为$g \oplus s$的选项。由事实1，这样的选项存在。

::: example ex:cgt-sum (两个减法游戏的和)
设$G$为规则$S = \{1, 2\}$的减法游戏，其值为$n \bmod 3$。$H$为规则$S = \{1, 2, 3\}$的减法游戏，其值为$n \bmod 4$。$G + H$中的位置$(x, y)$的值为$(x \bmod 3) \oplus (y \bmod 4)$。它是P位置，当且仅当$x \bmod 3 = y \bmod 4$。例如，$(5, 7)$的值为$2 \oplus 3 = 1$。其中$H$这一部分的值为3，而$3 \oplus 1 = 2 < 3$，因此必胜走法就在$H$中，从7走到6，其值为2。@fig:cgt-sum展示了所有满足$x \le 5$和$y \le 7$的位置的值。
:::

::: figure fig:cgt-sum {fig=d11-cgt-sum}
左图：减法游戏$G$的堆，编号从0到5，每次移动可取1或2颗石子。其下方是减法游戏$H$的堆，编号从0到7，每次移动可取1、2或3颗石子。每堆下方标注其Grundy值，值为0的堆已上色。右图：位置$(x, y)$的$G + H$，其中$x$沿行排列，$y$沿列排列。每个单元格包含两个数值的Nim和。值为0的单元格已上色；它们是该和的P位。
:::

## 计算数值

程序示例/D11/grundy 计算游戏位置$0, 1, \dots, n - 1$的值，其中每个位置$x$的所有选项都是更小的数。若一步移动可将一个位置拆分为若干部分，如同凯勒斯游戏，那么每个选项是一组位置，其值由这些位置值通过@thm:cgt-sprague-grundy求出的尼姆和得到。

::: algorithm alg:cgt-grundy (按顺序计算Grundy值)
1. 对于$x = 0, 1, \dots, n - 1$：
2. $\quad$对$x$的每个选项，即位置列表$y_1, \dots, y_j$，计算$\mathcal{G}(y_1) \oplus \dots \oplus \mathcal{G}(y_j)$
3. $\quad$设$\mathcal{G}(x)$为这些数的mex值
:::

```go file=examples/D11/grundy/grundy.go region=grundy
g := make([]int, n)
for x := 0; x < n; x++ {
    var reach []int
    for _, parts := range options(x) {
        v := 0
        for _, y := range parts {
            v ^= g[y] // the value of a sum is the nim-sum
        }
        reach = append(reach, v)
    }
    g[x] = Mex(reach)
}
return g
```

这些测试在200个随机游戏中检验定理本身。对于每一对位置，它们通过搜索游戏来求解该位置的和，并将标签与两个值的尼姆和进行比较。

::: check chk:cgt-sprague-grundy
1. 计算 $\operatorname{mex} \{0, 2, 3\}$、$\operatorname{mex} \{0, 1, 2\}$ 和 $\operatorname{mex} \{4\}$。
2. 计算减法游戏中堆大小为0到9的Grundy值，其中$S = \{1, 3, 4\}$，并将其与@ex:cgt-one-three-four进行比较。
3. 在@fig:cgt-mex中，从顶点出发的哪些走法是胜利的？
4. 在@ex:cgt-sum中，找出从$(4, 6)$出发的必胜走法。
:::
