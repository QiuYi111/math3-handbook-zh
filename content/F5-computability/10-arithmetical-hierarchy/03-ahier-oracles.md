---
title: oracle 机器
---

一一归约只问一个问题，再取回答案。图灵让机器问很多个问题 [@turing1939]。

::: definition def:ahier-oracle (oracle 机器)
**神谕机器**是一台寄存器机器，它有@def:rgm-program的指令，再多一条$\mathrm{ask}(r, k)$。它的程序叫神谕程序。程序运行时有一个神谕，即一个集合$A \subseteq \mathbb{N}$：$\mathrm{ask}(r, k)$时，若$R_r \in A$，就执行下一条指令；若$R_r \notin A$，就跳到第$k$条指令。
:::

::: lean def:ahier-oracle
:::

神谕程序的编号方式与@prop:rgm-numbering相同。新的指令编号为：$0$表示停止，$3r + 1$表示$\mathrm{inc}(r)$，$3 \pi(r, k) + 2$表示$\mathrm{dec}(r, k)$，$3 \pi(r, k) + 3$表示$\mathrm{ask}(r, k)$。神谕程序$e$在神谕$A$下计算一个部分函数$\varphi^A_e$，定义域为$W^A_e$。如果集合的指示函数是某个$\varphi^A_e$，就说这个集合在$A$中可计算；如果它是某个$W^A_e$，就说这个集合在$A$中可枚举。

::: definition def:ahier-turing-reducible (图灵可归约性)
如果$B$在$A$中可计算，就说集合$B$**图灵可归约**到$A$，记作$B \le_T A$。用神谕$A$计算$\chi_B$的神谕程序叫做**图灵归约**。若$A \le_T B$且$B \le_T A$，记作$A \equiv_T B$；若$A \le_T B$且非$B \le_T A$，记作$A <_T B$。
:::

::: lean def:ahier-turing-reducible
:::

程序 `NextIn` 等于 $\mathrm{ask}(1, 5), \mathrm{dec}(1, 7), \mathrm{inc}(0), \mathrm{dec}(2, 2), \mathrm{inc}(1), \mathrm{dec}(2, 1)$。寄存器 $2$ 保持为 $0$，因此 $\mathrm{dec}(2, k)$ 跳转到 $k$。指令 $1$、$5$ 和 $6$ 将 $x$ 逐步递增，直到预言机回答“是”；指令 $2$ 到 $4$ 将 $R_1$ 移入 $R_0$。因此，`NextIn` 输出预言机集合（@fig:ahier-oracle）中的最小 $y \ge x$。

::: figure fig:ahier-oracle {fig=f5-ahier-oracle width=1.0}
程序`NextIn`输入$8$，以素数为神谕；阴影格子是小于$16$的素数。它在$8$、$9$和$10$处得到“否”，在$11$处得到“是”，经过$44$步后停机，输出为$11$。
:::

::: algorithm alg:ahier-oracle (在神谕下运行)
输入：一个神谕程序$P$，一个回答“$x \in A$？”的过程，一个输入，以及步数上限。

1. 按第1章的方法运行$P$。
2. 遇到$\mathrm{ask}(r, k)$时，问$x = R_r$是否在$A$中，记下$x$和答案。如果是，就继续；如果否，就转到$k$。
:::

```go file=examples/F5/hier/oracle.go region=ask
if ins := p[c.L-1]; ins.Op == Ask {
    x := c.Reg(ins.R)
    ans := in(x)
    qs = append(qs, Query{Step: t, X: x, In: ans})
    if ans {
        c.L++
    } else {
        c.L = ins.K
    }
    continue
}
p.Step(&c) // inc, dec and halt as in regm
```

一次停机的运行只问有限个问题。任何神谕，只要对这些问题给出相同答案，就会产生相同的运行。这就是**使用原则**。由$0$和$1$组成的有限字符串$\sigma = \sigma(0) \cdots \sigma(m - 1)$是$A$的一部分，记作$\sigma \subseteq A$，如果对所有$i < m$，都有$\sigma(i) = 1 \iff i \in A$。

::: proposition prop:ahier-use (使用原则) {lean="none: this library has oracle machines, but not the link between their runs and Mathlib's RecursiveIn"}
若$\varphi^A_e(x) = y$，则存在$\sigma \subseteq A$，使所有满足$\sigma \subseteq B$的$B$都有$\varphi^B_e(x) = y$。此外，“$e$在$x$上的运行在$t$步内停机，输出$y$，且只询问小于$\sigma$长度的数，对这些数的回答与$\sigma$相同”可以在$e, x, y, t, \sigma$中判定。
:::

::: proof
取$\sigma$，使它比这次运行问过的每个数都长。对于第二部分，运行$t$步，并从$\sigma$中读出答案。
:::

::: proposition prop:ahier-preorder (图灵可归约性是预序)
1. $A \le_T A$；$A \le_T B$和$B \le_T C$蕴含$A \le_T C$。
2. $A \le_m B$蕴含$A \le_T B$。每个可判定集都$\le_T$任何集合，而且$A \equiv_T \overline{A}$。
3. 如果$A$在$B$和$B \le_T C$下可枚举，那么$A$在$C$下可枚举。
:::

::: proof
1. 程序$\mathrm{ask}(1, 3)$、$\mathrm{inc}(0)$，停止，在神谕$A$下计算$\chi_A$。证明传递性时，设$P$在神谕$B$下计算$\chi_A$，$Q$在神谕$C$下计算$\chi_B$。在$P$中，把每个$\mathrm{ask}(r, k)$替换为在$R_r$上调用$Q$：输出$1$就继续，输出$0$就跳到第$k$条指令。宏（见@prop:rgm-macro）按之前的方式展开。
2. 计算$f(x)$并询问它；可判定集不需要问；对于$\overline{A}$，交换答案。
3. 与第1部分相同，其中$P$恰好在$A$上停机。
:::

::: lean prop:ahier-preorder
:::

## 相对化

第6至8章的证明只涉及运行和变换程序，所以当每个程序还可以询问一个固定的神谕$A$时，这些证明照样成立。这叫做相对化。特别地：

- 有一个通用的预言程序（@alg:halt-universal）；
- s-m-n 定理（@thm:halt-smn）和填充引理（@prop:halt-padding）对 oracle 程序成立；
- $B$在$A$中可计算，当且仅当$B$和$\overline{B}$在$A$下可枚举（见@thm:cenum-complement）。

::: check chk:ahier-oracles
1. `NextIn`在输入$14$时，以素数为预言机，输出什么？它问了多少个问题？
2. 为什么神谕程序不能询问$\varphi_e(e)$在神谕$\emptyset$下是否停机？
3. 是否每个集合$\le_T$其补集？它是否$\le_m$其补集？
:::
