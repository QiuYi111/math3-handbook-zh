---
title: 一致收敛，赋范空间和 C(K)
---

N1 研究了实函数的一致收敛，第1章把它转化为空间$B(X)$中的收敛，这个空间是带有一致距离的有界函数空间。本章进一步推进这一观点。函数序列变成了一个空间中点的序列，关于函数的问题变成了关于这个空间的问题。在@fig:nsp-opening中，$f_n$的图像进入$f$的图像周围的一条带，点$f_n$进入点$f$周围的一个球。

::: figure fig:nsp-opening {fig=n3-nsp-opening width=1}
一致收敛的两种看法。左图：函数$f_4$和$f_8$的图像位于以$f$的图像为中心、半宽为$\varepsilon$的带内。右图：这些函数是空间$C[0, 1]$中的点，满足$n \ge 4$的点$f_n$位于以$f$为中心、半径为$\varepsilon$的球内。
:::

前几章的函数空间和序列空间不只是度量空间。它们还是向量空间，其距离来自“长度”，即范数，而范数对加法和数乘有良好的性质。这样的空间称为赋范空间；完备的赋范空间称为巴拿赫空间。紧度量空间上连续函数的空间$C(K)$是巴拿赫空间，$\ell^1$、$\ell^2$和$\ell^\infty$也是。

完备性给出了级数的判别法：在巴拿赫空间中，如果级数各项范数之和有限，则该级数收敛。Weierstrass M 判别法就是空间$B(X)$中的这一判别法。积分和导数是赋范空间之间的线性映射，本章问哪些线性映射连续。答案是：有界映射。积分是有界的，导数不是。本章最后讨论有限维空间：其中所有范数等价，闭单位球是紧集。Riesz 的引理表明，除此之外的赋范空间中闭单位球都不紧。

## 目标

学完本章后，你可以：

- 检验范数的公理，并计算序列与函数在$\ell^p$、$B(X)$和$C(K)$中的范数；
- 判断一个映射序列是否一致收敛，并利用一致收敛证明极限函数连续；
- 证明一个赋范空间是完备的，或找出一个没有极限的柯西序列。
- 使用 M 判别法，在积分号和导数下取极限；
- 计算或估计线性映射的算子范数，例如积分算子，并证明一个线性映射是无界的。
- 利用有限维空间中范数的等价性，以及无限维空间中的 Riesz 引理；
- 用程序计算上确界范数，并给出经过验证的误差界。

## 预备知识

第一章需要空间$\ell^1$、$\ell^2$、$\ell^\infty$和$B(X)$（@def:ms-sequence-spaces、@thm:ms-uniform-distance）。第三章需要完备空间以及$B(X)$的完备性（@def:cmpl-complete、@prop:cmpl-cauchy-bounded、@thm:cmpl-closed-subspace、@thm:cmpl-bounded-functions）。第四章和第五章需要紧集、极值定理和一致连续性（@def:cpt-compact、@thm:cpt-heine-borel、@thm:mcont-extreme-value、@thm:mcont-heine-cantor）。N1 需要实函数的一致收敛和黎曼积分（@def:uniform-convergence、@thm:uniform-limit-continuous、@thm:uniform-limit-derivative、@thm:riemann-criterion）。
