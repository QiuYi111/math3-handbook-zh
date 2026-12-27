---
title: 结构定理的实际应用
---

A4 证明了：主理想整环上每个有限生成模都是循环模的直和，且 Smith 标准形能求出这些直和项。本章应用这一定理。它研究手动处理整数矩阵和多项式矩阵，研究由关系给出的阿贝尔群，还研究$\mathbb{Z}^n$的子群和整数方程组。它同样研究图的临界群、有理标准形和若尔当标准形，以及线性递推。最后一节说明这一定理的局限。@fig:pidm-opening展示了第一个计算：六次初等变换把$\operatorname{diag}(2, 4, 6)$化为它的 Smith 标准形。

::: figure fig:pidm-opening {fig=a6-pidm-opening width=0.95}
将$\operatorname{diag}(2, 4, 6)$化为 Smith 标准形$\operatorname{diag}(2, 2, 12)$的六步操作。每条箭头标注对应的变换：行变换左乘，列变换右乘。$2 \times 2$阶子式的最大公因数在变换前后均为$4$，行列式仅改变符号。
:::

## 目标

学完本章后，你可以：

- 用手算把一个整数矩阵或多项式矩阵化为 Smith 标准形，记录$P$和$Q$，并用子式检验结果；
- 求由生成元和关系给出的阿贝尔群，并计算给定阶的阿贝尔群个数及其各阶元素的个数；
- 计算整数矩阵的赫尔米特标准形，判断两个矩阵是否生成$\mathbb{Z}^n$的同一个子群，并求$Ax = b$的所有整数解；
- 计算图的临界群，玩芯片发射游戏，并检验一个配置是否循环；
- 由$xI - A$的 Smith 标准形读出矩阵的有理标准形和若尔当标准形，并判断两个矩阵是否相似；
- 解具有重根的线性递推关系和线性微分方程。
- 给出不是循环模直和的模。

## 预备知识

你需要 A4 第 9 章中的 Smith 标准形（@thm:snf-smith，@alg:snf-smith）、用子式检验（@prop:snf-minors）、结构定理（@thm:snf-structure）以及$\mathbb{Z}^2$的子群（@prop:snf-sublattice-count）。你需要 A4 第 10 章中算子的模、不变因子以及有理标准形和若尔当标准形（@thm:canf-rational，@thm:canf-jordan，@thm:canf-similarity）。你需要 A3 第 8 章中的有限生成阿贝尔群以及子群指数即行列式（@prop:fab-index-det）。你需要 A1 中图的拉普拉斯矩阵（@def:graph-laplacian）、线性递推（@prop:eig-recurrence）和矩阵指数（@thm:linear-ode）。你需要 A2 中的准素分解（@thm:minp-primary-decomposition）和若尔当块的函数（@prop:jor-power）。你需要第 3 章中的投射模及理想$(2, 1 + \sqrt{-5})$（@thm:proj-ideal-not-free）。
