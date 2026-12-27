---
title: 阿廷环与阿廷-韦德伯恩定理
---

群代数$\mathbb{C}[S_3]$的维数是$6$。每个元素$x$通过左乘作用于$\mathbb{C}[S_3]$。在合适的基下，这种作用的矩阵分块为大小$1$、$1$、$2$和$2$的块（@fig:artw-opening）。两个大小为$2$的块相等。所以，只要知道两个数、一个$2 \times 2$矩阵和$\mathbb{C}[S_3] \cong \mathbb{C} \times \mathbb{C} \times M_2(\mathbb{C})$，就能确定$x$。维数之和为$6 = 1^2 + 1^2 + 2^2$。本章证明：每个半单环都有这种形式，即有限个除环上的矩阵环之积。这就是阿廷-韦德伯恩定理。它使第10章的半单环像矩阵一样具体。

::: figure fig:artw-opening {fig=a6-artw-opening width=0.9}
在适配三个中心幂等元的基下，左乘$x \in \mathbb{C}[S_3]$的矩阵分块为$\varepsilon(x)$、$\operatorname{sgn}(x)$和两个$2 \times 2$矩阵$\rho(x)$。其余元素均为$0$。
:::

## 学习目标

学完本章，你将能够：

- 求矩阵环的左理想和双边理想，并判断一个环是否为单环。
- 用两种方法证明：单左阿廷环是除环上的矩阵环。
- 把半单环写成矩阵环的乘积，并由此读出它的单模。
- 根据幂零左理想，判断一个左阿廷环是否为半单环。
- 手工分解$\mathbb{Q}[C_n]$、$\mathbb{R}[C_n]$、$\mathbb{C}[S_3]$和$\mathbb{R}[Q_8]$，并运用$|G| = \sum n_i^2$。
- 把可交换半单环（如$k[x]/(f)$）写成域的乘积。

## 先决条件

你需要第10章的内容：单模与舒尔引理（@def:ssm-simple-module、@thm:ssm-schur）、半单模的自同态（@thm:ssm-end-isotypic）和半单环（@def:ssm-semisimple-ring、@cor:ssm-ring-finite）。还需要第9章的阿廷模和阿廷环（@def:flen-artinian-module、@def:flen-left-artinian），以及第1章的反环（@thm:lmod-end-of-r）。例题用到群代数（@def:lmod-group-algebra）、韦伊代数（@def:lmod-weyl-algebra）、四元数群（@def:cos-quaternion）、共轭类（@def:act-conjugacy-class）和中国剩余定理（@thm:rcrt-crt）。
