---
title: 正特征的局部域
---

一个整数和一个有限域上的多项式行为相似。两者都可以做带余除法，都有唯一的因式分解，也都有有限的剩余环。分式域$\mathbb{Q}$和$\mathbb{F}_q(t)$都有位，这些位处的完备化就是局部域。在@fig:lpos-opening中，两列并排排列。

::: figure fig:lpos-opening {fig=t5-lpos-opening width=0.95}
$\mathbb{Q}$和$\mathbb{F}_3(t)$的位及其完备化。位上方的横线表示剩余域的元素个数。$\mathbb{Q}$对列表$2, 3, 5, 7, \dots$中的每个数各有一个位，还有一个没有剩余域的位。$\mathbb{F}_3(t)$有四个剩余域含$3$个元素的位，三个含$9$个元素的位，且它的所有位都是同一种类型。
:::

到目前为止，字母$K$同时表示两种局部域，大多数证明并未注意到区别。本章就讲这种区别。在右列中，许多问题变得更容易。ζ函数是一个只有一个极点的分式，互反律可以从根的乘积在十行内推出。黎曼猜想在那里是一个定理。但也有新的东西。像$\mathbb{F}_2((t))$这样的域有无穷多个二次扩张，其中有一个是不可分的。

@sec:lpos-c2和@sec:lpos-terjanian讨论的是未知数很多时方程的问题。在$\mathbb{F}_q((t))$上，次数为$d$、变量多于$d^2$个的形式都有非平凡零点。埃米尔·阿廷曾预期$\mathbb{Q}_p$上也是如此。对于$d = 2$，他是对的；对于$d = 4$，他不对。我们要展示一个形式来证明这一点。

## 目标

学完本章后，你可以：

- 找出$\mathbb{F}_q(t)$中在二次扩张里分裂或分歧的位；
- 将$\mathbb{F}_q((t))$上的方程$y^p - y = a$化为约化形式，并读出分歧情况；
- 证明多项式情形的互反律，并利用它计算符号。
- 计算$\mathbb{F}_q(t)$的二次扩张的L函数；
- 由卡尔利茨（Carlitz）多项式的零点构造$\mathbb{F}_q(t)$的扩张；
- 依据变量个数判断，一个定义在有限域上或定义在$\mathbb{F}_q((t))$上的形式是否必有非平凡零点。

## 预备知识

从第1章你需要知道$\mathbb{F}_q(t)$的位（@thm:labs-rational-places），从第4章需要知道完备化（@ex:lcdv-completion-function-field）。从第5章你需要知道扩张的位（@thm:lext-tensor），从第6章需要知道艾森斯坦多项式（@thm:lunr-eisenstein）。@sec:lpos-artin-schreier用到第7章的分歧群和第8章的希尔伯特公式。从A5你需要知道扩张$y^p - y = a$（@prop:kumm-artin-schreier）和结式（@def:splf-resultant）。

本章中$q$是素数$p$的幂，$A = \mathbb{F}_q[t]$，$F = \mathbb{F}_q(t)$。对于满足$a \neq 0$的$a \in A$，我们记$\lvert a \rvert = q^{\deg a}$。这是$A/(a)$的元素个数。字母$P$和$Q$表示$A$中的首一不可约多项式，$F_P$和$F_\infty$是$F$的完备化。
