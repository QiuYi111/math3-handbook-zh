---
title: 原始递归
---

F1 用一个起始值和一条由前一项给出下一项的规则来定义序列（@prop:recursion-unique）。原始递归就是带着一个参数$x$的这种定义，并且起始值和规则都取自这个类。

::: definition def:prec-primitive-recursion (原始递归)
设$k \ge 1$、$f \colon \mathbb{N}^k \to \mathbb{N}$和$g \colon \mathbb{N}^{k + 2} \to \mathbb{N}$。由$f$和$g$经**原始递归**定义的函数$h = \operatorname{Rec}(f, g) \colon \mathbb{N}^{k + 1} \to \mathbb{N}$如下给出：
$$ h(x, 0) = f(x), \qquad h(x, y + 1) = g(x, y, h(x, y)). $$ {#eq:prec-schema}
对一个数$a$和$g \colon \mathbb{N}^2 \to \mathbb{N}$，函数$h = \operatorname{Rec}(a, g) \colon \mathbb{N} \to \mathbb{N}$由$h(0) = a$和$h(y + 1) = g(y, h(y))$给出。
:::

::: lean def:prec-primitive-recursion
:::

对每个固定的$x$，序列$y \mapsto h(x, y)$由起始值和规则定义，所以@prop:recursion-unique表明至多有一个函数满足@eq:prec-schema。这样的函数确实存在：先算$h(x, 0)$，再算$h(x, 1)$，如此一直到$h(x, y)$，把最后的值作为$h(x, y)$。这个循环就是这个模式的算法。@fig:prec-schema对下面定义的乘法运行了这个算法。

::: figure fig:prec-schema {fig=f5-prec-schema width=1.0}
模式@eq:prec-schema写成循环，用于$h = \operatorname{mult}$和$x = 3$。起点$f(x) = 0$给出$h(3, 0)$，每个箭头把步骤$g(x, y, \cdot)$执行一次，相当于加上$x$。经过$y = 4$个箭头后，循环得到$h(3, 4) = 12$。箭头的个数就是最后一个参数，在循环开始前已知。
:::

::: definition def:prec-primitive-recursive (原始递归函数)
**原始递归函数**构成的函数类是最小的函数类，它包含@def:prec-initial中的初始函数，并且对@def:prec-primitive-recursion两种形式的复合和原始递归都封闭。
:::

::: lean def:prec-primitive-recursive
:::

“最小”是指：一个函数是原始递归函数，当且仅当它可由由$\operatorname{zero}$、$\operatorname{succ}$、投影函数、复合以及$\operatorname{Rec}$的两种形式构成的项来表示。由项表示的函数所组成的集合包含初始函数，并对这些规则封闭；而具有这些性质的每个函数类都包含这个集合。要证明每个原始递归函数都具有某个性质，只需证明初始函数具有该性质，并且这些规则保持该性质即可。这就是*关于项的归纳法*，本章的大多数证明都用它。

## 算术

::: proposition prop:prec-arithmetic (算术函数是原始递归的)
函数$x + y$、$x \cdot y$、$x^y$（满足$x^0 = 1$），以及$x!$都是原始递归函数。前驱函数$\operatorname{pred}(x) = x \mathbin{\dot -} 1$也是，截断减法$x \mathbin{\dot -} y$（当$x \ge y$时取$x - y$，否则取$0$）也是。符号函数$\operatorname{sg}(x)$（当$x = 0$时取$0$，否则取$1$）也是，函数$\overline{\operatorname{sg}}(x) = 1 \mathbin{\dot -} \operatorname{sg}(x)$、$|x - y|$、$\min(x, y)$和$\max(x, y)$也都是。
:::

::: proof
我们为每一个函数给出递推式，其中的递推步骤用已经讨论过的函数表示。用来选取参数的投影函数，按@sec:prec-initial中的约定省略不写。

- $\operatorname{add}(x, 0) = x$和$\operatorname{add}(x, y + 1) = \operatorname{succ}(\operatorname{add}(x, y))$。写成项为$\operatorname{add} = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{succ} \circ \operatorname{proj}^3_3)$。
- $\operatorname{mult}(x, 0) = 0$ 和 $\operatorname{mult}(x, y + 1) = \operatorname{add}(\operatorname{mult}(x, y), x)$，所以 $\operatorname{mult} = \operatorname{Rec}(\operatorname{zero}, \operatorname{add} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1))$。
- $\operatorname{pow}(x, 0) = 1$ 和 $\operatorname{pow}(x, y + 1) = \operatorname{mult}(\operatorname{pow}(x, y), x)$。
- $0! = 1$ 和 $(y + 1)! = \operatorname{mult}(y + 1, y!)$，所以 $y \mapsto y! = \operatorname{Rec}(1, \operatorname{mult} \circ (\operatorname{succ} \circ \operatorname{proj}^2_1, \operatorname{proj}^2_2))$。
- $\operatorname{pred}(0) = 0$ 和 $\operatorname{pred}(y + 1) = y$，所以 $\operatorname{pred} = \operatorname{Rec}(0, \operatorname{proj}^2_1)$。
- $x \mathbin{\dot -} 0 = x$ 和 $x \mathbin{\dot -} (y + 1) = \operatorname{pred}(x \mathbin{\dot -} y)$。
- $\operatorname{sg}(0) = 0$和$\operatorname{sg}(y + 1) = 1$，这个递推式的递推步骤是常数$1$。于是$\overline{\operatorname{sg}}(x) = 1 \mathbin{\dot -} \operatorname{sg}(x)$是一个复合。
- $|x - y| = (x \mathbin{\dot -} y) + (y \mathbin{\dot -} x)$、$\min(x, y) = x \mathbin{\dot -} (x \mathbin{\dot -} y)$和$\max(x, y) = x + (y \mathbin{\dot -} x)$都是复合。

每个等式都由左边函数的定义成立，例如$x \mathbin{\dot -} (y + 1) = (x \mathbin{\dot -} y) \mathbin{\dot -} 1$。由@prop:recursion-unique可知，这个递推式定义的就是该函数。
:::

::: lean prop:prec-arithmetic
:::

项是一棵树，@fig:prec-tree画出了$\operatorname{mult}$的项。它的内部节点是规则，叶子是初始函数。同一个函数还有其他项；例如$\operatorname{mult} \circ (\operatorname{proj}^2_2, \operatorname{proj}^2_1)$也表示$x \cdot y$，这是根据交换律，但它用另一种方式计算。

::: figure fig:prec-tree {fig=f5-prec-tree width=1.0}
用树表示的项$\operatorname{mult} = \operatorname{Rec}(\operatorname{zero}, \operatorname{add} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1))$，每个规则节点的元数写在括号里。子树$\operatorname{add} = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{succ} \circ \operatorname{proj}^3_3)$有$5$个节点，整棵树有$10$个节点。复合节点先列出$g$，再列出$f_1, \dots, f_l$。
:::

## 求值

项就是一个程序，对它的求值就是沿着树进行递归遍历的过程。

::: algorithm alg:prec-eval (对一个项求值)
输入：一个元数为$k$的合法项$t$，以及$x \in \mathbb{N}^k$。输出：$t(x)$的值。

1. 如果$t = \operatorname{zero}$，返回$0$；如果$t = \operatorname{succ}$，返回$x_1 + 1$；如果$t = \operatorname{proj}^k_i$，返回$x_i$
2. 若$t = g \circ (f_1, \dots, f_l)$：对$j = 1, \dots, l$逐个执行，令$y_j \leftarrow \operatorname{Eval}(f_j, x)$；返回$\operatorname{Eval}(g, y_1, \dots, y_l)$
3. 若$t = \operatorname{Rec}(f, g)$且$x = (x', y)$：令$v \leftarrow \operatorname{Eval}(f, x')$；对$i = 0, 1, \dots, y - 1$逐个执行，令$v \leftarrow \operatorname{Eval}(g, x', i, v)$；返回$v$
4. 若$t = \operatorname{Rec}(a, g)$且$x = (y)$：令$v \leftarrow a$；对$i = 0, 1, \dots, y - 1$逐个执行，令$v \leftarrow \operatorname{Eval}(g, i, v)$；返回$v$
:::

该包的`Eval`方法执行此操作。它统计自身的调用次数，每次访问一个节点就计一次，因此可以测量一个项的成本：

```go file=examples/F5/prec/prec.go region=eval
// Eval returns t(x) and adds to *calls the number of applications of
// initial functions and of rules that the evaluation makes, one for each
// call of eval. The recursion runs as a loop that counts y up from 0.
func (t *Term) Eval(calls *int, x ...int) int {
    *calls++
    switch t.Kind {
    case KZero:
        return 0
    case KSucc:
        return x[0] + 1
    case KProj:
        return x[t.I-1]
    case KComp:
        ys := make([]int, len(t.Sub)-1)
        for j, f := range t.Sub[1:] {
            ys[j] = f.Eval(calls, x...)
        }
        return t.Sub[0].Eval(calls, ys...)
    case KRec:
        k := len(x) - 1
        h := t.Sub[0].Eval(calls, x[:k]...)
        for y := 0; y < x[k]; y++ {
            h = t.Sub[1].Eval(calls, append(append([]int{}, x[:k]...), y, h)...)
        }
        return h
    default: // KRec0
        h := t.A
        for y := 0; y < x[0]; y++ {
            h = t.Sub[0].Eval(calls, y, h)
        }
        return h
    }
}
```

对$\operatorname{add}(x, y)$，遍历进行$3y + 2$次调用：一次用于根节点，一次用于$\operatorname{proj}^1_1$，每轮循环还要调用三次，分别对应复合、投影和后继。对$\operatorname{mult}(x, y)$，遍历进行$2 + y(3x + 5)$次调用，因为第$i$轮花三次调用，然后还要用最后一个参数$x$做一次加法。所以$\operatorname{mult}(3, 4)$需要$58$次调用，$\operatorname{mult}(2, 3)$需要$35$次调用。阶乘$4! = 24$需要$178$次调用。本节的项像寄存器程序那样，以步为单位计数来计算，计算代价随数值增大而增长。

::: theorem thm:prec-computable (原始递归函数是可计算的) {lean="none: the proof needs register programs for the basic functions and the rules, which this library has not stated yet"}
每一个原始递归函数都是全定义的，并且可以由一个寄存器程序计算。
:::

::: proof
对项作归纳。初始函数都是全函数，而且每个初始函数都能由一个简短的寄存器程序计算。$\operatorname{zero}$的程序立即停机，$\operatorname{succ}$的程序把$R_1$移入$R_0$再加$1$，$\operatorname{proj}^k_i$的程序把$R_i$移入$R_0$。

全可计算函数的复合$g \circ (f_1, \dots, f_l)$是全函数，并且可由@prop:rgm-macro计算。

令$h = \operatorname{Rec}(f, g)$，其中$f$和$g$都是全函数，分别由程序$F$和$G$计算。函数$h$是全函数：对每个$x$，对$y$作归纳可知$h(x, y)$有定义。取三个新寄存器$c$、$d$和$e$。宏程序首先设置$R_c \leftarrow F(R_1, \dots, R_k)$、$R_d \leftarrow 0$和$R_e \leftarrow R_{k + 1}$。然后运行一个循环：若$R_e = 0$，就退出循环；否则从$R_e$中减去$1$，设置$R_c \leftarrow G(R_1, \dots, R_k, R_d, R_c)$，把$1$加到$R_d$上，然后回到循环开头。循环结束后设置$R_0 \leftarrow R_c$并停机。判断和减法由一条指令$\mathrm{dec}(e, \cdot)$完成。对循环轮数作归纳可知，第$i$轮之后，寄存器$R_c$中存放$h(x, i)$，寄存器$R_d$中存放$i$，循环共运行$y$轮。所以程序停机时$h(x, y)$在$R_0$中，再由@prop:rgm-macro把它变成寄存器程序。形式$\operatorname{Rec}(a, g)$与此相同，只是开头用$R_c \leftarrow a$。
:::

每个原始递归函数都是全函数，因为递归的循环一启动，循环次数就已经知道。这正是第1章的寄存器程序所缺少的性质：带有$\mathrm{dec}$和跳转的循环可能永远运行下去。

::: check chk:prec-recursion
1. 仿照$\operatorname{mult}$的项的写法，把$\operatorname{pow}$写成一个项。
2. 设 $h = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{mult} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_3))$。计算 $h(2, 0)$、$h(2, 1)$、$h(2, 2)$ 和 $h(2, 3)$，并给出 $h(x, y)$ 的公式。
3. @alg:prec-eval对$\operatorname{add}(5, 4)$做了多少次调用，对$\operatorname{add}(4, 5)$做了多少次调用？
:::
