---
title: 随机变量
---

掷一个红骰子和一个蓝骰子，如同第一章所述，设$S$为两个数的和。对于结果$\omega = (2, 5)$，我们得到$S(\omega) = 7$。事件“和不超过4”是所有满足$S(\omega) \le 4$的$\omega$组成的集合。该集合有六个元素，从$(1, 1)$到$(3, 1)$，所以$\mathbb{P}(S \le 4) = \frac16$。

模式在每一个例子中都是一样的。一个数$X(\omega)$取决于结果，而关于这个数的陈述，例如“$X \le 4$”，会选出一组结果。在F1的语言中，这组结果就是函数$X$下集合$(-\infty, 4]$的原像。我们需要它的概率，因此它必须是一个事件。

## 可测函数与随机变量

我们用 $\{X \in B\}$ 表示集合 $X^{-1}(B) = \{\omega \in \Omega : X(\omega) \in B\}$，同样地，用 $\{X \le x\}$、$\{X = x\}$ 和 $\{a < X \le b\}$。当集合是一个事件时，我们用 $\mathbb{P}(X \in B)$ 表示它的概率，省略花括号。

::: definition def:rv-measurable-function (可测函数)
设$(\Omega, \mathcal{F})$为一个可测空间。当$X^{-1}(B) \in \mathcal{F}$对每个博雷尔集$B \in \mathcal{B}(\mathbb{R})$成立时，函数$X : \Omega \to \mathbb{R}$称为一个**可测函数**。
:::

::: lean def:rv-measurable-function
:::

::: definition def:random-variable (随机变量)
设$(\Omega, \mathcal{F}, \mathbb{P})$是概率空间。**随机变量**是可测函数$X : \Omega \to \mathbb{R}$。因此$\{X \in B\}$是事件；对每个博雷尔集$B$，$\mathbb{P}(X \in B)$都有意义。
:::

::: lean def:random-variable
:::

定义要求对所有的博雷尔集，而这样的集合有很多。下一个结果说明，半直线$(-\infty, x]$就够了。所以“对每个$x$，$\{X \le x\}$都是事件”这一条件是正确的。正是这个条件使数$\mathbb{P}(X \le x)$存在，所有其他事件$\{X \in B\}$也都由此推出。

::: proposition prop:rv-halflines (半直线就足够了)
设$(\Omega, \mathcal{F})$为可测空间，$X : \Omega \to \mathbb{R}$为函数。则$X$可测，当且仅当对每个$x \in \mathbb{R}$，$\{X \le x\} \in \mathcal{F}$成立。
:::

::: proof
如果$X$可测，那么$\{X \le x\} = X^{-1}((-\infty, x])$属于$\mathcal{F}$，因为半直线是博雷尔集。

反过来，假设对每个$x$，$\{X \le x\} \in \mathcal{F}$成立。令$\mathcal{G}$为满足$X^{-1}(B) \in \mathcal{F}$的集合$B \subseteq \mathbb{R}$组成的族。我们证明$\mathcal{G}$是$\mathbb{R}$上的σ-代数。首先，$X^{-1}(\mathbb{R}) = \Omega \in \mathcal{F}$。其次，原像保持补集和并集：
$$ X^{-1}(\mathbb{R} \setminus B) = \Omega \setminus X^{-1}(B), \qquad X^{-1}\Big(\bigcup_n B_n\Big) = \bigcup_n X^{-1}(B_n) . $$
因此，若$B$与$B_1, B_2, \ldots$都在$\mathcal{G}$中，则$\mathbb{R} \setminus B$与$\bigcup_n B_n$也在其中，因为$\mathcal{F}$是σ-代数。

由假设，$\mathcal{G}$包含每条半直线$(-\infty, x]$。我们证明它也包含每个区间。设$a < b$，
$$ (a, b] = (-\infty, b] \setminus (-\infty, a], \qquad (a, b) = \bigcup_{n} \big(a, b - \tfrac1n\big], \qquad [a, b] = \bigcap_{n} \big(a - \tfrac1n, b\big] , $$
其中并集和交集取遍所有满足$\frac1n < b - a$的$n$。σ-代数对差集、可数并和可数交封闭，所以这些区间属于$\mathcal{G}$。同理，$[a, b) = \bigcap_n (a - \frac1n, b)$。无界区间是有界区间的可数并。所以$\mathcal{G}$是包含所有区间的σ-代数。由@prop:ps-generated，博雷尔σ-代数是最小的这样的σ-代数，所以$\mathcal{B}(\mathbb{R}) \subseteq \mathcal{G}$。这说明，对每个博雷尔集$B$，$X^{-1}(B) \in \mathcal{F}$。
:::

::: lean prop:rv-halflines
:::

用$\{X < x\}$或$\{X > x\}$代替$\{X \le x\}$，相同的证明也成立（@exr:rv-halflines-other）。

::: example ex:rv-examples (随机变量)
1. 在有限或可数的样本空间上，若$\mathcal{F} = \mathcal{P}(\Omega)$，则每个函数$X : \Omega \to \mathbb{R}$都是随机变量，因为每个结果集合都是事件。两个骰子的点数和、三次抛硬币中正面的次数都是例子。
2. 设$A$为事件。指示变量$1_A$在$A$上取值为1，在$A$上取值为0。集合$\{1_A \le x\}$在$x < 0$时为$\varnothing$，在$0 \le x < 1$时为$A^c$，在$x \ge 1$时为$\Omega$。这三个都是事件，所以$1_A$是随机变量。
3. 设$\omega$在$[0, 1]$上均匀分布，如同第一章及$X(\omega) = \omega^2$所述。对于$0 \le x \le 1$，得到$\{X \le x\} = [0, \sqrt{x}]$，是一个区间，因此是一个事件。对于$x < 0$，它是$\varnothing$，而对于$x > 1$，它是$[0, 1]$。所以$X$是随机变量，且$\mathbb{P}(X \le x) = \sqrt{x}$适用于$0 \le x \le 1$。
:::

一个反例说明可能会发生什么错误。掷一枚骰子，所以 $\Omega = \{1, \ldots, 6\}$，但取一个小的σ-代数 $\mathcal{F} = \{\varnothing, \{1, 3, 5\}, \{2, 4, 6\}, \Omega\}$。设想一位朋友只告诉你这个数字是奇数还是偶数。函数 $X(\omega) = \omega$不是在 $(\Omega, \mathcal{F})$上的随机变量，因为 $\{X \le 1\} = \{1\}$不在 $\mathcal{F}$中。函数 $Y$在奇数上取值 $Y = 1$，在偶数上取值 $Y = 0$，是一个随机变量。因此，可测性意味着 $X$的值可以从 $\mathcal{F}$中的信息得知。在第一章涉及无穷多个结果的模型中，构造一个不可测的函数很困难：它需要像 @sec:ps-vitali中的维塔利集这样的集合。

## 由旧随机变量构造新随机变量

我们经常对随机变量进行加法、乘法和比较运算。下一项结果表明，这些运算都是安全的。

::: proposition prop:rv-sums (和、倍数与最大值)
设$X$和$Y$是定义在$(\Omega, \mathcal{F}, \mathbb{P})$和$c \in \mathbb{R}$上的随机变量。则$cX$、$X + Y$、$\max(X, Y)$和$\min(X, Y)$也是随机变量。
:::

::: proof
对于$cX$：若$c > 0$，则$\{cX \le x\} = \{X \le x / c\}$，为一事件。若$c = 0$，该集合是$\varnothing$或$\Omega$。若$c < 0$，则$\{cX \le x\} = \{X \ge x / c\}$，是$\{X < x / c\}$的补集。这是一个事件，因为$\{X < y\} = \bigcup_n \{X \le y - \frac1n\}$。

对于最大值，$\max(X, Y) \le x$当且仅当$X \le x$和$Y \le x$，因此$\{\max(X, Y) \le x\} = \{X \le x\} \cap \{Y \le x\}$。对于最小值，$\{\min(X, Y) \le x\} = \{X \le x\} \cup \{Y \le x\}$。

对于这个和，我们使用$<$中的@exr:rv-halflines-other的条件。我们断言
$$ \{X + Y < x\} = \bigcup_{q \in \mathbb{Q}} \big(\{X < q\} \cap \{Y < x - q\}\big) . $$
如果 $X(\omega) < q$ 且 $Y(\omega) < x - q$，则 $X(\omega) + Y(\omega) < x$。反之，如果 $X(\omega) + Y(\omega) < x$，则 $X(\omega) < x - Y(\omega)$，且在这两个数之间存在一个有理数 $q$。然后是 $X(\omega) < q$ 和 $Y(\omega) < x - q$。并集是关于可数集合 $\mathbb{Q}$ 的，因此是一个事件。
:::

::: lean prop:rv-sums
:::

像$XY$和$X^2$这样的乘积也是随机变量（@exr:rv-products），对于每一个连续或单调函数$g$，$g(X)$也是随机变量（@sec:rv-transformations）。在实际应用中，你所能用常规运算写出的任意随机变量的函数，都是随机变量。

::: example ex:rv-dice-max (例题：两个骰子中的较大值)
掷两个骰子，设$M$为较大的数，即$M = \max(X_1, X_2)$，其中$X_1$和$X_2$是两个数。事件$\{M \le k\}$是$\{X_1 \le k\} \cap \{X_2 \le k\}$，即两个数都不超过$k$的$k^2$个结果所组成的集合。所以对$k = 1, \ldots, 6$，$\mathbb{P}(M \le k) = \frac{k^2}{36}$。然后
$$ \mathbb{P}(M = k) = \mathbb{P}(M \le k) - \mathbb{P}(M \le k - 1) = \frac{k^2 - (k - 1)^2}{36} = \frac{2k - 1}{36} . $$
这六个数$\frac{1}{36}, \frac{3}{36}, \ldots, \frac{11}{36}$相加等于1，这是必然的。方法“先$\{M \le k\}$，再求差”有效，因为最大值事件是一个交集。我们将在@exr:rv-max-uniforms中再次使用该方法处理连续变量。
:::

::: pitfall pit:rv-not-random (随机变量本身并不随机)
随机变量是一个固定的函数。规则$\omega \mapsto X(\omega)$中没有随机性：随机性来自$\omega$的选择。所以“$X = 3$”不是有真有假的陈述。它是一个事件，一组结果，并且有概率。也不要混淆函数$X$和数$x$：在$\mathbb{P}(X \le x)$中，字母$x$是固定的数，$X$才是随机变量。
:::

::: check chk:rv-random-variables
1. 抛一枚硬币三次，设$X$为出现的正面次数，$Y$为首次出现正面的投掷次数，若没有正面则设$Y = 0$为3。列出$\{X = 1\}$和$\{Y = 2\}$的所有可能结果，并求$\mathbb{P}(X = Y)$。
2. 在$\Omega = \{1, 2, 3, 4\}$上，取$\mathcal{F} = \{\varnothing, \{1, 2\}, \{3, 4\}, \Omega\}$，下列函数中哪些是随机变量：$X(\omega) = \omega$，$Y(\omega) = \lfloor (\omega + 1) / 2 \rfloor$，$Z(\omega) = 5$？
3. 证明对每个随机变量$X$和每个$x \in \mathbb{R}$，$\{X = x\}$都是一个事件。
:::
