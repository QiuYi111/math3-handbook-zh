---
title: 补充阅读
---

## 历史

欧拉给出了$e$的部分商 [@euler1744]。关于@sec:dcfr-e的积分工作可追溯到埃尔米特，我们的证明沿用 Cohn [@cohn2006] 的写法。帕德把幂级数的逼近式排成了一个表 [@pade1892]。关于公共尾部的定理出自 Serret 的高等代数教科书 [@panti2018]。

马尔可夫用二次型 [@markov1879; @markov1880] 找到了@thm:dcfr-markov所表示的数。胡尔维茨证明了分数@hurwitz1891的界为$\sqrt5$。Steinhaus 提出了三距离定理的猜想，Sós、Surányi 和 Świerczkowski 于 1958 年证明了它 [@sos1958; @suranyi1958; @swierczkowski1958]。

扎伦巴在计算积分时遇到了他的猜想 [@zaremba1972]。霍尔的论文更早 [@hall1947]。继几乎对所有$q$都成立的定理 [@bourgainkontorovich2014] 之后，一篇 2026 年的预印本声称对所有素数$q$给出了绝对上界 [@shkredov2026]。该论文尚未经过同行评审。

## 本章的后续安排

第 3 章从$e$的指数出发，证明$e$是超越数。第 10 章使用$(1 - z)^{1/3}$的帕德逼近式。第 11 章探讨：给定指数的数的集合有多大？对几乎所有数，N16 第 6 章给出了它们的部分商。

在 Mathlib [@mathlib2026] 中，渐近分数是`Real.convergent`。勒让德判别准则是`Real.exists_rat_eq_convergent`，胡尔维茨定理是`Real.infinite_rat_abs_sub_lt_one_div_sqrt_five_mul_den_sq_of_irrational`。谓词`LiouvilleWith`描述给定幂次的逼近。

## 其他书籍

[@cassels1957] 是一本简短的经典著作，附有马尔可夫定理的证明。[@bugeaud2004，第 1 章] 讨论指数和辛钦定理。@aigner2013讲述了马尔可夫数的故事，并给出了证明。
