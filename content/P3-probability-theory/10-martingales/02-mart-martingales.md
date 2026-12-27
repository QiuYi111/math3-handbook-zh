---
title: 鞅
---

公平游戏需要记录玩家在每个时刻知道什么，并规定下一时刻的财富以当前财富为条件均值。本章中$(\Omega, \mathcal{F}, \mathbb{P})$是一个概率空间，时间取$n = 0, 1, 2, \ldots$。

::: definition def:mart-filtration (滤子)
**滤子**是σ-代数序列$(\mathcal{F}_n)_{n \ge 0}$，满足$\mathcal{F}_0 \subseteq \mathcal{F}_1 \subseteq \cdots \subseteq \mathcal{F}$和$\mathcal{F}_\infty = \sigma\big(\bigcup_n \mathcal{F}_n\big)$。过程$(X_n)_{n \ge 0}$称为**适应**的，若每个$n$对应的$X_n$都是$\mathcal{F}_n$-可测的。过程$(X_n)$的自然滤子是$\mathcal{F}_n^X = \sigma(X_0, \ldots, X_n)$。
:::

$\mathcal{F}_n$包含时刻$n$时已知的事件，且不会被遗忘。@fig:mart-filtration展示了抛硬币三次的自然滤子。

::: figure fig:mart-filtration {fig=p3-mart-filtration width=1.0 panels=2}
抛硬币三次的自然滤子。(a) 抛掷的树：从根到叶的一条路径是一个结果。(b) 生成$\mathcal{F}_0, \ldots, \mathcal{F}_3$的八个结果的划分。一个变量是$\mathcal{F}_k$-可测的，当它在第$\mathcal{F}_k$行每个单元上取常值，即它只依赖于前$k$次抛掷。
:::

::: definition def:mart-martingale (马丁格尔)
设$(X_n)$适应于$(\mathcal{F}_n)$，对每个$n$有$\mathbb{E}\lvert X_n \rvert < \infty$。则$(X_n)$是一个**鞅**，若
$$ \mathbb{E}[X_{n+1} \mid \mathcal{F}_n] = X_n \qquad \text{for each } n \ge 0 , $$ {#eq:mart-property}
若对每个$n$，都有$\mathbb{E}[X_{n+1} \mid \mathcal{F}_n] \ge X_n$，则称为**子鞅**；若对每个$n$，都有$\mathbb{E}[X_{n+1} \mid \mathcal{F}_n] \le X_n$，则称为**超鞅**，几乎必然成立。
:::

$(X_n)$是超鞅，当且仅当$(-X_n)$是子鞅。未指明滤子时，指的自然滤子。在@fig:mart-filtration的树上，鞅是节点的一种标记，使每个标记等于其两个子节点标记的平均值。

由塔法则（@thm:cexp-properties），对于鞅和$m > n$，
$$ \mathbb{E}[X_m \mid \mathcal{F}_n] = \mathbb{E}\big[\mathbb{E}[X_m \mid \mathcal{F}_{m-1}] \bigm| \mathcal{F}_n\big] = \mathbb{E}[X_{m-1} \mid \mathcal{F}_n] = \cdots = X_n , $$
所以 $\mathbb{E}[X_m] = \mathbb{E}[X_0]$。对于子鞅，相同的步骤可得 $\mathbb{E}[X_m \mid \mathcal{F}_n] \ge X_n$ 和 $\mathbb{E}[X_m] \ge \mathbb{E}[X_n]$。

::: proposition prop:mart-examples (基本鞅)
设$\xi_1, \xi_2, \ldots$相互独立且可积，$\mathcal{F}_0 = \{\emptyset, \Omega\}$、$\mathcal{F}_n = \sigma(\xi_1, \ldots, \xi_n)$和$S_n = \xi_1 + \cdots + \xi_n$具有$S_0 = 0$。

1. 和：若对每个$\mathbb{E}[\xi_k] = 0$成立$k$，则$(S_n)$是鞅。若对每个$\mathbb{E}[\xi_k] \ge 0$成立$k$，则是子鞅。
2. 平方：若$\mathbb{E}[\xi_k] = 0$和$\operatorname{Var}(\xi_k) = \sigma_k^2 < \infty$，则$S_n^2 - \sum_{k \le n} \sigma_k^2$是鞅。
3. 乘积：若$\xi_k \ge 0$和$\mathbb{E}[\xi_k] = 1$，则$M_n = \xi_1 \cdots \xi_n$，且$M_0 = 1$，是一个鞅。
4. 对每个滤子$(\mathcal{G}_n)$和可积的$Y$，$M_n = \mathbb{E}[Y \mid \mathcal{G}_n]$是关于$(\mathcal{G}_n)$的鞅。
:::

::: proof
这些过程是适应的。由于$\xi_{n+1}$与$\mathcal{F}_n$独立，当$g(\xi_{n+1})$可积时，$\mathbb{E}[g(\xi_{n+1}) \mid \mathcal{F}_n] = \mathbb{E}[g(\xi_{n+1})]$成立（@prop:cexp-independent）。

1. $\mathbb{E}[S_{n+1} \mid \mathcal{F}_n] = S_n + \mathbb{E}[\xi_{n+1}]$由线性性质得出。

2. $S_n \xi_{n+1}$由@prop:indep-mean-product可积。展开$S_{n+1}^2 = S_n^2 + 2 S_n \xi_{n+1} + \xi_{n+1}^2$。提取已知量得$\mathbb{E}[S_n \xi_{n+1} \mid \mathcal{F}_n] = S_n \mathbb{E}[\xi_{n+1}] = 0$，因此$\mathbb{E}[S_{n+1}^2 \mid \mathcal{F}_n] = S_n^2 + \sigma_{n+1}^2$。

3. 由独立性$\mathbb{E}[M_n] = 1$。提取已知部分，对于非负乘积$M_n \xi_{n+1}$，得$\mathbb{E}[M_{n+1} \mid \mathcal{F}_n] = M_n \mathbb{E}[\xi_{n+1}] = M_n$。

4. 由@thm:cexp-properties得$\mathbb{E}\lvert M_n \rvert \le \mathbb{E}\lvert Y \rvert$，且塔法则给出$\mathbb{E}[M_{n+1} \mid \mathcal{G}_n] = \mathbb{E}[Y \mid \mathcal{G}_n] = M_n$。
:::

对于公平随机游走，$S_n$和$S_n^2 - n$是鞅。如果$\xi_k$独立同分布，且$\varphi(\theta) = \mathbb{E}[e^{\theta \xi_1}] < \infty$，则第3部分取因子$e^{\theta \xi_k} / \varphi(\theta)$表明$e^{\theta S_n} / \varphi(\theta)^n$是鞅。第9章开头例子中的二进平均是第4部分的一个鞅。

::: example ex:mart-polya (波利亚罐模型)
一个罐子里有一个红球和一个蓝球。每一步，我们等概率地抽出一个球，再把它放回，并加入一个同色的球。经过$n$步后，罐子里共有$n + 2$个球，其中$R_n$个是红球，$M_n = R_n / (n + 2)$。已知前$n$次抽取的结果，下一次抽到红球的概率是$M_n$，所以
$$ \mathbb{E}[M_{n+1} \mid \mathcal{F}_n] = \frac{R_n + M_n}{n + 3} = \frac{R_n}{n + 2} = M_n . $$
增量并不独立。函数`Polya`用种子$7$运行$10^5$个罐子，各进行$1000$步。分数$M_{1000}$的均值为$0.50021$，方差为$0.08296$，接近$[0, 1]$上均匀分布的方差$\frac{1}{12}$（@exr:mart-polya）。
:::

::: proposition prop:mart-convex (鞅的凸函数)
设$\varphi \colon \mathbb{R} \to \mathbb{R}$是凸函数，并设$(X_n)$是适应过程，使得对每个$n$，$\varphi(X_n)$可积。如果$(X_n)$是鞅，或者是子鞅且$\varphi$单调不减，那么$(\varphi(X_n))$是子鞅。因此对于鞅$(X_n)$，$\lvert X_n \rvert$、$X_n^+$，以及在每个$X_n \in L^2$时，$X_n^2$都是子鞅。
:::

::: proof
$\varphi$连续，因此$\varphi(X_n)$是适应的。由@thm:cexp-conditional-jensen，有$\mathbb{E}[\varphi(X_{n+1}) \mid \mathcal{F}_n] \ge \varphi\big(\mathbb{E}[X_{n+1} \mid \mathcal{F}_n]\big)$，且右边是鞅的$\varphi(X_n)$，在第二种情形下至少为$\varphi(X_n)$。
:::

::: check chk:mart-martingales
1. 对于公平随机游走，$S_n^3 - 3n S_n$是鞅吗？$S_n^2$是鞅、子鞅，还是都不是？
2. 在@fig:mart-filtration中，设$X_3$为一枚公平硬币正面出现的次数，且$X_k = \mathbb{E}[X_3 \mid \mathcal{F}_k]$。求$X_2$、$X_1$和$X_0$。
3. 证明：满足$X_n \ge 0$和$X_0 = 0$的鞅几乎必然等于$0$。
:::
