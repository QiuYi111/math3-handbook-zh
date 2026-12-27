---
title: 补充阅读
---

## 历史

布拉德利·埃弗隆于1979年在题为《自助法：对刀切法的另一种看法》的论文中介绍了自助法@efron1979。该论文开头介绍了奎诺伊勒与图基的刀切法，并将自助法呈现为理解该方法的一种方式：刀切法实际上是对自助法的线性近似@efron1979。其第一个例子是中位数。第3节利用二项公式@exr:boot-efron-median，对样本量为13的样本精确计算了样本中位数的自助分布，并表明刀切法对方差的估计不一致@efron1979。该名称的由来让人联想到巴龙·蒙丘斯恩，他通过自己的靴带把自己拉了起来@efron2016。

刀切法更早出现。奎诺伊勒提出了留一法的偏差估计，并于1956年将其推广，使之也能消除阶数为$\frac{1}{n^2}$的偏差@quenouille1956。1958年，图基发现同样的计算也能估计标准误差，并将该方法命名为“刀切法”，认为它是一种简单实用、能胜任多种任务的工具@efron2016。

理论很快跟进。1981年，比克尔与弗里德曼证明了自助法对许多统计量是渐近有效的，其中包括t统计量、经验过程和分位数过程，以及冯·米塞斯泛函，他们还给出了反例@bickel1981。@thm:boot-mean-consistent是他们最简单的结论，@thm:boot-max-fails是同类的一个反例。

## 它去了哪里

第10章在回归中进行重采样，或对数据对$(x_i, y_i)$重采样，或对残差重采样。时间序列需要对整块数据进行重采样，因为单独抽取会破坏相依关系。P7用统计泛函的语言讲述自助法，并借助Edgeworth展开解释为什么自助t区间的覆盖误差比百分位区间小。P15至P18对公式难以处理的场合进行重采样。在机器学习中，装袋法对用许多重采样拟合的模型预测取平均；交叉验证则像刀切法一样，每次留出一部分数据。

## 进一步阅读

Efron和Hastie（2016）在第10章介绍自助法和刀切法，在第11章介绍自助区间，并附有历史背景和许多例子@efron2016。Wasserman（2004）用两章简要介绍统计泛函和自助法@wasserman2004。

## 精简内容

@thm:boot-distinct-resamples是星条棒引理`Sym.card_sym_eq_choose`，适用于类型`Sym (Fin n) n`、大小为$n$的多重集。@thm:boot-max-fails中的极限由`Real.tendsto_one_add_div_pow_exp`得出，得到$(1 + \frac tn)^n \to e^t$，其中$t = -1$。用于证明@thm:boot-mean-consistent的强定律是`ProbabilityTheory.strong_law_ae`。Mathlib中没有Berry-Esseen界。模块`Math3/P2/Ch09Bootstrap.lean`将定义有限样本统计量的自助分布，并证明@thm:boot-max-fails和@thm:boot-jackknife-bias；@thm:boot-mean-consistent则要等有了Berry-Esseen界才能完成。
