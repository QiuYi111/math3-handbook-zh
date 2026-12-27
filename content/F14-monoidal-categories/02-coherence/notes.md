---
title: 补充阅读
---

## 历史

斯塔谢夫（Stasheff）研究了乘积在路径意义下满足结合律的空间，以及更强的、只在路径之间的路径意义下满足结合律的空间。1963年，他描述了所有括号化方式构成的多面体@stasheff1963。同年，麦克莱恩通过重写词证明了相干定理@maclane1963natural。他的公理列表比今天的要长，第一章介绍了凯利如何把它缩短。

爱泼斯坦（Epstein）于1966年证明了关于函子的相干定理@epstein1966b。Joyal 和 Street 用模自函子对@thm:mlch-strictification的证明，见他们关于辫子范畴的论文@joyalstreet1993，以及 Etingof、Gelaki、Nikshych 和 Ostrik 的书@etingof2015第2章。我们依照该书完成了这四个步骤。

## 后文安排

从现在起，本卷依照@sec:mlch-coherence的约定，书写张量积时省略括号。第三章用弦图表示态射。图中既不画括号也不画单位元，这样做是安全的，因为有@thm:mlch-coherence。第五章在形式态射中加入交换映射，此后单凭普通词已不能判断两个态射是否相等。

@prop:mlch-skeletal是分类工作的起点：把所有同构对象都视为相等之后，结合子所剩下的部分就是上循环$\omega$。

## Mathlib（玛斯利布）

自由单子范畴是 Mathlib 中的 `FreeMonoidalCategory C` [@mathlib2026]，对应字母类型`C`。把@prop:mlch-free中的函子$\operatorname{ev}_X$记为`FreeMonoidalCategory.project`。至多存在一个形式态射的定理是实例`FreeMonoidalCategory.subsingleton_hom`。它由`FreeMonoidalCategory.fullNormalizeIso`推出，后者是词与其标准形式之间的同构。那里的标准形式把括号放在左边，并以单位元开头，如@eq:mlch-normalize所示。该文件说明，这个证明参考了 Beylin 和 Dybjer 1996 年的一篇论文，他们是用证明助手写的。

所用的策略有`monoidal`、`monoidal_nf`和`monoidal_coherence`。函子范畴上的单子结构$\mathcal{C} \to \mathcal{C}$是`endofunctorMonoidalCategory`。我们在 Mathlib 中没有找到范畴$\mathcal{E}(\mathcal{C})$、严格化定理或伊塞尔（Isbell）的例子。

## 其他书籍

[@maclane1998第VII章] 包含通过重写给出的证明和伊塞尔（Isbell）的例子。[@etingof2015第2章] 借助棱柱图，由严格化推出相干定理。同一章还用到以更大群构造的严格范畴，处理带次数的、维数为$1$的空间，其中还有上链。
