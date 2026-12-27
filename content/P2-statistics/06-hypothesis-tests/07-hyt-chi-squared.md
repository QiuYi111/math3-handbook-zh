---
title: 卡方检验
---

P1用计数表的卡方统计量（@def:sim-chi-squared）检查了模拟，并给出了皮尔逊极限分布，但未加证明。本节从威尔克斯定理推导它，然后处理带估计参数的模型和双因素表。

设$n$个值独立地落入$k$个格子，各格子的概率为$p_1, \ldots, p_k$，并设$O_i$为第$i$个格子的计数。计数向量服从多项分布，其对数似然（相差一个常数）为$\sum_i O_i \ln p_i$。无约束的最大似然估计为$\hat p_i = \frac{O_i}{n}$。

## 固定的分布

对给定的向量$p^0$，检验$H_0 : p = p^0$，令$E_i = n p_i^0$。皮尔逊统计量为$X^2 = \sum_i \frac{(O_i - E_i)^2}{E_i}$。似然比统计量为
$$ G = -2 \ln \Lambda_n = 2 \sum_{i=1}^k O_i \ln \frac{O_i}{E_i} , $$
其中$0 \ln 0 = 0$。

::: proposition prop:hyt-pearson-lr (皮尔逊统计量近似于似然比统计量) {lean="none: needs the limit law of the multinomial counts in several dimensions and the second order expansion of the logarithm; the proof is long"}
设所有$p_i^0 > 0$。在$H_0$下，$G - X^2 \to 0$依概率成立，且$G$和$X^2$都依分布收敛于$\chi^2(k-1)$。
:::

::: proof
记$O_i = E_i + \Delta_i$。则$\sum_i \Delta_i = 0$，且由中心极限定理（@thm:clt），$\frac{\Delta_i}{\sqrt n}$依分布收敛，因此$\frac{\Delta_i}{E_i} \to 0$依概率成立。当$|u| \le \frac12$时，泰勒定理给出$(1 + u) \ln(1 + u) = u + \frac{u^2}{2} + \rho(u)$，其中$|\rho(u)| \le |u|^3$。记$u_i = \frac{\Delta_i}{E_i}$，在$|u_i| \le \frac12$对每个 i 都成立的事件上，
$$ G = 2 \sum_i E_i (1 + u_i) \ln(1 + u_i) = 2 \sum_i \Delta_i + \sum_i \frac{\Delta_i^2}{E_i} + 2 \sum_i E_i \rho(u_i) = X^2 + 2 \sum_i E_i \rho(u_i) . $$
最后一项的绝对值至多为$2 \sum_i \frac{|\Delta_i|^3}{E_i^2}$，它是$\frac{n^{3/2}}{n^2}$阶的，并依概率趋于 0。该事件的概率趋于 1，因此$G - X^2 \to 0$依概率成立。

模型是向量$p$构成的开单纯形：各分量都为正且和为 1，维数为$k - 1$；$H_0$固定全部$k - 1$个自由坐标。@thm:hyt-wilks的第 2 部分给出$G \to \chi^2(k-1)$（依分布），Slutsky 定理推出$X^2 = G - (G - X^2)$有同样的极限。
:::

当$X^2 > \chi^2_{k-1, \alpha}$时拒绝的检验是皮尔逊的**拟合优度检验**。卡尔·皮尔逊于1900年发表该检验，包括统计量以及取到如此大值的概率，他将其称为“P值”[@pearson1900; @miller2026p]。

## 估计参数

大多数模型都是模型族，而不是单一的分布。骰子可能是均匀的；马踢次数的计数可能服从均值未知的泊松分布。这时$H_0$是说：$p = p(\theta)$，其中$\theta$取在$\mathbb R^d$的一个开集内，且$d < k - 1$。

::: proposition prop:hyt-pearson-df (带有估计参数的自由度) {lean="none: the regularity conditions are not listed in the statement; Mathlib has no limit law of the maximum likelihood estimate of a multinomial model"}
设$\hat\theta$是由计数$O_1, \ldots, O_k$得到的$\theta$的最大似然估计，并令$E_i = n p_i(\hat\theta)$。在$H_0$和正则条件下，$X^2 = \sum_i \frac{(O_i - E_i)^2}{E_i}$依分布收敛于$\chi^2(k-1-d)$。
:::

::: proof
$H_0$的似然比统计量为$G = 2 \sum_i O_i \ln \frac{O_i}{E_i}$，其中$E_i$如该命题所述。集合$p(\theta)$在维数为$k - 1$的单纯形内的维数为$d$，因此@thm:hyt-wilks的第 2 部分给出$G \to \chi^2(k-1-d)$。@prop:hyt-pearson-lr的泰勒论证对这些$E_i$仍适用，因为$\hat\theta$是相合的，而且$O_i - E_i$仍是$\sqrt n$阶。所以$G - X^2 \to 0$依概率成立。
:::

每个估计参数去掉一个自由度：拟合把$E_i$拉向$O_i$，于是$X^2$变小。费舍尔于1922年在一篇关于列联表卡方检验的论文中把自由度引入统计学[@fisher1922b; @miller2026d]。

::: example ex:hyt-horse-fit (马踢次数)
Bortkiewicz 的 200 个军团-年（@ex:desc-horse-kicks）中，0、1、2、3、4 次死亡的计数分别为 109、65、22、3、1。把 3 和 4 合并为一个格子“3 或以上”，计数为 4，这样没有期望计数很小。由数据估计的泊松均值为$\hat\lambda = 0.61$（@ex:cint-horse-kicks）。期望计数$200\,e^{-0.61} \frac{0.61^j}{j!}$及其余各项为

| 死亡人数 | 0 | 1 | 2 | 3 或以上 |
|---|---|---|---|---|
| 观测值 | 109 | 65 | 22 | 4 |
| 期望值 | 108.67 | 66.29 | 20.22 | 4.82 |

所以$X^2 = 0.324$，有$4 - 1 - 1 = 2$个自由度，p值为$P(\chi^2(2) > 0.324) = 0.851$。似然比统计量是$G = 0.328$。泊松分布拟合数据良好。严格来说，$\hat\lambda$应来自四个分组计数；原始数据的均值与之相差甚微。
:::

`examples/P2/hypothesis`中的函数`PearsonFit`接受计数、格子概率和估计参数个数$d$，返回$X^2$、$k - 1 - d$和p值。

## 表格中的独立性

一个含$n$个单位的样本按两个因素分类，两个因素分别有$r$和$c$个水平。计数$O_{ij}$是第一个因素处在水平$i$、第二个因素处在水平$j$的单位数。设$R_i$和$C_j$分别为行合计和列合计。原假设是两个因素独立：$p_{ij} = a_i b_j$，其中$a_i$为行概率，$b_j$为列概率。

::: proposition prop:hyt-independence-test (独立性检验) {lean="none: rests on prop:hyt-pearson-df"}
在独立条件下，当所有$a_i, b_j > 0$时，统计量
$$ X^2 = \sum_{i=1}^r \sum_{j=1}^c \frac{(O_{ij} - E_{ij})^2}{E_{ij}} , \qquad E_{ij} = \frac{R_i C_j}{n} , $$
依分布收敛于 $\chi^2((r-1)(c-1))$。
:::

::: proof
表共有$k = rc$个格子。在$H_0$下，对数似然为$\sum_i R_i \ln a_i + \sum_j C_j \ln b_j$，最大值在估计值$\hat a_i = \frac{R_i}{n}$和$\hat b_j = \frac{C_j}{n}$处取得，因此$E_{ij} = n \hat a_i \hat b_j = \frac{R_i C_j}{n}$。原假设有$d = (r - 1) + (c - 1)$个自由参数，由@prop:hyt-pearson-df得到自由度$rc - 1 - (r - 1) - (c - 1) = (r - 1)(c - 1)$。
:::

当$X^2 > \chi^2_{(r-1)(c-1), \alpha}$时拒绝的检验是**独立性卡方检验**。函数`Independence`可由计数表计算该检验。

::: example ex:hyt-study-places (学生学习的地方)
小敏询问了100名住在校园里的学生和100名住在校外的学生，问他们最常在哪里学习：在图书馆、在家或在咖啡馆。这里的计数由两个不同的概率分布模拟得到，并使用了固定的随机种子。

| | 图书馆 | 家 | 咖啡馆 | 总计 |
|---|---|---|---|---|
| 校园 | 44 | 35 | 21 | 100 |
| 家 | 28 | 36 | 36 | 100 |
| 总计 | 72 | 71 | 57 | 200 |

每一行的期望频数分别为 36、35.5 和 28.5。$X^2$的六个项在每一行分别是 1.778、0.007 和 1.974，因此$X^2 = 7.517$，自由度为$(2 - 1)(3 - 1) = 2$。p 值为$P(\chi^2(2) > 7.517) = 0.0233$，数据在 5% 的水平上拒绝独立性。这些项说明了表格偏离独立性的具体位置：住在校内的学生更多地使用图书馆，较少使用咖啡馆（@fig:hyt-table）。
:::

::: figure fig:hyt-table {fig=p2-hyt-table width=1}
兰兰表格的镶嵌图。每列的宽度为该列的总数：图书馆 72，家 71，咖啡馆 57。下方阴影部分表示住校学生的比例。左图：假设各变量独立时，每个比例都是 0.5。右图：观测到的比例为 0.61、0.49 和 0.37，从左到右递减。
:::

::: pitfall pit:hyt-small-counts (较小的期望频数)
卡方分布是一种极限分布；当某些$E_i$较小时，这种近似可能不够好。一个常用的规则是要求每个$E_i \ge 5$，正如 P1 所述。当该规则不满足时，可以把稀有单元格合并，如同处理马踢事件；也可以像 P1 第 13 章那样，从零假设分布出发通过模拟计算 p 值。不要删去稀有单元格：那会改变假设。
:::

::: check chk:hyt-chi-squared
1. 一个含 6 个单元格的表格模型有 2 个参数由计数估计得到。皮尔逊检验的自由度是多少？
2. 证明：$E_{ij}$的各行合计等于表中$R_i$的各行合计。
3. 在 2×2 表格中，证明四个$O_{ij} - E_{ij}$的绝对值都相同。
:::
