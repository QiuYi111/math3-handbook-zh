---
title: 练习
---

在这些练习中，$k$是域，$P = k[x_1, \dots, x_n]$，除非另外指定变量的顺序，否则$x_1 > \dots > x_n$与$x > y > z$在每一种顺序下都成立。

::: exercise exr:grob-order-quadrics {level=1}
写出$x, y, z$中次数为$2$的六个单项式，分别按字典序、次数字典序（grlex）和次数反字典序（grevlex）从大到小排列。三个列表中哪两个相同？第三个列表中哪些单项式交换了位置？
:::

::: exercise exr:grob-two-remainders {level=1}
在次数字典序（grlex）下工作。分别按列表中两种顺序，写出$x^2y + xy^2 + y^2$除以$xy - 1$和$y^2 - 1$的全部步骤。然后同样按两种顺序，用同两个多项式除$x^2y^2$。从$x^2y^2$的两个余式中找出$(xy - 1, y^2 - 1)$的一个元素。
:::

::: exercise exr:grob-leading {level=1}
设$I = (y - x^2, z - x^3)$。求两个生成元在以$x > y > z$为顺序的字典序和次数字典序下的首项，以及以$z > y > x$为顺序的字典序下的首项。在哪些情况下它们生成$\operatorname{in}(I)$？
:::

::: exercise exr:grob-well-ordered {level=2}
1. 设$>$是$P$上单项式的全序，且满足@def:grob-monomial-order中的性质1。证明：$>$是良序当且仅当对每个单项式$x^\alpha$都有$x^\alpha \ge 1$。
2. 在$k[x, y]$中，当$a + b\sqrt{2} > c + d\sqrt{2}$时规定$x^ay^b > x^cy^d$。证明这就是单项式序。$y$在$x$的幂中处于什么位置？
:::

::: exercise exr:grob-unique-remainder {level=2}
固定一个单项式序和$P$的一个理想$I$，令$W$为标准单项式的$k$-线性张成。

1. 证明$P = I \oplus W$，且模$I$的余式是$P$到$W$上的投影。因此它对$f$是$k$-线性的。再证明$fg$与$f$、$g$的余式之积有相同的余式。
2. 设$G$是$I$中有限个非零元素组成的集合。假设每个$f \in I$除以$G$后，在$G$的某种顺序下的余数为$0$；这个顺序可以依赖于$f$。证明$G$是$I$的格罗布纳基。
:::

::: exercise exr:grob-s-pair {level=2}
计算$xy - 1$与$y^2 - 1$在字典序下的S-多项式，以及它除以这两个多项式的余式。为什么这表明它们不是它们所生成理想的格罗布纳基？当$a, b \in k$取什么值时，$\{xy - a, y^2 - b\}$是格罗布纳基？
:::

::: exercise exr:grob-reduced-example {level=2}
设$k[x, y]$（按字典序）中的理想为$I = (xy - 1, y^2 - 1)$。证明约化格罗布纳基为$\{x - y, y^2 - 1\}$。求$\dim_k k[x, y]/I$，并求$x^2y + xy^2 + y^2$、$x + y + 1$和$2x + 1$模$I$的余式。
:::

::: exercise exr:grob-node {level=2}
设$k[t, x, y]$中的理想为$I = (x - t^2 + 1,\ y - t^3 + t)$。求字典序下（$t > x > y$）的约化格罗布纳基，并由此得出$I \cap k[x, y] = (x^3 + x^2 - y^2)$。若$2 \ne 0$属于$k$，曲线$y^2 = x^3 + x^2$的节点对应哪两个$t$值？
:::

::: exercise exr:grob-quotient {level=2}
设 $I$ 是 $P$ 的理想，且 $f \in P$ 非零。证明 $(I : f) = \{g/f : g \in I \cap (f)\}$ 和 $h_1/f, \dots, h_s/f$ 生成 $(I : f)$，当且仅当 $h_1, \dots, h_s$ 生成 $I \cap (f)$。计算 $(I : x)$ 和 $(I : y)$ 在 $I = (x^2, xy)$ 属于 $k[x, y]$ 时的值。
:::

::: exercise exr:grob-division {level=3}
在@thm:grob-division中，商不唯一。设$f_1, \dots, f_s$非零。证明：对每个$f \in P$，恰有一种$q_1, \dots, q_s, r$的选择满足$f = \sum_i q_i f_i + r$，并具有以下两条性质：$r$的任何一项都不被任何一个$\mathrm{LM}(f_i)$整除；对一切$j < i$，$q_i\,\mathrm{LM}(f_i)$的任何一项都不被$\mathrm{LM}(f_j)$整除。由此得出：用固定的列表作除法时，商和余式关于$f$是$k$-线性的。
:::

::: exercise exr:grob-criterion {level=3}
设$g_1, \dots, g_s \in P$非零，并令$L_{ij}$为$\mathrm{LM}(g_i)$与$\mathrm{LM}(g_j)$的最小公倍数。若只要$a_l \ne 0$，就有$S(g_i, g_j) = \sum_l a_l g_l$，且$\mathrm{LM}(a_l g_l) < L_{ij}$，则称数对$(i, j)$为*好*的。

1. 证明：一对是好的，当且仅当$S(g_i, g_j)$有标准表示。证明：若所有对都是好的，则$\{g_1, \dots, g_s\}$是$(g_1, \dots, g_s)$的格罗布纳基。
2. 假设$\mathrm{LM}(g_l)$整除$L_{ij}$，且对$(i, l)$和$(l, j)$都是好的。证明$(i, j)$是好的。对@fig:grob-buchberger中的五个多项式$g_1, \dots, g_5$，找出五对无需检验的对。
:::

::: exercise exr:grob-reduced {level=3}
1. 设$G$是$I$的格罗布纳基。首先，只要存在另一个$g' \in G$使得$\mathrm{LM}(g')$整除$\mathrm{LM}(g)$，就删去元素$g$。然后依次用各元素除以其余元素的余式替换该元素，并把它们化为首一多项式。证明所得结果是约化格罗布纳基。
2. 判断$(y - x^2, z - x^3)$和$(x^2 - y, xy - z)$在$k[x, y, z]$中是否相等。
3. 设$K$是一个包含$k$的域，设$IK$是$K[x_1, \dots, x_n]$中由$I$生成的理想。证明$I$与$IK$具有相同的约化格罗布纳基，且$IK \cap P = I$。
:::

::: exercise exr:grob-elimination {level=3}
设$0 < l < n$。若每个包含$x_1, \dots, x_l$中任意一个变量的单项式都大于$x_{l + 1}, \dots, x_n$中的每个单项式，则称$P$上的单项式序具有对$l$的*消去性质*。

1. 证明：对此顺序和这个$l$，@thm:grob-elimination成立。
2. 先比较$x_1, \dots, x_l$中的总次数；若总次数相等，则用 grevlex。证明这是一个具有对$l$的消去性质的单项式序。
3. 理想$(y - x^2, z - x^3)$在 grevlex（$x > y > z$）下的约化格罗布纳基为$\{x^2 - y, xy - z, y^2 - xz\}$。证明这一点。把它的元素与$k[y, z]$中的理想$I_1$作比较。
:::

::: exercise exr:grob-finite {level=3}
设$G$是理想$I \ne P$的一个格罗布纳基。

1. 证明：$P/I$对$k$的维数有限，当且仅当对每个$i$，$x_i$的某个幂是$G$中某元素的首项式。
2. 在这种情况下，证明$I$在$\overline{k}^n$中至多有$\dim_k P/I$个零点。对于$m$个不同的点，找出定义在$\overline{k}$上的多项式，使其在其中一个点处为$1$，在其余点处为$0$。
3. 求$(x^3 - y^2, xy^2 - x)$在$\overline{k}^2$中的零点，并将其个数与@fig:grob-staircase中的维度$8$比较。假设$k$中的$6 \ne 0$成立。
:::

::: exercise exr:grob-buchberger-thesis {level=4 source=buchberger1965}
阅读布赫伯格论文第5节和第6节的内容，了解如何从所有单项式的乘积得到生成元对，以及哪些生成元对可以被跳过。

1. 证明他的法则：若$\mathrm{LM}(f)$和$\mathrm{LM}(g)$无公共变量，则$S(f, g)$可由$f$和$g$标准表示。
2. 本论文的第一个例子是理想$(x^2 - 2y + x,\ xz - z,\ z^2 - 2z + y)$，属于$\mathbb{Q}[x, y, z]$，变量有其他名称。在grlex顺序下运行算法，并列出规则跳过的配对。求出约化格罗布纳基以及$\mathbb{Q}[x, y, z]/I$的一个基。
:::

::: exercise exr:grob-mayr-meyer {level=4 source=mayrmeyer1982}
1. 对$n \ge 2$和$d \ge 2$，设$I = (x_1 - x_2^d,\ x_2 - x_3^d,\ \dots,\ x_{n - 1} - x_n^d)$。求字典序和 grevlex 序下的约化格罗布纳基，以及每种情况下的最大次数。
2. 第1部分中的次数关于$n$是指数级的。阅读迈尔和梅耶如何迫使次数达到关于$n$的双指数级。把他们的下界与上界@eq:nlst-hermann作比较。
:::

::: exercise exr:grob-compute {level=2 compute=true}
编写一个有理系数的 Buchberger 算法程序。计算$(y - x^2, z - x^3)$在字典序（$x > y > z$）下的约化格罗布纳基，并与@eq:grob-cubic-lex作比较。再计算它在字典序（$z > y > x$）下的约化格罗布纳基。解释两者大小的差异。
:::

::: exercise exr:grob-lean {level=2 lean=true}
用 Lean 和 Mathlib 证明@thm:grob-division。其中，`m.degree f`是$\mathrm{LM}(f)$在单项式序`m`下的指数，当$f = 0$时它为$0$。符号`≼[m]`按`m`的顺序比较指数，而指数上的`≤`表示一个单项式整除另一个单项式。

```lean
import Mathlib

open scoped MonomialOrder

example (F σ : Type*) [Field F] (m : MonomialOrder σ) (s : ℕ)
    (b : Fin s → MvPolynomial σ F) (hb : ∀ i, b i ≠ 0) (f : MvPolynomial σ F) :
    ∃ (q : Fin s → MvPolynomial σ F) (r : MvPolynomial σ F),
      f = ∑ i, q i * b i + r ∧
      (∀ i, m.degree (b i * q i) ≼[m] m.degree f) ∧
      ∀ c ∈ r.support, ∀ i, ¬ m.degree (b i) ≤ c := by
  sorry
```
:::
