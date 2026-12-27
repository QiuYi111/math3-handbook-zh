---
title: 乘法
---

对于自然数，$m \cdot n$等于$m$加上自身$n$次。对于序数，$\alpha \cdot \beta$等于$\alpha$加上自身$\beta$次，并在极限处取上确界。$\alpha \cdot \beta$的序型是一行$\beta$个$\alpha$。

## 定义

::: definition def:oar-multiplication (序数乘法)
对于序数$\alpha$和$\beta$，乘积$\alpha \cdot \beta$通过递归在$\beta$上定义：

1. $\alpha \cdot 0 = 0$;
2. $\alpha \cdot (\beta + 1) = \alpha \cdot \beta + \alpha$;
3. $\alpha \cdot \lambda = \sup \{\alpha \cdot \beta : \beta < \lambda\}$对于一个极限序数 $\lambda$。

此运算称为**序数乘法**。
:::

::: lean def:oar-multiplication
:::

如同加法，@thm:tfr-recursion给出函数$\beta \mapsto \alpha \cdot \beta$，而对于自然数，该定义就是通常的乘积。情况2给出$\alpha \cdot 1 = \alpha$和$\alpha \cdot 2 = \alpha + \alpha$，因此第3章中的名称$\omega \cdot 2$现在就是和$\omega + \omega$。情况3给出

$$
2 \cdot \omega = \sup \{2 \cdot n : n < \omega\} = \sup \{0, 2, 4, \dots\} = \omega .
$$

所以$2 \cdot \omega = \omega$，而$\omega \cdot 2 = \omega + \omega > \omega$，乘法不具备交换性。

## 乘积作为序类型

::: definition def:oar-ordered-product (有序积)
设$A$和$B$为线性序。它们的*有序积*$A \otimes B$是集合$A \times B$，其序为

$$
(a, b) < (a', b') \iff b < b', \text{ or } b = b' \text{ and } a < a' .
$$
:::

::: lean def:oar-ordered-product
:::

该顺序先比较第二个坐标。因此，$A \otimes B$是一行由$A$的副本排成的一行：每给定一个$b \in B$，就有一个副本$A \times \{b\}$，各副本按$B$的顺序排列。这就是第3章的字典序，只是两个坐标的读取顺序相反。如果$A$和$B$是良序，那么把@prop:wo-lex-product用于$B \times A$，可知$A \otimes B$也是良序。

::: proposition prop:oar-mul-type (乘积作为序类型)
对于良序$A$和$B$，

$$
\operatorname{type}(A \otimes B) = \operatorname{type}(A) \cdot \operatorname{type}(B).
$$ {#eq:oar-mul-type}
:::

::: proof
如同@prop:oar-add-type所示，只需对序数$\alpha$和$\beta$进行归纳，依据$\beta$。

1. 集合$\alpha \otimes 0$是空集，类型为$0$。
2. 顺序$\alpha \otimes (\beta + 1)$是在$\alpha \otimes \beta$之后再接一个$\alpha$的副本$\alpha \times \{\beta\}$。因此它同构于$(\alpha \otimes \beta) \oplus \alpha$，由@prop:oar-add-type和假设可知其类型为$\alpha \cdot \beta + \alpha$。
3. 对于一个极限$\lambda$，集合$\alpha \otimes \beta$满足$\beta < \lambda$是$\alpha \otimes \lambda$的初始段，它们的并集是$\alpha \otimes \lambda$。应用@lem:oar-union。
:::

::: lean prop:oar-mul-type
:::

引言中提到的两种乘积看起来是这样。顺序$2 \otimes \omega$是$\omega$个点对：一行有第一个点但没有最后一个点，其中每个点都有下一个点，即$\omega$的一个副本。顺序$\omega \otimes 2$是两个$\omega$的副本，一个接一个排列。@fig:oar-omega-times-two展示这两行。

::: figure fig:oar-omega-times-two {fig=f3-oar-omega-times-two width=0.9}
乘积$2 \cdot \omega$和$\omega \cdot 2$。第一行是$\omega$个点对（点对用括号括起），它又是$\omega$的一个副本。第二行是两个$\omega$的副本；第二个副本的第一个点下面有无穷多个点。
:::

## 乘法法则

::: proposition prop:oar-mul-laws (乘法法则)
对所有序数 $\alpha$、$\beta$ 和 $\gamma$：

1. $0 \cdot \alpha = 0$ 和 $1 \cdot \alpha = \alpha = \alpha \cdot 1$；
2. $(\alpha \cdot \beta) \cdot \gamma = \alpha \cdot (\beta \cdot \gamma)$;
3. $\alpha \cdot (\beta + \gamma) = \alpha \cdot \beta + \alpha \cdot \gamma$（左分配律）；
4. 如果$\alpha > 0$和$\beta < \gamma$，那么$\alpha \cdot \beta < \alpha \cdot \gamma$；
5. 如果$\alpha > 0$和$\alpha \cdot \beta = \alpha \cdot \gamma$，那么$\beta = \gamma$；
6. 如果 $\beta \le \gamma$，那么 $\beta \cdot \alpha \le \gamma \cdot \alpha$；
7. 如果$\alpha \cdot \beta = 0$，则$\alpha = 0$或$\beta = 0$；
8. 对于一个非空的序数集合$S$，有$\alpha \cdot \sup S = \sup \{\alpha \cdot \beta : \beta \in S\}$。
:::

::: proof
我们使用@prop:oar-mul-type和@prop:oar-add-laws的方法。

1. 集合$0 \times \alpha$是空集，$1 \otimes \alpha$和$\alpha \otimes 1$都是$\alpha$的副本。
2. 映射 $((a, b), c) \mapsto (a, (b, c))$是$(\alpha \otimes \beta) \otimes \gamma$到$\alpha \otimes (\beta \otimes \gamma)$的同构。两种顺序先比较$c$，再比较$b$，然后比较$a$。
3. 顺序$\alpha \otimes (\beta \oplus \gamma)$是一行$\alpha$的副本：先为$\beta$的每个元素各取一个副本，再为$\gamma$的每个元素各取一个副本。也就是说，在同构意义下，它是$(\alpha \otimes \beta) \oplus (\alpha \otimes \gamma)$。
4. 设$a_0 = 0$为$\alpha$的最小元。若$\beta < \gamma$，则$\alpha \otimes \beta$是$\alpha \otimes \gamma$在$(0, \beta)$之下的真段。依@prop:oar-add-laws的第3部分完成。
5. 这由第4部分得出，正如加法的左消去性质一样。
6. $\beta \times \alpha$的恒等映射是$\beta \otimes \alpha$到$\gamma \otimes \alpha$的一个增函数。应用@lem:oar-embed。
7. 一个乘积集$\alpha \times \beta$为空，当且仅当其中一个因子为空。
8. 对于$\alpha = 0$，两边都是$0$。对于$\alpha > 0$，重复@prop:oar-add-laws第7部分的论证，把该证明第3部分换成第4部分。
:::

::: lean prop:oar-mul-laws
:::

所以$\beta \mapsto \alpha \cdot \beta$是$\alpha > 0$的严格递增函数。自然数的三条法则不再成立。交换律不成立，如$2 \cdot \omega \ne \omega \cdot 2$所示。右消去律不成立，如$1 \cdot \omega = 2 \cdot \omega$所示。右分配律也不成立：

$$
(\omega + 1) \cdot 2 = (\omega + 1) + (\omega + 1) = \omega + (1 + \omega) + 1 = \omega + \omega + 1 = \omega \cdot 2 + 1 ,
$$

而 $\omega \cdot 2 + 1 \cdot 2 = \omega \cdot 2 + 2$。中间步骤使用了结合律和 $1 + \omega = \omega$。在顺序 $(\omega + 1) \otimes 2$ 中，第一个 $\omega + 1$ 的额外点位于第二个 $\omega$ 前面，并被吸收进去。@fig:oar-not-right-distributive 展示了这一点。

::: figure fig:oar-not-right-distributive {fig=f3-oar-not-right-distributive width=0.9}
右分配律不成立。第一行是$(\omega + 1) \cdot 2$，即两个$\omega + 1$的副本。第一个副本的额外点（实心点）位于第二个$\omega$副本的开头，只有最后一个额外点保留在末尾。第二行是$\omega \cdot 2 + 2$，在两个$\omega$副本之后各有两个点。
:::

::: check chk:oar-multiplication
1. 计算 $3 \cdot \omega$、$\omega \cdot 3$ 和 $(\omega \cdot 3) \cdot \omega$。
2. 利用左分配律将$\omega \cdot (\omega + 2)$写成一个和。
3. 使用上面式中所示的吸收性质，计算$(\omega + 2) \cdot 3$。
:::
