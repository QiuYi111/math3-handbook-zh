---
title: 浸入、h-原理和球面翻转
---

把球的外表面涂成红色，内表面涂成蓝色。现在让球在空间中运动。它可以穿过自身，但必须保持光滑，不能出现折痕或尖点。你能把蓝色的一面翻到外面吗？平面的圆做不到，一个整数的简短证明就能说清。球却可以做到，但最初的尝试都会失败。@fig:hpri-opening显示了让两半相互穿过之后剩下的是什么。

::: figure fig:hpri-opening {fig=g9-hpri-opening width=1.0}
两次失败的尝试。(a) 把圆的上下两部分相互推穿。结果剩下两个小圈，它们必须先缩成点，曲线才能变回圆。(b) 把球的两半相互推穿后剖开。红面此时在内，但有一条窄带绕赤道一整圈。
:::

第一个证明来自一个一般性定理，而非来自图像。该定理指出：浸入到高维流形中的映射是灵活的：如果导数的线性代数中没有障碍，那么实际上也不存在障碍。本章通过褶皱法证明该定理。微小而快速的波能使表面获得我们想要的坡度，且它们不会使任何点移动太远。最后我们还写出一个球面翻转的公式，并编写程序验证该翻转过程没有折痕。

## 学习目标

学完本章后，你能够：

- 计算闭合曲线的转向数，并判断平面上的两条曲线是否正则同伦；
- 把关于一阶导数的条件描述成一个关系，并区分形式解与解；
- 在开集中找到一条具有给定起点和给定平均值的闭合光滑曲线；
- 沿一个方向对一个映射进行波纹处理，并估计该映射及其导数的变化范围；
- 判断一个关系是否充分，并证明开充分关系的 h-原理；
- 用单射丛映射对浸入进行分类，并证明球面可以翻转过来；
- 列举其他灵活的问题，以及一个不灵活的问题；
- 用区间算术证明一族映射没有折痕。

## 预备知识

学 G4 需要：浸入（immersions）和淹没（submersions）（@def:sie-immersion、@def:sie-submersion）、光滑同伦（smooth homotopies）（@def:pou-smooth-homotopy）、单位分解（partitions of unity）（@thm:pou-partition-exists）以及向量丛映射。学 G5 需要：路径到实直线的提升（@prop:fgrp-path-lifting）、闭路的度数（@def:fgrp-loop-degree）和覆叠映射。学第 1 章需要：集合$\mathbb{R}^K$中的闭嵌入（@thm:msrd-whitney）。学第 2 章需要：射流（jets）（@def:trnv-jet）和用光滑映射逼近连续映射（@thm:trnv-whitney-approximation）。第 3 至 8 章用不到这些内容。

如果你自行阅读，请按顺序阅读@sec:hpri-opening到@sec:hpri-immersions：它们是核心路径。第一次阅读时，你可以接受@lem:hpri-loop以及@thm:hpri-ample的全局部分证明，并在看过@sec:hpri-immersions中的反转后返回再看它们。@sec:hpri-flexible和@sec:hpri-computing可以暂时搁置，它们彼此不依赖。
