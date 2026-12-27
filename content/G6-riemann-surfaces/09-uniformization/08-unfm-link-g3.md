---
title: 链接：高斯-博内公式
---

本节供G3的读者阅读。本卷其余部分不使用本节。

## 曲率的符号 {#sec:unfm-link-g3-gauss-bonnet link=G3}

G3 在带有黎曼度量的曲面上度量曲率。对于度量$\lambda^2 (dx^2 + dy^2)$，其高斯曲率为@eq:unfm-curvature。这是@thm:egr-isothermal的公式，其中$\lambda$表示我们的$\lambda$的平方。带有$m_H$的半平面$H$是@def:ccs-hyperbolic-plane的双曲平面，它在@prop:unfm-hyperbolic-metric中的曲率$-1$就是@thm:ccs-hyperbolic-curvature的曲率。

设$X$为亏格为$g$的紧致黎曼面，$m$为$X$上曲率恒为$K$、面积为$A > 0$的共形度量。G3 给出了$\mathbb{R}^3$中紧致定向曲面的全局高斯-博内定理（@thm:ggb-gauss-bonnet）。正如第 1.9 节所述，同一公式对抽象紧致定向曲面上的度量也成立。对于$m$，它给出
$$ K A = \int_X K \, dA = 2 \pi \chi(X) = 2 \pi (2 - 2g) . $$ {#eq:unfm-gauss-bonnet}
因此$K$的符号就是$\chi(X)$的符号：球面为正，环面为$0$，$g \geq 2$为负。这与@thm:unfm-curvature-metric和@prop:unfm-list一致。对于$K = -1$，得到$A = 2 \pi (2g - 2)$。因此在得到群的边形之前，就知道双曲度量的面积。对于$y^2 = x^5 - 1$，它是$4 \pi$；对于克莱因四次曲线，它是$8 \pi$。

对于非紧致曲面，@eq:unfm-gauss-bonnet可能不成立。圆盘有$\chi = 1$，曲率为$-1$；平面有$\chi = 1$，曲率为$0$。它们的面积都是无限的。
