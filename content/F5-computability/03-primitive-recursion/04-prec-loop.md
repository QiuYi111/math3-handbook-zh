---
title: 循环程序
---

@alg:prec-eval 的循环在开始前就固定了循环次数。只用这种循环的编程语言更清楚地说明了这一点。它的程序不会永远运行，并且恰好计算原始递归函数。

::: definition def:prec-loop-program (循环程序)
一个**循环程序**是寄存器$R_0, R_1, R_2, \dots$上的有限指令列表，每条指令属于四种类型之一：

1. $R_i \leftarrow 0$;
2. $R_i \leftarrow R_i + 1$;
3. $R_i \leftarrow R_j$;
4. $\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$，其中 $Q$ 是循环程序，即循环的*循环体*。

程序按顺序执行指令。循环在开始时读取 $R_i$ 中的数 $n$，并将循环体执行 $n$ 次。循环体内对 $R_i$ 的修改不会改变 $n$。当程序以 $R_1, \dots, R_k$ 中的初值 $x_1, \dots, x_k$ 开始、其余寄存器初值为 $0$，并对每个 $x \in \mathbb{N}^k$ 结束时在 $R_0$ 中得到 $f(x)$，就说程序*计算* $f \colon \mathbb{N}^k \to \mathbb{N}$。
:::

::: lean def:prec-loop-program
:::

程序的*深度*是循环相互嵌套的最大层数，无循环的程序深度为 $0$。每个循环程序都会停机，这通过对程序的归纳证明：不含循环的指令只需一步，而循环会把一个会停机的程序执行固定次数。因此，循环程序计算任意 $k \ge 1$ 个自变量的全函数。

::: algorithm alg:prec-loop (运行一个LOOP程序)
输入：循环程序 $p$ 和寄存器 $r$。输出：结束时的寄存器，以及执行的指令数。

1. $s \leftarrow 0$
2. 对于$p$中的每一条指令$I$，按顺序：$s \leftarrow s + 1$，和
   - 若 $I$ 是 $R_i \leftarrow 0$、$R_i \leftarrow R_i + 1$ 或 $R_i \leftarrow R_j$，按它的指示修改 $r$；
   - 若 $I$ 是 $\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$，设 $n \leftarrow r_i$，并按本算法对 $r$ 运行 $Q$ $n$ 次，把它的计数加到 $s$ 中
3. 返回 $r$ 和 $s$
:::

该包的函数`RunLoop`负责完成此操作。当循环开始时，循环算作一条指令：

```go file=examples/F5/prec/loop.go region=loop
// RunLoop runs a LOOP program on the registers r and returns the number of
// instructions it executes, counting a loop once on entry. The number of
// passes of a loop is read once, when the loop starts, so changes to its
// register inside the body do not change it.
func RunLoop(p []LInstr, r []int) int {
    steps := 0
    for _, in := range p {
        steps++
        switch in.Op {
        case LZero:
            r[in.R] = 0
        case LInc:
            r[in.R]++
        case LCopy:
            r[in.R] = r[in.S]
        case LLoop:
            for n := r[in.R]; n > 0; n-- {
                steps += RunLoop(in.Body, r)
            }
        }
    }
    return steps
}
```

程序 AddL 是 $R_0 \leftarrow R_1$ 后接 $\mathrm{LOOP}\ R_2\ \mathrm{DO}\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$，深度为 $1$。MultL 清空 $R_0$，并在 $R_2$ 的循环内嵌套一个关于 $R_1$ 的循环，深度为 $2$。@fig:prec-loop 设置阶乘程序 FactL，与 @prop:prec-arithmetic 的递归并列。它的外层循环是 $y$ 上的递归，两个内层循环是乘法。对输入 $4$，它执行 $63$ 条指令：$4$ 条在外层循环之外，第 $y$ 次循环中 $4 + y\bigl(1 + (y - 1)!\bigr)$ 条，当 $y = 1, 2, 3, 4$ 时分别为 $6$、$8$、$13$ 和 $32$。

::: figure fig:prec-loop {fig=f5-prec-loop width=1.0}
左边是深度为$3$的LOOP程序FactL。在外部循环的第$y$次遍历之前，$R_0 = (y - 1)!$。该遍历将$1$加到$R_2$上，因此$R_2 = y$，将$R_0$保存在$R_3$中，清空$R_0$，并将$R_3$加到$R_0$上，共执行$R_2$次，因此$R_0 = y \cdot (y - 1)! = y!$。右边是该程序所遵循的递归过程，以及在输入$4$的每次遍历后寄存器$R_2$和$R_0$的状态。该运行共执行$63$条指令。
:::

## LOOP 计算原始递归函数

::: theorem thm:prec-loop (循环程序与原始递归) {lean="none: this library has no LOOP programs yet"}
一个函数$f \colon \mathbb{N}^k \to \mathbb{N}$是原始递归的，当且仅当某个LOOP程序能计算它。
:::

::: proof
*原始递归函数都有LOOP程序。* 对项作归纳：对每个元数为$k$的项$t$，构造一个程序$P_t$，它计算$t$，并且使$R_1, \dots, R_k$保持不变。用$P_t$表示寄存器$R_0, \dots, R_{m_t}$。

- $\operatorname{zero}$是$R_0 \leftarrow 0$；$\operatorname{succ}$是$R_0 \leftarrow R_1$，$R_0 \leftarrow R_0 + 1$；$\operatorname{proj}^k_i$是$R_0 \leftarrow R_i$。
- 要将程序$P$作为子程序在给定寄存器上运行，先把它的寄存器改名为新的寄存器，再将这些寄存器全部清空。把参数复制到改名后的$R_1, \dots, R_k$，运行该程序，再把它的$R_0$复制到需要的值的位置。清空之后，无论之前各轮运行在寄存器里留下了什么，子程序都会像从@def:prec-loop-program开始运行一样启动。
- 对于$g \circ (f_1, \dots, f_l)$：在$R_1, \dots, R_k$上作为子程序运行$P_{f_1}, \dots, P_{f_l}$，并将结果存入新的寄存器$S_1, \dots, S_l$；然后在$S_1, \dots, S_l$上作为子程序运行$P_g$，其结果存入$R_0$。
- 对于元数为$k + 1$的$\operatorname{Rec}(f, g)$：在$R_1, \dots, R_k$上作为子程序运行$P_f$，把结果存入一个新寄存器$H$；设置一个新寄存器$Y \leftarrow 0$；然后
$$ \mathrm{LOOP}\ R_{k + 1}\ \mathrm{DO}\ \ H \leftarrow P_g(R_1, \dots, R_k, Y, H);\ \ Y \leftarrow Y + 1\ \ \mathrm{END}, $$
其中，循环体的第一条指令作为子程序运行$P_g$；最后$R_0 \leftarrow H$。该循环执行$y = x_{k + 1}$次遍历，经过第$i$次遍历后，由归纳法可知$H = h(x, i)$和$Y = i$。形式$\operatorname{Rec}(a, g)$从$H \leftarrow 0$开始，包含$a$条指令$H \leftarrow H + 1$。

在每种情况下，程序仅写入$R_0$和新的寄存器，因此不会改变$R_1, \dots, R_k$。

*循环程序计算原始递归函数。* 让$P$计算$f$，且仅使用寄存器$R_0, \dots, R_m$中的寄存器，以$m \ge k$为初始值。写出一个寄存器值向量$r = (r_0, \dots, r_m)$，并让$P(r)$表示$P$从$r$开始运行后的向量。我们通过关于$P$的归纳法证明，每个分量$r \mapsto P(r)_j$，作为$m + 1$个参数的函数，是原始递归的。

- 三个简单指令会改变一个成分，变为$0$，变为$r_i + 1$或变为$r_j$，并保持其他成分：每个成分是投影、常量或某个投影的后继。
- 空程序保留每个组件，因此每个组件都是一个投影。
- 当$n \ge 2$时，列表$I_1 \cdots I_n$先运行$I_1$，再运行其余部分，所以结果的每个分量都是各部分分量的复合。
- 对于$\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$，设$Q$具有原始递归成分$q_0, \dots, q_m$。用@prop:prec-coding、$c(r) = \operatorname{code}(r_0, \dots, r_m)$将向量编码为一个数。迭代$G(r, 0) = c(r)$和
$$ G(r, t + 1) = \operatorname{code}\bigl(q_0(e_1, \dots, e_{m + 1}), \dots, q_m(e_1, \dots, e_{m + 1})\bigr), \quad e_j = \operatorname{entry}(G(r, t), j), $$
是一个原始递归，且通过关于$t$的归纳法可知，$G(r, t)$是$Q$从$r$开始运行$t$次的编码。循环恰好运行$Q$$r_i$次，其结果的分量为$\operatorname{entry}(G(r, r_i), j + 1)$，这些分量都是原始递归的。

所以 $f(x) = P(0, x_1, \dots, x_k, 0, \dots, 0)_0$是 $P$的一个成分与投影及常数 $0$的复合。
:::

两个方向是翻译，它们保持结构：递归变为循环，循环变为递归。一个循环程序比一个表达式更容易编写，而一个表达式通过归纳法更易于推理。

## 深度

深度为$1$的循环执行加法，如 AddL。深度为$2$时执行乘法，如 MultL，并且已经给出$2^x$：程序 Pow2L 先设置$R_0 \leftarrow 1$，然后重复$x$次：把$R_0$复制到$R_2$，再通过内层循环把$R_2$加到$R_0$上。深度为$3$时给出幂的塔。Meyer 和 Ritchie 按深度将 LOOP 程序分类，并证明程序的深度限制了它所计算函数的增长速度和运行时间[@meyer1967]。深度越大，可表示的函数严格越多。@sec:prec-ackermann从另一侧给出了同样的增长，其函数的增长速度超过任何固定深度。

::: check chk:prec-loop
1. 程序$R_0 \leftarrow R_1$和$\mathrm{LOOP}\ R_1\ \mathrm{DO}\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$计算什么？如果程序体中也包含$R_1 \leftarrow R_1 + 1$会怎样？
2. 编写一个深度为$1$、用于$\operatorname{pred}(x)$的 LOOP 程序。（提示：保留计数器的最后两个值。）
3. 计算FactL在输入$0$、$1$和$2$上的指令数量。
:::
