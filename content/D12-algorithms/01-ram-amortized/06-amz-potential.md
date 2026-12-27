---
title: 势能法
---

向一个空的动态数组追加 9 个元素，然后反复执行删除一个元素、再追加一个元素。如果数组在只剩一半时就立即把块减半，那么第九次追加后的删除会使块从 16 减为 8，并复制 8 个元素。接下来的一次追加会再次把数组加倍，并再复制 8 个元素，如此反复，永无止境。每一对操作都要复制 16 个元素。@alg:amz-dynamic-array的数组会等到块只剩四分之一满时才缩小，本节证明这样就够了。该工具不把@sec:amz-accounting的信用点记在元素上，而是用一个数表示整个结构的信用点。

## 势能

::: definition def:amz-potential (势函数与势能法)
势函数是一个函数$\Phi$，它把数据结构的状态映射到实数，并且对每个从$D_0$经操作可达到的状态$D$，都满足$\Phi(D_0) = 0$和$\Phi(D) \geq 0$。**势能法**给第$i$次操作（从$D_{i-1}$到$D_i$，实际成本为$c_i$）定义摊销成本
$$ \hat{c}_i = c_i + \Phi(D_i) - \Phi(D_{i-1}) . $$
:::

::: lean def:amz-potential
:::

使势能升高的操作，其摊销成本大于实际成本，升高部分就是存下的信用。使势能降低的操作，其成本一部分由势能的下降来支付。该定理说明，这些摊销成本就是@def:amz-amortized-cost意义下的摊销成本。

::: theorem thm:amz-potential-method (势能法)
设$\Phi$为一个势函数。对每一个从$D_0$出发的$m$次操作序列，
$$ \sum_{i=1}^{m} c_i = \sum_{i=1}^{m} \hat{c}_i - \Phi(D_m) \le \sum_{i=1}^{m} \hat{c}_i . $$
:::

::: proof
对$i = 1, \dots, m$把等式$c_i = \hat{c}_i - \Phi(D_i) + \Phi(D_{i-1})$相加。势能项两两相消，$c_i$的和为$\sum \hat{c}_i - \Phi(D_m) + \Phi(D_0)$。现在使用$\Phi(D_0) = 0$和$\Phi(D_m) \geq 0$。
:::

::: lean thm:amz-potential-method
:::

该方法的工作是选择$\Phi$。当结构接近昂贵操作时，一个好的势能较大，而昂贵操作会使其降低。

::: example ex:amz-counter-potential (再看计数器)
对于二进制计数器，设$\Phi$为其中 1 的个数。一次递增把$t$个末尾的 1 变为 0，并把一个 0 变为 1，因此$c_i = t + 1$，并使$\Phi$改变$1 - t$。所以对每次递增都有$\hat{c}_i = 2$。@thm:amz-potential-method给出了精确的计数：$n$次递增翻转$2n - \Phi(D_n) = 2n - s(n)$个比特，如@thm:amz-counter所示。
:::

对于只进行追加的动态数组，取$\Phi = 2n - c$，它就是@sec:amz-accounting中信用点的不变量。开始时它为 0，之后始终不小于 0，因为第一次追加后块至少有一半满。每次追加的摊销成本至多为 3。

## 可增长也可缩小的数组

::: pitfall pit:amz-thrashing (半满时减半)
块一旦半满就把它减半，看起来很自然，但这样做不行。当$n = c = 2^k$时，一次追加使块加倍，紧接着的删除使块半满，又把它减半。这两次操作各复制约$2^k$个元素，所以$m$组这样的操作花费约$m 2^k$步。块增长与块缩小时的填充程度不同，正是这个差距保证了这个上界。
:::

按照@alg:amz-dynamic-array的规则，只要数组不为空，负载$n/c$就始终至少为$1/4$。有用的势函数在块接近满时和接近四分之一满时都必须较大。取
$$ \Phi(n, c) = \max\Bigl(2n - c, \; \frac{c}{2} - n\Bigr) . $$
当$n \geq c/2$时第一项起主导作用，当$n < c/2$时第二项起主导作用。两项不可能同时为负，因为那将要求同时有$n > c/2$和$n < c/2$。所以$\Phi \geq 0$，并且$\Phi(0, 0) = 0$。

::: proposition prop:amz-shrinking-array (可增长也可缩小的数组)
对上面的势函数$\Phi$，对@alg:amz-dynamic-array的每次追加和删除，其摊销成本至多为 3。因此，从空数组开始，任意$m$次追加和删除最多花费$3m$步。
:::

::: proof
设$n$和$c$为操作前的值。我们使用一个事实：如果$f$的变化不超过$\delta$，且$g$的变化不超过$\varepsilon$，则$\max(f, g)$的变化不超过$\max(\delta, \varepsilon)$。

1. 附上$n < c$。成本是1。项$2n - c$增加2，项$c/2 - n$减少1，因此项$\Phi$最多增加2，而$\hat{c} \le 3$。
2. 附上$n = c \geq 1$。成本是$1 + c$。之前，$\Phi = c$。之后，$n = c + 1$，容量是$2c$，所以$\Phi = \max(2, -1) = 2$。然后$\hat{c} = 1 + c + 2 - c = 3$。对于$n = c = 0$，$\hat{c} = 1 + 1 - 0 = 2$。
3. 删除且不减半。成本为1。项$2n - c$减少2，项$c/2 - n$增加1，因此$\hat{c} \le 2$。
4. 删减法：删除后物品数量记为$n' = n - 1$，所以是$4n' < c$，成本为$1 + n'$。若$c = 1$，则$n' = 0$，$\Phi$从1变为0，且$\hat{c} = 0$。否则$c$是2的幂，具有$c \geq 2$，且$c \geq 2n' + 2$。之前，$\Phi = c/2 - n' - 1$。之后，容量为$c/2 > 4n'/2$，所以$\Phi = c/4 - n'$。然后$\hat{c} = 1 + n' + c/4 - n' - c/2 + n' + 1 = 2 + n' - c/4 < 2$，因为$4n' < c$。

$3m$的界限由@thm:amz-potential-method得出。
:::

::: lean prop:amz-shrinking-array
:::

@fig:amz-potential显示了一连串9次追加、7次删除和7次追加的操作。每次复制前势能上升，复制后下降，摊销成本从未超过3。Go语言中的删除操作如下：

```go file=examples/D12/amortized/array.go region=delete
d.n--
x := d.block[d.n]
d.Steps++
if 4*d.n < len(d.block) { // less than a quarter in use: halve the block
    d.move(len(d.block) / 2)
}
```

::: figure fig:amz-potential {fig=d12-amz-potential width=0.95}
@alg:amz-dynamic-array 下的动态数组在 9 次插入、7 次删除（灰色区域）和 7 次插入后，条形图表示实际成本，点表示摊还成本，虚线表示每次操作后的 $\Phi$。在插入操作 2、3、5、9 和 23，以及删除操作 15 处的复制成本由 $\Phi$ 的下降支付。23 次操作共花费 49 步。
:::

Go测试在$10^5$的每次随机追加和删除步骤中检查证明。它计算一个整数$2\Phi$，并验证实际成本加上$\Phi$的变化不超过3。

::: check chk:amz-potential
1. 在@ex:amz-counter-potential中，为何需要$\Phi(D_0) = 0$？当计数器从$2^k - 1$开始时会出什么问题？
2. 计算 $\Phi$ 对 $(n, c) = (5, 8)$、$(4, 8)$、$(3, 8)$ 和 $(2, 8)$ 的值。
3. $\Phi = c - n$是@alg:amz-dynamic-array的良好候选吗？看看一个将区块减半的删除操作。
:::
