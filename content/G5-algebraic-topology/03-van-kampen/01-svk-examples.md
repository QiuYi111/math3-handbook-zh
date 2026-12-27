---
title: 粘合空间，粘合群
---

设$X = S^1 \vee S^1$为八字形空间，以两个圆共同的点$x_0$为基点。设$a$为从$x_0$出发、绕左圆一圈的环路，$b$为绕右圆一圈的环路，如@fig:svk-opening所示。本节的问题很容易陈述：$[a]$和$[b]$在$\pi_1(X, x_0)$中可交换吗？也就是说，环路$a \cdot b$与环路$b \cdot a$在端点固定的情况下同伦吗？

## 第二章能给出什么

第二章给出了部分答案。基本群$\mathbb{Z}$由绕圆一圈的环路生成（@thm:fgrp-circle）。设$r_a \colon X \to S^1$在左圆上是恒等映射，并把右圆映到点$x_0$。由粘合引理（@thm:tmap-pasting），它是连续的，因为两个圆在$X$中都是闭集，且两个映射在$x_0$处取值相同。诱导同态（@def:fgrp-induced）把$[a]$映到$\mathbb{Z}$的生成元$1$，把$[b]$映到$0$。把左圆压为一点的映射$r_b$作用相反。因此，对$(r_a, r_b)$给出同态
$$ \pi_1(X, x_0) \to \mathbb{Z}^2, \quad [a] \mapsto (1, 0), \quad [b] \mapsto (0, 1). $$
它是满射。所以$[a] \neq 1$、$[b] \neq 1$和$[a] \neq [b]$，而且更多：对$(m, n) \in \mathbb{Z}^2$，各同伦类$[a]^m [b]^n$都互不相同。

但这个同态回答不了这个问题。它的目标是阿贝尔群，因此把$[a][b]$和$[b][a]$映到同一个元素$(1, 1)$。任何到阿贝尔群的同态都如此。要把$[a][b]$与$[b][a]$区分开，我们需要从$\pi_1(X, x_0)$到一个非阿贝尔群的同态，而第二章没有给出这样的同态。第二章实际计算出的群只有$\mathbb{Z}$、各种乘积群$\mathbb{Z}^n$和平凡群，它们都是阿贝尔群。

环面说明这个问题并不是空谈。环面正方形的边界是$T^2$中$X$的一个副本，$a$和$b$分别是两条边的像。在$T^2$中，这两个环路可交换：$\pi_1(T^2) \cong \mathbb{Z}^2$（@prop:fgrp-product），而正方形本身给出了从$a \cdot b$到$b \cdot a$的同伦，见@fig:svk-opening图(c)。因此答案取决于环路周围的空间。在$X$中，没有可以滑过它的正方形，我们将看到$a \cdot b$和$b \cdot a$在$X$中不同伦。该证明需要一种方法，能从空间各部分的群算出整个空间的群。

## 生成元与关系

答案是一个由生成元和关系给出的群，因此我们回顾A3中的相关内容。设$S$是一个集合。$S$中的词是由字母$s$和$s^{-1}$（$s \in S$）构成的有限序列；当没有字母与它的逆元相邻时，就说它是约化词。自由群$F(S)$是所有约化词构成的集合，乘法是“连接后再约化”（@def:pres-free-group）。每个词都有唯一的约化形式（@thm:pres-reduced-unique）。从$S$到群$G$的每个映射$f$都恰好延拓为一个同态$F(S) \to G$（@thm:pres-universal）。

设$R \subseteq F(S)$。具有表示$\langle S \mid R \rangle$的群是$F(S) / \langle\langle R \rangle\rangle$，即用$R$的正规闭包作商得到的群；这个正规闭包是包含$R$的最小正规子群（@def:pres-presentation）。从$\langle S \mid R \rangle$出发的同态就是$S$上的一个映射，它延拓到$F(S)$后把$R$中的每个元素都映为单位元。这就是冯·迪克定理（@thm:pres-dyck）。每个群都有表示，因为每个群都是某个自由群的商群（@prop:pres-every-group）。

本章中反复出现三个表示：
$$ \langle a \mid \varnothing \rangle \cong \mathbb{Z}, \qquad \langle a \mid a^n \rangle \cong \mathbb{Z}/n, \qquad \langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2 . $$
最后一个是@prop:pres-z2。两个字母上的自由群是$F_2 = \langle a, b \mid \varnothing \rangle$，其中约化词$a b$和$b a$不同，因此$F_2$不是阿贝尔群。

## 答案与思路

第3.3节证明$\pi_1(X, x_0)$是由$[a]$和$[b]$生成的自由群（@ex:svk-figure-eight）。因此$[a][b] \neq [b][a]$，且八字形空间不具有环面或圆的同伦型。所用工具是塞弗特－范坎彭定理。设一个空间是两个开集$U$和$V$的并，且$U$、$V$和$U \cap V$都道路连通。该定理说明：$U \cup V$的群由$U$和$V$的群构造而成，其构造规则只依赖于从$U \cap V$的群出发的同态。

第3.2节构造该规则所需的群：自由积和拼合自由积。第3.3节证明这个定理。第3.4节至第3.6节将它应用于图、粘上胞腔的空间、曲面以及空间中的两个结。第3.7节用F6的语言把该规则解释为推出。

环面已经提示了胞腔复形的答案。环面把$a b a^{-1} b^{-1}$沿八字图粘上一个圆盘得到。它的群$\langle a, b \mid a b a^{-1} b^{-1} \rangle$就是八字图的群再加上一个关系，即该圆盘对应的词。第3.5节证明这对每个圆盘都成立。

::: check chk:svk-examples
1. 设$r_a \colon X \to S^1$为上面的映射。求$a \cdot b \cdot a^{-1} \cdot a \cdot a$所代表回路的类在$(r_a)_*$下的像。
2. 在$F_2 = F(\{ a, b \})$中，求$a b b^{-1} a^{-1} b$和$a^{-1} b a b^{-1} b a^{-1}$的约化形式。
3. 对任意$g, h \in G$，为什么从群$G$到阿贝尔群的每个同态都把$g h g^{-1} h^{-1}$映到单位元？
:::
