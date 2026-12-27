---
title: 链接：佩尔方程
---

## T1 中的佩尔方程 {#sec:mrdp-link-pell link=T1}

本节把本章与 T1 中的佩尔方程（@def:pell-equation）联系起来，本书其余部分不依赖本节。T1 对每个不是平方数的$d \ge 2$求解$x^2 - d y^2 = 1$。由@thm:pell-all-solutions可知，整数解是满足$x + y \sqrt{d} = \pm \varepsilon^n$、$n \in \mathbb{Z}$的数对，其中$\varepsilon = x_1 + y_1 \sqrt{d}$是基本解（@def:pell-fundamental），即$y_1$最小的正解。对$d = a^2 - 1$，该解为$(a, 1)$，因为$y = 1$已给出$x^2 = a^2$。于是$\mathbb{N}$中的解是满足$n \ge 0$的$\varepsilon^n$，所以@thm:mrdp-pell-solutions是 T1 定理在$d = a^2 - 1$时的情形。@sec:mrdp-pell中当$m = 1$时的加法公式，就是@prop:pell-recurrence中当$(x_1, y_1) = (a, 1)$时的加法公式。

$d = a^2 - 1$的情形适合这个证明，因为基本解是$a$的多项式，而@prop:mrdp-congruences的第 2 部分可以在保持同余意义下不变的同时改变$a$。对一般的$d$，T1 用连分数求基本解。

T1 第 9 章针对一类丢番图方程，用因式分解、同余、大小估计和下降法逐一处理。@thm:mrdp-tenth指出这是不可避免的，因为没有任何单一方法能判定所有丢番图方程。


## 其他环 {#sec:mrdp-link-rings link=T1}

由@sec:mrdp-problem可知，在$\mathbb{Z}$上的问题与在$\mathbb{N}$上的问题相同。至于$\mathbb{Q}$上的问题，截至2026年12月还没有经过同行评审的结果。OpenAI 一份日期为2026年10月6日的预印本声称$\mathbb{Q}$上也不存在算法[@openai2026aa]，本章不使用这一结果。朱莉娅·罗宾逊证明，$\mathbb{Z}$可以在域$\mathbb{Q}$中用一阶公式定义[@robinson1949]，因此$\mathbb{Q}$的完整一阶理论是不可判定的（@prop:ginc-robinson-q）。她所用的公式含全称量词，所以没有给出$\mathbb{Z}$在$\mathbb{Q}$中的丢番图定义。关于数域的整数环，科伊曼斯和帕加诺在2024年证明了不存在这样的算法，从而对每个在$\mathbb{Z}$上有限生成的无限环也不存在[@koymanspagano2024]。阿尔珀格、巴尔加瓦、霍尔和什尼德曼给出了整数环上的一则独立证明[@alpogebhargavahoshnidman2025]。
