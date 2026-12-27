---
title: 时间：通往P、NP以及库克-莱文定理的桥梁
---

前十三章问的是一个程序能否解决问题。本章问这个程序需要多少步，可计算性理论就变成了复杂性理论（@fig:pnp-opening）。

::: figure fig:pnp-opening {fig=f5-pnp-opening width=1.0}
每种可计算性概念都有相应的多项式有界版本：可判定集与 P，可枚举集与 NP，停机集 $K$ 与 SAT，多一归约与多项式时间归约。
:::

答案只与机器有关，至多相差一个多项式；把丘奇定理的表格截断到多项式大小，就证明了Cook和Levin定理。Go包是`examples/F5/time`。

## 目标

学完本章后，你可以：

- 定义时间，并证明多条带和寄存器程序至多把时间改变一个多项式；
- 证明有界停机问题在界限为一元表示时属于 P，在二进制表示时不属于 P；
- 把 NP 描述为多项式有界的$\Sigma_1$集合；
- 把$T$步的运行动作写成 CNF 公式，并用它证明 Cook 和 Levin 定理；
- 解释为什么相对化的证明无法解决 P 与 NP 的问题。

## 先决条件

单向图灵机与多带图灵机（@thm:turm-one-way、@thm:turm-multitape），停机问题（@thm:halt-halting），丘奇的表格（@prop:rice-tableau-sentence）以及预言机（@def:ahier-oracle）。来自 F2：可满足性与 DPLL（@def:bool-sat、@alg:bool-dpll），以及普雷斯堡算术（@thm:pa-presburger-complete）。
