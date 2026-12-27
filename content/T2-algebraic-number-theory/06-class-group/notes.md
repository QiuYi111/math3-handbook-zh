---
title: 补充阅读
---

## 历史

类的概念比理想更早。高斯把给定判别式的二元二次型分成有限多个类，如第8章所述。库默尔在1847年［@kummer1847］为用素数阶单位根构造的整数引入了理想素因子。他规定：两个理想数乘以同一个理想数后都成为真正的数时，才称它们等价［@kummer1847，第353页］；类的个数也进入了他对费马大定理的研究。戴德金在1871年用理想取代了理想数，从此可以对每个数域定义类［@dedekind1871］。

含因子$\frac{n!}{n^n}(\frac4\pi)^{r_2}$的界来自数的几何。1891年，闵可夫斯基把关于二次型最小值的界用于理想［@minkowski1891］。胡尔维茨在1895年从一个类似于@lem:fcls-hurwitz的引理推出有限性，把它作为理想理论新基础的第一步［@hurwitz1895a］。1919年他又回到这个引理［@hurwitz1919］。利用闵可夫斯基关于线性形式的定理，他证明对$n > 1$，$t < \sqrt{\lvert d_K\rvert}$已经足够。

兰兰研究了数域的无分歧扩张，其伽罗瓦群是阿贝尔群。大约在1900年，他提出了这些扩张的一般性定理。这些定理出现在他1902年关于相对阿贝尔域论文的最后部分[@hilbert1898]。后来由他人证明了这些定理，这一领域被称为@sec:fcls-s-integers，并以他的名字命名。

方程$x^2 + d = y^3$常被称为莫德尔方程，因为莫德尔曾在1914年的长篇论文中研究过它@mordell1914。方法@thm:fcls-cubes是欧拉研究$d = 2$时所用方法的一种变体。莫德尔后来证明，对每一个整数$d \neq 0$，该方程仅有有限多个整数解@mordell1923，而T4将这类方程视为椭圆曲线。

@exr:fcls-nagell接近纳格尔的一个定理。对每一个正整数$n$，都存在无穷多个虚二次域，其类数能被$n$整除[@nagell1922]。@exr:fcls-cohen-lenstra在1984年提出的猜想[@cohenlenstra1984]。科恩与伦斯特从一个简单的规则出发：阶为奇数的有限阿贝尔群$G$应以与$1/\lvert\operatorname{Aut}(G)\rvert$成比例的频率作为类群的奇数部分。由此规则他们推导出份额$c_p$以及许多其他数值。

## 它去了哪里

第七章证明了单位的第二个有限性定理。由此，@lem:fcls-real-generator推广到所有数域，因此可以编写程序判断一个理想是否为主理想。第八章再次使用约化形式来计算二次域的类数，其类数算法比我们的方法快得多。第九章只需判断素数$p$是否整除$\mathbb{Q}(\zeta_p)$的类数。在@thm:fcls-cubes中使用立方根的论证，此处改用$p$次根。第十章证明了$h_K$与$K$的zeta函数的残差之间的公式。它解释了为何在虚二次域中，$h_K$大致随@fig:fcls-growth的增长而增长为$\sqrt{\lvert d_K\rvert}$。希尔伯特类域是T6的内容。

在Mathlib [@mathlib2026] 中，类数是`NumberField.classNumber`，而`NumberField.classNumber_eq_one_iff`说：它等于$1$当且仅当整数环是主理想环。@thm:fcls-finite的第一个结论是`NumberField.exists_ideal_in_class_of_norm_le`。有限性本身在那里用第二种方法证明，用的是`ClassGroup.fintypeOfAdmissibleOfFinite`。*可容许*（admissible）一词指的是@lem:fcls-hurwitz中的抽屉原理这一步，其表述同时涵盖数域和函数域。环$\mathcal{O}_{K,S}$是`Set.integer`，并且该库还证明它是一个局部化，也是Dedekind整环。我们在那里没有找到@thm:fcls-cubes的版本。

## 其他书籍

[@marcus2018] 首先用一个粗略的常数证明有限性，然后用闵可夫斯基界进一步证明，并设有许多关于类群的练习题。[@stewarttall2015] 通过手算求出二次域和环论域的类群。[@irelandrosen1990] 第12章使用带有胡尔维茨引理的证明方法，因此无需借助数的几何理论。[@cohen1993] 第5章和第6.5节给出了大判别式的算法。
