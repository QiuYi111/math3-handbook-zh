---
title: 可满足性
---

## 合取范式中的公式

一个布尔变量取真或假。一个文字是变量$x_i$或其否定$\neg x_i$。一个子句是若干文字的“或”，例如$(x_1 \vee \neg x_2 \vee x_3)$；合取范式公式（CNF 公式）是若干子句的“与”。一个赋值给每个变量指定一个值。如果该赋值使子句中的至少一个文字为真，就称该赋值满足这个子句。如果该赋值满足每个子句，就称它满足整个公式。

::: definition def:ckl-cnf-sat (CNF-SAT（合取范式可满足性问题）)
**CNF-SAT** 是一个判定问题：给定一个合取范式公式 $\varphi$，是否存在满足 $\varphi$ 的赋值？有这种赋值的公式称为可满足的。
:::

::: lean def:ckl-cnf-sat
:::

$\varphi$的大小是它所有子句中文字的总数。它与编码的比特数相差不超过因子$O(\log n)$，其中$n$是变量的个数。空子句没有任何文字可以为真，因此没有任何赋值能满足它。空公式没有子句，任何赋值都满足它。

::: example ex:ckl-running (一个包含三个子句的公式)
本章的主要例子是公式$\varphi = C_1 \wedge C_2 \wedge C_3$，其中
$$
C_1 = (x_1 \vee \neg x_2 \vee x_3), \quad C_2 = (\neg x_1 \vee x_2 \vee x_3), \quad C_3 = (\neg x_1 \vee \neg x_2 \vee \neg x_3).
$$
赋值 $x_1 = x_2 = 1$、$x_3 = 0$ 满足它：$x_1$ 在$C_1$中为真，$x_2$ 在$C_2$中为真，$\neg x_3$ 在$C_3$中为真。赋值 $x_1 = 1$、$x_2 = x_3 = 0$ 不满足它，因为$C_2$的每个文字都为假。
:::

每一个$n$变量的布尔函数都有一个合取范式（CNF）公式：对函数取值为假的每一个赋值，取一个子句，其中的文字是在该赋值下为假的文字。这个公式最多有$2^n$个子句。简单的公式仍能表示许多条件，这就是可满足性问题是一个有用的问题的原因。

::: proposition prop:ckl-sat-in-np (CNF-SAT 属于 NP 类问题。) {lean="none: the proof needs a verifier for CNF formulas as a machine with several stacks, and it is long"}
CNF-SAT 属于 NP 类。
:::

::: proof
证书是一个赋值，即一串$n$位，其长度$n$不超过$\varphi$的大小。验证器逐条读取子句，并查找每个文字的值。这共需$O(|\varphi|)$次查找，因此时间是多项式级的。如果$\varphi$可满足，一个满足赋值就是证书；如果不可满足，没有任何一串$n$位能通过测试。
:::

在Go语言中，字面量是一个数字：$2i$代表$x_i$，$2i + 1$代表$\neg x_i$，变量从0开始编号。这是第6章函数`TwoSAT`的代码。方法`Eval`是证明的验证器。

```go file=examples/D12/sat/sat.go region=cnf-type
// CNF is a formula in conjunctive normal form over the variables 0, ..., N-1.
// Each clause is a list of literals, and the formula is the conjunction of its clauses.
type CNF struct {
    N       int
    Clauses [][]int
}

// Pos and Neg return the two literals of the variable i.
func Pos(i int) int { return 2 * i }
func Neg(i int) int { return 2*i + 1 }

// Eval reports whether the assignment x makes every clause of f true.
func (f CNF) Eval(x []bool) bool {
    for _, c := range f.Clauses {
        ok := false
        for _, l := range c {
            if x[l>>1] != (l&1 == 1) { // the literal 2i is true when x[i] is true
                ok = true
                break
            }
        }
        if !ok {
            return false
        }
    }
    return true
}
```

## 两种算法

直接算法尝试所有$2^n$的赋值，并用$O(|\varphi|)$步检验每一个，因此其时间复杂度为$O(2^n |\varphi|)$。

```go file=examples/D12/sat/sat.go region=brute-sat
x := make([]bool, f.N)
for mask := 0; mask < 1<<f.N; mask++ {
    for i := range x {
        x[i] = mask>>i&1 == 1
    }
    if f.Eval(x) {
        return x, true
    }
}
return nil, false
```

回溯法在大多数公式上表现更好。它逐个给变量赋值，一旦某个子句的所有文字都为假，就在这条分支上停止。它还使用一种强制选择：当一个子句中除一个文字外其余文字都为假时，最后一个文字必须为真。这条规则称为单位传播。该方法由 M. Davis 和 H. Putnam 提出 [@davis1960]；加入回溯的形式由 M. Davis、G. Logemann 和 D. Loveland 提出 [@davis1962]。它以四位作者的名字命名为 DPLL。

::: algorithm alg:ckl-dpll (回溯结合单元传播)
输入：一个CNF公式 $\varphi$ 和一个部分赋值 $a$。

1. 重复，直到没有子句发生变化：如果一个子句的所有文字在 $a$ 下都为假，返回 false；如果除一个文字外其余文字都为假，且这最后一个文字尚未赋值，则在 $a$ 中把它设为真
2. 如果所有变量都有值：返回 true
3. 选取一个自由变量 $x$
4. 对于$v$在1、0中：若对$\varphi$和$a$调用$x = v$返回真，则返回真
5. 撤销此调用中设置的值并返回 false
:::

该包的函数`DPLL`遵循以下步骤。它记录了所设置变量的轨迹，因此第5步会按顺序撤销这些变量。

在本章的例子中，调用先设置$x_1 = 1$。此时还没有子句被强制。然后它设置$x_2 = 1$，而$C_3$还剩一个未赋值的文字，因此单位传播设置$x_3 = 0$。所有变量都有值，且没有子句为假，所以经过两次选择后调用返回 true。

最坏情况下，该算法仍要搜索一棵有$2^n$个叶子的树。测试在数千个随机公式上比较`DPLL`和`BruteSAT`，结果总是一致。当子句可以很长时，没有已知算法能在$O(c^n)$的时间内判定所有公式，其中$c < 2$。下一节解释为什么预计不存在多项式时间的算法。

::: check chk:ckl-sat
1. $(x_1 \vee x_2) \wedge (\neg x_1 \vee x_2) \wedge (x_1 \vee \neg x_2) \wedge (\neg x_1 \vee \neg x_2)$是否可满足？
2. 写出一个CNF公式，它恰好当$x_1, x_2, x_3$中至多一个为真时为真。
3. 手算 @alg:ckl-dpll 在 $(x_1 \vee x_2) \wedge (\neg x_1) \wedge (\neg x_2 \vee x_3)$ 上的运行过程。
:::
