---
title: 高效对手
---

香农定理攻破了所有短密钥的密码，但这种攻击要尝试所有密钥。对于128位的密钥，一台每秒测试$10^{18}$个密钥的机器需要大约$1.08 \cdot 10^{13}$年。能做到这一点的敌手并不存在。因此，我们限制敌手的时间，并询问时间如何随密钥长度增长。

从现在起，方案的每个算法都获得一个安全参数$\lambda$。它是像128这样的正整数。它以由$1^\lambda$个1组成的字$\lambda$的形式获得该参数，因此其输入长度至少为$\lambda$。于是，对于每个$\lambda$，密码都有一对：密钥律$\mathrm{Gen}(1^\lambda)$和消息集$\{0, 1\}^{\ell(\lambda)}$。长度$\ell(\lambda)$至多是$\lambda$的多项式。它可以在多项式时间内计算，三个算法都在多项式时间内运行。

::: definition def:secd-efficient (高效对手)
**高效对手**是一个概率算法$\mathcal{A}$，配有某个多项式$p$，使得在输入$1^\lambda$时，它至多在$p(\lambda)$步后停止。这对所有$\lambda$、它的所有随机选择以及它收到的所有消息都成立。它对所有$\lambda$是同一个算法，并且一个随机比特花一步。
:::

我们在同样的意义上对其他算法使用“高效”一词。有些书为每个$\lambda$给敌手提供一张建议表，并称其为非一致敌手[@goldreich2001，第1章]。本章的证明对此类敌手也成立。

这个定义衡量增长速度。取一个密钥数为$10 \log_2 \lambda$位（向上取整）的密码。它至多有$2\lambda^{10}$个密钥，高效对手能把它们全部试一遍。对于$\lambda$位的密钥，同样的攻击需要$2^\lambda$步，没有任何多项式能给出上界。

高效对手仍可能猜中密钥，此时它猜对的概率为$2^{-\lambda}$。因此，我们不能要求优势为0。我们要求的优势是：无论尝试多少次，只要次数是多项式的，这个优势都不会显现出来。

::: definition def:secd-negligible (可忽略函数)
从正整数到$[0, \infty)$的一个函数$\nu$称为**可忽略函数**，如果对每个正整数$c$，存在一个$\lambda_0$，使得
$$ \nu(\lambda) \le \lambda^{-c} \quad \text{for all } \lambda \ge \lambda_0 . $$ {#eq:secd-negligible}
:::

函数$2^{-\lambda}$是可忽略的，$2^{-\sqrt\lambda}$也是。函数$\lambda^{-10}$不是：对$c = 11$条件不成立。在@fig:secd-negligible中，$2^{-n}$从$n = 59$起永远低于$n^{-10}$，而$2^{-\sqrt n}$要到$n = 20520$才如此。“可忽略”是关于大的$\lambda$的陈述，它对$\lambda = 128$没有说明。

::: figure fig:secd-negligible {fig=c9-secd-negligible width=0.86}
函数$2^{-n}$、$2^{-\sqrt n}$和$n^{-10}$，两轴均采用对数刻度。前两个是可忽略的，并在标记处降到$n^{-10}$以下。第三个不是可忽略的。
:::

::: proposition prop:secd-negligible-rules (可忽略函数的规则)
设$\nu$和$\nu'$是可忽略的，并设$p$是一个多项式，对所有$\lambda \ge 1$都有$p(\lambda) \ge 0$。

1. $\nu + \nu'$是可忽略的，每个满足$0 \le \mu \le \nu$的函数$\mu$也是。
2. $p\,\nu$是可忽略的。
3. 设$\mu_1, \mu_2, \ldots$是一族函数，对所有$i$和所有$\lambda$都有$0 \le \mu_i(\lambda) \le \nu(\lambda)$，且对所有$i$有同一个$\nu$。则$\sum_{i \le p(\lambda)} \mu_i(\lambda)$关于$\lambda$是可忽略的。
:::

证明是@exr:secd-negligible-rules。这些规则适用于高效对手。根据并集界，多项式多次尝试中每次都以可忽略的概率成功，总的成功概率仍是可忽略的。

::: pitfall pit:secd-common-bound (所有项共用一个界)
规则3需要共同的界$\nu$。令$\mu_i(\lambda) = 1$（若$\lambda = i$），否则令$0$。每个$\mu_i$都是可忽略的，因为从$i + 1$起它为0。但对每个$\lambda$有$\sum_{i \le \lambda} \mu_i(\lambda) = 1$。因此，含$p(\lambda)$步的混合论证需要对所有步使用同一个敌手。@cor:secd-many-samples中的随机下标提供了这样的敌手。
:::

::: definition def:secd-one-secure (单消息安全性)
如果对每个高效对手$\mathcal{A}$，@def:secd-one-message中单消息游戏里的优势$\mathrm{Adv}(\mathcal{A})$作为$\lambda$的函数是可忽略的，那么密码对单消息是安全的。在游戏中，所有算法都获得$1^\lambda$，而$\mathcal{A}$选择$m_0, m_1 \in \{0, 1\}^{\ell(\lambda)}$。
:::

完美保密的密码对单消息是安全的，这一点由@prop:secd-perfect-game保证。第2章和第3章基于某个假设构造了密码，它们对单消息安全，且$\ell(\lambda)$远高于$\lambda$。同样的弱化也适用于两个律。

::: definition def:secd-indistinguishable (计算不可区分性)
设$X = (X_\lambda)$和$Y = (Y_\lambda)$是两族随机变量，其中$X_\lambda$和$Y_\lambda$都是字符串，长度不超过$\lambda$的某个多项式。如果对每个高效区分器$\mathcal{D}$，下面的函数
$$ \lvert \Pr[\mathcal{D}(1^\lambda, X_\lambda) = 1] - \Pr[\mathcal{D}(1^\lambda, Y_\lambda) = 1] \rvert $$ {#eq:secd-indistinguishable}
都可忽略，就称这两族随机变量**在计算上不可区分**。区分器每次只看到一个字符串，它来自两族中的一族。
:::

::: proposition prop:secd-indist-equivalence (不可区分族的规则)
1. 计算不可区分性是至多多项式长度的随机字族上的等价关系。
2. 如果$X$和$Y$是计算不可区分的，且$f$是高效算法，则$f(1^\lambda, X_\lambda)$和$f(1^\lambda, Y_\lambda)$也是计算不可区分的。
3. 如果$\Delta(X_\lambda, Y_\lambda)$是可忽略的，则$X$和$Y$是计算不可区分的。
:::

该证明是@exr:secd-indist-equivalence，并给出了每个界。规则1允许固定长度的链。对于随$\lambda$增长的链，使用@cor:secd-many-samples：如果$X$和$Y$可以由高效算法采样，那么$X$和$Y$的$p(\lambda)$份独立副本仍然不可区分。正如第2章所示，如果伪随机生成器存在，规则3的逆命题不成立。

实际方案有固定的密钥长度，所以在那里，关于大$\lambda$的陈述没有帮助。具体的陈述会给出具体的数。一个方案具有 128 位安全性，是指成本为$t$的每次攻击，其优势至多约为$t/2^{128}$；这里$t$计算的是步骤数，例如测试一个密钥算一步。这样，用$2^{40}$步的攻击，其优势至多约为$2^{-88}$。我们陈述每个证明时，都让它能读出两种形式：先给出精确的时间和优势，再用“高效”和“可忽略”这两个词。

::: check chk:secd-efficient
1. 一个算法在时间$\lambda^{\log_2 \lambda}$内运行。它是高效的吗？$1/\lambda^{\log_2 \lambda}$是可忽略的吗？
2. 当$\lambda$是 2 的幂时，敌手的优势为$\lambda^{-5}$；否则为$0$。这个优势是可忽略的吗？
3. 解释为什么消息集$\{0, 1\}^{\ell(\lambda)}$的大小$\ell$至多是一个多项式。
:::
