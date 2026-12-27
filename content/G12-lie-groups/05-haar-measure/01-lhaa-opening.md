---
title: 一个随机旋转
---

$\mathbb{R}^3$的每个旋转都是绕单位向量$\mathbf{n}$转角度$\theta \in [0, \pi]$的转动$R(\mathbf{n}, \theta)$。我们想随机选一个。选择应当公平：若朋友把每个结果右乘一个固定旋转$h$，结果的统计规律不变。

**第一次尝试。** 在球面$S^2$上均匀选择$\mathbf{n}$，在$[0, \pi]$上均匀选择$\theta$。于是角度至多为$10^\circ$的概率为$1/18 \approx 0.0556$。现在设$h$是绕竖直轴转$90^\circ$的转动，考察乘积$hg$。乘积$hg$的角度至多为$10^\circ$，当且仅当$g$是$h^{-1}$乘以一个至多转$10^\circ$的转动。此时$g$的角度在$80^\circ$和$100^\circ$之间，轴落在球面的一小块上。概率只有约$0.00028$。所以这个选择不公平。

**公平的选择。** 我们转到单位四元数。由@thm:lgp-su2-so3，存在从$S^3$到$SO(3)$的满同态$\rho$，且
$$ \rho(q) = R(\mathbf{n}, \theta) \qquad \text{for } q = \cos\tfrac{\theta}{2} + \sin\tfrac{\theta}{2} \, \mathbf{n} . $$ {#eq:lhaa-quaternion}
在$S^3$上均匀选$q$，即按球面测度$\sigma$除以其总质量$2\pi^2$来选。对单位四元数$p$，映射$q \mapsto pq$在$\mathbb{R}^4$上线性且保持长度。所以它保持$\sigma$（@thm:cvar-polar）。因此$pq$与$q$同分布，$\rho(p)\rho(q)$与$\rho(q)$同分布。每个$h \in SO(3)$都是某个$\rho(p)$，所以这个选择是公平的。

::: example ex:lhaa-angle (随机旋转的角度)
角服从什么定律？设$\psi = \theta/2$。在$S^3$中，满足$q = \cos\psi + \sin\psi \, \mathbf{n}$且$\psi \in (0, \pi)$固定的点组成一个半径为$\sin\psi$的球面，其表面积为$4\pi\sin^2\psi$。满足$\mathbf{n}$固定的曲线以速度$1$与这些球面直角相交。因此，$S^3$在$\psi$与$\psi + d\psi$之间的部分测度为$4\pi\sin^2\psi \, d\psi$，$\psi$在$[0, \pi]$上的密度为$\frac{2}{\pi}\sin^2\psi$。

如果$2\psi > \pi$，那么绕$\mathbf{n}$转$2\psi$的转角，等于绕$-\mathbf{n}$转$2\pi - 2\psi$的转角。所以角$\theta \in [0, \pi]$来自$\psi = \theta/2$，也来自$\psi = \pi - \theta/2$。它的密度为
$$ 2 \cdot \tfrac12 \cdot \tfrac{2}{\pi}\sin^2\tfrac{\theta}{2} = \frac{1 - \cos\theta}{\pi} , \qquad 0 \le \theta \le \pi . $$ {#eq:lhaa-angle}
因此，该角不超过$t$的概率为$(t - \sin t)/\pi$。当$t = 10^\circ = 0.174533$时，这个值为$0.000282$，而不是$0.0556$。平均角为$\frac{1}{\pi}\int_0^\pi \theta(1 - \cos\theta) \, d\theta = \frac{\pi}{2} + \frac{2}{\pi} \approx 2.2074$，即$126.48^\circ$。
:::

轴在球面上是均匀的，并且与角度无关。因此第一次尝试得到了正确的轴，但角度错误。

还有别的公平法则吗？下一节将说明，这样的法则只有一个，并且每个李群都有一个这样的法则。

::: check chk:lhaa-opening
1. 按公平法则，角度大于$90^\circ$的可能性是否大于角度小于它的可能性？求出这个概率。
2. $q \in S^3$中哪些随机点给出的旋转角不超过$10^\circ$？
3. 让朋友从右边相乘，即用$gh$代替$hg$。这样在$S^3$上选取还公平吗？
:::
