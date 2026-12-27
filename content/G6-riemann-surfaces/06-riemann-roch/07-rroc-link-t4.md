---
title: 链接：亏格为一的曲线
---

本节是T4读者专用。后续章节不依赖于此节内容。

## 非奇异三次曲线不是有理的 {#sec:rroc-link-t4-cubics link=T4}

设$\mathbb{K}$是$\mathbb{C}$的一个子域。在T4中，定义在$\mathbb{K}$上的亏格为一的曲线是定义在$\mathbb{K}$上的非奇异平面三次曲线$C$（@def:ctor-genus-one）。它的复点构成一个光滑的射影平面曲线$C(\mathbb{C})$，其次数为$3$。由@prop:rroc-cubic-genus可知，这是一个亏格为$1$的紧致黎曼面，因此名称与拓扑一致。另一方面，@prop:rroc-genus-one-cubic表明，每一个亏格为$1$的紧致黎曼面都是定义在$\mathbb{C}$上的此类曲线。

T4 证明$y^2 = x^3 - x$在$\mathbb{Q}$上没有有理函数参数化（@thm:cubc-not-rational），所用的论证涉及它的有理点。那里的第 1.6 节指出，一般情形需要用到亏格。下面给出$\mathbb{C}$的子域情形的论证。

*参数化会是从球面出发的映射。* 设$f(x, y) = 0$为$C$的仿射方程。假设$\varphi, \psi \in \mathbb{K}(t)$不都是常数，且$f(\varphi, \psi) = 0$。它们是$\mathbb{P}^1$上的亚纯函数。与@thm:divl-linear-system-map的第 1 部分一样，$t \mapsto (\varphi(t) : \psi(t) : 1)$可延拓为全纯映射$\mathbb{P}^1 \to C(\mathbb{C})$，且该映射不是常数。这与@prop:rroc-cubic-genus矛盾。

*函数域。* 因此，$C$的函数域$\mathbb{K}(x, y)$不是任何$t$上的$\mathbb{K}(t)$，与@cor:cubc-function-field中的情形相同。否则$x = \varphi(t)$和$y = \psi(t)$就会给出这样的参数化。即使在$\mathbb{C}$上，这条曲线也没有有理参数化，所以原因不是点太少。在特征为$p > 0$的域上，该命题也成立，但此时亏格必须在不借助拓扑的情况下定义，而我们的证明不适用。
