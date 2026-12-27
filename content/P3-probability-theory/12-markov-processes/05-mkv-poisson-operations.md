---
title: 稀疏化、叠加与检验悖论
---

顾客以速率$\lambda = 5$到达，每位顾客以概率$0.3$购买，由一枚独立的硬币决定。买方是否构成泊松过程？他们能否告诉我们其他人的信息？Go函数`ThinStats`在$[0, 1]$上用种子$5$运行$10^5$次。买方的计数均值为$1.4980$，方差为$1.4991$，其他人的则为$3.5013$和$3.5089$。两个计数的协方差为$-0.0081$。所以两个计数看起来都服从泊松分布，均值分别为$1.5$和$3.5$；两者看起来相互独立，尽管它们来自同一串到达。

::: theorem thm:mkv-thinning (稀疏化)
设$(N_t)$是速率为$\lambda$的泊松过程，到达时间为$T_1 < T_2 < \cdots$，设$\xi_1, \xi_2, \ldots$是相互独立的硬币，满足$\mathbb{P}(\xi_n = 1) = p$，且与$(N_t)$独立。令$N^1_t$统计满足$T_n \le t$且$\xi_n = 1$的$n$的个数，令$N^2_t = N_t - N^1_t$。则$N^1$和$N^2$是相互独立的泊松过程，速率分别为$p \lambda$和$(1 - p) \lambda$。
:::

::: proof
对两个过程，@def:mkv-poisson-process的第1部分都显然成立。固定$0 = t_0 < t_1 < \cdots < t_k$，令$\Delta_j = t_j - t_{j-1}$。$N$在$k$个区间上的增量相互独立，分布为$\operatorname{Poisson}(\lambda \Delta_j)$。给定这些计数$n_1, \ldots, n_k$后，$k$个区间中到达的硬币在序列$(\xi_n)$中构成互不相交的块。因此各区间内买方的个数相互独立，分布为$\operatorname{Bin}(n_j, p)$。记$q = 1 - p$，每个$j$的区间中有$a_j$个$N^1$的到达和$b_j$个$N^2$的到达的概率为
$$ \prod_{j=1}^{k} e^{-\lambda \Delta_j} \frac{(\lambda \Delta_j)^{a_j + b_j}}{(a_j + b_j)!} \binom{a_j + b_j}{a_j} p^{a_j} q^{b_j} = \prod_{j=1}^{k} e^{-p \lambda \Delta_j} \frac{(p \lambda \Delta_j)^{a_j}}{a_j!} \cdot e^{-q \lambda \Delta_j} \frac{(q \lambda \Delta_j)^{b_j}}{b_j!} , $$
因为$e^{-\lambda \Delta_j} = e^{-p \lambda \Delta_j} e^{-q \lambda \Delta_j}$。所以$2k$个增量相互独立，分布分别为$\operatorname{Poisson}(p \lambda \Delta_j)$和$\operatorname{Poisson}(q \lambda \Delta_j)$。这就证明了$N^1$和$N^2$的第2和第3部分。这一对的有限维分布是乘积，因此两个过程相互独立。
:::

这就是**稀疏化**。把硬币换成$m$种颜色，概率为$p_1, \ldots, p_m$，同样的计算给出$m$个相互独立的泊松过程，速率为$p_i \lambda$。这就是染色定理[@kingman1993，第5章]。反过来，可以把过程合并。

::: proposition prop:mkv-superposition (叠加)
设$N^1$和$N^2$是速率分别为$\lambda_1$和$\lambda_2$的独立泊松过程。则$N = N^1 + N^2$是一个速率为$\lambda_1 + \lambda_2$的泊松过程。其首次到达来自$N^1$的概率为$\lambda_1 / (\lambda_1 + \lambda_2)$。
:::

::: proof
$N^2$的每个到达时间都有密度，且与$N^1$独立，所以它以概率$0$落在$N^1$的可数多个到达时间上。因此几乎必然地，$N$只以大小$1$的跳跃上升。对$s < t$，$N_t - N_s$是两个独立计数之和，分布分别为$\operatorname{Poisson}(\lambda_1 (t - s))$和$\operatorname{Poisson}(\lambda_2 (t - s))$。当$X \sim \operatorname{Poisson}(a)$和$Y \sim \operatorname{Poisson}(b)$独立时，二项式定理给出
$$ \mathbb{P}(X + Y = k) = \sum_{j=0}^{k} e^{-a} \frac{a^j}{j!} e^{-b} \frac{b^{k-j}}{(k-j)!} = e^{-(a+b)} \frac{(a + b)^k}{k!} . $$
$N$在不相交区间上的增量是$N^1$和$N^2$的独立增量的函数，这些增量分别来自互不相交的组，因此这些增量相互独立。$N^1$和$N^2$的首次到达相互独立，服从分布$\operatorname{Exp}(\lambda_1)$和$\operatorname{Exp}(\lambda_2)$，且首先到达的是$N^1$的概率为$\int_0^\infty \lambda_1 e^{-\lambda_1 s} e^{-\lambda_2 s} \, ds = \lambda_1 / (\lambda_1 + \lambda_2)$。
:::

@fig:mkv-thinning展示了两种运算。

::: figure fig:mkv-thinning {fig=p3-mkv-thinning width=1.0 panels=2}
在$[0, 4]$上的稀疏化与叠加，使用numpy种子$5$。(a) 顶行是速率$5$过程的到达：每个以概率$0.3$送到中行，否则送到底行。(b) 顶两行是速率$1$和$2$的过程，底行是它们的并集，即速率$3$的过程。
:::

## 检验悖论

公交车按速率$1$的泊松过程到达，所以相邻公交车的平均间隔为$1$。你在时刻$t = 10$到达。你落入的那个间隔的平均长度是多少？Go函数`Inspection`用种子$6$运行$10^5$个过程。首个间隔的均值为$1.0004$，但覆盖时刻$10$的间隔均值为$2.0028$。长间隔比短间隔更可能覆盖一个固定时刻，所以你看到的间隔偏向较长的那些。

::: proposition prop:mkv-inspection (检验悖论)
设$(N_t)$为速率$\lambda$的泊松过程，固定$t > 0$，令$L_t = T_{N_t + 1} - T_{N_t}$为覆盖$t$的间隙长度。则$L_t = A_t + R_t$，其中$A_t = t - T_{N_t}$和$R_t = T_{N_t + 1} - t$，且

1. $R_t \sim \operatorname{Exp}(\lambda)$与$A_t$独立，且$A_t$在$E \sim \operatorname{Exp}(\lambda)$时服从$\min(E, t)$的分布；
2. $\mathbb{E}[L_t] = (2 - e^{-\lambda t}) / \lambda$;
3. 在$[0, t]$上，$L_t$的密度为$\lambda^2 x e^{-\lambda x}$，即两个服从$\operatorname{Exp}(\lambda)$的独立随机变量之和的密度。
:::

::: proof
时间$R_t$是平移过程$N_{t+u} - N_t$的首次到达时刻。由@thm:mkv-poisson-increments知，它服从分布$\operatorname{Exp}(\lambda)$，且与$\mathcal{F}_t$独立，而$A_t$关于$\mathcal{F}_t$可测。对于$0 \le a < t$，$A_t > a$表示在$(t - a, t]$内没有到达，因此$\mathbb{P}(A_t > a) = e^{-\lambda a}$；而$A_t \le t$总是成立。这正是$\min(E, t)$的分布，第一部分得证。第二部分由$\mathbb{E}[\min(E, t)] = \int_0^t e^{-\lambda a} \, da = (1 - e^{-\lambda t}) / \lambda$推出。对于第三部分，取$E$与$R_t$独立。对于$x \le t$，事件$\{\min(E, t) + R_t \le x\}$推出$E < t$，因此它与$\{E + R_t \le x\}$只相差一个零测集。所以$L_t$与$E + R_t$在$[0, t]$上有相同的分布函数，而两个指数密度的卷积是$\lambda^2 x e^{-\lambda x}$，即$\operatorname{Gamma}(2, \lambda)$（P1，@def:gamma-law）的密度。
:::

对于$\lambda = 1$和$t = 10$，第二部分给出$2 - e^{-10} = 1.99995$，模拟结果为$2.0028$。@fig:mkv-inspection显示了间隙及其分布。

::: figure fig:mkv-inspection {fig=p3-mkv-inspection width=1.0 panels=2}
速率$1$的过程的检查悖论。（a）一个过程在$[0, 20]$上的到达，由numpy种子$15$生成，并标出了覆盖$t = 10$的间隙。（b）$100\,000$次运行中覆盖间隙的长度，由numpy种子$6$生成，按宽度$0.25$分箱，与密度$x e^{-x}$对比。虚线密度$e^{-x}$是典型间隙的分布。
:::

::: check chk:mkv-poisson-operations
1. 来电按每小时$4$次的速率到达，每次通话是长通话的概率为$\frac14$。求两小时内没有长通话的概率。
2. 在@prop:mkv-superposition中，已知$N_1 = 5$，$N^1_1$的分布是什么？
3. 对于$x > t$，证明$\mathbb{P}(L_t > x) = (1 + \lambda t) e^{-\lambda x}$。为什么这小于@prop:mkv-inspection第3部分中密度的尾部$(1 + \lambda x) e^{-\lambda x}$？
:::
