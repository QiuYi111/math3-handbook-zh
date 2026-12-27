---
title: 补充阅读
---

## 历史

Solomonoff在1964年用字符串的最短程序定义了它的复杂性，作为归纳推理的基础[@solomonoff1964]。Kolmogorov在1965年提出用它来度量信息[@kolmogorov1965]，Chaitin独立地发现了它[@chaitin1966]。Martin-Löf用有效检验定义了随机序列[@martinlof1966]。Chaitin在1974年证明了他的不完备性定理[@chaitin1974]。Levin和Chaitin引入了前缀无关复杂性，Chaitin还引入了数$\Omega$[@levin1974;@chaitin1975]。Hennie用穿越序列给出了单带机的界[@hennie1965]。

## 后续内容

第13章把可枚举集转化为丢番图方程，第14章用时间衡量计算。F21在$K$和$\Omega$的基础上建立随机序列理论。

## 其他书籍

@li2019是标准参考书，讲了不可压缩方法及其许多应用。@mathlib2026没有讲Kolmogorov复杂性，但它有`Nat.geomSum_eq`和`Nat.geomSum_lt`，也就是@thm:kolm-incompressible背后的计数。
