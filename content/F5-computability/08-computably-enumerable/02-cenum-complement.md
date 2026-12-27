---
title: 一个集合及其补集
---

能列举可枚举集$A$的程序会在有限时间内对$A$的成员回答“是”，对其他元素不作声。如果另一个程序对补集$\overline{A} = \mathbb{N} \setminus A$的成员回答“是”，两个程序合在一起就能判定$A$。Post以这一观察为起点，开创了可枚举集理论[@post1944]。

一个补集是可枚举的集合称为**共可枚举集**。

::: theorem thm:cenum-complement (补集定理)
集合$A \subseteq \mathbb{N}$可判定，当且仅当$A$和$\overline{A}$都可枚举。所以，可判定集就是既（可）枚举又共可枚举的集合。
:::

::: lean thm:cenum-complement
:::

::: algorithm alg:cenum-decide (用两个列举器来判定)
1. 输入：$x$，以及满足$W_a = A$和$W_b = \overline{A}$的程序$P_a$和$P_b$
2. 对$s = 0, 1, 2, \dots$：
3. 如果$P_a$在$x$上的运行在$s$步内停止，则返回$1$
4. 如果$P_b$在$x$上的运行在$s$步内停止，则返回$0$
:::

::: proof (由@thm:cenum-complement)
若$A$可判定，则$\overline{A}$也可判定，而可判定集是可枚举的。反之，设$W_a = A$和$W_b = \overline{A}$。每个$x$恰好属于$A$和$\overline{A}$之一，所以在$x$上两次运行中恰好有一次停机，在某个$t$步之后。@alg:cenum-decide在第$s = t$阶段返回：若$x \in A$，返回$1$；否则返回$0$。因此它计算$\chi_A$。
:::

Go函数`Decide`接受两个列举器，每个列举器是一个函数，给出某一阶段找到的成员。它一直等到某个列表中出现$x$。

```go file=examples/F5/ce/ce.go region=decide
for s := 0; s <= maxStage; s++ {
    if slices.Contains(in(s), x) {
        return true, s, true
    }
    if slices.Contains(out(s), x) {
        return false, s, true
    }
}
return false, maxStage, false
```

@fig:cenum-two-listers把它们用在偶数上。第一章的HaltsIfEven列举器在第$5i + 1$阶段列出$2i$。它的镜像HaltsIfOdd（定义在`examples/F5/ce`中）在第$5i + 3$阶段列出$2i + 1$。这些阶段不是@alg:cenum-decide的步数预算$s$。Go列举器在$x$上的运行经$t$步停机时，在第$x + t$阶段列出$x$，这样每个阶段只有有限多次运行要试。测试`TestDecide`对每个$x < 30$检查答案和阶段。

::: figure fig:cenum-two-listers {fig=f5-cenum-two-listers width=1.0}
用两个列举器判定偶数。上方是HaltsIfEven列举器，下方是HaltsIfOdd列举器；每个标记是某阶段列出的一个数，从$0$到$20$。判定器问的是$7$，它一直等到$7$出现在某个列表中，在下方列表的第$18$阶段出现，然后回答“奇数”。
:::

停机集是第一个可枚举但不可判定的集合。

::: proposition prop:cenum-k-ce ($K$是可枚举的，但不是共可枚举的。)
$K$和$K_0$是可枚举的且不可判定的。所以$\overline{K}$和$\overline{K_0}$不是可枚举的。
:::

::: proof
$K$是$e \mapsto \Phi(e, e)$的定义域，$K_0$是$z \mapsto \Phi(\pi_1(z), \pi_2(z))$的定义域。这两个函数都可由@thm:halt-universal计算。由@thm:halt-halting和@prop:rice-k-k0，两个集合都不可判定。如果$\overline{K}$可枚举，@thm:cenum-complement会使$K$可判定，对$K_0$同理。
:::

::: lean prop:cenum-k-ce
:::

$\overline{K}$不是可枚举的，这一点本身就有一行证明。如果$\overline{K} = W_a$，那么$a \in W_a \iff a \in K \iff a \notin \overline{K} \iff a \notin W_a$。在Mathlib中，`ComputablePred.halting_problem_re`说停机问题是可枚举的，`ComputablePred.halting_problem_not_re`说它的否定不是。

所以可枚举集对补集不封闭。正如第六章所预告的，没有程序能列出那些在自身编号上永不停机的程序。F2在@sec:inc-road中要求证明了这一事实：一个集合可判定当且仅当它和它的补集都可列举；而停机的程序构成一个可列举但不可判定的集合。

$K$位于可枚举集的顶端。每个可枚举集$A$都满足$A \le_1 K$（@exr:rice-k-complete）。借助@prop:cenum-union，就得到了用归约给出的描述：一个集合是可枚举的，当且仅当它多一归约到$K$。

::: check chk:cenum-complement
1. 一个可判定集的补集是可枚举集吗？
2. 在输入$x$上，@alg:cenum-decide需要多少个阶段？用$x$上的两次运行表示。
3. $\{ e : \varphi_e(e) \text{ is undefined} \}$是可枚举的吗？
:::
