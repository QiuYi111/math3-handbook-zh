---
title: 补充阅读
---

## 历史

兰兰和韦伯于1882年将代数函数当作代数数来处理@dedekindweber1882。曲线上的一个点成了函数域的一个素点。库尔沙克一般地定义了赋值域，并于1913年构造了它们的完备化@kurschak1913。奥斯特罗夫斯基同年解答了那篇论文中的问题@ostrowski1913。1916年，他找出了$\mathbb{Q}$上的所有绝对值，以及带有阿基米德绝对值的所有完备域@ostrowski1916。克鲁尔于1932年把实数换成任意有序群@krull1932。阿廷和惠普勒把乘积公式当作公理。他们证明：再加上关于位置的一个条件，乘积公式就只对数域和单变量函数域成立@artinwhaples1945。

## 它去了哪里

第二章在一处完成$K$。第五章把绝对值推广到更大的域，并从@fig:labs-gauss-norm的角上读出零点的大小。第十章回到$\mathbb{F}_q((t))$。T6同时使用数域的所有位置；T8问的是：一个逼近问题的解最小能有多小。

在2026年11月16日的版本中，Mathlib@mathlib2026已有绝对值的等价（`AbsoluteValue.isEquiv_iff_lt_one_iff`）、弱逼近（`AbsoluteValue.denseRange_algebraMap_pi`）、$K[x]$上的高斯范数（`Polynomial.gaussNorm_isAbsoluteValue`）以及$k(t)$的素位（`RatFunc.valuation_isEquiv_infty_or_adic`）。对于@thm:labs-archimedean，该版本有步骤3和步骤4的前一半：一个域如果是$\mathbb{R}$上的赋范代数，就作为代数同构于$\mathbb{R}$或$\mathbb{C}$（`NormedAlgebra.Real.nonempty_algEquiv_or`）。在该版本中，同一个文件把完整定理列为尚未完成的工作。

## 其他书籍

@cassels1986从这部分内容开始，并包含许多关于方程的简短应用。@neukirch1999第二章第3节和第4节讨论赋值与完备化。@gouvea1997是一门进度缓慢的$\mathbb{Q}_p$课程，详细讲解了圆盘的几何并配有大量习题。
