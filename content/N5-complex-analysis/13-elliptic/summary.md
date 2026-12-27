---
title: 本章小结
---

- 格是$\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$且$\omega_2/\omega_1 \notin \mathbb{R}$。椭圆函数是每一$\omega \in \Lambda$均为周期的亚纯函数。它是复环面$\mathbb{C}/\Lambda$上的函数，一个基本平行四边形含每类的一个点（@def:ell-lattice，@def:ell-elliptic-function，@def:ell-fundamental-parallelogram，@def:ell-torus）。
- 刘维尔定理说明了四件事：无极点的椭圆函数是常数；一个平行四边形内所有留数之和为$0$；零点与极点个数相同，这个个数就是阶；零点之和减去极点之和属于$\Lambda$。不存在阶为$1$的椭圆函数（@thm:ell-liouville-constant，@thm:ell-residue-sum，@thm:ell-zeros-poles，@thm:ell-abel，@cor:ell-no-order-one）。
- 级数$\sum' |\omega|^{-s}$对$s > 2$收敛（@prop:ell-lattice-sum）。函数$\wp(z) = z^{-2} + \sum' ((z - \omega)^{-2} - \omega^{-2})$是偶函数，是$2$阶椭圆函数，其洛朗级数为$z^{-2} + \sum (2n + 1) G_{2n+2} z^{2n}$（@def:ell-wp，@thm:ell-wp-elliptic，@def:ell-eisenstein，@prop:ell-wp-laurent）。
- $\wp'^2 = 4\wp^3 - g_2\wp - g_3$，其中$g_2 = 60 G_4$，$g_3 = 140 G_6$（@thm:ell-differential-equation）。在半周期处的值$e_1, e_2, e_3$是三次方程（@prop:ell-distinct-roots）的互异根。每个椭圆函数都是$R_1(\wp) + \wp' R_2(\wp)$（@thm:ell-rational-in-wp）。
- $z \mapsto (\wp(z), \wp'(z))$是从复环面到带无穷远点的椭圆曲线$y^2 = 4x^3 - g_2 x - g_3$的双射（@def:ell-elliptic-curve，@prop:ell-torus-curve）。加法定理给出$\wp(z + w)$，弦构造使该曲线成为同构于$\mathbb{C}/\Lambda$的群（@thm:ell-addition，@eq:ell-group-law）。
- $\wp$是椭圆积分$\int dt/\sqrt{4t^3 - g_2 t - g_3}$的反函数，半周期是完全积分（@def:ell-elliptic-integral，@eq:ell-inversion）。单摆的周期是$4\sqrt{L/g} \, K(\sin\frac{\theta_0}{2})$（@eq:ell-pendulum）。
- 算术-几何平均二次收敛，且$\int_0^{\pi/2} (a^2\cos^2\varphi + b^2\sin^2\varphi)^{-1/2} d\varphi = \pi/(2M(a, b))$。几步即可给出$K(k)$和实周期（@def:ell-agm，@thm:ell-agm-period，@eq:ell-half-period）。
- 在缩放意义下的格是$\mathbb{H}$在模群$\mathrm{SL}_2(\mathbb{Z})$下的点，其基本域为$|\operatorname{Re}\tau| \le \frac12$，$|\tau| \ge 1$（@def:ell-modular-group，@prop:ell-similar-lattices，@prop:ell-fundamental-domain）。$j$-不变量$1728 g_2^3/(g_2^3 - 27 g_3^2)$对它们分类，每条椭圆曲线都来自一个格（@def:ell-j-invariant，@thm:ell-uniformization）。
