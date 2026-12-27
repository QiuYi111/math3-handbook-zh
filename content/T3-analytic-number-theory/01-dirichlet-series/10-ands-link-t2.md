---
title: 链接：数域
---

本节供T2的读者阅读。后面的章节不依赖本节。

## 理想代替整数 {#sec:ands-t2-link link=T2}

T2研究$K = \mathbb{Q}(i)$这样的数域。在这样的数域中，理想代替正整数；每个理想$\mathfrak a$都有一个范数$N\mathfrak a$，它是一个正整数。如果$a_n$是范数为$n$的理想个数，那么 Dedekind ζ 函数$\zeta_K(s) = \sum a_n n^{-s}$（@def:dzet-zeta）就是本章所说的狄利克雷级数。每个理想都能唯一分解为素理想之积，所以$\zeta_K$有欧拉乘积（@prop:dzet-euler）。

对于$\mathbb{Q}(i)$，每个理想都有一个生成元，最多相差四个单位。所以$a_n = \frac14 r_2(n)$，而@ex:ands-two-squares计数理想：范数不超过$x$的理想有$\frac\pi4 x + O(\sqrt x)$个。对于$x = 10^6$，我们得到$\frac14 (3\,141\,549 - 1) = 785\,387$，以及$\frac\pi4 x = 785\,398.2$。对于$\mathbb{Q}(\sqrt{-5})$，并非每个理想都只有一个生成元。这里$a_n = \sum_{d \mid n} \chi(d)$，其中函数$\chi$的周期为20。它在$1, 3, 7, 9$处为$1$，在$11, 13, 17, 19$处为$-1$，其余情况为0。用双曲线法可找出范数不超过$10^6$的1 404 984个理想。

由T2 有一般定理：在次数为$n$的域中（@thm:dzet-ideal-count），这个数是$h_K \kappa_K x + O(x^{1 - 1/n})$。对于$\mathbb{Q}(\sqrt{-5})$，类数为$h_K = 2$，且$\kappa_K = \frac{\pi}{\sqrt{20}}$。所以$10^6$处的主项是 1 404 963。系数$a_n$满足$\ge 0$，因此由@thm:ands-landau，该级数在$\zeta_K$的极点$s = 1$处达到其收敛横坐标。
