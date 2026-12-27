---
title: 链接：算法中的运行时间
---

> 本节为节选，部分内容未收录。

D12 以算法在模型机器上的运行时间来衡量算法。本节把本章的方法放到 D12 的尺度上；后面的章节不使用 D12。

## 多项式时间、次指数时间和指数时间 {#sec:eccr-link-running-time link=D12}

D12 用字 RAM 计算程序的步数（@def:amz-word-ram），每个字存放$w$位的整数。最坏情况代价$T(n)$是规模为$n$的输入中最大的步数（@def:amz-worst-case）。若存在常数$k$使$T(n) = O(n^k)$，则该方法在多项式时间内运行（@def:npc-class-p）。

对于算术运算，输入规模是比特数，不是数值本身。整数$n$的规模为$\ell = \log_2 n$。试除到$\sqrt{n}$大约需要$2^{\ell/2}$步，这在$\ell$中是指数级的。当$w$固定时，模$n$加法需要$O(\ell)$个字步。用竖式乘法需要$O(\ell^2)$，Karatsuba 方法需要$\Theta(\ell^{\log_2 3})$（@thm:dac-karatsuba，Karatsuba 算法）。用欧几里得算法求逆需要$O(\ell^2)$。因此，在$\mathbb{F}_p$上的曲线上做一次群运算的代价为$O(\ell^2)$，而加倍-相加法在$O(\ell^3)$步内计算$nP$：这是多项式时间。

@eq:eccr-subexp的函数$L_x[\alpha, c]$在两端的值之间过渡。当$\alpha = 0$时，它是$(\ln x)^c$，是$\ell$的多项式。当$\alpha = 1$时，它是$x^c = 2^{c\ell}$，在$\ell$中是指数级的。满足$0 < \alpha < 1$的方法称为次指数方法。该表把本章的方法放在这个尺度上，写成群阶$n$或所找到的因子$p$的函数。

















::: check chk:eccr-link-d12
1. 证明$L_x[1/2, c]$比$\ln x$的任何幂增长都快，并且对于每个$\epsilon > 0$，都比$x^\epsilon$增长得慢。

:::
