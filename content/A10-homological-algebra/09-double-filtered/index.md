---
title: 双复合的谱序列和滤过复合的谱序列
---

双复形可以按列读，也可以按行读。这两种读法经过不同的页，最终到达相同的上同调（@fig:dbcx-opening）。

::: figure fig:dbcx-opening {fig=a10-dbcx-opening width=0.95}
一个双复形，以及第一步之后剩下的部分：先按列、后按行，与先按行、后按列。点表示一组基的元素，箭头连接一个元素与其像。总上同调的维数是$2$。
:::

本章构建带滤过复形的谱序列，并明确其各页内容，证明其在何种情况下可得到上同调。双复形可给出两种这样的谱序列。

## 目标

学完本章后，你可以：

- 将每个过滤复形写成商的形式，并在代表元上计算其微分；
- 说明滤过序列在什么条件下收敛，并用例子说明否则会出什么问题；
- 写出双复形的两个第2页，并通过阶梯法求出$d_2$。
- 通过比较两页内容来证明图示引理和平衡定理。
- 关联两个环上的$\operatorname{Tor}$和$\operatorname{Ext}$，并对一个元素取商来计算；
- 对不是主理想整环的环，使用 Künneth 谱序列。

## 预备知识

你需要第八章：页与它们的双次数（@def:spsq-spectral-sequence）、滤过复形的配对（@eq:spsq-filtered-couple）以及收敛（@def:spsq-convergence）。从第一章我们使用总复形及其符号（@def:chcx-total）。从第五章我们使用$\operatorname{Tor}$、$\operatorname{Ext}$及其平衡（@thm:exto-tor-balance、@thm:exto-ext-balance）。环与模属于A6。
