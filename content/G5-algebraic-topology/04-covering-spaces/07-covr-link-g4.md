---
title: 链接：旋转群
---

G4 找到了一个不能缩成一点的旋转环，但同一个环绕两圈就能缩成一点。本节把这一事实表述为关于覆叠空间的命题。后面的章节不依赖本节。

## 旋转群与皮带技巧 {#sec:covr-link-belt link=G4}

G4 用单位四元数构造了映射$\rho \colon S^3 \to SO(3)$，其中$\rho(q)(v) = q v \bar{q}$（@thm:lgp-su2-so3）。它是到$SO(3)$的满同态，核为$\{ 1, -1 \}$，并诱导从$S^3 / \{ \pm 1 \} = \mathbb{R}P^3$到$SO(3)$的同胚。

::: proposition prop:covr-so3 (旋转群的基本群) {lean="none: the proof needs the cover of the rotation group by the sphere of dimension 3, which Mathlib does not have"}
映射$\rho$是$2$层覆叠映射，$S^3$是$SO(3)$的万有覆叠，且$\pi_1(SO(3)) \cong \mathbb{Z}/2$。非平凡类是绕一个轴$\mathbf{n}$旋转$R(\mathbf{n}, \theta)$的环$\gamma$的类，其中$0 \le \theta \le 2 \pi$。
:::

::: proof
群$\{ 1, -1 \}$按$q \mapsto -q$作用于$S^3$，且$\rho(-q) = \rho(q)$。由@lem:covr-finite-free可知，该作用是覆叠空间作用，所以商映射$S^3 \to S^3 / \{ \pm 1 \}$是覆叠映射（@thm:covr-orbit）。它与到$SO(3)$的同胚复合，得到$\rho$。所以$\rho$是二重覆叠映射，纤维为$\{ q, -q \}$。球面$S^3$单连通，所以它是万有覆叠，由@cor:covr-rpn得$\pi_1(SO(3)) \cong \mathbb{Z}/2$。由@thm:lgp-su2-so3的第 2 部分可知，$\gamma$从$1$的提升为$\theta \mapsto \cos \frac{\theta}{2} + \sin \frac{\theta}{2} \, \mathbf{n}$，终点是$-1$。它不是环，所以$\gamma$的类不在$\rho_*$的像中，而该像为平凡。
:::

G4 手算证明了关于$\gamma$的同样两个事实（@prop:lgp-loop），所用关于$\rho$的提升引理是@thm:covr-homotopy-lifting的特例。本命题立刻给出它们：$[\gamma]$是阶为$2$的元素，所以$[\gamma] \ne 1$且$[\gamma]^2 = 1$。

G4 的球模型（@prop:smf-so3-ball）展示了把$\gamma^2$缩成一点的同伦。其中，绕轴$\mathbf{n}$旋转角度$\theta \in [0, \pi]$是半径$\pi$的闭球中的点$\theta \mathbf{n}$，边界球面上相对的两点表示同一个旋转。环$\gamma$从中心$I$沿一条直径到边界点$\pi \mathbf{n}$，在对面的点$-\pi \mathbf{n}$重新出现，再沿原路回到中心。环$\gamma^2$穿过边界两次。图@fig:covr-belt画出了过中心的平面内的同伦。

::: figure fig:covr-belt {fig=g5-covr-belt width=1.0}
环$\gamma^2$在$SO(3)$的球模型中收缩，图画在过中心的一个平面上。边界圆上相对的两点表示同一个旋转，每次穿过边界都画成同一形状的一对相对点。（a）环$\gamma^2$在顶部附近和底部附近各穿过边界一次，第二对点稍微挪动了一点，以便看清。（b）第二对点绕圆转动。（c）第二对点几乎转了半圈，其点已接近第一对点，但顺序相反。（d）两对点相遇时，两次穿越相互抵消，环就都在球内，在那里缩到中心。
:::

每一帧中，交叉点的两个点始终相对，因此每一帧都是$SO(3)$中的一个环。设$P$和$-P$为第一对点。转过半圈后，第二对点位于$-P$和$P$。然后环从中心走到$P$，又在$-P$处出现。它进入球内，回到$-P$，又在$P$处出现，再回到中心。从$-P$到$-P$的部分位于球内，可以收缩到该点。其余部分走到$P$再原路返回，可以收缩到中心。有一个交叉点的环无法这样改变。交叉点的个数模$2$在交叉对移动、合并或分裂时不变，这个数就是$\mathbb{Z}/2$中的类。

G4的带子技巧是用一条带子（@fig:lgp-belt）实现的同一个同伦。固定带子的一端，将另一端绕带子的轴线转$4 \pi$。根据命题，存在一种运动能解开这种扭转，但不存在能解开$2 \pi$的扭转的运动。

::: check chk:covr-link-g4
1. 在球模型中，一个旋转环跨越边界球五次。它在$SO(3)$中是平凡同伦的吗？
2. 利用@thm:lgp-su2-so3的第2部分，求$S^3$中位于旋转$R(\mathbf{n}, \pi)$上方的两个点。
:::
