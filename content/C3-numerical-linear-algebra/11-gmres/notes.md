---
title: 补充阅读
---

## 历史

萨亚德（Y. Saad）和舒尔茨（M. H. Schultz）于1986年发表了GMRES方法[@saad1986]，采用了阿诺迪基（Arnoldi）基以及@sec:gmr-algorithm中的旋转。早期针对非对称矩阵的最小残差法（如埃尔曼（H. C. Elman）在博士论文中研究的方法[@elman1982]）使用截断或重启的递推关系；不等式@thm:gmr-elman就来自这项工作。对于对称不定矩阵，帕伊（C. C. Paige）和桑德斯（M. A. Saunders）于1975年提出了MINRES方法[@paige1975]。

双向法更早出现。兰索斯（C. Lanczos）于1950年描述了双正交化方法[@lanczos1950]，R. Fletcher于1976年将其写成BiCG[@fletcher1976]。Sonneveld于1989年提出了CGS[@sonneveld1989]，van der Vorst于1992年提出了BiCGSTAB[@vandervorst1992]，Freund和Nachtigal于1991年提出了带前瞻的QMR[@freund1991]。Faber和Manteuffel于1984年证明：不存在一种方法，能同时对所有矩阵都具有GMRES的最优性和短递推关系[@faber1984]。

将GMRES看作多项式逼近及其局限性的观点出现得更晚。Nachtigal、Reddy和Trefethen[@nachtigal1992]用实例表明，没有一种方法能在所有问题上都占优。Greenbaum、Pták和Strakoš[@greenbaum1996]于1996年证明了@thm:gmr-any-curve，Arioli、Pták和Strakoš[@arioli1998]刻画了所有这类矩阵。伪谱则通过Trefethen和Embree[@trefethen2005]的工作进入这一领域。Paige、Rozložník和Strakoš[@paige2006]于2006年证明了MGS-GMRES的向后稳定性，此时距该方法出现已过去二十年。

## 它去了哪里

第12章讨论共轭梯度法和LSQR，它们是本章方法的对称版本。第13章研究预条件子，它们在实际中决定GMRES和BiCGSTAB的收敛速度。以GMRES为内层求解器的混合精度迭代精化（@sec:luc-refinement）利用了@thm:gmr-mgs-stable的向后稳定性。第6章介绍@sec:gmr-polynomial中用到的值域和伪谱。

## 其他参考书

萨德[@saad2003]给出了本章所有方法的算法和许多变体。格林鲍姆[@greenbaum1997]篇幅简短，并细致地证明了收敛性结果。利森和斯特拉科什[@liesen2013]系统阐述了Krylov方法的理论，并完整给出了费伯-曼特菲尔定理。特雷芬和埃姆布里[@trefethen2005]讨论了非正规矩阵的伪谱和GMRES。卡森、利森和斯特拉科什[@carson2022]用计算实例解释CG和GMRES的行为，其中许多实例与本章的类似。戈卢布和范隆[@golubvanloan2013]以及特雷芬和鲍[@trefethenbau1997]给出了较简短的介绍。
