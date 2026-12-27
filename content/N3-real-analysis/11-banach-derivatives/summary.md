---
title: 本章小结
---

- 在赋范空间之间，若存在有界线性映射$Df(a)$以误差$o(\lVert h \rVert)$（@def:bder-frechet）逼近$f(a + h) - f(a)$，则映射$f$在$a$处可微。导数唯一，且可微映射连续（@prop:bder-unique）。有界线性映射的导数是它本身，有界双线性映射$b$的导数为$Db(x, y)(h, k) = b(h, y) + b(x, k)$（@ex:bder-linear-bilinear）。可逆算子构成开集，且$A \mapsto A^{-1}$的导数为$H \mapsto -A^{-1} H A^{-1}$（@prop:bder-inverse-operators）。
- 在$C[0, 1]$上，映射$f \mapsto \int_0^1 f^2$的导数为$h \mapsto 2 \int_0^1 f h$（@ex:bder-square-integral）；而$f \mapsto g \circ f$在最大范数下的导数为$h \mapsto (g' \circ f) h$（@prop:bder-superposition）。曲线的能量函数导数为$h \mapsto \int_0^1 \gamma' \cdot h'$（@ex:bder-energy），在固定端点条件下其临界曲线是线段（@prop:bder-energy-critical）。
- 泛函的Gâteaux导数将方向导数收集为一个有界线性映射（@def:bder-gateaux）。弗雷歇导数是一个Gâteaux导数（@prop:bder-frechet-gateaux），但$x^3 y / (x^6 + y^2)$在原点处具有Gâteaux导数$0$，而在该点不连续（@prop:bder-gateaux-not-frechet）。
- 复合函数的导数是导数的复合（@thm:bder-chain-rule），有界双线性映射给出乘积法则（@cor:bder-product-rule）。平面曲线的中值定理不成立，在一条线段上的不等式$\lVert f(b) - f(a) - T(b - a) \rVert \le \sup \lVert Df - T \rVert \, \lVert b - a \rVert$取而代之（@lem:bder-mean-value-curve，@thm:bder-mean-value）。在开连通集上导数为零的映射是常值映射（@prop:bder-zero-derivative）。
- $C^1$映射的导数随点连续变化（@def:bder-c1）。若Gâteaux导数随点连续变化，则它是Fréchet导数（@prop:bder-gateaux-c1）。严格导数在$a$附近的所有点对上逼近$f(x) - f(x')$（@def:bder-strict），且$C^1$映射是严格可微的，也是局部利普希茨的（@prop:bder-c1-strict）。
- 反函数定理：若巴拿赫空间之间的$C^1$映射在$a$处的导数可逆，则它在$a$处有$C^1$局部反函数，并满足$Dg(y) = Df(g(y))^{-1}$（@def:bder-local-inverse，@thm:bder-inverse-function）。证明把解$f(x) = y$化为压缩映射$x \mapsto x + Df(a)^{-1}(y - f(x))$的不动点。对小的$c$，它求解$u' + u^2 = c$、$u(0) = 0$（@ex:bder-riccati）。
- 隐函数定理：若$F(a, b) = 0$且$D_2 F(a, b)$可逆，则$F(x, y) = 0$在$(a, b)$附近的解构成$C^1$映射$g$的图像，满足$Dg = -D_2 F^{-1} D_1 F$（@thm:bder-implicit-function）。多项式的单根随系数平滑移动（@ex:bder-polynomial-roots）；对小$\lambda$，$-u'' = \lambda e^u$有一支解（@ex:bder-integral-equation）。
- 当导数可逆且利普希茨时，牛顿法在解附近二次收敛（@thm:bder-newton）。Kantorovich定理由起点的数据给出解的存在性（@thm:bder-kantorovich）。在网格上，对$-u'' = e^u$的每个牛顿步求解一个三对角方程组，程序找到两个解，最大值分别为$0.1405$和$4.0915$（@alg:bder-newton）。
