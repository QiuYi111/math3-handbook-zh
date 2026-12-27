---
title: 不动点与递归
---

递归定义在右边给所定义的函数命名，而 λ-项没有名字。出路是把定义看成一个方程：阶乘是这样一个映射的不动点，它把 $f$ 映射到 $\lambda n.\, \text{if } n = 0 \text{ then } 1 \text{ else } n \cdot f(n - 1)$。

::: theorem thm:lcalc-fixed-point (不动点定理)
对每个项 $F$，都存在项 $X$ 使 $F X =_\beta X$。这样的 $X$ 之一是 $\mathsf{Y} F$，其中
$$ \mathsf{Y} = \lambda f.\, (\lambda x.\, f (x x))(\lambda x.\, f (x x)). $$ {#eq:lcalc-y}
:::

::: proof
设 $W = \lambda x.\, F (x x)$。则 $\mathsf{Y} F \to_\beta W W \to_\beta F (W W)$，且 $F (\mathsf{Y} F) \to_\beta F (W W)$。所以 $\mathsf{Y} F$ 和 $F (\mathsf{Y} F)$ 有公共的归约结果 $F (W W)$，从而 $F (\mathsf{Y} F) =_\beta \mathsf{Y} F$。
:::

::: lean thm:lcalc-fixed-point
:::

一个闭合项 $Z$，若对每个 $F$ 都有 $Z F =_\beta F (Z F)$，就称为**不动点组合子**。$\mathsf{Y}$ 是丘奇的不动点组合子。

::: proposition prop:lcalc-y-combinator (两个不动点组合子)
1. $\mathsf{Y}$ 是不动点组合子，但对变量 $g$ 而言，$\mathsf{Y} g$ 不能归约到 $g (\mathsf{Y} g)$。
2. 图灵项 $\Theta = A A$，其中 $A = \lambda x f.\, f (x x f)$，是不动点组合子，满足 $\Theta F \twoheadrightarrow_\beta F (\Theta F)$，只需 $2$ 步。
:::

::: proof
1. 设 $V = \lambda x.\, f (x x)$，于是 $\mathsf{Y} = \lambda f.\, V V$，再设 $W = V[g/f]$。对归约的长度归纳，$\mathsf{Y} g$ 的每个归约结果都是对某个 $k \ge 0$ 的 $(\lambda f.\, f^k (V V))\, g$ 或 $g^k (W W)$。这些都不是 $g (\mathsf{Y} g)$。
2. $\Theta F = A A F \to_\beta (\lambda f.\, f (A A f)) F \to_\beta F (A A F) = F (\Theta F)$.
:::

::: lean prop:lcalc-y-combinator
:::

@fig:lcalc-y 画出了两者。

::: figure fig:lcalc-y {fig=f5-lcalc-y width=1.0}
左：$\mathsf{Y} g$ 和 $g (\mathsf{Y} g)$ 不能互相归约，但都能到达 $g (W W)$，其中 $W = \lambda x.\, g (x x)$：分别在 $2$ 步和 $1$ 步内完成。右：图灵项 $\Theta g$ 在 $2$ 步内到达 $g (\Theta g)$，所以展开过程是一个归约。
:::

## 递归

现在，递归定义就是一个不动点。以阶乘为例，设
$$ \mathsf{F} = \lambda f n.\, \mathsf{if}\, (\mathsf{iszero}\, n)\, c_1\, (\mathsf{mult}\, n\, (f\, (\mathsf{pred}\, n))), \qquad \mathsf{fact} = \mathsf{Y}\, \mathsf{F}. $$ {#eq:lcalc-fact}
于是 $\mathsf{fact} =_\beta \mathsf{F}\, \mathsf{fact}$，所以 $\mathsf{fact}\, c_0 =_\beta c_1$；而对 $n \ge 1$
$$ \mathsf{fact}\, c_n =_\beta \mathsf{if}\, (\mathsf{iszero}\, c_n)\, c_1\, (\mathsf{mult}\, c_n\, (\mathsf{fact}\, (\mathsf{pred}\, c_n))) =_\beta \mathsf{mult}\, c_n\, (\mathsf{fact}\, c_{n - 1}). $$
对$n$、$\mathsf{fact}\, c_n =_\beta c_{n!}$归纳，并由@thm:lcalc-unique-normal-form可得$\mathsf{fact}\, c_n \twoheadrightarrow_\beta c_{n!}$。@fig:lcalc-factorial表示步数。

阿克曼-佩特函数（@def:prec-ackermann）甚至有一个不用不动点组合子写成的项：$\mathsf{ack} = \lambda m.\, m\, (\lambda f n.\, n f (f c_1))\, \mathsf{succ}$对迭代函数进行迭代（@exr:lcalc-ackermann）。

::: figure fig:lcalc-factorial {fig=f5-lcalc-factorial width=1.0}
在对数刻度上，从$\mathsf{fact}\, c_n$归约到$c_{n!}$的正常序步骤数，对应$n \le 6$，从$12$到$666\,652$。虚线是$n!$：步骤增长稍快一些，因为$c_{n!}$写的是$n!$个$f$的应用。
:::

此处需要正常求值顺序：应用顺序会在$\lambda f$的$\mathsf{Y}$下展开，并无限展开其$V V$。先求值参数的语言会将递归调用包裹在$\lambda$中。

::: check chk:lcalc-fixed-points
1. 用$\Theta$，以$X =_\beta X\, a$求出$X$项。
2. 为什么带有$\mathsf{I} = \lambda x.\, x$的项$\mathsf{Y}\, \mathsf{I}$没有标准形？
:::
