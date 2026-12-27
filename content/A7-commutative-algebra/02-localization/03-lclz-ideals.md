---
title: 局部化的理想与素理想
---

环同态在两个方向上移动理想。前向时，一个理想在目标环中生成一个理想。反向时，一个理想的原像也是一个理想。

::: definition def:lclz-extended-contracted (扩张理想与收缩理想)
设$\varphi : A \to B$为一个环同态。对于$A$中的理想$I$，其**扩张理想**是$B$中由$\varphi(I)$生成的理想$\varphi(I)B$。对于$B$中的理想$J$，其**收缩理想**是$\varphi^{-1}(J)$，是$A$中的一个理想。
:::

::: lean def:lclz-extended-contracted
:::

一个素理想的收缩仍是素理想，因为 $A/\varphi^{-1}(J)$ 包含于 $B/J$。一个素理想的扩张未必是素理想：$(3)$ 扩张到 $3\mathbb{Z}[i]$，这是一个素理想，但 $(5)$ 扩张到 $(2 + i)(2 - i)\mathbb{Z}[i]$，这不是素理想。对于 $\iota : A \to S^{-1}A$，$I$ 的扩张是 $S^{-1}I = \{a/s : a \in I, s \in S\}$，且 $S^{-1}A$ 的每一个理想都是其扩张。

::: lemma lem:lclz-ideals ($S^{-1}A$的理想)
1. 每一个理想$J$的$S^{-1}A$是其收缩的扩张：$J = S^{-1}(\iota^{-1}(J))$。
2. 对于理想 $I$ 的 $A$，$S^{-1}I = S^{-1}A$ 当且仅当 $I \cap S \neq \emptyset$。
:::

::: proof
1. 若$a/s \in J$，则$a/1 = (s/1)(a/s) \in J$，所以$a \in \iota^{-1}(J)$和$a/s \in S^{-1}(\iota^{-1}(J))$。另一包含关系成立，因为$J$是理想。
2. 若$s \in I \cap S$，则$1 = s/s \in S^{-1}I$。若$1/1 = a/s$与$a \in I$，则$u(s - a) = 0$对某个$u \in S$成立，因此$us = ua$位于$I \cap S$中。
:::

::: lean lem:lclz-ideals
:::

另一个复合结构可以增长。$S^{-1}I$的收缩是所有满足$sa \in I$的$a \in A$，其中存在某个$s \in S$。事实上，$a/1 = b/s$与$b \in I$得到$u(sa - b) = 0$，因此$usa = ub \in I$，而$sa \in I$得到$a/1 = sa/s$。对于$I = (6)$属于$\mathbb{Z}$且$S$中$2$的幂，该收缩为$(3)$，因为$2 \cdot 3 \in I$。所以，$S^{-1}A$的理想对应于等于$S^{-1}I$收缩的$I$的理想$A$，而非$A$的所有理想。

::: theorem thm:lclz-prime-correspondence (局部化的素理想)
地图$\mathfrak{p} \mapsto S^{-1}\mathfrak{p}$和$\mathfrak{q} \mapsto \iota^{-1}(\mathfrak{q})$是将$A$中不相交于$S$的素数与$S^{-1}A$中的素数之间的一一对应映射。两者均保持包含关系。
:::

::: lean thm:lclz-prime-correspondence
:::

证明是 @exr:lclz-prime-correspondence。其中一个方向使用了 @lem:lclz-ideals：收缩 $\iota^{-1}(\mathfrak{q})$ 是一个素元，它遗漏了 $S$，因为每个 $\iota(s)$ 都是单位，且它可逆推至 $\mathfrak{q}$。@fig:lclz-correspondence 处理了 $S$ 为与 $6$ 互素整数集合的情形。

::: figure fig:lclz-correspondence {fig=a7-lclz-correspondence width=0.9}
$\mathbb{Z}$和$S^{-1}\mathbb{Z}$的素数，对于$S$与$6$互素的整数而言。素数$(0)$、$(2)$和$(3)$遗漏$S$，转而进入$S^{-1}\mathbb{Z}$。其他每个素数$(p)$包含$p \in S$，因此扩展至整个环。
:::

对于两种主要的局部化情形，该定理表述如下。遗漏$\{1, f, f^2, \dots\}$的素理想是不包含$f$的素理想，因此$\operatorname{Spec} A_f$对应基本开集$D(f)$（@eq:prsp-basic-open）。遗漏$A \setminus \mathfrak{p}$的素理想是位于$\mathfrak{p}$内部的素理想，因此$\operatorname{Spec} A_{\mathfrak{p}}$对应位于$\mathfrak{p}$内部的素理想。对于平面的原点，这些是原点、经过它的曲线以及一般点（@fig:lclz-at-prime）。在两种情况下，双射是映射$\operatorname{Spec} S^{-1}A \to \operatorname{Spec} A$作用于@prop:prsp-functorial，因此它是连续的。

::: figure fig:lclz-at-prime {fig=a7-lclz-at-prime width=0.6}
$k[x, y]$中的$\mathfrak{m} = (x, y)$的素点，由它们的实点绘制。点$\mathfrak{m}$、经过它的曲线、以及$V(y - x)$、$V(x + 2y)$和$V(y - x^2)$，还有一般点$(0)$在$k[x, y]_{\mathfrak{m}}$中得以保留。错过原点的曲线会消失。
:::

A4 第3.7节证明了$\mathbb{Z}_{(p)}$有一个极大理想（A4，@prop:idom-local），并指出对每一个$R_P$都成立。如下是证明过程。

::: proposition prop:lclz-local (环 $A_{\mathfrak{p}}$ 是局部环)
设 $\mathfrak{p}$为$A$中的一个素理想。则 $A_{\mathfrak{p}}$是一个局部环，其极大理想为 $\mathfrak{p}A_{\mathfrak{p}} = \{a/s : a \in \mathfrak{p}, s \notin \mathfrak{p}\}$。
:::

::: proof
若$a \notin \mathfrak{p}$，则$a/s$是单位，其逆为$s/a$。若$a/s$是单位，且$(a/s)(b/t) = 1$，则$u(ab - st) = 0$对某个$u \notin \mathfrak{p}$成立。因此$uab = ust \notin \mathfrak{p}$，且$a \notin \mathfrak{p}$。$\mathfrak{p}A_{\mathfrak{p}}$中的每一个元素均可表示为$a/s$，其中$a \in \mathfrak{p}$，因为$\sum a_i/s_i$有公分母。所以$A_{\mathfrak{p}}$的非单位元素是理想$\mathfrak{p}A_{\mathfrak{p}}$中的元素，且$A_{\mathfrak{p}}$是局部环（A6，@def:flen-local-ring）。
:::

::: lean prop:lclz-local
:::

信函保持链的长度，因此它计算高度。这实现了第一章的承诺：素理想的高是维数。

::: proposition prop:lclz-height (高度是局部环的维数)
对每一个素数$\mathfrak{p}$的$A$，都有$\operatorname{ht}(\mathfrak{p}) = \dim A_{\mathfrak{p}}$。
:::

::: proof
由@thm:lclz-prime-correspondence可知，$A$的素数链$\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n = \mathfrak{p}$与终止于$\mathfrak{p}A_{\mathfrak{p}}$的$A_{\mathfrak{p}}$的素数链相匹配。由@prop:lclz-local知，$A_{\mathfrak{p}}$的每一个素数链都包含在$\mathfrak{p}A_{\mathfrak{p}}$中，因此在顶端添加$\mathfrak{p}A_{\mathfrak{p}}$不会使链变短。所以链长的上确界相等（@def:prsp-height，@def:prsp-krull-dimension）。
:::

::: lean prop:lclz-height
:::

例如，$\mathbb{Z}_{(p)}$的维度是$1$，而$(\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$的维度是$0$。在$k[x, y]$中，链$(0) \subsetneq (x) \subsetneq (x, y)$显示了$\operatorname{ht}(x, y) \ge 2$，第六章证明了等式成立。

::: check chk:lclz-ideals
1. 列出$\mathbb{Z}_{(3)}$和$\mathbb{Z}_6$的质数。
2. 哪些$k[x, y]$中的素数保留在$k[x, y]_{(x)}$中？它的维数是多少？
3. 将$(3)$的$\mathbb{Z}$素数扩展至$\mathbb{Z}[\tfrac13]$。
:::
