---
title: 补充阅读
---

## 历史

赫尔维茨于1897年通过在群上积分构造了连续群的不变量，旋转群是主要例子[@hurwitz1897]。外尔将这类积分用于半单群的表示[@weyl1925]。哈尔为每个具有可数基的局部紧群构造了不变测度[@haar1933]。韦伊证明了对所有局部紧群，不变测度都存在且唯一[@weil1940]。

克罗夫顿研究了在平面上随机画出的直线[@crofton1868]。斯图尔特将随机正交矩阵表示为 Householder 反射的乘积[@stewart1980]。迪亚科尼斯和沙赫沙哈尼给出了一种算法，使用紧群的子群链[@diaconisshahshahani1987】。当$n$很大时，魏因加滕将随机矩阵元素乘积的平均值与独立正态随机数乘积的平均值作了比较[@weingarten1978]。柯林斯和希尼亚迪对随机酉矩阵元素的多项式给出了精确公式，对每个$n$都成立[@collinssniady2006]。

## 其他书籍

@knapp2023章和@lee2013章讨论了李群及流形上的积分。对于紧致群，参见@broeckertomdieck1985章第I节和@duistermaatkolk2000章第3节。

有些作者把我们这里的$\Delta_G$的逆称为模函数。Mathlib 在`MeasureTheory.Measure.modularCharacter`[@mathlib2026]中就是这样称呼的。它还有`MeasureTheory.Measure.haarMeasure`和`haarMeasure_unique`，以及在`Haar/Quotient.lean`中的商上的测度。

第6章将平均值用于$SU(2)$，第7章将平均值用于所有紧群。
