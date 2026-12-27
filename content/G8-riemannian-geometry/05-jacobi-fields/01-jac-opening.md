---
title: 测地线怎样散开？
---

两条单位速度的测地线从同一点$p$出发，夹角为$\varepsilon$。走过长度$r$后，它们相距多远？

在单位球面上，它们分别是$\cos r \, p + \sin r \, v$和$\cos r \, p + \sin r \, v'$，其中$v, v'$是夹角为$\varepsilon$的单位向量（@prop:rgeo-model-geodesics）。在$\mathbb{R}^3$中，两点间的距离为$\sin r \, |v - v'| = 2 \sin r \sin\frac{\varepsilon}{2}$。具有这一长度的弦对应一段长度$d$的弧，满足$\sin \frac{d}{2} = \sin r \sin \frac{\varepsilon}{2}$。在平面中，$\frac{d}{2} = r \sin\frac{\varepsilon}{2}$。在$\mathbb{H}^2$中，在$\mathbb{R}^{2,1}$中做同样的计算，得到$\sinh\frac{d}{2} = \sinh r \sin\frac{\varepsilon}{2}$。当$\varepsilon \to 0$取固定值$r$时，这三个距离是
$$ \varepsilon \sin r , \qquad \varepsilon \, r , \qquad \varepsilon \sinh r , $$ {#eq:jac-three}
误差为$\varepsilon^3$阶。两点之间半径为$r$的圆弧长度恰好是这个值，由@eq:rmet-sn的度量$dr^2 + \mathrm{sn}_k(r)^2 d\theta^2$可得（@fig:jac-opening）。

这三个函数$f(r) = \sin r, r, \sinh r$满足同一个方程：
$$ f'' + K f = 0 , \qquad f(0) = 0 , \quad f'(0) = 1 , $$ {#eq:jac-surface}
其曲率为$K = 1, 0, -1$。由@thm:geo-jacobi-polar，这在每个曲面上都成立，其中$K$是在距离为$r$的点处的曲率。该方程说明：正曲率使测地线彼此靠拢，负曲率使它们彼此分开。

当维度为$n \ge 3$时，邻近测地线之间的距离是一个向量，因为第二条测地线可以偏离第一条的方向。所以需要沿测地线的向量场方程，而$K$变为由$R$构成的线性映射。

@eq:jac-three中的函数还说明映射$\exp_p$怎样拉伸与射线垂直的向量。因此，这些解描述$\exp_p$的导数，从而给出法坐标系中的度量。

::: check chk:jac-opening
1. 单位球面上两条测地线的夹角为$1^\circ$。忽略$\varepsilon^3$阶的项，它们最多相距多远？走过多长后达到这一距离？
2. 在$\mathbb{H}^2$中，当$\varepsilon = \frac{1}{100}$时，扇形在某个$r$处的弧长为$1$。求$r$。
3. 在半径为$a$的球面上，哪一个$f$满足@eq:jac-surface？
:::
