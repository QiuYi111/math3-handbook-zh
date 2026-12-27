---
title: 良基关系
---

超限归纳法的证明要寻找最小反例。最小元素需要线性序，但证明只需要一个下方没有反例的反例。这就是极小元素，它对任何关系都有意义。

## 定义

设$R$是集合$A$上的关系，即$R \subseteq A \times A$，并记$y \mathrel{R} x$为$(y, x) \in R$。$x \in A$的*前驱*是满足$y \mathrel{R} x$的$y \in A$，我们用$\operatorname{pred}_R(x)$表示这些前驱组成的集合。集合$X \subseteq A$中的元素$m$在$X$中是*$R$-极小元*，如果不存在满足$y \mathrel{R} m$的$y \in X$。

::: definition def:tfr-well-founded (良基关系)
集合$A$上的关系$R$是**良基的**，如果$A$的每个非空子集$X$都有一个$R$-极小元。
:::

::: lean def:tfr-well-founded
:::

良序是良基的，因为最小元素是极小元素。但良基关系不必是序关系。它不必传递，两点也不必可比较。

::: example ex:tfr-wf-examples (是否是良基的？)
1. $\omega$上的关系$<$是良基的，每个良序也是如此。
2. $\mathbb{Z}$上的关系$<$不是良基的：$\mathbb{Z}$没有极小元。
3. 在正整数上，当$y$整除$x$且$y \ne x$时，规定$y \mathrel{R} x$。这个关系是良基的：在非空集合$X$中，通常顺序下的最小数是$R$-极小元。它不是线性的，因为$2$和$3$不可比较。
4. $\mathcal{P}(\omega)$上的真包含关系不是良基的。集合$X_n = \{k \in \omega : k \ge n\}$构成一个没有极小元的集合，因为$X_{n+1} \subsetneq X_n$。
5. 含有自环的关系$x \mathrel{R} x$不是良基的：集合$\{x\}$没有极小元。含有循环的关系$x_0 \mathrel{R} x_1 \mathrel{R} \dots \mathrel{R} x_k \mathrel{R} x_0$也不是良基的。
:::

如果$R$是良基的，则不存在$A$中的序列$x_0, x_1, x_2, \dots$，使对每个$n$都有$x_{n+1} \mathrel{R} x_n$：它的各项组成的集合将没有极小元。这样的序列叫无限递减序列。反过来也成立，但它的证明要一个接一个地做无穷多次选择。第七章把这一原理称为依赖选择公理，@exr:tfr-descending用到了它。

## 关于良基关系的归纳法

::: proposition prop:tfr-well-founded-induction (良基归纳法)
设$R$是集合$A$上的良基关系，且设$X \subseteq A$。假设对每个$x \in A$，若$\operatorname{pred}_R(x) \subseteq X$则$x \in X$。则$X = A$。
:::

::: lean prop:tfr-well-founded-induction
:::

证明就是@thm:tfr-induction第1部分的证明，只是把最小元素换成了极小元素。你在@exr:tfr-wf-induction-proof中把它写出来。每个良序都是良基关系，而对良序而言$\operatorname{pred}_<(a) = W_a$，所以该命题包含@thm:tfr-induction的第1部分。

## 属于关系是良基的

基础公理（@def:zfc-foundation）说，每个非空集合$x$都有一个元素$y$满足$y \cap x = \emptyset$。这样的$y$是$x$的一个$\in$-极小元。所以基础公理说，$\in$在每个集合上都是良基的。该公理讲的是集合。下一个命题给出了关于类的同样结论。

::: proposition prop:tfr-epsilon-well-founded (属于关系是良基的)
1. 对每个集合$A$，$A$上的关系$\in$都是良基的。
2. 每个非空类$C$都有一个$\in$-极小元：某个$m \in C$满足$m \cap C = \emptyset$。
:::

::: proof
1. 设$X \subseteq A$非空。由基础公理，存在$m \in X$满足$m \cap X = \emptyset$，这个$m$在$X$中是$\in$-极小元。
2. 取$x \in C$。若$x \cap C = \emptyset$，则$x$是$\in$-极小元。否则，我们需要一个包含$x$作为子集的传递集。由$\omega$（@thm:zrel-recursion）上的递归定理，存在序列满足$T_0 = x$和$T_{n+1} = \bigcup T_n$。由替换公理和并集公理，$T = \bigcup_{n \in \omega} T_n$是集合。它是传递的：若$u \in v \in T_n$，则$u \in T_{n+1}$。现在由分离公理，$T \cap C$是集合；它非空，因为它包含$x \cap C$。由基础公理，存在$m \in T \cap C$满足$m \cap (T \cap C) = \emptyset$。因为$T$是传递的，$m$的每个元素都在$T$中。所以$m \cap C = \emptyset$。
:::

::: lean prop:tfr-epsilon-well-founded
:::

证明中的集合$T$是$x$的传递闭包，即包含$x$作为子集的最小传递集合。第10章将研究它，并证明在整个宇宙上对$\in$进行归纳与递归。本章只用第1部分就够了。

## 有限关系的秩

设$R$是有限集$A$上的良基关系。$x \in A$的*秩*是满足下面条件的数
$$ \operatorname{rk}_R(x) = \max \{\operatorname{rk}_R(y) + 1 : y \mathrel{R} x\} , $$
：当$x$没有前驱时，$\operatorname{rk}_R(x) = 0$成立。该定义用前驱的秩来确定$x$的秩，因此是关于$R$的递归。第4.3节证明，这样的递归有且只有一个解。@fig:tfr-well-founded画出了一个关系及其秩。

::: figure fig:tfr-well-founded {fig=f3-tfr-well-founded width=0.6}
一个有六个点的良基关系。当$y \mathrel{R} x$成立时，有一条从$y$指向$x$的箭头。每个点都位于其秩对应的高度上。点$a$和$b$没有前驱。点$f$的秩是$3$，从它出发的最长下降链用颜色表示，为$f, e, c, a$。
:::

由$R$上的归纳法可知，$x$的秩等于最长链$x = x_0, x_1, \dots, x_k$的长度，其中对每个$i$都有$x_{i+1} \mathrel{R} x_i$。这样一条从$x$出发的链先到达一个前驱$y$，然后作为从$y$出发的链继续。因此它的最大长度是$\max\{\text{length from } y + 1\}$，与递归式相同。有限关系是良基的，当且仅当它没有环（@exr:tfr-which-well-founded）。下面的程序按这个递归运行：它先访问$x$的各前驱，再访问$x$；当它回到一个尚未完成的点时，就发现了一个环。

::: algorithm alg:tfr-rank (有限关系的秩)
1. 标记所有点为未访问
2. 访问$x$：如果$x$已完成，就停止；如果$x$正在进行，就报告有环
3. 把$x$标记为正在进行，并设$r(x) = 0$
4. 对$x$的每个前驱$y$：访问$y$，然后设$r(x) = \max(r(x), r(y) + 1)$
5. 把$x$标记为完成
6. 访问每个点，并返回 $r$
:::

```go file=examples/F3/wf/wf.go region=rank
visit = func(x int) error {
    switch state[x] {
    case done:
        return nil
    case busy: // x is below itself: a cycle
        return ErrNotWellFounded
    }
    state[x] = busy
    rank[x] = 0 // the supremum of the empty set
    for _, y := range r.Pred[x] {
        if err := visit(y); err != nil { // first the values below x
            return err
        }
        if rank[y]+1 > rank[x] {
            rank[x] = rank[y] + 1 // rank(x) = sup{rank(y) + 1 : y R x}
        }
    }
    state[x] = done
    return nil
}
```

这些测试在300个随机无环关系上，把秩，与通过尝试所有链得到的最长链作比较。它们还检查：带自环或有环的关系会使程序报错。

::: check chk:tfr-well-founded
1. $\omega$上的关系$y \mathrel{R} x \iff y = x + 1$是良基的吗？$y \mathrel{R} x \iff x = y + 1$呢？
2. 给出$\{0, 1, 2, 3\}$上满足$0 \mathrel{R} 1$、$0 \mathrel{R} 2$、$1 \mathrel{R} 3$和$2 \mathrel{R} 3$的关系中各点的秩。
3. 设$A$是一个传递集。证明$\operatorname{pred}_\in(x) = x$对每个$x \in A$成立。
:::
