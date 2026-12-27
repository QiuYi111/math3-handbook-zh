---
title: 本章小结
---

- 一个模是阿artinian的，当且仅当其子模的递减链最终终止（@def:flen-artinian-module）。$\mathbb{Z}$是诺特模且不是阿artinian模，而$\mathbb{Z}(p^\infty)$是阿artinian模且不是诺特模（@prop:flen-prufer）。这两个条件对子模、商模和扩张都成立（@prop:flen-extension）。
- 一个环可能仅在一侧是诺特环（@prop:flen-left-not-right）。有限维的域上的代数，以及$M_n(D)$上的除环上的代数，都是双边诺特环和阿廷环。
- 任何两个模的composition系列都是等价的（@thm:flen-jordan-holder）。一个模具有有限长度当且仅当它是诺特模且是阿artin模（@thm:flen-finite-length）。
- 长度在短正合序列上是可加的（@thm:flen-length-additive）。在主理想整环上，$\ell(R/(a))$ 对于 $a \neq 0$ 是 $a$ 的素因子个数（计重数）（@prop:flen-zn-length），而在除环上是 $\ell(D^n) = n$（@prop:flen-vector-space）。@alg:flen-length 计算有限阿贝尔群的长度。
- 设$f$是有限长模的自同态，当$n$足够大时有$M = \ker f^n \oplus f^n(M)$（@thm:flen-fitting），而@alg:flen-fitting按秩求矩阵的分解。在有限长不可分解模上，每个自同态要么幂零，要么可逆（@cor:flen-nilpotent-or-unit）。
- 环在它的非单位元素关于加法封闭时称为局部环（@def:flen-local-ring），此时这些非单位元素构成唯一的极大左理想（@prop:flen-local-ideal）。有限长度模是不可分解的，当且仅当它的自同构环是局部环（@thm:flen-local-endomorphisms）。
- 有限长度的模是不可分解模的直和，其分解在顺序和同构意义下唯一（@thm:flen-krull-schmidt）。在$k[x]$上，分量是$k[x]/(p^e)$（@prop:flen-kx-indecomposable），这保证了若尔当标准形的唯一性。没有有限长度时，分解未必唯一：$I \oplus J \cong R \oplus R$在$\mathbb{Z}[\sqrt{-5}]$上（@prop:flen-ks-fails）。
