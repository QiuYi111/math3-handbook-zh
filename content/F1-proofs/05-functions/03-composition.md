---
title: 复合函数
---

要计算$x = 3$时的$(2x + 1)^2$，先算$2 \cdot 3 + 1 = 7$，再平方：$7^2 = 49$。你先用一个函数，再把结果代入第二个函数。本节给这个运算命名，并证明它的第一条法则。

## 两个函数的复合函数

::: definition def:composition (复合函数)
设$f \colon A \to B$和$g \colon B \to C$。函数$g$和$f$的**复合**是函数
$$ g \circ f \colon A \to C, \qquad (g \circ f)(a) = g(f(a)) . $$
我们把$g \circ f$读作“先$f$后$g$”。
:::

规则$a \mapsto g(f(a))$是从$A$到$C$的函数：每个$a$对应一个$f(a) \in B$，这个元素又对应一个$g(f(a)) \in C$。$f$的值域必须是$g$的定义域，至少是它的子集，这样$g$才能取到$f$的每个值。字母的顺序一开始可能让你感到意外。在$g \circ f$中，函数$f$先起作用，因为它在$g(f(a))$中紧挨着自变量。

@fig:composition-chain用箭头图表示复合函数。在（a）部分，你先沿着$f$的一个箭头走，再沿着$g$的一个箭头走。在（b）部分，复合函数中的每个箭头对应一条这样的两步路径。

::: figure fig:composition-chain {fig=f1-composition-chain width=0.95}
(a) 从$A = \{1, 2, 3\}$到$B = \{p, q, r, s\}$的函数$f$，以及从$B$到$C = \{x, y\}$的函数$g$。(b) 从$A$到$C$的复合函数$g \circ f$。例如，$1 \mapsto p \mapsto y$，所以$(g \circ f)(1) = y$。
:::

::: example ex:fun-compose-formulas (顺序很重要)
设 $f, g \colon \mathbb{R} \to \mathbb{R}$，并设 $f(x) = 2x + 1$ 和 $g(x) = x^2$。则
$$ (g \circ f)(x) = g(2x + 1) = (2x + 1)^2, \qquad (f \circ g)(x) = f(x^2) = 2x^2 + 1 . $$
当$x = 1$时，第一个复合得到$9$，第二个得到$3$。所以$g \circ f \neq f \circ g$：复合不满足交换律。
:::

有时仅其中一个复合函数有意义。对于$f \colon \mathbb{N} \to \mathbb{R}$、$f(n) = \sqrt{n}$、$g \colon \mathbb{R} \to \mathbb{R}$和$g(x) = x - 5$，复合函数$g \circ f$是从$\mathbb{N}$到$\mathbb{R}$的函数。复合函数$f \circ g$未定义，因为$g(1) = -4$不在$f$的定义域$\mathbb{N}$中。

## 复合满足结合律

有三个函数时，有两种复合方式。两种方式得到同一个函数。

::: proposition prop:fun-comp-assoc (复合的结合律)
设 $f \colon A \to B$、$g \colon B \to C$ 和 $h \colon C \to D$。则
$$ h \circ (g \circ f) = (h \circ g) \circ f . $$
:::

::: proof
两边都是从$A$到$D$的函数。由@prop:fun-equal-functions可知，只需比较它们的值。对每个$a \in A$，
$$ (h \circ (g \circ f))(a) = h((g \circ f)(a)) = h(g(f(a))) $$
且
$$ ((h \circ g) \circ f)(a) = (h \circ g)(f(a)) = h(g(f(a))) . $$
两边的值相同，所以这两个函数相等。
:::

::: lean prop:fun-comp-assoc
:::

因此可以不加括号地写$h \circ g \circ f$：先作用于$f$，再作用于$g$，最后作用于$h$。更长的链也成立。

## 恒等函数

每个集合上都有一个函数，它什么都不改变。

::: definition def:fun-identity (恒等函数)
集合$A$的**恒等函数**是函数$\operatorname{id}_A \colon A \to A$，它满足$\operatorname{id}_A(a) = a$（对每个$a \in A$）。
:::

和恒等函数复合，什么都不会改变。对于$f \colon A \to B$，
$$ f \circ \operatorname{id}_A = f \qquad\text{and}\qquad \operatorname{id}_B \circ f = f , $$
因为两边在每个$a \in A$处都给出$f(a)$。恒等函数的作用就像乘法中的数字1。在@sec:inverse-functions中，它们帮助我们说明“撤销”一个函数是什么意思。

## 复合与原像

复合函数的原像由两个原像得到，顺序相反：对于$T \subseteq C$，
$$ (g \circ f)^{-1}(T) = f^{-1}(g^{-1}(T)) . $$
验证：取$a \in A$。当$g(f(a)) \in T$时，$a$在左边；也就是当$f(a) \in g^{-1}(T)$时，也就是当$a$在右边。顺序反过来，是因为我们倒着走：先沿$g$往回，再沿$f$往回。

::: example ex:fun-composite-machine (将公式分解为步骤)
函数$F(x) = \sqrt{x^2 + 1}$在$\mathbb{R}$上是复合函数。设$f(x) = x^2$、$g(y) = y + 1$和$h(z) = \sqrt{z}$在$[0, \infty)$上。则$F = h \circ g \circ f$，其中$f$从$\mathbb{R}$到$[0, \infty)$，且$g$从$[0, \infty)$到$[0, \infty)$。微积分的链式法则通过各步骤的导数来计算此类复合函数的导数。
:::

::: check chk:fun-composition
1. 对于@fig:composition-chain中的函数，求$(g \circ f)(2)$和$(g \circ f)(3)$。$A$中是否存在一个元素，使得$g \circ f$把它映射到$y$？
2. 设定义在$\mathbb{R}$上的函数$f(x) = x + 3$和$g(x) = 2x$。求$g \circ f$、$f \circ g$和$f \circ f$。
3. 找出从$\mathbb{R}$到$\mathbb{R}$的函数$f$和$g$，它们都不是恒等函数，且满足$g \circ f = f \circ g$。
:::
