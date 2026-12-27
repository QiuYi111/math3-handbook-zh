---
title: 递归函数是可计算的。
---

@def:murec-partial-recursive的每条规则都是一种由程序构造程序的方法。复合是调用序列，原始递归是运行$y$次的循环，最小化是不断循环，直到得到一个值为$0$的结果。遵循这些规则的编译器完成其余工作。

::: algorithm alg:murec-compile (将一个项编译成寄存器程序)
一个部分递归项 $t$，有 $k$ 个参数。输出：一个寄存器程序，用于计算 $t$ 的函数。

1. 为$t$构建一个宏程序$M$，参数来自$R_1, \dots, R_k$，值来自$R_0$，依据$t$的最后一条规则进行分情况处理：
   - $\operatorname{zero}$: $\mathrm{halt}$; $\operatorname{succ}$: $\mathrm{copy}(1, 0)$, $\mathrm{inc}(0)$, $\mathrm{halt}$; $\operatorname{proj}^k_i$: $\mathrm{copy}(i, 0)$, $\mathrm{halt}$;
   - $g \circ (f_1, \dots, f_l)$: 对 $R_{k + j} \leftarrow F_j(R_1, \dots, R_k)$ 的调用 $j = 1, \dots, l$，然后是 $R_0 \leftarrow G(R_{k + 1}, \dots, R_{k + l})$ 和 $\mathrm{halt}$，其中 $F_j$ 和 $G$ 是由 $f_j$ 和 $g$ 编译得到的程序；
   - $\operatorname{Rec}(f, g)$，其中$y$在$R_k$中，计数器$c = k + 1$，值$h = k + 2$：
     1. $R_h \leftarrow F(R_1, \dots, R_{k - 1})$
     2. $\mathrm{dec}(k, 6)$
     3. $R_h \leftarrow G(R_1, \dots, R_{k - 1}, R_c, R_h)$
     4. $\mathrm{inc}(c)$
     5. 去到第2步
     6. $\mathrm{copy}(h, 0)$
     7. $\mathrm{halt}$
   - $\operatorname{Mu}(f)$，候选值$y = k + 1$和值$v = k + 2$：
     1. $R_v \leftarrow F(R_1, \dots, R_k, R_y)$
     2. $\mathrm{dec}(v, 5)$
     3. $\mathrm{inc}(y)$
     4. 转到第1步
     5. $\mathrm{copy}(y, 0)$
     6. $\mathrm{halt}$
2. 返回$M$按@alg:rgm-expand展开的结果，新寄存器的编号排在$R_k$之后，并排在$M$所命名的每个寄存器之后。
:::

```go file=examples/F5/mu/compile.go region=compile
// Macro returns the macro program of Chapter 1 that computes t, with the
// arguments in R1, ..., Rk and the value in R0 (alg:murec-compile). Each
// part of t is compiled first and called with a line R := f[...]; the
// registers past Rk hold the values of the parts, the counter of a
// recursion and the candidate y of a search.
func Macro(t *Term) regm.MacroProgram {
    k := t.Arity()
    L, H, I, D := regm.L, regm.H, regm.I, regm.D
    args := func(n int) []int { // the registers 1, ..., n
        a := make([]int, n)
        for i := range a {
            a[i] = i + 1
        }
        return a
    }
    switch t.Kind {
    case KZero: // R0 is 0 at the start
        return regm.MacroProgram{L(H())}
    case KSucc:
        return regm.MacroProgram{regm.CopyL(1, 0), L(I(0)), L(H())}
    case KProj:
        return regm.MacroProgram{regm.CopyL(t.I, 0), L(H())}
    case KComp: // R(k+j) := f_j(x), then R0 := g(R(k+1), ..., R(k+l))
        var m regm.MacroProgram
        var ys []int
        for j, f := range t.Sub[1:] {
            m = append(m, regm.CallL(k+1+j, Compile(f), args(k)...))
            ys = append(ys, k+1+j)
        }
        return append(m, regm.CallL(0, Compile(t.Sub[0]), ys...), L(H()))
    case KRec: // y in R(k), the counter c in R(k+1), h in R(k+2)
        c, h := k+1, k+2
        step := append(args(k-1), c, h)
        return regm.MacroProgram{
            regm.CallL(h, Compile(t.Sub[0]), args(k-1)...), // 1: h := f(x)
            L(D(k, 6)), // 2: if y = 0 go to 6, else y := y - 1
            regm.CallL(h, Compile(t.Sub[1]), step...), // 3: h := g(x, c, h)
            L(I(c)),          // 4: c := c + 1
            regm.GotoL(2),    // 5
            regm.CopyL(h, 0), // 6: R0 := h
            L(H()),           // 7
        }
    default: // KMu: the candidate y in R(k+1), the value v in R(k+2)
        y, v := k+1, k+2
        return regm.MacroProgram{
            regm.CallL(v, Compile(t.Sub[0]), append(args(k), y)...), // 1: v := f(x, y)
            L(D(v, 5)),       // 2: if v = 0 go to 5
            L(I(y)),          // 3: y := y + 1
            regm.GotoL(1),    // 4
            regm.CopyL(y, 0), // 5: R0 := y
            L(H()),           // 6
        }
    }
}

// Compile returns the register program of t: the expansion of Macro(t),
// with the fresh registers after the k arguments of t.
func Compile(t *Term) regm.Program {
    return regm.ExpandK(Macro(t), t.Arity())
}
```

步骤2的新寄存器必须在$R_k$之后，即使$M$所命名的寄存器更少。该程序$\mathrm{copy}(2, 0)$，$\mathrm{halt}$仅针对$\operatorname{proj}^3_2$命名的$R_0$和$R_2$。如果其展开将$z = R_3$作为从未增加的寄存器，第三个参数就会落入$z$，从而“跳转”会失败。包`regm`中的函数`ExpandK`会考虑参数的数量。

::: theorem thm:murec-recursive-computable (偏递归函数是可计算的) {lean="none: the proof needs register programs for minimization and composition, which this library has not stated yet"}
每一个部分递归函数在@def:rgm-computable的意义下都是可计算的。@alg:murec-compile的程序可以计算它。
:::

::: proof
对项$t$进行归纳；设$k$为它的参数个数。我们证明步骤1的宏程序$M$计算$t$的函数；@prop:rgm-macro则说明其展开在$R_k$之后的新寄存器上得到同样的结果。归纳假设说，由各部分编译得到的程序$F$、$G$、$F_j$计算各部分的函数。若$F$不终止，则调用$R_s \leftarrow F(\dots)$会永远运行；否则，它把$R_s$设为该值，并且不改变$M$的其他寄存器。

初始函数：$R_0$开始时为$0$，$\mathrm{copy}(i, 0)$把$x_i$放入$R_0$，$\mathrm{copy}(1, 0)$、$\mathrm{inc}(0)$放入$x_1 + 1$。复合：这是@prop:rgm-macro第2部分的宏程序；当每个$f_j(x)$以及随后的$g$都有定义时，它恰好停止，符合@prop:murec-composition-partial第1部分的要求。

递归：设$x = (x_1, \dots, x_{k - 1})$和$y = x_k$。若$f(x)$未定义，则第1行永远运行，根据@prop:murec-composition-partial的第2部分，$h(x, y)$未定义。否则，执行第1行后有$R_h = h(x, 0)$和$R_c = 0$。假设第2行到第5行的循环已经运行了$i < y$轮，此时$R_c = i$、$R_h = h(x, i)$、$R_k = y - i$。第2行将$1$从$R_k$中减去；若$R_h = g(x, i, h(x, i)) = h(x, i + 1)$有定义，第3行就在这一步结束，否则永远运行。所以，对$i$归纳可知：若$h(x, y)$有定义，程序在第2行处有$R_k = 0$和$R_h = h(x, y)$，否则永远运行。当$R_k = 0$时，第2行跳到第6行，第6行把$h(x, y)$放入$R_0$。

最小化：循环第1到第4行在$i$执行之前，先做$R_y = i$。如果$f(x, i)$没有定义，第1行就会永远运行下去；否则就把$R_v = f(x, i)$设为它的值。第2行在$f(x, i) = 0$成立时跳到第5行，否则第3行和第4行用$i + 1$继续。所以，程序恰好在下述情况停止：存在一个$y$，使$f(x, y) = 0$有定义、且对$i < y$的$f(x, i)$有定义且不为零，并且取满足这一条件的最小的$y$作为$R_0$。这就是@def:murec-minimization。
:::

@fig:murec-compile按块展示了乘法的程序，即$\operatorname{mult} = \operatorname{Rec}(\operatorname{zero}, \operatorname{add} \circ (\operatorname{proj}^3_1, \operatorname{proj}^3_3))$。编译后的程序很长。每次调用都会清空一组寄存器，并复制它的参数；调用的嵌套层数与项的深度相同。表格列出五个项的情况：宏程序的语句行数，展开后的指令数和寄存器数，在给定参数上运行所需的步数，以及用相同参数调用@alg:murec-eval的情况。

::: figure fig:murec-compile {fig=f5-murec-compile width=1.0}
由$x \cdot y$的项编译得到的寄存器程序。宏程序有七行；每行展开成一段普通指令。第1行$R_4 \leftarrow \operatorname{zero}(R_1)$是第$1$到第$23$条指令。第3行是对步骤$G = \operatorname{add}(\operatorname{proj}^3_1, \operatorname{proj}^3_3)$的调用$R_4 \leftarrow G(R_1, R_3, R_4)$，是第$25$到第$571$条指令。测试$\mathrm{dec}(2, 6)$是第$24$条指令。计数器是$572$。跳回语句是$573$。最后的复制是$574$到$582$。而$\mathrm{halt}$是$583$。
:::

| 项 | 参数 | 值 | 行数 | 指令 | 寄存器 | 步骤 | 调用 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\operatorname{add}$ | $3, 2$ | $5$ | $7$ | $215$ | $28$ | $846$ | $8$ |
| $\operatorname{mult}$ | $3, 2$ | $6$ | $7$ | $583$ | $57$ | $2\,440$ | $21$ |
| $\operatorname{pred}$ | $3$ | $2$ | $4$ | $224$ | $29$ | $509$ | $8$ |
| $\dot -$ | $3, 2$ | $1$ | $7$ | $528$ | $53$ | $1\,591$ | $21$ |
| $\lfloor \sqrt{\cdot} \rfloor$ | $10$ | $3$ | $6$ | $2\,406$ | $175$ | $126\,673$ | $604$ |

$\operatorname{add}$的程序有$215$条指令，而第1章的 Add 程序有$7$条。在$3, 2$（@prop:rgm-add）上，前者需要$846$步，而 Add 只需$3 \cdot 3 + 3 \cdot 2 + 2 = 17$步。按项的构造来编译的程序容易证明其正确，但运行起来很浪费。定理只需要证明有某个程序存在。

::: check chk:murec-compile
1. 为$\operatorname{Mu}(\operatorname{proj}^2_2)$写出@alg:murec-compile的宏程序。它计算什么？
2. 在$\operatorname{Rec}(f, g)$的程序中，计数器$R_c$为什么从$0$开始，而不需要$\mathrm{clear}$？
3. 为什么$\operatorname{Mu}(f)$程序的第一行不需要把$R_v$置为$0$？
:::
