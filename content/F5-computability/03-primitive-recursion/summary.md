---
title: 本章小结
---

- 初始函数是$\operatorname{zero}$、$\operatorname{succ}$和投影函数$\operatorname{proj}^k_i$。仅用复合运算，只能得到常数和函数$x_i + c$（@def:prec-initial、@sec:prec-initial）。
- 原始递归定义了$h(x, 0) = f(x)$和$h(x, y + 1) = g(x, y, h(x, y))$，也就是一个运行$y$次的循环（@def:prec-primitive-recursion，@eq:prec-schema，@fig:prec-schema）。原始递归函数就是由用复合和递归构造出的项所表示的函数（@def:prec-primitive-recursive，@fig:prec-tree）。它们包括加法、乘法、乘方、阶乘和截断减法（@prop:prec-arithmetic），而且它们都是全函数、可计算的（@alg:prec-eval，@thm:prec-computable）。
- 原始递归谓词对逻辑联结词、有界量词、分情况定义和有界最小化都是封闭的（@def:prec-bounded-minimization，@thm:prec-closure，@fig:prec-bounded）。素数、$p_n$、指数以及第一章中序列的编码都是原始递归的（@prop:prec-nth-prime，@prop:prec-coding）。
- 循环程序中，每个循环的迭代次数在进入时是固定的，它恰好能计算原始递归函数（@def:prec-loop-program，@alg:prec-loop，@thm:prec-loop，@fig:prec-loop）。循环的层数限制函数的增长。
- 同时递归和值域递归（它用到所有先前值）仍属于这一类（@prop:prec-course-of-values）。
- 阿克曼-佩特函数$A$由嵌套递归（@def:prec-ackermann）定义。它的各行是$n + 1$、$n + 2$、$2n + 3$、$2^{n + 3} - 3$，之后是塔形结构（@fig:prec-growth）。带栈的程序可以计算它（@alg:prec-ackermann，@prop:prec-ackermann-computable，@fig:prec-ackermann-stack）。每个原始递归函数都低于某一行的取值（@prop:prec-ackermann-monotone，@thm:prec-ackermann-dominates，@fig:prec-domination），所以$n \mapsto A(n, n)$是全函数且可计算的，但不是原始递归的（@thm:prec-ackermann-not-pr）。
- 给项编号并改变对角线，就得到第二个这样的函数（@thm:prec-diagonal，@fig:prec-diagonal）。没有任何可计算的全函数列表能包含所有可计算的全函数，这就引出了第4章的偏函数。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{zero}$, $\operatorname{succ}$ | 零函数与后继函数 | @sec:prec-initial |
| $\operatorname{proj}^k_i$ | 兰兰对$k$的参数在第$i$个 | @sec:prec-initial |
| $g \circ (f_1, \dots, f_l)$ | $g$与$f_1, \dots, f_l$的复合 | @sec:prec-initial |
| $\operatorname{Rec}(f, g)$, $\operatorname{Rec}(a, g)$ | 由$f$或由数字$a$通过原始递归定义的函数，步长为$g$ | @sec:prec-recursion |
| $x \mathbin{\dot -} y$ | 截断减法，$x - y$若$x \ge y$否则$0$ | @sec:prec-recursion |
| $\operatorname{sg}$, $\overline{\operatorname{sg}}$ | 符号，$0$在$0$处及$1$其他地方，和$1 \mathbin{\dot -} \operatorname{sg}$ | @sec:prec-recursion |
| $\chi_P$ | 命题的指示函数 $P$ | @sec:prec-predicates |
| $\mu y \le z \, [P(x, y)]$ | 最小 $y \le z$ 与 $P(x, y)$，或 $z + 1$ 若不存在 | @sec:prec-predicates |
| $p_n$ | 第$n$个质数，其中$p_0 = 2$ | @sec:prec-predicates |
| $\operatorname{ex}(p, x)$ | $p$在$x$中的指数 | @sec:prec-predicates |
| $\operatorname{cons}$, $\operatorname{hd}$, $\operatorname{tl}$ | 把一个数字放在代码前面，以及第一个条目和其余部分 | @sec:prec-predicates |
| $\overline{h}(x, y)$ | 历史，$h(x, y - 1), \dots, h(x, 0)$的代码 | @sec:prec-course-of-values |
| $A(m, n)$ | 阿克曼-彼得函数 | @sec:prec-ackermann |
| $[t]$ | $t$项的代码 | @sec:prec-diagonal |
| $f_e$ | 第$e$项，arity 为$1$的编码顺序 | @sec:prec-diagonal |
| $d(e)$ | 对角函数 $f_e(e) + 1$ | @sec:prec-diagonal |
