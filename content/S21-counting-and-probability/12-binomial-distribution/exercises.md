---
title: 练习
---

::: exercise exr:bdi-which {level=1}
下列哪些是针对固定$n$的$n$次伯努利试验？如果是，请给出$n$和$p$。(a) 抛一枚骰子10次，出现大于4的点数算成功。(b) 从一副牌中发5张牌，拿到黑桃算成功。(c) 一名玩家一直罚球，直到第一次未中。(d) 一大袋种子中的50粒种子，每粒都以概率0.8独立发芽，发芽的种子算成功。
:::

::: exercise exr:bdi-family {level=1}
一个家庭有4个孩子。假设每个孩子是男孩的概率为$\frac{1}{2}$，且相互独立。求有两个男孩和两个女孩的概率。求一种性别有3个孩子、另一种性别有1个孩子的概率。哪一个更可能？
:::

::: exercise exr:bdi-shooter {level=1}
每次投篮命中的概率为0.4，各次投篮相互独立，一名球员共投篮8次。求恰好命中3次和至少命中1次的概率。求命中次数的均值和标准差。
:::

::: exercise exr:bdi-bulbs {level=1}
某工厂生产灯泡，其中3%是坏的。一盒装20只灯泡。求盒中没有坏灯泡的概率，以及至多有一只坏灯泡的概率。求一盒中坏灯泡数的期望。
:::

::: exercise exr:bdi-seven {level=1}
制作$\operatorname{Bin}(7, \frac{1}{2})$的表格。用@prop:bdi-mode找出其最可能的值，并在表格中验证。
:::

::: exercise exr:bdi-np {level=1}
一个服从二项分布的随机变量的期望为12，标准差为3。求$n$和$p$。
:::

::: exercise exr:bdi-rolls {level=2}
你需要掷几次骰子，才能使出现至少一个六的概率超过 0.9？
:::

::: exercise exr:bdi-planes {level=2}
一架飞机有50个座位。航空公司售出52张票，因为每位乘客都来乘机的概率为0.9，且各乘客是否来乘机相互独立。求来乘机的乘客多于座位数的概率。求来乘机的乘客数的期望。
:::

::: exercise exr:bdi-series {level=2}
两队进行系列赛，先赢得4场的队获胜。A队每场获胜的概率为0.6，各场相互独立。解释为什么A队赢得系列赛的概率等于：如果7场全部打完，A队至少赢4场的概率。求这个概率。
:::

::: exercise exr:bdi-mirror {level=2}
设$X$服从分布$\operatorname{Bin}(n, p)$，且$Y$服从分布$\operatorname{Bin}(n, 1 - p)$。用@thm:bdi-formula的公式证明：对每个$k$，都有$P(X = k) = P(Y = n - k)$。
:::

::: exercise exr:bdi-guess {level=2}
一份测验有12道题，每道题有3个选项。一名学生每道题都靠猜测作答。求答对题数的期望和标准差。求至少答对6题的概率。
:::

::: exercise exr:bdi-which-p {level=2}
设$X$具有分布$\operatorname{Bin}(20, p)$。对于哪些$p$的值，5是$X$最可能的取值？
:::

::: exercise exr:bdi-six-tosses {level=2}
一枚硬币掷6次，出现5次正面。求对于一枚公平的硬币，结果与3相差至少这么多（无论偏多还是偏少）的概率。你怀疑这枚硬币不公平吗？掷6次出现多少次正面会让你怀疑？
:::

::: exercise exr:bdi-even {level=3}
设$X$服从分布$\operatorname{Bin}(n, p)$，且$q = 1 - p$。证明
$$ P(X \text{ is even}) = \frac{1 + (q - p)^n}{2}. $$
检查规则$n = 2$。
:::

::: exercise exr:bdi-mean-direct {level=3}
使用分布$\operatorname{Bin}(n, p)$的期望值定义，运用规则$k \binom{n}{k} = n \binom{n-1}{k-1}$中的@prop:cmb-chair和@thm:bnt-binomial，证明$E(X) = np$。
:::

::: exercise exr:bdi-sum {level=3}
设$X$为前$m$次伯努利试验中的成功次数，其中$m + n$为试验总次数；$Y$为后$n$次试验中的成功次数。解释为什么$X + Y$服从分布$\operatorname{Bin}(m + n, p)$。比较求$P(X + Y = k)$的两种方法，并推导出@exr:bnt-vandermonde的规则。
:::

::: exercise exr:bdi-points {level=4}
两名玩家进行多轮比赛，每轮双方获胜的概率都是$\frac{1}{2}$。先赢得规定轮数的一方赢得赌注。比赛在A玩家还需赢2轮、B玩家还需赢3轮时中断。(a) 解释为什么比赛最多再进行4轮就结束。(b) 求A获胜的概率，并把32枚硬币的赌注公平分配。(c) 求当A还需赢$a$轮、B还需赢$b$轮时，A获胜的概率公式。
:::

::: exercise exr:bdi-how-many {level=4}
设$X$为进行$n$次硬币抛掷时出现正面的次数。正面的概率为$p$。（a）使用@exr:rvr-chebyshev证明
$$ P\left(\left|\frac{X}{n} - p\right| \ge 0.1\right) \le \frac{p(1 - p)}{0.01\, n} \le \frac{25}{n}. $$
(b) 对每个$p$，抛掷多少次能使这个概率至多为0.05？(c) 解释为什么对每个$\varepsilon > 0$，当$n$增大时，$\frac{X}{n}$与$p$相差至少$\varepsilon$的概率趋于0。
:::

## 议一议

1. 预报说未来10天每天都有70%的概率下雨。下雨天数是否是二项随机变量？讨论@sec:bdi-trials中的三个条件。
2. 抛100次硬币，最可能出现正面次数的概率也只有0.08。一个数值怎么能既是最可能的取值，又仍然不太可能发生呢？
3. 掷20次出现16次正面后，一位朋友说“硬币是公平的概率是0.012”。这句话有什么问题？
4. 项目。每位同学掷一枚硬币20次，记下正面出现的次数。把全班的数据画成条形图，并与@fig:bdi-tail比较。求这些数据的平均数和标准差，并与10和$\sqrt{5} \approx 2.24$比较。8到12之间的数据占多少比例？二项分布给出的比例约为0.74。
