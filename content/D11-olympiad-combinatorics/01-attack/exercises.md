---
title: 练习
---

::: exercise exr:atk-josephus-values {level=1}
使用@prop:atk-josephus计算$J(n)$对于$n = 17, 18, \dots, 24$，以及$J(100)$和$J(1000)$。通过玩游戏检验$J(18)$和$J(19)$。
:::

::: exercise exr:atk-handshake-small {level=1}
史密斯一家邀请了三对夫妇，除了史密斯先生之外的七个人给出了七个不同的回答。使用@prop:atk-handshake求出史密斯夫人摇了多少次手。然后画出一个符合这些条件的聚会场景，每个人旁边标上自己摇的手数，如@fig:atk-handshake所示。在你的图中，史密斯先生摇了多少次手？
:::

::: exercise exr:atk-complement-digits {level=1}
一个代码是由4个十进制数字组成的字符串，范围从0000到9999。

1. 有多少个代码至少包含一个数字 7？
2. 有多少个代码至少包含两个相同的数字？
3. 有多少个代码同时包含数字3和数字7？（计算不含3的代码数、不含7的代码数，以及既不含3也不含7的代码数。）
:::

::: exercise exr:atk-bachet-small {level=1}
两名玩家从0开始，轮流将1、2或3加到总和上。说出30的玩家获胜。像@ex:atk-bachet一样倒推，找出获胜者说出的总和。哪位玩家获胜？第一回合的移动是什么？
:::

::: exercise exr:atk-josephus-binary {level=2}
将$n$化为二进制。

1. 兰兰证明$J(n)$是将$n$的第一个二进制数字（为1）移到末尾得到的。例如，$n = 10 = (1010)_2$得到$(0101)_2 = 5$。
2. 证明 $J(n) \le n$，且当且仅当 $n = 2^k - 1$ 对某个 $k \ge 1$ 成立时，$J(n) = n$ 成立。
3. 从$n = 100$开始，反复应用$J$。它会在何处停止？为何总是停在形式为$2^k - 1$的整数上？
:::

::: exercise exr:atk-balance-orders {level=2}
在平衡问题中，固定砝码$1, 2, \dots, 2^{n-1}$放置的顺序，若一个砝码比它前面所有砝码都重，则称其为“记录”。第一个砝码是记录。

1. 若顺序有$r$个记录，则可恰好完成为$2^{n - r}$种有效的排列。
2. 对于$n = 3$，列出6个订单及其记录，并验证总数等于$f(3) = 15$。
:::

::: exercise exr:atk-consecutive-square {level=2}
1. 证明对任意整数$n$，有$n(n + 1)(n + 2)(n + 3) + 1 = (n^2 + 3n + 1)^2$。（先乘最外侧的两个因式和最内侧的两个因式。）
2. 推导出四个连续正整数的乘积永远不是完全平方数。
:::

::: exercise exr:atk-bachet-general {level=2}
两位玩家从 0 开始，轮流将 1 到 $k$之间的某个整数加到总和上。说出 $N$的玩家获胜。证明第一位玩家能确保获胜当且仅当 $k + 1$不能整除 $N$，并描述获胜玩家在每种情况下的策略。
:::

::: exercise exr:atk-induction-gap {level=2}
一个学生写出了这个证明，说明$2^n > n^2$对于$n \ge 5$成立。

对于$n = 5$：$32 > 25$。假设$2^n > n^2$。则$2^{n+1} = 2 \cdot 2^n > 2n^2 > (n + 1)^2$。所以该命题对所有$n$成立。

1. 找出其中没有给出理由的步骤，并补充理由，说明$n$取哪些值时该步骤成立。
2. 最后一句说“对所有$n$成立”。证明该命题在$n = 3$和$n = 4$时不成立，并说明为什么从$n = 1$开始使用同样的证明会“证明”一个错误的命题。
3. 按第6节的形式写出一个正确的证明。
:::

::: exercise exr:atk-strengthen-product {level=2}
设 $P_n = \frac{1}{2} \cdot \frac{3}{4} \cdots \frac{2n - 1}{2n}$。

1. 尝试对$n$用数学归纳法证明$P_n \le \frac{1}{\sqrt{3n}}$，并说明归纳步骤不成立。
2. 用数学归纳法证明更强的界限$P_n \le \frac{1}{\sqrt{3n + 1}}$，并推导出第一个界限。
:::

::: exercise exr:atk-greedy-split {level=2}
贪心地构建两个集合从 $\{1, 2, \dots, n\}$：按照 $n, n - 1, \dots, 1$ 的顺序取数，将每个数放入当前和较小的集合中，若和相等则放入 $A$。证明对于每一个 $n \equiv 0$ 或 $3 \pmod 4$，两个集合的和最终相等。（考察每四个数一组之后的和的差值。）
:::

::: exercise exr:atk-balance-code {level=2 compute=true}
修改第3节的程序`Balance`，使它可处理任意一组重量。分别计算重量$1, 2, 3$、$1, 3, 9$、$1, 2, 3, 4$和$1, 3, 9, 27$的合法放置方式的数量。这些重量列表中，哪些得到的数量是$1 \cdot 3 \cdots (2n - 1)$？它们有什么共同点？
:::

::: exercise exr:atk-lean {level=2 lean=true}
在 Lean 4 中使用 Mathlib，通过递归定义生存函数@lem:atk-josephus-rec，并将状态@prop:atk-josephus表示为`J (2 ^ m + l) = 2 * l + 1`，适用于`l < 2 ^ m`。通过关于`m`的归纳法证明它。然后利用`Nat.choose`，结合`decide`检查$R(n) = 1 + \binom{n}{2} + \binom{n}{4}$的值@prop:atk-circle-regions对于$n \le 10$，并以双阶乘`Nat.doubleFactorial`表述@prop:atk-balance，记作`(2 * n - 1)‼`。
:::

::: exercise exr:atk-euler-regions {level=3}
再次证明@prop:atk-circle-regions，这次使用连通平面图的欧拉公式$V - E + F = 2$（@thm:euler-formula）。把圆上的$n$个点和$\binom{n}{4}$个交叉点作为顶点，把圆上相邻点之间的弧和顶点之间的弦段作为边。计算$V$和$E$，并求出$F$。
:::

::: exercise exr:atk-josephus-three {level=3}
在一场新游戏中，每第三个人离开：跳过第1人和第2人，移除第3人，跳过第4人和第5人，移除第6人，依此类推，绕圈进行。设$J_3(n)$为幸存者。

1. 证明$J_3(1) = 1$和$J_3(n) = \big((J_3(n - 1) + 2) \bmod n\big) + 1$对于$n \ge 2$，其中$a \bmod n$是$a$除以$n$的余数。
2. 对$n \le 12$计算$J_3(n)$，并通过做这个游戏来检验$J_3(7)$。
3. 由递推关系证明：当$J_3(n - 1) \le n - 3$时，$J_3(n) = J_3(n - 1) + 3$，并求出其他情况下$J_3(n)$的值。
:::

::: exercise exr:atk-three-sets {level=3}
找出所有正整数 $n$，使得 $\{1, 2, \dots, n\}$ 可以分成三个和相等的集合。将解写在第六节的三个部分中。
:::

::: exercise exr:atk-balance-superincreasing {level=3}
1. 设$w_1 < w_2 < \dots < w_n$为若干重量，使得每个重量都比所有较轻重量的总和还重：$w_k > w_1 + \dots + w_{k-1}$对于$k \ge 2$。证明这些重量在规则@ex:atk-balance-problem下恰好有$1 \cdot 3 \cdots (2n - 1)$种放置方式。
2. 手动计算不满足此条件的重量$1, 2, 3$的合法放置方式，并按第一个放置的重量分类。
:::

::: exercise exr:atk-circle-multiplicity {level=3}
去掉@lem:atk-chords中“没有三条弦经过同一点”的条件。在圆内画出$m$条弦。对于圆盘内任意两条或更多弦相交的点$P$，设$k_P$为经过$P$的弦的条数。

1. 证明这些弦把圆盘分成$1 + m + \sum_P (k_P - 1)$个区域。
2. 把这一方法用于@fig:atk-circle-six中的正六边形，并验证区域数为30。
:::

::: exercise exr:atk-circle-polynomial {level=3}
1. 证明 $1 + \binom{n}{2} + \binom{n}{4} = \binom{n-1}{0} + \binom{n-1}{1} + \binom{n-1}{2} + \binom{n-1}{3} + \binom{n-1}{4}$ 对于 $n \ge 1$。
2. 由此推出：当$n \le 5$时$R(n) = 2^{n-1}$，而当$n \ge 6$时$R(n) < 2^{n-1}$。
3. 证明：$R(n)$是$n$中次数不超过4的唯一多项式，它在$n = 1, 2, 3, 4, 5$处取值为$1, 2, 4, 8, 16$。因此，在符合五个数值的简单规则中，正确答案与错误答案一样自然。
:::

::: exercise exr:atk-no-prime-polynomial {level=3}
设$p$是一个非常数的整系数多项式。证明对某个正整数$n$，$p(n)$不是素数。
:::

::: exercise exr:atk-josephus-general {level=4 source=graham1994}
设 $f(1) = \alpha$、$f(2n) = 2f(n) + \beta$ 和 $f(2n + 1) = 2f(n) + \gamma$ 为 $n \ge 1$。证明 $f(n) = 2^m \alpha + (2^m - 1 - l) \beta + l \gamma$ 对于 $n = 2^m + l$ 成立，且满足 $0 \le l < 2^m$，并验证这给出 @prop:atk-josephus。（尝试简单地选取 $f$，例如 $f(n) = 1$ 和 $f(n) = n$，找出使 $\alpha$、$\beta$ 和 $\gamma$ 分别被乘以的三个函数 $n$。）
:::

## 讨论

- @fig:atk-polya-loop把波利亚的四个阶段画成了一个循环。想一想最近让你花了一小时以上才解决的一个问题，不论是数学问题还是其他问题，和朋友讨论一下：你在这个循环中经过了哪些阶段，又跳过了哪个阶段。
- $R(n)$的表格骗过了很多人，而$J(n)$的表格没有。请讨论：在还没有证明之前，什么因素会让你更相信某个规律：是表格中的项数，是规律背后的理由，还是对新的一项做检验。
- 第6节说，审阅者只看书面的解答。和朋友交换一份书面解答，像审阅者那样阅读对方的解答，并在每个没有给出理由的步骤上做标记。
- 把握手问题讲给一个没听过这个问题的人。先让对方自己尝试十分钟。然后只用提问引导对方找到答案，提问顺序按第1节来：已知什么，答案是什么形式，极端情况告诉了我们什么。
- 一个小项目：写一个程序，在圆上随机画$n$个点，用`examples/D11/smallcases`中的`CircleRegions`统计区域数，并把该数与$1 + \binom{n}{2} + \binom{n}{4}$比较。然后把这些点放在正$n$边形的顶点上，对从6到12的$n$，制表列出少了多少个区域。
