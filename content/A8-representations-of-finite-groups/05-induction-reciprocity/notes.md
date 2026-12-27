---
title: 补充阅读
---

## 历史

弗罗贝尼乌斯于1898年通过公式@def:indr-induced-character定义了诱导特征标，并在同一篇论文中证明了互反律@thm:indr-frobenius-reciprocity[@frobenius1898]。伯恩赛德1911年的著作用置换特征标研究二重传递群[@burnside1911]。阿廷于1931年证明了@thm:indr-artin，并用它把每个L-级数的幂写成线性特征标的L-级数的整数次幂的乘积[@artin1931b]。布劳尔于1947年证明了@thm:indr-brauer，并推出这些L-级数在整个复平面上是亚纯的[@brauer1947]。

## 在书中的位置

第六章用双陪集计算$\operatorname{Res}\operatorname{Ind}\psi$，这就是麦克基理论，并给出$\operatorname{Ind}\psi$不可约的判别法。第七章用诱导特征标证明弗罗贝尼乌斯定理，该定理涉及这样的群：它有一个子群，与它的每个其他共轭子群只在单位元处相交。第八章用从较小对称群的乘积诱导而来的置换特征标，构造对称群的特征标。

在 Mathlib [@mathlib2026] 中，诱导表示是`Representation.ind`，伴随函子为`Rep.indFunctor`，限制函子为`Rep.resFunctor`。定理@thm:indr-frobenius-reciprocity的模范作用是`Rep.indResHomEquiv`和`Rep.indResAdjunction`。第5.7节的函数模型是余诱导，`Rep.indCoindIso`和`Rep.coindResAdjunction`给出第二个伴随。多重传递性对应`MulAction.IsMultiplyPretransitive`，张量积的特征标由`Representation.char_tensor`给出。@thm:indr-induced-character、@thm:indr-doubly-transitive、@thm:indr-artin和@thm:indr-brauer尚未收入 Mathlib。

## 其他书籍

[@serre1977，第7、9和10章]完整证明了诱导特征标的公式、互反律和两个诱导定理。[@fultonharris1991，第3讲]通过大量小例子讲解表示的诱导。[@jamesliebeck2001，第20、21和29章]细致地计算诱导特征标，并用它们构造表格。[@isaacs1976，第5和8章]用更一般的系数讨论诱导、置换特征标和布劳尔定理。
