---
title: 简单模与半单模
---

循环群阶数为$6$的群代数$\mathbb{Q}[C_6]$是维度为$6$的$\mathbb{Q}$上的环。它分解为四个域$\mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(\omega) \times \mathbb{Q}(\omega)$的乘积，其维度分别为$1$、$1$、$2$和$2$（@fig:ssm-opening）。每个因子都是一个模，其子模仅有$0$和自身，且该环是它们的直和。本章研究这类模，即简单模，以及由它们构成的直和，即半单模。施图姆引理控制这些模之间的映射，结果描述了像$\mathbb{Q}[C_6]$这样的环上的所有模。同样的思想也决定了当一个矩阵对每个不变子空间都有不变补空间的情形。

::: figure fig:ssm-opening {fig=a6-ssm-opening width=0.9}
环$\mathbb{Q}[C_6] \cong \mathbb{Q}[x]/(x^6 - 1)$画成一条$6$维的条，被$x^6 - 1 = \Phi_1 \Phi_2 \Phi_3 \Phi_6$的各因子分成四个单直和项，其维数分别为$1$、$1$、$2$和$2$。
:::

## 目标

学完本章后，你可以：

- 求$\mathbb{Z}$、$k[x]$和$M_n(D)$上的单模，并用舒尔引理研究它们之间的映射；
- 判断一个模是否半单，并给出三种等价形式；
- 由矩阵的最小多项式判断它给出的模是否半单；
- 将循环群的群代数分解为单直和项，并理解当特征整除群的阶时为何会失败；
- 求模的同型分量、自同态环和基座；
- 识别半单环，并利用其所有模都是半单且投射的性质。

## 先决条件

你需要 Zorn 引理（@thm:fld-zorn）和模的同构定理（@thm:modh-isomorphism-theorems）。你还需要算子的模及其初等因子（@def:canf-module-of-operator、@thm:snf-elementary）、群代数（@def:lmod-group-algebra）、自同态环（@thm:lmod-end-of-r）和投射模（@thm:proj-equivalent）。第9章给出了合成列（@thm:flen-jordan-holder），A4 给出了中国剩余定理（@thm:rcrt-crt）。A2 中的半单算子（@def:minp-semisimple）是@sec:ssm-operators的动机。
