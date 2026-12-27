---
title: 阶段 V_α
---

第1章分阶段$H_0 \subseteq H_1 \subseteq \dots$构造了遗传有限集，每一阶段都是前一阶段的幂集。现在我们把这些阶段延伸到$\omega$之后。在极限处，我们取所有先前阶段的并。

::: definition def:cum-stage (累积层次的阶段)
**阶段**$V_\alpha$一一对应于每个序数$\alpha$，由超限递归定义：
$$
V_0 = \emptyset, \qquad V_{\alpha + 1} = \mathcal{P}(V_\alpha), \qquad V_\lambda = \bigcup_{\alpha < \lambda} V_\alpha \text{ for a limit ordinal } \lambda .
$$ {#eq:cum-stages}
**累积层次**是满足$x \in V_\alpha$的集合$x$组成的类$V = \bigcup_{\alpha} V_\alpha$，其中$\alpha$是某个序数。
:::

::: lean def:cum-stage
:::

递推分三种情形，如@prop:tfr-three-cases中那样，而@thm:tfr-recursion恰好给出一个满足@eq:cum-stages的集合序列。每个$V_\alpha$都是一个集合，但$V$是一个类：第10.2节表明它包含每个序数，因此它不是集合。前几个阶段是
$$
V_1 = \{\emptyset\}, \qquad V_2 = \{\emptyset, \{\emptyset\}\}, \qquad V_3 = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\} .
$$
@fig:cum-small-stages把这些阶段的成员画成树。

::: figure fig:cum-small-stages {fig=f3-cum-small-stages width=0.9}
把$V_1$、$V_2$和$V_3$的成员画成树。一个集合是一个节点，它的成员挂在它下面；空集只有一个节点。每一阶段都包含前一阶段的树，新出现的树用颜色标出。
:::

::: proposition prop:cum-stage-transitive (各阶段是传递的，并且逐步增大)
对所有序数 $\alpha$ 和 $\beta$：

1. $V_\alpha$是传递的；
2. 如果 $\beta \le \alpha$，那么 $V_\beta \subseteq V_\alpha$；
3. 如果 $\beta < \alpha$，那么 $V_\beta \in V_\alpha$。
:::

::: proof
我们对$\alpha$用归纳法（@thm:tfr-induction）一起证明第1部分和第2部分。当$\alpha = 0$时两者都成立，因为$V_0$是空集。

设 $\alpha = \gamma + 1$。设 $y \in x \in V_{\gamma + 1}$。则 $x \subseteq V_\gamma$，所以 $y \in V_\gamma$，且 $y \subseteq V_\gamma$，因为 $V_\gamma$是传递的。所以 $y \in \mathcal{P}(V_\gamma) = V_{\gamma + 1}$，且 $V_{\gamma + 1}$是传递的。同样的论证表明，每一个 $y \in V_\gamma$都在 $V_{\gamma + 1}$中，所以 $V_\gamma \subseteq V_{\gamma + 1}$。由 $\gamma$的第2部分可知，对每个 $\beta \le \alpha$都有 $V_\beta \subseteq V_\alpha$。

设$\alpha$是极限序数。传递集的并仍是传递的，所以$V_\alpha$是传递的。每个满足$\beta < \alpha$的$V_\beta$都是这个并中的集合之一，所以$V_\beta \subseteq V_\alpha$。

第3部分，设 $\beta < \alpha$。则 $V_\beta \in \mathcal{P}(V_\beta) = V_{\beta + 1}$，且由第2部分得 $V_{\beta + 1} \subseteq V_\alpha$。
:::

::: lean prop:cum-stage-transitive
:::

最初几个阶段是第一章的集合$H_n$：递归方式相同。所以$V_\omega = \bigcup_n H_n$是遗传有限集的集合$\mathrm{HF}$（@def:zfc-hereditarily-finite）。@thm:zfc-ackermann用自然数给这些集合编码：$x$的编码是$2^{c(y)}$对$x$的成员$y$求和。在这种编码下，$V_n$是小于$|V_n|$的编码组成的集合。

::: proposition prop:cum-stage-sizes (各阶段的大小)
设 $t(0) = 0$ 和 $t(n + 1) = 2^{t(n)}$。则对每个 $n \in \omega$，$|V_n| = t(n)$ 成立，且 $V_n$ 的成员是$0, 1, \dots, t(n) - 1$。所以当 $n \le 5$ 时，$|V_n|$ 是 $0, 1, 2, 4, 16, 65536$。阶段 $V_\omega$ 是可数的，且对每个序数 $\alpha$，$|V_{\omega + \alpha}| = \beth_\alpha$ 成立。
:::

::: proof
一个有$m$个元素的集合有$2^m$个子集，因此$|V_{n+1}| = 2^{|V_n|}$，再由归纳法得$|V_n| = t(n)$。编码也用归纳法。$V_{n+1}$的成员是$V_n$的子集。它们的编码是满足$c < t(n)$的若干不同幂次$2^c$之和，即小于$2^{t(n)} = t(n + 1)$的数。阶段$V_\omega$是可数个有限集的并，而阿克曼编码把它列为编码是$0, 1, 2, \dots$的那些集合。所以$V_\omega$是可数的，且该证明不用选择公理。然后$|V_{\omega + 1}| = 2^{\aleph_0} = \beth_1$，最后的结论由关于$\alpha$的归纳法结合@def:crd-beth得出；@exr:cum-v-omega-countable要求详细说明。
:::

::: lean prop:cum-stage-sizes
:::

大小的增长像以$2$为底的幂塔。@fig:cum-stage-sizes画出的是$\log_2 \log_2 |V_n|$，因为这些大小本身相差太远，一张图放不下。阶段$V_6$有$2^{65536}$个元素，这个数有19729个十进制数字。

::: figure fig:cum-stage-sizes {fig=f3-cum-stage-sizes width=0.7}
$|V_n|$的大小（$2 \le n \le 5$）绘制为$\log_2 \log_2 |V_n|$。在第一个值$0$之后，数值$1, 2, 4$每步翻倍，所以在这个尺度上，塔$4, 16, 65536$每步增长$2$倍。
:::

@prop:cum-stage-sizes的证明本身也是一个算法。它由$V_n$的编码列出$V_{n+1}$的成员的编码：$V_n$的每个子集给出一个编码。

::: algorithm alg:cum-stage (阶段$V_n$的编码)
1. 输入：一个数$n \le 5$
2. $v \gets$空列表
3. 重复$n$次：
4. | $w \gets$空列表
5. | 对列表$v$的每个子集$s$：
6. | | 把$\sum_{m \in s} 2^m$追加到$w$
7. | $v \gets w$，按递增顺序
8. 输出$v$
:::

包`examples/F3/hfset`存放第一章的阿克曼码，本章给它添加一个文件。$v$的子集是$v$中各位置上的位掩码。

```go file=examples/F3/hfset/cum.go region=stage
v := []uint64{} // V_0 is the empty set
for k := 0; k < n; k++ {
    next := make([]uint64, 0, 1<<len(v))
    for mask := uint64(0); mask < 1<<len(v); mask++ { // each subset of V_k
        var c uint64
        for i, m := range v {
            if mask>>i&1 == 1 {
                c |= 1 << m // the member with code m is in the subset: add 2^m
            }
        }
        next = append(next, c)
    }
    sort.Slice(next, func(i, j int) bool { return next[i] < next[j] })
    v = next // V_(k+1) = P(V_k)
}
```

测试检查：当$n \le 5$时，$V_n$的编码是$0, 1, \dots, t(n) - 1$，因此$|V_5| = 65536$。当$n = 6$时，编码一个机器字容纳不下。

::: check chk:cum-stages
1. $\{\{\{\emptyset\}\}\}$在$V_3$中吗？在$V_4$中吗？它的阿克曼码是什么？
2. $V_3$中的哪些成员不在$V_2$中？
3. 为什么$V_\omega$不是$V_\omega$的成员？
:::
