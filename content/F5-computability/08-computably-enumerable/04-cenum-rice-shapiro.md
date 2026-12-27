---
title: 稻-沙皮罗定理
---

由赖斯定理可知，没有任何非平凡的索引集是可判定的。有些索引集仍然是可枚举的。集合$\{ e : W_e \ne \emptyset \}$就是一个例子：遍历所有对$(x, t)$，寻找$P_e$在$x$上运行$t$步后停止的过程。集合$\{ e : \varphi_e(3) = 5 \}$也是如此。在这两种情况下，$\varphi_e$的有限部分已经表明$e$属于该集合。本节将证明，每一个可枚举的索引集都具有这种形式。

::: definition def:cenum-index-ce (有限函数，递归可枚举类)
*有限函数*是定义域有限的偏函数$\theta \colon \mathbb{N} \rightharpoonup \mathbb{N}$。对偏函数$\theta$和$\psi$，$\theta \subseteq \psi$表示对$\theta$的定义域中的每个$x$，都有$\psi(x) = \theta(x)$。一个单变元偏可计算函数类$\mathcal{C}$是*可枚举的*（c.e.），如果它的索引集$\{ e : \varphi_e \in \mathcal{C} \}$是可枚举的。
:::

::: lean def:cenum-index-ce
:::

::: theorem thm:cenum-rice-shapiro (稻-沙皮罗定理) {lean="none: the proof is long and is left to a later pass"}
设$\mathcal{C}$是可枚举的偏可计算函数类。则对每一个偏可计算函数$\psi$，
$$ \psi \in \mathcal{C} \iff \theta \in \mathcal{C} \text{ for some finite } \theta \subseteq \psi . $$
:::

**赖斯-夏皮罗定理**以 Rice [@rice1956] 和 Shapiro [@shapiro1956] 命名。@fig:cenum-rice-shapiro在一个函数上展示了从左到右的方向。

::: figure fig:cenum-rice-shapiro {fig=f5-cenum-rice-shapiro width=0.9}
函数$\psi(x) = (x^2 + 3) \bmod 7$，其中$x = 0, \dots, 9$，以及取值为$0$的部分函数类$\mathcal{C}$。它的索引集是可枚举的：搜索一个输入和一次输出为$0$的运行。$\psi$中第一个$0$在$x = 2$处，所以定义域为$\{ 0, 1, 2 \}$的有限函数$\theta$（画为实心）已经属于$\mathcal{C}$。
:::

::: proof
设$A = \{ e : \varphi_e \in \mathcal{C} \}$，它是可枚举的。证明的每一半都假设该方向不成立，并构造一个归约$\overline{K} \le_m A$。由@prop:cenum-union可知，这会使$\overline{K}$可枚举，与@prop:cenum-k-ce矛盾。

($\Rightarrow$) 设$\psi \in \mathcal{C}$，并假设没有有限的$\theta \subseteq \psi$属于$\mathcal{C}$。由 s-m-n 定理，存在全可计算的$g$，使得$P_{g(e)}$在$x$上做如下操作：在$e$上运行$P_e$共$x$步。若该运行已停止，就进入死循环；若未停止，就计算$\psi(x)$。若$e \notin K$，则$\varphi_{g(e)} = \psi \in \mathcal{C}$。若$P_e$在$e$上经$t$步后停止，则$\varphi_{g(e)}$就是$\psi$在$x < t$上的取值，在其他输入上无定义。这是一个在$\psi$之下的有限函数，所以它不属于$\mathcal{C}$。因此$e \in \overline{K} \iff g(e) \in A$。

($\Leftarrow$) 设$\theta \subseteq \psi$有限，且$\theta \in \mathcal{C}$，并假设$\psi \notin \mathcal{C}$。由 s-m-n 定理，存在全可计算的$g$，使得$P_{g(e)}$在输入$x$上：若$x$在$\theta$的定义域中，就输出$\theta(x)$；否则在$e$上运行$P_e$，然后计算$\psi(x)$。若$e \in K$，则$\varphi_{g(e)} = \psi \notin \mathcal{C}$，因为$\theta \subseteq \psi$。若$e \notin K$，则$\varphi_{g(e)} = \theta \in \mathcal{C}$。同样有$e \in \overline{K} \iff g(e) \in A$。
:::

该定理将关于整个函数的问题转化为关于有限片段的问题。这些有限片段自身构成一个可枚举集（@exr:cenum-finite-codes）。其最初的应用是负向的。

::: proposition prop:cenum-tot (全定义性、空集与有限性)
$\mathrm{Tot} = \{ e : \varphi_e \text{ is total} \}$、$\overline{\mathrm{Tot}}$、$E = \{ e : W_e = \emptyset \}$和$\mathrm{Fin} = \{ e : W_e \text{ is finite} \}$这些集合都不是可枚举的。
:::

::: proof
恒等函数是全函数，而任何有限函数都不是全函数。所以全函数类不满足从左到右的方向，$\mathrm{Tot}$不是可枚举的。另外三个类都包含空函数，而空函数是每个函数的有限部分。由从右到左的方向，包含空函数的可枚举类就包含所有偏可计算函数。这三个类都不包含所有偏可计算函数，因为恒等函数是全函数且定义域无限。
:::

::: lean prop:cenum-tot
:::

所以$\mathrm{Tot}$既不是可枚举的，也不是余可枚举的。归约$\mathrm{Tot} \le_m K$会使$\mathrm{Tot}$可枚举（@prop:cenum-union），而归约到$\overline{K}$会使它余可枚举。这两种归约都不存在，所以$\mathrm{Tot}$比$K$难，正如第7章所承诺的。@fig:cenum-landscape给出了本章各集合的位置。

::: figure fig:cenum-landscape {fig=f5-cenum-landscape width=0.9}
可枚举集与余可枚举集。它们在可判定集上重叠，例如$\emptyset$和偶数集。$K$和$K_0$是可枚举的，但不是可判定的；它们的补集是余可枚举的，但不是可枚举的。$E$也是如此，它的补集$\{ e : W_e \ne \emptyset \}$是可枚举的。$\mathrm{Tot}$和$\mathrm{Fin}$不属于这两类中的任何一类。
:::

::: check chk:cenum-rice-shapiro
1. 集合$\{ e : 5 \in W_e \}$是可枚举的。哪些有限函数会使一个函数属于它的类？
2. 为什么$\{ e : \varphi_e \text{ is the constant } 0 \}$不是可枚举的？
3. $\mathrm{Fin}$是余可枚举的吗？
:::
