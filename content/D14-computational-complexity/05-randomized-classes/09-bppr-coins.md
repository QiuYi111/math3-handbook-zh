---
title: 硬币有帮助吗？
---

弗雷伊瓦尔茨测试抛掷$n$枚硬币，@thm:bppr-walk的行走抛掷超过$n^4$枚。需要多少枚？**去随机化**是尝试用确定性计算替代机器中的硬币，而不大幅增加时间。当硬币较少时，这很容易。

::: proposition prop:bppr-log-coins (一枚硬币较少的机器) {lean="none: Mathlib has no machines that toss coins"}
设$c \geq 1$为整数。设$A$为$\mathrm{BPP}$或$\mathrm{PP}$中的一个集合，且存在如@def:bppr-classes所述的机器，该机器在长度为$n \geq 1$的输入上每条路径最多抛$c \log n + c$枚硬币。则$A \in \mathrm{P}$。
:::

::: proof
机器$M$的某一步在$\delta_0 \neq \delta_1$时抛硬币。设$L$为不超过$c \log n + c$的最大整数。一台确定性机器遍历所有词$w \in \{0, 1\}^L$。对于每个$w$，它在$x$上运行$M$，并在每次抛硬币的步骤使用$w$的下一个字母。它统计被$M$接受的词$w$的个数。

一条有$j$枚硬币的路径的概率为$2^{-j}$，且它恰好是$2^{L - j}$个词$w$的路径。因此，计数除以$2^L$就是$M$接受$x$的概率。若该概率大于$\frac12$，机器就接受。词至多有$2^c n^c$个，每次运行需要多项式时间。
:::

因此，只需使用少量硬币。需要长词$r$的机器可以从一个短的随机词——*种子*——生成它，只要生成的长词对机器来说仍然足够好。

::: example ex:bppr-few-coins (少硬币的弗雷伊瓦尔茨测试)
设$2^\tau$为二的幂，且$2n \leq 2^\tau < 4n$。用$\tau$枚硬币从$\{0, \dots, 2^\tau - 1\}$中选取一个数$a$，并与$r = (1, a, a^2, \dots, a^{n - 1})$一起测试。若$D = AB - C$有一行不是$0$，则该行在$Dr$中的项是关于$a$的次数不超过$n - 1$的非零多项式。它至多有$n - 1$个零点。因此，测试漏检错误的概率小于$\frac12$。

对于$n = 1000$，这些是$11$枚硬币，代替了$1000$。代价是$a$的幂有很多位数。
:::

这里种子能起作用，是因为我们知道测试对$r$做了什么。对于所有$\mathrm{BPP}$，我们先固定一个多项式$q$，用它限制机器的时钟。我们想要一个函数，能在多项式时间内把长度为$O(\log n)$的种子扩展成长度为$q(n)$的词。任何时钟为$q$的机器都*不应*察觉与随机词的区别。这个函数可能需要超过$q$的时间：时间足够的机器可以遍历所有种子，从而察觉区别。假设对每个输入，接受概率的变化至多为$\frac{1}{10}$。那么误差$\frac13$至多变为$\frac13 + \frac1{10} < \frac12$。因此，使用短种子的机器仍以超过$\frac12$的概率恰好接受集合中的词，且@prop:bppr-log-coins以适用于$\mathrm{PP}$的形式成立。这样的函数称为*伪随机生成器*。第6章定义了不应察觉区别的电路，并说明哪些困难函数能给出生成器。这一结果暗示$\mathrm{BPP} = \mathrm{P}$。

## 为什么证明很难

人们或许希望有一个不需要困难函数的证明来证明$\mathrm{BPP} = \mathrm{P}$。V. Kabanets 和 R. Impagliazzo 表明这是不可能的 [@kabanetsimpagliazzo2004，定理4.1]。即使对于单个问题$\mathrm{PIT}$，快速算法也能给出电路的下界。

我们用文字表述他们的定理。一个集合*具有多项式大小的电路*，是指对每个$n$，存在一个由“与”“或”“非”门构成的电路，对长度为$n$的输入判定该集合。电路的规模必须是$n$的多项式。第6章把这类集合的类称为$\mathrm{P/poly}$。一个$n \times n$矩阵的*永久式*是所有排列$\pi$上的和$\sum_\pi x_{1 \pi(1)} \cdots x_{n \pi(n)}$。它就是去掉符号的行列式。第三个条件涉及$\mathrm{PIT}$，如@def:bppr-pit所述，这里的电路是允许整数的电路，没有除法。

::: theorem thm:bppr-kabanets-impagliazzo (卡巴内茨与伊姆帕利亚佐) {lean="none: stated only; Mathlib has neither the classes nor the circuits"}
下列三个陈述中至少有一个是假的。

1. $\mathrm{NEXP}$中的每个集合都有多项式大小的电路。
2. 对于每个$n$，$n \times n$矩阵的永久式都有一个在$\mathbb{Q}$上的算术电路，其规模是$n$的多项式，其中允许除法。
3. 对每个$\varepsilon > 0$，$\mathrm{PIT} \in \mathrm{NTIME}(2^{n^\varepsilon})$。
:::

我们不证明这一点。若$\mathrm{BPP} = \mathrm{P}$，则由@thm:bppr-pit得$\mathrm{PIT} \in \mathrm{P}$，所以命题3成立。那么命题1或命题2为假。因此，证明$\mathrm{BPP} = \mathrm{P}$也就是证明$\mathrm{NEXP}$中某个集合没有小电路，或证明永久式没有小电路。这类下界几十年来一直很难找到。

在2026年11月24日的一篇手稿中，OpenAI声称，在每个特征不是$2$的域上，永久式的算术电路都有一个大于每个多项式的下界 [@openai2026ap]。截至2026年12月25日，这一主张尚未经过同行评审。如果它是对的，那么命题2为假，该定理也就不再是证明的障碍。

## 什么是尚未解决的问题

2026年12月25日，这些问题尚未解决。

- 是否有$\mathrm{BPP} = \mathrm{P}$？甚至不知道是否有$\mathrm{BPP} \neq \mathrm{NEXP}$。
- $\mathrm{BPP} \subseteq \mathrm{NP}$？由@thm:bppr-sigma-two可知，若$\mathrm{P} = \mathrm{NP}$成立，则答案为是。
- 是否有$\mathrm{NP} \subseteq \mathrm{BPP}$？那么有$\mathrm{NP} = \mathrm{RP}$（@exr:bppr-np-in-bpp）。
- $\mathrm{BPP}$在$\leq_p$下是否有完备集？

大多数专家认为，硬币仅能节省时间的多项式因子：对前两个问题的回答是肯定的，对第三个问题的回答是否定的。

::: check chk:bppr-coins
1. 用于$A \in \mathrm{RP}$的机器最多抛$3 \log n$枚硬币。@prop:bppr-log-coins中的确定性机器需要运行多少次？
2. 一台机器投掷$(\log n)^2$枚硬币，需要时间$n^2$。你能得到确定性机器时间的什么界限？
3. 假设$\mathrm{PIT} \in \mathrm{P}$已得证。$\mathrm{BPP} = \mathrm{P}$是否成立？
:::
