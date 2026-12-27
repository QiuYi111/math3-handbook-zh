---
title: 林德曼–魏尔斯特拉斯定理
---

有限个指数为代数数、系数为代数数的指数项相加，能否等于零？欧拉公式给出$e^{i\pi} + 1 = 0$，但指数$i\pi$不是代数数。在@fig:dlwt-conjugates中，指数都是代数数。本章的证明同时处理它们的全部共轭。

::: figure fig:dlwt-conjugates {fig=t8-dlwt-conjugates width=0.75}
和$\beta_1 + \beta_2e^{\sqrt[3]{2}} + \beta_3e^{1+i}$的指数$0$、$\sqrt[3]{2}$、$1 + i$是实心点。空心点是它们在$\mathbb{Q}$上的其他共轭，其中$\omega = e^{2\pi i/3}$。
:::

第三章证明了$e$和$\pi$是超越数。本章证明一个定理，它包含这两个结果，并一步确定$\exp$、$\sin$、$\cos$、$\tan$、$\log$在代数点处的值是否为超越数。

## 目标

学完本章后，你可以：

- 在 Lindemann-Weierstrass 定理的两种形式之间进行转换；
- 将指数之间的关系转化为包含完整共轭组的整数系数关系；
- 用赫尔米特积分证明该定理，并以一个小例子跟随证明过程；
- 判断许多由$\exp$、$\sin$、$\log$构成的数是超越数；
- 说一说什么是$E$-函数，以及西格尔与希多夫斯基定理的贡献；
- 推出Schanuel猜想的若干推论，并说明其中哪些已经知道。

## 先决条件

第三章需要赫尔米特恒等式（@lem:dliu-hermite-identity）和@sec:dliu-hermite的四个步骤。A5需要伽罗瓦群（@def:ftgt-galois-group）、最小多项式作为轨道上的乘积（@prop:ftgt-orbit-minpoly）以及代数无关性（@def:aclo-independent）。T2需要数域的代数整数（@def:nfld-ring-of-integers）。沿线段的积分来自N5。代数数构成域$\overline{\mathbb{Q}} \subset \mathbb{C}$，它是代数闭的（@prop:aclo-qbar-closed）。
