---
title: 莫斯托夫斯基坍缩
---

每一个良序都与一个序数同构（@thm:wo-ordinal-type），因此，传递集上的属于关系是所有良序的一个模型。本节把这一结果从良序推广到良基础关系。每个能通过其前驱区分各点的良基础关系，都与传递集上的属于关系同构。

## 外延关系

传递集上的属于关系$T$具有一条由外延公理推出的性质。对于$x \in T$，$x$在$\in$下的前驱就是$x$的元素，所以$\operatorname{pred}_\in(x) = x$。前驱相同的两个点就是相等的集合。

::: definition def:tfr-extensional (外延关系)
集合$A$上的关系$R$是*外延的*，如果对所有$x, y \in A$，$\operatorname{pred}_R(x) = \operatorname{pred}_R(y)$都蕴涵$x = y$。
:::

::: lean def:tfr-extensional
:::

::: example ex:tfr-extensional-examples (是外延的还是不是？)
1. 传递集上的属于关系是外延的，这由外延公理可得。
2. 良序是外延的。如果$x < y$，那么$x$是$y$的前驱，不是$x$的前驱。
3. 集合$A = \{\emptyset, \{\{\emptyset\}\}\}$上的属于关系不是外延的。它的两个元素在$A$中都没有前驱，因为$\{\emptyset\} \notin A$。集合$A$不是传递的。
4. 集合$\{a, b, c\}$上满足$a \mathrel{R} c$和$b \mathrel{R} c$的关系不是外延的：$a$和$b$都没有前驱。
:::

## 坍缩

::: theorem thm:tfr-mostowski (莫斯托夫斯基坍缩)
设$R$是集合$A$上的良基础关系，并且是外延关系。存在唯一的传递集$T$和唯一的双射$\pi : A \to T$，使得
$$ y \mathrel{R} x \iff \pi(y) \in \pi(x) \quad \text{for all } x, y \in A . $$
它由递归式$\pi(x) = \{\pi(y) : y \mathrel{R} x\}$给出。
:::

::: lean thm:tfr-mostowski
:::

映射$\pi$是$(A, R)$的**莫斯托夫斯基坍缩**，$T$是$R$坍缩到的传递集。@fig:tfr-mostowski对五个点上的一个关系计算了它的坍缩。

::: figure fig:tfr-mostowski {fig=f3-tfr-mostowski width=0.75}
左边：一个外延的良基础关系$R$，当$y \mathrel{R} x$成立时，从$y$指向$x$有箭头。右边用颜色表示：它的坍缩。点$a$没有前驱，对应$0 = \emptyset$。接着$b$对应$\{0\} = 1$，$c$对应$\{1\}$，$d$对应$\{0, 1\} = 2$，$e$对应$\{\{1\}, 2\}$。右边每条箭头都表示$\in$。
:::

::: proof
由@thm:tfr-recursion-wf可知，在$A$上存在唯一的函数$\pi$，满足$\pi(x) = \{\pi(y) : y \mathrel{R} x\}$和$G(x, g) = \operatorname{ran} g$。令$T = \pi[A]$。由替换公理，它是一个集合。

*$T$是传递集。* $\pi(x) \in T$的元素是某个$y \mathrel{R} x$的$\pi(y)$，并且$\pi(y) \in T$。

*$\pi$是到$T$上的满射*，由$T$的定义可得。

*$y \mathrel{R} x$蕴含$\pi(y) \in \pi(x)$*，由$\pi$的定义可得。

证明的其余部分用到$R$是外延的这一点：$\pi$是单射，$\pi(y) \in \pi(x)$蕴含$y \mathrel{R} x$，并且$T$和$\pi$是唯一的。请在@exr:tfr-mostowski-proof中利用@prop:tfr-well-founded-induction证明这些结论。
:::

即使不要求外延性，递归仍然定义$\pi$，$T = \pi[A]$也仍然是传递集。但$\pi$未必是单射。@fig:tfr-non-extensional展示了最小的情况。

::: figure fig:tfr-non-extensional {fig=f3-tfr-non-extensional width=0.62}
一个良基础但非外延的关系。点$a$和$b$的前驱相同，都没有前驱，所以坍缩把两者都送到$\emptyset$，把$c$送到$\{\emptyset\}$。坍缩不是单射：$c$有两个前驱，而$\{\emptyset\}$只有一个元素。
:::

::: example ex:tfr-collapse-well-order (良序的坍缩)
设$(W, <)$是良序。它是良基础的，也是外延的，因此有一个到传递集$T$上的坍缩$\pi$。由于$\pi$是从$(W, <)$到$(T, \in)$的同构，集合$T$由$\in$良序化，所以它是序数：即$W$的序型。这是@thm:wo-ordinal-type的第二个证明，公式$\pi(x) = \{\pi(y) : y < x\}$表明一个点的序数就是它下方所有点的序数组成的集合。
:::

## 计算坍缩

对有限关系来说，坍缩是一个有限计算。像$\pi(x)$是遗传有限集，我们把它存成来自@sec:zfc-hereditarily-finite的阿克曼码：由互不相同的集合组成的集合$\{s_1, \dots, s_k\}$的码是$2^{c(s_1)} + \dots + 2^{c(s_k)}$。程序按秩递增的顺序处理各点，所以处理到$x$时，$x$的前驱的码已经知道。

::: algorithm alg:tfr-collapse (用编码表示莫斯托夫斯基坍缩)
1. 用@alg:tfr-rank计算秩；如果出现环就停止
2. 对每个点$x$，按秩递增的顺序：
3. $\quad$令$c = 0$，即$\emptyset$的码
4. $\quad$对$x$的每个前驱$y$：把$c$的第$c(\pi(y))$位设为 1
5. $\quad$令$c(\pi(x)) = c$
6. 返回这些码；当且仅当它们互不相同时，$R$是外延的
:::

```go file=examples/F3/wf/wf.go region=collapse
for _, x := range order { // increasing rank
    c := new(big.Int) // the code of the empty set
    for _, y := range r.Pred[x] {
        if !pi[y].IsInt64() || pi[y].Int64() >= 1<<24 {
            return nil, ErrTooLarge
        }
        c.SetBit(c, int(pi[y].Int64()), 1) // add the member pi(y)
    }
    pi[x] = c
}
```

同一位设两次没有影响。所以两个像相同的前驱只给出一个元素，如@fig:tfr-non-extensional所示。对于@fig:tfr-mostowski中的关系，码是$0, 1, 2, 3$和$2^2 + 2^3 = 12$。测试会遍历每个码小于$2^{16}$的传递集，取其上的属于关系，并检查坍缩能否还原其各元素的码。$\in$在传递集上的坍缩是恒等映射。测试还会在随机关系上检查：码互不相同当且仅当该关系是外延的。

## 坍缩为何重要

该定理是说，集合上的每个良基础外延关系在同构意义下都是某个传递集上的属于关系。集合论模型的研究正是以这种形式用到它。如果某个模型用良基础外延关系来代替$\in$，就可以把它换成带有真实$\in$的传递集。Mathlib 中没有莫斯托夫斯基坍缩，第 4.7 节说明了它采用什么替代。

::: check chk:tfr-mostowski
1. 集合$\{a, b, c\}$上满足$a \mathrel{R} b$、$a \mathrel{R} c$和$b \mathrel{R} c$的关系是外延的吗？求它的坍缩。
2. 求集合$\{a, b, c, d\}$上满足$a \mathrel{R} b$、$b \mathrel{R} c$和$a \mathrel{R} d$的关系的坍缩。这个坍缩是单射吗？
3. 为什么即使$R$不是外延的，坍缩的像也总是传递集？
:::
