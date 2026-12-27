---
title: 补充阅读
---

## 历史

兰兰于1958年[@morita1958]在一篇关于模范畴对偶性的论文中证明了@thm:mrt-morita、其逆命题以及@thm:mrt-center。@thm:mrt-matrix的结论更早出现。巴斯在1962年的讲义中给出了带有progenerator的形式[@bass1962]，并在其代数K-理论书籍中提出了@exr:mrt-bass1968这对双模[@bass1968，第二章]。盖伯尔[@gabriel1962]和米切尔[@mitchell1964]描述了与模范畴等价的阿贝尔范畴。

## 它去了哪里

A8 研究群代数和其他有限维代数上的模，在那里每个代数都可以用它的基本环代替。Gabriel 把箭图引入代数理论 [@gabriel1972]，并且由 Gabriel 的一个定理，代数闭域上的每个基本代数都是路径代数$kQ$的商。A10 使用同调代数中的等价：等价保持投射模、内射模和正合列，所以莫里塔等价的环有相同的整体维数。

在 Mathlib 中，@mathlib2026是`MoritaEquivalence R A B`的`R`-线性等价`ModuleCat A ≌ ModuleCat B`，而`ModuleCat.matrixEquivalence`是@thm:mrt-matrix的等价。生成元、满幂等元和@prop:mrt-brauer仍为待处理项目，且尚无关于基本环的定理。

## 其他书籍

@andersonfuller1992在第6章中讨论了米拉理论，涉及投影生成元、米拉定理和基本环。@lam1999在第7章中讨论了米拉理论，并提供了许多米拉不变性质的例子。
