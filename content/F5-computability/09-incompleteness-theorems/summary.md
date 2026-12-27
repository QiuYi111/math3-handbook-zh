---
title: 本章小结
---

- 一个$\Sigma_1$公式是在有界公式前面加一块$\exists$。$\mathsf{Q}$通过一个见证和@prop:pa-delta-zero-absolute（@def:ginc-sigma-one，@thm:ginc-sigma-one-complete，@fig:ginc-sigma-one）证明每个真的$\Sigma_1$句子。
- 寄存器程序的运行是一条序列，由$\beta$函数编码，所以程序的图是$\Sigma_1$，而程序写出公式。可枚举集恰好是$\Sigma_1$集（@alg:ginc-sigma-one，@prop:ginc-graph，@thm:ginc-ce-sigma-one，@fig:ginc-beta，@fig:ginc-formula）。
- 借助最小见证和比较$\preceq$，每个处处有定义的可计算函数都能在$\mathsf{Q}$中表示，这证明了F2陈述的结果（@lem:ginc-order，@thm:ginc-representability）。
- 罗瑟的比较在$\mathsf{Q}$中分离两个不相交的可枚举集。结合递归不可分离集，它表明没有一致的$T \supseteq \mathsf{Q}$是可判定的，所以一个公理可枚举的一致$T$是不完全的。$\operatorname{Th}(\mathfrak{N})$不是可枚举的（@prop:ginc-rosser，@thm:ginc-undecidable，@alg:ginc-rosser，@prop:ginc-th-n-not-ce，@fig:ginc-rosser）。
- $\mathsf{Q}$本质上是不可判定的，而解释把不可判定性传递到$\mathbb{Z}$、环，以及由罗宾逊定理得到的$\mathbb{Q}$。普雷斯堡算术和实数域是可判定的（@prop:ginc-q-essentially，@prop:ginc-interpretation，@prop:ginc-robinson-q，@fig:ginc-interpretations）。
- 可导性条件给出勒布定理：$T \vdash \Box \varphi \to \varphi$蕴含$T \vdash \varphi$。第二定理是情形$\varphi = \bot$（@prop:ginc-derivability，@thm:ginc-lob，@fig:ginc-lob）。
- $\mathsf{PA}$的任何非标准模型都没有可计算的加法：其中一个元素编码一个集合，该集合把$A$和$B$分开（@thm:ginc-tennenbaum，@fig:ginc-tennenbaum）。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Sigma_1$, $\Pi_1$ | $\exists$或$\forall$出现在有界公式之前 | @sec:ginc-sigma-one |
| $\mathrm{Graph}_P$ | 兰兰所求的$\Sigma_1$公式为$P$图的 | @sec:ginc-definable |
| $\kappa(x)$ | $\Sigma_1$ 公式定义 $K$ | @sec:ginc-definable |
| $x \preceq y$ | 公式 $\exists v \, (v + x = y)$ | @sec:ginc-representability |
| $\Box \varphi$ | $\mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$ | @sec:ginc-second |
| $p_x$ | 第$x$个质数，其中$p_0 = 2$ | @sec:ginc-tennenbaum |
