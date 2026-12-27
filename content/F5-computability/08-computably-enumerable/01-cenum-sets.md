---
title: 可计算可枚举集
---

一个程序在集合的成员上停机、在其余数字上永远运行，它能在有限时间内确认每个成员。交错能让这样的程序变成一个列表（@prop:halt-dovetail）。本节以程序的定义域作为定义，并说明其他自然的定义给出同样的集合。

::: definition def:cenum-ce (可计算可枚举集)
若对某个$e$有$A = W_e$，集合$A \subseteq \mathbb{N}$就是**可枚举集**，简称c.e.集；也就是说，$A$是单变量部分可计算函数的定义域。若集合$A \subseteq \mathbb{N}^k$是$k$元部分可计算函数的定义域，则它是c.e.的。
:::

::: lean def:cenum-ce
:::

旧书称“递归可枚举”，简称r.e.。F2用“可列举集”指程序能列出的集合，@thm:cenum-equivalent-forms表明这与上面的概念相同。按定义，$W_0, W_1, W_2, \dots$是所有c.e.集的列表，每个集合会出现多次。程序$P_e$在$W_e = A$时，对$A$的成员回答“是”，对其他元素不回答。

每个可判定集都是c.e.的。若程序计算指示函数$\chi_A$，将其改为：当答案为$0$时循环。新程序恰在$A$上停机。Mathlib把c.e.谓词称为`REPred`。

::: theorem thm:cenum-equivalent-forms (定义的四种形式)
对于一个集合$A \subseteq \mathbb{N}$，下列条件等价。

1. $A$是某个部分可计算函数的定义域。
2. $A$是某个部分可计算函数的值域。
3. 要么$A = \emptyset$，要么$A$是某个全可计算函数的值域。
4. 存在可判定关系$R \subseteq \mathbb{N}^2$，使$A = \{ x : \exists y \, R(x, y) \}$。
:::

::: lean thm:cenum-equivalent-forms
:::

形式3是打印机器：依次打印$f(0), f(1), f(2), \dots$的程序，恰好打印出$A$的全部成员。它可按任意顺序打印，也可重复打印。形式4是说，每个成员都有一个见证者$y$，程序可以检验它。

::: proof
我们证明$1 \Rightarrow 4 \Rightarrow 3 \Rightarrow 2 \Rightarrow 1$，具体是沿@fig:cenum-forms的平方进行。

（$1 \Rightarrow 4$）设 $A = W_e$。由 @exr:murec-graph可知，$x \in W_e$当且仅当 $\exists s \, T(e, x, s)$，且克林谓词 $T$是原始递归的（@thm:murec-normal-form）。取 $R(x, s) = T(e, x, s)$。

（$4 \Rightarrow 3$）设 $A \ne \emptyset$ 且固定 $a \in A$。定义
$$ f(z) = \begin{cases} \pi_1(z) & \text{if } R(\pi_1(z), \pi_2(z)), \\ a & \text{otherwise.} \end{cases} $$
则$f$是全函数且可计算，其每个值都在$A$中。若$x \in A$成立，见证为$y$，则$f(\pi(x, y)) = x$。因此$A$是$f$的值域。

（$3 \Rightarrow 2$）全函数也是部分函数，而$\emptyset$是无处有定义的函数的值域。

（$2 \Rightarrow 1$）设$A$是$\varphi_e$的值域。在输入$x$上，一个程序依次遍历$z = 0, 1, 2, \dots$，并写出$z = \pi(u, t)$。它在$u$上运行$P_e$共$t$步，若该运行以输出$x$停机，则停机。它恰好当存在某个$u$使$\varphi_e(u) = x$时停机，所以其定义域是$A$。
:::

::: figure fig:cenum-forms {fig=f5-cenum-forms width=0.9}
可枚举集合的四种形式，以及它们之间@thm:cenum-equivalent-forms的证明。每条箭头标明了把一种形式的描述变成下一种形式描述的构造方法。
:::

$2 \Rightarrow 1$的证明像第六章那样，在数对$(u, t)$上交错进行。过程中丢失了列表的顺序。在@fig:cenum-opening中，程序$P_{10}$在输入$10$时立即停机，所以$10$排在$9$前面。能按递增顺序打印无限集（@exr:cenum-squares）的程序就能判定该集合，所以$K$没有这样的列表。

可枚举集对“与”、“或”、$\exists$和有界$\forall$封闭，但对否定和无界$\forall$不封闭。

::: proposition prop:cenum-union (对并、交和原像封闭)
如果$A$和$B$是可枚举的，那么$A \cup B$和$A \cap B$也是。如果$f$是全函数且可计算，并且$B$是可枚举的，那么$f^{-1}(B)$也是可枚举的。特别地，如果$A \le_m B$，且$B$是可枚举的，那么$A$也是可枚举的。
:::

::: proof
设$A = W_a$和$B = W_b$。对于$A \cap B$，先在$x$上运行$P_a$，再在$x$上运行$P_b$。对于$A \cup B$，在$x$上轮流运行$P_a$和$P_b$，每次一步，一旦其中一次停机就停机。对于$f^{-1}(B)$，计算$f(x)$，并在它上面运行$P_b$。约化就是这样的一个$f$（@def:rice-many-one）。
:::

::: lean prop:cenum-union
:::

::: proposition prop:cenum-projection (投影)
如果$R \subseteq \mathbb{N}^2$是可枚举的，则$\{ x : \exists y \, R(x, y) \}$是可枚举的。
:::

::: proof
$1 \Rightarrow 4$的证明适用于数对集合，所以当$Q$可判定时，$R(x, y) \iff \exists s \, Q(x, y, s)$成立。于是得到$\exists y \, R(x, y) \iff \exists z \, Q(x, \pi_1(z), \pi_2(z))$，而且由$x$和$z$得到的关系$Q(x, \pi_1(z), \pi_2(z))$是可判定的。形式4适用。
:::

::: lean prop:cenum-projection
:::

对见证的搜索使集合保持可枚举，而穷举$y$来找反例则做不到，正如@sec:cenum-rice-shapiro所示。由@exr:murec-graph可知，部分可计算函数的定义域和图像都是可枚举的。反过来，图像可枚举的函数是可计算的（@exr:cenum-graph）。

::: check chk:cenum-sets
1. 满足“$P_e$有指令$\mathrm{halt}$”的$e$所成的集合是可枚举的吗？
2. 给出一个全计算函数，其值域是$K$。
3. 为什么$4 \Rightarrow 3$的证明需要一个元素$a \in A$？
:::
