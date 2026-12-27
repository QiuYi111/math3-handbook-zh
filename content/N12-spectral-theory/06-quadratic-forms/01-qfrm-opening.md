---
title: 一个带角落的鼓
---

设$U = (-1, 1)^2 \setminus ([0, 1] \times [-1, 0])$为由三个单位正方形组成的L形区域。在原点附近，它构成扇形$0 < \theta < 3\pi/2$。函数$w(r, \theta) = r^{2/3} \sin(2\theta/3)$是$z^{2/3}$的虚部，因此在扇形内是调和的，并在其两条边界上为零。设$\chi$为光滑函数，满足$1$在$|x| \le 1/4$上成立，且满足$0$在$|x| \ge 1/2$上成立，且令$v = \chi w$。则$v = 0$在$U$的边界上成立，且$\Delta v = w \Delta \chi + 2 \nabla \chi \cdot \nabla w$有界，因为它在原点附近趋于零。

但$v$不在$H^2(U)$中。取$f(z) = z^{2/3}$，则$|\nabla w| = |f'(z)| = \frac{2}{3} r^{-1/3}$，并且$w = \operatorname{Im} f$的二阶偏导数为$\pm \operatorname{Re} f''$和$\pm \operatorname{Im} f''$，所以它们的平方和为$2 |f''|^2 = \frac{8}{81} r^{-8/3}$。在面积元$r \, dr \, d\theta$下，
$$ r |\nabla w|^2 = \tfrac{4}{9} r^{1/3} , \qquad r \sum_{j, k} |\partial_j \partial_k w|^2 = \tfrac{8}{81} r^{-5/3} . $$
第一个在$r = 0$附近可积，第二个不可积（@fig:qfrm-corner）。

::: figure fig:qfrm-corner {fig=n12-qfrm-corner width=0.95}
（a）$w = r^{2/3} \sin(2\theta/3)$在扇区$0 < \theta < 3\pi/2$内的等值线。（b）密度$r |\nabla w|^2 = \frac49 r^{1/3}$和$r |D^2 w|^2 = \frac{8}{81} r^{-5/3}$关于$r$的图，采用对数坐标轴。
:::

所以，$U$上的狄利克雷域不包含于$H^2(U)$。不过能量是预先已知的，第一特征值应当是单位向量的最小能量：
$$ \lambda_1 = \min \Big\{ \int_U |\nabla u|^2 : \int_U |u|^2 = 1 \Big\} . $$
对于L形区域，它约为$9.6397238440$[@foxhenricimoler1967]，对应函数@fig:qfrm-opening。能量如何定义一个自伴算子？
