---
title: 不可约元素与素元
---

F1用两种方式定义素数，而这两种方式结果相同。素数$p$除$\pm 1$和$\pm p$外没有其他因数；欧几里得引理说，$p \mid ab$蕴含$p \mid a$或$p \mid b$。在一般的整环中，这两种性质并不相同，于是各有各的名称。

## 两个定义

::: definition def:ufd-irreducible (不可约元素)
整环$R$中的元素$p$称为**不可约元素**，当且仅当$p$不为零且不是单位，并且$p = ab$蕴含$a$或$b$是单位。
:::

::: lean def:ufd-irreducible
:::

::: definition def:ufd-prime (素元)
整环$R$中的元素$p$称为**素元**，当且仅当$p$不为零且不是单位，并且$p \mid ab$蕴含$p \mid a$或$p \mid b$。
:::

::: lean def:ufd-prime
:::

所以不可约元素只有平凡分解$p = u \cdot (u^{-1}p)$。在$\mathbb{Z}$中，不可约元素是$p$为素数的数$\pm p$；由@thm:euclid-lemma知它们也是素元。在$F[x]$中，不可约元素是A2中的不可约多项式，而@lem:minp-euclid表明它们也是素元。这两种性质都与相伴元相容（@exr:ufd-associate-of-prime）。

素元与第二章的素理想相对应。

::: proposition prop:ufd-prime-ideal (素元与素理想)
整环$R$中的非零元素$p$是素元，当且仅当主理想$(p)$是素理想。
:::

::: proof
由@def:rquo-prime-ideal知，当$(p) \neq R$时$(p)$是素理想，且$ab \in (p)$蕴含$a \in (p)$或$b \in (p)$。现在$(p) \neq R$表示$p$不是单位，而$x \in (p)$表示$p \mid x$。所以两个条件说的是同一件事。
:::

::: lean prop:ufd-prime-ideal
:::

::: proposition prop:ufd-prime-irreducible (素元是不可约的)
在整环中，每个素元都是不可约的。
:::

::: proof
设$p$是素元，且$p = ab$。则$p \mid ab$，所以$p \mid a$或$p \mid b$。设$p \mid a$，则$a = pc$。于是$p = pcb$，消去$p \neq 0$得$cb = 1$。因此$b$是单位。情形$p \mid b$相同。
:::

::: lean prop:ufd-prime-irreducible
:::

逆命题不成立。范数找到了反例。

## 数 a + b√−5 组成的环

在$R = \mathbb{Z}[\sqrt{-5}]$中，范数是$N(a + b\sqrt{-5}) = a^2 + 5b^2$。它具有乘性，单位元是$1$和$-1$，即范数为1的元素（@prop:idom-units-norm）。若$x = yz$，则$N(x) = N(y) N(z)$，因此范数将$R$中的因式分解转化为一个正整数的因式分解。

::: proposition prop:ufd-sqrt-minus-five (在 Z[√−5] 中因式分解不成立)
在$\mathbb{Z}[\sqrt{-5}]$中，元素$2$、$3$、$1 + \sqrt{-5}$和$1 - \sqrt{-5}$是不可约的，且它们都不是素元。元素$6$有两个因式分解
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) , $$
左边的因式中没有一个与右边的因式相伴。
:::

::: proof
四个元素的范数分别为 4、9、6 和 6。没有元素的范数是 2 或 3：因为$a^2 + 5b^2 \leq 3$推出$b = 0$，而$a^2 \in \{2, 3\}$没有整数解（@fig:ufd-sqrt-minus-five）。

假设四个元素之一是$yz$，且两个因子都不是单位。那么$N(y) > 1$且$N(z) > 1$，而$N(y) N(z)$是 4、9 或 6。所以$N(y)$和$N(z)$中有一个是 2 或 3，这是不可能的。所以这四个元素都是不可约元。

现在$2$整除$6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$。但$2$两个因子都不整除，因为$\tfrac12 (1 \pm \sqrt{-5})$不在$R$中。所以$2$不是素元。同理，$3$整除这个乘积却不整除任一因子；$1 \pm \sqrt{-5}$整除$2 \cdot 3$却不整除$2$和$3$，这由范数可知：$6 \nmid 4$且$6 \nmid 9$。最后，相伴元有相同的范数，而范数 4 和 9 都不同于 6。
:::

::: lean prop:ufd-sqrt-minus-five
:::

::: figure fig:ufd-sqrt-minus-five {fig=a4-ufd-sqrt-minus-five width=0.85}
平面上的格$\mathbb{Z}[\sqrt{-5}]$，点$a + b\sqrt{-5}$位于$(a, b\sqrt 5)$处。圆的半径为$\sqrt n$，对应范数$n = 1, \dots, 9$。实心圆上有格点，虚线圆上没有。范数为 2 和 3 的圆是虚线圆，所以范数为 4、6 和 9 的元素不能分解。
:::

所以在$\mathbb{Z}[\sqrt{-5}]$中，不可约元不一定是素元，分解成不可约元也不唯一。本章其余部分探讨一个整环在什么条件下不会出现这两个问题。

::: pitfall pit:ufd-norm-not-prime (素范数与素元)
如果$N(x)$是素数，那么$x$不可约，因为真因子的范数是$N(x)$的真因子。反之不成立：$3$在$\mathbb{Z}[\sqrt{-5}]$中不可约，范数为 9；而在$\mathbb{Z}[i]$中，素元$3$的范数也是 9。
:::

::: check chk:ufd-irreducible
1. $5$在$\mathbb{Z}[i]$中不可约吗？$1 + 2i$呢？
2. 证明$\sqrt{-5}$在$\mathbb{Z}[\sqrt{-5}]$中不可约，且是素元。提示：计算$\mathbb{Z}[\sqrt{-5}]/(\sqrt{-5})$。
3. $x$在$\mathbb{Z}[x]$中不可约吗？$2x$呢？
4. 在$\mathbb{Z}[\sqrt{-5}]$中找出所有范数为 9 的元素。其中哪些是$3$的相伴元？再找出$9$的一个不同于$3 \cdot 3$的因式分解。
:::
