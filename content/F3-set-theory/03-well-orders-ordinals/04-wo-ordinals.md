---
title: 冯·诺伊曼序数
---

比较定理将所有良序置于同一条线上，至同构为止。我们希望为这条线上的每一个位置设定一个集合，就像自然数3代表每一个包含三个元素的集合一样。第二章以集合的方式构建了自然数：$0 = \varnothing$，和$n + 1 = n \cup \{n\}$，使得每个自然数都是较小自然数的集合。本节将这一思想推进到$\omega$。

## 传递集

回顾第 2 章：集合$x$是*传递的*，如果$x$的元素的元素都是$x$的元素，即：如果$z \in y$且$y \in x$，那么$z \in x$。换句话说，$y \in x$蕴含$y \subseteq x$。自然数都是传递集合，$\omega$也是。集合$\{\{\varnothing\}\}$不是：$\varnothing$是它的元素$\{\varnothing\}$的元素，却不是它的元素。

“传递”在这个章节中有第二个含义：关系$R$是传递的（@def:transitive），当$x \mathrel{R} y$和$y \mathrel{R} z$推出$x \mathrel{R} z$。这两个含义相吻合。如果$x$是一个元素都是传递集的传递集，那么关系$\in$在$x$上是传递的：如果$u \in v$和$v \in w$满足$w \in x$，则$u \in w$成立，因为$w$是一个传递集。

## 序数

::: definition def:wo-ordinal (序数)
**序数**是一个传递集合$\alpha$，并且被关系$\in$良序，这里取严格意义：关系$\{(x, y) \in \alpha \times \alpha : x \in y\}$是$\alpha$上的良序。我们用小写希腊字母$\alpha, \beta, \gamma, \dots$表示序数，并把$\alpha \in \beta$记作$\alpha < \beta$。
:::

::: lean def:wo-ordinal
:::

这是冯·诺依曼的定义，以后来书籍中的形式呈现。冯·诺依曼1923年的论文从如下原则出发：每一个序数都是其前面所有序数的集合。下一个命题表明，这两种形式是等价的。

::: example ex:wo-ordinal-examples (序数)
1. 空集 $0 = \varnothing$ 是一个序数：它具有传递性，且空关系对其进行了良序。
2. 每一个自然数都是一个序数。例如$3 = \{0, 1, 2\}$是传递的，且$\in$在它上面是$0 \in 1 \in 2$，带有$0 \in 2$。顺序是$0 < 1 < 2$。
3. 自然数集$\omega$是一个序数。它具有传递性，在该集合上，$m \in n$成立当且仅当$m < n$在$\mathbb{N}$的序关系中，根据第二章的研究结果。因此，由良序原理（@thm:well-ordering），$\in$对$\omega$进行了良序化。
4. 集合$\omega + 1 = \omega \cup \{\omega\} = \{0, 1, 2, \dots, \omega\}$是一个序数。它的顺序是$\mathbb{N}$的复制，后面多了一个点$\omega$：即$\mathbb{N} \cup \{\infty\}$的顺序。
5. 集合$\{1\} = \{\{0\}\}$不是序数，因为它不具有传递性。集合$\{0, 2\}$也不具有传递性：$1 \in 2$和$1 \notin \{0, 2\}$。
:::

@fig:wo-von-neumann画出其中第一个，以$\in$为弧。

::: figure fig:wo-von-neumann {fig=f3-wo-von-neumann width=0.95}
序数$0$到$4$和$\omega$。从一个点指向其左侧另一个点的弧表示“是元素”。每个序数都与所有在它之前的序数相连，且仅与它们相连：它就是这些较小序数的集合。
:::

定义中没有说明“$\alpha$中不存在元素$x$满足$x \in x$”这一条。它并不需要这样的说明。关系$\in$在$\alpha$上是一个严格序，因此它在$\alpha$上是无自反的：没有任何$x \in \alpha$满足$x \in x$。此外$\alpha \notin \alpha$，如果$\alpha \in \alpha$，则$\alpha$是$\alpha$中的一个元素$x$，且满足$x \in x$。因此，该定义免费提供了这一基础部分。

## 序数的元素

::: proposition prop:wo-ordinal-elements (序数的要素)
设$\alpha$为一个序数。

1. $\beta$是$\alpha$的一个元素，是一个序数，且$\beta = \alpha_\beta$是$\alpha$在$\beta$之下的段。
2. 若$\beta$是序数且$\beta \cong \alpha$，则$\beta = \alpha$。
:::

::: proof
1. 设$\beta \in \alpha$。由于$\alpha$是传递的，有$\beta \subseteq \alpha$。位于$\beta$下方的初始段是$\alpha_\beta = \{x \in \alpha : x \in \beta\} = \beta \cap \alpha = \beta$。于是$\beta$作为$\alpha$的子集，被$\in$良序。还需验证$\beta$是传递的。设$z \in y$且$y \in \beta$。则$y \in \alpha$，并且$z \in \alpha$，因为$\alpha$是传递的。现在$z \in y$和$y \in \beta$是$\alpha$的元素之间的关系，而$\in$是$\alpha$上的传递关系。所以$z \in \beta$。
2. 设$f : \alpha \to \beta$是一个同构。集合$S = \{x \in \alpha : f(x) \ne x\}$是$\alpha$的子集。若它非空，则令$x$为其最小元素。则对每个$y \in x$，有$f(y) = y$。由于$f$是同构，位于$f(x)$之下的$\beta$的元素是位于$x$之下的$\alpha$元素的像。由第1部分，应用于$\alpha$和$\beta$，
$$ f(x) = \beta_{f(x)} = \{f(y) : y \in x\} = \{y : y \in x\} = x , $$
这是错误的。所以$S$是空集，$f$是恒等式，而$\alpha = \beta$。
:::

::: lean prop:wo-ordinal-elements
:::

第1部分是冯·诺依曼对定义给出的形式：序数是它以下所有序数构成的集合，$\alpha = \{\beta : \beta \in \alpha\}$；而这些序数各自都是它所标记的初始段。第2部分说明，良序的同构类型中至多有一个序数。@sec:wo-order-types表明它恰好有一个。

## 任何两个序数都是可比较的。

::: proposition prop:wo-ordinal-trichotomy (序数是线性有序的。)
对于序数$\alpha$和$\beta$，恰好有一个成立：$\alpha \in \beta$、$\alpha = \beta$或$\beta \in \alpha$。此外，$\alpha \in \beta$成立当且仅当$\alpha \subsetneq \beta$。
:::

::: proof
由@thm:wo-comparison、$\alpha \cong \beta$或$\alpha \cong \beta_\gamma$对某个$\gamma \in \beta$，或由$\alpha_\delta \cong \beta$对某个$\delta \in \alpha$。由@prop:wo-ordinal-elements，$\beta_\gamma = \gamma$是序数，因此在第二种情形下$\alpha = \gamma \in \beta$，由该命题的第2部分。同样地，第一种情形得到$\alpha = \beta$，第三种情形得到$\beta \in \alpha$。至多只有一个成立：$\alpha \in \alpha$为假，且$\alpha \in \beta \in \alpha$由$\alpha$的传递性得出$\alpha \in \alpha$。

若$\alpha \in \beta$，则$\alpha \subseteq \beta$，因为$\beta$是传递的，且$\alpha \ne \beta$。反之，若$\alpha \subsetneq \beta$，则$\alpha = \beta$为假，且$\beta \in \alpha$得出$\beta \in \beta$，因为$\alpha \subseteq \beta$。所以$\alpha \in \beta$。
:::

::: lean prop:wo-ordinal-trichotomy
:::

所以序数上的顺序$<$是$\in$，而$\le$是$\subseteq$。你可以从三种方式读取$\alpha \le \beta$：$\alpha$在$\beta$之前或与之相同，$\alpha$是$\beta$的一部分，良序$\alpha$与$\beta$的初始段或$\beta$同构。

## 序数的集合

::: proposition prop:wo-sup (序数的集合)
1. 每一个非空的序数集合$S$都有一个最小元素，即$\bigcap S$。
2. 一个序数的传递集是一个序数。
3. 对于每一个序数集合$S$，$\bigcup S$是一个序数，且它是$S$的上确界：最小的序数$\gamma$，使得对每个$\alpha \in S$都有$\alpha \le \gamma$。
:::

::: proof
1. 取$\alpha \in S$。若$\alpha \cap S$是空集，则$S$中没有元素位于$\alpha$之下，由@prop:wo-ordinal-trichotomy可知，$\alpha$是$S$的最小元素。否则，$\alpha \cap S$是$\alpha$的非空子集，且它在$\alpha$的序下有最小元素$\beta$。那么$\beta$是$S$的最小元素：若元素$\gamma \in S$满足$\gamma \in \beta$，则它属于$\alpha$，因为$\alpha$具有传递性，所以它位于$\beta$之下的$\alpha \cap S$中。最小元素$\mu$是$S$的每个元素的子集，因此$\mu \subseteq \bigcap S$，且由$\mu \in S$可得$\bigcap S \subseteq \mu$。
2. 设$T$为一个序数的传递集。由@prop:wo-ordinal-trichotomy可知，关系$\in$在$T$上构成一个严格的线性序：它具有不可自反性，由于$T$的每个元素都是传递集，因此具有传递性，且任意两个元素均可比较。由第1部分可知，$T$的每个非空子集都有最小元素。所以$T$是一个序数。
3. 集合$\bigcup S$是由序数构成的，根据@prop:wo-ordinal-elements。它具有传递性：如果$y \in x \in \bigcup S$，则存在$\alpha \in S$使得$x \in \alpha$，且$y \in \alpha$成立，因为$\alpha$是传递的。由第2部分可知，它是序数。每个$\alpha \in S$都包含$\alpha \subseteq \bigcup S$，因此$\alpha \le \bigcup S$成立。若对每个$\alpha \in S$都有$\alpha \le \gamma$，则对每个$\alpha$都有$\alpha \subseteq \gamma$，所以$\bigcup S \subseteq \gamma$，即$\bigcup S \le \gamma$。
:::

::: lean prop:wo-sup
:::

我们记 $\sup S$为 $\bigcup S$，即 $S$的上确界。如果 $S$有最大元素，则 $\sup S$就是该元素。例如 $\sup \{2, 5, 3\} = 2 \cup 5 \cup 3 = 5$。如果没有，则 $\sup S$是一个新的序数：$\sup \{0, 2, 4, 6, \dots\} = \omega$，它不在该集合中。

并集公理（@def:zfc-union）使$\bigcup S$成为一个集合。第3部分需要$S$是集合。接下来的章节将说明它不能被省略：序数不构成一个集合，且“所有序数的上确界”不存在。

::: check chk:wo-ordinals
1. 下列哪些集合是序数：$\{0, 1, 3\}$，$\{0, 1, 2, 3\}$，$\{0, \{0\}, \{\{0\}\}\}$，$\omega \setminus \{0\}$？
2. $\sup \{1, 4\}$、$\sup \omega$和$\sup (\omega + 1)$是什么？
3. 证明：对任意序数$\alpha$和$\beta$，$\alpha \cap \beta$是一个序数，并指出它是哪一个。
:::
