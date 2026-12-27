---
title: 每种类型一个程序
---

在简单类型λ演算中，项的类型写在项里面。原子$o$上的恒等项是$\lambda x{:}o.x$，类型为$o \to o$；$o \to o$上的恒等项是$\lambda x{:}o \to o.x$，是另一个项。复合、对中两元素的交换，以及列表上的每个函数，都对每种类型各有一份副本，这些副本只在标签上不同。每份副本的计算都一样：擦去类型后，所有恒等项都是$\lambda x.x$。

Lean 不是这样做的。它库里的恒等函数只声明一次，如 `def id {α : Sort u} (a : α) : α := a`，而 `id 3`、`id true` 和 `id id` 都能通过类型检查。类型 `α` 是 `id` 的一个参数，用大括号写出，因为 Lean 会从另一个参数推断出它。

系统 F 把类型参数变成演算的一部分。类型可以是一个变量 $X$；项可以接受一个类型作为参数，写作 $\Lambda X.M$；项也可以应用到一个类型上，写作 $M\,[A]$。恒等项是
$$ \mathrm{id} = \Lambda X.\lambda x{:}X.x \quad\text{of the type}\quad \forall X.X \to X, $$
而 $\mathrm{id}\,[A]$ 是每种类型 $A$ 上的恒等项 $\lambda x{:}A.x$。类型 $\forall X.X \to X$ 说的是：对每个类型 $X$，都有一个从 $X$ 到 $X$ 的函数。

复合也是这类项的一个，只有这一个：
$$ \begin{aligned} \mathrm{comp} &= \Lambda X.\Lambda Y.\Lambda Z.\lambda g{:}Y \to Z.\lambda f{:}X \to Y.\lambda x{:}X.g\,(f\,x) \\ &:\ \forall X.\forall Y.\forall Z.(Y \to Z) \to (X \to Y) \to X \to Z. \end{aligned} $$
系统 F 中一个项的类型能说明这个项做什么，因为该类型要在每个类型上以同样的方式工作。@sec:sysf-parametricity把这一点讲得更精确。

吉拉德在1972年发现这个演算，把它作为二阶逻辑的证明项系统，并命名为系统 F [@girard1972]。雷诺兹在1974年把它作为多态λ演算发现，在这种语言里一个程序能在多种类型上使用 [@reynolds1974]。这正是第三章 Curry-Howard 对应关系的两面，本章两者都会用到。
