---
title: 签名与图示
---

我们需要写下什么，另一个人才能画出同样的图？我们需要线、方框，以及每个方框的位置。

本章中的*词*是没有括号的有限字母序列，因此它是@def:mlch-word意义下的平词。空词是$()$。我们用$p \, q$表示词$p$接词$q$，用$S^*$表示由集合$S$的字母组成的所有词构成的集合。

::: definition def:strd-signature (单子签名)
一个**单子签名**$\Sigma$由集合$S$（元素称为*字母*）、集合$B$（元素称为*方框*）和两个映射$s, t \colon B \to S^*$组成。词$s(f)$是方框$f$的*源*，$t(f)$是它的*目标*。我们写作$f \colon s(f) \to t(f)$。
:::

$f$的源列出从上方进入$f$的线，目标列出从下方离开它的线。两个词都可以为空。方框$s \colon () \to ()$表示标量。

::: example ex:strd-signature (两个签名)
1. 幺半群的签名有一个字母$a$和两个方框$m \colon a \, a \to a$与$i \colon () \to a$，分别表示乘法和单位。
2. 本节的例子用字母$a$、$b$、$c$和方框$f \colon a \, b \to c$、$g \colon c \to b \, a$、$k \colon a \to ()$。
:::

要把方框$a \to a$作用到词$a \, a$上，必须说明作用在哪个$a$上。所以列表的每一步都给出一个方框和它旁边的所有线。

::: definition def:strd-diagram (层与图示)
设$\Sigma$为单子签名。一个*层*是三元组$(u, f, v)$，由方框$f$和两个词$u, v \in S^*$组成。它的源是词$u \, s(f) \, v$，目标是$u \, t(f) \, v$。在$\Sigma$上的一个**线图**$d \colon p \to q$是有限个能衔接的层$l_1, \dots, l_n$。图中$l_1$的源是$p$，每个$l_{i+1}$的源是$l_i$的目标，$l_n$的目标是$q$。当$n = 0$时，这意味着$p = q$；我们用$1_p$表示这个不含层的图。
:::

在图的*图示*中，每一层是一个水平条带，第一层在最上面。在层$(u, f, v)$的条带中，词$u$的线在方框$f$左边向下走，词$v$的线在右边向下走。在两个条带的边界上读出一个词，如@fig:strd-layers所示。

::: figure fig:strd-layers {fig=f14-strd-layers width=0.9}
@ex:strd-three的图，含三个层。虚线把图分成条带，每条线右边的词列出该线经过的所有线。右列给出各层。
:::

::: example ex:strd-three (三个方框)
用@ex:strd-signature中的方框$f$、$g$和$k$，取图$a \, b \, c \to c \, b$，其层为$((), f, c)$、$(c, g, ())$、$(c \, b, k, ())$。边界上的词依次是$a \, b \, c$、$c \, c$、$c \, b \, a$、$c \, b$。方框$f$不接触另外两个，因此可以稍后应用。这样又得到两个列表：
$$ (a \, b, g, ()) , \ \bigl( (), f, b \, a \bigr) , \ (c \, b, k, ()) \qquad \text{and} \qquad (a \, b, g, ()) , \ (a \, b \, b, k, ()) , \ \bigl( (), f, b \bigr) . $$
方框$k$用到$g$产生的线$a$，所以$k$总在$g$之后。这三个列表就是全部次序。
:::

我们需要图的三种运算。

- *复合。* 对$d \colon p \to q$和$e \colon q \to r$，设$e \circ d \colon p \to r$为$d$的层后面接上$e$的层。
- *左边的线。* 对词$x$和$d \colon p \to q$，设$x \cdot d \colon x \, p \to x \, q$对$d$的每个层$(u, f, v)$都有层$(x \, u, f, v)$。
- *右边的线。* 同样，$d \cdot y \colon p \, y \to q \, y$的层为$(u, f, v \, y)$。

规则$x \cdot (e \circ d) = (x \cdot e) \circ (x \cdot d)$、$(x \, x') \cdot d = x \cdot (x' \cdot d)$和$(x \cdot d) \cdot y = x \cdot (d \cdot y)$成立，右边的前两条也成立。两边是相同的层列表。

::: check chk:strd-diagrams
1. 在幺半群的签名上，写出图$a \to a$：先把$i$放在线的左边，再作用$m$。
2. 哪一组词语是图$(a, m, a)$、$((), m, a)$、$((), m, ())$的来源，哪一组词语是其目标？
3. 在@ex:strd-three的三个列表中，哪一个列表里的$k$排在$f$上面？
:::
