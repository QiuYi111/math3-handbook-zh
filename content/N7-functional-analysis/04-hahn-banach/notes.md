---
title: 补充阅读
---

## 历史

兰兰于1927年证明了实赋范空间中具有相同范数的扩张定理@hahn1927。他提出的问题是：当一个线性方程组$f(x_i) = c_i$存在范数有界的解$f$，如同@exr:hahn-moments-1927所示时，情况如何？兰兰分步进行扩展，如@prop:hahn-one-step所示，并对整个空间使用超限归纳法。

斯坦纳·巴拿赫于1929年再次发现该定理，并将范数替换为次线性泛函@banach1929。这即是@thm:hahn-dominated。该系列论文的第二篇阐述了巴拿赫空间对偶及线性方程的推论@banach1929b。巴拿赫1932年的著作将该定理置于理论的基础位置，并在此基础上构建了第4.7节的巴拿赫极限@banach1932。巴拿赫早在1923年就曾使用过类似的论证，用于构造直线上的不变测度，如@exr:hahn-invariant-mean-1923@banach1923所示。

斯坦瓦夫·马祖尔于1933年给出了几何形式[@mazur1933]。他利用闵可夫斯基函数，将包含一个内点的凸集与外部一点分开，方法如第4.5节和第4.6节所述。霍华德·F·博亨布卢斯特与安德烈·索博茨基于1938年证明了复数形式，通过从实部到函数@thm:hahn-complex的步骤实现[@bohnenblustsobczyk1938]。

## 它去了哪里

第五章利用@thm:hahn-norming的范数泛函证明了弱有界集是有界的。第六章求出了空间$L^p$的对偶空间。它证明了$L^\infty[0, 1]$的对偶空间大于$L^1[0, 1]$，这是通过一个由Banach极限构造的泛函实现的，并研究了反射空间，其中典范嵌入$J$是满射的。第七章在第7.3节中证明了闭凸集是弱闭的，使用了@cor:hahn-closed-convex。第7.7节用@thm:hahn-separation-strict证明了Krein-Milman定理。

## 其他书籍

[@folland1999, 第5.2节] 证明了Hahn-Banach定理的分析形式、复数形式以及第4.3节的推论。[@brezis2011, 第1章] 证明了分析形式、第4.6节中凸集的范数形式的两种几何形式，以及嵌入到双对偶空间的结果。

在 Mathlib [@mathlib2026] 中，@thm:hahn-dominated 等于 `exists_extension_of_le_sublinear`，且 @thm:hahn-norming 的同范数扩张是 `exists_extension_norm_eq`。范数化函数是 `exists_dual_vector`，如 @exr:hahn-lean 所示。范数空间的对偶是 `StrongDual 𝕜 E`。集合的闵可夫斯基函数是 `gauge`。分离定理分别是 `geometric_hahn_banach_open`（@thm:hahn-separation-open）、`geometric_hahn_banach_closed_compact`（@thm:hahn-separation-strict）和 `geometric_hahn_banach_point_closed`（@cor:hahn-closed-convex）。带 @prop:hahn-bidual-isometry 的自然嵌入到二重对偶空间中是 `NormedSpace.inclusionInDoubleDualLi`。
