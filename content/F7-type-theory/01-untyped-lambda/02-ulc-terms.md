---
title: 纯λ项
---

本节定义项，把它们画成树，并定义其中的自由变量和约束变量。最后给出一个约定：只在约束变量名字上不同的两个项视为相等。

## 项与树

::: definition def:ulc-term (纯λ项)
固定一个无限变量集合 $x, y, z, x', y', \dots$。**纯λ项**由下列规则定义：

1. 每个变量$x$都是一个纯λ项；
2. 如果$M$和$N$是纯 λ-项，那么应用$(M N)$也是纯 λ-项；
3. 如果$x$是变量，且$M$是纯λ项，则抽象$(\lambda x.M)$是一个。

没有其他纯λ项。在本章中，“项”指纯λ项。
:::

::: lean def:ulc-term
:::

有三条约定可以省略括号。最外层的括号省略。应用向左结合，所以$M N P$是$((M N) P)$。$\lambda$的主体尽可能向右延伸，所以$\lambda x.M N$是$\lambda x.(M N)$，而不是$(\lambda x.M) N$。我们还可以把$\lambda x.\lambda y.M$写成$\lambda x y.M$。例如，$\lambda x.x(\lambda y.yx)z$是$(\lambda x.((x (\lambda y.(y x))) z))$。

项是一棵树。变量是叶子。应用是带两个子节点的节点，左孩子是函数，右孩子是参数。抽象$\lambda x.M$是带一个子节点的节点，它的孩子是体$M$。@fig:ulc-tree画出了$\lambda x.x(\lambda y.yx)z$的树。由于项是按规则构造的，我们对这些规则作归纳，来证明关于所有项的命题；又对规则作递归，来定义项上的函数（递归定义）。项的小大是它的树中节点的个数。变量的大小是$1$，项$M N$的大小是$1$加上$M$和$N$的大小，而$\lambda x.M$的大小是$1$加上$M$的大小。@fig:ulc-tree的项大小为$9$。

::: figure fig:ulc-tree {fig=f7-ulc-tree width=0.8}
$\lambda x.x(\lambda y.yx)z$的树状结构。一个应用节点@左侧为函数，右侧为参数。每处绑定的变量均用虚线弧连接至其绑定的$\lambda$，即其上方最近同名的$\lambda$。变量$z$以第二种颜色表示，是自由变量。
:::

## 自由变量与绑定变量

项中$x$的一次出现，如果位于树中它上方某个$\lambda x$的体内，就是被约束的，否则是自由的。约束它的$\lambda x$是它上方最近的那个。这就是 F1 中对于新约束符的约束变量，以及 F2 中的自由出现。

::: definition def:ulc-free-variables (自由变量)
项$M$的自由变量集合$\operatorname{FV}(M)$按$M$递归定义如下：
$$ \operatorname{FV}(x) = \{ x \}, \qquad \operatorname{FV}(M N) = \operatorname{FV}(M) \cup \operatorname{FV}(N), \qquad \operatorname{FV}(\lambda x.M) = \operatorname{FV}(M) \setminus \{ x \}. $$
如果$\operatorname{FV}(M) = \varnothing$，项$M$就是闭的。
:::

::: lean def:ulc-free-variables
:::

在@fig:ulc-tree的项中，$\operatorname{FV}(\lambda y.yx) = \{ x \}$，$\operatorname{FV}(\lambda x.x(\lambda y.yx)z) = \{ z \}$。一个变量可以在同一个项中既自由出现又被约束：在$x(\lambda x.x)$中，第一个$x$是自由的，第二个是被约束的。

## 重命名绑定变量

$\lambda x.x$和$\lambda y.y$是不同的树，但都表示恒等函数，就像$\int_0^1 t^2 \, dt$和$\int_0^1 s^2 \, ds$是同一个数一样。当新名字不在体内出现时，重命名约束变量是安全的。我们写$M\{y/x\}$表示把$M$中每个自由出现的$x$替换成$y$；这只是很普通地把一个变量换成另一个，不涉及重命名。

::: definition def:ulc-alpha (α-等价)
关系$M =_\alpha N$按$M$的大小递归定义：

1. 对每个变量$x$，$x =_\alpha x$；
2. 如果$M =_\alpha M'$且$N =_\alpha N'$，那么$M N =_\alpha M' N'$；
3. 如果对某个既不在$M$中也不在$N$中出现的变量$z$有$M\{z/x\} =_\alpha N\{z/y\}$，那么$\lambda x.M =_\alpha \lambda y.N$。

如果$M =_\alpha N$，则这两个项是 α-等价的。
:::

::: lean def:ulc-alpha
:::

第 3 条先把两个约束变量都重命名为一个新变量$z$，再比较它们的体；重命名后的体比抽象小，所以递归会结束。因此$\lambda x.x =_\alpha \lambda y.y$，并且$\lambda x.\lambda y.x y =_\alpha \lambda y.\lambda x.y x$：先重命名为$z$，再重命名为$w$，两边都变成$z w$。但$\lambda x.x y \neq_\alpha \lambda y.y y$，因为重命名后的体$z y$和$z z$不同。在第 3 条中，选哪个$z$并不重要：如果体对某一个新变量一致，那么由对大小的归纳可知，体对两个项中都不出现的每个变量都一致。

::: proposition prop:ulc-alpha (α-等价的性质)
1. 关系$=_\alpha$是一个等价关系。
2. 如果 $M =_\alpha N$，那么 $\operatorname{FV}(M) = \operatorname{FV}(N)$。
3. 对每个项$M$和每个有限变量集合$X$，都有一个项$N =_\alpha M$，它的约束变量彼此不同，也与$X$中的变量不同。
:::

::: proof
1. 自反性和对称性由对大小的归纳得出，因为第 1 到第 3 条是对称的。对于传递性，设$M =_\alpha N$且$N =_\alpha P$，并对$M$的大小作归纳。在第 3 条中，取三个项中都不出现的一个变量$z$；它对两对都适用，因为选择无关紧要，归纳假设就把重命名后的体接了起来。
2. 对$M$的大小作归纳。在第 3 条中，$\operatorname{FV}(\lambda x.M) = \operatorname{FV}(M\{z/x\}) \setminus \{ z \}$，因为$z$不在$M$中，对$\lambda y.N$也是一样；由归纳假设得$\operatorname{FV}(M\{z/x\}) = \operatorname{FV}(N\{z/y\})$。
3. 首先，如果$A =_\alpha B$，且变量$v$既不在$A$中也不在$B$中，那么对每个变量$u$有$A\{v/u\} =_\alpha B\{v/u\}$。这个证明对$A$的大小作归纳，在第 3 条中取一个与$u$和$v$都不同的新变量。现在对$M$的大小作归纳。变量没有约束变量。如果$M = P Q$，由归纳假设得关于集合$X$的$P' =_\alpha P$，然后得到关于$X$的$Q' =_\alpha Q$，其中加入了$P'$的变量，再由第 2 条得$P' Q' =_\alpha P Q$。如果$M = \lambda x.P$，取一个既不在$M$中也不在$X$中的变量$z$；这样的变量是有的，因为变量集合是无限的。项$P\{z/x\}$的大小与$P$一样，所以由归纳假设得$P' =_\alpha P\{z/x\}$，它的约束变量彼此不同，也与$X \cup \{ z \}$不同。然后由第 3 条得$\lambda z.P' =_\alpha \lambda x.P$：对于两个项中都不出现的变量$w$，本部分开头的事实给出$P'\{w/z\} =_\alpha P\{z/x\}\{w/z\} = P\{w/x\}$。
:::

::: lean prop:ulc-alpha
:::

从现在起，我们把 α-等价的项视为相等，并把$M =_\alpha N$写成$M = N$。对于@prop:ulc-alpha的第 3 部分，我们也遵循 Barendregt [@barendregt1984, 第 2.1 节] 的约定。在涉及有限多个项的证明或定义中，这些项的约束变量要选得彼此不同，也与自由变量不同。下面的每个定义在 α-等价的项上都给出 α-等价的结果，所以这个约定是安全的；@sec:ulc-de-bruijn用把 α-等价的项视为同一个的记号，把这一点说精确了。

Lean 也以同样的方式处理约束名字。它的项只把约束变量的名字保留为打印提示（@sec:ulc-de-bruijn），所以约束名字不同的两个函数是同一个项，`rfl`能证明它们相等。

```lean
example : (fun x : Nat => x) = (fun y : Nat => y) := rfl
example : (fun (f : Nat → Nat) (x : Nat) => f x) = (fun (g : Nat → Nat) (y : Nat) => g y) := rfl
```

Lean 接受这两行，不给出任何消息。

::: check chk:ulc-terms
1. 在$\lambda x y.x y x$中加入所有括号，并给出它的大小。
2. 求 $\operatorname{FV}(\lambda x.x y(\lambda y.y z))$。
3. $\lambda x.x y$与$\lambda y.y x$是α等价的吗？$\lambda x.\lambda y.y$与$\lambda y.\lambda y.y$是吗？
:::
