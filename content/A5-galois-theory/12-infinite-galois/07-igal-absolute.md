---
title: 绝对伽罗瓦群
---

域的每个伽罗瓦扩张都包含在唯一一个最大的伽罗瓦扩张中，这个扩张对应域$K$。它的群把所有伽罗瓦扩张的伽罗瓦群作为商群同时收集在一起。本节为它命名，对能计算的情形计算它，并介绍在$\mathbb{Q}$上研究它的相关著作。

## 最大的伽罗瓦扩张

设$\overline{K}$是$K$的代数闭包。我们在@sec:igal-closure-fp中为$\mathbb{F}_p$构造了一个。对于$\mathbb{Q}$，$\mathbb{C}$中的代数数域$\overline{\mathbb{Q}}$就是一个（@ex:fext-algebraic-numbers）。每个域$K$都有代数闭包（@thm:aclo-existence），并且任意两个代数闭包都在$K$上同构（@thm:aclo-uniqueness）。

$\overline{K}$中在$K$上可分的元素构成一个子域$K^{\mathrm{sep}}$，即可分闭包（@cor:sepn-separable-tower的第3部分）。它在$K$上是正规的，因为可分元素的共轭也是可分的。所以$K^{\mathrm{sep}}/K$是伽罗瓦扩张。当$K$是完美域时，例如特征为0或有限域，有$K^{\mathrm{sep}} = \overline{K}$。

$K$的**绝对伽罗瓦群**是$G_K = \operatorname{Gal}(K^{\mathrm{sep}}/K)$，配备克鲁尔拓扑。每个有限伽罗瓦扩张$E$/$K$都在$K$上嵌入$K^{\mathrm{sep}}$。于是由@thm:igal-fundamental的第4部分，$\operatorname{Gal}(E/K)$是$G_K$关于开正规子群$\operatorname{Gal}(K^{\mathrm{sep}}/E)$的商群（$K^{\mathrm{sep}}$可数时成立，例如$\mathbb{Q}$和$\mathbb{F}_q$）。对不可数的$K^{\mathrm{sep}}$，一旦用佐恩引理证明了@prop:igal-extend（如其后所注），同样成立。所以$K$上的有限伽罗瓦群恰好是$G_K$关于开正规子群的有限商群。

## 四个域

对于有限域，答案是@thm:igal-galois-fp。其证明用$q$代替$p$，所以$G_{\mathbb{F}_q} \cong \widehat{\mathbb{Z}}$，由$x \mapsto x^q$拓扑生成。

对于$\mathbb{R}$，域$\mathbb{C}$由@thm:ftgt-fta可知是代数闭域，并且在$\mathbb{R}$上是代数的。所以$\overline{\mathbb{R}} = \mathbb{C}$，且$G_{\mathbb{R}} = \operatorname{Gal}(\mathbb{C}/\mathbb{R}) \cong \mathbb{Z}/2$，由复共轭生成。对于$\mathbb{C}$本身，$G_{\mathbb{C}}$是平凡的。

对于$\mathbb{Q}$，还不知道$G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$的完整描述。域$\overline{\mathbb{Q}}$是可数的，所以@thm:igal-fundamental适用于它。本章中的每个伽罗瓦扩张都给出$G_{\mathbb{Q}}$的一个商：

- $\operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q}) \cong \widehat{\mathbb{Z}}^\times$，由@thm:igal-cyclotomic；
- $\operatorname{Gal}(\mathbb{Q}(\zeta_{p^\infty})/\mathbb{Q}) \cong \mathbb{Z}_p^\times$，它是第一个群的商；
- 由@prop:igal-square-roots得到的群$(\mathbb{Z}/2)^{\mathbb{N}}$，由于$\sqrt p \in \mathbb{Q}^{\mathrm{ab}}$，它也是第一个群的商。

由克罗内克-韦伯定理，$G_{\mathbb{Q}}$的换位子群的闭包是$\operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q}^{\mathrm{ab}})$。所以$G_{\mathbb{Q}}$关于闭正规子群的最大阿贝尔商群是$\widehat{\mathbb{Z}}^\times$。非阿贝尔的商群是困难的部分。反伽罗瓦问题问的是：是否每个有限群都是$G_{\mathbb{Q}}$的商群，即$\mathbb{Q}$的某个有限扩张的伽罗瓦群。沙法列维奇对可解群证明了这一点。对许多单群这一点是已知的，一般情况下仍是未解决的问题。

## 绝对伽罗瓦群去向何处

T2 代数数论通过其有限商来研究$G_{\mathbb{Q}}$。一个在有限伽罗瓦扩张$E$中不分裂的素理想$p$，在$\operatorname{Gal}(E/\mathbb{Q})$中有一个弗罗贝尼乌斯元素，它模$p$约化为一个共轭类$x \mapsto x^p$。切博塔列夫定理说明每个共轭类出现的频率，第10章曾利用该定理来猜测伽罗瓦群。类域论描述了每一个数域$K$的$G_K$的阿贝尔商，克罗内克-韦伯定理则对$\mathbb{Q}$给出了类似结果。T4 椭圆曲线让$G_{\mathbb{Q}}$作用于椭圆曲线的阶为$\ell^k$的点。这些点构成$(\mathbb{Z}/\ell^k)^2$，而对$k$的逆极限是塔特模块$\mathbb{Z}_\ell^2$。因此，这种作用是一个同态$G_{\mathbb{Q}} \to \operatorname{GL}_2(\mathbb{Z}_\ell)$，在克鲁尔拓扑下是连续的。@sec:igal-cyclotomic的循环特征是针对单位根的相同构造，使用$\operatorname{GL}_1(\mathbb{Z}_\ell) = \mathbb{Z}_\ell^\times$。

::: check chk:igal-absolute
1. $G_{\mathbb{F}_9}$是什么？哪个元素在拓扑上生成它？
2. 为什么$\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q})$是$G_{\mathbb{Q}}$的商群？指出这个正规开子群。
3. $G_{\mathbb{R}}$的开子群是什么？它们分别固定哪些域？
:::
