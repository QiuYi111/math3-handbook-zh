---
title: 完备的联结词集
---

正常形式定理还有另一种理解方式。它从一个真值表出发，而不是从一个公式出发，然后构造出仅包含$\neg$、$\wedge$和$\vee$的公式。因此，这三个联结词可以表达任意一个真值表。本节将这一主张精确化，并探讨哪些其他联结词集合也能实现同样的功能。

## 布尔函数

::: definition def:bool-function (布尔函数)
一个关于$n$个变量的**布尔函数**是一个函数$f \colon \{0, 1\}^n \to \{0, 1\}$。
:::

::: lean def:bool-function
:::

第一章将这些称为真值函数，并进行了计数：共有$2^{2^n}$个（@prop:plf-truth-function-count）。一个公式$\varphi$在$\operatorname{var}(\varphi) \subseteq \{p_1, \dots, p_n\}$下具有布尔函数$f_\varphi$，其中$f_\varphi(a_1, \dots, a_n) = \overline{v}(\varphi)$对应于赋值$v(p_i) = a_i$。两个这样的公式等价当且仅当它们具有相同的函数。

一个具有$k$个位置的联结词由一个$k$个变量的布尔函数给出，即其真值表。第一章中的五个联结词都属于此类，而$\bot$是一个具有0个位置的联结词。一个新的例子是NAND，记作$p \uparrow q$，当且仅当两个部分的值均为1时，其值为0。在F1中它是$\neg(p \wedge q)$；在这里它成为一个独立的联结词。

::: definition def:bool-complete-set (函数完备集)
一个联结词集合$S$是**函数完备的**，如果对每个$n \geq 1$，每个$n$个变量的布尔函数都是只使用$S$中的联结词和变量$p_1, \dots, p_n$的某个公式的函数。
:::

::: lean def:bool-complete-set
:::

::: theorem thm:bool-functional-completeness (功能完备性)
集合$\{\neg, \wedge, \vee\}$是函数完备的。
:::

::: proof
设$f$是$n \geq 1$个变量的布尔函数。若$f$在某处取值为1，则证明@thm:bool-normal-form中构造的公式$\delta$，由行$a$经$f(a) = 1$得到，具有函数$f$，且仅使用了$\neg$、$\wedge$和$\vee$。若$f$恒为0，则公式$p_1 \wedge \neg p_1$具有函数$f$。
:::

::: lean thm:bool-functional-completeness
:::

## 其他完备集合

只要$\neg$、$\wedge$和$\vee$都能用$S$表示，集合$S$就是完备的，因为这时我们可以用它们替换@thm:bool-functional-completeness的公式中的每一个。在F1中，你对几个集合（@exr:stmt-complete-sets、@exr:stmt-nand）做过这件事。根据逻辑定律：

- $\{\neg, \wedge\}$是完备的，因为$\psi \vee \chi \equiv \neg(\neg \psi \wedge \neg \chi)$，同样地，$\{\neg, \vee\}$也是完备的；
- $\{\to, \bot\}$是完备的，因为$\neg \psi \equiv \psi \to \bot$和$\psi \vee \chi \equiv \neg \psi \to \chi$，于是$\{\neg, \vee\}$可用；
- $\{\uparrow\}$是完备的，因为$\neg \psi \equiv \psi \uparrow \psi$和$\psi \wedge \chi \equiv (\psi \uparrow \chi) \uparrow (\psi \uparrow \chi)$。

最后一个事实对硬件很重要。由一种类型的NAND门构成的芯片可以计算每个布尔函数，如@fig:bool-nand-gates所示，见$\neg$、$\wedge$和$\vee$。

::: figure fig:bool-nand-gates {fig=f2-bool-nand-gates width=0.95}
三个由NAND门构成的电路。左图：一个两输入相同的门，输入均为$p$，计算出$\neg p$。中图：先对$p$和$q$做NAND，再由一个门取反，得到$p \wedge q$。右图：两个门分别对$p$和$q$取反，第三个门计算$\neg p \uparrow \neg q$，即$p \vee q$。
:::

## 不完备的集合

要证明一个集合不完备，就找出一个性质：该集合上的每个公式都具有它，而某些布尔函数不具有它。然后对公式作归纳，证明每个公式都具有这个性质。

::: proposition prop:bool-monotone-incomplete (一个不完整的集合)
设$\varphi$是只使用$\wedge$、$\vee$和$\to$由变量构成的公式。那么对给每个变量赋值为1的赋值$v$，有$\overline{v}(\varphi) = 1$。所以$\{\wedge, \vee, \to\}$不是函数完备的。
:::

::: proof
对$\varphi$作归纳。变量$p$的值为$v(p) = 1$。若$\varphi = \psi \circ \chi$且$\circ \in \{\wedge, \vee, \to\}$，则由归纳假设，$\psi$和$\chi$的值均为1，所以$1 \wedge 1$、$1 \vee 1$和$1 \to 1$都等于1。因此该集合中没有任何公式具有$\neg p$的函数$f(a) = 1 - a$。
:::

::: lean prop:bool-monotone-incomplete
:::

对集合$\{\wedge, \vee\}$，还有第二个性质成立。把$\{0, 1\}^n$按坐标排序，即当且仅当对每个$i$，$a_i \leq b_i$时，$a \leq b$。布尔函数$f$是*单调的*，如果$a \leq b$蕴含$f(a) \leq f(b)$。由$\wedge$和$\vee$得到的函数是单调的，而且由归纳法，$\wedge$和$\vee$中每个公式的函数都是单调的。事实上，除两个常量函数外，每个单调函数都是这种公式的函数：在@thm:bool-functional-completeness的证明中，删去合取式中的否定文字（@exr:bool-complete-sets）。

每个不完备的集合都因这一类原因而不完备。波斯特定理指出，集合$S$完备当且仅当它不包含于以下五类中的任何一类：具有$f(0, \dots, 0) = 0$的函数、具有$f(1, \dots, 1) = 1$的函数、单调函数、具有$f(1 - a_1, \dots, 1 - a_n) = 1 - f(a_1, \dots, a_n)$的函数，以及模2形式为$c_0 + c_1 a_1 + \dots + c_n a_n$的函数。我们不证明它。@prop:bool-monotone-incomplete属于第二类，而@exr:bool-iff-incomplete用到了最后一类。

::: check chk:bool-complete-sets
1. 只用$\uparrow$表示$p \to q$。
2. $\{\vee, \bot\}$是函数完备的吗？使用把每个变量赋值为0的赋值。
3. $p \to q$的函数是单调的吗？
:::
