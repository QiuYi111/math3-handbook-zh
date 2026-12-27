---
title: 补充阅读
---

## 历史

约化比李群更早出现。它始于二次型：格点的一个基$v_1, \dots, v_n$给出型$\sum_{i,j} \langle v_i, v_j \rangle x_ix_j$，好的基给出小的系数。拉格朗日和伽罗瓦处理了两个变量的情形，埃尔米特在1850年前后处理了$n$个变量的情形[@hermite1851]。闵可夫斯基把格点和凸体作为一本书的主题，这就是数的几何[@minkowski1896]。[@cassels1997]以及本手册的T2卷沿着这个方向继续讨论。

1945年，西格尔证明了平均值定理[@siegel1945b]，一年后马勒发表了提出其判据的论文[@mahler1946]。1958年，麦克贝思和罗杰斯重新研究了平均值定理[@macbeathrogers1958]。1962年，博雷尔和哈里什-钱德拉证明了$\mathbb{Q}$上半单群的整数点构成格点[@borelharishchandra1962]。同年，他们以及莫斯托和玉河证明了戈德芒曾猜测的紧致性判据[@mostowtamagawa1962]。在@thm:mahl-siegel和@thm:mahl-mahler中，我们遵循了现代通行的顺序：先约化基，再给出判据。

## 近期研究

现在，空间$X_n$已成为数论的主要工具，因为关于整数的问题转化成了关于轨道的问题。奥本海姆猜想：至少有三个变量的非退化不定二次型，除是有理系数型的倍数外，总能在整数点上取到任意小的非零值。马古利斯通过研究$SO(2, 1)$在$X_3$中的轨道证明了这一猜想[@margulis1989]。在@lem:mahl-closed-orbit中，这是例外情况：若型是整系数的，则轨道是闭的。

第12.8节有一个类似结果，针对两个数同时的情形。利特尔伍德猜想：对所有实数$\alpha$和$\beta$，有$\inf_q q\,\lVert q\alpha \rVert\,\lVert q\beta \rVert = 0$。这是关于对角矩阵群在$X_3$中轨道的命题。艾因西德勒、卡托克和林登施特劳斯证明了例外集合$(\alpha, \beta)$的豪斯多夫维数为$0$[@einsiedlerkatoklindenstrauss2006]。该猜想本身仍未解决。相比之下，难逼近的数并不稀少：它们构成一个豪斯多夫维数为满维的集合。达尼利用施密特关于矩阵的这一类定理，证明了有界轨道构成一个大集合[@dani1985]。

## 相关书籍

关于李群中格点的标准著作是[@raghunathan1972]，[@margulis1991]讨论半单群。[@einsiedlerward2011]在遍历论中使用空间$X_2$和$\mathrm{Heis}/\Gamma$，其中一章讲连分数，一章讲测地流。$\mathcal{F}$的双曲几何属于G2卷，$X_n$上的流属于X8卷。

Mathlib 把域$\mathcal{F}$表示为`ModularGroup.fd`，把@thm:mahl-modular的第一部分表示为`ModularGroup.exists_smul_mem_fd`[@mathlib2026]。它把子群的余体积表示为`MeasureTheory.covolume`。它没有西格尔集、马勒判据或西格尔的平均值定理。
