---
title: 本章小结
---

- 字长为$w \geq \log_2 n$位的“字随机存取模型”（RAM）有一块由字组成的存储器。读、写、算术运算、比较和跳转都各算一步时间（@def:amz-word-ram）。大数按位模型计数。常数因子取决于模型的具体细节，所以代价用$O$、$\Omega$和$\Theta$表示。
- 循环正确，是指不变量在开始时成立，每轮都成立，并在结束时给出结果。每次迭代中，一个自然数型的循环变量减小，最终为0，循环就停止（@def:amz-variant）。欧几里得算法最多进行$2 \lfloor \log_2 b \rfloor + 2$轮（@prop:amz-euclid-variant），标志算法把三种颜色排好序需要$n$轮（@alg:amz-dutch-flag）。递归算法用强归纳法证明。
- 最坏情况代价是相同规模输入中代价的最大值（@def:amz-worst-case）；平均情况代价是在输入的概率分布下的平均值（@def:amz-average-case）。
- 积分从两边夹住单调函数对应的和（@prop:amz-sum-integral）。由此得到$\ln(n+1) \le H_n \le 1 + \ln n$和$\log_2 n! = n \log_2 n - n \log_2 e + O(\log n)$（@prop:amz-log-factorial）。递推式用“先猜后证”的方法配合固定常数来解。
- 摊销成本界定每种操作序列的总成本（@def:amz-amortized-cost）。聚合分析直接界定总成本：二进制计数器的$n$次递增会翻转$2n - s(n)$位（@thm:amz-counter），而向倍增数组末尾追加$n$次的成本少于$3n$步（@thm:amz-dynamic-array）。
- 会计方法把信用（credits）存放在数据上，并让信用数始终不少于0。每次追加操作支付三份信用来为倍增数组付账；由两个栈实现的队列，做$e$次入队和$d$次出队的总成本最多为$3e + d$（@prop:amz-two-stack-queue）。
- 势能法使用一个满足$\Phi(D_0) = 0$的函数$\Phi \geq 0$，并把摊销成本定义为$c_i + \Phi(D_i) - \Phi(D_{i-1})$（@def:amz-potential，@thm:amz-potential-method）。当$\Phi = \max(2n - c, c/2 - n)$时，一个填满时加倍、负载低于四分之一时减半的数组，每个操作的成本最多为 3 步（@prop:amz-shrinking-array）。
- 预期成本来自随机输入，或来自算法的随机选择。随机排列平均有$H_n$个记录（@thm:amz-records），因此在随机顺序下，招聘问题对任何输入平均都招聘$H_n$次。
- 在 Lean 中，成本是写在算法旁边的一个函数。欧几里得算法的终止性由其变体保证，计数器的翻转用`decide`来检验，`Nat.log`和`Nat.clog`分别是$\log_2$的下取整和上取整。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Phi(D)$ | 数据结构 $D$ 的势，一个至少为 0 的数，初始状态时为 0 | @sec:amz-potential |
