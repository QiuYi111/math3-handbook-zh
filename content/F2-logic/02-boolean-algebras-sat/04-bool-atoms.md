---
title: 原子与有限布尔代数
---

在$\mathcal{P}(X)$中，每个集合都是它的所有单元素子集的并集。本节在有限布尔代数中找到同样的基本单元，并证明有限布尔代数本质上是幂集。

## 原子

::: definition def:bool-atom (原子（atom）)
布尔代数$B$的一个**原子**是满足如下条件的元素$a \neq 0$：若$b \leq a$，则$b = 0$或$b = a$。我们用$\operatorname{At}(B)$表示所有原子组成的集合。
:::

::: lean def:bool-atom
:::

$\mathcal{P}(X)$的原子是满足$x \in X$的集合$\{x\}$，而$\mathbf{2}$的原子是 1。在$\mathcal{L}_V$中，设$V = \{p_1, \dots, p_n\}$，其原子是@thm:bool-normal-form的证明中合取式所在的$2^n$个等价类$[\mu_v]$。每个这样的类恰由$V$上的一个赋值满足，而它下面的公式要么被该赋值满足，要么不被任何赋值满足。@fig:bool-cube画出了$\mathcal{P}(\{a, b, c\})$及其三个原子。

::: figure fig:bool-cube {fig=f2-bool-cube width=0.55}
布尔代数$\mathcal{P}(\{a, b, c\})$画成立方体，$\varnothing$在底部，$\{a, b, c\}$在顶部。边从$A$向上到$A \cup \{x\}$。三个原子$\{a\}$、$\{b\}$和$\{c\}$在第一层，每个元素都是位于它下方的原子的并。
:::

::: lemma lem:bool-atom-split (原子与补集)
设$a$为一个原子，$b$是$B$中的一个元素。则$a \leq b$与$a \leq b'$中恰有一个成立。两个不同的原子$a$和$c$有$a \wedge c = 0$。
:::

::: proof
因为$a \wedge b \leq a$，所以要么$a \wedge b = a$，于是$a \leq b$；要么$a \wedge b = 0$。在第二种情形下，$a = a \wedge (b \vee b') = (a \wedge b) \vee (a \wedge b') = a \wedge b'$，所以$a \leq b'$。这两种情形不能同时成立，否则就有$a \leq b \wedge b' = 0$。对两个原子，$a \wedge c \leq a$，所以$a \wedge c$是$0$或$a$；若它是$a$，则$0 \neq a \leq c$，从而$a = c$。
:::

::: lean lem:bool-atom-split
:::

若$B$是有限布尔代数且$b \neq 0$，则某个原子位于$b$之下：在$b$之下的有限多个非零元素中，取一个下方没有其他非零元素的。

## 有限代数的表示

::: definition def:bool-homomorphism (布尔代数的同态)
**布尔代数的同态**是满足$h(a \vee b) = h(a) \vee h(b)$、$h(a \wedge b) = h(a) \wedge h(b)$、$h(a') = h(a)'$、$h(0) = 0$和$h(1) = 1$的函数$h \colon B \to C$。同构是双射的同态。
:::

::: lean def:bool-homomorphism
:::

根据德摩根定律，一个保持$\wedge$且保持补运算的函数也保持$\vee$，因为$a \vee b = (a' \wedge b')'$。它还保持0和1，因为$0 = a \wedge a'$和$1 = 0'$。

::: theorem thm:bool-finite-representation (有限布尔代数)
设$B$是有限布尔代数，$A = \operatorname{At}(B)$。函数$h(b) = \{a \in A : a \leq b\}$是从$B$到$\mathcal{P}(A)$的同构。因此，$B$有$2^n$个元素，其中$n$是原子的个数。
:::

::: proof
对每个原子$a$，有$a \leq b \wedge c$当且仅当$a \leq b$且$a \leq c$，所以$h(b \wedge c) = h(b) \cap h(c)$。由@lem:bool-atom-split，$h(b') = A \setminus h(b)$。所以$h$是同态。

我们证明每个$b$都是$h(b)$中所有原子的并$c$。$h(b)$的每个原子都在$b$之下，所以$c \leq b$。若$b \wedge c' \neq 0$，则某个原子$a$在$b \wedge c'$之下。于是$a \leq b$，所以$a \in h(b)$和$a \leq c$；又$a \leq c'$。这与@lem:bool-atom-split矛盾。所以$b \wedge c' = 0$，且$b = b \wedge (c \vee c') = b \wedge c$，即$b \leq c$。因此$b = c$，由$h(b) = h(b_1)$得$b = b_1$：$h$是单射。

对每个$S \subseteq A$，令$b$为$S$中所有元素的并。$S$的每个原子都在$b$之下。若某个原子$a \notin S$在$b$之下，则由分配律，$a = a \wedge b$是满足$s \in S$的元素$a \wedge s$的并，而由@lem:bool-atom-split，这些元素都是 0，矛盾。所以$h(b) = S$，并且$h$是满射。
:::

::: lean thm:bool-finite-representation
:::

无限情形则不同。$\mathbb{N}$的有限子集和余有限子集构成一个布尔代数，它的原子是$\{n\}$。同一个映射$h$把它映入$\mathcal{P}(\mathbb{N})$，但不是满射，因为偶数集不在值域中（@exr:bool-finite-cofinite）。而对可数无限集$V$，$\mathcal{L}_V$根本没有原子（@exr:bool-atomless）。

## 自由布尔代数

设$V = \{p_1, \dots, p_n\}$。代数$\mathcal{L}_V$有$2^n$个原子，所以由@thm:bool-finite-representation可知它有$2^{2^n}$个元素。它们对应于@prop:plf-truth-function-count的$2^{2^n}$个布尔函数，并且每个元素是它下方各原子的并，这就是@thm:bool-normal-form的析取范式。所以，正规形定理就是$\mathcal{L}_V$的有限表示定理。

每个真值赋值$v$给出一个同态$\mathcal{L}_V \to \mathbf{2}$，即$[\varphi] \mapsto \overline{v}(\varphi)$。它是良定义的，因为等价公式的赋值相同，并且由真值表可知它保持运算。反过来，同态$g \colon \mathcal{L}_V \to \mathbf{2}$给出赋值$v(p) = g([p])$，并且对公式作归纳可得，对每个$\varphi$都有$g([\varphi]) = \overline{v}(\varphi)$。所以，到$\mathbf{2}$的同态就是真值赋值。一般地，从$V$到布尔代数$C$的每个函数都恰好延拓为一个同态$\mathcal{L}_V \to C$，因此$\mathcal{L}_V$称为$V$上的自由布尔代数。

::: check chk:bool-atoms
1. 一个有限布尔代数可以有多少个元素：6，8，16，24？
2. 把$\{a, c\}$写成$\mathcal{P}(\{a, b, c\})$中各原子的并。
3. 满足“当$a \in A$时$h(A) = 1$”的映射$\mathcal{P}(\{a, b\}) \to \mathbf{2}$是同态吗？
:::
