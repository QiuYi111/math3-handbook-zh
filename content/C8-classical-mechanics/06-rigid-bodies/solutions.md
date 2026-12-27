---
title: 答案与解法
---

## 自我检测

::: answer chk:rigb-opening
1. 位置是杆的方向，是一个单位向量。所以 $Q = S^2$。杆绕自身转动时，不会移动任何一点。
2. 矩阵$R$是$R(\mathbf{e}_3, \pi/2)$。该点具有空间分量$R\mathbf{b} = \mathbf{e}_2 + 2\mathbf{e}_3 = (0, 1, 2)$。$\mathbf{e}_1$的体分量是$R^{\mathsf T}\mathbf{e}_1 = -\mathbf{e}_2$。
3. $R\mathbf{e}_3 = \mathbf{e}_3$，所以 $\theta = 0$。然后 $R = R(\mathbf{e}_3, \varphi + \psi)$，且所有满足 $\varphi + \psi = \pi/2$ 模 $2\pi$ 的数对给出 $R$。旋转位于圆 $C_+$上。
:::

::: answer chk:rigb-angular-velocity
1. 设$P = R(\mathbf{e}_3, t)$和$S = R(\mathbf{e}_1, t)$。则$R'R^{\mathsf T} = \hat{\mathbf{e}}_3 + P\hat{\mathbf{e}}_1P^{\mathsf T}$，所以$\boldsymbol{\Omega}_s = \mathbf{e}_3 + P\mathbf{e}_1 = (\cos t, \sin t, 1)$。在物体系中$\boldsymbol{\Omega} = S^{\mathsf T}\mathbf{e}_3 + \mathbf{e}_1 = (1, \sin t, \cos t)$。在$t = 0$处两者都是$(1, 0, 1)$。在$t = \pi/2$处它们是$\boldsymbol{\Omega}_s = (0, 1, 1)$和$\boldsymbol{\Omega} = (1, 1, 0)$。
2. $(BR)^{\mathsf T}(BR)' = R^{\mathsf T}R'$，所以$\boldsymbol{\Omega}$不变。$\boldsymbol{\Omega}_s$变为$BR\boldsymbol{\Omega} = B\boldsymbol{\Omega}_s$。
3. 由$\theta' = 0$和$\psi' = 0$，@eq:rigb-euler-omega给出$\varphi'(\sin\theta\sin\psi, \sin\theta\cos\psi, \cos\theta)$，其中$\psi$是常数。若$\varphi' \ne 0$，则第一分量对所有$t$恒为零，当且仅当$\sin\theta\sin\psi = 0$；第二分量恒为零，当且仅当$\sin\theta\cos\psi = 0$；第三分量恒为零，当且仅当$\theta = \pi/2$。一般情况下没有一个是零。
:::

::: answer chk:rigb-inertia
1. 设顶点为$(\pm d, \pm d, 0)$，每个质量为$m$。则$\sum m b_1^2 = \sum mb_2^2 = 4md^2$和$\sum mb_1b_2 = 0$。因此$I_1 = I_2 = 4md^2$和$I_3 = 8md^2$。正方形在其平面内转动时，既不改变$\mathbb{I}$，也不改变结果，因为$\mathbb{I}$在该平面上是单位矩阵的倍数。
2. 对于质量都位于一条通过$\mathbf{0}$的直线上的情形。一个质点也包括在内。
3. 关于通过质心的轴，它是$5 - 2 \cdot 1^2 = 3$。在距离$2$的地方，它是$3 + 2 \cdot 2^2 = 11$。
:::

::: answer chk:rigb-euler
1. 所有右边都是$0$，所以$\boldsymbol{\Omega}$是常数。由@prop:rigb-stationary可知，物体绕一根固定轴匀速转动，而且任意一根轴都可以。
2. $\Omega_1\Omega_1' = -\Omega_1\Omega_2\Omega_3 < 0$、$2\Omega_2\Omega_2' = 2\Omega_1\Omega_2\Omega_3 > 0$和$3\Omega_3\Omega_3' = -\Omega_1\Omega_2\Omega_3 < 0$。所以只有$\lvert\Omega_2\rvert$增长。
3. 这个物体。向量$\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$大致相同，而$\boldsymbol{\Omega}$符号相反。因此$R\mathbf{e}_2$已从接近$\mathbf{M}_s$的方向转变为接近相反方向。
:::

::: answer chk:rigb-euler-poinsot
1. 由@eq:rigb-box可知，沿边$1$、$2$和$3$方向的轴的转动惯量与$13$、$10$和$5$成正比。居中的那个属于边$2$。
2. 方程是$\frac12M_1^2 = \frac16M_3^2$，所以$M_3 = \pm\sqrt3M_1$。这些平面与第一轴的夹角为$\pm60°$，它们之间的夹角是$60°$。
3. 接触点是$\mathcal{E}$的某一主轴的端点$\pm$。它在物体上和空间中都固定不变，椭球绕通过该点和中心的直线转动。
:::

::: answer chk:rigb-quadrature
1. $2E = 6$ 和 $\lvert\mathbf{M}\rvert^2 = 14$。所以 $A^2 = (18 - 14)/2 = 2$ 和 $B^2 = (14 - 6)/2 = 4$。由于 $A < B$，$\Omega_2$ 在 $\pm\sqrt2$ 处折返，此时 $\Omega_1 = 0$，且 $\Omega_3$ 永不为零。
2. 现在$2E = 2 + 3\varepsilon^2$和$\lvert\mathbf{M}\rvert^2 = 4 + 9\varepsilon^2$，所以$A^2 = 1$和$B^2 = 1 + 3\varepsilon^2$。因此$B$更大，$\Omega_3$保持符号不变，极迹绕第三轴转动。
3. 不稳定指的是：有些解从任意靠近轴的初始位置出发，会到达离轴某个固定的距离。它不说明所用时间。时间按$\ln(1/\varepsilon)$增长，当$\varepsilon = 0$时，物体永不离开。
:::

::: answer chk:rigb-top
1. 现在$M_z = -3\cos60° = -\frac32$，以及$\varphi' = (M_z - M_3\cos\theta)/\sin^2\theta = -3(\frac12 - \cos\theta)/\sin^2\theta$。对于$\theta > 60°$，这是负的。所以章动相同，进动方向相反。
2. 不。一开始$\varphi' = 0$和$I_1\theta'' = mgl > 0$同时成立，所以轴一开始就下落。要使轴保持水平，需要$M_3\varphi' = mgl$。
3. 按因子$1$放大。所有转动惯量和$m$都加倍，所以$I_3^2\Omega_3^2 = 4I_1mgl$的两边都按因子$4$增长。
:::

::: answer chk:rigb-computing
1. $R' = R\hat{\boldsymbol{\Omega}}$的右边是$\hat{\boldsymbol{\Omega}}$，因为$\boldsymbol{\Omega}$用的是物体系分量。如果改用空间系分量，因子$e^{h\hat{\boldsymbol{\Omega}}_s}$就会在左边。
2. $r = \pi$给出$q_{k+1} = \cos\frac\pi2 + \sin\frac\pi2\,\mathbf{e}_3 = \mathbf{e}_3$。由@thm:lgp-su2-so3可知，这就是$R(\mathbf{e}_3, \pi)$，一次半圈转动。
3. 不对。这两项检验表明$\boldsymbol{\Omega}(100)$接近右边的极迹。这个点仍可能位于曲线的前方或后方。
:::

## 练习题

::: solution exr:rigb-rod
从末端算起，$\int b_3^2 = \frac ml\int_0^lz^2\,dz = \frac13ml^2$。因此$I_1 = I_2 = \frac13ml^2$和$I_3 = 0$。关于质心，$I_1 = \frac{1}{12}ml^2$。质心到末端的距离是$l/2$，且@prop:rigb-parallel-axis给$I_1$和$I_2$加上$m(l/2)^2 = \frac14ml^2$。它对$I_3$没有贡献，因为$\mathbf{a}$与$\mathbf{e}_3$平行。总和$\frac{1}{12} + \frac14 = \frac13$相符。
:::

::: solution exr:rigb-cube
关于质心$\mathbb{I}_c = \frac16ma^2I$。从顶点算起，质心位于$\mathbf{a} = \frac a2(1, 1, 1)$，所以$\lvert\mathbf{a}\rvert^2 = \frac34a^2$和$\mathbf{a}\mathbf{a}^{\mathsf T} = \frac14a^2J$，其中$J$是全1矩阵。由@eq:rigb-parallel-axis
$$ \mathbb{I} = ma^2\Bigl(\bigl(\tfrac16 + \tfrac34\bigr)I - \tfrac14J\Bigr) = ma^2\begin{pmatrix} \frac23 & -\frac14 & -\frac14 \\ -\frac14 & \frac23 & -\frac14 \\ -\frac14 & -\frac14 & \frac23 \end{pmatrix} . $$
矩阵$J$在线$(1, 1, 1)$方向上的特征值是$3$，在与之垂直的平面上，特征值是$0$。所以对角线是一条主轴，转动惯量为$ma^2(\frac{11}{12} - \frac34) = \frac16ma^2$，另外两个转动惯量是$\frac{11}{12}ma^2$。对角线通过质心，所以它的转动惯量就是@ex:rigb-rod-box-cube的转动惯量。
:::

::: solution exr:rigb-disk
密度是$m/(\pi r^2)$。因此$I_3 = \frac{m}{\pi r^2}\int_0^r2\pi t \cdot t^2\,dt = \frac12mr^2$。由对称性得$I_1 = I_2$，且$I_1 + I_2 = I_3$由@prop:rigb-triangle得出。所以$I_1 = I_2 = \frac14mr^2$。

圆周上的点到中心的距离是$r$，向量$\mathbf{a}$沿直径方向。法向轴得到$\frac12mr^2 + mr^2 = \frac32mr^2$。该切线到平行直径的距离是$r$，所以它的转动惯量是$\frac14mr^2 + mr^2 = \frac54mr^2$。直径通过中心，它的转动惯量仍是$\frac14mr^2$。平面薄片的求和法则再次成立：$\frac54 + \frac14 = \frac32$。
:::

::: solution exr:rigb-wobble
圆盘是平的，所以 $I_3 = I_1 + I_2 = 2I_1$。轴围绕 $\mathbf{M}_s$以速率 $\lvert\mathbf{M}\rvert/I_1$旋转。对于一个小误差 $\lvert\mathbf{M}\rvert \approx I_3\Omega_3$，因此速率约为 $I_3\Omega_3/I_1 = 2\Omega_3$。空间中的晃动速度大约是自转速度的两倍。精确速率是 $\sqrt{4\Omega_3^2 + \Omega_1^2 + \Omega_2^2}$，因为 $M_1 = I_1\Omega_1$ 和 $M_2 = I_1\Omega_2$。
:::

::: solution exr:rigb-konig
$\mathbf{x}_i' = \mathbf{y}' + R(\boldsymbol{\Omega} \times \mathbf{b}_i)$。在$\frac12\sum_im_i\lvert\mathbf{x}_i'\rvert^2$中，交叉项是$\mathbf{y}' \cdot R(\boldsymbol{\Omega} \times \sum_im_i\mathbf{b}_i) = 0$。两个平方项分别给出$\frac12m\lvert\mathbf{y}'\rvert^2$和$\frac12\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega}$。势能是$\sum_im_ig\,(\mathbf{x}_i)_3 = mg\,y_3 + g\,(R\sum_im_i\mathbf{b}_i)_3 = mg\,y_3$。

位形空间是$\mathbb{R}^3 \times SO(3)$，而$L$是$(\mathbf{y}, \mathbf{y}')$的函数与$(R, R')$的函数之和。所以拉格朗日方程可以分开。质心的下落就像一个质点，而$R$像一个自由刚体一样运动，其固定点是质心。这里忽略空气。
:::

::: solution exr:rigb-angular-velocity
对$R^{\mathsf T}R = I$求导，得到$R'^{\mathsf T}R + R^{\mathsf T}R' = 0$，即$(R^{\mathsf T}R')^{\mathsf T} = -R^{\mathsf T}R'$。同样，$RR^{\mathsf T} = I$表明$R'R^{\mathsf T}$是斜对称的。由@prop:lgp-so3-cross可知，每个斜对称矩阵恰好是某个唯一$\mathbf{w}$的$\hat{\mathbf{w}}$。所以恰好有一个满足$R^{\mathsf T}R' = \hat{\boldsymbol{\Omega}}$的$\boldsymbol{\Omega}$，和一个满足$R'R^{\mathsf T} = \hat{\boldsymbol{\Omega}}_s$的$\boldsymbol{\Omega}_s$。乘以$R$得到$R' = R\hat{\boldsymbol{\Omega}} = \hat{\boldsymbol{\Omega}}_sR$。对每个$\mathbf{x}$，由@eq:rigb-cross-rotation，
$$ \hat{\boldsymbol{\Omega}}_s\mathbf{x} = R\hat{\boldsymbol{\Omega}}R^{\mathsf T}\mathbf{x} = R(\boldsymbol{\Omega} \times R^{\mathsf T}\mathbf{x}) = (R\boldsymbol{\Omega}) \times \mathbf{x} . $$
所以 $\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$。

现在给定 $\boldsymbol{\Omega}(t)$，设 $R' = R\hat{\boldsymbol{\Omega}}$，并设 $P = RR^{\mathsf T}$。则 $P' = R\hat{\boldsymbol{\Omega}}R^{\mathsf T} + R\hat{\boldsymbol{\Omega}}^{\mathsf T}R^{\mathsf T} = 0$。所以 $P$保持其值 $P(0) = I$，且 $R(t)$是正交的。它的行列式是 $\pm1$，它是连续的，并且在 $t = 0$处等于 $1$。因此 $R(t) \in SO(3)$。
:::

::: solution exr:rigb-triangle
在主轴上取 $J_k = \sum_im_i(\mathbf{b}_i)_k^2 \ge 0$。由 @eq:rigb-inertia 可得 $I_1 = J_2 + J_3$、$I_2 = J_3 + J_1$ 和 $I_3 = J_1 + J_2$。于是取 $I_1 + I_2 - I_3 = 2J_3 \ge 0$，并且它恰好当 $(\mathbf{b}_i)_3 = 0$ 对所有 $i$ 成立时等于 $0$。另外两个不等式同样可以推出。

设正数 $I_1, I_2, I_3$ 满足这些不等式。令 $J_1 = \frac12(I_2 + I_3 - I_1) \ge 0$，并按同样方法取 $J_2, J_3$。取六个点，每个质量为 $\frac12$，位于 $\pm\sqrt{J_k}\,\mathbf{e}_k$，其中 $k = 1, 2, 3$。混合和 $\sum m_i(\mathbf{b}_i)_j(\mathbf{b}_i)_k$ 分别为 $0$ 和 $\sum m_i(\mathbf{b}_i)_k^2 = J_k$。因此主惯性矩为 $J_2 + J_3 = I_1$，$I_2$，而 $I_3$ 同理可得。至多有一个 $J_k$ 等于 $0$，因为若有两个为零，某个惯性矩就会等于 $0$。所以这些点不共线，该系统是一个刚体。
:::

::: solution exr:rigb-integrals
由@eq:rigb-euler可知，$\mathbf{M}'$与$\mathbf{M}$垂直，且与$\boldsymbol{\Omega}$垂直。因此$(\lvert\mathbf{M}\rvert^2)' = 2\mathbf{M} \cdot \mathbf{M}' = 0$。由于$\mathbb{I}$为常数且对称，故$(2E)' = (\mathbf{M} \cdot \boldsymbol{\Omega})' = 2\,\boldsymbol{\Omega} \cdot \mathbf{M}' = 0$。在主轴上，这两个函数是@eq:rigb-integrals。

所有解都对一切时间存在：由于 $I_1, I_2, I_3 > 0$，集合 $\{I_1\Omega_1^2 + I_2\Omega_2^2 + I_3\Omega_3^2 = 2E\}$ 是椭球或一个点，因此是紧集，解始终留在其中。由 @thm:exu-blowup，其最大存在区间为 $\mathbb{R}$。
:::

::: solution exr:rigb-stationary
$\boldsymbol{\Omega}$ 为常数，当且仅当 $\mathbf{M} \times \boldsymbol{\Omega} = \mathbf{0}$，因为 $\mathbb{I}$ 可逆。对 $\boldsymbol{\Omega} \ne \mathbf{0}$，这意味着 $\mathbb{I}\boldsymbol{\Omega} = \lambda\boldsymbol{\Omega}$，其中 $\lambda$ 为某个数。所以 $\boldsymbol{\Omega}$ 是特征向量，位于某条主轴上。若两个惯性矩相等，则它们所在平面的每个方向都是主轴；若三个都相等，则每个方向都是主轴。

$\boldsymbol{\Omega}$ 为常数时，$R' = R\hat{\boldsymbol{\Omega}}$ 的解为 $R(t) = R(0)e^{t\hat{\boldsymbol{\Omega}}}$。向量 $\boldsymbol{\Omega}$ 在物体中是常向量。在空间中，$\boldsymbol{\Omega}_s = R(t)\boldsymbol{\Omega} = R(0)e^{t\hat{\boldsymbol{\Omega}}}\boldsymbol{\Omega} = R(0)\boldsymbol{\Omega}$，因为 $\hat{\boldsymbol{\Omega}}\boldsymbol{\Omega} = \mathbf{0}$。所以该轴在空间中固定，速率 $\lvert\boldsymbol{\Omega}\rvert$ 为常数。
:::

::: solution exr:rigb-precession
设$S(t)$为右边的乘积，且$\alpha = \lvert\mathbf{M}\rvert/I_1$。则$S(0) = R(0)$。由乘积法则及@eq:rigb-cross-rotation，
$$ S'S^{\mathsf T} = \alpha\hat{\mathbf{m}} - \kappa\,\hat{\mathbf{d}} , \qquad \mathbf{d} = S\mathbf{e}_3 , $$
因为第三个因子与绕$\mathbf{e}_3$的旋转可交换，并且固定$\mathbf{e}_3$。所以$S$在空间中的角速度为$\mathbf{M}_s/I_1 - \kappa\,S\mathbf{e}_3$。由@ex:rigb-symmetric可知，运动$R$满足相同的方程$R' = \hat{\mathbf{w}}R$，且具有$\mathbf{w} = \mathbf{M}_s/I_1 - \kappa\,R\mathbf{e}_3$。右边是$R$的光滑函数，因此由解的唯一性得$S = R$。

轴是$R(t)\mathbf{e}_3 = R(\mathbf{m}, \alpha t)R(0)\mathbf{e}_3$。它以角度$\vartheta$绕$\mathbf{m}$在锥面上运动，其中$\cos\vartheta = \mathbf{m} \cdot R\mathbf{e}_3 = M_3/\lvert\mathbf{M}\rvert$。当轴与$\mathbf{M}_s$平行时，轴保持不动，即$\Omega_1 = \Omega_2 = 0$。若$I_1 = I_2 = I_3$，则$\kappa = 0$，坐标轴的轴仍绕固定旋转轴在锥面上运动。
:::

::: solution exr:rigb-flip-time
函数 `FlipTimes` 以步长 $10^{-3}$ 前进，寻找 $\Omega_3$ 的变号，其中 $\Omega_2'= \Omega_3\Omega_1 = 0$。它找到 $28.7314$、$57.4628$ 和 $86.1943$。公式 @eq:rigb-flip-example 给出 $T_f = 28.731424$，算术-几何平均法算出 $K$。所以这些时间为 $T_f, 2T_f, 3T_f$，精确到 $10^{-4}$。

起始值取 $(2 \cdot 10^{-3}, 2, 0)$ 时，所有时间都减半：第一个时刻是 $14.3657$。若 $\boldsymbol{\Omega}(t)$ 是欧拉方程的解，则 $\lambda\boldsymbol{\Omega}(\lambda t)$ 也是解，因为右端是关于变量 $2$ 次的齐次函数。所以翻转前的转数与扔书的速度无关。
:::

::: solution exr:rigb-lean
前两条是两个群的定义，以两个已命名定理的形式给出。对第三条，$R^{\mathsf T}A$ 的转置是 $A^{\mathsf T}R$，两者之和为零。

```lean
example (R : Matrix (Fin 3) (Fin 3) ℝ) (h : R ∈ Matrix.orthogonalGroup (Fin 3) ℝ) :
    R.transpose * R = 1 := by
  exact (Matrix.mem_orthogonalGroup_iff' _ _).mp h

example (R : Matrix (Fin 3) (Fin 3) ℝ)
    (h : R ∈ Matrix.specialOrthogonalGroup (Fin 3) ℝ) : R.det = 1 :=
  (Matrix.mem_specialOrthogonalGroup_iff.mp h).2

example (R A : Matrix (Fin 3) (Fin 3) ℝ)
    (h : A.transpose * R + R.transpose * A = 0) :
    (R.transpose * A).transpose = -(R.transpose * A) := by
  rw [Matrix.transpose_mul, Matrix.transpose_transpose]
  exact eq_neg_of_add_eq_zero_left h
```
:::

::: solution exr:rigb-torque
设位置为 $\mathbf{x}_i = R\mathbf{b}_i$。对每个 $\mathbf{w} \in \mathbb{R}^3$，$SO(3)$ 中的曲线 $e^{s\hat{\mathbf{w}}}R$ 使各点以速度 $\mathbf{w} \times \mathbf{x}_i$ 运动，在 $s = 0$ 处。所以 $(\mathbf{w} \times \mathbf{x}_i)_i$ 是虚位移。达朗贝尔原理 @eq:lagm-dalembert 指出
$$ 0 = \sum_i(m_i\mathbf{x}_i'' - \mathbf{F}_i) \cdot (\mathbf{w} \times \mathbf{x}_i) = \mathbf{w} \cdot \sum_i\mathbf{x}_i \times (m_i\mathbf{x}_i'' - \mathbf{F}_i) . $$
这对所有 $\mathbf{w}$都成立，因此 $\sum_im_i\mathbf{x}_i \times \mathbf{x}_i'' = \sum_i\mathbf{x}_i \times \mathbf{F}_i$。左边是 $\mathbf{M}_s'$，因为 $\mathbf{x}_i' \times \mathbf{x}_i' = \mathbf{0}$。这是第一个公式。

由$\mathbf{M}_s = R\mathbf{M}$得$R(\mathbf{M}' + \boldsymbol{\Omega} \times \mathbf{M}) = \mathbf{M}_s'$。乘以$R^{\mathsf T}$：$\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} + \mathbf{N}$。对自由体有$\mathbf{F}_i = \mathbf{0}$。则$\mathbf{M}_s$为常数，且$\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$。
:::

::: solution exr:rigb-lagrange-so3
1. 在图表中，$\partial_sL = \frac{\partial L}{\partial q}V + \frac{\partial L}{\partial v}V'$，因为$\partial_s\partial_tq = \partial_t\partial_sq = V'$。乘积法则给出$\frac{d}{dt}\bigl(\frac{\partial L}{\partial v}V\bigr) = \bigl(\frac{d}{dt}\frac{\partial L}{\partial v}\bigr)V + \frac{\partial L}{\partial v}V'$。差值为$\bigl(\frac{d}{dt}\frac{\partial L}{\partial v} - \frac{\partial L}{\partial q}\bigr)V$。每个光滑$V(t)$对家族$q + sV$成立。因此，差值为$0$对所有$V$成立，当且仅当拉格朗日方程成立。
2. 由 $\partial_tR = R\hat{\boldsymbol{\Omega}}$ 和 $\partial_sR = R\hat{\boldsymbol{\eta}}$ 得 $\partial_s\partial_tR = R(\hat{\boldsymbol{\eta}}\hat{\boldsymbol{\Omega}} + \partial_s\hat{\boldsymbol{\Omega}})$ 和 $\partial_t\partial_sR = R(\hat{\boldsymbol{\Omega}}\hat{\boldsymbol{\eta}} + \partial_t\hat{\boldsymbol{\eta}})$。它们相等，所以 $\partial_s\hat{\boldsymbol{\Omega}} = \partial_t\hat{\boldsymbol{\eta}} + [\hat{\boldsymbol{\Omega}}, \hat{\boldsymbol{\eta}}]$。由 @prop:lgp-so3-cross，该括号是 $\boldsymbol{\Omega} \times \boldsymbol{\eta}$ 的矩阵。
3. 数$\frac{\partial L}{\partial v}V$是$L$在速度方向$V = R\hat{\boldsymbol{\eta}}$上的导数，如同在@thm:rigb-euler-equations的证明中一样，它是$\mathbf{M} \cdot \boldsymbol{\eta}$。由第2部分$\partial_sL = \mathbf{M} \cdot \partial_s\boldsymbol{\Omega} = \mathbf{M} \cdot \boldsymbol{\eta}' + \mathbf{M} \cdot (\boldsymbol{\Omega} \times \boldsymbol{\eta})$，且最后一项是$(\mathbf{M} \times \boldsymbol{\Omega}) \cdot \boldsymbol{\eta}$。因此，第一部分的条件是
$$ \mathbf{M}' \cdot \boldsymbol{\eta} + \mathbf{M} \cdot \boldsymbol{\eta}' = \mathbf{M} \cdot \boldsymbol{\eta}' + (\mathbf{M} \times \boldsymbol{\Omega}) \cdot \boldsymbol{\eta} . $$
它对每个 $\boldsymbol{\eta}(t)$ 成立，当且仅当 $\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$。离开坐标图的曲线可切成若干短段。每段都落在一张坐标图内，而该条件只涉及单个时刻 $t$。
:::

::: solution exr:rigb-stability
1. 数 $F = 2I_3E - \lvert\mathbf{M}\rvert^2 = I_1(I_3 - I_1)\Omega_1^2 + I_2(I_3 - I_2)\Omega_2^2$ 是常数。两个系数均为正数。设 $k_-$ 为较小者，$k_+$ 为较大者。
$$ k_-(\Omega_1^2 + \Omega_2^2) \le F = F(0) \le k_+(\Omega_1(0)^2 + \Omega_2(0)^2) , $$
所以 $C = k_+/k_-$。能量是常数，因此若 $\Omega_1$ 和 $\Omega_2$ 都小，$\Omega_3^2$ 就保持在 $\Omega_3(0)^2$ 附近；而当 $\Omega_3(0)$ 接近 $c \ne 0$ 时，$\Omega_3$ 不会变号。所以 $(0, 0, c)$ 是稳定的，对 $I_1 = I_2$ 也成立。
2. 设 $\vartheta$ 为角度。在物体坐标中，$\mathbf{M}_s$ 的分量为 $\mathbf{M}$，轴为 $\mathbf{e}_3$。所以 $\sin^2\vartheta = (I_1^2\Omega_1^2 + I_2^2\Omega_2^2)/\lvert\mathbf{M}\rvert^2$。分母是常数。由第1部分，分子至多是它在 $t = 0$ 处的值的 $CI_2^2/I_1^2$ 倍。所以 $\sin\vartheta$ 保持较小。当 $\sin\vartheta < 1$ 时，$\cos\vartheta = I_3\Omega_3/\lvert\mathbf{M}\rvert$ 不变号，所以 $\vartheta$ 本身保持较小。
3. 绕第一轴的转动是稳定的，依据是函数 $\lvert\mathbf{M}\rvert^2 - 2I_1E$，它的两个系数 $I_2(I_2 - I_1)$ 和 $I_3(I_3 - I_1)$ 都为正。其他平衡转动的轴位于第二轴和第三轴所在的平面内。设 $\mathbf{p} = (0, c, 0)$，其中 $c \ne 0$；该平面内的任一轴都可取作第二轴。从 $(\varepsilon, c, 0)$ 出发的解有常数 $\Omega_1 = \varepsilon$，而 $(\Omega_2, \Omega_3)$ 以恒定速率 $\frac{I_1 - I_2}{I_2}\varepsilon \ne 0$ 转动。它到达 $(\varepsilon, -c, 0)$。所以这些转动不稳定。平衡点 $\mathbf{0}$ 是稳定的，因为 $E$ 是常数。
:::

::: solution exr:rigb-sleeping-top
令 $\theta(0) = \theta_a$，$\theta'(0) = 0$，$M_3 = M_z = p$。由 @eq:rigb-top-rates，$\varphi'(0) = p(1 - \cos\theta_a)/(I_1\sin^2\theta_a) = p/(I_1(1 + \cos\theta_a))$ 有界，所以当 $\theta_a \to 0$ 时 $\Omega_1^2 + \Omega_2^2 = \varphi'^2\sin^2\theta_a \to 0$。另外，$\Omega_3$ 是给定的速率。所以这些初始状态可以任意接近竖直转动。

由 @eq:rigb-sleeping-potential，其中 $w = \tan^2(\theta/2)$，
$$ \frac{dU_{\mathrm{eff}}}{dw} = \frac{p^2}{2I_1} - \frac{2mgl}{(1 + w)^2} . $$
它在 $w = 0$ 处为负，因为 $p^2 < 4I_1mgl$，并且随 $w$ 增大而增大。若 $p \ne 0$，它在一个 $w_* > 0$ 处为零，其中 $(1 + w_*)^2 = 4I_1mgl/p^2$。若 $p = 0$，它始终为负，此时取 $w_* = 1$。设 $\theta_* \in (0, \pi)$ 为 $w_*$ 所对应的角。它与 $\theta_a$ 无关。那么在 $(0, \theta_*)$ 上 $U_{\mathrm{eff}}' < 0$。

设 $\theta_a < \frac12\theta_*$。只要 $\theta_a \le \theta \le \frac12\theta_*$，就有 $I_1\theta'' = -U_{\mathrm{eff}}'(\theta) \ge \eta$，其中 $\eta > 0$是 $-U_{\mathrm{eff}}'$在 $[\theta_a, \frac12\theta_*]$上的最小值。因此 $\theta'$在 $t > 0$时为正，且 $\theta \ge \theta_a + \frac{\eta}{2I_1}t^2$。所以 $\theta$在有限时间内达到 $\frac12\theta_*$。于是 $\lvert\boldsymbol{\gamma} - \mathbf{e}_3\rvert = 2\sin(\theta_*/4)$，这是一个与 $\theta_a$无关的量。因此竖直旋转是不稳定的。
:::

::: solution exr:rigb-poinsot-cones
1. 在$\mathbf{w}$处的切平面是$\{\mathbf{v} : \mathbb{I}\mathbf{w} \cdot \mathbf{v} = 1\}$，因为$\mathbb{I}\mathbf{w}$垂直于$\mathcal{E}$和$\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1$。它到$\mathbf{0}$的距离是$1/\lvert\mathbb{I}\mathbf{w}\rvert$。在极线（polhode）上，该距离是$\delta$。所以$\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1 = \delta^2\lvert\mathbb{I}\mathbf{w}\rvert^2$，即$\sum_iI_iw_i^2 = \delta^2\sum_iI_i^2w_i^2$。这就是锥面。
2. 身体携带从$\mathbf{0}$到极迹各点的直线。在空间中，从$\mathbf{0}$到赫尔波洛德各点的直线构成第二个固定锥面。在任一时刻，这两个锥面都包含$\boldsymbol{\Omega}_s$这条线。该线上身体各点的速度为$\mathbf{0}$，因此无滑动。当$\boldsymbol{\Omega}' \ne \mathbf{0}$时，两个锥面在此处相切。为此，设$\mathbf{x} = R\mathbf{w}$为接触点，则$\mathbf{x}' = R(\mathbf{w}' + \boldsymbol{\Omega} \times \mathbf{w}) = R\mathbf{w}'$，因为$\boldsymbol{\Omega}$平行于$\mathbf{w}$。因此两条曲线在接触点处具有相同的切向量，且速度相同：通过接触点的两条曲线在相等时间内具有相等的长度。
3. 这里$2E = 6$、$\lvert\mathbf{M}\rvert^2 = 14$和$\delta^2 = 6/14 = \frac37$。从$\mathbf{0}$向$\Pi$所作的垂线足到接触点的距离是$\sqrt{\lvert\mathbf{w}\rvert^2 - \delta^2}$。由$x = \Omega_2^2$，@eq:rigb-eliminate得出$\Omega_1^2 = 2 - x$和$\Omega_3^2 = \frac43 - \frac x3$。因此$\lvert\boldsymbol{\Omega}\rvert^2 = \frac{10}{3} - \frac x3$，且$x$的值在$0$到$A^2 = 2$之间。所以$\lvert\mathbf{w}\rvert^2 = \lvert\boldsymbol{\Omega}\rvert^2/6$位于$\frac49$与$\frac59$之间。这个环的半径为$\sqrt{\frac49 - \frac37} = \sqrt{\frac1{63}} = 0.126$和$\sqrt{\frac59 - \frac37} = \sqrt{\frac8{63}} = 0.356$。赫波洛德线反复触及这两个圆。
:::

::: solution exr:rigb-kovalevskaya
1. 将@eq:rigb-heavy除以$I_3$，并使用$\boldsymbol{\gamma} \times \mathbf{e}_1 = (0, \gamma_3, -\gamma_2)$。然后得到$2\Omega_1' = \Omega_2\Omega_3$、$2\Omega_2' = -\Omega_3\Omega_1 + \mu\gamma_3$和$\Omega_3' = -\mu\gamma_2$。方程$\boldsymbol{\gamma}' = \boldsymbol{\gamma} \times \boldsymbol{\Omega}$给出$\gamma_1' = \gamma_2\Omega_3 - \gamma_3\Omega_2$和$\gamma_2' = \gamma_3\Omega_1 - \gamma_1\Omega_3$。复数形式
$$ 2z' = -i\Omega_3z + i\mu\gamma_3 , \qquad \zeta' = -i\Omega_3\zeta + i\gamma_3z . $$
2. $(z^2)' = 2zz' = -i\Omega_3z^2 + i\mu\gamma_3z$. 扣除 $\mu\zeta' = -i\Omega_3\mu\zeta + i\mu\gamma_3z$。含有 $\gamma_3$ 的项相消，且
$$ (z^2 - \mu\zeta)' = -i\Omega_3\,(z^2 - \mu\zeta) . $$
所以 $(\lvert z^2 - \mu\zeta\rvert^2)' = 2\operatorname{Re}\bigl(-i\Omega_3\lvert z^2 - \mu\zeta\rvert^2\bigr) = 0$，因为 $\Omega_3$是实数。$z^2 - \mu\zeta$的实部和虚部就是括号内的两个数。
3. 函数`Heavy`是场，函数`Kovalevskaya`是积分。对于$I = (2, 2, 1)$、$\mu = 1$，起始$\boldsymbol{\Omega} = (0.5, 0.3, 1.2)$、$\boldsymbol{\gamma} = (0.6, 0, 0.8)$和步长$10^{-3}$，其值为$0.2836$，在时间$100$内变化小于$10^{-9}$。对于$I_3 = 1.1$，相同的$mgl = 1$和相同的函数，其变化大于$0.1$，因此条件$I_1 = 2I_3$很重要。与$E$、$M_z$和$\lvert\boldsymbol{\gamma}\rvert^2 = 1$共同构成四阶积分。
:::
