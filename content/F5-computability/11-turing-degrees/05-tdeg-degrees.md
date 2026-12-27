---
title: 图灵度
---

图灵可约性是一种预序（@prop:ahier-preorder），因此它像$\le_m$那样把集合划分成度。

::: definition def:tdeg-turing-degree (图灵度)
集合$A$的**图灵度**是$\deg(A) = \{ B : B \equiv_T A \}$。若$A \le_T B$，我们记作$\deg(A) \le \deg(B)$；若$A <_T B$，记作$\deg(A) < \deg(B)$。令$\mathbf{0} = \deg(\emptyset)$，$\mathbf{0}' = \deg(\emptyset')$。若一个度包含一个可枚举集，则称该度是可枚举的（*c.e.*）。
:::

::: lean def:tdeg-turing-degree
:::

粗体字母$\mathbf{a}, \mathbf{b}, \dots$表示度。这个序是良定义的，并且和 m-度一样，构成偏序。$\mathbf{0}$是可判定集的集合，它是最小的度，因为每个可判定集都$\le_T$任意集合。$\mathbf{0}' = \deg(K)$由@prop:ahier-empty-jump得到。并$\deg(A) \vee \deg(B) = \deg(A \oplus B)$是最小上界（@exr:tdeg-join-lub）。跳跃$\deg(A)' = \deg(A')$由@prop:ahier-jump-monotone良定义，$\mathbf{a} < \mathbf{a}'$由@thm:ahier-jump得到。由同一定理，每个可枚举集都$\le_1 \emptyset'$，因此每个可枚举度都位于$\mathbf{0}$到$\mathbf{0}'$的区间内。@fig:tdeg-degrees画出了这些事实。

::: figure fig:tdeg-degrees {fig=f5-tdeg-degrees width=0.9}
图灵度，最底部是$\mathbf{0}$。跳跃把每个度向上移：$\mathbf{0} < \mathbf{0}' < \mathbf{0}''$。阴影菱形包含不超过$\mathbf{0}'$的所有度，其中包含每个可枚举（c.e.）度；虚线菱形包含$\mathbf{0}'$与$\mathbf{0}''$之间的度。@thm:tdeg-kleene-post的度$\mathbf{a}$和$\mathbf{b}$不可比较，都在$\mathbf{0}'$之下，它们的并$\mathbf{a} \vee \mathbf{b}$位于两者之上。
:::

::: proposition prop:tdeg-uncountable (可数度，不可数多个) {lean="none: this library has no numbering of the functions computable in an oracle yet"}
每个度都是一个可数集，且在给定度之下只有可数多个度。存在不可数多个度。
:::

::: proof
固定$A$。每个$B \le_T A$都对某个$e$有$\chi_B = \varphi^A_e$，而每个$e$至多给出一个集合$B$。所以只有可数多个集合满足$\le_T A$，这就证明了前两个结论。如果只有可数多个度，那么$\mathbb{N}$的所有子集构成的集合将是可数个可数集的并，因此是可数的（@prop:card-countable-union）。这与@thm:cantor-power-set矛盾。
:::

## 两个不可比较的度

任意两个度都可比较吗？克林和波斯特说明并非如此，即使是在$\mathbf{0}'$之下也不可比较[@kleenepost1954]。我们像在@prop:ahier-use中那样，用由$0$和$1$组成的有限字符串来构造$A$和$B$。若$\tau$是$\tau'$的开头一段，则称字符串$\tau'$*扩张*$\tau$。若程序$e$以$x$为预言机、以$y$为输出，且只询问小于$\tau$长度$|\tau|$的数$z$，并且当且仅当$\tau(z) = 1$时回答“是”，我们记作$\varphi^\tau_e(x) = y$。

::: theorem thm:tdeg-kleene-post (克林和波斯特) {lean="none: the proof is a finite extension construction, and it is long"}
存在集合$A, B \le_T \emptyset'$，使得$A \not\le_T B$且$B \not\le_T A$。因此$\deg(A)$和$\deg(B)$是$\mathbf{0}'$之下的两个不可比较的度。
:::

我们对所有$e$满足要求$R_{2e}$：$\chi_A \ne \varphi^B_e$，以及$R_{2e + 1}$：$\chi_B \ne \varphi^A_e$。它们合起来说明$A \not\le_T B$和$B \not\le_T A$。

::: algorithm alg:tdeg-kleene-post (有限扩张)
输入：预言机$\emptyset'$。开始时$\sigma$和$\tau$都是空字符串。

1. 在第$2e$步，令$x = |\sigma|$。问$\emptyset'$是否存在扩张$\tau$的$\tau'$，使得$\varphi^{\tau'}_e(x)$有定义。
2. 若回答“是”，按编码递增的顺序搜索对$(\tau', t)$。取第一个使$\tau'$扩张$\tau$、且$\varphi^{\tau'}_e(x)$在$t$步内停机的对，令$y$为其输出。把$\tau$换成$\tau'$，并向$\sigma$末尾添加位$1$（若$y = 0$）或位$0$（若$y \ne 0$）。若回答“否”，向$\sigma$末尾添加$0$。
3. 在步骤$2e + 1$中，将$\sigma$和$\tau$互换后进行相同操作。
4. $A$是具有$z$且在某一步满足$\sigma(z) = 1$的$B$，对$\tau$也相同。
:::

::: proof (@thm:tdeg-kleene-post的证明)
第1步的问题形如$\exists \tau' \, \exists t \, D(\tau', t, e, x, \tau)$，其中$D$表示$\tau'$扩张$\tau$，并且程序$e$以$x$为输入、按$\tau'$的回答运行，在$t$步内停机。$D$由@prop:ahier-use可判定。二进制字符串$\tau$编码为二进制位是$1\tau$的数，三元组$(e, x, \tau)$用配对函数编码（@alg:rgm-pair）。所以这些问题组成的集合是可枚举的，且由@thm:ahier-jump可知它$\le_1 \emptyset'$。若回答“是”，第2步对$(\tau', t)$的编码的搜索就会结束。每一步都向各自的字符串添加一位，所以两个字符串都无限增长，$A$和$B$都有定义。要用预言机$\emptyset'$判定$z \in A$，就运行这些步骤直到$|\sigma| > z$。所以$A \le_T \emptyset'$，同理$B \le_T \emptyset'$。

考虑第$2e$步。若回答“是”，则$\tau'$是$\chi_B$的开头一段，因为以后的步骤只会扩张$\tau'$。所以由@prop:ahier-use得$\varphi^B_e(x) = y$，且由该位的选择得$\chi_A(x) \ne y$。若回答“否”，假设$\varphi^B_e(x)$有定义。它的运行只问有限多个问题，所以$B$在比这些问题和$|\tau|$都更长的长度处的开头一段，是一个扩张$\tau$且使$\varphi^{\tau'}_e(x)$有定义的字符串$\tau'$。这与回答矛盾。所以$\varphi^B_e(x)$无定义，仍得$\chi_A \ne \varphi^B_e$。第$2e + 1$步同理。
:::

兰兰的Go函数将问题`KleenePost`替换为$\emptyset'$，通过搜索最多$200$步的连续操作来实现。它在每个新问题中首先尝试答案，并找出最短的操作序列。

```go file=examples/F5/priority/priority.go region=extend
out, ext, ok := Extend(opp[i/2], str[other], x, limit)
bit := 0 // no run halts: φ(x) is undefined on every extension
if ok {
    str[other] = ext // keep the run of φ(x) on every later extension
    if out == 0 {
        bit = 1 // so that χ(x) = 1 ≠ 0 = φ(x)
    }
}
str[own] = append(str[own], bit)
```

对于一次运行，我们用`Opponents`的四个预言程序分别代表$\varphi_0, \dots, \varphi_3$。`Wait`一直询问$x, x + 1, \dots$，直到预言机回答“是”，然后停机并输出$0$。`Zero`立即停机并输出$0$。第10章的`NextIn`输出预言机中最小的$y \ge x$，而`Loop`永不停机。@fig:tdeg-finite-extension展示了这八个步骤。在第$0$步，一旦$\tau = 1$，`Wait`在$0$上就停机并输出$0$，所以$\sigma = 1$。在第$4$步，一旦$\tau = 1111$，`NextIn`在$3$上就停机并输出$3$，所以$\sigma$得到位$0$。`Loop`没有停机的运行。最后的字符串是$\sigma = 111010$和$\tau = 111100$。

::: figure fig:tdeg-finite-extension {fig=f5-tdeg-finite-extension width=1.0}
在`KleenePost`对抗`Opponents`的每一步之后，字符串$\sigma$（对应$A$）和$\tau$（对应$B$）如上。自身字符串的新位加框，$\varphi(x)$的运行在另一字符串中确定的位加底纹。最后一列给出该运行的输出；若没有运行停机，则填“—”。
:::

::: check chk:tdeg-degrees
1. 是否有$\deg(K) = \deg(\overline{K})$？是否有$\deg_m(K) = \deg_m(\overline{K})$？
2. 在@alg:tdeg-kleene-post的第2步中，为何不总是附加$1 - y$？
3. @thm:tdeg-kleene-post中的集合$A$和$B$是可枚举的吗？
:::
