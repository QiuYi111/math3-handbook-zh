---
title: 尾部公式
---

设$N$为公平硬币连续抛掷直到首次出现正面所需的次数。在@sec:exp-discrete中，我们用柯西乘积求得$\mathbb{E}[N] = 2$。这里有一种更简短的方法。把$N$写成指示变量之和：$N = \sum_{n \ge 1} \mathbf{1}_{\{N \ge n\}}$，因为恰好当$n = 1, \ldots, N$时，相应的指示变量为1。前$n - 1$次抛掷均为反面，其概率为$2^{-(n-1)}$，所以
$$ \mathbb{E}[N] = \sum_{n=1}^{\infty} \mathbb{P}(N \ge n) = 1 + \tfrac12 + \tfrac14 + \cdots = 2 . $$
从指示变量之和过渡到概率之和，是无穷多项的线性性质，需要证明。本节给出这一证明，并对有密度的变量给出同一公式。

## 公式

::: proposition prop:tail-formula (尾部公式)
1. 设随机变量$N$取值于$\{0, 1, 2, \ldots\}$。则在$[0, \infty]$中，
$$ \mathbb{E}[N] = \sum_{n=1}^{\infty} \mathbb{P}(N \ge n) . $$
2. 设$X \ge 0$具有分段连续密度$f$和分布函数$F$。则在$[0, \infty]$中，
$$ \mathbb{E}[X] = \int_0^\infty \big(1 - F(x)\big) \, dx = \int_0^\infty \mathbb{P}(X > x) \, dx . $$
:::

::: proof
第一部分：设$p(k) = \mathbb{P}(N = k)$。则由可数可加性，$\mathbb{P}(N \ge n) = \sum_{k \ge n} p(k)$。对满足$1 \le n \le k$的所有项$p(k)$都非负，而非负项的和可以按任意方式分组。先按$n$分组，再按$k$分组：
$$ \sum_{n=1}^{\infty} \sum_{k=n}^{\infty} p(k) = \sum_{k=1}^{\infty} \sum_{n=1}^{k} p(k) = \sum_{k=1}^{\infty} k \, p(k) = \mathbb{E}[N] . $$

第2部分：分布函数$F$是连续的，在$f$连续的每一点处，$F' = f$（N1，第11章）。在$f$连续的每一段上，$-x(1 - F(x))$的导数为$x f(x) - (1 - F(x))$。对$[0, M]$的各段积分。由于$F$是连续的，相邻两段的边界项相互抵消，因此得到
$$ \int_0^M x f(x) \, dx = \int_0^M \big(1 - F(x)\big) \, dx - M \big(1 - F(M)\big) . $$
若$\mathbb{E}[X] < \infty$，则$M (1 - F(M)) = \int_M^\infty M f(x) \, dx \le \int_M^\infty x f(x) \, dx$，当$M \to \infty$时趋于0。因此，两个在$[0, M]$上的积分具有相同的极限。若$\mathbb{E}[X] = \infty$，则$\int_0^M (1 - F) \ge \int_0^M x f(x) \, dx \to \infty$，两边都是$\infty$。
:::

::: lean prop:tail-formula
:::

该公式对每个随机变量$X \ge 0$成立，因为$\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > x) \, dx$；一般性证明见N6。@fig:exp-tail-formula说明了其含义。$F$的图像与直线$y = 1$之间的面积是期望值。在离散情况下，把这块面积切成宽为1的列：位于$[n - 1, n)$上方的列高度为$\mathbb{P}(N \ge n)$。也可以把它切成行：在$F$于$k$处跳跃的行，高度为$p(k)$，长度为$k$。这两种累加面积的方法，就是第1部分证明的两种方法。

::: figure fig:exp-tail-formula {fig=p1-tail-formula width=1}
期望值即分布函数上方、直线 y = 1 下方的面积。（a）公平硬币第一次出现正面：阴影部分的面积为$\sum_n \mathbb{P}(N \ge n) = 2$，被切成了若干列。（b）速率为1的指数分布：$F(x) = 1 - e^{-x}$与直线 y = 1 之间的面积为$\int_0^\infty e^{-x} \, dx = 1$。
:::

## 例子

::: example ex:exp-tail-examples (由尾概率求期望)
1. 正面概率为$q$时首次出现正面：由几何级数，$\mathbb{P}(N \ge n) = (1 - q)^{n - 1}$，因此$\mathbb{E}[N] = \sum_{n \ge 1} (1 - q)^{n-1} = \frac1q$。这正是@sec:exp-discrete的结论，但没有使用柯西乘积。
2. 速率为$\lambda$的指数分布：$\mathbb{P}(X > x) = e^{-\lambda x}$，因此$\mathbb{E}[X] = \int_0^\infty e^{-\lambda x} \, dx = \frac1\lambda$，无需分部积分。
3. 两个骰子中的较大值$M$：对$n = 1, \ldots, 6$，$\mathbb{P}(M \ge n) = 1 - \frac{(n-1)^2}{36}$，因此$\mathbb{E}[M] = 6 - \frac{0 + 1 + 4 + 9 + 16 + 25}{36} = \frac{161}{36}$，与@ex:exp-two-dice相同。
:::

对于有正有负的变量，把公式分别用于$X^+$和$X^-$。当两个积分都有限时，得到$\mathbb{E}[X] = \int_0^\infty (1 - F(x)) \, dx - \int_{-\infty}^0 F(x) \, dx$：即$F$右侧上方的面积，减去$F$左侧下方的面积。

## 圣彼得堡游戏

一家赌场开设了一个游戏。一枚均匀的硬币连续抛掷，直到第一次出现正面。如果第$N$次抛掷时出现正面，你就赢得$Y = 2^N$欧元。什么样的价格是公道的（@fig:exp-st-petersburg）？丹尼尔·伯努利于1738年在圣彼得堡科学院的论文中发表了这个问题[@bernoulli1738]。收益$2^n$的概率为$2^{-n}$，因此每次抛掷都使期望值增加1欧元：
$$ \mathbb{E}[Y] = \sum_{n=1}^{\infty} 2^n \cdot 2^{-n} = 1 + 1 + 1 + \cdots = \infty . $$
用尾部的说法：对$2^{k-1} < y \le 2^k$，事件$Y \ge y$就是事件$N \ge k$，其概率为$2^{1-k}$。因此$\frac1y < \mathbb{P}(Y \ge y) \le \frac2y$，尾部下方的面积像$\frac1y$的积分一样发散。

::: figure fig:exp-st-petersburg {fig=p1-st-petersburg width=1}
圣彼得堡游戏。（a）各收益$2^n$的概率$2^{-n}$（条形），以及这些收益对期望值的贡献$2^n \cdot 2^{-n} = 1$（点）：期望值的部分和可以无限增长。（b）一次模拟中前$n$局的平均收益（彩色），与$\log_2 n$比较（灰色）。平均值随$n$增长，并在每次罕见的大收益处跳跃。
:::

所以，按本章开头的标准，没有哪个有限的价格是公道的。但很少有人愿意花20欧元去玩。伯努利的解答是用金钱的对数来衡量价值，而不是用金额本身：$\log_2 Y = N$的期望值是2，不算大。第二个解答从赌场的资金出发。一家只有$2^{30}$欧元（约十亿）的赌场，付不出更多。收益$\min(2^N, 2^{30})$的期望是$\sum_{n=1}^{30} 1 + 2^{30} \cdot 2^{-30} = 31$欧元。第三个解答来自威廉·费勒1945年的工作[@feller1945]：玩$n$局，长期来看每局多少钱才公道？如@exr:exp-st-petersburg所示，大约是每局$\log_2 n$欧元。@fig:exp-st-petersburg（b）把平均收益与$\log_2 n$作了比较。

::: pitfall pit:exp-tail-index (尾和从哪里开始)
第1部分中的求和从$n = 1$开始，第一项是$\mathbb{P}(N \ge 1)$。从$n = 0$开始的求和还要加上$\mathbb{P}(N \ge 0) = 1$，结果为$\mathbb{E}[N] + 1$。等价形式是$\mathbb{E}[N] = \sum_{n \ge 0} \mathbb{P}(N > n)$。另外，第1部分适用于$\{0, 1, 2, \ldots\}$中的值：其他值请用第2部分或一般形式。
:::

::: check chk:exp-tail
1. 用尾部公式求公平骰子的期望值。
2. 设$X \ge 0$满足：对$x \ge 0$，$\mathbb{P}(X > x) = (1 + x)^{-2}$。求$\mathbb{E}[X]$。把指数换成1，同一公式是否给出有限的期望值？
3. 在圣彼得堡游戏中，赌场最多能付$2^{20}$欧元。求平均收益。
:::
