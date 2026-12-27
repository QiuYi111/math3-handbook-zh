---
title: 补充阅读
---

## 历史

本原元的概念比“域”这个词更早。伽罗瓦[@galois1846]1830 年的论文就以它开篇。给定一个根互不相同的方程，根为$a, b, c, \dots$，他构造了一个整系数函数$V = Aa + Bb + Cc + \dots$，使得根的各种排列下它的值互不相同。于是每个根都是$V$的有理函数。这正是分裂域的@thm:sepn-primitive-element。系数的选法与@fig:sepn-primitive相同：避开有限多个使值相同的选择。伽罗瓦假设根互不相同；在$\mathbb{Q}$上，这个假设无需付出任何代价。

施泰尼茨[@steinitz1910]于 1910 年写出了第一个域的抽象理论。他遇到过非完美的特征$p$域，例如$\mathbb{F}_p(t)$，并引入了本章研究的可分离扩张与不可分离扩张。他还证明了：有限扩张是单扩张，当且仅当它有有限多个中间域（@exr:sepn-steinitz）。

阿廷[@artin1944]在圣母大学讲座中用线性代数重建了伽罗瓦理论。他意义下的正规扩张是可分多项式的分裂域。他证明本原元定理的方法是计算中间域的个数，如@exr:sepn-artin所示；@sec:sepn-embeddings中对嵌入个数的计算也沿用了他的方法。

## 后续内容

第五章构造有限域。有限域是完美域，并且在$\mathbb{F}_p$上正规；其扩张都是单扩张，可用循环群的生成元作本原元。第六章把有限的正规可分扩张称为伽罗瓦扩张。由@prop:sepn-aut-equality可知，这类扩张恰有$[L : K]$个自同构。基本定理把它的中间域与伽罗瓦群的子群对应起来，@fig:sepn-primitive-lattice初步展示了这个格。第十章在计算多项式的伽罗瓦群之前，先用它与导数的最大公因式检验它是否有重根。

包`separable`从第一章导入了`numfield`。在 Mathlib [@mathlib2026] 中，`Polynomial.derivative`是形式导数；`Polynomial.Separable f`说明$f$与$f'$互素，如`Polynomial.separable_def`所示。`Polynomial.nodup_roots`把可分性与互不相同的根联系起来；在特征 0 下，`Irreducible.separable`就是@thm:sepn-char-zero。完美域用`PerfectField`表示，有限域的完美性由`PerfectField.ofFinite`给出。正规扩张用`Normal`表示，@thm:sepn-normal-splitting的一个方向由`Normal.of_isSplittingField`给出。嵌入是`Field.Emb`，嵌入的个数由`Field.finSepDegree`给出。本章最后一节的定理是`Field.exists_primitive_element`。

## 其他书籍

[@dummitfoote2004，第 13.5 节] 讨论了可分与不可分多项式，包括$\mathbb{F}_p(t)$上的$x^p - t$以及完美域。正规扩张和本原元定理分别在第 14.2 节和第 14.4 节，证明中用基本定理来计算中间域的个数。
