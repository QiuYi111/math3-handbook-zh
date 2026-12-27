---
title: 补充阅读
---

## 历史

斯皮奥内·德尔·费罗在 1515 年左右解出了三次方程 $x^3 + px = q$，并对其方法保密。塔尔塔利亚在 1535 年重新发现了它，并在 1539 年以一首诗的形式告诉了卡尔达诺。卡尔达诺在 1545 年的《大术》[@cardano1545] 中发表了这一方法，并附上了他的学生费拉里对四次方程的解法（@exr:kumm-ars-magna）。卡尔达诺只使用正数，因此对每一项的不同排列都需要单独的规则。邦贝利在 1572 年的《代数》中遇到了三次方程 $x^3 = 15x + 4$。他发现该公式通过 $2 \pm 11i$ 的立方根得到根 4（@ex:kumm-bombelli），并写下这类数的运算法则。

拉格朗日[@lagrange1771]和范德蒙德[@vandermonde1771]于1771年追问：这些方法为什么有效？拉格朗日找到了@def:kumm-resolvent的预解式。他证明每个求解方程都有一个次数更低的辅助方程，其根是原方程根的函数，在置换（@exr:kumm-lagrange-quartic）下只取少数几个值。对于五次方程，辅助方程的次数为6或更高，他怀疑不存在求根公式。伽罗瓦[@galois1846]把这一怀疑变成了他的判别准则。他为每个方程赋予一个群，并说明添加一个$p$次根会怎样作用于这个群。一旦有了$p$次单位根，新根就把该群缩小为一个指数为1或$p$的正规子群。他的回忆录写于1830年，直到1846年才发表。

库默尔[@kummer1847]在研究费马大定理时，研究了由单位根及其$p$次根生成的域。@def:kumm-kummer的扩张以他的名字命名。希尔伯特关于数域的报告[@hilbert1897]汇集了当时的理论，其第九十定理是@thm:kumm-hilbert90。阿廷和施雷尔在实闭域的研究中，于1927年发现了@prop:kumm-artin-schreier的扩张。

## 它去了哪里

第9章用伽罗瓦准则证明一般的五次方程不能用根式求解，并给出$\mathbb{Q}$上伽罗瓦群为$S_5$的五次方程。第10章用判别式和预解三次方程计算三次方程和四次方程的伽罗瓦群，这里的三次方程指@exr:kumm-lagrange-quartic的那个三次式。第7章的分圆域提供库默尔步骤所需的单位根。在数论中，库默尔理论描述了含$n$次单位根的域的指数为$n$的所有阿贝尔扩张。希尔伯特第90定理表述为：第一上同调群为零。

包`radicals`在复数浮点运算中实现了卡尔达诺公式、费拉里方法和拉格朗日预解式，并用牛顿法验证。它还计算置换群$F_{20}$、$S_4$和$S_5$的导出列。在Mathlib[@mathlib2026]中，`solvableByRad F E`是$E$中在$F$上可由根式求解的元素构成的中间域。@thm:kumm-criterion的一个方向是`isSolvable_gal_of_irreducible`，它说明：若不可约多项式$q$的一个根可由根式求解，则$q$的伽罗瓦群可解。`gal_X_pow_sub_C_isSolvable`和`gal_X_pow_sub_one_isSolvable`说明$x^n - a$和$x^n - 1$的伽罗瓦群可解（@exr:kumm-lean-x5-minus-2）。在库默尔理论中，当$x^n - a$不可约时，`isCyclic_of_isSplittingField_X_pow_sub_C`是@thm:kumm-pure；然后`autEquivRootsOfUnity`把该群与$n$次单位根等同起来；`isCyclic_tfae`把@thm:kumm-pure和@thm:kumm-cyclic结合起来。希尔伯特第90定理用上循环的语言表述为`groupCohomology.isMulCoboundary₁_of_isMulCocycle₁_of_aut_to_units`。

## 其他书籍

[@dummitfoote2004，第14.6和14.7节]计算三次方程和四次方程的伽罗瓦群，并用拉格朗日预解式和库默尔理论证明根式可解的判别准则。阿廷[@artin1944]用特征独立性证明了希尔伯特第90定理和库默尔扩张理论，@sec:kumm-cyclic也是如此。
