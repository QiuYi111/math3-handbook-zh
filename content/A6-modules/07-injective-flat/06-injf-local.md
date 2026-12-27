---
title: 局部性质
---

## 逐个质数考察

一个有限阿贝尔群 $A$ 是其局部化 $A_{(p)}$ 的直和，因此 $A = 0$ 当且仅当每个 $A_{(p)}$ 都是 $0$。对于 $A = \mathbb{Z}/60$，在 $2$、$3$ 和 $5$ 处的局部化分别是 $\mathbb{Z}/4$、$\mathbb{Z}/3$ 和 $\mathbb{Z}/5$，在其他质数处都是 $0$。对于 $\mathbb{Q}/\mathbb{Z}$，在 $p$ 处的局部化是 $\mathbb{Z}(p^\infty)$（@exr:injf-local-groups）。@fig:injf-local 展示了这两种情况。

映射也可以用同样的方法检验。设 $f: \mathbb{Z} \to \mathbb{Z}$ 为 $x \mapsto 2x$。在质数 $p \neq 2$ 处，$f_{(p)}$ 是 $\mathbb{Z}_{(p)}$ 上乘以 $2$ 的映射，且是双射，因为 $2$ 在此处是单位。在 $p = 2$ 处，$f_{(2)}$ 是单射但不是满射，因为 $1 \notin 2\mathbb{Z}_{(2)}$。所以 $f$ 是单射但不是满射，质数 $2$ 就是它不是满射的地方。

::: figure fig:injf-local {fig=a6-injf-local width=0.95}
两个阿贝尔群按素数逐一观察。素数$2, 3, 5, 7, 11$标在一条线上。每个素数上方是$\mathbb{Z}/60$在该素数处的局部化：$\mathbb{Z}/4$、$\mathbb{Z}/3$、$\mathbb{Z}/5$和$0$在$7$与$11$处。每个素数下方是$\mathbb{Q}/\mathbb{Z}$，即普鲁弗群$\mathbb{Z}(p^\infty)$的局部化。
:::

对于极大理想$\mathfrak{m}$和一个映射$f: M \to N$，记$f_{\mathfrak{m}}: M_{\mathfrak{m}} \to N_{\mathfrak{m}}$为$(R \setminus \mathfrak{m})^{-1} f$，即$f_{\mathfrak{m}}(x/s) = f(x)/s$。

::: theorem thm:injf-local-global (局部到整体)
设 $R$ 是交换环，$M$ 是 $R$-模。

1. 若对 $R$ 的每个极大理想 $\mathfrak{m}$，都有 $M_{\mathfrak{m}} = 0$，则 $M = 0$。
2. 线性映射 $f: M \to N$ 是单射，当且仅当对每个极大理想 $\mathfrak{m}$，$f_{\mathfrak{m}}$ 都是单射。它是满射，当且仅当对每个 $\mathfrak{m}$，$f_{\mathfrak{m}}$ 都是满射。
:::

::: proof
1. 设 $x \in M$ 与 $x \neq 0$。集合 $I = \{r \in R : rx = 0\}$ 是一个理想，且 $1 \notin I$。由 @prop:rquo-maximal-exists，$I$ 属于一个极大理想 $\mathfrak{m}$。若 $x/1 = 0$ 在 $M_{\mathfrak{m}}$ 中，则 $ux = 0$ 对某个 $u \notin \mathfrak{m}$ 成立。但这样会得到 $u \in I \subseteq \mathfrak{m}$，这不可能。所以 $x/1 \neq 0$，且 $M_{\mathfrak{m}} \neq 0$。

2. 设 $K = \ker f$。序列 $0 \to K \to M \xrightarrow{f} N$ 是正合的，因此由 @prop:injf-localization-exact，$0 \to K_{\mathfrak{m}} \to M_{\mathfrak{m}} \to N_{\mathfrak{m}}$ 是正合的，且 $\ker f_{\mathfrak{m}} \cong K_{\mathfrak{m}}$。若 $f$ 是单射，则 $K = 0$，且每个 $K_{\mathfrak{m}} = 0$。若每个 $f_{\mathfrak{m}}$ 都是单射，则每个 $K_{\mathfrak{m}} = 0$，且由第1部分知 $K = 0$。对于满射，令 $C = N/f(M)$。正合序列 $M \to N \to C \to 0$ 给出正合序列 $M_{\mathfrak{m}} \to N_{\mathfrak{m}} \to C_{\mathfrak{m}} \to 0$，因此 $f_{\mathfrak{m}}$ 是满射当且仅当 $C_{\mathfrak{m}} = 0$。第1部分完成证明，如前所述。
:::

::: lean thm:injf-local-global
:::

$\mathbb{Z}$ 的极大理想是 $p\mathbb{Z}$。因此，阿贝尔群是 $0$，当且仅当每个 $A_{(p)}$ 都是 $0$；阿贝尔群的同态是单射或满射，当且仅当它在每个质数处都是单射或满射。一个质数不够：$\mathbb{Z}/3$ 有 $(\mathbb{Z}/3)_{(2)} = 0$。

如果模或映射的性质成立，当且仅当它在每个极大理想处都成立，就称这个性质是局部的。该定理说明，是 $0$、是单射以及是满射都是局部性质。平坦性也是局部性质，而 @exr:injf-flat-local 证明了阿贝尔群的情形。环 $R_{\mathfrak{m}}$ 有一个极大理想，$\mathbb{Z}_{(p)}$ 也是（@prop:idom-local）。它的非单位是形如 $a/s$ 且满足 $a \in \mathfrak{m}$ 的分式，它们构成一个理想。第九章将这类环称为局部环，并研究它们上的模。局部性质可以在局部环上进行检验，因为在局部环上模更容易处理。

::: check chk:injf-local
1. 对于 $f: \mathbb{Z}/12 \to \mathbb{Z}/12$、$x \mapsto 2x$，找出使 $f_{(p)}$ 不是单射的质数 $p$。
2. 设 $M = \bigoplus_p \mathbb{Z}/p$，其中求和遍历所有质数。求 $M_{(q)}$，其中 $q$ 是质数。
3. 证明 $x \mapsto 6x$ 在 $\mathbb{Z}$ 上不是满射：找出它的局部化不是满射的质数。
:::
