---
title: 链接：循环群
---

本节以群的语言重述了本章内容，供A3版读者阅读。后续章节并不依赖于此部分。

## 原根与循环群 {#sec:ord-cyclic link=A3}

在单位群$(\mathbb{Z}/n\mathbb{Z})^{\times}$中，@def:ord-order的阶$\operatorname{ord}_n(a)$就是元素$a$的阶；而@prop:ord-divides是适用于任意群的事实：当且仅当$a$的阶整除$m$时，$a^m = e$成立。若群中存在一个元素（生成元），使其他所有元素都是它的幂，则称该群为循环群。因此，模$n$的原根就是$(\mathbb{Z}/n\mathbb{Z})^{\times}$的生成元，而@thm:ord-which-n说：

群$(\mathbb{Z}/n\mathbb{Z})^{\times}$是循环群当且仅当$n$为2、4、$p^k$或$2p^k$，其中$p$为奇素数。

本章的几个结论是群论事实的特例。

- @prop:ord-order-of-power在任意群中都成立：如果$a$的阶是$d$，那么$a^k$的阶是$d/\gcd(k, d)$。因此，阶为$m$的循环群对$m$的每个因数$d$，都恰好有$\varphi(d)$个阶为$d$的元素，而@thm:ord-sum-phi按元素的阶来计数这些元素。
- @prop:ord-count-of-order-d的证明只用了两个事实：群是有限且阿贝尔的，以及$x^d = 1$在该群中至多有$d$个解。相同的证明表明，域的非零元素中，每个有限子群都是循环群。代数书正是用这种方法证明@thm:ord-primitive-p的。
- 当$g$是原根时，$\operatorname{ind}_g$是从乘法群$(\mathbb{Z}/n\mathbb{Z})^{\times}$到加法群$\mathbb{Z}/\varphi(n)\mathbb{Z}$的群同构。这正是@prop:ord-index-rules的内容。每个阶为$m$的循环群都以这种方式同构于$\mathbb{Z}/m\mathbb{Z}$。
- 由@prop:ord-two-power可知，当$k \geq 3$时，每个模$2^k$的单位都能唯一表示为$\pm 5^j$的形式。因此，$(\mathbb{Z}/2^k\mathbb{Z})^{\times}$同构于一个阶为2的循环群与一个阶为$2^{k-2}$的循环群的直积。结合中国剩余定理，对任意$n$，$(\mathbb{Z}/n\mathbb{Z})^{\times}$都是若干循环群的直积。
- 卡迈克尔函数$\lambda_C(n)$是群【G】的指数，即使所有元素都满足$a^e = 1$的最小$e$。对有限阿贝尔群，@prop:ord-carmichael-formula的第3部分普遍成立，并且有某个元素的阶等于该指数。当且仅当群的指数等于群的阶时，该群是循环群。

模素数 $p$ 的单位群的性质也像复单位根一样。模 $p$ 的 $p - 1$ 个单位是 $x^{p-1} - 1$ 的根，正如 $m$ 个复数 $e^{2\pi i k/m}$ 是 $x^m - 1$ 的根。模 $p$ 的一个原根扮演着原始 $(p - 1)$ 次单位根的角色，它的幂给出所有其他根。
