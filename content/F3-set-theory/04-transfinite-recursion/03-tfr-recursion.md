---
title: 超限递归定理
---

第2章的递归定理定义了一个作用于$\omega$的函数，它由起始值和求下一个值的规则给出。在序数上，我们需要更多：$\alpha$处的值可能依赖于所有小于$\alpha$的值。这些值也可以是任意集合，所以该函数是一个类。下面先把这个说法说清楚。

## 类函数

::: definition def:tfr-class-function (类函数)
*类函数*$F$由公式$\psi(x, y)$给出，其中可以带参数，使得对每个$x$，至多有一个$y$满足$\psi(x, y)$。使这样的$y$存在的$x$构成$F$的*定义域*，而$F(x)$就是这个$y$。当类函数$F$的定义域是$D$时，我们称它是类$D$上的类函数。
:::

::: lean def:tfr-class-function
:::

第1章在替换公理（@def:zfc-replacement）中用到了类函数：若集合$A$在$F$的定义域中，则像$F[A] = \{F(x) : x \in A\}$是一个集合。同一条公理还给出限制$F \restriction A = \{(x, F(x)) : x \in A\}$，它既是集合，又是@def:zrel-function意义下的函数。$x \mapsto \{x\}$这类对所有集合都有定义的类函数不是集合，因为它的定义域不是集合。

设$F$是序数上的类函数，$\alpha$是一个序数。集合$F \restriction \alpha$是把$F$在$\alpha$以下的值列出来的函数。递归定理说，我们可以把$F(\alpha)$作为一条作用于这个列表的规则给出。

## 定理

::: theorem thm:tfr-recursion (超限递归)
设$G$是定义在所有集合上的类函数。存在一个定义在序数上的类函数$F$，使得
$$ F(\alpha) = G(F \restriction \alpha) \quad \text{for each ordinal } \alpha . $$ {#eq:tfr-recursion}
:::

这个定理给出的原理是**超限递归**。例如，当$g$是函数时，设$G(g)$为$g$的值域，否则设为$\emptyset$。那么$F(\alpha) = \{F(\beta) : \beta < \alpha\}$成立，且由@thm:tfr-induction得，对每个$\alpha$都有$F(\alpha) = \alpha$。

::: proof
如果函数$g$的定义域是序数$\alpha$，且对每个$\beta < \alpha$都有$g(\beta) = G(g \restriction \beta)$，就称它为*$\alpha$-近似*。它表示$F$在$\alpha$以下的一部分。我们要证明三个断言。

*断言1：两个近似在两个都有定义的地方一致。* 设$g$是一个$\alpha$-近似，$h$是一个$\gamma$-近似，且$\alpha \le \gamma$。我们在良序$\alpha$上用@thm:tfr-induction证明：对$\beta < \alpha$有$g(\beta) = h(\beta)$。如果$g$和$h$在$\beta$以下一致，那么$g \restriction \beta = h \restriction \beta$，所以$g(\beta) = G(g \restriction \beta) = G(h \restriction \beta) = h(\beta)$。特别地，对每个$\alpha$，至多有一个$\alpha$-近似。

*断言2：对每个序数$\alpha$，存在一个$\alpha$-近似。* 我们使用@thm:tfr-induction的第2部分。假设对每个$\beta < \alpha$，都有一个$\beta$-近似$g_\beta$，且由断言1知它是唯一的。规则$\beta \mapsto g_\beta$是集合$\alpha$上的类函数，所以由替换公理，
$$ g = \{(\beta, G(g_\beta)) : \beta < \alpha\} $$
该规则是一个集合，也是一个定义域为$\alpha$的函数。设$\gamma < \beta < \alpha$。则$g_\beta \restriction \gamma$是一个$\gamma$-近似，所以它等于$g_\gamma$，且$g_\beta(\gamma) = G(g_\beta \restriction \gamma) = G(g_\gamma) = g(\gamma)$。因此$g \restriction \beta = g_\beta$，且$g(\beta) = G(g_\beta) = G(g \restriction \beta)$。所以$g$是一个$\alpha$-近似。

*断言3：$F$的定义。* 设$\psi(\alpha, y)$表示：$\alpha$是一个序数，且存在一个$\alpha$-近似$g$，使得$y = G(g)$。由断言1和断言2，这定义了一个序数上的类函数$F$，且$F(\alpha) = G(g_\alpha)$。当$\beta < \alpha$时，函数$g_\alpha \restriction \beta$就是$g_\beta$，所以$g_\alpha(\beta) = G(g_\beta) = F(\beta)$。因此$F \restriction \alpha = g_\alpha$，且$F(\alpha) = G(F \restriction \alpha)$。
:::

::: lean thm:tfr-recursion
:::

@fig:tfr-approximations画出了这些近似。每个近似都是序数上的函数，较长的近似延续每个较短的近似。所以它们的并是定义在所有序数上的函数，这个并就是$F$。但一般来说，一类的集合的并是一个类，不是集合，证明并没有把它构造成一个集合。它用公式$\psi$给出$F$。

::: figure fig:tfr-approximations {fig=f3-tfr-approximations width=0.9}
函数$F$由超限递归定义，图中画出了它的近似$g_3$、$g_\omega$和$g_{\omega + 2}$。近似$g_\alpha$对每个$\beta < \alpha$都有一个值。浅色竖线连接同一$\beta$处的值：两个近似在两个都有值的地方一致，所以每一行都延续上面的行。函数$F$用彩色显示，是这些近似的并。
:::

## 替换公理在哪里起作用

断言2从各$\beta < \alpha$的近似$g_\beta$组成集合$g$。对于后继序数$\alpha = \delta + 1$，我们也可以在$g_\delta$上加一对元素。但在极限序数$\lambda$处，$g_\lambda$是无穷多个近似的并，而策梅洛1908年体系的公理一般不能证明有某个集合包含它们全体。替换公理给出集合$\{g_\beta : \beta < \lambda\}$，这一步是定理不可或缺的。第1章给出了一个需要替换公理的集合（@ex:zfc-replacement-tower），它的证明正是这种递归。

## 唯一性

::: proposition prop:tfr-recursion-unique (解是唯一的)
设$F$和$F'$是序数上的类函数，且对每个序数$\alpha$满足$F(\alpha) = G(F \restriction \alpha)$和$F'(\alpha) = G(F' \restriction \alpha)$。则对每个$\alpha$有$F(\alpha) = F'(\alpha)$。
:::

::: proof
由@thm:tfr-induction的第2部分可知：若对每个$\beta < \alpha$有$F(\beta) = F'(\beta)$，则得$F \restriction \alpha = F' \restriction \alpha$，因此有$F(\alpha) = G(F \restriction \alpha) = G(F' \restriction \alpha) = F'(\alpha)$。
:::

::: lean prop:tfr-recursion-unique
:::

## 良基关系上的递归

同样的证明对集合$A$上的良基关系$R$也成立。此时值$F(x)$可以依赖于$x$，以及$x$的各前驱处的值。限制$F \restriction \operatorname{pred}_R(x)$代替$F \restriction \alpha$，@prop:tfr-well-founded-induction代替@thm:tfr-induction。

::: theorem thm:tfr-recursion-wf (良基关系上的递归)
设$R$是集合$A$上的良基关系，$G$是所有集合对上的二元类函数。则恰有一个定义域为$A$的函数$F$，使得
$$ F(x) = G(x, F \restriction \operatorname{pred}_R(x)) \quad \text{for each } x \in A . $$
:::

::: lean thm:tfr-recursion-wf
:::

@sec:tfr-well-founded的秩就是一个例子：当$g$为空时，$G(x, g)$是$g$的最大值加一，否则是$0$。这里$F$是一个集合，因为它的定义域是集合$A$。请在@exr:tfr-recursion-proof中写出证明，其中的近似定义在$A$的子集上，这些子集在$R$下向下封闭。

::: check chk:tfr-recursion
1. 设$G(g) = \bigcup \operatorname{ran} g$用于函数$g$，$G(x) = \emptyset$用于任何其他集合$x$。函数$F$（由@thm:tfr-recursion给出）是什么？
2. 设$G(g) = \{\operatorname{ran} g\}$用于函数$g$。计算$F(0)$、$F(1)$和$F(2)$。
3. 在证明的断言2中，是哪条公理给出了集合$g$？为什么证明不能构成所有近似的并？
:::
