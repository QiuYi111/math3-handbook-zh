---
title: 数字、真值和序对
---

丘奇把数字 $n$ 编码为把某件事做 $n$ 次的动作。

::: definition def:lcalc-church-numeral (丘奇数)
对 $n \in \mathbb{N}$，$n$ 的**丘奇数**是
$$ c_n = \lambda f x.\, f^n x, $$ {#eq:lcalc-numeral}
其中 $f^0 x = x$ 且 $f^{n + 1} x = f (f^n x)$。于是 $c_0 = \lambda f x.\, x$、$c_1 = \lambda f x.\, f x$ 和 $c_2 = \lambda f x.\, f (f x)$。
:::

::: lean def:lcalc-church-numeral
:::

数字是正规形，所以由 @thm:lcalc-unique-normal-form，两个不同的数字不 β-相等。由于 $c_n F A \twoheadrightarrow_\beta F^n A$，这些运算是
$$ \begin{aligned} \mathsf{succ} &= \lambda n f x.\, f (n f x), & \mathsf{add} &= \lambda m n f x.\, m f (n f x), \\ \mathsf{mult} &= \lambda m n f.\, m (n f), & \mathsf{exp} &= \lambda m n.\, n m. \end{aligned} $$ {#eq:lcalc-arith}

::: proposition prop:lcalc-arithmetic (数字的算术运算) {lean="none: the proof follows the reductions of the terms for every numeral, and it is long"}
对所有 $m, n \in \mathbb{N}$：$\mathsf{succ}\, c_n \twoheadrightarrow_\beta c_{n + 1}$，$\mathsf{add}\, c_m c_n \twoheadrightarrow_\beta c_{m + n}$，$\mathsf{mult}\, c_m c_n \twoheadrightarrow_\beta c_{m n}$，且对 $n \ge 1$ 有 $\mathsf{exp}\, c_m c_n \twoheadrightarrow_\beta c_{m^n}$。
:::

::: proof
$\mathsf{succ}\, c_n \twoheadrightarrow_\beta \lambda f x.\, f (c_n f x) \twoheadrightarrow_\beta \lambda f x.\, f (f^n x)$，它就是 $c_{n + 1}$。$\mathsf{add}\, c_m c_n \twoheadrightarrow_\beta \lambda f x.\, c_m f (c_n f x) \twoheadrightarrow_\beta \lambda f x.\, f^m (f^n x)$，它就是 $c_{m + n}$。$\mathsf{mult}\, c_m c_n \twoheadrightarrow_\beta \lambda f.\, c_m (c_n f)$，以及 $c_n f \twoheadrightarrow_\beta \lambda y.\, f^n y$。把它对 $x$ 应用 $m$ 次，得到 $f^{m n} x$，所以 $\mathsf{mult}\, c_m c_n \twoheadrightarrow_\beta c_{m n}$。

对于幂，$\mathsf{exp}\, c_m c_n \twoheadrightarrow_\beta \lambda f.\, c_m (c_m (\cdots (c_m f)))$，其中有 $n$ 个 $c_m$；对 $k \ge 1$ 用归纳法，把 $k$ 个拷贝作用于 $f$ 可归约到 $\lambda y.\, f^{m^k} y$，与 $\mathsf{mult}$ 的情形相同。
:::

对 $n = 0$，幂运算给出 $\lambda x.\, x$，而不是 $c_1$（@exr:lcalc-exp-zero）。在正规序下，$\mathsf{succ}\, c_2$ 需 $3$ 步，$\mathsf{add}\, c_2 c_3$ 需 $6$ 步，$\mathsf{mult}\, c_2 c_3$ 需 $7$ 步，$\mathsf{exp}\, c_2 c_3$ 需 $16$ 步；而应用序需 $10$ 步。@fig:lcalc-numerals 追踪了 $c_2 c_2$ 的过程。

::: figure fig:lcalc-numerals {fig=f5-lcalc-numerals width=1.0}
$c_2 c_2$ 即幂 $2^2$ 的正规序归约，共 $6$ 步。每一步被收缩的红基都加了下划线。若两个约束变量的名字相同，就用撇号给其中一个改名。
:::

::: algorithm alg:lcalc-church (数字的输入与输出)
输入：$n \in \mathbb{N}$，或一个项 $t$。输出：$c_n$，或带有 $t = c_n$ 的 $n$，或“不是数字”。

1. 要构造 $c_n$，把 $f$ 作用于 $x$ $n$ 次，并在前面加上 $\lambda f x$
2. 要读出 $t = \lambda f x.\, B$，去掉外层并把 $f (\cdot)$ 在 $B$ 中计数，再检查剩下的部分是 $x$
:::

`church.go` 中的 `Numeral` 和 `Int` 做的就是这件事。

## 真值与数对

真值被编码为在两个参数之间做选择：
$$ \mathsf{true} = \lambda x y.\, x, \quad \mathsf{false} = \lambda x y.\, y, \quad \mathsf{if} = \lambda b x y.\, b x y, \quad \mathsf{iszero} = \lambda n.\, n (\lambda z.\, \mathsf{false})\, \mathsf{true}. $$ {#eq:lcalc-bool}
于是 $\mathsf{if}\, \mathsf{true}\, M N \twoheadrightarrow_\beta M$ 和 $\mathsf{if}\, \mathsf{false}\, M N \twoheadrightarrow_\beta N$。测试 $\mathsf{iszero}\, c_0$ 归约为 $\mathsf{true}$，$\mathsf{iszero}\, c_{n + 1}$ 归约为 $\mathsf{false}$。

序对是一个等待选择器的项：
$$ \mathsf{pair} = \lambda x y p.\, p x y, \quad \mathsf{fst} = \lambda p.\, p\, \mathsf{true}, \quad \mathsf{snd} = \lambda p.\, p\, \mathsf{false}. $$ {#eq:lcalc-pair}
于是 $\mathsf{fst}\, (\mathsf{pair}\, a b) \twoheadrightarrow_\beta a$ 和 $\mathsf{snd}\, (\mathsf{pair}\, a b) \twoheadrightarrow_\beta b$。

## 前驱

给一个数加一很容易，但一个数无法把 $f$ 应用的次数减少一次。克林在 1932 年找到了办法：在序对上迭代，并保留前一个值。设
$$ \mathsf{next} = \lambda p.\, \mathsf{pair}\, (\mathsf{snd}\, p)\, (\mathsf{succ}\, (\mathsf{snd}\, p)), \qquad \mathsf{pred} = \lambda n.\, \mathsf{fst}\, (n\, \mathsf{next}\, (\mathsf{pair}\, c_0 c_0)). $$ {#eq:lcalc-pred}

::: proposition prop:lcalc-predecessor (前驱) {lean="none: the proof follows the reductions of the terms for every numeral, and it is long"}
$\mathsf{pred}\, c_0 \twoheadrightarrow_\beta c_0$，且对每个 $n$ 有 $\mathsf{pred}\, c_{n + 1} \twoheadrightarrow_\beta c_n$。
:::

::: proof
设 $P_0 = \mathsf{pair}\, c_0 c_0$。对 $k \ge 1$ 归纳得 $\mathsf{next}^k P_0 =_\beta \mathsf{pair}\, c_{k - 1} c_k$，因为 $\mathsf{next}\, (\mathsf{pair}\, a\, c_k) =_\beta \mathsf{pair}\, c_k c_{k + 1}$。由于 $c_{n + 1}\, \mathsf{next}\, P_0 \twoheadrightarrow_\beta \mathsf{next}^{n + 1} P_0$，得到 $\mathsf{pred}\, c_{n + 1} =_\beta \mathsf{fst}\, (\mathsf{pair}\, c_n c_{n + 1}) =_\beta c_n$ 和 $\mathsf{pred}\, c_0 =_\beta \mathsf{fst}\, P_0 =_\beta c_0$。数字是正规形，所以由 @thm:lcalc-unique-normal-form 的第 3 部分，每个 $=_\beta$ 都化为 $\twoheadrightarrow_\beta$。
:::

$\mathsf{pred}\, c_3$ 在正规序下需 $36$ 步，在应用序下需 $43$ 步，因为应用序会归约序对中未使用的值。

::: check chk:lcalc-numerals
1. 将 $\mathsf{succ}\, c_1$ 归约为正规形，写出每一步。
2. 证明 $\mathsf{if}\, (\mathsf{iszero}\, c_2)\, M N \twoheadrightarrow_\beta N$。
:::
