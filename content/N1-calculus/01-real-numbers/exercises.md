---
title: 练习
---

::: exercise exr:reals-abs-inequalities {level=1}
把满足每个不等式的实数$x$所构成的集合写成区间或区间的并。

1. $\lvert x + 1 \rvert < 3$.
2. $\lvert 3x - 2 \rvert \ge 4$.
3. $\lvert x \rvert < \lvert x - 4 \rvert$.
4. $\lvert x - 1 \rvert + \lvert x + 2 \rvert \le 5$.
:::

::: exercise exr:reals-sup-inf-sets {level=1}
求每个集合的上确界和下确界（如果存在），并说明它们是最大值还是最小值。

1. $\{ 1/n : n = 1, 2, 3, \dots \}$.
2. $\{ (n - 1)/(n + 1) : n = 1, 2, 3, \dots \}$.
3. $\{ x \in \mathbb{R} : x^2 < 3x \}$.
4. $\{ (-1)^n (1 - 1/n) : n = 1, 2, 3, \dots \}$.
5. $\{ x \in \mathbb{Q} : x^3 < 8 \}$.
:::

::: exercise exr:reals-order-axioms {level=1}
用@def:reals-ordered-field中的公理和@prop:reals-order-rules中的推理规则证明每一个命题。每一步注明所使用的规则名称。

1. 如果 $0 < x < 1$，那么 $0 < x^2 < x$。
2. 如果 $x < y$，那么 $x < (x + y)/2 < y$。
3. 如果$x \ge 0$，$y \ge 0$和$x^2 < y^2$，那么$x < y$。
:::

::: exercise exr:reals-floor {level=1}
1. 计算 $\lfloor 3.99 \rfloor$、$\lfloor -3.01 \rfloor$、$\lfloor 100/7 \rfloor$ 和 $\lfloor -100/7 \rfloor$。
2. 证明对每个实数$x$和每个整数$n$，都有$\lfloor x + n \rfloor = \lfloor x \rfloor + n$。
3. 求实数$x$和$y$，利用$\lfloor x + y \rfloor \neq \lfloor x \rfloor + \lfloor y \rfloor$。
:::

::: exercise exr:reals-sup-sum {level=2}
设$A$和$B$是实数的非空集合，定义$A + B = \{ a + b : a \in A, b \in B \}$。证明：若$A$和$B$有上界，则$\sup (A + B) = \sup A + \sup B$。
:::

::: exercise exr:reals-irrationals-dense {level=2}
证明无理数在$\mathbb{R}$中稠密：对任意实数$x < y$，都存在无理数$z$，使得$x < z < y$成立。对$x/\sqrt{2}$和$y/\sqrt{2}$使用@thm:reals-rationals-dense。
:::

::: exercise exr:reals-reverse-triangle {level=2}
证明对任意实数$x$和$y$，都有$\bigl\lvert \lvert x \rvert - \lvert y \rvert \bigr\rvert \le \lvert x - y \rvert$。举一个不等式严格成立的例子，并用文字说明何时取等号。
:::

::: exercise exr:reals-sup-scaled {level=2}
设$A$是实数的非空有界集合，$c$是实数。令$cA = \{ ca : a \in A \}$。证明：当$c > 0$时$\sup (cA) = c \sup A$成立；当$c < 0$时$\sup (cA) = c \inf A$成立。
:::

::: exercise exr:reals-epsilon-room {level=2}
1. 设$x$和$y$为实数，且假设$x \le y + \varepsilon$对每一个$\varepsilon > 0$成立。证明$x \le y$。
2. 由此推出：若对每一个$\varepsilon > 0$，都有$\lvert x - y \rvert < \varepsilon$，则$x = y$。
3. $\mathbb{Q}$中的第一个命题在有理数$x$、$y$和$\varepsilon$下是否成立？
:::

::: exercise exr:reals-complex-not-ordered {level=2}
证明复数域$\mathbb{C}$不存在满足规则 O1 到 O4 的序。对元素$i$使用@prop:reals-order-rules的第3部分。
:::

::: exercise exr:reals-interval-uncountable {level=2}
设$a < b$。证明区间$[a, b]$和$(a, b)$是不可数的。使用映射$t \mapsto a + (b - a)t$和@thm:reals-uncountable。
:::

::: exercise exr:reals-sqrt-digits {level=2 compute=true}
1. 使用函数`SqrtBisect`（见@sec:real-roots），或自己编写精确有理数程序，把$\sqrt{2}$算到小数点后30位。根据界$(b - a)/2^k$，从$[1, 2]$出发需要多少步？
2. 将测试 $m^2 < x$ 改为 $m^3 < x$，并计算 2 的立方根，精确到 20 位小数。
3. 输出第10、50和100步后左端点的分母的位数。它如何增长？
:::

::: exercise exr:reals-bisection-proof {level=3}
设$x > 0$，设$[a_k, b_k]$为@alg:reals-bisection-sqrt给出的区间，从$a_0 = 0$和$b_0 = 1 + x$出发。设$y$为@prop:reals-nested-intervals所给出的公共点。证明$y^2 = x$，不使用@thm:reals-nth-root。先估计$b_k^2 - a_k^2$。
:::

::: exercise exr:reals-nested-implies-complete {level=3}
设$F$是一个具有阿基米德性质的有序域：对每个$x \in F$，存在自然数$n$使$n > x$。假设在$F$中，每个嵌套的闭有界区间序列都有公共点。证明$F$是完备的。从有上界的非空集合$A$出发，将区间$[a, b]$二等分，使$a$不是$A$的上界，而$b$是上界。
:::

::: exercise exr:reals-rational-functions {level=3}
设$F$为实多项式分式$p(t)/q(t)$构成的域，其中$q \neq 0$。当$p$和$q$的首项系数同号时，称$p/q$为正；当$g - f$为正时，规定$f < g$。

1. 证明这是良定义的：把$p/q$换成$(rp)/(rq)$时，符号不变。
2. 证明这个序满足 O1 至 O4。
3. 证明对每个自然数$n$都有$t > n$，并且$\{1, 2, 3, \dots\}$在$F$中没有最小上界。
:::

::: exercise exr:reals-diagonal {level=3}
用小数给出@thm:reals-uncountable的另一种证明。从$[0, 1)$中的数列$x_1, x_2, \dots$出发，定义$y = 0.d_1 d_2 d_3 \dots$：若$x_n$的第$n$位小数不是5，取$d_n = 5$；若是5，取$d_n = 4$。证明$y$不在该数列中。证明中在何处用到$y$不含数字0或9？
:::

::: exercise exr:reals-unique-outline {level=3}
设$F$和$G$为有序域，$\phi : F \to G$为满足$\phi(x + y) = \phi(x) + \phi(y)$、$\phi(xy) = \phi(x)\phi(y)$和$\phi(1) = 1$的映射。

1. 证明对$x \neq 0$，有$\phi(0) = 0$、$\phi(-x) = -\phi(x)$和$\phi(x^{-1}) = \phi(x)^{-1}$。
2. 证明对所有整数$m$和$n \ge 1$都有$\phi(m/n) = m/n$，其中左边的$m/n$是$F$中的元素，右边的是$G$中的元素。
3. 假设 $F = G = \mathbb{R}$。证明 $\phi$保持顺序，利用 $x \ge 0$当且仅当 $x$是平方数，然后证明 $\phi(x) = x$对所有 $x$成立。
:::

::: exercise exr:reals-dedekind {level=4 source=rudin1976}
用@sec:constructions-of-r中的戴德金分割构造$\mathbb{R}$。定义分割的序、和与积。证明这些分割构成满足完备性公理的有序域，且映射$r \mapsto r^*$保持和、积与序。可参考鲁丁第一章的附录@rudin1976。
:::

## 讨论一下

- 与同伴讨论：为什么完备性公理谈论的是集合而不是数？如果有的话，能用哪个关于单个数的陈述来代替它？
- 向朋友解释为什么$0.999\dots = 1$，要用嵌套区间，不用无限小数的算术。
- 讨论计算机是否能存储一个实数。`SqrtBisect`存储了什么，它能告诉你关于$\sqrt{2}$的什么信息？
- 给别人讲“任意两个实数之间都有有理数”的证明。让他们画出步长为$1/n$、针对$x = 0.3$和$y = 0.35$的网格。
- 小项目：阅读戴德金关于连续性的论文@dedekind1872。在结尾附近，他说在引入分割之前，没有人证明过$\sqrt{2} \cdot \sqrt{3} = \sqrt{6}$。写半页纸，说明他发现的缺口，并用@thm:reals-nth-root证明这个等式。
