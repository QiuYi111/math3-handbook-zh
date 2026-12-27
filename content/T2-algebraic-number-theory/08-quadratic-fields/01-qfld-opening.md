---
title: 素数 x² + ny²
---

费马定理说明哪些素数可以表示为两个平方数的和。关于$x^2 + ny^2$的问题看似只是微小的改动，但对于$n = 5$却发生了新的情况。

## 一个域的两种形式

设$p$为一个不整除$20$的素数。若$p = x^2 + 5y^2$，则$p$不能整除$y$，且$-5 \equiv (x/y)^2 \pmod p$。因此$-5$是模$p$的平方。其逆命题不成立。我们有$2^2 \equiv -5 \pmod 3$和$3^2 \equiv -5 \pmod 7$，但$x^2 + 5y^2$永远不是$3$或$7$。

理想说明了缺失之处。当 $-5$ 是模 $p$ 的平方时，则在 $\mathbb{Z}[\sqrt{-5}]$ 中 $(p) = \mathfrak{p}\mathfrak{p}'$，且 $\operatorname{N}\mathfrak{p} = p$。若 $\mathfrak{p}$ 有生成元 $x + y\sqrt{-5}$，则 $p = x^2 + 5y^2$。其他素数是使 $\mathfrak{p}$ 不是主理想的素数。对它们，我们用 $\operatorname{Cl}(\mathbb{Q}(\sqrt{-5}))$ 有两个类（@prop:dede-class-z-sqrt-5）。理想 $\mathfrak{p}_2 = \mathbb{Z}2 + \mathbb{Z}(1 + \sqrt{-5})$ 在另一类中。于是对 $\mathfrak{p}_2$ 的元素 $\xi = 2x + (1 + \sqrt{-5})y$，有 $\mathfrak{p}\mathfrak{p}_2 = (\xi)$，且
$$ 2p = \operatorname{N}(\xi) = (2x + y)^2 + 5y^2 = 4x^2 + 4xy + 6y^2 . $$
因此 $p = 2x^2 + 2xy + 3y^2$。这就是引言中的第二种形式。它是理想 $\mathfrak{p}_2$ 的范数除以 $\mathfrak{p}_2$ 的范数。

所以每个满足 $-5$ 是平方的素数 $p \nmid 20$，恰好具有两种形式之一。它不可能两者兼有，因为 $\mathfrak{p}$ 是主理想或不是，且计算可以倒过来读。这一步是下面的 @lem:qfld-values。对所有理想的同样论证说明了为何在 @fig:idfn-classes 中，直到那里的界为止，没有一个数同时是两类中的范数。

## 同余能看见什么

两类素数在模 $20$ 下也不同。若 $p = x^2 + 5y^2$ 是奇数，则 $x$ 和 $y$ 中有一个是偶数，所以 $p \equiv 1 \pmod 4$。模 $5$ 有 $p \equiv x^2 \equiv \pm 1$。合起来得 $p \equiv 1$ 或 $9 \pmod{20}$。若 $p = 2x^2 + 2xy + 3y^2$ 是奇数，则 $y$ 是奇数，且
$$ 2p = (2x + y)^2 + 5y^2 \equiv 1 + 5 = 6 \pmod 8 , $$
所以 $p \equiv 3 \pmod 4$。模 $5$，数 $2p$ 是一个平方数，所以 $p \equiv \pm 2$。综上 $p \equiv 3$ 或 $7 \pmod{20}$。

所以对于$n = 5$，模$20$的同余决定形式的归属。对于$n = 14$，这不成立。素数$23 = 3^2 + 14 \cdot 1^2$和$79 = 2 \cdot 6^2 + 7 \cdot 1^2$都属于模$56$的$23$类。前者是$x^2 + 14y^2$，后者不是。本章解释这两个事实。

这个方案分三步。@sec:qfld-character通过模 $\lvert d \rvert$ 的特征回答 $p$ 是否分裂的问题。@sec:qfld-forms把理想类列为约化形式。@sec:qfld-genus探究同余能看到类的多少信息。答案是：类模平方。

::: check chk:qfld-opening
1. 把 $61$ 和 $109$ 写成 $x^2 + 5y^2$ 的形式，把 $43$ 和 $67$ 写成 $2x^2 + 2xy + 3y^2$ 的形式。
2. 素数$2$和$5$整除$20$。它们分别具有哪种形式？
3. 设$p$和$q$为形如$2x^2 + 2xy + 3y^2$的素数。使用理想类来证明$pq = x^2 + 5y^2$有解，并找出$p = 3$、$q = 7$的一个解。
:::
