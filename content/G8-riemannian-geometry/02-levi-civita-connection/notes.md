---
title: 补充阅读
---

## 历史

克里斯托费尔于1869年提出问题：何时可通过变量变换把一个微分二次型变成另一个[@christoffel1869]。以他名字命名的符号就出现在那里。里奇以这些符号为基础建立了张量运算，并于1900年与他的学生莱维-奇维塔一起撰文阐述[@riccilevicivita1900]。

几何意义出现在1917年。莱维-奇维塔考虑欧几里得空间中的一个流形，沿曲线移动向量，使其导数始终垂直于该流形[@levicivita1917]。这就是@fig:lcc-opening中的图景。他证明结果只依赖于度量，并由绕小平行四边形的传输读出曲率。一年后，魏尔把传输当作首要对象，并问哪些传输与一个度量相容到差一个因子[@weyl1918]（@exr:lcc-weyl）。卡坦使用了活动标架和外微分形式（如@thm:lcc-cartan-first所示），以及有扭率的联络。约1950年，科祖尔用@def:lcc-connection中的两条规则给出了定义。安布罗斯和辛格于1953年证明了他们的和乐定理[@ambrosesinger1953]。

## 它去了哪里

第3章研究满足$D_t c' = 0$的曲线，第4章研究黎曼联络的曲率张量$R$。第5章沿曲线族用@eq:lcc-symmetry求导。第11章像@prop:lcc-biinvariant中那样，从李代数求对称空间的联络。G11由曲率构造特征类。C15用@thm:lcc-levi-civita通过@rem:lcc-nondegenerate处理非正定的度量。

## 其他书籍

[@lee2018，第4、5章]讲向量丛上的联络、传输和莱维-奇维塔联络。[@docarmo1992，第2章]是对切丛的简短阐述。[@kobayashinomizu1963，第2、3章]从主丛出发，完整证明了安布罗斯和辛格定理。比较各书时要注意符号和上下标：有的把$\Gamma$的第一个下标当作向量场的编号，有的把$R$的定义取相反的符号。

数学库中，向量丛上的联络是`CovariantDerivative`，具有局部条件`IsCovariantDerivativeOn`[@mathlib2026]。两个联络之差是张量`CovariantDerivative.difference`，如@prop:lcc-affine所示。它具有`CovariantDerivative.torsion`，其勒维-齐维塔联络为`CovariantDerivative.leviCivitaConnection`。它的唯一性为`CovariantDerivative.IsLeviCivitaConnection.uniqueness`。数学库中目前还没有联络的平行传递，也没有联络的曲率。
