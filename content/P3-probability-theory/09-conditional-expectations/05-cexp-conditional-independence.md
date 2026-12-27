---
title: 条件独立
---

一台机器制造硬币，每枚硬币都有自己的偏差 $U$，服从 $(0, 1)$ 上的均匀分布。取一枚硬币反复抛掷。Go 函数 `BiasRuns` 模拟 $10^6$ 枚硬币，种子为 $1$，每枚抛掷六次。每次抛掷出现正面的概率为 $\frac12$。在 $0.33278$ 的运行中，前两次抛掷均为正面，而非 $\frac14$。在前五次抛掷均为正面的运行中，第六次抛掷为正面的概率是 $0.85673$。因此，抛掷结果不独立：出现正面会使得下一次出现正面的可能性增加。在已知偏差的情况下，它们是独立的。本节将“在已知信息下独立”这一概念精确化。

::: definition def:cexp-conditional-independence (条件独立)
设 $\mathcal{A}$、$\mathcal{B}$ 和 $\mathcal{G}$ 是 $\mathcal{F}$ 上的 σ-代数。则 $\mathcal{A}$ 和 $\mathcal{B}$ 在给定 $\mathcal{G}$ 的条件下是 **条件独立** 的，如果
$$ \mathbb{P}(A \cap B \mid \mathcal{G}) = \mathbb{P}(A \mid \mathcal{G}) \, \mathbb{P}(B \mid \mathcal{G}) \qquad \text{for all } A \in \mathcal{A}, \ B \in \mathcal{B} . $$
随机元素在给定$\mathcal{G}$时条件独立，当且仅当它们的σ-代数也是。对于两个以上的σ-代数，需对每个有限子族要求乘积法则。
:::

对于$\mathcal{G} = \{\emptyset, \Omega\}$这是独立性。另一种形式表示，一旦知道$\mathcal{G}$，$\mathcal{B}$对$\mathcal{A}$便无额外信息。

::: proposition prop:cexp-ci-forms (条件独立的另一种形式)
$\mathcal{A}$ 和 $\mathcal{B}$ 在给定 $\mathcal{G}$ 的条件下相互独立，当且仅当
$$ \mathbb{P}\big(A \bigm| \sigma(\mathcal{G}, \mathcal{B})\big) = \mathbb{P}(A \mid \mathcal{G}) \qquad \text{for all } A \in \mathcal{A} . $$
:::

::: proof
假设该公式成立。对$A \in \mathcal{A}$和$B \in \mathcal{B}$，由塔式法则和“提取已知量”可得
$$ \mathbb{P}(A \cap B \mid \mathcal{G}) = \mathbb{E}\big[\mathbf{1}_B \, \mathbb{P}(A \mid \sigma(\mathcal{G}, \mathcal{B})) \bigm| \mathcal{G}\big] = \mathbb{E}\big[\mathbf{1}_B \, \mathbb{P}(A \mid \mathcal{G}) \bigm| \mathcal{G}\big] = \mathbb{P}(A \mid \mathcal{G}) \, \mathbb{P}(B \mid \mathcal{G}) . $$
反之，假设乘积法则成立，并固定 $A \in \mathcal{A}$。变量 $Y = \mathbb{P}(A \mid \mathcal{G})$是 $\sigma(\mathcal{G}, \mathcal{B})$-可测的。对于 $G \in \mathcal{G}$ 和 $B \in \mathcal{B}$，
$$ \mathbb{E}[Y \mathbf{1}_{G \cap B}] = \mathbb{E}\big[Y \mathbf{1}_G \, \mathbb{P}(B \mid \mathcal{G})\big] = \mathbb{E}\big[\mathbf{1}_G \, \mathbb{P}(A \cap B \mid \mathcal{G})\big] = \mathbb{P}(A \cap B \cap G) . $$
第一步是在期望内部对$\mathcal{G}$取条件期望，第二步是乘积法则。集合$G \cap B$构成一个π-系统，它包含$\Omega$且生成$\sigma(\mathcal{G}, \mathcal{B})$。与证明@prop:cexp-independent类似，在$\mathbb{P}(A) > 0$时，@thm:pspace-law-unique将等式$\mathbb{E}[Y \mathbf{1}_C] = \mathbb{P}(A \cap C)$推广到所有$C \in \sigma(\mathcal{G}, \mathcal{B})$。若$\mathbb{P}(A) = 0$，则公式两边都是$0$。
:::

## 带有随机偏差的硬币

设 $U$ 在 $(0, 1)$ 上服从均匀分布，且 $X_1, X_2, \ldots$ 取值 $0$ 和 $1$，其中
$$ \mathbb{P}(X_1 = x_1, \ldots, X_n = x_n \mid U) = U^{k} (1 - U)^{n - k} , \qquad k = x_1 + \cdots + x_n , $$ {#eq:cexp-bias-model}
对每一个$n$和每一个$x \in \{0, 1\}^n$。这样的序列存在。取相互独立的均匀分布$U, V_1, V_2, \ldots$，并令$X_i = \mathbf{1}\{V_i < U\}$。对于一个Borel集$B$，$(U, V_1, \ldots, V_n)$（@prop:indep-product-law）的乘积律与Tonelli定理（N6，@thm:fub-tonelli）给出$\mathbb{P}(X_1 = x_1, \ldots, X_n = x_n, U \in B) = \int_B u^k (1 - u)^{n - k} \, du$，其值为@eq:cexp-bias-model。由@eq:cexp-bias-model可知，$X_i$在给定$\sigma(U)$的条件下是条件独立的，每个事件的概率为$U$。

::: proposition prop:cexp-random-bias (带有随机偏差的硬币)
设 $S_n = X_1 + \cdots + X_n$。

1. $\mathbb{P}(X_1 = x_1, \ldots, X_n = x_n) = \dfrac{k! \, (n - k)!}{(n + 1)!}$，其中$k = x_1 + \cdots + x_n$。因此，$(X_1, \ldots, X_n)$的分布只取决于$k$，且对$k = 0, \ldots, n$有$\mathbb{P}(S_n = k) = \frac{1}{n + 1}$。
2. $\mathbb{P}(X_1 = X_2 = 1) = \frac13$，所以$X_1$和$X_2$不独立。
3. $\mathbb{P}(X_{n+1} = 1 \mid X_1, \ldots, X_n) = \dfrac{S_n + 1}{n + 2}$.
4. 给定$X_1, \ldots, X_n$，$U$的分布密度在$(0, 1)$上为$\dfrac{(n + 1)!}{S_n! \, (n - S_n)!} \, u^{S_n} (1 - u)^{n - S_n}$，即参数为$S_n + 1$和$n - S_n + 1$的贝塔分布。
:::

::: proof
1. 对@eq:cexp-bias-model取期望，并使用beta积分$\int_0^1 u^k (1 - u)^{n - k} \, du = \frac{k! \, (n - k)!}{(n + 1)!}$。有$\binom{n}{k}$个序列包含$k$个1，和$\binom{n}{k} \frac{k! (n - k)!}{(n + 1)!} = \frac{1}{n + 1}$。

2. 这就是$n = k = 2$时的第1部分。由于$\mathbb{P}(X_1 = 1) = \frac12$，乘积法则会给出$\frac14$。

3. 变量$(X_1, \ldots, X_n)$是离散的。由第1部分，在事件$\{X_1 = x_1, \ldots, X_n = x_n\}$且其中有$k$个1时，条件概率为
$$ \frac{(k + 1)! \, (n - k)!/(n + 2)!}{k! \, (n - k)!/(n + 1)!} = \frac{k + 1}{n + 2} . $$

4. 对$t \in (0, 1)$，由@eq:cexp-defining，取$G = \{U \le t\}$和@eq:cexp-bias-model，可得$\mathbb{P}(U \le t, X_1 = x_1, \ldots, X_n = x_n) = \int_0^t u^k (1 - u)^{n - k} \, du$。再除以第1部分的结果。
:::

模拟结果相符：$\frac13$与$0.33278$吻合，$\frac{6}{7} = 0.85714$与$0.85673$吻合。第3部分是拉普拉斯后继法则，他用它计算太阳明天升起的概率[@laplace1814]。由第1部分可知，调换抛掷顺序不改变$(X_1, \ldots, X_n)$的分布。@exr:cexp-exchangeable将进一步讨论这一点。

@fig:cexp-random-bias展示了事情的两个方面。在一段抛掷中，正面所占的比例会稳定在硬币的偏差附近，而偏差因运行而异。在已知抛掷结果时，偏差的分布会集中在正面比例附近。

::: figure fig:cexp-random-bias {fig=p3-cexp-random-bias width=1.0 panels=2}
具有均匀随机偏差的硬币。（a）五枚硬币出现正面的比例$S_n/n$相对于$n$的变化，每枚硬币的偏差用虚线表示。极限不同，因此各次抛掷不独立。（b）在$0$、$5$和$50$次抛掷后，给定这枚硬币的抛掷结果时$U$的条件分布密度（@prop:cexp-random-bias的第4部分）。虚线表示该硬币的偏差。
:::

## 马尔可夫性质

条件独立是马尔可夫性质的语言。设$(X_n)$是可数集$S$上的马尔可夫链，转移矩阵为$P$（P1，@def:markov-chain），并设$\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$。按$(X_0, \ldots, X_n)$的取值划分$\Omega$，得到$\mathcal{F}_n$。在每个概率为正的单元上，@eq:markov-property给出$\mathbb{P}(X_{n+1} = j \mid \mathcal{F}_n) = P(X_n, j)$。右边是$\sigma(X_n)$-可测的，因此由塔式法则，它也是$\mathbb{P}(X_{n+1} = j \mid X_n)$-可测的。现在，对于$n \ge 1$，@prop:cexp-ci-forms；结合$\mathcal{G} = \sigma(X_n)$和$\mathcal{B} = \mathcal{F}_{n-1}$可知，在给定现在时，下一状态与过去条件独立。第12章将这一性质推广到整个未来。

::: check chk:cexp-conditional-independence
1. 证明任意$\mathcal{A}$和$\mathcal{B}$在给定$\mathcal{G} = \mathcal{F}$的条件下相互条件独立。
2. 对于具有随机偏差的硬币，求$\mathbb{P}(S_3 = 3)$和$\mathbb{P}(X_4 = 1 \mid S_3 = 3)$。
3. 在@prop:cexp-random-bias的第3部分中，经过$n$次全为正面的抛掷后，正面出现的概率是多少，如$n \to \infty$？
:::
