---
title: 李代数与 Hochschild 上同调
---

一个乘积的小改变可以立刻改变一个代数（@fig:lieh-opening）。对于其他代数，微小的改变毫无影响。上同调群能区分这些情况。

::: figure fig:lieh-opening {fig=a10-lieh-opening width=0.9}
$x^2 - t$的零点为$t = 0$，是二重根；对某些$t > 0$，有两个零点。代数$\mathbb{C}[x]/(x^2 - t)$对每个$t \neq 0$都是$\mathbb{C} \times \mathbb{C}$。
:::

本章研究李代数和结合代数的$\operatorname{Ext}$。在低阶情形，两种理论都计算不变量、导子和扩张。当第二个群为$0$时，根基分裂出来。

## 目标

学完本章后，你可以：

- 由李代数的恰维尔-艾伦伯格复形计算其上同调；
- 将$H^1$理解为导子，将$H^2$理解为阿贝尔扩张；
- 证明$\mathfrak{sl}_2$的怀特海德引理，并由此得到完全可约性。
- 由巴复形或由更小的解析计算上同调；
- 用$HH^2$分类一阶变形，并在$HH^3$中找出障碍；
- 计算多项式环的 Hochschild 同调：将其视为微分形式。

## 预备知识

你需要长正合序列（@thm:lexh-long-exact）、解析的比较（@thm:resl-comparison）、$\operatorname{Ext}$和$\operatorname{Tor}$（@def:exto-ext、@def:exto-tor），以及正则序列的Koszul复形（@thm:exto-koszul-regular）。从A6部分，使用张量代数和外代数（@def:talg-tensor-algebra、@thm:talg-exterior-basis）、半单环与极小理想（@cor:artw-closed、@thm:jrad-artinian-nilpotent）。最后一节是为阅读A9的读者准备的。
