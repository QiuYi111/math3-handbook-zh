---
title: 有限、整与准有限
---

## 直线上的三条曲线

看三个到直线$\mathbb{A}^1_k = \operatorname{Spec} k[t]$的态射（@fig:mph-finite）。

- 抛物线$\operatorname{Spec} k[t, x]/(x^2 - t)$。方程$x^2 = t$关于$x$是首一的，所以没有根趋于无穷。
- 双曲线$\operatorname{Spec} k[t, x]/(tx - 1)$。当$t$趋于$0$时，$t$上方的点趋于无穷远。
- 一条直线与一条竖直线的并，$\operatorname{Spec} k[t, x]/(tx)$。在$t = 0$上方有一整条直线。

三者都是有限型。对第一个，环$k[t] \oplus k[t]x$是$k[t]$上的有限生成模。

::: figure fig:mph-finite {fig=g13-mph-finite width=0.95}
三个到直线的态射。左图：有限态射，每个纤维中至多两个点。在$t < 0$上方，纤维是一个点，其剩余域为$\mathbb{C}$，实图像中未体现这一点。中图：纤维有限，但像不是闭集。右图：纤维无限。
:::

::: definition def:mph-finite (有限、整与准有限态射)
设$f : X \to Y$是概形间的态射。

1. $f$是**有限态射**，如果它是仿射的，并且对于$Y$的每一个仿射开集$V$，$\mathcal{O}_X(f^{-1}(V))$都是有限$\mathcal{O}_Y(V)$-代数。这意味着它作为@def:intx-finite-algebra的模是有限生成的。
2. 称$f$为**整态射**，如果它是仿射的，且对$Y$的每个仿射开集$V$，$\mathcal{O}_X(f^{-1}(V))$在$\mathcal{O}_Y(V)$的像上是整的。
3. $f$是一个**准有限态射**，如果它是有限型的，并且每个纤维只有有限多个点。
:::

::: lean def:mph-finite
:::

在 G7 中，有限态射是满足同样仿射开集条件的簇态射（@def:vdim-finite）。@thm:schm-varieties把一种概念对应到另一种。

::: pitfall pit:mph-finite-words (有限与有限型)
“有限”说的是模的生成元，“有限型”说的是代数的生成元。点上的直线$\operatorname{Spec} k[x] \to \operatorname{Spec} k$是有限型，但不是有限型中的“有限”，因为$1, x, x^2, \dots$在$k$上线性无关。
:::

::: proposition prop:mph-finite-local (有限性与整性的判别法)
1. 要证明$f : X \to Y$是有限态射或整态射，只需对$Y$的一个仿射开覆盖的每个成员检验该条件。
2. 有限态射和整态射在复合与基变换下保持；准有限态射在复合下保持。
3. 态射是有限态射，当且仅当它是整态射且是有限型的。
:::

::: proof
1. 我们用@lem:mph-communication。“仿射”这一部分由@thm:mph-affine-local给出。设$V = \operatorname{Spec} A$，$f^{-1}(V) = \operatorname{Spec} B$。*向下*成立，因为模$B$的生成元生成$B_a$作为$A_a$上的代数，而首一方程仍为首一。对*向上*，设$a_1, \dots, a_n$生成理想$A$。

   设每个$B_{a_i}$在$A_{a_i}$上有限。我们取来自$B$的生成元，对每个$i$只取有限多个。令$M \subseteq B$为所有这些生成元生成的$A$-模。则对所有$i$，$(B/M)_{a_i} = 0$，所以$B = M$是有限生成模。

   设每个$B_{a_i}$在$A_{a_i}$上整，且设$b \in B$。由有限情形，代数$A[b]$在$A$上有限，因为每个$A_{a_i}[b]$在$A_{a_i}$上有限。所以$b$在$A$的像上整（@thm:intx-integral-criteria）。
2. 由第1部分，这是关于代数的问题。若$b_1, \dots, b_m$生成$A$-模$B$，且$c_1, \dots, c_n$生成$B$-模$C$，则乘积$b_ic_j$生成$A$-模$C$。整扩张按@prop:intx-tower构成塔。若$b_1, \dots, b_m$在$A$上生成$B$，则$b_i \otimes 1$在$A'$上生成$B \otimes_A A'$。若$B$在$A$上整，则元素$b \otimes 1$在$A'$上整，且它们生成代数$B \otimes_A A'$。对准有限态射用@prop:mph-finite-type-permanence，并注意有限多个有限集的并是有限的。
3. 这是@prop:intx-tower的代数版本：有限代数是整的，而有限生成的整代数是有限的。你可以在@exr:mph-lean中用 Lean 证明它。
:::

::: lean prop:mph-finite-local
:::

::: proposition prop:mph-finite-closed (有限态射是闭的，且纤维有限)
设$f : X \to Y$是概形间的态射。

1. 若$f$是整的，则对$X$的每个闭子集$Z$，$f(Z)$在$Y$中是闭集。
2. 若$f$有限，则$f$准有限。若$\mathcal{O}_Y(V)$-模$\mathcal{O}_X(f^{-1}(V))$由$n$个元素生成，则$V$中每一点上方的纤维至多有$n$个点。纤维中的每一点在该纤维中都是闭点。
:::

::: proof
1. $Y$的一个子集是闭集，当且仅当它与每个开覆盖元素的交集在该元素上为闭集。因此设$Y = \operatorname{Spec} A$、$X = \operatorname{Spec} B$和$Z = V(J)$。令$I$为$J$在$A$中的原像。则$A/I \to B/J$是单射，且$B/J$在$A/I$上是整的。由@thm:intx-lying-over知，$A$的每个包含$I$的素理想都是$B$中某个包含$J$的素理想的原像。所以$f(Z) = V(I)$是闭集。
2. 一个有限代数必为有限型。设$y \in V$和$B = \mathcal{O}_X(f^{-1}(V))$。纤维是$\operatorname{Spec} F$，其中$F = B \otimes \kappa(y)$，它是$\kappa(y)$上的向量空间，维数至多为$n$。对$F$的任一素理想$\mathfrak{q}$，整环$F/\mathfrak{q}$在域$\kappa(y)$上是整的，故由@prop:intx-field知它是一个域。所以所有素理想都是极大的，所有点都是闭点。若$\mathfrak{q}_1, \dots, \mathfrak{q}_r$是不同的极大理想，则由@thm:rcrt-crt知$F \to F/\mathfrak{q}_1 \times \dots \times F/\mathfrak{q}_r$是满射。右边维数至少为$r$，故$r \le n$。
:::

::: lean prop:mph-finite-closed
:::

有限态射的基变换仍是有限的，因此闭集在每次基变换后的像仍为闭集。第六章为此性质赋予名称，并以此构建了恰当态射的概念。

::: example ex:mph-root-five (整数上的有限态射)
设$X = \operatorname{Spec}\mathbb{Z}[\sqrt{5}]$，其中$\mathbb{Z}[\sqrt{5}] = \mathbb{Z}[x]/(x^2 - 5)$。作为$\mathbb{Z}$上的模，该环有基$1, \sqrt{5}$。所以$X \to \operatorname{Spec}\mathbb{Z}$是有限态射，且每个素理想$p$上的纤维是$\mathbb{F}_p$上一个$2$维代数的谱。

| $p$ | $x^2 - 5$ 模 $p$ | 纤维 |
| --- | --- | --- |
| $2$ | $(x + 1)^2$ | 一个二重点 |
| $3$|不可约|一个点，其剩余域含$9$个元素 |
| $5$ | $x^2$ | 一个二重点 |
| $11$ | $(x - 4)(x + 4)$ | 两个点 |

维数$2$总是存在：体现在点的个数上、剩余域中，或幂零函数中。在@sec:mph-normal中，我们看到$2$上和$5$上的二重点的区别。
:::

## 准有限是比较弱的条件

::: example ex:mph-hyperbola (准有限但非有限)
1. 双曲线$tx = 1$到$t$直线的投影是到开集$D(t)$的同构。所以它就是把去掉$0$的直线包含到整条直线中。所有纤维至多有一个点，且该态射是有限型的。它的像$D(t)$不是闭集，所以由@prop:mph-finite-closed知它不是有限态射。
2. 具有闭像的准有限态射一定是有限态射吗？不一定。在源中补上缺失的点：令$X$为$D(t)$与点$\{0\}$的不交并。则$X \to \mathbb{A}^1_k$是双射且准有限。若它是有限态射，则它在$X$的闭子集$D(t)$上的限制将有闭像，矛盾。
:::

## 各性质之间的关系图

后三节中的性质如@fig:mph-table所示相互蕴含。闭浸入是有限态射（@exr:mph-closed-immersion-finite）。有限等价于整且有限型，而整态射按定义是仿射的。仿射态射是准紧的。没有任何箭头可以反向。

::: figure fig:mph-table {fig=g13-mph-table width=0.95}
态射的性质。箭头表示第一个性质蕴含第二个性质。箭头上的文字是满足第二个性质、但不满足第一个性质的态射。这里$D(t)$是去掉原点的直线，$\mathbb{A}^2 \setminus 0$是去掉原点的平面，$\overline{\mathbb{Q}}$是代数数域，"pt" 是$\operatorname{Spec} k$。
:::

其中两个例子还表明，左列与右列之间没有缺失箭头。域$\overline{\mathbb{Q}}$在$\mathbb{Q}$上是整的，且它不是有限型的，因为有限生成的代数扩张次数有限。包含映射$\mathbb{A}^2 \setminus 0 \to \mathbb{A}^2$是准有限的，但不是仿射的。

::: check chk:mph-finite
1. $\operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$是有限的吗？它是准有限的吗？$\operatorname{Spec}\mathbb{F}_2 \to \operatorname{Spec}\mathbb{Z}$呢？
2. 证明 $\operatorname{Spec} k[\varepsilon] \to \operatorname{Spec} k$ 与 $\varepsilon^2 = 0$ 的组合是有限且双射的。它是否是同构？
3. 对哪些$n$，态射$\mathbb{A}^1_k \to \mathbb{A}^1_k$，$t \mapsto t^n$，是有限的？一个点上的纤维最多有多少个点？
4. 设$X \to Y$有限，$Y$是诺特环。$X$是诺特环吗？
:::
