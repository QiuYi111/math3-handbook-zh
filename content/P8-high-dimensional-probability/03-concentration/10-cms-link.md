---
title: C5 中 Johnson 和 Lindenstrauss 的引理
---

## 距离与平方距离 {#sec:cms-c5-link link=C5}

C5 第10章利用高斯矩阵对数据表证明了@cor:cms-few-dimensions，该结果被称为约翰逊-林登斯特劳斯引理（@thm:jll-lemma），所用工具是卡方分布定律（@thm:jll-chi-squared）。

C5 中的映射$Gx/\sqrt k$（其中$G$有$k$行）使距离的平方保持在$1 \pm \varepsilon$以内。如果一个比的平方落在$[1 - \varepsilon, 1 + \varepsilon]$内，这个比本身也落在其中。所以 C5 的结论蕴含@eq:cms-distances。

对指数矩的直接估计得到的常数比集中不等式更好。对@ex:cms-million中的点，@prop:jll-signs在$\beta = 1$时只需要$k = 17{,}763$行。阶$\varepsilon^{-2} \log N$相同，且不能改进（@prop:jll-lower-bound）。
