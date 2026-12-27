---
title: 类型作为空间
---

第11.3节的群胚法则在路径意义下成立，而这些路径之间的路径又有自己的法则，位于更高一层。把类型看作空间，项看作点，路径看作路径。那么路径之间的路径就是同伦，如@fig:idty-opening所示，而层级可以无限延续下去。按这种理解，类型就是 ∞-群胚，而第11.4节的群胚模型只保留了第一层。这种理解按路径不再携带信息的层级来区分类型。

::: definition def:idty-contractible (可缩类型、命题与集合)
如果类型$A$有一个类型如下的项，那么称它是一个**可缩类型**：
$$ \mathrm{isContr}(A) = \Sigma c{:}A.\,\Pi x{:}A.\,\mathrm{Id}_A(c, x). $$
如果它有一个类型为$\mathrm{isProp}(A) = \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y)$的项，它就是命题；如果它有一个类型为$\mathrm{isSet}(A) = \Pi x\,y{:}A.\,\mathrm{isProp}(\mathrm{Id}_A(x, y))$的项，它就是集合。
:::

::: lean def:idty-contractible
:::

可收缩类型在路径意义下只有一个点，其中心为$c$，并有从中心到任意点的路径。一个命题在路径意义下至多只有一个点，因此若一个命题有某个点，则它是可收缩的。集合是其等价类型为命题的类型。所以$\mathrm{isSet}(A)$是$A$的UIP，形式为@def:idty-uip。这些是前三个h层次：当每个等价类型$\mathrm{Id}_A(x, y)$具有层次$n$时，$A$具有层次$n + 1$，而可收缩类型具有层次0。@fig:idty-hlevels描绘了这三个层次。根据赫德伯格定理，`Nat`和`Bool`是集合，而群胚模型的宇宙不是。

::: figure fig:idty-hlevels {fig=f7-idty-hlevels width=1.0}
前三个层次。可收缩类型是指一个点，该点到任意其他点都存在路径。命题（例如空类型或单点类型）只要有一个点，就是可收缩的。集合可以有多个点，且在两个点之间至多存在一条路径（在同伦意义下）。超出这三个层次的类型，例如群oids模型中的宇宙，会在一个点处存在两条不同的循环。
:::

空间之间在伦意义下具有逆的函数称为等价。在类型论中，逆必须附带其路径，且这种数据的形式很重要。

::: definition def:idty-equivalence (双可逆映射与等价)
如果函数$f : A \to B$有一个类型如下的项，它就是一个**双可逆映射**：
$$ \mathrm{biinv}(f) = (\Sigma g{:}B \to A.\,\Pi x{:}A.\,\mathrm{Id}(g\,(f\,x), x)) \times (\Sigma h{:}B \to A.\,\Pi y{:}B.\,\mathrm{Id}(f\,(h\,y), y)). $$
等价类型是$A \simeq B = \Sigma f{:}A \to B.\,\mathrm{biinv}(f)$。
:::

::: lean def:idty-equivalence
:::

定义要求一个左逆$g$和一个右逆$h$；二者可能不同。然后对每个$y$都有$g\,y = g\,(f\,(h\,y)) = h\,y$，所以每个逆在路径意义下都是双边逆。一个逆同时满足两个等式给出相同的等价，但其类型一般不是命题。在函数扩展性下，类型$\mathrm{biinv}(f)$是命题，所以等价是$f$连带一个性质、没有额外结构[@hottbook2013，第4章]。恒等映射$A$是等价，具有$g = h = \mathrm{id}$和路径$\mathrm{refl}$。

Lean在Mathlib中有这一概念，即结构`Equiv`，写作`α ≃ β`，其字段为`toFun`、`invFun`、`left_inv`和`right_inv`：一个逆连同两个等式。由于这些等式是`Prop`中的证明，在Lean中选哪种形式都一样。

## 单值公理

两个类型之间的路径给出一个等价。设$\mathrm{Type}$为一个宇宙。对于$A, B : \mathrm{Type}$，定义
$$ \mathrm{idtoeqv} : \mathrm{Id}_{\mathrm{Type}}(A, B) \to A \simeq B $$
由路径归纳：在$\mathrm{refl}_A$处，它给出$A$的等价——恒等映射。在路径意义下，它在$p$处的第一个分量是$\mathrm{transport}^{\lambda X.\,X}(p, \cdot)$，即Lean中写成`cast`的函数。

::: definition def:idty-univalence (单值公理)
宇宙$\mathrm{Type}$的**单值公理**指出，$\mathrm{idtoeqv}$对所有$A, B : \mathrm{Type}$都是等价。它的逆写作$\mathrm{ua} : A \simeq B \to \mathrm{Id}_{\mathrm{Type}}(A, B)$。
:::

::: lean def:idty-univalence
:::

所以单值性指出$\mathrm{Id}_{\mathrm{Type}}(A, B) \simeq (A \simeq B)$：类型之间的路径等同于等价。@fig:idty-univalence画出这两类映射。沃耶沃茨基提出了这一公理，并由此建立了这样一种类型论：其中等价的结构相等，且所有构造都保持等价。

::: figure fig:idty-univalence {fig=f7-idty-univalence width=1.0}
单值公理。左侧是宇宙中从$A$到$B$的路径类型，右侧是等价类型。映射$\mathrm{idtoeqv}$向右，把$\mathrm{refl}_A$映到恒等映射。映射$\mathrm{ua}$向左。两个复合映射在路径意义下都是恒等。图中各点表示$A = B = \mathrm{Bool}$的情形，此时两侧各有两个项。
:::

单值性解决了第11.5节中函数扩展性的问题。

::: theorem thm:idty-ua-funext (单值性蕴含函数扩展性) {lean="none: univalence is false in Lean, so the statement in Lean is empty"}
在带有Π型、Σ型、等价类型以及一个满足单值公理的宇宙$\mathrm{Type}$的Martin-Löf类型论中，对所有满足$A : \mathrm{Type}$和$B : A \to \mathrm{Type}$的函数$f, g : \Pi x{:}A.\,B\,x$，函数扩展性都成立。此证明归功于Voevodsky[@hottbook2013，第4.9节]。
:::

Awodey和Warren给出了这些规则的同伦解释：他们在模型范畴中解释等价类型，其中的路径就是同伦论意义下的路径对象[@awodey2009]。单值公理与这些规则一致。沃耶沃茨基在Kan单纯集上构造了一个含有单值宇宙的模型，由Kapulkin和Lumsdaine整理成文[@kapulkin2021]。其证明使用了带不可达基数的经典集合论。Cohen、Coquand、Huber和Mörtberg提出了一种立方类型论，并在构造性元理论中给出其立方集合模型[@cohen2018]。在该理论中，函数扩展性和单值性都是定理，路径是从区间出发的函数。**同伦类型论**研究的是加了单值性、后来还加了高归纳类型的Martin-Löf类型论，并按本节的方式用同伦来解释它[@hottbook2013]。

## 有限类型的等价

对于有限类型，等价可以列出来。程序包`examples/F7/idty`统计了它们的数量。

::: algorithm alg:idty-equivs (小有限类型的等价)
输入：大小$n$和$m$。输出：双可逆映射$\mathrm{Fin}\,n \to \mathrm{Fin}\,m$，以及双可逆映射的个数和所有映射的个数。

1. 以值的列表形式列出$m^n$个映射$\mathrm{Fin}\,n \to \mathrm{Fin}\,m$。
2. 对每个映射$f$，在$n^m$个映射$g : \mathrm{Fin}\,m \to \mathrm{Fin}\,n$中寻找左逆，要求对每个$i$有$g\,(f\,i) = i$；并寻找右逆，要求对每个$j$有$f\,(g\,j) = j$。
3. 如果$f$同时有左逆和右逆，就保留它。
:::

::: lean alg:idty-equivs
:::

示例`Example_equivs`打印出四个映射$\mathrm{Bool} \to \mathrm{Bool}$，其中`false`为0，`true`为1；然后打印$n, m \le 3$的计数$k/M$：

```text
const false [0 0] left inverse false right inverse false
id          [0 1] left inverse true right inverse true
not         [1 0] left inverse true right inverse true
const true  [1 1] left inverse false right inverse false
n = 0: 1/1 0/1 0/1 0/1
n = 1: 0/0 1/1 0/2 0/3
n = 2: 0/0 0/1 2/4 0/9
n = 3: 0/0 0/1 0/8 6/27
```

计数在对角线上为$n!$，其余位置为0；测试`TestEquivCounts`检查到4。所以$\mathrm{Bool} \simeq \mathrm{Bool}$有两个元素，由单值性，$\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$在路径意义下也有两个元素，正如群胚模型所显示的那样。第11.7节把这一点变成证明：Lean否定了单值性。

::: check chk:idty-homotopy
1. 给出使$\mathrm{Unit}$为可收缩类型的中心及其路径。
2. $\mathrm{idtoeqv}(\mathrm{refl}_{\mathrm{Bool}})$把`true`送到哪里？
:::
