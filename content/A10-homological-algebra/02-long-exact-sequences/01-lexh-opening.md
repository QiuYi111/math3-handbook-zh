---
title: 同调模 2 知道什么？
---

## 一个加起来不对的计数

一个自由阿贝尔群的复形 $C$ 的同调群为
$$ H_0(C) = \mathbb{Z}, \qquad H_1(C) = \mathbb{Z}/2, \qquad H_2(C) = 0 , $$ {#eq:lexh-opening}
其余的都是 $0$。设复形 $C/2C$ 的项为 $C_i/2C_i$。它的上同调是什么？

一个快速猜测将答案对 $2$取模。商式 $H_i(C)/2H_i(C)$在 $\mathbb{F}_2$上具有维度 $1, 1, 0$。这个猜测是错误的。取具有同调群 @eq:lexh-opening的最小复流形，
$$ C\colon \quad 0 \to \mathbb{Z} \xrightarrow{\ 2\ } \mathbb{Z} \xrightarrow{\ 0\ } \mathbb{Z} \to 0 $$ {#eq:lexh-plane}
在链度数$2, 1, 0$中，模$2$下两个映射都是$0$，因此$C/2C$的上同调维数为$1, 1, 1$。存在一个度数为$2$的类，而$C$中没有这样的类。@fig:lexh-opening展示了这两个结果。

::: figure fig:lexh-opening {fig=a10-lexh-opening width=0.95}
$C$与$C/2C$对于复形@eq:lexh-plane的上同调。群$\mathbb{Z}/2$在度$1$处对模$2$留下两个痕迹：一个在其自身度数，另一个是上方度数中的有色痕迹。
:::

## 班级的来源

设$e$为$C_2$的生成元。它的边界是$2$倍的$u$，即$C_1$的生成元。在$C/2C$中，元素$e$是一个循环，因为$2u = 0$。我们可以将$de$除以$2$：$u = de/2$是$C$的一个循环，其类是$H_1(C)$中阶为$2$的元素。

新类 $[e]$记住 $H_1(C)$的一个元素，其度数比自身低一。步骤是：将循环从 $C/2C$提升到 $C$，应用 $d$，除以 $2$，取类。这是短正合复形序列的蛇引理的配方。
$$ 0 \to C \xrightarrow{\ 2\ } C \to C/2C \to 0 . $$ {#eq:lexh-two}
A6 有模的复形的相应的长正合序列（@thm:exsq-long-exact），且@exr:exsq-mod-two将其应用于@eq:lexh-two。

## 三个问题

1. 在每一个阿贝尔范畴中，长正合序列是否存在？我们如何计算其连接态射？@sec:lexh-sequence对此作出了回答，@sec:lexh-bockstein为每一个$H(C/nC)$找到了$n$。
2. 连接态射从$C$的上同调指向$A[1]$的上同调。它背后是否存在复形的态射？一般情况下，不存在从$C$到的态射，但存在从锥（cone）到的态射，该锥与$C$准同构（@sec:lexh-cone和@sec:lexh-ses-cone）。
3. 在短正合序列中的三个复流形中，哪一个具有特殊性？在上同调中，都没有。@sec:lexh-rotation对此作了精确说明。

::: check chk:lexh-opening
1. 设$C$在链度$1$和$0$中等于$\mathbb{Z} \xrightarrow{3} \mathbb{Z}$。求$C$、$C/2C$和$C/3C$的上同调。
2. 对于复合体@eq:lexh-plane，计算$H_i(C)$的秩的交错和，以及$H_i(C/2C)$的维数的交错和。为什么它们必须相等？
:::
