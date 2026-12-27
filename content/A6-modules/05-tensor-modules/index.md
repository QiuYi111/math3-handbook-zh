---
title: 模的张量积
---

A2 构建了两个向量空间的张量积，即双线性映射变成线性映射的空间。本章把它推广到环上的模。这里的结果可能比 A2 提示的小得多：$\mathbb{Z}/4 \otimes \mathbb{Z}/6$有两个元素，而$\mathbb{Q} \otimes \mathbb{Z}/n$只有一个。本章先找出可以分解的映射，即平衡映射；再把$M \otimes_R N$构造为自由阿贝尔群的商群，并证明它的泛性质；然后计算在$\mathbb{Z}$上的张量积，说明张量化只在右端保持正合，通过标量扩张改变环，以及做代数的乘积。最后几节把两个域的张量积写成一个环的乘积，由其中一个多项式的因式得到。Go 程序包计算这些张量积，其测试检验本章的主要数值。@fig:tnsm-opening展示了泛性质，既有一般情形，也有$\mathbb{Z}/4 \otimes \mathbb{Z}/6$的情形。

::: figure fig:tnsm-opening {fig=a6-tnsm-opening width=0.95}
张量积的泛性质。(a) 从$M \times N$到阿贝尔群$A$的平衡映射$\beta$恰好经由映射$\otimes$，以唯一一个同态$\tilde\beta$（虚线箭头）分解。(b) $\mathbb{Z}$上的情形$\mathbb{Z}/4 \times \mathbb{Z}/6$：映射$(a, b) \mapsto ab \bmod 2$是最一般的情形，且$\tilde\beta$是从$\mathbb{Z}/4 \otimes \mathbb{Z}/6$到$\mathbb{Z}/2$的同构。
:::

## 目标

学完本章后，你可以：

- 判断一个映射是否是平衡映射，并用平衡映射说明一个张量不是$0$；
- 由生成元和关系构造$M \otimes_R N$，并陈述和运用它的泛性质；
- 计算$\mathbb{Z}/m \otimes \mathbb{Z}/n$、$\mathbb{Q} \otimes A$、$R/I \otimes_R M$以及两个有限生成阿贝尔群的张量积；
- 给一个正合序列作张量，并说明正合性可能在哪里失效；
- 通过标量扩张改变一个模或一个矩阵的环；
- 在两个代数的张量积中进行乘法，并求出$M_m(k) \otimes M_n(k)$和$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$；
- 将两个形如$k[x]/(f)$的域的张量积写成环的乘积，既要手算，也要用本章的程序计算。

## 预备知识

你需要 A2 第 11 章的向量空间的张量积及其泛性质（@def:tp-tensor-product、@thm:tp-universal、@thm:tp-basis），克罗内克积及其法则（@def:tp-kronecker、@prop:tp-kronecker-rules、@prop:tp-kronecker-eigen），以及复化（@def:tp-complexification）。你需要 A2 第 7 章的友矩阵（@def:rcf-companion、@thm:rcf-cyclic-companion）。你需要 A4 的商环和添加根（@prop:rquo-irreducible-maximal），环的中国剩余定理（@thm:rcrt-crt、@prop:rcrt-idempotent-split），以及高斯引理（@thm:pring-gauss-lemma）。你还需要自由模、直和与模的表示（@def:modh-free、@thm:modh-free-universal、@def:modh-direct-sum、@def:modh-presentation），以及 Smith 标准形与有限阿贝尔群的结构（@cor:snf-abelian-groups、@thm:snf-elementary）。你需要第 1 章的右模和双模（@def:lmod-right-module、@def:lmod-bimodule），以及第 2 章的模的正合序列（@ex:exsq-two）。
