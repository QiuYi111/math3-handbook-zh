---
title: 补充阅读
---

## 历史

杨格在他1900年以后关于代换分析的论文中，将这些数字$1, \dots, n$放入图表中[@young1901]。弗罗贝尼乌斯在同一年计算了特征标[@frobenius1900]。斯佩希特于1935年构建了模$S^\lambda$，作为多项式的空间[@specht1935]。多项式表格是詹姆斯给出的它们的形式[@james1978]。加尼尔于1950年发现了以他名字命名的关系[@garnir1950]。詹姆斯证明了子模定理，并在他的讲义中写出了任意域上的理论[@james1978]。弗雷姆、罗宾逊和特拉尔于1954年发现了钩长公式[@frame1954]，格林、尼恩赫伊斯和威尔夫于1979年通过钩走法给出了证明[@greenenijenhuiswilf1979】。穆尔纳汉[@murnaghan1937]和纳卡亚马[@nakayama1940]发现了@sec:ytab-mn的规则。维尔希克和克罗夫[@vershik1977]，以及洛根和谢普[@logan1977]，发现了链接部分的极限形状。奥库尼科夫和维尔希克从@exr:ytab-jucys-murphy的朱西-墨菲元素重构了该理论[@okounkovvershik1996]。

## 后续内容

第十章利用@cor:ytab-rational的有理矩阵，证明每个$\chi^\lambda$的弗罗贝尼乌斯-舒尔指示标都是$1$，从而把平方为$1$的置换个数计为$\sum_\lambda f^\lambda$。第十一章研究特征$p$整除$|G|$的域上的表示，其中包括$S_3$和$S_4$的表示；在那里，@sec:ytab-submodule的证明如同在@exr:ytab-submodule-field中一样失效。科斯特卡数和特征标$\chi^\lambda$在D6中作为舒尔函数的系数再次出现，而$\mathrm{GL}_n$在A11中的表示由同样的图示索引。

在 Mathlib [@mathlib2026] 中，图示是 `YoungDiagram`，共轭是 `YoungDiagram.transpose`，@exr:ytab-lean-transpose 的引理是 `YoungDiagram.transpose_transpose`。@def:ytab-kostka 的填充是 `SemistandardYoungTableau`。标准杨表、斯佩希特模、钩长公式和穆尔纳汉-纳卡亚马规则尚未收入 Mathlib。

## 其他书籍

[@sagan2001, 第2章] 用多项式表格构造斯佩希特模。它证明了子模定理、标准基、分支规则和杨格规则。[@sagan2001, 第3章] 证明了钩长公式和罗宾逊-申斯特德对应。[@james1978] 在任意域上讨论相同的对象。[@fultonharris1991, 第4讲] 在群代数中运用杨对称化子，并从弗罗贝尼乌斯的公式推出钩长公式。
