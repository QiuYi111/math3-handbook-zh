---
title: 链条件、长度与克鲁尔-施密特定理
---

群 $\mathbb{Z}/12$有六个子群，每一个从 $0$ 到 $\mathbb{Z}/12$ 的链，若无法再延长，则有三步（@fig:flen-opening）。这些步骤的大小为 $2$、$2$ 和 $3$，顺序不定。本章证明，对于满足两个链条件的每个模，无论链如何，其步数、长度以及简单因子均保持不变。然后我们利用长度将模分解为不能再分解的若干部分，并证明这些部分在同构意义下是唯一的。矩阵的若尔当标准形是这一结果的一个特例。

::: figure fig:flen-opening {fig=a6-flen-opening width=0.8}
$\mathbb{Z}/12$的子群，其中$(d)$是由$d$生成的子群。当一个子群是另一个子群的素数指数子群时，用一条线连接这两个子群，指数标在线上。强调色标出合成列$\mathbb{Z}/12 \supset (2) \supset (4) \supset 0$，其因子为$\mathbb{Z}/2$、$\mathbb{Z}/2$和$\mathbb{Z}/3$。
:::

## 目标

学完本章后，你可以：

- 检验模（左右两侧）是否满足升链条件和降链条件；
- 找出合成列并求模的长度，利用长度的可加性；
- 求有限长度模的自同态的菲廷分解；
- 检验一个环是否是局部环；
- 将有限长度的模写成不可分解模的直和，并利用这些直和项的唯一性。

## 先决条件

你需要诺特模和阿廷环（@thm:noeth-equivalent、@prop:noeth-module-extension），以及群的合成列（@thm:jh-schreier）。你还需要模的同构定理（@thm:modh-isomorphism-theorems）、自同态环及其幂等元（@thm:lmod-summands-idempotents）、普吕弗群（@prop:injf-prufer），以及主理想整环上的初等因子标准形（@thm:snf-elementary）。@sec:flen-krull-schmidt用到了@sec:proj-ideal的理想$I = (2, 1 + \sqrt{-5})$。
