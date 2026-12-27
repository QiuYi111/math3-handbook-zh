---
title: 模式
---

排列$41532$在第 2、3、4 个位置上的项依次是$1, 5, 3$，相对大小是小、大、中。我们说$41532$包含模式$132$。本节计算避免长度为 3 的模式的排列个数，并证明能被一个栈排序的排列恰好是避免$231$的排列。Knuth 在 1968 年提出的关于栈的问题，开启了这个课题。

## 包含与回避

::: definition def:pst-pattern (模式)
设$p \in S_k$，$w \in S_n$。如果存在位置$i_1 < i_2 < \dots < i_k$，使得对所有$a, b \in [k]$都有：$p_a < p_b$当且仅当$w_{i_a} < w_{i_b}$，那么说$w$包含模式$p$。否则说$w$**避开**$p$。我们用$\operatorname{Av}_n(p)$表示避开$p$的$w \in S_n$组成的集合。
:::

::: lean def:pst-pattern
:::

所以，当$w$的某$k$个项按照@ex:pst-records中的意义标准化后得到$p$时，就说$w$包含$p$。每个$w$都包含$1$；而$w$避开$21$当且仅当它是恒等排列。`examples/D2/permstat`中的函数`Contains(w, p)`通过搜索来检验包含关系。

$S_n$上有三个映射作用于模式：反转$w_n \cdots w_1$、补$(n + 1 - w_1) \cdots (n + 1 - w_n)$和逆$w^{-1}$。它们分别把$p$在$w$中的出现，变为$p$的反转、补或逆的出现。例如，由反转可得$|\operatorname{Av}_n(132)| = |\operatorname{Av}_n(231)|$。长度为 3 的六个模式在这些映射下分成两类：$\{123, 321\}$和$\{132, 231, 213, 312\}$。

## 长度为3的模式

::: theorem thm:pst-avoid-132 (避免 132 的排列) {lean="none: a Catalan decomposition of avoiders, long"}
对每个$n \ge 0$，$|\operatorname{Av}_n(132)| = C_n$，即卡塔兰数。模式$231$、$213$和$312$也有同样的结论。
:::

::: proof
设$w \in \operatorname{Av}_n(132)$，其中$n \ge 1$，并且$n$位于位置$k$。写成$w = L \, n \, R$，其中$L$的长度为$k - 1$，$R$的长度为$n - k$。如果$L$中的项$a$小于$R$中的项$b$，那么$a, n, b$就是$132$的一个出现。所以$L$中的每个项都大于$R$中的每个项：$L$使用值$n - k + 1, \dots, n - 1$，$R$使用值$1, \dots, n - k$。两者都避开$132$。

反过来，设$L$和$R$都避开$132$，其中$L$取值$n - k + 1, \dots, n - 1$，$R$取值$1, \dots, n - k$。假设$L \, n \, R$有一个出现$a, c, b$，且$a < b < c$按这个位置顺序排列。项$a$不是$n$，因为$a < c$。如果$a$在$L$中，那么$b > a$不在$R$中，并且由$b < c$得$b \ne n$。所以$b$在$L$中，而位于$a$和$b$之间的$c$也在$L$中。如果$a$在$R$中，那么三项都在$R$中。两种情形都与$L$和$R$的选取矛盾。所以$w = L \, n \, R$避开$132$。

所以避免$132$且代入$n$得到$k$的情形，对应于长度为$k - 1$和$n - k$的两个避免者的配对，以及
$$ |\operatorname{Av}_n(132)| = \sum_{k=1}^{n} |\operatorname{Av}_{k-1}(132)| \; |\operatorname{Av}_{n-k}(132)| , $$
从$|\operatorname{Av}_0(132)| = 1$出发。这是卡塔兰数的递推关系@eq:gf-catalan-rule，初始值相同，因此$|\operatorname{Av}_n(132)| = C_n$。反序、补集和逆排列分别把$132$变成$231$、$312$和$132$，而$312$的反序是$213$。
:::

证明给出了与第一章的Dyck路径之间的双射关系（@def:invol-dyck-path）。将空排列映射到空路径，将$w = L \, n \, R$映射到路径$U \, D(L) \, D \, D(R)$，其中$D(L)$是$L$标准化后的路径。每个长度为正的Dyck路径在首次回到轴线处恰好以一种方式分解为$U P D Q$，因此该映射是从$\operatorname{Av}_n(132)$到长度为$2n$的Dyck路径的双射。

类$\{123, 321\}$也给出卡塔兰数，但证明需要另一种思路。Simion 和 Schmidt 找到了从$\operatorname{Av}_n(123)$到$\operatorname{Av}_n(132)$的双射，它保持从左到右极小值（小于前面所有元素的元素）的取值和位置 [@simion1985]。练习@exr:pst-simion-schmidt要求你构造这个双射。因此，长度为 3 的六个模式都有$C_n$个避免者。测试`TestPatterns`对$n \le 8$验证了这一点。

## 用栈排序

栈把字母一个叠一个地存放。我们可以把一个字母压入栈顶，也可以从栈顶弹出一个字母。用栈排序时，从左到右读入$w$。在压入每个字母之前，把栈顶所有比它小的字母弹出到输出区。最后，把所有剩下的字母都弹出。

::: algorithm alg:pst-stack-sort (栈排序)
1. 输入：一个排列$w = w_1 \cdots w_n$
2. 对于$i = 1, 2, \dots, n$：
3. | 当栈非空且栈顶字母小于$w_i$时：将栈顶弹出到输出区
4. | 将$w_i$压入栈顶
5. 把栈里剩下的所有字母弹出到输出区
:::

```go file=examples/D2/permstat/pattern.go region=stacksort
for _, x := range w {
    for len(stack) > 0 && stack[len(stack)-1] < x { // pop the smaller tops
        out = append(out, stack[len(stack)-1])
        stack = stack[:len(stack)-1]
    }
    stack = append(stack, x)
}
for len(stack) > 0 {
    out = append(out, stack[len(stack)-1])
    stack = stack[:len(stack)-1]
}
```

栈里的字母总是从上到下递增，因为只有栈顶比某字母小的字母都弹出后，这个字母才会被压入。图@fig:pst-stack-sort在$231$和$312$上运行了这个算法。

::: figure fig:pst-stack-sort {fig=d2-pst-stack-sort width=1.0}
经过栈的一趟。每幅图中，左边是输出，中间是栈，右边是还没读入的字母。上图：$231$得到$213$，其中 1 来得太晚，已着色。下图：$312$得到$123$。
:::

::: definition def:pst-stack-sortable (可栈排序的排列)
如果@alg:pst-stack-sort对排列$w$输出$1 2 \cdots n$，就称这个排列是**可栈排序的**。
:::

::: lean def:pst-stack-sortable
:::

::: theorem thm:pst-stack-sortable (Knuth 关于栈的定理) {lean="none: rests on the stack algorithm and on thm:pst-avoid-132"}
一个排列可栈排序，当且仅当它避免$231$。因此，$[n]$中共有$C_n$个排列可栈排序。
:::

::: proof
设$w$包含$231$，其中$b, c, a$按此顺序出现，且$a < b < c$。要使输出有序，$a$必须在$b$之前离开。当$c$到达时，$a$还没到达，所以$b$要么已经离开，要么在栈里。如果$b$在栈里，它上面的字母都比$b$小，所以$c$会先把它们弹出，然后弹出$b$。无论哪种情况，$b$都在$a$到达之前离开，所以输出无序。

设输出无序。则存在$b$在某个$a < b$之前离开。如果$a$在$b$离开时在栈里，那么按栈的顺序，$a$就在$b$上面，会先离开。如果$a$已经离开，它就在$b$之前离开了。所以$b$离开时，$a$还没到达。于是$b$不会在最后离开，而是被某个$c > b$的到达弹出了。因此，$b, c, a$构成一个$231$的出现。

计数可由$231$的@thm:pst-avoid-132推出。
:::

Knuth 于 1968 年就栈和队列提出了这个问题 [@knuth1968，第 2.2.1 节]。测试`TestPatterns`对$n \le 8$验证了该定理。

## 增长率

对于长度为 3 的模式，避免者的数量以$4^n$的速度增长，因为$C_n \le 4^n$。对于更长的模式，精确计数很少见。Bóna 计算了$1342$的避免者，其数量以$8^n$的速度增长 [@bona1997]，而$1234$的避免者以$9^n$的速度增长。对于$1324$，尚无已知公式。Stanley 和 Wilf 猜想，每种模式的避免者数量至多按指数增长，Marcus 和 Tardos 于 2004 年证明了这一猜想。

::: theorem thm:pst-marcus-tardos (马库斯-塔多斯定理) {lean="none: the Füredi-Hajnal argument, long"}
对每个模式$p$，都存在常数$c_p$，使得对所有$n$都有$|\operatorname{Av}_n(p)| \le c_p^{\,n}$。
:::

我们不证明它。证明将问题转化为 0-1 矩阵问题：不含排列矩阵$p$的矩阵，其 1 的个数至多为常数乘以$n$[@marcus2004]。相比之下，$|S_n| = n!$比任何$c^n$都增长得快。因此，任一模式的避免者都只占$S_n$中趋于零的一部分。

::: check chk:pst-patterns
1. $w = 41532$是否包含$231$？是否包含$123$？
2. 在$w = 4213$和$w = 2341$上运行@alg:pst-stack-sort。哪一个可栈排序？
:::
