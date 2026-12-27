---
title: 暴露鞅与有界差分不等式
---

画一个随机图$G(n, p)$，取$p = n^{-0.9}$，用尽可能少的颜色给它着色。当$n = 400$时，平均度小于2，每个样本都需要2种或3种颜色。当$n$增大时，色数取多少个值？P3 证明了它始终在均值附近$\sqrt{n}$的范围内，这在这里说明不了什么。本章证明它以高概率取四个值之一。

::: figure fig:expo-opening {fig=d4-expo-opening width=1}
$G(n, n^{-0.9})$的色数$\chi$的分布规律，取$n = 50, 100, 200, 400$，每个$n$基于 1000 个样本（种子 7）。每个样本的色数分别是$\chi = 2$或$\chi = 3$。色数为$\chi = 3$的比例依次是 0.629、0.892、0.992 和 1.000。
:::

这个工具是一个鞅，它一次揭示图的一条边或一个顶点。当函数在改变一条边或一个顶点时变化很小，这些步骤就有界。Azuma 和霍夫丁不等式于是给出形式为$e^{-c t^2}$的尾部概率。

## 目标

学完本章后，你可以：

- 构建关于$G(n, p)$的函数的边暴露鞅和顶点暴露鞅，并对其步骤进行界估计；
- 证明差分有界不等式，并将其应用于随机图的函数。
- 证明当$\alpha > 5/6$时，兰兰可以证明$G(n, n^{-\alpha})$的色数以高概率取四个值之一；
- 估计$G(n, 1/2)$的独立数以及立方体中大集合的邻域；
- 证明有限乘积空间上的塔拉格兰德不等式，并将其应用于可验证函数。
- 证明随机排列的最长递增子序列位于其中位数附近$O(n^{1/4})$的范围内。

## 先决条件

来自P1：条件期望（@def:conditional-expectation），独立随机变量（@def:independent-random-variables），中位数与马尔可夫不等式（@thm:markov-inequality）。也来自P1：并集上界（@thm:union-bound），赫夫丁引理（@lem:lln-hoeffding-lemma）和赫夫丁不等式（@thm:hoeffding）。来自P3：滤子（@def:mart-filtration），鞅（@def:mart-martingale），@prop:mart-examples的多布鞅以及阿祖马-赫夫丁不等式（@prop:mart-azuma）。来自N3：汉明距离（@def:ms-hamming-distance）。来自N6：乘积测度（@def:fub-product-measure）和霍尔德不等式（@thm:lsp-holder）。来自D1：色数（@def:chromatic-number），独立集与团（@def:col-clique-independent），最长递增子序列，@thm:erdos-szekeres和@alg:patience-sorting。来自第三章：@thm:smm-clique-two-point。来自第四章：二项随机图（@def:gnp-model）。
