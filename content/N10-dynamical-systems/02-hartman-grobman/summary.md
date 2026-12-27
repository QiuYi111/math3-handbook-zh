---
title: 本章小结
---

- 线性映射$x \mapsto Ax$是双曲的，如果$A$的特征值模长都不等于$1$（@def:hgr-hyperbolic-linear）。此时$\mathbb{R}^n = E^s \oplus E^u$，$E^s$中的轨道趋于$0$，$E^u$中的轨道反向趋于$0$，其余轨道两个方向都无界（@prop:hgr-splitting，@fig:hgr-linear-types）。适配范数使$A$收缩$E^s$，$A^{-1}$收缩$E^u$，一步的因子为$\lambda < 1$（@thm:hgr-adapted-norm，@eq:hgr-adapted，@fig:hgr-adapted-norm）。
- $C^1$映射的不动点$p$是双曲的，如果$Df(p)$是双曲线性映射；此时它分别是汇点、源点或鞍点（@def:hgr-hyperbolic-fixed-point）。当$a = 1.4$、$b = 0.3$时，Hénon映射有两个鞍点（@ex:hgr-henon）。流的平衡点是双曲的，当且仅当它是时间1映射的双曲不动点，因为$D\varphi_1 = e^B$（@prop:hgr-time-one）。汇点按几何速率吸引（@prop:hgr-sink）。
- Hartman–Grobman定理：在双曲不动点附近，$C^1$映射与其导数拓扑共轭（@thm:hgr-hartman-grobman）。证明把$f$截断为$A$的小利普希茨扰动（@prop:hgr-cutoff）。在稳定部分和不稳定部分上取压缩映射，解方程$h \circ f = g \circ h$中的$h = I + u$，且$u$有界（@lem:hgr-unique、@eq:hgr-operator）；唯一性给出$h$的逆。当$g = A$时，解是沿正向和反向轨道的一对几何级数，由@alg:hgr-conjugacy求和（@eq:hgr-series，@fig:hgr-conjugacy-grid）。
- 流的定理由时间1映射的定理推出：由唯一性，对每个$s$都有$e^{-sB} \circ h \circ \varphi_s = h$（@thm:hgr-flows）。这就证明了N4中的@thm:lzn-hartman-grobman。
- 一般来说，共轭只是同胚。$C^1$共轭必须匹配特征值，而$x/2$和$x/4$只能通过像$x|x|$这样的映射共轭。共振$\lambda_i = \prod \lambda_j^{m_j}$（@def:hgr-resonance）会阻碍$C^2$线性化，例如$(2x, 4y + x^2)$只有一个$C^1$共轭，其中含$x^2 \log|x|$项（@prop:hgr-no-c2，@fig:hgr-resonance）。没有共振时，光滑压缩映射有光滑的线性化（@thm:hgr-sternberg）。
- 流的周期轨道有Floquet乘子$1$，即其Poincaré映射导数的特征值（@prop:hgr-cycle-multipliers，@eq:hgr-cycle-char）。如果其余特征值都不在单位圆上，它就是双曲的（@def:hgr-hyperbolic-cycle），如@ex:hgr-saddle-cycle中的鞍点周期轨（@fig:hgr-cycle）。
- 在一维情形，在满足$0 < |\lambda| < 1$的吸引不动点附近，极限$\varphi = \lim f^n / \lambda^n$是到$x \mapsto \lambda x$的唯一$C^1$共轭，且满足$\varphi'(0) = 1$（@thm:hgr-koenigs，@eq:hgr-schroeder，@alg:hgr-koenigs）。对$x/2 + x^2$，它是$x + 4x^2 + \frac{32}{3}x^3 + \cdots$，并延伸到吸引域$(-1, \frac12)$（@fig:hgr-koenigs）。
