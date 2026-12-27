---
title: 有限域在编码中的应用
---

读取二维码的程序会做字节的乘法，乘积仍是字节。字节的加法用一个异或完成。它是怎样做乘法的？又怎样做除法？对于由4个比特组成的16个块，圆图给出了答案（@fig:ffc-opening）。

::: figure fig:ffc-opening {fig=d5-ffc-opening width=0.8}
@ex:ffld-f16中$\mathbb{F}_{16}$的15个非零元素，写成生成元$\alpha$的各次幂。乘以$\alpha^k$使圆上的元素转动$k$步。弧线表示$\alpha^2 \cdot \alpha^4 = \alpha^6$和$\alpha^{10} \cdot \alpha^9 = \alpha^{19} = \alpha^4$。
:::

在圆上，乘积是指数之和，因此两个表格代替了乘法。本章收集了后续章节所需的所有有限域事实，以及一个用于处理有限域的程序包。

## 学习目标

学完本章后，你可以：

- 在有限域中，用对数表和Zech对数做乘法、除法和加法；
- 检验一个多项式是否为本原多项式，并统计本原多项式的个数；
- 利用模$n$的$q$的循环陪集，在$\mathbb{F}_q$上分解$x^n - 1$；
- 用迹表示$\mathbb{F}_{q^m}$上的每一个线性泛函。
- 在有限域上对一个词进行变换，并求其逆变换；
- 运行欧几里得算法，进行插值，并在有限域上求根。

## 预备知识

A5 中需要@sec:ffc-opening列出的事实、域迹（@def:fext-norm-trace，@prop:kumm-norm-product）和线性反馈移位寄存器（@def:ffld-lfsr）。A4 中需要$F[x]$中的除法（@thm:pring-division）、根与一次因式（@thm:pring-roots）以及欧几里得算法（@prop:ufd-euclid-gcd）。A2 中需要对偶基（@thm:dual-basis）和拉格朗日插值（@prop:dual-lagrange）。
