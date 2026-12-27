---
title: 补充阅读
---

## 历史沿革

1910年，黑林格（Hellinger）和托普利茨证明：定义在$\ell^2$上的对称算子是有界的[@hellingertoeplitz1910]。因此，量子力学中的算子虽然对称且无界，却不能处处有定义，定义域就成为算子的一部分。

同年，韦伊研究了带有奇点端点的方程$-(p u')' + q u = \lambda u$@weyl1910b。他发现了@lem:sadj-weyl-circles的嵌套圆，区分了极限点与极限圆两种情形，并将任意函数展开为这些解的线性组合；@exr:sadj-weyl-1910沿用了他的论证。他的工作比抽象理论早二十年，已经表明奇点端点只在极限圆情形下才需要边界条件。

冯·诺依曼于1930年建立了这一理论[@vonneumann1930]，为新生的量子力学奠定坚实基础。他定义了无界算子的伴随，并区分了对称算子与自伴算子（他称之为“超极大算子”）。他通过凯莱变换，把对称算子的研究化为等距算子的研究。缺陷指数，以及所有对称扩张与自伴扩张的描述（见@thm:sadj-extensions和@exr:sadj-von-neumann-1930），都出自他之手。带共轭的判据@thm:sadj-von-neumann-conjugation也可追溯到他的工作。斯通在其1932年的著作[@stone1932]中全面阐述了这个理论。

## 本卷内容安排

第四章通过@prop:sadj-cayley的凯莱变换证明无界自伴算子的谱定理。第五章说明自伴算子恰好是酉群的生成元。第六章对有下界的对称算子选取一种扩张，即弗里德里希斯扩张；对作用于$C_c^\infty(0, 1)$上的$-\frac{d^2}{dx^2}$，它就是狄利克雷条件。第七章把@exr:sadj-bounded-perturbation推广到 kato-雷利希定理。

## 其他书籍

文献[@reedsimon1972, 第 VIII.2 节]证明了基本判据，[@reedsimon1975, 第 X.1 节]讨论缺陷指数与冯·诺依曼扩张。[@schmudgen2012, 第 3 章]论述对称算子与自伴算子，第 13 章讨论借助凯莱变换的扩张，第 15 章讨论斯图姆-刘维尔算子与韦伊判别法，并给出我们因有两个奇点端点而略去的全部细节。[@teschl2014, 第 2 章]简要介绍自伴性与自伴扩张，第 9 章讨论一维薛定谔算子与韦伊判别法。

对势为$\frac{c}{x^2}$的@prop:sadj-inverse-square，由@prop:sadj-bounded-below可知端点$\infty$是极限点型。因此，由@cor:sadj-weyl-self-adjoint关于两个奇点端点的版本[@teschl2014, 第 9 章]，$C_c^\infty(0, \infty)$上的最小算子恰好当$c \ge \frac{3}{4}$时本质自伴。当$c = l(l + 1)$时，这正是$\mathbb{R}^3$中$-\Delta$在角动量为$l$的函数上的径向部分，此时只有$l = 0$需要条件，即@exr:sadj-punctured-laplacian所描述的条件。

Mathlib 中，带定义域的算子为 `LinearPMap`，记作 `E →ₗ.[𝕜] F`；稠定算子的伴随为 `LinearPMap.adjoint`，其定义域为 `LinearPMap.adjointDomain`[@mathlib2026]。由`LinearPMap.adjoint_isClosed`可知伴随是闭的。`IsSelfAdjoint A`表示 `A`与其伴随相等（`LinearPMap.isSelfAdjoint_def`），`IsSelfAdjoint.dense_domain`和`IsSelfAdjoint.isClosed`分别说明其定义域稠密、该算子闭。对称算子通过 `LinearPMap.IsFormalAdjoint` 引入。基本判据和冯·诺依曼扩张理论不在 Mathlib 中。
