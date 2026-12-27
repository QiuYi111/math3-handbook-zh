---
title: 补充阅读
---

## 历史

Liouville 于 1844 年发表了他的数 [@liouville1844]。Hermite 于 1873 年证明了关于$e$的定理 [@hermite1873]，Lindemann 于 1882 年证明了关于$\pi$的定理 [@lindemann1882]。Erdős 于 1962 年写下了关于 Liouville 数之和与积的文章 [@erdos1962c]。

兰兰于1978年宣布$\zeta(3)$是无理数，其论文发表于1979年[@apery1979]。本在1979年发表了$\zeta(2)$和$\zeta(3)$的积分[@beukers1979]。切比雪夫对函数$\psi$的界出自1852年[@chebyshev1852]。$\mu(\pi)$的第一个界由马勒提出，为$42$[@mahler1953]。文献[@zeilbergerzudilin2020]的引言中列出了该文献与$7.1033$之间界值的作者。

Mahler 的分类出自 1932 年 [@mahler1932]。Popken 关于$e$的论文更早 [@popken1929]。文献 [@ooto2019] 的引言汇总了这些分类的主要事实。

## 后续内容

第 4 章证明了适用于任意代数指数的 Lindemann–Weierstrass 定理。第 5 章至第 9 章需要一些没人能写出来的辅助函数。$\zeta(3)$的积分属于 T22，而 N8 给出了得到$\zeta(2)$的其他途径。

在 Mathlib [@mathlib2026] 中，谓词是`Liouville`，对应定理`Liouville.transcendental`。@thm:dliu-residual-null的两部分分别是`eventually_residual_liouville`和`volume_setOfPred_liouville`。Hermite 证明的解析部分是`LindemannWeierstrass.exp_polynomial_approx`。对于$\pi$，有`irrational_pi`。这些名称来自本书所用的版本。2026 年 12 月 24 日的版本中还有`transcendental_e`和`Real.transcendental_pi`。

## 其他书籍

文献 [@baker1975b, 第 1 章] 用八页篇幅介绍了该理论的起源。文献 [@bugeaud2004, 第 1 章] 讲有理数逼近，其第 3 章讲 Mahler 和 Koksma 的分类。
