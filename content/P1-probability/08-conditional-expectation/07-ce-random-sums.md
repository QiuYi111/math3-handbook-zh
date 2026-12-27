---
title: 随机和与沃尔德恒等式
---

一家保险公司每年收到$N$笔理赔，这些理赔的金额为$X_1, X_2, \dots$欧元。该公司支付的总金额是
$$ S = X_1 + X_2 + \cdots + X_N , $$
这是一个项数随机的随机和，当$N = 0$时$S = 0$。开头的骰子和硬币就是这种和：$H$是$N$个正面指示变量之和。@fig:ce-random-sum展示了六局游戏和$H$的分布。

::: figure fig:ce-random-sum {fig=p1-random-sum width=1}
项数随机的和。(a) 掷骰子和硬币六局：每行掷$N$次，实心方块表示正面，右侧是总和$H$。(b) $H$的分布$\mathbb{P}(H = h) = \frac16 \sum_{n=1}^{6} \binom{n}{h} 2^{-n}$，其均值$\frac74$用三角形标出。
:::

如果$N$是固定数值$n$，则期望值为$n\mu$，其中$\mu$是单个项的期望值。当$N$是随机变量且与各项相互独立时，给定$N = n$的条件期望为$n\mu$，塔式法则给出$\mathbb{E}[S] = \mathbb{E}[N\mu] = \mathbb{E}[N] \, \mu$：项数的期望值乘以单个项的期望值。

## 沃尔德恒等式

::: theorem thm:wald-identity (沃尔德恒等式)
设$X_1, X_2, \dots$是相互独立且同分布的随机变量，均值为$\mu$；设$N$取值于$\{0, 1, 2, \dots\}$，且$\mathbb{E}[N] < \infty$，并与序列$X_1, X_2, \dots$独立。设$S = X_1 + \cdots + X_N$。则
$$ \mathbb{E}[S] = \mathbb{E}[N] \, \mu . $$
如果也$\operatorname{Var}(X_1) = \sigma^2 < \infty$和$\mathbb{E}[N^2] < \infty$，那么
$$ \operatorname{Var}(S) = \mathbb{E}[N] \, \sigma^2 + \mu^2 \operatorname{Var}(N) . $$
:::

::: proof
我们给出当$X_i$为离散情形的证明；此时$S$是离散的，第1至4节中的工具可应用于配对$(N, S)$。一般情形需要离散$N$与任意可积$S$的塔法则，这同样可从N6的一般积分推出。

固定$n$，使$\mathbb{P}(N = n) > 0$。事件$\{N = n\}$与$(X_1, \dots, X_n)$独立，所以
$$ \mathbb{P}(S = s \mid N = n) = \frac{\mathbb{P}(N = n, \, X_1 + \cdots + X_n = s)}{\mathbb{P}(N = n)} = \mathbb{P}(X_1 + \cdots + X_n = s) . $$
给定$N = n$，和$S$具有$S_n = X_1 + \cdots + X_n$的规律。因此由$\mathbb{E}[S \mid N = n] = n\mu$得@thm:linearity-expectation，同样地得$\mathbb{E}\big[\sum_{i \le N} |X_i| \bigm| N = n\big] = n \, \mathbb{E}[|X_1|]$。

塔法则需要$\mathbb{E}[|S|] < \infty$。对于非负变量$T = \sum_{i \le N} |X_i|$，@thm:tower-rule的证明无需附加条件，因为非负项的双重级数可以任意顺序求和。所以$\mathbb{E}[T] = \sum_n n \, \mathbb{E}[|X_1|] \, \mathbb{P}(N = n) = \mathbb{E}[N] \, \mathbb{E}[|X_1|] < \infty$。由于$|S| \le T$，变量$S$具有期望值，且塔法则给出$\mathbb{E}[S] = \mathbb{E}[\mathbb{E}[S \mid N]] = \mathbb{E}[N\mu] = \mathbb{E}[N] \, \mu$。

对于方差，已知$N = n$的和具有方差$n\sigma^2$，因为独立变量的方差相加（@thm:variance-of-sum）。所以$\mathbb{E}[S^2 \mid N = n] = n\sigma^2 + n^2\mu^2$，同样的论证对非负项给出$\mathbb{E}[S^2] = \mathbb{E}[N] \sigma^2 + \mu^2 \mathbb{E}[N^2] < \infty$。现在由@thm:total-variance与$\mathbb{E}[S \mid N] = N\mu$和$\operatorname{Var}(S \mid N) = N\sigma^2$可得
$$ \operatorname{Var}(S) = \mathbb{E}[N\sigma^2] + \operatorname{Var}(N\mu) = \mathbb{E}[N] \, \sigma^2 + \mu^2 \operatorname{Var}(N) . $$
:::

::: lean thm:wald-identity
:::

对于骰子和硬币，$\mu = \frac12$，$\sigma^2 = \frac14$，$\mathbb{E}[N] = \frac72$和$\operatorname{Var}(N) = \frac{35}{12}$，因此$\operatorname{Var}(H) = \frac78 + \frac{35}{48} = \frac{77}{48}$，如第4节所述。

::: example ex:ce-wald-examples (随机和)
1. 保险公司预计有$\mathbb{E}[N] = 200$笔理赔，方差为$\operatorname{Var}(N) = 200$，如同泊松分布（@def:poisson）。理赔的均值为1000欧元，标准差为1500欧元。则为$\mathbb{E}[S] = 200\,000$欧元，$\operatorname{Var}(S) = 200 \cdot 1500^2 + 1000^2 \cdot 200 = 6.5 \cdot 10^8$的标准差约为$25\,500$欧元。
2. 一只母鸡下$N$个蛋，每个蛋孵化的概率为$p$，且相互独立。有$K = \mathbf{1}_1 + \cdots + \mathbf{1}_N$只孵出的小鸡，我们得到$\mathbb{E}[K] = p \, \mathbb{E}[N]$和$\operatorname{Var}(K) = p(1 - p) \, \mathbb{E}[N] + p^2 \operatorname{Var}(N)$。对于均值为$\lambda$的泊松分布$N$，两者相等为$p\lambda$；@exr:ce-poisson-split表明$K$此时是均值为$p\lambda$的泊松分布。
:::

## 当计数者观察各项时

在许多情况下，$N$并不独立于各项。一个赌徒一直玩下去，直到规则规定停止，而该规则会根据已有的结果来判断何时停止。沃尔德本人的定理涵盖了这种情况。当对每个$n$，事件$\{N = n\}$仅由$X_1, \dots, X_n$决定时，称$N$为停时：你可以在不查看未来的情况下知道何时停止。沃尔德证明了，当停时$N$满足$\mathbb{E}[N] < \infty$[@wald1944]时，$\mathbb{E}[S] = \mathbb{E}[N] \, \mu$仍然成立。其思路是写出$S = \sum_{i \ge 1} X_i \mathbf{1}_{\{N \ge i\}}$。事件$\{N \ge i\}$是$\{N \le i - 1\}$的补集，因此由$X_1, \dots, X_{i-1}$决定，且与$X_i$独立。因此每一项的期望值均为$\mu \, \mathbb{P}(N \ge i)$，而尾部公式（@prop:tail-formula）将这些项相加得到$\mu \, \mathbb{E}[N]$。@exr:ce-wald-proof要求你在$N$有界的情况下完成证明。

::: example ex:ce-wald-stopping (掷骰子直到出现第一个六点。)
掷一个公平的骰子，直到首次出现6为止，设$S$为所有点数之和（包含6）。掷骰子的次数$N$是一个停时，且满足$\mathbb{E}[N] = 6$，因此$\mathbb{E}[S] = 6 \cdot 3.5 = 21$。验证：在6之前的所有$N - 1$次掷骰结果在$\{1, \dots, 5\}$上均匀分布，其均值为3，故$\mathbb{E}[S] = 3 \cdot 5 + 6 = 21$。
:::

这是一个反例。设$X_1, X_2, \dots$为相互独立的公平比特，其中$\mathbb{P}(X_i = 1) = \mathbb{P}(X_i = 0) = \frac12$，令$N = 2$当$X_2 = 1$成立时，否则令$N = 1$。这个$N$具有前瞻性：为了决定在第一个比特后是否停止，它需要读取第二个比特。则$S = X_1 + X_2$在两种情况下均成立，所以$\mathbb{E}[S] = 1$。但$\mathbb{E}[N] \, \mu = \frac32 \cdot \frac12 = \frac34$。恒等式不成立。

::: pitfall pit:ce-wald-independence (检查 N 如何依赖于各项。)
Wald恒等式需要$N$与各项独立，或一个停时，以及$\mathbb{E}[N] < \infty$。不要使用$\mathbb{E}[S] = \mathbb{E}[N] \mu$来表示观察未来项的计数，如反例所示。方差的公式需要$N$与各项的独立性：对于停时，这种独立性可能失效（@exr:ce-random-sum-variance）。
:::

::: check chk:ce-random-sums
1. 一辆公交车载有$N$名乘客，其中$\mathbb{E}[N] = 30$名和$\operatorname{Var}(N) = 25$名，每位乘客支付2欧元。求收入的均值和方差。如果每位乘客支付2或3欧元，概率分别为$\frac12$，且彼此独立呢？
2. 掷一枚公平硬币，直到出现第一次正面为止，设$S$为尾数的个数。使用Wald恒等式，其中$X_i$是第$i$次投掷出现尾子的指示变量。
3. 设$N$为第一次出现正面之前的抛掷。为什么$N$不是停时？
:::
