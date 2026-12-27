---
title: 补充阅读
---

## 历史

大约在1860年，几何学家已经知道平面的一种变换：它在大多数点上一一对应，并把直线映成经过三个定点的二次曲线。@prop:mrat-cremona的映射$\kappa$是标准例子。从两位更早的作者的工作来看，似乎没有比这更一般的变换了。1863年，路易吉·克雷莫纳指出，这类映射的复合仍在大多数点上一一对应，并把直线映成更高次的曲线[@cremona1863]。他找到了次数与这些曲线的公共点个数之间的两个方程。现在，平面上到自身的一切双有理映射都以他的名字命名。

朱塞佩·韦罗内塞用投影和截面描述了任意维空间的几何。他的论文发表在发行于1881年的《数学年刊》第19卷上，通常引用为1882年[@veronese1882]。把$\mathbb{P}^5$中的点看作圆锥曲线的曲面以他的名字命名。科拉多·塞格雷在1891年研究了这样的簇：它的点代表两个射影空间中各取一个点所成的点对[@segre1891]。雅各布·吕罗特在1876年证明了我们将在@cor:mrat-luroth中用到的定理[@luroth1876]。长期以来，人们不知道$\mathbb{C}$上维数为$3$的单有理簇是否都是有理的。赫伯特·克莱门斯和菲利普·格里菲斯在1972年对光滑三次曲面给出了否定的答案[@clemensgriffiths1972]。

## 后续内容

第4章定义簇的维数。它是函数域的超越次数，所以双有理等价的簇维数相同。这一章还计算了支配态射下点的原像的维数。第8章对一切光滑曲线证明@exr:mrat-curve-extend的结论，并研究这些曲线上有理函数的零点和极点。第9章把一个点换成经过它的直线，并把克雷莫纳变换分解为这种步骤。第12章用正则函数描述簇，而不再借助周围的空间。

T4 椭圆曲线利用曲线上的有理点证明：$y^2 = x^3 - x$在$\mathbb{Q}$上没有参数化（@thm:cubc-not-rational）。它还表明，这类曲线上的点构成一个群。

在 Mathlib [@mathlib2026] 中，本章的映射对概形也有定义，而概形是簇的推广。有理映射是`AlgebraicGeometry.Scheme.RationalMap`，它的定义域是`AlgebraicGeometry.Scheme.RationalMap.domain`。函数域是`AlgebraicGeometry.Scheme.functionField`。@thm:mrat-function-fields背后的定理是`AlgebraicGeometry.Scheme.RationalMap.equivFunctionField`：从$X$到$Y$的有理映射，等同于从$X$的函数域的谱到$Y$的映射。文件`Mathlib/AlgebraicGeometry/ProjectiveSpectrum/Proper.lean`证明了：射影谱在其次数为$0$的部分的谱上是适当的。这是@thm:mrat-complete的一般形式。

## 其他书籍

沙法列维奇在第一章第3至第5节讨论相同的主题，也证明了@thm:mrat-complete[@shafarevich2013]。哈里斯给出了许多例子：第2讲有韦罗内塞映射和塞格映射，第3讲有投影，第7讲有有理映射[@harris1992]。里德的书中第2节包含@prop:mrat-cubic-not-rational的下降，第4节和第5节讨论函数与双有理映射[@reid1988]。芒福德的第一章用函数环定义簇，并用后来发展成概形的语言证明了完备性[@mumford1999]。
