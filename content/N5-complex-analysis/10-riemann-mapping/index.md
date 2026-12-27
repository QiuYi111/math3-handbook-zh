---
title: 正规族与黎曼映射定理
---

沿从$-1$到$0$的半径剪开单位圆盘。剩下的裂口圆盘看起来不像圆盘：它有一段边界被两侧同时触及。尽管如此，仍存在由平方根和少数几个莫比乌斯变换构成的双射全纯映射，把裂口圆盘映到圆盘上。@fig:rmt-opening展示了该映射如何移动极坐标网格。黎曼映射定理断言，除$\mathbb{C}$之外，每个单连通区域都如此。区域边界可以粗糙如分形，仍存在共形映射将其映到圆盘上。

::: figure fig:rmt-opening {fig=n5-rmt-opening width=1}
(a) 裂口圆盘$U = \mathbb{D} \setminus (-1, 0]$，以及圆$|w| = 0.25, 0.5, 0.75, 0.9$和十六条半径在$U$的黎曼映射$f$（满足$f(1/2) = 0$和$f'(1/2) > 0$）下的原像。(b) 带有上述圆和半径的圆盘。
:::

没有通用公式能给出这个映射，因此必须另寻途径来找到它。该证明寻找在某一点处导数最大的单射映射，将其映入单位圆盘。由于全纯函数的紧性定理（Montel定理关于正规族），最大值存在，该定理源自N3的Arzelà-Ascoli定理。本章首先构建具有局部一致收敛性的全纯函数空间，然后证明Montel定理和映射定理。最后讨论边界上的情况，介绍Koebe函数，以及对Koebe函数的迭代，用于计算该映射。

## 目标

学完本章后，你可以：

- 在开集的全纯函数上使用局部一致收敛的度量，并了解其完备性；
- 判断全纯函数族是否局部有界或正规，并应用蒙特尔定理；
- 陈述并证明黎曼映射定理以及归一化映射的唯一性；
- 证明区域单连通的常见条件彼此等价；
- 求半平面、带形、扇形和裂口区域的黎曼映射，并使用科贝函数；
- 用科贝迭代计算黎曼映射，并给出基点处导数的界。

## 预备知识

第九章：共形映射、映射$\varphi_a$、施瓦茨引理和圆盘的自同构（@def:conf-equivalent、@prop:conf-phi、@thm:conf-schwarz-lemma、@thm:conf-disc-automorphisms）。第七章：胡尔维茨定理及其对单射函数的推论（@thm:argp-hurwitz、@cor:argp-univalent-limits、@prop:argp-univalent-derivative）。第四章：局部一致收敛、魏尔斯特拉斯极限定理、柯西估计、柯西定理的一般形式和最大模原理（@def:cif-locally-uniform、@thm:cif-weierstrass、@thm:cif-estimates、@thm:cif-general-formula、@thm:cif-maximum-modulus）。第三章：单连通区域、其上的根和原函数（@def:cint-simply-connected、@cor:cint-log-simply-connected、@thm:cint-primitive-exists）。N3：完备度量空间和阿泽拉-阿斯科利定理（@def:cmpl-complete、@thm:asc-arzela-ascoli、@prop:asc-diagonal）。
