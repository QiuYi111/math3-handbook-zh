---
title: 补充阅读
---

## 历史

狄利克雷在1837年关于等差数列中素数的论文中引入了模$q$的特征和函数$L(s, \chi)$[@dirichlet1837]。他把它们用于实$s > 1$的情形。和式$g(\chi_{p^*})$更早：高斯在《算术研究》[@gauss1801]中已给出该和的平方，并于1811年发表了符号的证明[@gauss1811]。对@thm:anch-quadratic-gauss的证明沿用狄利克雷的方法，但用傅里叶级数代替了高斯的多项式[@davenport2000, 第2章]。

赫尔维茨于1882年研究了实特征的$L(s, \chi)$，并证明了函数方程，相关的函数如今以他的名字命名[@hurwitz1882]。波利亚于1918年对$q$较大的本原特征证明了这个不等式[@polya1918]。维诺格拉多夫同年独立发现了它。舒尔的初等证明紧接在波利亚的论文之后印出，对每个本原特征给出了常数$1$[@schur1918]（@exr:anch-schur）。达文波特与海布隆于1936年证明，没有欧拉乘积的函数方程并不能使零点远离$\sigma > 1$[@davenportheilbronn1936]。@exr:anch-off-line就有这样一个函数。

## 它去了哪里

第5章证明$L(1, \chi) \neq 0$和狄利克雷定理。第6章利用@prop:anch-near-one和@cor:anch-log-derivative找出一个无零点区域，实特征可能有一个例外。第7章计算$L(s, \chi)$的零点个数，并把$\psi(x, \chi)$写成零点上的和。第8章对所有$D$给出$L(1, \chi_D)$的下界。第10章在大筛法中同时使用所有本原特征的高斯和。

## 其他书籍

达文波特的书以短节形式涵盖了本章全部内容[@davenport2000, 第1、2、4、5、9、12和23章]。蒙哥马利和沃恩给出了更多细节和大量习题[@montgomeryvaughan2007, 第4、9和10章]。伊万内茨和科瓦尔斯基把特征和高斯和作为更大理论的一部分来论述[@iwanieckowalski2004, 第3至5章]。

Mathlib 包含本章的大部分内容[@mathlib2026]。正交关系见`DirichletCharacter.sum_characters_eq_zero`和`DirichletCharacter.sum_char_inv_mul_char_eq`。@thm:anch-primitive的本原特征是`DirichletCharacter.primitiveCharacter`。规则@eq:anch-gauss-shift是`gaussSum_mulShift_of_isPrimitive`。函数方程是`DirichletCharacter.IsPrimitive.completedLFunction_one_sub`，`DirichletCharacter.LFunction_apply_one_ne_zero`则是第5章的定理。本章的 Lean 模块为`Math3/T3/Ch04Characters.lean`。
