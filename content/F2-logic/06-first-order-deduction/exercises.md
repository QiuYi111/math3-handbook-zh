---
title: 练习
---

::: exercise exr:fnd-derive-basic {level=1}
给出每个论断的推导，并检验每一步中${\forall}\mathrm{I}$和${\exists}\mathrm{E}$的条件。

1. $\forall x \, (P(x) \wedge Q(x)) \vdash \forall x \, P(x) \wedge \forall x \, Q(x)$
2. $\forall x \, P(x) \wedge \forall x \, Q(x) \vdash \forall x \, (P(x) \wedge Q(x))$
3. $\exists x \, P(x) \vee \exists x \, Q(x) \vdash \exists x \, (P(x) \vee Q(x))$
4. $\forall x \, (P(x) \to Q(c)) \vdash \exists x \, P(x) \to Q(c)$
:::

::: exercise exr:fnd-find-fault {level=1}
下面每棵树都违反了一个条件。找出该步骤和该条件，并给出一个结构和一个赋值，使得开放假设成立而结论不成立。

1. 由$\forall x \, \exists y \, R(x, y)$，用项$y$应用规则${\forall}\mathrm{E}$，得到$\exists y \, R(y, y)$。
2. 由假设$[x = c]^1$，规则${\forall}\mathrm{I}$得$\forall x \, (x = c)$，然后${\to}\mathrm{I}^1$得$x = c \to \forall x \, (x = c)$，再由${\forall}\mathrm{I}$得$\forall x \, (x = c \to \forall x \, (x = c))$。
3. 由$\forall x \, (P(x) \vee Q(x))$可知，规则${\forall}\mathrm{E}$得出$P(x) \vee Q(x)$。在情形$[P(x)]^1$中，${\forall}\mathrm{I}$与${\vee}\mathrm{I}$得到$\forall x \, P(x) \vee \forall x \, Q(x)$，情形$[Q(x)]^2$相同，且${\vee}\mathrm{E}^{1,2}$推出$\forall x \, P(x) \vee \forall x \, Q(x)$。
:::

::: exercise exr:fnd-exists-forall {level=1}
推导$\vdash \exists x \, (x = x)$和$\forall x \, \forall y \, R(x, y) \vdash \exists x \, \exists y \, R(y, x)$。对于每一个命题，给出使用“论域非空”这一事实的步骤，并说明该命题在空论域中为何不成立。
:::

::: exercise exr:fnd-equality-basic {level=1}
推导每一个命题，并给出${=}\mathrm{E}$中每一步的公式$\varphi$。

1. $\forall x \, (f(x) = x) \vdash f(f(c)) = c$
2. $P(c), \forall x \, (P(x) \to x = e) \vdash c = e$
3. $\vdash \forall x \, \forall y \, (x = y \to y = x)$
:::

::: exercise exr:fnd-negation-laws {level=2}
推导@prop:fnd-quantifier-negation的第2和第4部分，不使用反证法。然后不使用反证法推导$\forall x \, \varphi \vdash \neg \exists x \, \neg \varphi$，使用反证法推导$\neg \exists x \, \neg \varphi \vdash \forall x \, \varphi$。
:::

::: exercise exr:fnd-exists-monotone {level=2}
推导$\vdash \forall x \, (\varphi \to \psi) \to (\forall x \, \varphi \to \forall x \, \psi)$和$\vdash \forall x \, (\varphi \to \psi) \to (\exists x \, \varphi \to \exists x \, \psi)$。然后给出$(\exists x \, P(x) \to \exists x \, Q(x)) \to \forall x \, (P(x) \to Q(x))$的一个反模型。
:::

::: exercise exr:fnd-equality-rules {level=2}
设$t$和$u$可代入$\varphi$中的$x$。

1. 推导$t = u \vdash \varphi[t/x] \leftrightarrow \varphi[u/x]$。
2. 推导$\exists x \, \forall y \, (y = x) \vdash \forall x \, \forall y \, (x = y)$。
3. 推导$\forall x \, \forall y \, (f(x) = f(y) \to x = y), \ f(c) = f(e) \vdash c = e$。
:::

::: exercise exr:fnd-countermodel {level=2}
用一个反模型证明不存在任何推导。

1. $\nvdash \forall y \, \exists x \, R(x, y) \to \exists x \, \forall y \, R(x, y)$，其中论域为自然数，并具有不同于@fig:fnd-exchange的结构。
2. $\nvdash \forall x \, (P(x) \vee Q(x)) \to \forall x \, P(x) \vee \forall x \, Q(x)$
3. $\nvdash \exists x \, P(x) \to \forall x \, P(x)$
4. $\nvdash \forall x \, \exists y \, (f(y) = x) \to \forall x \, \forall y \, (f(x) = f(y) \to x = y)$
:::

::: exercise exr:fnd-inverse-unique {level=2}
推导$\mathrm{G1}, \mathrm{G2} \vdash \forall x \, \forall y \, \forall z \, ((y \cdot x = e \wedge x \cdot z = e) \to y = z)$，遵循链式$y = y \cdot e = y \cdot (x \cdot z) = (y \cdot x) \cdot z = e \cdot z = z$。给出${=}\mathrm{E}$中每一步的公式$\varphi$。在G1、G2和G3中，推导未使用哪一个？
:::

::: exercise exr:fnd-prenex-derive {level=2}
设$x$是不在$\psi$中自由出现的变量。证明两个方向的命题，并说明哪些方向需要使用反证法。

1. $\forall x \, \varphi \wedge \psi \vdash \forall x \, (\varphi \wedge \psi)$
2. $\exists x \, \varphi \to \psi \vdash \forall x \, (\varphi \to \psi)$
3. $\psi \to \exists x \, \varphi \vdash \exists x \, (\psi \to \varphi)$

与@lem:fol-prenex-rules的步骤相比。
:::

::: exercise exr:fnd-compute {level=2 compute=true}
用@sec:fnd-checking的文本格式写出@prop:fnd-quantifier-negation第3部分、@prop:fnd-exchange和@prop:fnd-group-identity的推导，并用 examples/F2/nd 中的`CheckFO`检查它们。然后编写一个函数，计算一个推导中@prop:fnd-check的数量$q$。在每个推导中各改动一个变量，使某个条件不成立，并读取检查器给出的消息。
:::

::: exercise exr:fnd-soundness-rules {level=3}
判断哪些规则保持真，即如@thm:fnd-soundness的证明所述。证明它，或给出反例。

1. 从$\forall x \, \varphi$推出$\forall y \, \varphi[y/x]$，其中$y$不在$\varphi$中自由出现。
2. ${\exists}\mathrm{E}$，用一个新变量：从$\exists x \, \varphi$和由$[\varphi[y/x]]$到$\psi$的推导，推出$\psi$。这里$y$对$\varphi$中的$x$可代入，并且在$\psi$、$\exists x \, \varphi$或第二个前提的其他开放假设中不自由。
3. ${\exists}\mathrm{E}$去掉对$\psi$的条件：$x$在第二个前提的其他开放假设中不自由，但可以在$\psi$中自由出现。
:::

::: exercise exr:fnd-deduction-free {level=3}
对于公式集合$\Gamma$，令$\Gamma^{\forall}$为其中各个成员的全称闭包构成的集合，并写作$\Gamma \vdash_{\mathrm{G}} \varphi$当且仅当$\Gamma^{\forall} \vdash \varphi$。这表示将每一个假设视为其全称闭包。

1. 证明$P(x) \vdash_{\mathrm{G}} \forall x \, P(x)$且$\nvdash_{\mathrm{G}} P(x) \to \forall x \, P(x)$。因此，演绎定理对$\vdash_{\mathrm{G}}$不成立。
2. 证明：对于每一个句子$\sigma$，$\Gamma \cup \{\sigma\} \vdash_{\mathrm{G}} \varphi$当且仅当$\Gamma \vdash_{\mathrm{G}} \sigma \to \varphi$。
3. 证明：若$\Gamma \vdash_{\mathrm{G}} \varphi$成立，则每一个在所有赋值下满足$\Gamma$中每一成员的结构，也在所有赋值下满足$\varphi$。
:::

::: exercise exr:fnd-renaming {level=3}
1. 证明 @prop:fnd-renaming。
2. 证明：如果$\vdash \varphi \leftrightarrow \psi$，则$\vdash \forall x \, \varphi \leftrightarrow \forall x \, \psi$和$\vdash \exists x \, \varphi \leftrightarrow \exists x \, \psi$。
3. 用公式上的归纳法得出：如@prop:fol-renaming那样，将公式中的一个约束变量重命名，会得到公式$\varphi'$，且$\vdash \varphi \leftrightarrow \varphi'$。
:::

::: exercise exr:fnd-drinker-intuitionistic {level=3}
直觉主义一阶推导不使用RAA。语言$\{D\}$的一个*克里普克模型*有世界$w_0 \leq w_1$，$w_0$处的论域$\{a\}$和$w_1$处的$\{a, b\}$，以及$w_0$处和$w_1$处的原子事实$D(a)$，没有别的。力迫定义如下。当$D(d)$是$w$处的事实时，称世界$w$力迫$D(d)$，记作$w \Vdash D(d)$。当每个力迫$\varphi$的$w' \geq w$都力迫$\psi$时，它力迫$\varphi \to \psi$。当每个$w' \geq w$对$w'$的论域中的每个$d$都力迫$\varphi(d)$时，它力迫$\forall y \, \varphi$。当它对自己论域中的某个$d$力迫$\varphi(d)$时，它力迫$\exists x \, \varphi$。关于直觉主义逻辑的书中证明：有直觉主义推导的句子在每个克里普克模型的每个世界中都被力迫；这里直接采用这个结论。证明$w_0$不力迫饮酒者公式，因此它没有直觉主义推导。$w_0$是否力迫$\neg \neg \exists x \, (D(x) \to \forall y \, D(y))$？
:::

::: exercise exr:fnd-hilbert {level=3}
一阶逻辑的希尔伯特系统中的公式由$\to$、$\bot$、$\forall$和$=$构成。其公理为@def:pnd-hilbert-system中关于这些公式的H1、H2和H3，外加四条公理。（Q1）是$\forall x \, \varphi \to \varphi[t/x]$，其中$t$可代入$\varphi$中的$x$。（Q2）是$\forall x \, (\psi \to \varphi) \to (\psi \to \forall x \, \varphi)$，其中$x$在$\psi$中不自由。（E1）是$x = x$，（E2）是$x = y \to (\varphi[x/z] \to \varphi[y/z])$，其中$x$和$y$可代入$\varphi$中的$z$。它的两条规则是假言推理和普遍化，后者从$\varphi$推出$\forall x \, \varphi$，没有附加条件。

1. 用自然演绎推导每个公理。
2. 证明：如果$\vdash_{\mathrm{H}} \varphi$，则$\vdash \varphi$。
3. 证明$P(x) \vdash_{\mathrm{H}} \forall x \, P(x)$和$P(x) \nvdash \forall x \, P(x)$。
4. 证明$\vdash_{\mathrm{H}}$的演绎定理，形式如下：若对句子$\sigma$有$\Gamma \cup \{\sigma\} \vdash_{\mathrm{H}} \varphi$，则$\Gamma \vdash_{\mathrm{H}} \sigma \to \varphi$。
:::

::: exercise exr:fnd-gentzen {level=4 source=gentzen1935}
在[@gentzen1935]的演算中，自由变量和约束变量来自两个不相交的列表，记作$a, b, \dots$和$x, y, \dots$。采用我们这个演算的如下变体：${\forall}\mathrm{I}$从$\varphi$推出$\forall x \, \varphi[x/a]$，其中特征变量$a$不在$\forall x \, \varphi[x/a]$中，也不在前提的开放假设中，且${\exists}\mathrm{E}$按同样方式变化。

1. 证明该变体中${\forall}\mathrm{I}$和${\exists}\mathrm{E}$的每一步，都能用我们这个演算的几步替换，依据是@prop:fnd-renaming。
2. 证明：若在我们这个演算中，对句子有$\Gamma \vdash \sigma$，则该变体中同样的命题也成立。
3. 若一个推导中的每个公式都是结论或其某个开放假设的子公式$\chi$的实例$\chi[t_1/x_1, \dots]$，则称该推导具有子公式性质。检查@prop:fnd-exchange的推导具有该性质，而@fig:fnd-drinker的推导不具有该性质。
:::

::: exercise exr:fnd-vandalen {level=4 source=vandalen2013}
将等式规则与[@vandalen2013]中的规则进行比较。设${=}\mathrm{E}_{\mathrm{at}}$是${=}\mathrm{E}$的版本，只适用于原子公式$\varphi$。证明：${=}\mathrm{I}$和${=}\mathrm{E}_{\mathrm{at}}$与本章其他规则一起，能推出${=}\mathrm{E}$的每个实例。对$\varphi$用归纳法，并在量词处用@prop:fnd-renaming保证$t$和$u$不引起捕获。
:::
