---
title: 滤子、超滤子、俱乐部与福多引理
---

设$f$把每个非零的可数极限序数$\alpha$映射到一个序数$f(\alpha) < \alpha$。每个值都小于它的自变量，因此$f$把极限序数向下压。福多引理说明，$f$不能把它们分散得太开：某个单一值$\gamma$，在具有确切含义的“大”集合被取到了。图@fig:club-opening展示了这一情形。本章使“大集合”一词具有确切含义，并证明福多引理。

::: figure fig:club-opening {fig=f3-club-opening width=0.9}
极限序数上的回归函数。在每个极限序数$\alpha$上方，有一条箭头从对角线向下指向高度$f(\alpha) < \alpha$。福多引理说明，某个值$\gamma$——此处以颜色表示——其原像集是平稳集。
:::

大集合组成的族称为滤子。前三节研究任意集合上的滤子：主滤子、余有限集以及超滤子，后者对每个集合判定它是否为大。超滤子由佐恩引理保证存在。它们给出有界序列的极限，并简短地证明了关于二元组的拉姆齐定理。最后几节在正则不可数基数$\kappa$（例如$\omega_1$）上进行研究。在那里，闭无界集（即俱乐部）生成一个滤子。与每个俱乐部相交的集合是平稳集，福多引理是关于它们的定理。乌拉姆定理结束本章：$\omega_1$上的超滤子不可能既非主又对可数交封闭。

## 目标

学完本章后，你可以：

- 判断一个集合族是滤子、理想还是超滤子，并用@alg:club-filters和@alg:club-ultrafilters列出有限集上的滤子；
- 证明：每个有限集上的超滤子都是主超滤子，且每个滤子都可以扩展为一个超滤子。
- 取有界序列沿超滤子的极限，并利用非主超滤子证明关于二元组的拉姆齐定理；
- 证明：在正则不可数基数$\kappa$中，少于$\kappa$个俱乐部相交仍是一个俱乐部，并且$\kappa$个俱乐部的对角交集是俱乐部；
- 辨别平稳集与俱乐部，并证明福多引理；
- 用乌拉姆矩阵证明乌拉姆定理；
- 查阅 Mathlib 中的名称`Filter`、`Ultrafilter`、`IsClub`、`IsStationary`和`exists_isStationary_preimage_singleton`。

## 预备知识

你需要 F1 第10章（@def:finite-set、@def:countable）中的有限集与可数集。你需要第3章（@def:wo-ordinal、@def:wo-limit、@prop:wo-sup）中的序数、极限序数与上确界，第4章（@def:tfr-normal、@thm:tfr-fixed-point）中的正规函数，以及第6章（@def:crd-aleph）中的阿列夫数。你需要第7章（@thm:cho-zorn、@prop:cho-countable-union）中的佐恩引理与可数并，以及第8章（@def:cof-cofinality、@def:cof-regular、@thm:cof-successor-regular）中的共尾性与正则基数。
