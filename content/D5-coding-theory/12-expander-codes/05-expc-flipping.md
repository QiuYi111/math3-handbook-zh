---
title: 翻转比特解码
---

收到一个二元字$y$。如果某个校验中其各个位置上的字母之和为1，这个校验就不满足；若和为0，就满足。错误的字母会使它的校验不满足，所以不满足的校验很多的位置显得可疑。

::: definition def:expc-flipping (比特翻转算法)
设$G$是一个Tanner图，$y$是一个二元字。**比特翻转算法**重复一步：选一个未满足的校验比满足的校验更多的位置，改变它在$y$中的字母。当没有位置具有这个性质时，算法停止。
:::

::: lean def:expc-flipping
:::

未满足的校验比满足的校验更多的位置称为“就绪”位置。该定义没有说明选哪个就绪位置。程序维护一个队列。

::: algorithm alg:expc-flip (用队列进行比特翻转)
1. 输入：一个Tanner图和一个字$y$
2. 对每个校验，判定它是否满足；对每个位置，统计不满足的校验数
3. 把所有就绪位置放入队列
4. 当队列不为空时：取出第一个位置$i$，如果$i$就绪：
5. | 翻转$y_i$，改变$i$的每个校验的状态，并更新这些校验所涉位置的计数
6. | 把第5步中计数增加的每个就绪位置放入队列
7. 输出：$y$
:::

程序中，`odd[j]`表示校验$j$不满足，`bad[i]`是位置$i$的计数。

```go file=examples/D5/expander/expander.go region=flip
ready := func(i int) bool { return 2*bad[i] > len(g.Left[i]) }
var queue []int
for i := range y {
    if ready(i) {
        queue = append(queue, i)
    }
}
for ; len(queue) > 0; queue = queue[1:] {
    i := queue[0]
    if !ready(i) {
        continue // an earlier flip has changed its checks
    }
    y[i] = !y[i]
    for _, j := range g.Left[i] {
        odd[j] = !odd[j]
        change := -1
        if odd[j] {
            change = 1
        }
        u += change
        for _, k := range g.Right[j] {
            bad[k] += change
            if change == 1 && ready(k) {
                queue = append(queue, k)
            }
        }
    }
    trace = append(trace, u)
}
```

::: theorem thm:expc-flipping (翻转能纠正固定比例的错误) {lean="none: an invariant of the number of the unsatisfied checks for every order of the flips; the proof is long"}
设$G$是满足$\alpha \ge 3/4$的$(c, \gamma, \alpha)$双部扩张图。设$y$与码字$x \in C(G)$至多在$\gamma n/2$个位置上不同。则比特翻转算法最终得到$x$，无论每次选择哪个就绪位置。
:::

::: proof
设$u$为不满足的校验数。在就绪位置翻转，会使它的多于一半的校验从不满足变为满足，其余校验变回不满足。所以$u$随每次翻转而减少，算法停止。

在某时刻设$V$为错误位置的集合，且$v = |V|$。校验对$x$都满足。所以一个校验不满足，当且仅当它与$V$有奇数条边相连。$V$的所有唯一邻居都不满足。由@thm:expc-unique和$2\alpha - 1 \ge 1/2$可知，
$$ u > \frac{cv}{2} \quad \text{if } 0 < v \le \gamma n . $$ {#eq:expc-unsatisfied}

*算法不会过早停止。* 设$0 < v \le \gamma n$。每个不满足的校验都有边连到$V$。所以至少有$u > cv/2$条这样的边，且$V$中有的位置有超过$c/2$条这样的边。这个位置就绪。

*错误从不太多。* 翻转可能选中一个正确位置并把它变错。所以$v$会增大，但每步至多增大1。设$k = \lfloor \gamma n \rfloor$，并设初始值为$v_0$和$u_0$。若$v_0 = 0$，则$y = x$，且没有就绪位置。设$v_0 \ge 1$。整数$2v_0$至多为$\gamma n$，所以$v_0 \le k/2$。假设某时刻$v > k$。那么更早某时刻$v = k$，且那时由@eq:expc-unsatisfied得$u > ck/2$。但开始时每个错误位置有$c$个校验，所以$u_0 \le cv_0 \le ck/2$，且$u$从不增大。这是矛盾。

所以始终有$v \le \gamma n$，最后$v = 0$。
:::

所以@ex:expc-lines的图能纠正所有含3个错误的模式，因为$\gamma n = 6$。程序检验了全部$\binom{169}{3} = 790{,}244$种含3个错误的模式，以及含1个和2个错误的模式。对于$\alpha > 3/4$（@exr:expc-larger-radius），更接近距离的更大范围可以做到。

## 线性时间

::: proposition prop:expc-linear-time (翻转的开销) {lean="none: the count of the operations of the algorithm; the module has no model of its cost"}
设$G$是Tanner图，有$n$个度为$c \ge 1$的位置和$m$个度至多为$d$的校验。对每个字$y$，@alg:expc-flip至多翻转$m$次，需$O(cn + cdm)$次操作。当$c$、$d$和$m \le cn$固定时，这为$O(n)$。
:::

::: proof
每次操作读、写、加或比较的数不超过$cn$，这些数有$O(\log n)$位。第2步和第3步让每条边用固定次数，所以共需$O(cn + m)$次操作。

每次翻转都减少不满足的校验数，所以至多翻转$u_0 \le m$次。一次翻转改变$c$个校验，每个校验至多有$d$个位置。所以它至多改变$cd$个计数，至多把$cd$个位置放入队列。总共至多$n + cdm$个位置进入队列，每个只被取出一次。

不会漏掉就绪位置。一个位置只有在其计数增大时才变为就绪，这时第6步把它放入队列。它自己翻转后不再就绪。所以当队列为空时，没有就绪位置，这正符合@def:expc-flipping的要求。
:::

如果每个校验至少有一个位置，则$m \le cn$。所以@prop:expc-good的码回答了12.1节的问题。它们的码率至少为$R$，且有一个解码器能在$O(n)$次操作内纠正所有含至多$\gamma n/2$个错误的模式。

## 程序显示了什么

我们用随机错误测试解码器：@fig:expc-flip中运行两次，@fig:expc-success中运行多次。含25个错误的那次运行开始时有不满足的校验87个，经51次翻转降为0。所以有13次翻转把一个正确字母变错，38次翻转纠正了错误字母。

::: figure fig:expc-flip {fig=d5-expc-flip width=0.85}
两次运行中，每次翻转后未满足的校验数，$G_{1000}$。有25个错误时，运行在发送的码字处结束。有50个错误时，它以50个未满足的校验和82个错误字母停止。
:::

::: figure fig:expc-success {fig=d5-expc-success width=0.9}
在单个图$G_{1000}$上的实验。对于每种错误数，程序以随机错误位置解码1000个词，种子为1。曲线显示被纠正的词的占比。
:::

实验在20个错误时纠正了1000个词中的978个，30个错误时为527个，40个错误时为22个。它测量的是在一个图上的随机错误，不能限制最坏情况。对于最坏情况，此处的定理什么也给不出：$G_{1000}$不是具有$\alpha = 3/4$和$\gamma n \ge 2$的扩张图，因此$\gamma n/2 < 1$。

::: pitfall pit:expc-single (一个错误就可能太多)
在$G_{1000}$中，位置710和862有三个共同校验。若只有位置862出错，两个位置都就绪。队列先取710并翻转它。之后有4个校验未满足，没有位置就绪，算法以两个错误字母停止。其他所有单个错误都能纠正。在具有$\alpha \ge 3/4$和$\gamma n \ge 2$的扩张图中，两个位置共有少于$c/2$个共同校验。
:::

::: check chk:expc-flipping
1. 一个图是具有1000个位置的$(5, 1/50, 3/4)$二部扩张图。在最坏情况下，需要$\alpha \ge 3/4$的@thm:expc-flipping能纠正多少个错误？
2. 所有位置的度都是4，且一个位置有两个未满足的校验。它就绪吗？
3. 算法停止，且有一些校验未满足。该图满足$\alpha \ge 3/4$下@thm:expc-flipping的假设。关于错误数，你能得出什么？
:::
