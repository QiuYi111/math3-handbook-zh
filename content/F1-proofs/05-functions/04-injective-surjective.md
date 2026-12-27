---
title: 单射函数、满射函数和双射函数
---

在一个有30名学生的班级里，每名学生都有一个座位。是否有两名学生共享一个座位？每个座位是否都被占用？第一个问题询问“学生到座位”的函数是否是单射的，第二个问题则询问它是否是满射的。本节定义这两个性质，说明如何证明它们，并证明函数的复合保持这些性质。

## 单射函数

::: definition def:injective (单射函数)
一个函数$f \colon A \to B$是**单射**的，如果$A$中的不同元素对应不同的值：对所有$a, a' \in A$，
$$ f(a) = f(a') \implies a = a' . $$
单射函数也叫单射（injection），或一一对应函数（one-to-one function）。
:::

这个定义使用了“如果$a \neq a'$则$f(a) \neq f(a')$”的逆否命题。根据第3章，这两种形式表达的意思相同，但带有等式的形式更便于使用。它为证明提供了模板。

- 证明$f$是单射的：设$a, a' \in A$满足$f(a) = f(a')$，可推出$a = a'$。
- 证明$f$不是单射的：找出两个元素$a \neq a'$满足$f(a) = f(a')$。

在箭头图中，如果$B$中没有一个元素收到两条箭头，那么$f$是单射的。

::: example ex:fun-injective-linear (线性函数是单射的。)
设 $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 3x + 2$。设 $x, x' \in \mathbb{R}$ 满足 $f(x) = f(x')$。则 $3x + 2 = 3x' + 2$，所以 $3x = 3x'$，所以 $x = x'$。因此 $f$ 是单射的。
:::

::: example ex:fun-square-not-injective (平方运算在实数上不是单射的。)
设$g \colon \mathbb{R} \to \mathbb{R}$，$g(x) = x^2$。则$g(-1) = g(1) = 1$，而且$-1 \neq 1$，所以$g$不是单射的。但是函数$h \colon [0, \infty) \to \mathbb{R}$，$h(x) = x^2$，是单射的。如果$x, x' \geq 0$且$x^2 = x'^2$，那么$0 = x^2 - x'^2 = (x - x')(x + x')$。因此$x = x'$或$x + x' = 0$。在第二种情况下，$x = x' = 0$，因为这两个数都不小于 0。
:::

第二个例子说明了定义域的重要性。相同的公式在较小的定义域上构成单射函数。

## 满射函数

::: definition def:surjective (满射函数)
一个函数$f \colon A \to B$是**满射**的，如果$B$中的每一个元素都是$f$的取值：对每个$b \in B$，都存在一个$a \in A$使得$f(a) = b$成立。换句话说，值域$f(A)$就是$B$的全部。满射函数也称为满射，或称映射到$B$的函数。
:::

该命题的形式是“对所有$b$，存在$a$”，第二章会告诉你如何证明这类命题。

- 证明$f$是满射：任取$b \in B$，找出一个$a \in A$，使得$f(a) = b$。通常的做法是把方程$f(a) = b$解出$a$，得到$a$。然后检查这个$a$是否属于$A$，并确认它确实满足要求。
- 证明$f$不是满射：找出一个$b \in B$，使得对所有$a \in A$都有$f(a) \neq b$。

在箭头图中，$f$是满射当且仅当$B$中的每一个元素至少收到一条箭头。

::: example ex:fun-surjective-linear (求输入量)
再令$f(x) = 3x + 2$在$\mathbb{R}$上，且令$y \in \mathbb{R}$。我们希望$x$满足$3x + 2 = y$。解得$x = \tfrac{y - 2}{3}$。这是一个实数，且$f(\tfrac{y - 2}{3}) = (y - 2) + 2 = y$。所以$f$是满射的。
:::

::: example ex:fun-integers-maps (两个整数的映射)
1. $d \colon \mathbb{Z} \to \mathbb{Z}$, $d(n) = 2n$是单射，因为$2n = 2n'$得出$n = n'$。它不是满射，因为它的值域是偶整数集合，遗漏了$1$。
2. $q \colon \mathbb{Z} \to \mathbb{Z}$, $q(n) = \lfloor n / 2 \rfloor$，其中$\lfloor x \rfloor$是不超过$x$的最大整数。它是满射的，因为$q(2m) = m$对每个$m \in \mathbb{Z}$成立。它不是单射的，因为$q(0) = q(1) = 0$。
:::

## 双射函数

::: definition def:bijective (双射函数)
一个函数若既是单射又是满射，则称为**双射**。这样的函数也称为双射或一一对应。
:::

一个双射$f \colon A \to B$将$A$的元素与$B$的元素配对：$B$中的每一个元素恰好对应一条箭头。函数$f(x) = 3x + 2$在$\mathbb{R}$上是一个双射，由@ex:fun-injective-linear和@ex:fun-surjective-linear可知。@fig:injective-surjective展示了可能出现的四种情况。

::: figure fig:injective-surjective {fig=f1-injective-surjective width=1.0}
四个函数。(a) 单射：右边的元素都不接收两条箭头，但$b$没有收到任何箭头。(b) 满射：右边的每个元素都收到箭头，而$b$收到两条箭头。(c) 双射：右边的每个元素恰好收到一条箭头。(d) 既不是单射也不是满射。
:::

::: pitfall pit:fun-domain-codomain-matter
问题“$x \mapsto x^2$是否是单射？”在未确定定义域和值域之前没有答案。从$\mathbb{R}$到$\mathbb{R}$的映射既不是单射也不是满射。从$[0, \infty)$到$\mathbb{R}$的映射是单射但不是满射。从$\mathbb{R}$到$[0, \infty)$的映射是满射但不是单射。从$[0, \infty)$到$[0, \infty)$的映射是双射。
:::

对于有限集合，这两个性质说明了集合的大小关系。如果$f \colon A \to B$是单射的，则$A$中元素的取值都不同，因此$B$至少有$\lvert A \rvert$个元素。如果$f$是满射的，则$B$中的每一个元素都是$A$中某个元素的取值，因此$A$至少有$\lvert B \rvert$个元素。所以，只有当两个有限集合的元素个数相等时，才存在它们之间的双射。反过来，这就是抽屉原理：如果$\lvert A \rvert > \lvert B \rvert$，那么从$A$到$B$的任何函数都不是单射的。第10章将大小比较推广到无限集合，以双射作为工具。

## 复合保持这些性质

::: proposition prop:comp-injective (多个单射函数的复合仍是单射函数。)
如果$f \colon A \to B$和$g \colon B \to C$是单射的，则$g \circ f$是单射的。
:::

::: proof
令 $a, a' \in A$与 $(g \circ f)(a) = (g \circ f)(a')$，即 $g(f(a)) = g(f(a'))$。由于 $g$是单射的，故 $f(a) = f(a')$。由于 $f$是单射的，故 $a = a'$。
:::

::: proposition prop:comp-surjective (满射函数复合后仍是满射函数)
如果$f \colon A \to B$和$g \colon B \to C$都是满射的，则$g \circ f$是满射的。
:::

::: proof
设 $c \in C$。由于 $g$是满射，存在一个 $b \in B$使得 $g(b) = c$。由于 $f$是满射，存在一个 $a \in A$使得 $f(a) = b$。则 $(g \circ f)(a) = g(f(a)) = g(b) = c$。
:::

两个证明方向相反。单射的证明从$C$出发，回推至$A$，先使用$g$。满射的证明也从$C$开始，选取$B$中的一个元素，再选取$A$中的一个元素。这两个命题共同得出双射的结论。

::: corollary cor:fun-comp-bijective (双射函数复合后仍是双射函数)
如果$f \colon A \to B$和$g \colon B \to C$都是双射，则$g \circ f$是双射。
:::

::: proof
由@prop:comp-injective可知复合函数是单射，由@prop:comp-surjective可知它是满射。
:::

::: lean cor:fun-comp-bijective
:::

::: check chk:fun-inj-surj
1. 判断$f \colon \mathbb{R} \to \mathbb{R}$、$f(x) = x^3$是否是单射的，以及是否是满射的。利用每个实数都有唯一的实数立方根这一事实。
2. 对$g \colon \mathbb{N} \to \mathbb{N}$，$g(n) = n + 1$做同样的判断。
3. 是否存在从$\{1, 2, 3\}$到$\{a, b\}$的单射函数？是否存在满射函数？
:::
