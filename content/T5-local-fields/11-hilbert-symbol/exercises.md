---
title: 练习
---

::: exercise exr:lqfm-six-fifteen {level=1}
在$\mathbb{Q}$的每个位$v$处计算$(6, 15)_v$。有多少个符号的值是$-1$？
:::

::: exercise exr:lqfm-two-three-five {level=1}
$2x^2 + 3y^2 = 5z^2$在$\mathbb{Q}_2$、$\mathbb{Q}_3$和$\mathbb{Q}_5$上是否有非平凡零点？$2x^2 + 3y^2 = z^2$是否同样如此？
:::

::: exercise exr:lqfm-invariants-three {level=1}
求$\langle 1, 2, 3 \rangle$在$\mathbb{Q}_3$上的$d$和$\varepsilon$。该形式是各向同性的吗？
:::

::: exercise exr:lqfm-steinberg {level=1}
写出解，证明$(a, -a) = 1$对$a \in K^\times$成立，且$(a, 1 - a) = 1$对$a \neq 0, 1$成立。由此得出：若$a + b \neq 0$，则$(a, b) = (a + b, -ab)$。
:::

::: exercise exr:lqfm-forms-five {level=2}
列出$\mathbb{F}_5$上秩为$2$的二次型，直到等价。对每个形式，分别在每个$c \in \mathbb{F}_5$下，求满足$Q(x, y) = c$的$(x, y) \in \mathbb{F}_5^2$的个数。
:::

::: exercise exr:lqfm-two-squares {level=2}
$\mathbb{Q}_p^\times$中的哪些数是$\mathbb{Q}_p$中两个平方数之和？分别对$p \equiv 1$和$p \equiv 3$的情形模$4$，并考虑$p = 2$。
:::

::: exercise exr:lqfm-real {level=2}
1. 在$\mathbb{C}$和$\mathbb{R}$上求符号$(a, b)$。对这些域，@thm:lqfm-symbol成立吗？
2. 设$Q$是实二次型，其对角形式中有$s$个负项。用@eq:lqfm-epsilon定义$\varepsilon(Q)$，其中符号取在$\mathbb{R}$上。由第1部分，@thm:lqfm-hasse-invariant的证明对$\mathbb{R}$也成立。用$s$表示$\varepsilon(Q)$。对于哪些$n$，秩、$d$和$\varepsilon$能决定$\mathbb{R}$上的等价类？
:::

::: exercise exr:lqfm-infinitely-many {level=2}
设$K$是特征不为$2$的无限域，并设$Q$是$K$上秩为$n \geq 2$的非退化迷向形式。若两个零点互为倍数，就视为同一零点。证明：$Q$在$n = 2$时恰有两个零点，在$n \geq 3$时有无穷多个。
:::

::: exercise exr:lqfm-ones-threes {level=2}
在什么$p$下，$\langle 1, 1 \rangle$和$\langle 3, 3 \rangle$在$\mathbb{Q}_p$上等价？
:::

::: exercise exr:lqfm-quaternary-three {level=2}
求一个在$\mathbb{Q}_3$上的秩为$4$且无非平凡零点的对角形式。用同余证明，并用$d$和$\varepsilon$验证。
:::

::: exercise exr:lqfm-cancellation-integers {level=2}
若在$\mathbb{Z}$上，一个条目在$\mathbb{Z}$中且行列式为$\pm1$的矩阵可将一个形式变为另一个形式，则这两个形式等价。

1. 证明$2xy + z^2$与$x^2 + y^2 - z^2$在$\mathbb{Z}$上等价。
2. 证明$2xy$和$x^2 - y^2$在$\mathbb{Z}$上不等价。
3. 为何这说明@thm:lqfm-cancellation在$\mathbb{Z}$上为假？
:::

::: exercise exr:lqfm-gaussian {level=3}
设$K = \mathbb{Q}_2(i)$，其中$i^2 = -1$、$\pi = 1 + i$和$\eta = 3 + 2i$。

1. 证明 $5$、$i$、$\eta$ 和 $\pi$ 是向量空间 $K^\times/K^{\times 2}$ 的一组基。提示：从 $K$ 到 $\mathbb{Q}_2$ 的范数将平方映射到平方。
2. 证明对所有$a, b$，$(5, b) = (-1)^{v_K(b)}$和$(a, a) = 1$成立。
3. 使用$\pi = 1 - i^3$和$\eta = 1 - i\pi^3$求出$(i, \pi)$和$(i\pi, \eta)$。找出基的符号表。
:::

::: exercise exr:lqfm-nine-variables {level=3}
Chevalley-Warning 定理 [@serre1973，第 I 章] 指出：若$f_1, \dots, f_r$是$\mathbb{F}_q$上$n$个变量的无常数项多项式，且$\sum \deg f_i < n$，则它们有非$0$的公共零点。设$Q_1$和$Q_2$是$9$个变量在$K = \mathbb{F}_q((t))$上的二次型。证明它们有非平凡公共零点。提示：先把系数看成$t$中的多项式，再找坐标是次数小于$m$的多项式的零点。
:::

::: exercise exr:lqfm-class-count {level=3}
设$K$是$\mathbb{Q}_2$的次数为$d$的扩张。对每个$n \geq 1$，求$K$上秩为$n$的二次型的等价类个数，以及秩为$n \geq 1$的所有各向异性等价类的个数。
:::

::: exercise exr:lqfm-other-convention {level=3}
设 $\tilde\varepsilon(\langle a_1, \dots, a_n \rangle) = \prod_{i \leq j}(a_i, a_j)$。证明 $\tilde\varepsilon(Q) = \varepsilon(Q) \cdot (-1, d(Q))$。写出 @eq:lqfm-hasse-sum 及 @thm:lqfm-isotropy 的条件，用于 $n = 2, 3, 4$ 与 $\tilde\varepsilon$。
:::

::: exercise exr:lqfm-even-clifford {level=4 source=lam2005}
设$K$为特征不等于$2$的域，设$Q$和$Q'$为秩为$3$、判别式为$1$的型。证明$Q \cong Q'$当且仅当它们的克利福德代数的偶部$\operatorname{Cl}^0(Q)$和$\operatorname{Cl}^0(Q')$同构（@exr:talg-even-clifford）。
:::

::: exercise exr:lqfm-compute-random {level=2 compute=true}
选择 $1000$ 形式中的 $\langle a, b, c \rangle$，其条目是从 $-1000$ 到 $1000$ 中随机选取的整数，不包含 $0$。在 $\mathbb{Q}_2$ 上对每种形式进行分类，并统计每类出现的次数。有多少种形式是各向同性的？解释你预期的比例。
:::

::: exercise exr:lqfm-lean-three-squares {level=2 lean=true}
在Lean中证明$\langle 1, 1, 1 \rangle$在$\mathbb{Q}_2$上没有非平凡零点。将坐标除以绝对值最大的坐标，考察模$4$的余数，并使用映射`PadicInt.toZModPow 2`。

```lean
import Mathlib.NumberTheory.Padics.RingHoms

example (x y z : ℚ_[2]) (h : x ^ 2 + y ^ 2 + z ^ 2 = 0) :
    x = 0 ∧ y = 0 ∧ z = 0 := by
  sorry
```
:::

::: lean exr:lqfm-lean-three-squares
:::

## 谈谈它

- 三人分别判断$\langle 1, 2, 5, 10 \rangle$在$\mathbb{Q}_5$上是否有零点。一个用同余，一个用$d$和$\varepsilon$，另一个用四元数。每人会写下什么？谁还能回答$\mathbb{Q}_2$的问题？
- 在有限域上，一个数和秩就能决定二次型的等价类。在$\mathbb{Q}_p$上需要两个量，在$\mathbb{R}$上则由符号决定。你认为在$\mathbb{Q}$上会怎样？
- 看@fig:lqfm-table中$5$那一行，对应$\mathbb{Q}_2$的情形；再看@fig:lqfm-norms中$\mathbb{Q}_2(\sqrt5)$那一行。这两处共同说明了域的什么性质？
- 一位朋友找到$x$，满足$x_1^2 + x_2^2 + x_3^2 \equiv 0 \pmod{2^{20}}$，并说该形式在$\mathbb{Q}_2$上是各向同性的。你会问什么问题？
- *教学* 用五分钟说明为什么$x^2 + y^2 = 3z^2$在$\mathbb{Q}_2$和$\mathbb{Q}_3$上没有零，先用同余关系解释，再用符号说明。让听众自己完成$x^2 + y^2 = 7z^2$。
- 项目：将程序扩展到域 $\mathbb{Q}_2(i)$，并使用表 @exr:lqfm-gaussian。如何从有限位数字中找出一个数在此基下的幂？
