---
title: 习题
---

> 本节为节选，部分内容未收录。

::: exercise exr:eccr-f5-five {level=1}
在定义于$\mathbb{F}_5$上的$y^2 = x^3 + x + 1$上，令$P = (0, 1)$。用@prop:glaw-formulas的公式，通过倍加算法计算$2P$、$4P$和$5P$。
:::

::: exercise exr:eccr-binary-100 {level=1}
把 100 写成二进制。列出$P$在@alg:eccr-double-add中计算$100P$时经过的各个倍数，并数一数加倍和加法的次数。与@prop:eccr-double-add-cost比较。
:::

::: exercise exr:eccr-toy-exchange {level=1}
在$\mathbb{F}_5$上的$y^2 = x^3 + x + 1$上，取$G = (0, 1)$，Alice 选取$a = 2$，Bob 选取$b = 4$。求出$A$、$B$和共享点。该群是 9 阶群（@prop:glaw-f5-cyclic）。
:::

::: exercise exr:eccr-jacobian {level=1}
在$\mathbb{F}_{101}$上的$y^2 = x^3 + x + 1$上，用@eq:eccr-jacobian-double把雅可比点$(91 : 1 : 1)$（即$2G$）加倍。把结果转换为仿射坐标，并检验它是否为$4G = (21, 30)$。
:::

::: exercise exr:eccr-lean-gcd {level=1 lean=true}
在 Lean 中，用 `norm_num` 证明 `Nat.gcd 455839 1198 = 599`。为什么这个 gcd 会分解 455839？它与 @fig:eccr-ecm 中出现 599 的那一步有什么关系？
:::









::: exercise exr:eccr-ladder-cost {level=2}
设 $n$ 恰有 256 个二进制位。数一数 @alg:eccr-ladder 的群运算次数，以及 @alg:eccr-double-add 在最好、平均和最坏情况下的群运算次数。为什么梯子多出的运算能换来对计时攻击者的安全性？
:::

















::: exercise exr:eccr-ladder-proof {level=3}
证明 @prop:eccr-ladder-correct。
:::









::: exercise exr:eccr-ecdsa-proof {level=3}
证明 @prop:eccr-ecdsa-correct。
:::








