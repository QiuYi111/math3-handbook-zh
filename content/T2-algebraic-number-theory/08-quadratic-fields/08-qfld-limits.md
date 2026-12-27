---
title: 同余的局限
---

对$n = 5$，素数$x^2 + ny^2$由同余式给出。对$n = 14$，主属有两个类，即$x^2 + 14y^2$和$2x^2 + 7y^2$的类。更精细的同余式能把它们区分开吗？

## 同样的剩余

::: proposition prop:qfld-same-residues (同一属中的形式取相同的剩余。) {lean="none: the proposition uses the genera of binary quadratic forms, which Mathlib does not have"}
设$f$和$g$是同一属中的形式，并设$N \geq 1$。对每个值$f(x, y)$，都有值$g(x_1, y_1) \equiv f(x, y) \pmod N$。
:::

::: proof
设$f$为理想$\mathfrak{a}$的形式。由@thm:qfld-genus可知，理想$g$的类是$[\mathfrak{a}]^+([\mathfrak{c}]^+)^2$，对应某个理想$\mathfrak{c}$。形式$\mathfrak{c}$有一个与$N$互素的正数值，这是在@sec:qfld-genus中关于$d$的论证所得。因此，由@lem:qfld-values可知，可取$\mathfrak{c} \subseteq \mathcal{O}_K$，且$k = \operatorname{N}\mathfrak{c}$与$N$互素。理想$\mathfrak{c}$的类与$\mathfrak{c}'$的类互为逆类，所以$g$等价于形式$\mathfrak{b} = \mathfrak{a}\mathfrak{c}/\mathfrak{c}'$。该理想具有范数$\operatorname{N}\mathfrak{a}$，且包含$\mathfrak{a}\mathfrak{c} \supseteq \mathfrak{a}\mathfrak{c}\mathfrak{c}' = k\mathfrak{a}$。

设$kl \equiv 1 \pmod N$，设$\xi \in \mathfrak{a}$是具有$f(x, y) = \operatorname{N}(\xi)/\operatorname{N}\mathfrak{a}$的元素。则$kl\xi$在$\mathfrak{b}$中。所以$g$取值为$\operatorname{N}(kl\xi)/\operatorname{N}\mathfrak{b} = (kl)^2f(x, y) \equiv f(x, y) \pmod N$。
:::

如果一个同余关系表明某个$f$的值不是$g$的值，那么$f$和$g$属于不同的属。从这个意义上说，属理论就是同余关系的全部解答。

## 模 56 同余的素数

该命题涉及所有数值。对于素数及模数 $56$，一个表格即可。每个主类的剩余属于两种形式的素数。

| $p$模$56$ | $1$ | $9$ | $15$ | $23$ | $25$ | $39$ |
|---|---|---|---|---|---|---|
| 最小质数 $x^2 + 14y^2$ | $281$ | $233$ | $127$ | $23$ | $137$ | $151$ |
| 最小质数 $2x^2 + 7y^2$ | $113$ | $401$ | $71$ | $79$ | $193$ | $263$ |

所以，模$56$的同余关系无法将这两种形式的素数区分开来。没有素数同时具有这两种形式，因为两种形式的类是不同的，且每种形式都是其自身的逆（@lem:qfld-values）。

另有某种因素将它们区分开来。一个素数$p \neq 2, 7$的形式为$x^2 + 14y^2$当且仅当
$$ \left(\frac{-14}{p}\right) = 1 \quad\text{and}\quad (x^2 + 1)^2 \equiv 8 \pmod p \ \text{ has a solution.} $$ {#eq:qfld-fourteen}
第一个条件说明$p$在$K$中分裂。第二个条件要求一个次数为$4$的多项式的模$p$的根。这是类域论的一个定理，我们不给出证明[@cox2013]。我们仅进行验证。对于$p = 23$，有$8 \equiv 10^2$和$10 - 1 = 3^2$，所以$x = 3$是一个解。对于$p = 79$，$8$的平方根是$\pm 18$。数字$17$和$-19$不是模$79$的平方数，因此无解。这与$23 = 3^2 + 14$和$79 = 2 \cdot 6^2 + 7$一致。

::: check chk:qfld-limits
1. 素数$71$和$127$在模$56$的意义下属于同一类。求它们的形式。
2. 检验 @eq:qfld-fourteen 是否成立 $p = 71$。
3. 对于$d = -20$，证明不同属中的两种形式没有共同的、与$20$互素的模$20$剩余。为什么这不与@prop:qfld-same-residues矛盾？
:::
