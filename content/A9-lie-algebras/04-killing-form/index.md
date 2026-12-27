---
title: Killing 形式与嘉当判别准则
---

李代数$L$的每个元素$x$通过线性映射$\operatorname{ad} x$作用在$L$上。对两个元素来说，数$\operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$定义了$L$上的一个对称双线性型。我们可以从括号表（@fig:kill-opening）中算出它。

::: figure fig:kill-opening {fig=a9-kill-opening width=0.55}
在基$e$、$h$、$f$下，形式$\kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$在$\mathfrak{sl}_2$上的矩阵。它的三个非零元素已用阴影标出。行列式为$-128$。
:::

嘉当证明了，在特征$0$下，这一个形式就能决定两个问题：它说明$L$是否可解，以及$L$是否半单。半单代数随后分解为单理想，并且它们的所有导子都是内导子。

## 学习目标

学完本章，你将能够：

- 由李代数的括号算出 Killing 形式，求出它的根基，并在$\mathbb{R}$上求出它的符号差；
- 证明迹形式是不变的，并且一个理想的正交补也是理想；
- 由$z \mapsto azb$的迹推导出$\mathfrak{gl}_n$、$\mathfrak{sl}_n$、$\mathfrak{so}_n$和$\mathfrak{sp}_{2n}$的 Killing 形式；
- 用迹引理证明卡坦关于可解性和半单性的判据；
- 将半单李代数分解为其简单理想，并列出所有理想；
- 证明半单李代数的每个导子都是内导子；
- 利用符号差证明两个实李代数不同构。

## 预备知识

你需要第一章中的理想、中心$Z(L)$、导出代数$[L, L]$、单李代数、模和导子。你还需要代数$\mathfrak{gl}_n$、$\mathfrak{sl}_n$、$\mathfrak{so}_n$和$\mathfrak{sp}_{2n}$。你需要第三章中的可解李代数、恩格尔定理、李定理和半单李代数。你需要 A2 中的双线性型、非退化型以及符号差（第 10 章）、复化（第 11 章）和 Jordan-Chevalley 分解（第 5 章）。

## 约定

本章中每个李代数和每个模都是有限维的。从第 4.4 节起，$k$是$\mathbb{C}$的子域，例如$\mathbb{Q}$、$\mathbb{R}$或$\mathbb{C}$。在特征$0$的任意域上，相同的定理都成立，只需用代数闭包代替$\mathbb{C}$。在第 4.1 至 4.3 节中，我们每次都指明所用的域。
