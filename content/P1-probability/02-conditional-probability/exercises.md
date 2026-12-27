---
title: 练习
---

::: exercise exr:cp-urn-draws {level=1}
一个容器里有4个红球和6个蓝球。你依次抽取两个球，不放回。

1. 已知第一个球是红色，求第二个球是红色的概率。
2. 求两个球都是红色的概率。
3. 求第二个球是红色的概率。用全概率公式，按第一个球的颜色分情况。
4. 已知第二个球是红色，求第一个球是红色的概率。与第1问的答案比较。
:::

::: exercise exr:cp-cards-given {level=1}
你从一副洗好的52张牌中抽出两张牌，这副牌中有4张A。

1. 求在至少有一张是A的情况下，两张都是A的概率。
2. 求在已知第一张牌是黑桃A的条件下，两张牌都是A的概率。

用文字解释为什么两个答案不相等。与@ex:cp-two-children比较。
:::

::: exercise exr:cp-dice-sum {level=1}
你掷两个公平的骰子。求在点数和为8的条件下，至少一个骰子显示6的概率。然后求在至少一个骰子显示6的条件下，点数和为8的概率。
:::

::: exercise exr:cp-independent-check {level=1}
事件$A$和$B$有$\mathbb{P}(A) = 0.3$，$\mathbb{P}(B) = 0.5$和$\mathbb{P}(A \cup B) = 0.65$。$A$和$B$是否独立？求$\mathbb{P}(A \mid B^c)$。
:::

::: exercise exr:cp-disjoint-not-independent {level=1}
1. 设$A$和$B$为互斥事件，且满足$\mathbb{P}(A) > 0$和$\mathbb{P}(B) > 0$。证明$A$和$B$不独立。
2. 设事件$A$满足$\mathbb{P}(A) = 0$或$\mathbb{P}(A) = 1$。证明$A$与每个事件$B$相互独立。
:::

::: exercise exr:cp-test-bayes {level=2}
一种罕见疾病每1000人中有5人患病。一项检测在98%的患者身上能查出这种病，在3%没有患病的人身上会误报。

1. 求检测结果为阳性的人患病的概率。用这些数字画出@fig:cp-bayes-tree中的树状图。
2. 这个人再次进行同一类型的检测，结果也为阳性。假设在该人的健康状况下，两次检测结果相互独立。求此人目前患病的概率。
3. 解释为什么第二问的答案，就是第1问的答案在把第一问的答案当作新先验时的结果。
:::

::: exercise exr:cp-gambler {level=2}
一位赌徒观察一枚公平硬币。它连续出现了四个正面，他说道：“出现五个正面的概率是$1/32$，所以下一次抛掷出现反面的概率是$31/32$。”

1. 在@sec:cp-coin-model的模型中，已知前四次抛掷都是正面，求第五次掷出反面的概率。
2. 求前五次抛掷中至少有一次出现反面的概率。
3. 解释赌徒回答的是哪个问题，他误以为要回答的是哪个问题。
:::

::: exercise exr:cp-alternate {level=2}
兰兰和本轮流掷一个公平的骰子。兰兰若掷出6则获胜，本若掷出5或6则获胜。第一个获胜的人结束游戏。每次掷骰是独立的。

1. 兰兰先掷。求兰兰获胜的概率。用@ex:cp-taking-turns的方法。
2. 本先掷。求兰兰获胜的概率。
3. 证明游戏以概率1结束。
:::

::: exercise exr:cp-three-cards {level=2}
一顶帽子里有三张卡片。一张两面都是红色，一张两面都是白色，另一张一面红色、一面白色。你随机取出一张卡片，并随机查看其中一面，发现是红色的。求另一面也是红色的概率。许多人回答$1/2$。请说明错误所在。
:::

::: exercise exr:cp-birthdays {level=2}
房间里有$n$人。他们的生日相互独立，每个生日是365天中的某一天，概率都是$1/365$。

1. 用@prop:cp-multiplication-rule证明：所有$n$个生日各不相同的概率是
$$\prod_{k=1}^{n-1} \left(1 - \frac{k}{365}\right).$$
2. 求最小的$n$，使得两人同一天生日的概率超过$1/2$。
3. 用$1 - x \le e^{-x}$证明：第1部分中的乘积至多为$e^{-n(n-1)/730}$。
:::

::: exercise exr:cp-bayes-lean {level=2 lean=true}
在 Mathlib 中，`ProbabilityTheory.cond μ s`是集合$s$上的测度$\mu$，符号`μ[t | s]`表示在$s$条件下$t$的条件概率。证明下列形式的贝叶斯法则。定理`ProbabilityTheory.cond_eq_inv_mul_cond_mul`承担主要工作；先阅读它的陈述，再判断哪个集合对应什么。

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsFiniteMeasure μ]
    (A B : Set Ω) (hA : MeasurableSet A) (hB : MeasurableSet B) :
    μ[A | B] = (μ B)⁻¹ * μ[B | A] * μ A := by
  sorry
```

将陈述与@thm:bayes针对分区$A, A^c$进行比较。Lean陈述缺少@thm:bayes中的哪一部分？
:::

::: lean exr:cp-bayes-lean
:::

::: exercise exr:cp-secretary-sim {level=2 compute=true}
经理按随机顺序面试$n$名候选人，所有$n!$种顺序等可能。每次面试后，她必须立即决定接受或拒绝该候选人，而且只能看到此人在已面试者中的排名。她采用如下规则：拒绝前$r$名候选人，然后接受第一个比所有先前候选人都好的人。

1. 编写一个程序，对$n = 100$和给定的$r$模拟该规则，并估计她接受最优候选人的概率。至少使用$10^5$个随机顺序。
2. 对$r = 10, 20, \dots, 90$运行程序。哪一个$r$得到的估计值最高？
3. 将你的估算与公式@exr:cp-secretary的精确值进行比较。
:::

::: exercise exr:cp-blocks {level=3}
设$E_1, E_2, \dots$为相互独立的事件。设$I_1, I_2, \dots$为有限索引集，且两两不相交，并令$F_k = \bigcap_{i \in I_k} E_i$。

1. 证明事件$F_1, F_2, \dots$相互独立。
2. 用第1部分完成@ex:cp-monkey的论证。取$E_i$为事件“第$i$次按键是 MATH 在所属块中该位置上所需的字母”。第$i$次按键位于第$k$块的$i - 4(k - 1)$位置。
3. 证明当两个集合$I_k$相交时，第1部分可能不成立。
:::

::: exercise exr:cp-runs {level=3}
永远抛一枚均匀硬币，如同@sec:cp-coin-model中那样。

1. 证明：以概率1，连续出现10次正面的情况会发生无穷多次。使用@exr:cp-blocks和博雷尔-坎特利引理的第二条。
2. 设$B_n$表示第$2^n + 1$次到第$2^n + n$次抛掷全为正面的，证明：以概率1，事件$B_n$中只有有限多个发生。
3. 对于$n \ge 2$，设$C_n$表示第$n^2 + 1$次到第$n^2 + \lfloor \log_2 n \rfloor$次抛掷全为正面的。以概率1，事件$C_n$是否会发生无穷多次？
:::

::: exercise exr:cp-triple-product {level=3}
$A, B, C$的相互独立性要求四个乘积法则。本题说明，对三个事件的法则并不蕴含成对法则。

1. 设$\Omega = \{1, 2, \dots, 8\}$取均匀概率分布。求事件$A, B, C$，每个事件的概率为$1/2$，满足$\mathbb{P}(A \cap B \cap C) = \mathbb{P}(A) \, \mathbb{P}(B) \, \mathbb{P}(C)$，但$A$与$B$不独立。
2. 证明：事件$A_1, \dots, A_n$（共$n$个）相互独立，当且仅当对每个族$B_1, \dots, B_n$，只要每个$B_i$取$A_i$或$A_i^c$，乘法法则都成立。
:::

::: exercise exr:cp-conditional-independence {level=3}
一个袋子装有两枚硬币。第一枚硬币正面朝上的概率为$p$，第二枚为$q$。你随机取出一枚硬币，抛两次。已知取的是哪枚硬币，两次抛掷相互独立。设$H_1$和$H_2$分别为“第一次抛掷出现正面”和“第二次抛掷出现正面”。

1. 求 $\mathbb{P}(H_1)$、$\mathbb{P}(H_2)$ 和 $\mathbb{P}(H_1 \cap H_2)$。
2. 证明 $\mathbb{P}(H_1 \cap H_2) \ge \mathbb{P}(H_1) \, \mathbb{P}(H_2)$，等号成立当且仅当 $p = q$。
3. 对于 $p = 1/2$ 和 $q = 9/10$，求 $\mathbb{P}(H_2 \mid H_1)$。用文字说明为什么第一次抛掷出现正面会使第二次抛掷出现正面的可能性更大。
:::

::: exercise exr:cp-limsup-bounds {level=3}
对于一组事件$A_1, A_2, \dots$，极限下确界是事件
$$\liminf_{n \to \infty} A_n = \bigcup_{n=1}^{\infty} \bigcap_{k=n}^{\infty} A_k.$$

1. 证明$\liminf A_n$是“$A_n$中除有限多个外都发生”的事件，其补集是$\limsup A_n^c$。
2. 证明如下：
$$\mathbb{P}\Big(\liminf_{n \to \infty} A_n\Big) \le \liminf_{n \to \infty} \mathbb{P}(A_n) \le \limsup_{n \to \infty} \mathbb{P}(A_n) \le \mathbb{P}\Big(\limsup_{n \to \infty} A_n\Big).$$
3. 举一个三个不等式都为严格成立的例子。
:::

::: exercise exr:cp-secretary {level=4 source=ferguson1989}
这是@exr:cp-secretary-sim中秘书问题的精确解。按面试顺序将候选人编号为$1, \dots, n$，令$r$为经理在开始阶段拒绝的候选人数。

1. 对于$1 \le r < n$，证明：该规则接受最优候选人，当且仅当最优候选人是某个编号为$i$的候选人，其中$i > r$，且候选人$1, \dots, i - 1$中的最优者在最初$r$名之中。
2. 由此推出，该规则获胜的概率为
$$P_n(r) = \frac{r}{n} \sum_{i=r+1}^{n} \frac{1}{i - 1}.$$
3. 证明：$r$在$n = 4$时取最优值为$r = 1$，且$P_4(1) = 11/24$。
4. 设$n \to \infty$时$r/n \to x$，其中$0 < x < 1$。证明$P_n(r) \to -x \ln x$。求使该极限最大的$x$，并证明最大值为$1/e$。
5. 证明没有其他规则能比这种形式的最佳规则表现更好。这部分较难。证明：处于位置$i$且是目前为止最好的候选人，成为整体最优者的概率为$i/n$。然后把它与等待获胜的概率做比较。
:::

## 谈谈它

- 医生对患者说：“这个检测准确率是95%，所以你患病的概率是95%。”用@fig:cp-natural-frequencies中的计数方法向患者解释，医生混淆了什么。
- 独立性是对世界的事实描述，还是模型的属性？讨论两个日常生活中人们常当作独立的事件，并说明它们是否独立。
- 在@sec:cp-two-children中，答案取决于你是如何得知这一事实的。找另一个谜题，使得获取信息的方式会改变答案。
- 博雷尔-坎特利第二引理指出，猴子以概率1能打出任何一本书。为什么这个结果对真实的猴子或真实的书没有有用的说明？
- 法院得知无罪者出现DNA匹配的概率为一百万分之一。法院还需要另一个数字，为什么？
