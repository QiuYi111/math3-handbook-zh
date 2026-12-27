---
title: 线性情况
---

## 商空间作为商群 {#sec:hom-linear-link link=A2}

本节把本章与A2中的商联系起来，本书其余部分不依赖它。A2用子空间（@def:quo-quotient-space）构造向量空间的商空间$V/W$，并证明了它的三个同构定理。这些就是本章中加法群$(V, +)$的定理，只是还保留了标量。

忽略标量。那么$W$是阿贝尔群$(V, +)$的子群，如@sec:cos-subspaces所示；又因为$(V, +)$是阿贝尔群，所以它是正规子群。因此，$V/W$是商群，其加法由@prop:hom-quotient-group中的公式$(u + W) + (v + W) = (u + v) + W$给出。标量还增加一条规则$c(v + W) = cv + W$；这条规则是良定义的，因为$W$对标量乘法封闭（@prop:quo-well-defined）。线性映射$T : V \to U$是加法群的同态；它作为线性映射的核就是它作为同态的核，像的情形也一样。

所以A2中的每个定理都是本章的定理，只需再检查同构保持标量。

| 本章 | A2第2章 |
| --- | --- |
| @prop:hom-universal | @thm:quo-universal |
| @thm:hom-first-isomorphism | @thm:quo-first-isomorphism |
| @thm:hom-second-isomorphism | @thm:quo-second-isomorphism |
| @thm:hom-third-isomorphism | @thm:quo-third-isomorphism |
| @thm:hom-correspondence | @thm:quo-correspondence |

例如，@thm:hom-first-isomorphism对线性映射$T$给出的同构$\bar\varphi$把$v + \ker T$映到$Tv$。它保持标量，因为$\bar\varphi(c(v + \ker T)) = T(cv) = c\,Tv$。这就是@thm:quo-first-isomorphism中的同构。

从向量空间过渡到群，有两点变化。第一，每个子空间都是正规的，所以A2从不需要正规性假设；对群来说，这正是全部难点。第二，向量空间可以分解为$V \cong W \oplus V/W$，但群未必能以同样的方式分解。A2在@pit:quo-groups-do-not-split中提醒了这一点。群$\mathbb{Z}/4$有一个2阶子群$\{0, 2\}$，其商群也是2阶；但$\mathbb{Z}/4$是循环群，所以它不与$\mathbb{Z}/2 \times \mathbb{Z}/2$同构。第7章研究群何时能由一个正规子群和商群构造出来。

::: check chk:hom-linear
1. 设 $T : \mathbb{R}^3 \to \mathbb{R}$，$T(x, y, z) = x + y + z$。描述 $\ker T$的陪集以及群 $\mathbb{R}^3/\ker T$。
2. 在$(\mathbb{Z}/2)^3$中，让$W$由$(1, 1, 0)$张成。$(\mathbb{Z}/2)^3/W$有多少个元素？它是否是$\mathbb{Z}/2$上的向量空间？
:::
