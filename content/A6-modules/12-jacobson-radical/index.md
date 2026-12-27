---
title: 雅各布森根与中山引理
---

域$k$上$3 \times 3$上三角矩阵构成的环$T_3(k)$是阿廷环，但不是半单环。它的严格上三角矩阵构成一个双边理想$J$，且$J^3 = 0$。去掉$J$，剩下的是对角部分：$T_3(k)/J \cong k \times k \times k$，它是一个半单环（@fig:jrad-opening）。所以$T_3(k)$是一个在上面带有幂零层的半单环。本章证明每个环$R$都有这样的理想，即雅各布森根$J(R)$。它是$R$中被每个单模忽略的部分。对于左阿廷环，$J(R)$是幂零的，且$R/J(R)$是半单的，所以第11章描述了商环。

::: figure fig:jrad-opening {fig=a6-jrad-opening width=0.85}
左：一个$T_3(k)$矩阵。对角线上方的三个元素用强调色标出，构成根$J$。右：商$T_3(k)/J$保留三个对角元素，且是乘积$k \times k \times k$。
:::

根还给出中山引理：一个有限生成模$M$，若$J(R) M = M$，则$0$。$M/J(R)M$的生成元可提升为$M$的生成元；并且在局部环上，所有极小生成集的大小相同。

## 目标

学完本章后，你可以：

- 计算$\mathbb{Z}/n$的雅各布森根，局部环的雅各布森根，$T_n(k)$的雅各布森根，以及群代数$\mathbb{F}_p[C_n]$的雅各布森根；
- 决定一个元素是否属于$J(R)$，可使用判别法：$1 - rx$是单位。
- 证明并应用中山引理，并求局部环上的极小生成集；
- 证明：一个左阿廷环的根是幂零的，且商环是半单的；并且一个左阿廷环是左诺特环。
- 利用模一个幂零理想中的幂等元，通过步骤$a \mapsto 3a^2 - 2a^3$提升幂等元，并求一个小代数的主不可分解模。

## 预备知识

你需要第10章的简单模（@def:ssm-simple-module、@prop:ssm-simple-cyclic、@cor:ssm-simple-quotient）和半单环（@def:ssm-semisimple-ring、@thm:ssm-ring-modules），以及第11章的准则@thm:artw-no-nilpotent。第9章你需要阿廷模和环（@def:flen-artinian-module、@def:flen-left-artinian）、长度（@def:flen-length、@thm:flen-finite-length）和局部环（@def:flen-local-ring、@prop:flen-local-ideal）。第12.3节用到投射模（@def:proj-projective、@thm:proj-equivalent）。A4你需要极大理想（@def:rquo-maximal-ideal）、幂零元和幂等元（@def:rng-nilpotent、@def:rng-idempotent）以及中国剩余定理（@thm:rcrt-crt）。
