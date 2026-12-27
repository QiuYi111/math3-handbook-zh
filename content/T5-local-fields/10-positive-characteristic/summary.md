---
title: 本章小结
---

- $\mathbb{F}_q(t)$的位点是首一不可约多项式和$\infty$。当$q$为奇数时，在二次扩张中，位点按同一规则分裂、惰性（保持不分裂）或分歧；并且没有特殊的素数$2$（@prop:lpos-quadratic）。
- 在给定的代数闭包中，域$\mathbb{F}_q((t))$恰好有一个次数为$p$的不可分扩张（@prop:lpos-inseparable）。
- $\mathbb{F}_q((t))$的每个次数为$p$的循环扩张都来自方程$y^p - y = a$，其中$a$既约。既约元素的极点给出断点$m$，不同指数的指数为$(p - 1)(m + 1)$（@thm:lpos-artin-schreier）。每个满足$p \nmid m$的$m \geq 1$都是断点，所以这样的扩张有无穷多个（@cor:lpos-infinitely-many）。
- 当$q$为奇数，且$P$与$Q$是不同的首一不可约多项式时，两个符号的乘积为$(-1)^{\frac{q - 1}2\deg P\deg Q}$（@thm:lpos-reciprocity）。证明把该符号写成一个结式的幂。
- $\mathbb{F}_q[t]$的 zeta 函数是$\frac1{1 - qu}$，其中$u = q^{-s}$。$F(\sqrt g)$的 L 函数是次数至多为$\deg g - 1$的多项式（@prop:lpos-zeta）。
- Carlitz 多项式$C_P(x)$的零点生成$\mathbb{F}_q(t)$的一个伽罗瓦扩张，其群为$(A/P)^\times$。在首一不可约多项式中，只有$P$在其中分歧（@thm:lpos-carlitz）。
- 如果各次数之和小于变量个数，那么$\mathbb{F}_q$上公共零点的个数能被$p$整除（@thm:lpos-chevalley-warning）。所以$\mathbb{F}_q$是$C_1$域。
- $\mathbb{F}_q((t))$上每个次数为$d$、变量数超过$d^2$的型都有非平凡零点（@thm:lpos-lang）。对$\mathbb{Q}_2$则不成立：Terjanian 的次数为$4$的型有$18$个变量，且只有平凡零点（@thm:lpos-terjanian）。

## 符号

本章中$A = \mathbb{F}_q[t]$，且$F = \mathbb{F}_q(t)$。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lvert a \rvert$ | 多项式 $a \neq 0$ 的 $q^{\deg a}$ 值 | 章节页码 |
| $\wp(y)$ | 映射$y \mapsto y^p - y$ | @sec:lpos-artin-schreier |
| $c_0$ | $\mathbb{F}_q$中的一个固定元素，其迹为$1$ | @sec:lpos-artin-schreier |
| $\left(\frac ab\right)$ | 多项式的二次符号 | @sec:lpos-reciprocity |
| $\chi(c)$ | 若$c \in \mathbb{F}_q^\times$是平方，则为$1$；否则为$-1$ | @sec:lpos-reciprocity |
| $\operatorname{Res}(P, Q)$ | 结果式 | @sec:lpos-reciprocity |
| $Z(u)$ | $\mathbb{F}_q[t]$的 zeta 函数，表示为$u$的级数 | @sec:lpos-zeta |
| $L(u, g)$ | 由$\sqrt g$扩张的 L 函数 | @sec:lpos-zeta |
| $C_a(x)$ | $a \in A$的 Carlitz 多项式 | @sec:lpos-carlitz |
| $\Lambda_P$ | $C_P(x)$的零点集合 | @sec:lpos-carlitz |

## 两列

| 问题 | 域 $\mathbb{Q}$ 或 $\mathbb{Q}_p$ | 域 $\mathbb{F}_q(t)$ 或 $\mathbb{F}_q((t))$ |
| --- | --- | --- |
| 局部域 $p$ 次扩张 | 有限多个 | 无限多个，其中一个是不可分的 |
| 次数 $p$ 的跳点 | 至多 $\frac{p\,e_K}{p - 1}$ | 所有满足 $p \nmid m$ 的 $m \geq 1$ |
| 在所有素数处都非分歧的扩张 | 次数 $n > 1$ 的一个也没有 | 对每个 $n$，有一个由常数给出的扩张 |
| 黎曼猜想 | 开放问题 | 由韦伊证明 |
| $(R/P)^\times$ 作为伽罗瓦群 | 单位根 | $C_P(x)$ 的零点 |
| 次数 $4$、变量个数为 $17$ 的形式 | 当 $p = 2$ 时可能只有平凡零点 | 总有非平凡零点 |
