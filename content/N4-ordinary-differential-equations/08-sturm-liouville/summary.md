---
title: 本章小结
---

- 斯图姆-刘维尔问题是指方程$-(p y')' + q y = \lambda w y$，两端各有一个分离条件，由角度$\alpha$和$\beta$给出（@def:strm-problem）。当区间有界、$p$属于$C^1$类、$q$和$w$连续且$p, w > 0$在闭区间上成立时，它就是正则的（@def:strm-regular）。每个二阶线性方程都能化为这种形式，而@ex:strm-euler的弦具有如@eq:strm-euler所示的显式模态。
- 拉格朗日恒等式 @eq:strm-lagrange 及其积分形式 @eq:strm-green 在分离条件（@prop:strm-lagrange）下使 $L$ 具有对称性。因此，特征值是实数，不同特征值对应的特征函数在加权内积 @eq:strm-weighted（@thm:strm-real-orthogonal）下正交，且每个特征值都是单重的（@prop:strm-simple）。
- 斯图姆比较定理指出：系数较大的方程的一个解，在另一个方程的一个解的两个相邻零点之间有一个零点（@thm:strm-comparison）。同一个方程的两个线性无关解的零点相互交错（@thm:strm-separation）。对于$u'' + Q u = 0$，界$m \le Q \le M$给出相邻零点间距的界（@ex:strm-spacing），而欧拉方程判定一个方程何时为振荡的（@def:strm-oscillatory，@ex:strm-kneser）。
- @eq:strm-polar的Prüfer角$\theta$满足一阶方程@eq:strm-pruefer（@def:strm-pruefer）。该角在$y$的零点处向上经过$\pi$的每个倍数，并且随$\lambda$严格递增（@lem:strm-angle-comparison，@prop:strm-pruefer-monotone）。特征值是@eq:strm-eigen-angle的解，用角度方法做割线法即二分法，可以求出它们（@alg:strm-pruefer-shoot）。
- 正则问题的特征值为$\lambda_1 < \lambda_2 < \cdots \to \infty$，第$k$个特征函数在$(a, b)$中恰好有$k - 1$个零点（@thm:strm-oscillation）。特征值随$\ell = \int_a^b \sqrt{w / p} \, dt$按$(k\pi/\ell)^2$的规律增长（@eq:strm-weyl，@fig:strm-weyl）。
- 将$q$平移后，$L$的逆是紧对称积分算子@eq:strm-green-operator，其特征值为$1 / \lambda_k$（@prop:strm-green-compact）。归一化特征函数是完备的：每个满足条件且属于$C^2$类的$f$都有一致收敛的展开式，每个连续的$f$都有均方收敛的展开式，并满足帕塞瓦尔恒等式（@thm:strm-expansion）。
- 在狄利克雷边界条件下，第一个特征值是雷利商@eq:strm-rayleigh在可容许函数上的最小值；对与第一个$k - 1$个特征函数正交的函数，则有$\int y \, L y \ge \lambda_k \| y \|_w^2$（@thm:strm-rayleigh）。每个试探函数给出一个上界，而比较系数给出下界。极小-极大原理@eq:strm-minmax不用特征函数就刻画了$\lambda_k$。
