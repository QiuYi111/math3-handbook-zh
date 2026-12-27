---
title: 链接：单位群
---

本章的结论可用群的语言简明表达。本节为A3读者提供这种表达方式。其余部分不依赖于此，每章后续内容均用同余关系来证明所需结论。

## 单位群 {#sec:zn-units-group link=A3}

由@prop:zn-units-closed可知，模$n$下两个单位的乘积仍是单位，1 是一个单位，每个单位都有一个逆元，且该逆元也是单位。乘法具有结合性和交换性。因此，$(\mathbb{Z}/n\mathbb{Z})^{\times}$在乘法下构成一个含$\varphi(n)$个元素的阿贝尔群，即$\mathbb{Z}/n\mathbb{Z}$的单位群。A3 用$U(n)$表示该群，用$\mathbb{Z}/n$表示$\mathbb{Z}/n\mathbb{Z}$在加法下的结构，这也是一个群。

本章的几个结论是群论中一般事实的特例。

- @prop:zn-reduced-scale说的是$x \mapsto ax$置换群中的元素。这对每个群都成立，这也是群表每一行都恰好出现每个元素一次的原因。
- 欧拉定理说，在阶为$\varphi(n)$的群中，$a^{\varphi(n)} = 1$对每个$a$都成立。在 A3 中，拉格朗日子群定理说明元素的阶整除群的阶，所以对每个有限群$G$都有$g^{|G|} = e$。@prop:euler-theorem的证明就是阿贝尔群中这一命题的证明。
- 由@thm:zn-crt-map可知，映射$\rho$把单位映成单位对，并保持乘积。所以当$\gcd(m, n) = 1$时，它是从$(\mathbb{Z}/mn\mathbb{Z})^{\times}$到积群$(\mathbb{Z}/m\mathbb{Z})^{\times} \times (\mathbb{Z}/n\mathbb{Z})^{\times}$的群同构。
- 威尔逊定理的配对证明在任意有限阿贝尔群中都成立：所有元素的乘积等于满足$g$的元素与满足$g^2 = e$的元素的乘积。@exr:zn-product-of-units和@exr:zn-gauss-product求出了群$(\mathbb{Z}/n\mathbb{Z})^{\times}$的这个乘积。

这两个名字并不表示两门学科。数论研究整数的问题，群论则提供描述其结构的语言。第 2 章问的是$(\mathbb{Z}/n\mathbb{Z})^{\times}$何时是循环群，也就是何时一个单位的各次幂包含了全部单位。答案就是本原根定理，它同时是关于这个群和关于整数的命题。
