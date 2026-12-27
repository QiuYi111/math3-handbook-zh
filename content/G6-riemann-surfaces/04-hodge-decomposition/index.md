---
title: 调和形式与曲面上的霍奇分解
---

一个紧致黎曼面除了常数之外没有全纯函数，而目前还没有任何内容表明它存在一个亚纯函数。第一章和第二章中的曲面都带有函数，因为它们由方程或到$\mathbb{P}^1$的映射定义。由平面片拼接而成的曲面只有它的坐标图（@fig:hodg-opening）。本章证明每个紧致黎曼面都带有非常值亚纯函数。方法是像物理学中那样寻找能量最小的函数。这一寻找是在一个由$1$-形式构成的完备内积空间中进行的，其中能量最小值就是到某个闭子空间的距离。

::: figure fig:hodg-opening {fig=g6-hodg-opening width=0.62}
一个亏格为$2$的曲面：一条L形带，其相对两边标记相同字母，并通过平移粘合。这些曲线是某个函数$u$的等值线，该函数在点$p$以外区域是调和的，并在点$p$附近的行为类似于$\operatorname{Re}(1/z)$。它们穿过每条粘合边，并在对应边的匹配点继续延伸。没有公式能定义$u$。@thm:hodg-singularities证明了它的存在。
:::

第4.1节提出问题，第4.2节定义调和微分。第4.3节和第4.4节构建分析工具：正交投影与韦伊引理，后者将抽象完备空间中的元素转化为光滑微分。第4.5节证明了霍奇分解，并发现$\dim \Omega(X) = g$。第4.6节和第4.7节构造具有极点的微分以及函数。第4.8节将本章与N7相联系。

## 目标

学完本章后，你可以：

- 识别一个调和微分，并将其分解为全纯部分和反全纯部分；
- 在完备的内积空间中证明投影定理，并将其应用于$1$-形式。
- 用小圆盘上的平均值证明Weyl引理；
- 将光滑的$1$形式在紧致曲面上分解为调和部分加上$df$再加上$\star dg$，并求出某上同调类的调和形式；
- 构造二阶与三阶微分形式，以及具有至多$g + 1$阶极点的亚纯函数；
- 使用 Go 包求解离散狄利克雷问题，并计算离散调和形式的数量 `harmonic`。

## 先决条件

从第一章你需要了解黎曼面（@def:rsurf-riemann-surface）、亏格（@def:rsurf-genus）和亚纯函数（@def:rsurf-meromorphic）。从第三章你需要掌握$1$-形式的类型（@def:sdf-type）、算子$\partial$和$\bar\partial$（@def:sdf-dolbeault），以及全纯与亚纯微分（@def:sdf-holomorphic-differential、@def:sdf-meromorphic-differential）及其留数和周期（@def:sdf-residue、@def:sdf-period）。你还需要星算子（@def:sdf-star）以及具有紧支撑的$1$-形式的内积（@def:sdf-inner-product）。从G4你需要掌握斯托克斯定理（@thm:stk-stokes）、局部单位分解（@thm:pou-partition-exists、@prop:pou-cutoff）以及de Rham群（@def:drc-de-rham-group、@thm:drc-de-rham）。从N3你需要了解度量空间的完备化（@def:cmpl-completion），从N5你需要了解调和函数（@thm:harm-mean-value、@thm:harm-maximum、@thm:harm-dirichlet-disc）。不涉及测度论。
