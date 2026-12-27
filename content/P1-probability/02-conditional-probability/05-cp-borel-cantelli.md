---
title: 博雷尔和坎托里引理
---

这里有两场涉及无限次抛掷的游戏。在第一场游戏中，抛掷$n$使用一枚正面向上的概率为$1/n^2$的硬币。在第二场游戏中，抛掷$n$使用一枚正面向上的概率为$1/n$的硬币。所有抛掷相互独立。在两场游戏中，出现正面的概率都趋近于$0$。正面会在某时刻停止，还是永远持续出现？

@fig:cp-borel-cantelli展示了每场游戏各20组，每组到第200次投掷为止。在第一场游戏中，正面出现得较早，然后就停止了。在第二场游戏中，正面越来越稀疏，但不会停止。本节的两个引理证明，这种情况以概率1发生。差异在于级数$\sum 1/n^2$收敛，而$\sum 1/n$发散（N1，第4章）。

::: figure fig:cp-borel-cantelli {fig=p1-borel-cantelli width=1}
每场游戏各20组，一行一组，前200次投掷中每出现一次正面就标一个点。（a）$\mathbb{P}(\text{head at toss } n) = 1/n^2$：概率之和有限，每组中正面出现几次后就停止了。（b）$\mathbb{P}(\text{head at toss } n) = 1/n$：概率之和为无穷大，正面会不断出现。
:::

## 无穷多次 {#sec:cp-infinitely-often}

设$A_1, A_2, \dots$为事件。我们想考虑“无穷多个$A_n$发生”这一事件。一个结果$\omega$属于无穷多个$A_n$，当且仅当对每个$m$，都存在某个$A_n$满足$n \ge m$：也就是说，不存在最后一个满足$\omega \in A_n$的$n$。这就把文字描述转化成了并集和交集。

::: definition def:limsup-events (事件的上极限)
设$A_1, A_2, \dots$为事件。事件$A_n$的**上极限**是
$$\limsup_{n \to \infty} A_n = \bigcap_{m=1}^{\infty} \bigcup_{n=m}^{\infty} A_n.$$
:::

::: lean def:limsup-events
:::

::: proposition prop:cp-limsup-infinitely-often (上极限是“无限次发生”。)
一个结果$\omega$属于$\limsup_n A_n$，当且仅当$\omega \in A_n$对无穷多个$n$成立。因此我们把$\limsup_n A_n$读作“$A_n$无穷多次”。
:::

::: proof
如果$\omega$在$A_n$中对无穷多个$n$成立，那么对每个$m$，这些$n$中的至少一个不少于$m$，因此$\omega \in \bigcup_{n \ge m} A_n$对每个$m$成立，且$\omega$在交集中。如果$\omega$仅在$A_n$中对有限多个$n$成立，令$N$大于所有这些值。则$\omega \notin \bigcup_{n \ge N} A_n$，所以$\omega$不在交集中。
:::

::: lean prop:cp-limsup-infinitely-often
:::

集合$\limsup A_n$是一个事件，因为$\sigma$-代数对可数并和可数交封闭。并集$U_m = \bigcup_{n \ge m} A_n$随$m$增大而变小，它们的交集是$\limsup A_n$。因此，由概率的上连续性（第1章），
$$\mathbb{P}\big(\limsup_{n \to \infty} A_n\big) = \lim_{m \to \infty} \mathbb{P}(U_m).$$
$\limsup A_n$的补事件是仅有限个$A_n$发生的事件：$\bigcup_{m} \bigcap_{n \ge m} A_n^c$，“从某个$m$开始，不再发生$A_n$”。

## 第一个引理 {#sec:cp-first-lemma}

::: theorem thm:borel-cantelli-first (博雷尔-坎托利引理一)
设$A_1, A_2, \dots$为事件，且$\sum_{n=1}^{\infty} \mathbb{P}(A_n) < \infty$。则$\mathbb{P}(\limsup_n A_n) = 0$：以概率1，事件$A_n$只有有限多个发生。
:::

::: proof
对每个$m$，事件$\limsup_n A_n$都包含于$U_m = \bigcup_{n \ge m} A_n$。由单调性和可数多个事件的并概率不等式（第1章），
$$\mathbb{P}\big(\limsup_n A_n\big) \le \mathbb{P}(U_m) \le \sum_{n=m}^{\infty} \mathbb{P}(A_n).$$
右边是收敛级数的余项，因此当$m \to \infty$时它趋于$0$（N1，第4章）。左边与$m$无关，所以它是$0$。
:::

::: lean thm:borel-cantelli-first
:::

第一个引理不需要独立性。在第一场游戏中，$\sum 1/n^2 = \pi^2/6$是有限的，因此以概率1只会出现有限次正面。

::: example ex:cp-long-runs (长串的正面结果)
无限次抛掷一枚公平硬币。设$A_n$为“第$n$次到第$n, n+1, \dots, 2n-1$次投掷全是正面”。则$\mathbb{P}(A_n) = 2^{-n}$，且$\sum 2^{-n} = 1$。由第一个引理，以概率1只有有限多个$A_n$发生。这些投掷段相互重叠，所以这些事件不独立，而引理并不需要它们独立。
:::

## 第二个引理 {#sec:cp-second-lemma}

没有独立性时，第一个引理的逆命题不成立。取一个事件$A$满足$\mathbb{P}(A) = 1/2$，并对所有$n$令$A_n = A$。则$\sum \mathbb{P}(A_n) = \infty$，但$\limsup A_n = A$的概率为$1/2$，而不是$1$。在独立性的条件下，逆命题成立。证明中我们使用不等式
$$1 - x \le e^{-x} \quad \text{for all real } x.$$
为了证明，设$g(x) = e^{-x} - 1 + x$。则$g(0) = 0$，且$g'(x) = 1 - e^{-x}$，当$x < 0$时为负，当$x > 0$时为正。所以$g$在$x = 0$处降到它的值$0$，之后又上升，从而$g(x) \ge 0$对所有$x$成立。

::: theorem thm:borel-cantelli-second (博雷尔-坎托里利第二引理)
设$A_1, A_2, \dots$为相互独立的事件，且$\sum_{n=1}^{\infty} \mathbb{P}(A_n) = \infty$。则$\mathbb{P}(\limsup_n A_n) = 1$：以概率1，事件$A_n$有无穷多个发生。
:::

::: proof
我们证明补集$\bigcup_{m} \bigcap_{n \ge m} A_n^c$的概率为$0$。由并概率不等式，只需对每个$m$证明$\mathbb{P}\big(\bigcap_{n \ge m} A_n^c\big) = 0$。

固定 $m$，并设 $N \ge m$。由 @prop:cp-independent-complements可知事件 $A_n^c$相互独立，所以
$$\mathbb{P}\Big(\bigcap_{n=m}^{N} A_n^c\Big) = \prod_{n=m}^{N} \big(1 - \mathbb{P}(A_n)\big) \le \prod_{n=m}^{N} e^{-\mathbb{P}(A_n)} = \exp\Big(-\sum_{n=m}^{N} \mathbb{P}(A_n)\Big).$$
级数发散，所以它从$m$到$N$的部分和当$N \to \infty$时趋于$\infty$，右边趋于$0$。事件$\bigcap_{n=m}^{N} A_n^c$随$N$增大而变小，它们的交集是$\bigcap_{n \ge m} A_n^c$。由概率的上连续性，$\mathbb{P}\big(\bigcap_{n \ge m} A_n^c\big) = \lim_{N} \mathbb{P}\big(\bigcap_{n=m}^{N} A_n^c\big) = 0$。
:::

::: lean thm:borel-cantelli-second
:::

在第二场游戏中，各次投掷相互独立，且$\sum 1/n = \infty$，因此以概率1会有无穷多个正面。两个引理合起来，对独立事件给出一个明确的规则：当$\sum \mathbb{P}(A_n)$为有限或无穷时，无穷多个事件发生的概率分别为$0$或$1$。

::: example ex:cp-monkey (一只猴子在键盘上)
一只猴子永远在一台有26个键的键盘上打字。每次按键击中每个键的概率是$1/26$，且每次按键相互独立。文字“MATH”是否会出现？会出现多少次？

把文本切成每4个字母一块：第1到第4个字母，第5到第8个字母，依此类推。设$A_k$为“第$k$块拼出 MATH”。各块使用互不重叠的按键，因此事件$A_k$相互独立（我们在@exr:cp-blocks中证明），且对每个$k$有$\mathbb{P}(A_k) = 26^{-4} = 1/456976$。这些相等的正数之和为无穷大。由第二个引理，以概率1，单词 MATH 会填满无穷多个块。@fig:cp-infinite-monkey展示了这种分块方式。单词也可能跨越两个块出现；这些额外的位置只会使计数增加。
:::

::: figure fig:cp-infinite-monkey {fig=p1-infinite-monkey width=1}
一段随机文本被切成四字母一组的块。事件“块$k$拼出MATH”使用不相交的字母，因此彼此独立，每个事件的概率为$26^{-4}$。这些概率之和为无穷大，而第二个引理说明MATH会填满无限多个块。
:::

同样的论证适用于任何有限的词，例如一本书的文本，只要各次按键相互独立，并且每个键都有正的概率被按到。等待时间很长。对 MATH 来说大约是$26^4$，将近五十万个字母；对一本书来说则远远超过宇宙的年龄。但以概率1，这个词会出现，而且会一再出现。

::: pitfall
第二个引理需要独立性。一个常见的错误是把它用于不独立的事件，例如$A_n = \{U < 1/n\}$，其中$U$是$[0, 1]$中的一个均匀点。这里$\sum \mathbb{P}(A_n) = \sum 1/n = \infty$，但满足$U > 0$的结果只属于有限多个$A_n$，且$\mathbb{P}(U = 0) = 0$。所以$\mathbb{P}(\limsup A_n) = 0$。
:::

::: check chk:cp-borel-cantelli
1. 独立事件满足$\mathbb{P}(A_n) = 1/n^{3/2}$。其中会有无穷多个发生吗？
2. 独立事件满足$\mathbb{P}(A_n) = 1/\sqrt{n}$。其中会有无穷多个发生吗？如果这些事件不独立，又会怎样？
3. 用并集和交集写出事件“$A_n$中除有限多个以外都发生”。
:::
