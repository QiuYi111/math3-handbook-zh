---
title: 答案与解法
---

## 自测

::: answer chk:vbd-pictures
1. 是：$[-\pi, -2] = [-\pi + 2\pi, 2] = [\pi, 2]$，依据规则$[t + 2\pi, -v] = [t, v]$。否：$[3\pi, 2] = [\pi, -2]$，它不等于$[\pi, 2]$。
2. 函数$f$在$[t + 2\pi, f(t + 2\pi)] = [t, f(t)]$时给出一个截面，即$f(t + 2\pi) = -f(t)$。这对$\sin(t/2)$成立，它在$t = 0$处为零，且对点$(1, 0)$成立。这对$\sin t$不成立，它的周期是$2\pi$。
3. 在$(0, 1)$处，场$\partial_\theta = (-y, x)$是$(-1, 0)$，所以$c = 3$。
:::

::: answer chk:vbd-definition
1. $\Phi_\alpha \circ \Phi_\beta^{-1}(p, v) = (p, v/2)$，所以 $g_{\alpha\beta} = 1/2$。
2. 由$\lVert \mathbf{u} \rVert^2 = 4$和$\mathbf{u}\mathbf{u}^{\mathsf T} = \operatorname{diag}(4, 0)$得$g_{SN} = (4I - \operatorname{diag}(8, 0))/16 = \operatorname{diag}(-\tfrac14, \tfrac14)$。其行列式为$-\tfrac{1}{16} = -1/\lVert \mathbf{u} \rVert^4$。
3. 再看莫比乌斯带。把$\Phi_1$换成$-\Phi_1$。新的过渡函数是$-g_{12}$，它在$A$上取$1$，在$B$上取$-1$，满足余循环@eq:vbd-mobius-cocycle。
:::

::: answer chk:vbd-sections
1. 在$p = (\cos\theta, \sin\theta)$处，$fs = (2 + \cos\theta)\,\partial_\theta$，所以$c(p) = 2 + \cos\theta$。它从不为$0$，所以单个截面$fs$是线丛$TS^1$的整体标架。
2. 在$x = 0$处，向量$x\,\partial/\partial y$是$0$，因此该点的第一组向量不构成一组基。对于第二组向量，分量矩阵为$\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$，在每一点的行列式为$1$。
3. 在$q = 1$、$X_1 = i$、$X_2 = j$、$X_3 = k$，也就是说，在$(0, 1, 0, 0)$、$(0, 0, 1, 0)$和$(0, 0, 0, 1)$。它们是$T_1S^3 = \{ x_1 = 0 \}$的一个基。
:::

::: answer chk:vbd-constructions
1. 秩分别是$k + l$、$k$、$kl$和$kl$。
2. 在$B$上，过渡函数是$\operatorname{diag}(-1, 1)$：$E_1$的块$-1$，以及$E_0$的块$1$。
3. $v + cp = (1, 2, 2)$与$v \perp p = (0, 0, 1)$合起来给出$c = 2$和$v = (1, 2, 0)$。
:::

::: answer chk:vbd-normal
1. $\mathbb{R}^3$中的曲线有秩为$3 - 1 = 2$的法丛，$\mathbb{R}^4$中的曲面有秩为$4 - 2 = 2$的法丛。
2. 框架是$p \mapsto (p, p)$，$x^2 + y^2$的梯度除以$2$。这里$E(p, tp) = (1 + t)p$在$\lvert t \rvert < 1$时是单射的，对每个更大的$\varepsilon$都失效，如$S^2$所示。因此最大的$\varepsilon$是$1$，即曲率半径。
3. $\cos\tfrac{t + 2\pi}{2} = -\cos\tfrac{t}{2}$和$\sin\tfrac{t + 2\pi}{2} = -\sin\tfrac{t}{2}$，而$\cos t$和$\sin t$保持不变。因此，$\mathbf{n}$的每一项都改变符号。
:::

::: answer chk:vbd-tautological
1. $g_{12} = x^1/x^2 = 1/(-2) = -\tfrac12$.
2. 是的：将$\mathbf{x}$变为$\lambda\mathbf{x}$时，$x^1 \mathbf{x}/\lvert \mathbf{x} \rvert^2$乘以因子$\lambda^2/\lambda^2 = 1$。它在集合$\{ x^1 = 0 \}$上为零，而该集合是$\mathbb{R}P^{n-1}$的一个副本，正如@prop:vbd-tautological-nontrivial所预测的那样。
3. 秩是$2$，底空间$\mathrm{Gr}(2, \mathbb{R}^4)$的维数是$2 \cdot 2 = 4$。
:::

::: answer chk:vbd-clutching
1. 对于$0 \le s \le 1$时的回路$\operatorname{diag}(e^{s\cos\theta}, 1)\,R_3(\theta)$，它通过可逆矩阵将$R_3$形变为给定的回路，因此由@lem:vbd-winding-homotopy可知环绕数为$w(R_3) = 3$。
2. $\epsilon(L) = (-1)(-1)(1) = 1$，所以$L$是平凡的，即圆柱面。
3. $R_m(\theta) R_l(\theta) = R_{m + l}(\theta)$，因为旋转的角度可以相加，所以由@ex:vbd-winding-examples可知$w(R_m R_l) = m + l$。
:::

## 练习题

::: solution exr:vbd-ts1-angle
该映射在每条纤维上是光滑的、线性的，并且每条纤维上的映射都是双射，因为$\partial_\theta|_p \ne 0$张成直线$T_pS^1$。由@lem:vbd-fibrewise-iso可知它是同构。它是纤维丛@thm:vbd-frame-trivial关于标架$\partial_\theta$的平凡化。其逆映射是$(p, c) \mapsto (p, c(-y, x))$（其中$p = (x, y)$），是一个到$S^1 \times \mathbb{R}^2$的光滑映射。
:::

::: solution exr:vbd-mobius-not-cylinder
1. 在$E_0 = S^1 \times \mathbb{R}$中，$v$的符号是零截面补集上的连续函数，且没有零点。因此它在每个连通分支上为常数，且两种符号都会出现。两个集合$S^1 \times (0, \infty)$和$S^1 \times (-\infty, 0)$都是连通的。
2. 路径$\tau \mapsto [t + \tau, 1]$当$0 \le \tau \le 2\pi$时避开零截面，并终止于$[t + 2\pi, 1] = [t, -1]$。每个满足$v \ne 0$的点$[s, v]$都可以通过它所在纤维中的线段连接到$[s, \pm 1]$，并沿着带状部分连接到$[t, \pm 1]$。因此补集是连通的。
3. 同构把零截面映射到零截面，因为它在每条纤维上是线性的。因此它会将$E_0$中的补集同胚地映射到$E_1$中的补集，这与1和2矛盾。
:::

::: solution exr:vbd-rank-sum
$TM \oplus T^*M$：秩$2n$，全空间维数$3n$。$\mathrm{Hom}(TM, TM)$：秩$n^2$，维数$n + n^2$。$TM \otimes TM \otimes T^*M$：秩$n^3$，维数$n + n^3$。$\gamma^1_n$：秩$1$，维数$n + 1$。$\gamma^2(\mathbb{R}^5)$：底空间维数为$2 \cdot 3 = 6$，秩为$2$，因此维数为$8$。$\mathbb{R}^5$中曲面的法丛：秩$3$，维数$5$，与$\mathbb{R}^5$相同，这正是@thm:vbd-tubular所需要的。
:::

::: solution exr:vbd-frames
1. 这些分量构成矩阵
$$ g(p) = \begin{pmatrix} x/r & -y \\ y/r & x \end{pmatrix} , \qquad \det g(p) = \frac{x^2 + y^2}{r} = r > 0 . $$
因此，这两个在$M$上光滑的向量场在每一点构成一组基。
2. $\Phi^{-1}(p, \mathbf{c}) = c^1 X_1 + c^2 X_2$，它在标准标架下的分量为$g(p)\mathbf{c}$。因此$\Psi \circ \Phi^{-1}(p, \mathbf{c}) = (p, g(p)\mathbf{c})$，其中矩阵即上述矩阵，且$\det g = r$。
3. 在单位圆上，第一列是$(\cos\theta, \sin\theta)$，因此环绕数是$1$。由@lem:vbd-winding-homotopy可知，这条回路不能在$\mathrm{GL}(2, \mathbb{R})$内部形变为常值回路。
:::

::: solution exr:vbd-tt2
1. @eq:smf-torus的偏导数$\mathbf{x}_u$和$\mathbf{x}_v$关于$u$和$v$是$2\pi$周期的，因此它们在一点的值与所取的角度无关。在每一点附近，$(u, v)$是一个坐标图，其逆映射$\mathbf{x}$光滑；在这个坐标图中，这两个向量场就是坐标向量场$\partial/\partial u$和$\partial/\partial v$，它们是光滑的。
2. $\mathbf{x}_u = (a + b\cos v)(-\sin u, \cos u, 0)$和$\mathbf{x}_v = b(-\sin v\cos u, -\sin v\sin u, \cos v)$互相垂直，它们的长度$a + b\cos v \ge a - b > 0$和$b$都是正数。因此它们构成每个切平面的一组基，@thm:vbd-frame-trivial适用。
3. 在$T^n$上，向量场$\partial_{\theta_m}$是因子$m$的旋转场，它们光滑，并且在每一点构成$T_p T^n = T_{p_1}S^1 \oplus \dots \oplus T_{p_n}S^1$的一组基。
:::

::: solution exr:vbd-tm-cocycle
1. 在$U_\alpha \cap U_\beta \cap U_\gamma$上，当$\varphi_\gamma(p)$时$\varphi_\alpha \circ \varphi_\gamma^{-1} = (\varphi_\alpha \circ \varphi_\beta^{-1}) \circ (\varphi_\beta \circ \varphi_\gamma^{-1})$。由链式法则，在$\varphi_\gamma(p)$处的雅可比矩阵等于第一个因子在$\varphi_\beta(p)$处的雅可比矩阵与第二个因子在$\varphi_\gamma(p)$处的雅可比矩阵之积，即$g_{\alpha\gamma} = g_{\alpha\beta} \, g_{\beta\gamma}$。另外，$g_{\alpha\alpha}$是恒等映射的雅可比矩阵，即$I$。
2. $h_{\alpha\beta} h_{\beta\gamma} = (g_{\alpha\beta}^{-1})^{\mathsf T}(g_{\beta\gamma}^{-1})^{\mathsf T} = \big( g_{\beta\gamma}^{-1} g_{\alpha\beta}^{-1} \big)^{\mathsf T} = \big( (g_{\alpha\beta} g_{\beta\gamma})^{-1} \big)^{\mathsf T} = h_{\alpha\gamma}$.
3. $\det$对乘法可乘，因此$\det g_{\alpha\beta} \det g_{\beta\gamma} = \det g_{\alpha\gamma}$。对于球极投影坐标图，$\det g_{SN} = -1/\lVert \mathbf{u} \rVert^4$在每个$\mathbf{u} \ne \mathbf{0}$处成立，而不只是在@chk:vbd-definition处成立。事实上，$g_{SN} = (\lVert \mathbf{u} \rVert^2 I - 2\mathbf{u}\mathbf{u}^{\mathsf T})/\lVert \mathbf{u} \rVert^4$由@eq:vbd-ts2-transition得出。分子中的矩阵在$\mathbf{u}$上的特征值为$-\lVert \mathbf{u} \rVert^2$，在$\mathbf{u}^\perp$上的特征值为$\lVert \mathbf{u} \rVert^2$，因此其行列式为$-\lVert \mathbf{u} \rVert^4$。将一个$2 \times 2$矩阵除以$\lVert \mathbf{u} \rVert^4$，相当于把行列式除以$\lVert \mathbf{u} \rVert^8$。因此它在整个重叠区域上为负。第九章解释了这个符号的含义：这两个坐标图具有相反的定向。
:::

::: solution exr:vbd-tautological-rp1
1. $U_1 = \{ [x^1 : x^2] : x^1 \ne 0 \}$和$U_2 = \{ x^2 \ne 0 \}$。它们的重叠部分是那些既不是$x^1$轴也不是$x^2$轴的直线组成的集合。函数$x^1/x^2$在该集合上连续且没有零点。它在$[1 : 1]$和$[1 : -1]$处取相反符号，因此重叠部分不连通。它有两个连通分支$\{ x^1/x^2 > 0 \}$和$\{ x^1/x^2 < 0 \}$，每个都是一段开角度区间的副本。
2. 这就是第1部分中对各分支的描述。
3. 在$h$下，点$(\cos t, \sin t)$映到$[\cos\tfrac{t}{2} : \sin\tfrac{t}{2}]$，且$x^1/x^2 = \cot\tfrac{t}{2}$。这个值在$0 < t < \pi$上为正，即上弧$A$；在$\pi < t < 2\pi$上为负，即下弧$B$。另外$h^{-1}(U_1) = \{ t \ne \pi \}$和$h^{-1}(U_2) = \{ t \ne 0 \}$，即集合$U_2$和$U_1$，是@prop:vbd-mobius的另一种次序。当$+$取在$A$上、$-$取在$B$上时，拉回的上同调类在相差正因子的意义下为@eq:vbd-mobius-cocycle，正如@prop:vbd-tautological-mobius所预测的。
:::

::: solution exr:vbd-pullback-double
1. $f^*E_1$在$q$处的纤维就是$E_1$在$f(q) = (\cos 2s, \sin 2s)$处的纤维，它包含$[2s, 1]$。角$s$只在相差$2\pi$的意义下确定，而$s + 2\pi$给出$[2s + 4\pi, 1] = [2s + 2\pi, -1] = [2s, 1]$。因此$\sigma$是良定义的。它是光滑的，因为局部上$s$是$q$的光滑函数。
2. $\sigma$没有零点，因此由@thm:vbd-frame-trivial可知$f^*E_1$是平凡的。
3. 不对。对于$f(z) = z^3$，一个截面是$q \mapsto (q, [3s, \lambda(s)])$，且$[3s + 6\pi, \lambda] = [3s, -\lambda]$。因此$\lambda(s + 2\pi) = -\lambda(s)$，而$\lambda$由介值定理有一个零点，如@ex:vbd-mobius-section所示。一般地，当且仅当$m$为偶数时，$f(z) = z^m$时的$f^*E_1$是平凡的。
:::

::: solution exr:vbd-normal-level-set
1. 这是@prop:vbd-normal-subbundle的证明，其中用整体映射$F$代替了局部映射。由于$c$是正则值，$DF(p)$的各行在每个$p \in M$处线性无关，并且张成$(\ker dF_p)^\perp = N_pM$。
2. 对于$S^{n-1} = F^{-1}(1)$，其中$\mathbb{R}^n$上的$F = \lvert \mathbf{x} \rvert^2$，标架是$\nabla F = 2p$。对于环面，当$\rho = \sqrt{x^2 + y^2}$和$F = (\rho - 2)^2 + z^2$时，标架是$\nabla F = 2\big( (\rho - 2)x/\rho, \ (\rho - 2)y/\rho, \ z \big)$，它在环面上不为零。
3. 在$s = 0$处，
$$ \mathbf{x}_t \times \mathbf{x}_s = 2\big( \cos t \sin\tfrac{t}{2}, \ \sin t \sin\tfrac{t}{2}, \ -\cos\tfrac{t}{2} \big) , $$
一个长度为$2$的向量。变换$t \mapsto t + 2\pi$改变$\sin\tfrac{t}{2}$和$\cos\tfrac{t}{2}$的符号，因此$\mathbf{N}(t + 2\pi) = -\mathbf{N}(t)$。如果该曲面是正则值$c$的原像$F^{-1}(c)$，那么$\nabla F / \lvert \nabla F \rvert$将是其上的连续单位法向量。函数$t \mapsto \mathbf{N}(t) \cdot \nabla F / \lvert \nabla F \rvert$在$\mathbf{x}(t, 0)$处取值为$\pm 1$，且连续，因此是常数。但它在同一点处的$t$和$t + 2\pi$两点取值相反。
:::

::: solution exr:vbd-tsn-sum
@prop:vbd-ts2-sum的证明可以逐字照搬：如果$v + cp = 0$，其中$v \perp p$且$\lvert p \rvert = 1$，那么$c = 0$且$v = 0$，并且两个纤维的维数都是$n + 1$。由于$NS^n$是以$p \mapsto (p, p)$为标架的平凡线丛，所以$TS^n \oplus NS^n \cong TS^n \oplus \varepsilon^1$是平凡的。因此$TS^n$是稳定平凡的。由@sec:vbd-sections可知，当$n = 1$和$n = 3$时它是平凡的；由八元数可知，当$n = 7$时它是平凡的；而对于其他所有$n \ge 1$，由那里引用的博特—米尔诺—凯瓦雷定理可知它不是平凡的。本章证明$TS^2$不是平凡的。
:::

::: solution exr:vbd-ts3-quaternion
1. $qi = (x_1 + x_2 i + x_3 j + x_4 k)i = -x_2 + x_1 i + x_4 j - x_3 k$，因为$ji = -k$且$ki = j$。同样地，$qj = -x_3 - x_4 i + x_1 j + x_2 k$且$qk = -x_4 + x_3 i - x_2 j + x_1 k$。所以
$$ Y_1 = (-x_2, x_1, x_4, -x_3) , \quad Y_2 = (-x_3, -x_4, x_1, x_2) , \quad Y_3 = (-x_4, x_3, -x_2, x_1) . $$
如同@prop:vbd-ts3-trivial，当$\lvert q \rvert = 1$时$\langle qa, qb \rangle = \operatorname{Re}(qa\bar{b}\bar{q}) = \operatorname{Re}(a\bar{b})$，因此$q, qi, qj, qk$是标准正交的，且$Y_1, Y_2, Y_3$是整体标架。
2. 当$e_m \in \{ i, j, k \}$时$q e_m = (q e_m \bar{q}) q$，而$q e_m \bar{q}$是虚四元数，即$\sum_l A_{lm} e_l$。因此$Y_m = \sum_l A_{lm} e_l q = \sum_l A_{lm} X_l$。
3. 取$q = \cos\alpha + i\sin\alpha$：$qi\bar{q} = i$、$qj\bar{q} = \cos 2\alpha \, j + \sin 2\alpha \, k$和$qk\bar{q} = -\sin 2\alpha \, j + \cos 2\alpha \, k$。所以
$$ A(q) = \begin{pmatrix} 1 & 0 & 0 \\ 0 & \cos 2\alpha & -\sin 2\alpha \\ 0 & \sin 2\alpha & \cos 2\alpha \end{pmatrix} , $$
绕轴$i$旋转角度$2\alpha$。两个坐标系在$q = \pm 1$处重合，相互旋转的速度是$q$运动速度的两倍。
:::

::: solution exr:vbd-tube-curve
1. $(U \cdot T)' = U' \cdot T + U \cdot T' = -(U \cdot T') + U \cdot T' = 0$，因为$T \cdot T = 1$。所以$U \cdot T = 0$。然后$(U \cdot U)' = 2U \cdot U' = -2(U \cdot T')(U \cdot T) = 0$。对于$W$：$W' = T' \times U + T \times U' = T' \times U$，因为$U'$平行于$T$。写出$T' = (T' \cdot U)U + (T' \cdot W)W$，这成立是因为$T' \perp T$。然后$T' \times U = (T' \cdot W)\,W \times U = -(T' \cdot W)\,T$。
2. $U(L)$是一个与$T(L) = T(0)$正交的单位向量，且$U(0), W(0)$是该平面的一组标准正交基。
3. 由唯一性可知，解$U$延展至$L$后满足$U(t + L) = \cos\alpha \, U(t) + \sin\alpha \, W(t)$，且满足$W(t + L) = -\sin\alpha \, U(t) + \cos\alpha \, W(t)$，因为两边都满足同一个线性方程，并在$t = 0$处取相同值。然后
$$ V(t + L) = \cos(\tfrac{\alpha t}{L} + \alpha)\big( \cos\alpha \, U + \sin\alpha \, W \big) - \sin(\tfrac{\alpha t}{L} + \alpha)\big( -\sin\alpha \, U + \cos\alpha \, W \big) = V(t) , $$
由加法公式可知，$V$是$C$上的光滑单位法向量场，且$V, T \times V$是$NC$的一组标准正交标架。
4. 该标架给出平凡化$NC \cong C \times \mathbb{R}^2$，$(p, aV + bZ) \mapsto (p, (a, b))$，其中$Z = T \times V$。它把$NC_\varepsilon$映到$C \times \{ a^2 + b^2 < \varepsilon^2 \}$上，这是$S^1 \times D^2$的一个副本。由@thm:vbd-tubular，$E$将$NC_\varepsilon$微分同胚地映到管状邻域$U_\varepsilon$上，其中$\varepsilon$充分小。
:::

::: solution exr:vbd-line-bundles
1. 在$U_\alpha$上，设$(\Phi_\alpha)$为平凡化，且$\sigma_\alpha = \Phi_\alpha^{-1}(\cdot, 1)$。设$(\psi_\alpha)$是光滑单位分解，满足$\operatorname{supp}\psi_\alpha \subseteq U_\alpha$，这由@thm:pou-partition-exists给出；且$s = \sum_\alpha \psi_\alpha \sigma_\alpha$是局部有限和。在$p \in U_\beta$处，$\Phi_\beta(s(p)) = (p, \sum_\alpha \psi_\alpha(p) g_{\beta\alpha}(p))$，这是各项非负的和，且至少有一项为正。因此$s$没有零点。
2. 如果$L$的过渡函数是$g_{\alpha\beta}$，那么$L \otimes L$具有$g_{\alpha\beta}^2 > 0$，因此1适用。
3. 在$t + 2\pi$处，向量$(\cos\tfrac{t + 2\pi}{2}, \sin\tfrac{t + 2\pi}{2})$是$-(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})$，所以$s_1[t + 2\pi] = [t + 2\pi, -(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})] = s_1[t]$。$s_2$也一样。这两个向量标准正交，所以$s_1, s_2$是全局标架，由@thm:vbd-frame-trivial知$E_1 \oplus E_1$是平凡的。当$t$绕一整圈时，该标架旋转半圈，恰好是每个$E_1$副本所需的扭转。
:::

::: solution exr:vbd-clutching-ts2
1. 从$\varphi_N$到$\bar\varphi_S$的变换是$\rho \circ (\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2)$，其雅可比矩阵为$\rho \, g_{SN}$，因为$\rho$是线性的。在赤道上，
$$ \rho \, c_{TS^2}(\theta) = \begin{pmatrix} -\cos 2\theta & -\sin 2\theta \\ \sin 2\theta & -\cos 2\theta \end{pmatrix} , $$
这相当于角度为$\alpha$的旋转，其中$\cos\alpha = -\cos 2\theta$且$\sin\alpha = \sin 2\theta$，即$\alpha = \pi - 2\theta$。
2. 它的第一列$(\cos(\pi - 2\theta), \sin(\pi - 2\theta))$顺时针转两圈，所以环绕数是$-2$，而旋转的行列式是$1$。
3. $BA$的第一列是$B$作用于$A$的第一列。反射会反转旋转的方向，所以$w(BA) = -w(A)$。$AB$的第一列是$A(B\mathbf{e}_1)$。回路$A(\theta)\mathbf{v}$的环绕数与固定向量$\mathbf{v} \ne \mathbf{0}$无关：沿一条避开$\mathbf{0}$的路径$\mathbf{v}_s$把$\mathbf{e}_1$移到$\mathbf{v}$。回路$A(\theta)\mathbf{v}_s$都避开$\mathbf{0}$，且@lem:vbd-winding-homotopy的证明适用于它们。所以$w(AB) = w(A)$。环绕数的正负取决于读取它的坐标卡定向。
4. $1/u$的导数是$-1/u^2$，在$u = e^{i\theta}$上这等于$-e^{-2i\theta} = e^{i(\pi - 2\theta)}$。乘以$e^{i\alpha}$相当于绕$\alpha$旋转，这与1一致。
:::

::: solution exr:vbd-steenrod
在第一部分，Steenrod 用丛空间$B$、底空间$X$、投影$p$、纤维$Y$以及$Y$的同胚群$G$来定义一个坐标丛。它还有$X$的一个开集覆盖$V_j$和坐标函数$\phi_j \colon V_j \times Y \to p^{-1}(V_j)$。在$x \in V_i \cap V_j$上，映射$g_{ji}(x) = \phi_{j, x}^{-1} \phi_{i, x}$是$G$的元素，且连续依赖于$x$。这些坐标变换在三重交叠上满足$g_{kj}(x) g_{ji}(x) = g_{ki}(x)$，这就是把$G$代入$\mathrm{GL}(k, \mathbb{R})$并交换指标顺序后的@eq:vbd-cocycle。在存在性定理中，他用集合$V_j \times Y$的不交并构造丛空间：通过坐标变换把$x$相同的点粘合起来，这就是@thm:vbd-cocycle的构造。在第二部分，他用两个集合覆盖球面$S^n$，它们的交叠包含赤道$S^{n-1}$。这个丛由赤道$S^{n-1}$上的一个坐标变换确定，Steenrod 把这种映射$T \colon S^{n-1} \to G$称为它的特征映射。对$n = 2$和$G = \mathrm{GL}(k, \mathbb{R})$，这就是@def:vbd-clutching的粘接函数；Steenrod 按特征映射的同伦类来分类$S^n$上的丛，并考虑$G$各连通分支的作用。
:::

::: solution exr:vbd-milnorstasheff
第二节用总空间、底空间、投影以及每个纤维上的向量空间结构来定义实向量丛，并要求局部平凡。首先的例子是平凡丛，光滑流形在欧氏空间中的切丛和法丛，以及$\mathbb{R}P^n$上的典范线丛$\gamma^1_n$，即@def:vbd-tautological的丛。证明对$n \ge 1$，$\gamma^1_n$不平凡，就是@prop:vbd-tautological-nontrivial的证明：一个截面给出$S^n$上的连续函数，满足$t(-x) = -t(x)$；由于$S^n$连通，它必有零点。他们还证明了，秩为$n$的丛平凡，当且仅当它有$n$个在每个点都线性无关的截面，@thm:vbd-frame-trivial。第三节构造新的丛：限制到子集、诱导丛$f^*\xi$、$B_1 \times B_2$上的笛卡尔积$\xi_1 \times \xi_2$，以及 Whitney 和。两个$B$上的丛的 Whitney 和，是$\xi_1 \times \xi_2$通过$d(b) = (b, b)$的对角映射的拉回。它在$b$处的纤维是乘积丛在$(b, b)$处的纤维，即@def:vbd-whitney-sum的和$F_b(\xi_1) \times F_b(\xi_2)$。在局部平凡化中，过渡函数是分块矩阵@eq:vbd-sum-transition，所以两种定义给出同构的丛。
:::

::: solution exr:vbd-compute
1. 从一个样本到下一个样本的真实步长是$4\pi/n$，代码读取的结果在$(-\pi, \pi]$中。对于$n = 5$、$8$和$100$，真实步长小于$\pi$，代码读取正确；$n$个这样的步长之和为$4\pi$，所以输出是$2$。对于$n = 3$，真实步长$4\pi/3$被读作$4\pi/3 - 2\pi = -2\pi/3$，三个这样的步长得到$-2\pi$，所以输出是$-1$。对于$n = 4$，真实步长恰好是$\pi$，即区间的端点。这时两个样本的叉积在精确计算中是$0$，四舍五入后的符号决定步长被读作$\pi$还是$-\pi$。测试运行中的输出是$2.000000$，但这只是巧合，不是可靠答案。对于像这个例子这样以恒定速度转动的回路，规则是$n$必须大于环绕数的两倍。对于其他回路，$n$必须大得多。
2. 回路`func(t float64) Mat2 { return Mul(Mat2{{1, 0}, {0, -1}}, TS2Clutching(1)(t)) }`给出`-2.000000000000`（行列式符号为$1$），对应于$n = 100$，如@exr:vbd-clutching-ts2所示。测试`TestWinding`检查这个值。
3. 回路$R_1 \operatorname{diag}(1, -1) R_1^{-1}$是关于角度为$\theta$的直线的反射，即矩阵$\begin{pmatrix} \cos 2\theta & \sin 2\theta \\ \sin 2\theta & -\cos 2\theta \end{pmatrix}$。它的第一列$(\cos 2\theta, \sin 2\theta)$转两圈，所以`Winding`在$2$处返回，符号为$-1$。它是$-c_{TS^2}$，即粘接函数@eq:vbd-ts2-clutching乘以常矩阵$-I$，后者是旋转角度为$\pi$的旋转。常矩阵的旋转使第一列转过相同的角度，所以不改变环绕数。
:::

::: solution exr:vbd-lean
Mathlib 中的实例`Bundle.Trivial.vectorBundle`证明了该命题，`inferInstance`可以找到它。

```lean
example (B F : Type*) [TopologicalSpace B] [NormedAddCommGroup F] [NormedSpace ℝ F] :
    VectorBundle ℝ F (Bundle.Trivial B F) :=
  Bundle.Trivial.vectorBundle ℝ B F
```

乘积丛在整个$B$上只有一个平凡化`Bundle.Trivial.trivialization B F`。它与自身的坐标变换是$F$的恒等映射，即@ex:vbd-product的常上循环$I$。对于流形$B$，光滑版本是实例`Bundle.Trivial.contMDiffVectorBundle`。
:::
