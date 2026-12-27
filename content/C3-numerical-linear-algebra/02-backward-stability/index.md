---
title: 浮点运算与后向稳定性
---

接近$10^8$的四个数的方差为 30。一个公式在双精度下算得 30，另一个算得$29.33$；把数据向$10^9$平移后，第二个公式会给出负的方差。两个公式在精确算术中都是正确的。差别在于各自的舍入误差，以及这些误差与数据相遇的方式。本章提供一些工具，让你在程序运行之前就能分辨这类算法。

主要工具是后向误差分析。它不逐项向前追踪每一次舍入误差，而是反过来问：计算出的结果对哪组数据是精确的？如果这组数据与给定数据很接近，算法就是后向稳定的；这时前向误差至多是第一章中条件数的倍数乘以（后向误差）的积，如@fig:bks-backward-forward所示。本章用这种方法为内积、矩阵乘积和三角方程组推导了误差界。本章用范数度和分量度这两种度量，求$Ax = b$的近似解的后向误差。随后转向现代硬件的格式：半精度、bfloat16、随机舍入和混合精度。

::: figure fig:bks-backward-forward {fig=c3-bks-backward-forward width=0.9}
数据为$x$，结果为$y = f(x)$。算法把$x$变为$\hat{y}$。若对某个很小的$\Delta x$，有$\hat{y} = f(x + \Delta x)$，则算法是后向稳定的，前向误差$\lVert \hat{y} - y \rVert$至多约为条件数乘以后向误差。
:::

程序位于`examples/C3/fpa/`，每幅图均由位于`figs/C3/`的程序绘制，该程序会检验其数值。

## 目标

学完本章后，你可以：

- 解释为什么同一个量的两个公式在许多位数上可能不同，并使用 Welford 的方差更新公式；
- 给出 $u$，双精度、单精度、半精度和 bfloat16 的范围以及最小正常数，手动将一个数舍入到指定格式；
- 证明并应用$\gamma_n$的规则；
- 为任意求和顺序下的内积，以及矩阵乘积的逐元素误差，给出界；
- 定义前向稳定性、后向稳定性与混合稳定性，并从后向误差界导出前向误差界。
- 证明外积是前向稳定的，但不是后向稳定的。
- 计算$Ax = b$的近似解的范数后向误差和分量后向误差，并证明 Rigal–Gaches 公式和 Oettli–Prager 公式；
- 用分量条件数给出代入法的前向误差界；
- 计算运算过程中的运行误差界，给出阶为$\sqrt n \, u$的概率误差界，并解释停滞现象和随机舍入。

## 先决条件

从C1部分你需要浮点数（@def:flp-system）、单位舍入误差（@def:flp-unit-roundoff）、标准模型（@def:flp-standard-model）、递归求和与成对求和的误差（@thm:flp-recursive-sum、@prop:flp-pairwise）、前向误差和后向误差（@def:flp-forward-backward），以及相对条件数（@def:flp-condition-number）。你还需要三角方程组求解的误差（@thm:dls-triangular-backward）和迭代改进（@def:dls-refinement）。从A2部分你需要$\gamma_n$（@lem:nla-gamma）、内积的误差（@prop:nla-dot）、后向稳定算法的定义（@def:nla-backward-stable）以及斯特拉森恒等式（@prop:tp-strassen）。从第一章你需要对偶向量（@def:cond-dual-norm）、秩一矩阵的范数（@lem:cond-rank-one）、扰动定理（@thm:cond-perturbation）以及分量条件数（@def:cond-skeel）。
