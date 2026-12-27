---
title: 反函数
---

函数$f(x) = 3x + 2$先乘以 3，再加 2。要抵消它，就先减 2，再除以 3。这样做的函数$g(y) = \tfrac{y - 2}{3}$就是$f$的反函数。本节问哪些函数可以抵消，答案是：恰好是双射函数。

## 函数的反函数

::: definition def:inverse-function (反函数)
设$f \colon A \to B$。函数$g \colon B \to A$是$f$的**反函数**，如果
$$ g \circ f = \operatorname{id}_A \qquad\text{and}\qquad f \circ g = \operatorname{id}_B , $$
也就是说，对每个$g(f(a)) = a$，有$a \in A$；对每个$f(g(b)) = b$，有$b \in B$。具有反函数的函数称为可逆函数。
:::

两个方程都需要。第一个方程说明$g$能抵消$f$。第二个方程说明$f$能抵消$g$。对$f(x) = 3x + 2$和$g(y) = \tfrac{y - 2}{3}$，我们把两个方程都检验一下：
$$ g(f(x)) = \frac{(3x + 2) - 2}{3} = x, \qquad f(g(y)) = 3 \cdot \frac{y - 2}{3} + 2 = y . $$

一个函数至多有一个反函数。假设$g$和$h$是$f$的反函数。那么，结合@prop:fun-comp-assoc，
$$ g = g \circ \operatorname{id}_B = g \circ (f \circ h) = (g \circ f) \circ h = \operatorname{id}_A \circ h = h . $$
因此我们可以说“这个”反函数，并把它写成$f^{-1}$。函数$f$和$f^{-1}$互相抵消，所以$f$是$f^{-1}$的反函数，并且$(f^{-1})^{-1} = f$。

## 反函数与双射

::: theorem thm:bijective-iff-inverse (一个函数可逆当且仅当它是双射的。)
一个函数$f \colon A \to B$有反函数当且仅当$f$是双射的。
:::

::: proof
首先假设$f$有逆$g$。要证明$f$是单射，设$f(a) = f(a')$。对两边应用$g$：$g(f(a)) = g(f(a'))$，所以$a = a'$。要证明$f$是满射，设$b \in B$。则$a = g(b)$是$A$中的一个元素，且$f(a) = f(g(b)) = b$。所以$f$是双射。

现在假设$f$是双射。令$b \in B$。由于$f$是满射，存在一个$a \in A$满足$f(a) = b$。由于$f$是单射，这样的$a$只有一个：如果$f(a) = b = f(a')$，则$a = a'$。因此，将$b$映射到唯一元素$a \in A$（满足$f(a) = b$）的规则，对每个$b \in B$都恰好对应$A$中的一个元素。它定义了一个函数$g \colon B \to A$。根据其定义，$f(g(b)) = b$对每个$b \in B$成立。对于每个$a \in A$，元素$g(f(a))$是那个被$f$映射到$f(a)$的唯一元素。由于$a$本身就是一个这样的元素，故$g(f(a)) = a$。所以$g$是$f$的逆函数。
:::

::: lean thm:bijective-iff-inverse
:::

证明也告诉你如何求逆：解$f(a) = b$得$a$。当方程对每个$b$恰好有一个解时，该解是$f^{-1}(b)$。这解释了@def:preimage的记号。当$f$是双射时，原像$f^{-1}(\{b\})$是仅含一个元素的集合$\{f^{-1}(b)\}$。因此，$f^{-1}$的两种含义一致。

::: example ex:fun-inverse-root (平方根作为反函数)
函数 $h \colon [0, \infty) \to [0, \infty)$、$h(x) = x^2$由 @pit:fun-domain-codomain-matter可知是双射。它的反函数是 $h^{-1}(y) = \sqrt{y}$。确实，对 $x \geq 0$，$\sqrt{x^2} = x$成立；对 $y \geq 0$，$(\sqrt{y})^2 = y$成立。在整个 $\mathbb{R}$ 上，第一个方程不成立：$\sqrt{(-3)^2} = 3$。
:::

如果 $f \colon \mathbb{R} \to \mathbb{R}$ 或其中一部分有反函数，那么 $f^{-1}$ 的图像就是 $f$ 的图像关于直线 $y = x$ 的对称图形。点 $(a, b)$ 在 $f$ 的图像上，当且仅当 $b = f(a)$ 成立，也就是 $a = f^{-1}(b)$ 成立，也就是 $(b, a)$ 在 $f^{-1}$ 的图像上。关于 $y = x$ 的对称会交换两个坐标。@fig:inverse-mirror 用正方形和平方根来说明这一点。

::: figure fig:inverse-mirror {fig=f1-inverse-mirror width=0.5}
$y = x^2$ 的图像（其中 $0 \leq x \leq 2$），以及它的反函数 $y = \sqrt{x}$ 的图像。第一个图像上的点 $(1.5, 2.25)$ 和第二个图像上的点 $(2.25, 1.5)$ 关于虚线 $y = x$ 对称。
:::

::: proposition prop:fun-inverse-composite (复合函数的反函数)
如果$f \colon A \to B$和$g \colon B \to C$是双射，则$(g \circ f)^{-1} = f^{-1} \circ g^{-1}$。
:::

::: proof
由 @cor:fun-comp-bijective 可知，复合函数 $g \circ f$ 是双射，所以它有反函数。我们验证 $f^{-1} \circ g^{-1}$ 满足 @def:inverse-function 中的两个方程。利用结合律，
$$ (f^{-1} \circ g^{-1}) \circ (g \circ f) = f^{-1} \circ (g^{-1} \circ g) \circ f = f^{-1} \circ \operatorname{id}_B \circ f = f^{-1} \circ f = \operatorname{id}_A , $$
同样地，$(g \circ f) \circ (f^{-1} \circ g^{-1}) = \operatorname{id}_C$。由于逆元是唯一的，因此它是 $f^{-1} \circ g^{-1}$。
:::

你先穿袜子，再穿鞋子。要撤销这个过程，就要先脱鞋子，再脱袜子。顺序相反，正如该命题所示。

## 左逆与右逆

一个非双射的函数没有反函数。但它可以在一侧被另一个函数抵消。

::: definition def:left-inverse (左逆与右逆)
设 $f \colon A \to B$。如果 $g \circ f = \operatorname{id}_A$，那么函数 $g \colon B \to A$ 是 $f$ 的**左逆**。如果 $f \circ h = \operatorname{id}_B$，那么函数 $h \colon B \to A$ 是 $f$ 的**右逆**。
:::

“左”指的是$g$在$g \circ f$中的位置。一个反函数既是左逆又是右逆。

::: proposition prop:left-inverse-injective (单边逆)
设 $f \colon A \to B$。

1. 如果$f$有左逆，则$f$是单射的。
2. 如果$f$有右逆，则$f$是满射。
:::

::: proof
1. 设$g$为左逆，且设$f(a) = f(a')$。则$a = g(f(a)) = g(f(a')) = a'$。
2. 设$h$为右逆，且设$b \in B$。则$a = h(b)$满足$f(a) = f(h(b)) = b$。
:::

这是 @thm:bijective-iff-inverse 的证明中第一部分的两个半段。反过来也成立，但需要一个条件和一个新想法。@fig:left-right-inverse 同时展示这两种情况。

::: figure fig:left-right-inverse {fig=f1-left-right-inverse width=0.95}
(a) 单射 $f$（黑色）和它的左逆 $g$（彩色）。函数 $g$ 把 $f(1) = a$ 送回到 1，把 $f(2) = b$ 送回到 2，并把不是 $f$ 的值的元素 $c$ 送到 1。(b) 满射 $f$（黑色）和它的右逆 $h$（彩色）。对 $B$ 中的每个元素，函数 $h$ 选出一个被 $f$ 映射到它的元素：$h(b) = 3$，不过 $h(b) = 2$ 也可以。
:::

设 $f \colon A \to B$ 是单射，且 $A$ 至少有一个元素 $a_0$。我们构造一个左逆 $g$。对 $f$ 的值域中的 $b$，恰好有一个 $a$ 满足 $f(a) = b$，我们令 $g(b) = a$。对不在值域中的 $b$，我们令 $g(b) = a_0$。那么对每个 $a \in A$，都有 $g(f(a)) = a$。处理值域外的元素时需要元素 $a_0$，而条件 $A \neq \varnothing$ 保证了它的存在。（从 $\varnothing$ 到 $B$ 的空函数是单射，但当 $B \neq \varnothing$ 时，不存在从 $B$ 到 $\varnothing$ 的函数。）

设 $f \colon A \to B$ 是满射。要构造右逆 $h$，我们必须对每个 $b \in B$，从非空集合 $f^{-1}(\{b\})$ 中选出一个元素 $h(b)$。当 $B$ 是有限集时，我们一个一个地选。当 $B$ 是无限集时，我们需要一次作出无穷多个选择，而通常的集合公理无法证明这是可能的，除非再加一条公理。这条额外的公理就是选择公理：对任意一族非空集合，都存在一个函数，从每个集合中选出一个元素。@exr:fun-right-inverse-choice 要求你用它来构造右逆。

::: check chk:fun-inverses
1. 求$f \colon \mathbb{R} \to \mathbb{R}$、$f(x) = 5 - 2x$的逆，并验证@def:inverse-function中的两个方程。
2. 设 $f \colon \{1, 2\} \to \{a, b, c\}$，并给出 $f(1) = c$ 和 $f(2) = a$。求 $f$ 的两个不同的左逆。为什么 $f$ 没有右逆？
3. 设$f \colon \mathbb{R} \to \mathbb{R}$是一个双射。$(f^{-1} \circ f)(7)$是什么？$f^{-1}(f^{-1}(f(f(7))))$是什么？
:::
