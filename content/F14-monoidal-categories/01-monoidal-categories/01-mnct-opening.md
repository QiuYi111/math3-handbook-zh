---
title: 三种产品
---

集合、向量空间和函子都可以相乘。要使一个证明对它们中的任何一个都成立，必须如何说明这些乘积？

## 集合

设 $X = Y = Z = \{0, 1\}$。集合 $(X \times Y) \times Z$ 包含元素 $((0, 1), 1)$，其第一个项是有序对。集合 $X \times (Y \times Z)$ 包含元素 $(0, (1, 1))$，其第一个项是数字。因此这两个集合不相等。映射
$$ \alpha \colon (X \times Y) \times Z \to X \times (Y \times Z) , \qquad ((x, y), z) \mapsto (x, (y, z)) , $$ {#eq:mnct-alpha-sets}
是一个双射。对于一个点$1 = \{\ast\}$，我们也具有双射$1 \times X \to X$、$(\ast, x) \mapsto x$，以及$X \times 1 \to X$、$(x, \ast) \mapsto x$。

设$p_n$为给$n$个因子加括号的方法数。最后形成的乘积把因子分成前$k$个和后$n - k$个。因此$p_1 = 1$，并且
$$ p_n = p_1 p_{n-1} + p_2 p_{n-2} + \dots + p_{n-1} p_1 . $$
这给出$p_2 = 1$、$p_3 = 1 + 1 = 2$、$p_4 = 2 + 1 + 2 = 5$和$p_5 = 5 + 2 + 2 + 5 = 14$。因此五个集合有14种乘积，并且有许多路径$\alpha$从一个集合通向另一个集合。所有路径都一致吗？

## 向量空间

设$U$、$V$和$W$是域$K$上的向量空间。空间$(U \otimes V) \otimes W$和$U \otimes (V \otimes W)$也不同。映射
$$ \alpha \colon (u \otimes v) \otimes w \mapsto u \otimes (v \otimes w) $$
是一个同构。A2 对有限维空间证明了这一点（@thm:tp-isomorphisms），而@sec:mnct-examples中对双模的论证覆盖所有空间。有理由选择这一种吗？映射$-\alpha$，配以$(u \otimes v) \otimes w \mapsto -u \otimes (v \otimes w)$，也是一个同构。它同样不需要选择基。

四个因子能显示差别。我们可以分两步从$((U \otimes V) \otimes W) \otimes X$走到$U \otimes (V \otimes (W \otimes X))$，也可以分三步（@fig:mcc-pentagon）。用$\alpha$时，两条路径给出同一个映射。用$-\alpha$时，短路径的符号是$(-1)^2 = 1$，长路径的符号是$(-1)^3 = -1$。如果$1 \neq -1$在$K$中，且没有空间为零空间，两个结果就不同。所以，自然同构还不够。我们还必须要求一个关于四个因子的等式。

## 函子

设$F$、$G$和$H$是从范畴$\mathcal{C}$到自身的函子。它们的乘积就是复合。 $(F \circ G) \circ H$和$F \circ (G \circ H)$都把对象$X$送到$F(G(H(X)))$，它们在态射上也一致。因此两个函子相等，括号没有意义。单位是恒等函子，且$1 \circ F = F = F \circ 1$恰好成立。

## 同一命题在三个地方

下面这个事实在三种情形中都成立。从点到自身的两个映射可交换，因为只有一个这样的映射。两个线性映射$K \to K$可交换，因为它们都是数乘。从恒等函子到自身的两个自然变换也可交换：对于$\sigma, \tau \colon 1_{\mathcal{C}} \Rightarrow 1_{\mathcal{C}}$，$\sigma$关于态射$\tau_X \colon X \to X$的自然性方块给出$\sigma_X \circ \tau_X = \tau_X \circ \sigma_X$。

每种情形下，陈述都是关于乘积单位的自同态。要有一个统一的证明，我们需要一份简短的公理表，它在每个例子中都成立，并且足够强。

::: check chk:mnct-opening
1. 写出四个因子$a$、$b$、$c$、$d$加括号的五种方式。从$((ab)c)d$出发，一步把一对括号向右移动，能到达其中哪些？
2. 计算 $p_6$。
3. 对于哪些数$c \in K$，当$\alpha$被$c \alpha$替代时，五边形的两条路径结果一致？
:::
