---
title: 答案与解法
---

## 自测

::: answer chk:larn-opening
1. 取$F_1 = \frac12p_1^2 + U(q^1)$和$F_2 = p_2$。它们依赖于不同的变量对，所以$\{F_1, F_2\} = 0$，且$H = F_1 + \frac12F_2^2$。微分只在$dF_1 = 0$处线性相关，所以$p_1 = 0$。对每个$U$，这个集合都是零测集。
2. 是的：$\{q^1 + p_2, q^2 + p_1\} = \{q^1, p_1\} + \{p_2, q^2\} = 1 - 1 = 0$。
3. 恰好在$F_1, \dots, F_n$线性相关的地方。由于$dH = \sum dF_i$，两组微分在每一点都张成同一个空间。
:::

::: answer chk:larn-level-sets
1. 对于$f_2 > 0$，有两个分支，即平面$p = (f_1, \pm\sqrt{f_2})$，两者都是正则的。对于$f_2 = 0$，只有一个平面$p = (f_1, 0)$。它不是正则的，因为在其上$dF_2 = 2p_2\,dp_2 = 0$。对于$f_2 < 0$，水平集是空集。
2. 临界点是$(\pm1, 0)$（此时$E = 0$）和$(0, 0)$（此时$E = \frac14$）。对于$E = 0$，有两个分支，即两个点，都不是正则的。对于$0 < E < \frac14$，有两条闭曲线，都是正则的。对于$E = \frac14$，只有一个分支，是一个“8”字形，不是正则的。对于$E > \frac14$，有一条闭曲线，它是正则的。
3. 在平衡点处$X_H = 0$，所以$dF_1 = dH = 0$。于是这些微分线性相关，该点不是正则的。
:::

::: answer chk:larn-action
1. 这两个流是$g_1^s(x, y) = (x + s, y)$和$g_2^r(x, y) = (x, y + rx)$。所以$g_1^s \circ g_2^r(x, y) = (x + s, y + rx)$，但$g_2^r \circ g_1^s(x, y) = (x + s, y + rx + rs)$。
2. $g^\tau(x, \theta) = (x + \tau_1, \theta + \tau_1 + \tau_2)$. 这是 $(x, \theta)$ 对于 $\tau_1 = 0$ 和 $\tau_2 \in 2\pi\mathbb{Z}$ 的内容。
3. 轨道是直线，且不是开集。轨道映射$\mathbb{R} \to \mathbb{R}^2$不是局部微分同胚，因为维数不同。
:::

::: answer chk:larn-lattices
1. 不成立。如果它是离散的，那么对某个$\mathbb{Z}v$有$v$。这时用整数$m, n$，$1 = mv$和$\sqrt2 = nv$都成立，于是$\sqrt2 = n/m$是有理数。该命题不适用。由@exr:larn-lean可知该群是稠密的。
2. $(1, 1)$和$(0, 2)$。确实，$(2, 0) = 2(1, 1) - (0, 2)$，而这两个向量线性无关。
3. $S^2$上的两个可交换向量场是完备的，因为$S^2$是紧致的。如果它们在每一点都线性无关，那么$S^2$将微分同胚于$T^2$。这是不对的，因为$H^1(S^2) = 0$而$H^1(T^2) \cong \mathbb{R}^2$（@prop:drc-torus）。所以，$S^2$上的两个可交换向量场在某一点线性相关。
:::

::: answer chk:larn-theorem
1. 它是共振的，其中$z = (1, 1, -1)$。没有轨道是稠密的。也没有轨道是闭合的：周期$T$需要$T \in 2\pi\mathbb{Z}$和$\sqrt2\,T \in 2\pi\mathbb{Z}$。每个轨道的闭包是一个二维环面，在它上面$\varphi_1 + \varphi_2 - \varphi_3$是常数。
2. 例如$A = \begin{pmatrix} -1 & 1 \\ 3 & -2 \end{pmatrix}$，其中$\det A = -1$。事实上，$-2 + 3 = 1$且$6 - 6 = 0$。
3. $\nu$是非共振的。由@prop:larn-weyl可知，时间平均等于在环面上的平均，即$\frac12 \cdot \frac12 = \frac14$。
:::

::: answer chk:larn-actions
1. 在水平集上，$\theta$绕一圈，$M$是常数。所以$I = \frac1{2\pi}\int_0^{2\pi}M\,d\theta = M$，且$H = I^2/(2mr_0^2)$。
2. 在$H$的轨道上，两个角度都增加$2\pi$。由@prop:larn-action-well-defined得$\oint\lambda = 2\pi(I_1 + I_2) = 2\pi(f_1 + f_2)$。
3. $\varphi_1$变为$-\varphi_1$，$I_1$变为$-I_1$。这对应变换$A = \operatorname{diag}(-1, 1, \dots, 1)$。
:::

::: answer chk:larn-angles
1. 由$\nu = dE/dI = 1 + 2I$得$(1 + 2I)^2 = 1 + 4E$。所以$T = 2\pi/\sqrt{1 + 4E}$。
2. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$和$(A^{-1})^{\mathsf T} = \begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix}$。所以$I' = (I_1, I_2 - I_1)$和$E = \nu_1I'_1 + \nu_2(I'_1 + I'_2) = (\nu_1 + \nu_2)I'_1 + \nu_2I'_2$。频率是$A\nu$。
3. 水平集是一个矩形，两边长分别为$\ell$和$2\sqrt{2mE}$，所以$I = \ell\sqrt{2mE}/\pi$。于是$2\pi\,dI/dE = \ell\sqrt{2m/E}$。速度是$\sqrt{2E/m}$，走过长度$2\ell$所需的时间是$2\ell\sqrt{m/(2E)} = \ell\sqrt{2m/E}$。
:::

::: answer chk:larn-examples
1. 这些作用量是$p_1, p_2$和$E = \frac12(I_1^2 + I_2^2)$。所以$\nu(I) = I$，行列式为$1$。该系统是非退化的。当$z_1p_1 + z_2p_2 = 0$对某些整数成立、且这些整数不全为$0$时，该环面是共振的。
2. 对圆形轨道，由@ex:larn-central可知$dH$和$dM$线性相关。对稳定的圆形轨道，水平集的分支是一个圆，而不是二维环面。
3. 轨道是绕中心的椭圆。在$\theta$转一圈的过程中，距离有两个极小值。所以$\theta$在一个径向周期内的增量是$\pi$，且$\nu_\theta/\nu_r = \frac12$。
:::

## 练习题

::: solution exr:larn-two-oscillators
$F_1 = \frac12(p_1^2 + (q^1)^2)$和$F_2 = \frac12(p_2^2 + 4(q^2)^2)$依赖于不同的坐标对，所以$\{F_1, F_2\} = 0$。还有$H = F_1 + F_2$，所以$\{F_i, H\} = 0$。当且仅当$q^1 = p_1 = 0$时$dF_1 = 0$，当且仅当$q^2 = p_2 = 0$时$dF_2 = 0$。当两者都不为零时，它们线性无关，因为它们用到的是不同的坐标。所以它们只在两个平面的并集上线性相关，而该并集的测度为零。

当$f_1 > 0$、$f_2 = 0$时，水平集是圆$p_1^2 + (q^1)^2 = 2f_1$，其中$q^2 = p_2 = 0$。它紧致且连通，但不是正则的，其维数是$1$，而不是$2$。
:::

::: solution exr:larn-oscillator-action
水平$H = E$是一个半轴为$\sqrt{2E/(m\nu^2)}$和$\sqrt{2mE}$的椭圆。其面积为$\pi \cdot 2E/\nu$。因此$I = E/\nu$和$T = 2\pi\,dI/dE = 2\pi/\nu$。

对于$n$个振子，设$F_i$为第$i$个振子的能量。满足所有$f_i > 0$的环面$F = f$是$n$个这样的椭圆的乘积。曲线$\gamma_i$绕第$i$个椭圆走一圈，在它上面$\sum_jp_j\,dq^j$只等于$p_i\,dq^i$。所以$I_i = f_i/\nu_i$且$E(I) = \sum_i\nu_iI_i$。
:::

::: solution exr:larn-closed-orbits
$\varphi(t) = (\varphi_1 + t, \varphi_2 + t/2)$。这个式子模$2\pi$等于$\varphi(0)$，当且仅当$t \in 2\pi\mathbb{Z}$且$t/2 \in 2\pi\mathbb{Z}$，即$t \in 4\pi\mathbb{Z}$。周期是$4\pi$。在这段时间内，$\varphi_1$绕两圈，$\varphi_2$绕一圈。

取 $\varphi' = (\varphi_2, \varphi_1 - 2\varphi_2)$。矩阵 $A = \begin{pmatrix} 0 & 1 \\ 1 & -2 \end{pmatrix}$的行列式为 $-1$，且 $A\nu = (\frac12, 1 - 1) = (\frac12, 0)$。
:::

::: solution exr:larn-central-involution
$M_z$的偏导数是$\partial_{q^1} = p_2$、$\partial_{q^2} = -p_1$、$\partial_{p_1} = -q^2$、$\partial_{p_2} = q^1$。对$H$，它们是$\partial_{q^i} = U'(r)q^i/r$和$\partial_{p_i} = p_i/m$。所以
$$ \{M_z, H\} = p_2\frac{p_1}m - p_1\frac{p_2}m - \Bigl( -q^2\,\frac{U'q^1}r + q^1\,\frac{U'q^2}r \Bigr) = 0 . $$
:::

::: solution exr:larn-commuting
*1.* 在$x \in \mathcal{T}$处有$dF_j(X_{F_i}) = \pm\{F_j, F_i\} = 0$，所以由@lem:larn-regular-component得$X_{F_i}(x) \in \ker dF_x = T_x\mathcal{T}$。映射$u \mapsto \omega(u, \cdot)$是同构，它把$X_{F_i}$映到$dF_i$。$dF_i$线性无关，所以$n$个向量$X_{F_i}$也线性无关。由于$\dim T_x\mathcal{T} = n$，它们构成一组基。

*2.* 由@prop:cano-bracket-fields，得$[X_{F_i}, X_{F_j}] = -X_{\{F_i, F_j\}} = -X_0 = 0$。

*3.* 这些向量场限制在嵌入子流形$\mathcal{T}$上仍是光滑场。它们的括号是$N$上括号的限制，所以是$0$。紧致流形上的光滑向量场由@thm:vff-compact-complete可知是完备的。所以@thm:vff-commuting-flows适用于$\mathcal{T}$，且各流可交换。

*4.* 与第1部分相同，$dF_j(X_H) = 0$，所以$X_H$与$\mathcal{T}$相切。由第1部分，$X_H = \sum_ia_iX_{F_i}$在$\mathcal{T}$上成立，其中$a_i$是函数。由坐标图中的克拉默法则可知它们是光滑的。同样有$[X_{F_j}, X_H] = -X_{\{F_j, H\}} = 0$。由括号的乘积法则，
$$ 0 = [X_{F_j}, X_H] = \sum_i(X_{F_j}a_i)\,X_{F_i} + \sum_ia_i[X_{F_j}, X_{F_i}] = \sum_i(X_{F_j}a_i)\,X_{F_i} . $$
所以$X_{F_j}a_i = 0$对所有$i, j$成立，即在$\mathcal{T}$上$da_i = 0$。由于$\mathcal{T}$连通，$a_i$是常数。
:::

::: solution exr:larn-open-orbit
设$x \in Y$，它的轨道为$\mathcal{O}_x = \{g^\tau(x)\}$。轨道映射$\Theta_x(\tau) = g^\tau(x)$满足$d\Theta_x(e_i) = X_i$。这些是$n = \dim Y$维空间中的$n$个线性无关向量。所以对每个$\tau$，$d\Theta_x$是同构，由@thm:inverse-function可知$\Theta_x$是局部微分同胚。因此它是开映射，$\mathcal{O}_x$是开集。这一步用到$\dim Y = n$。

两个轨道要么相等，要么互不相交。所以$Y \setminus \mathcal{O}_x$是其他轨道的并集，且是开集。现在$Y$是互不相交的两个开集$\mathcal{O}_x \ne \varnothing$和$Y \setminus \mathcal{O}_x$的并集。由于$Y$是连通的，第二个集合为空集。
:::

::: solution exr:larn-lagrangian
由@prop:larn-commuting可知，$T_x\mathcal{T}$有基$X_{F_i}(x)$，且$\omega(X_{F_i}, X_{F_j}) = \{F_i, F_j\} = 0$。所以$\omega_x$在$T_x\mathcal{T}$上为零。

设 $\omega_x(u, w) = 0$ 对所有 $w \in T_x\mathcal{T}$ 成立。由 $w = X_{F_i}$ 得 $dF_i(u) = \omega(X_{F_i}, u) = 0$ 对所有 $i$ 成立。因此 $u \in \ker dF_x = T_x\mathcal{T}$。

设$x$是正则的，且$\{G, F_i\} = 0$对所有$i$成立。则$\omega_x(X_G, X_{F_i}) = 0$对所有$i$成立。$X_{F_i}(x)$的张成空间是$\ker dF_x$，因为两者的维数都是$n$，且$dF_j(X_{F_i}) = 0$。由第二步，$X_G(x)$在这个张成空间中，所以$X_G = \sum c_iX_{F_i}$在$x$处成立。因此$dG = \sum c_i\,dF_i$在$x$处成立。
:::

::: solution exr:larn-period
*第一种方法。* 取 $F_1 = H$，得 $f = E$。对于 $n = 1$，晶格 $\Gamma(E) \subset \mathbb{R}$是满足 $\tau$且具有 $g^\tau(x) = x$的所有时刻构成的集合，因此其正生成元是周期 $T(E)$。曲线 $\gamma$具有 $v = T$，沿运动方向运行。由 @eq:larn-action-derivative得 $dI/dE = T/(2\pi)$。

*第二种方法。* 用作用量-角度变量$\varphi' = \nu$，其中$\nu = E'(I)$。由于在水平集上$dH \ne 0$且$H = E(I)$，有$\nu \ne 0$。角度在闭曲线上是模$2\pi$的坐标，所以运动首次闭合发生在$\lvert\nu\rvert t = 2\pi$时。如果$\gamma$沿运动方向取正向，那么$\nu > 0$，且$T = 2\pi/E'(I) = 2\pi\,dI/dE$。
:::

::: solution exr:larn-separatrix
分界线的能量是上平衡点的能量$\nu^2$。所以$\frac12p^2 = \nu^2(1 + \cos q) = 2\nu^2\cos^2(q/2)$且$p = \pm2\nu\cos(q/2)$。面积为
$$ 2\int_{-\pi}^\pi2\nu\cos\frac q2\,dq = 16\nu , $$
作用量是$8\nu/\pi \approx 2.546\,\nu$。分界线的能量比最低点高$2\nu^2$。具有此能量的线性振子的作用量是$2\nu^2/\nu = 2\nu$。单摆的作用量更大，因为能量相同时它的水平曲线更宽：$1 - \cos q < \frac12q^2$对$q \ne 0$成立。
:::

::: solution exr:larn-central-actions
@eq:larn-radial-action中根号内是$2m(E + k/r) - (M^2 + 2mc)/r^2$。这是把开普勒问题表达式中的$M$换成$\tilde M = \sqrt{M^2 + 2mc}$后的式子。所以由@prop:larn-kepler-degenerate得$I_r = k\sqrt{m/(-2E)} - \tilde M$，其中$-mk^2/(2\tilde M^2) < E < 0$。取$s(I_\theta) = \sqrt{I_\theta^2 + 2mc}$和$G = I_r + s(I_\theta)$，得到
$$ E(I_r, I_\theta) = -\frac{mk^2}{2G^2} , \qquad \nu_r = \frac{mk^2}{G^3} , \qquad \nu_\theta = \frac{mk^2}{G^3}\,s'(I_\theta) , \qquad \frac{\nu_\theta}{\nu_r} = \frac M{\sqrt{M^2 + 2mc}} . $$
记$E = e(G)$。则$\partial_r^2E = e''$、$\partial_r\partial_\theta E = e''s'$和$\partial_\theta^2E = e''s'^2 + e's''$。行列式是$e''\,e'\,s''$。这里$e' = mk^2G^{-3} \ne 0$、$e'' = -3mk^2G^{-4} \ne 0$，并且$s'' = 2mc\,(I_\theta^2 + 2mc)^{-3/2}$，它不等于$0$，其中$c \ne 0$。
:::

::: solution exr:larn-discrete-second
$\Gamma$的每个元素都是$u_1, \dots, u_d$的组合，因为$d$已尽可能大。有界集只包含$\Gamma$的有限多个元素。因此，对每个$j$，所描述的元素的集合是有限的。它包含$u_j$，所以非空，且$v_j$存在。设$\delta_j \in (0, 1]$的系数为$c_j$。用$u_1, \dots, u_d$表示$v_1, \dots, v_d$的矩阵是三角矩阵，对角元为$\delta_j > 0$。因此，$v_j$线性无关。

我们对$j$归纳，证明每个形如$\sum_{i \le j}c_iu_i$的$\gamma \in \Gamma$都是$v_1, \dots, v_j$的整系数线性组合。当$j = 0$时，有$\gamma = 0$。当$j \ge 1$时，减去整数倍$mv_j$，取整数$m$，使$u_j$的系数落入$[0, \delta_j)$。再减去$u_1, \dots, u_{j - 1}$的整数倍，使它们的系数落入$[0, 1)$。结果为$\Gamma$中的元素。其中$u_j$的系数小于$\delta_j$，由$v_j$的选取可知它为$0$。因此$\gamma - mv_j$具有形式$\sum_{i \le j - 1}c_iu_i$，归纳假设适用。
:::

::: solution exr:larn-tori-second
*这些形式是闭的。* 对$1$-形式$\alpha$和场，有$d\alpha(X, Z) = X(\alpha(Z)) - Z(\alpha(X)) - \alpha([X, Z])$。当$\alpha^i$和$X_j, X_k$时，函数$\alpha^i(X_j)$是常数，且$[X_j, X_k] = 0$。因此$d\alpha^i(X_j, X_k) = 0$，且$X_j$张成每个切空间。

*曲线。* 设$c \colon [0, 1] \to Y$是一条分段光滑曲线，满足$c(0) = x_0$，设$\tau(s) \in \mathbb{R}^n$的分量为$\int_0^s\alpha^i(c'(r))\,dr$。则$c' = \sum_i\tau_i'X_i(c)$。由@eq:larn-orbit-map，曲线$g^{\tau(s)}(x_0)$满足相同的微分方程，起点也相同。由唯一性得$c(s) = g^{\tau(s)}(x_0)$。特别地，$c(1) = \Theta(\tau(1))$。

*映射。* 对$x \in Y$，选取一条从$x_0$到$x$的曲线$c$。它存在，因为$Y$连通。这也说明$\Theta$是满射。若另一条曲线给出$\tilde\tau(1)$，则$\Theta(\tau(1)) = x = \Theta(\tilde\tau(1))$，从而$\tau(1) - \tilde\tau(1) \in \Gamma$。所以$\Upsilon(x) = \tau(1)$模$\Gamma$良定义，且$\Theta(\Upsilon(x)) = x$。反之，曲线$s \mapsto g^{s\sigma}(x_0)$满足$\alpha^i(c') = \sigma_i$，所以$\Upsilon(\Theta(\sigma)) = \sigma$模$\Gamma$。因此$\Upsilon$是映射$\mathbb{R}^n/\Gamma \to Y$的逆，该映射属于$\Theta$。

*光滑性。* 在一点附近，闭形式$\alpha^i$是光滑函数的微分。因此，$\Upsilon$在该点附近由光滑函数给出，其微分为线性无关的$\alpha^1, \dots, \alpha^n$。由@lem:larn-stabilizer-discrete和@prop:larn-discrete-subgroups，把$\Gamma$的一个基扩充为$\mathbb{R}^n$的一个基，可将$\mathbb{R}^n/\Gamma$与$T^d \times \mathbb{R}^{n - d}$等同。映射$\Upsilon$是双射，也是局部微分同胚，因此是微分同胚。
:::

::: solution exr:larn-two-degrees
在紧致曲面$\mathcal{T}$上，有$\mathbb{R}^2$的作用$g^\tau$、满射且为局部微分同胚的映射$\Theta$，以及闭离散群$\Gamma$（@prop:larn-action，@lem:larn-open-orbit，@lem:larn-stabilizer-discrete）。$\Gamma \ne \{0\}$，否则$\Theta$将是$\mathbb{R}^2$到紧致空间的同胚。有界集只包含$\Gamma$的有限多个元素，因此$\Gamma$中存在最短的$v \ne 0$。于是对$0 < s < 1$，有$sv \notin \Gamma$，所以$C$是一条闭曲线，且对$0 \le s < 1$恰好走一遍。若$sv \in \Gamma$，则$s$是整数。

*首次回归。* 设$R$是满足$g^{rw}(x_0) \in C$的$r > 0$组成的集合。假设$R$为空。则$\Theta(sv + rw)$决定$r$，也决定$s$模$1$：若两个这样的点相等，则$r$的两个值之差属于$R$或$0$。于是$\mathcal{T}$将与$S^1 \times \mathbb{R}$同胚，而后者不是紧致的。所以$R$非空。它有最小元素$r_1$。事实上，$C$紧致，所以$R$中元素的极限满足该条件。小的$r > 0$不在$R$中：若$g^{rw}(x_0) = g^{sv}(x_0)$且$\lvert s\rvert \le \frac12$，则$rw - sv \in \Gamma \setminus \{0\}$。当$r \to 0$时，这些元素有界，因此只有有限多个。但$w$的系数$r$会取无穷多个值。

*环面。* 对某个$c$，有$g^{r_1w}(x_0) = g^{-cv}(x_0)$，所以$u = r_1w + cv$属于$\Gamma$。设
$$ \Psi(\varphi_1, \varphi_2) = \Theta\Bigl( \frac{\varphi_1}{2\pi}v + \frac{\varphi_2}{2\pi}u \Bigr) . $$
它在两个角度上的周期都是$2\pi$，是满射，也是局部微分同胚。设$sv + ru \in \Gamma$。减去$u$的整数倍后，得到$0 \le r < 1$。于是$g^{rr_1w}(x_0) = g^{-(s + rc)v}(x_0) \in C$且$rr_1 < r_1$，因此$r = 0$。再得$sv \in \Gamma$，且$s$是整数。所以$\Psi$在$T^2$上是单射，并且是从$T^2$到$\mathcal{T}$的微分同胚。

*运动。* 由@prop:larn-commuting，$X_H = a_1X_{F_1} + a_2X_{F_2}$成立，其中系数为常数。运动为$g^{ta}(x)$。取$a = \frac{\nu_1}{2\pi}v + \frac{\nu_2}{2\pi}u$时，它为$\varphi(t) = \varphi(0) + t\nu$。
:::

::: solution exr:larn-action-angle-one
设$\mathcal{T}$是$H = E_0$的紧致正则分量，它是一条闭曲线，设$T_0$是其周期。其上的运动是周期的，因为带有无零点场的紧致连通曲线就是一条闭轨道。由@prop:larn-discrete-subgroups，这是$n = 1$时的@lem:larn-open-orbit。选取$x_0 \in \mathcal{T}$和光滑的$\sigma$，满足$H(\sigma(E)) = E$和$\sigma(E_0) = x_0$（@thm:sie-submersion-sections）。设$G(t, E) = \Phi_t(\sigma(E))$。它在$[-T_0, 2T_0] \times \{E_0\}$附近有定义且光滑。由于$H$沿流为常数，$dH(\partial_t) = 0$且$dH(\partial_E) = 1$。所以
$$ (G^*\omega)(\partial_t, \partial_E) = \omega(X_H, dG(\partial_E)) = dH(dG(\partial_E)) = 1 , $$
也就是$G^*\omega = dt \wedge dE$。因此$G$是局部微分同胚。

*周期。* $G(T_0, E_0) = \sigma(E_0)$。在$(T_0, E_0)$附近，映射$G$有光滑逆，且它在$\sigma(E)$处的值为$(T(E), E)$，其中$T$是光滑函数。因此，$\sigma(E)$的轨道经过时间$T(E)$后闭合。这是$E$在$E_0$附近的最小周期。否则存在$E_k \to E_0$，其周期满足$T_k \le \frac12T(E_k)$。某个子列的极限是时间$s$，满足$0 \le s \le \frac12T_0$和$G(s, E_0) = \sigma(E_0)$，所以$s = 0$。但$G$在$(0, E_0)$附近是单射，矛盾。

*变量。* 令
$$ I(E) = \frac1{2\pi}\int_{E_0}^ET(s)\,ds + \text{const} , \qquad \varphi = \frac{2\pi t}{T(E)} . $$
于是$d\varphi \wedge dI = \bigl( \frac{2\pi}T\,dt + (\dots)\,dE \bigr) \wedge \frac T{2\pi}\,dE = dt \wedge dE = \omega$。点$(t, E)$和$(t + T(E), E)$的像相同，因此$\varphi$是模$2\pi$的角度。从$(\varphi, I)$到相平面的映射在$S^1 \times D$上是单射，因为$T(E)$是最小周期，而$E$是$H$的值。该映射是局部微分同胚，所以是到某个包含$\mathcal{T}$的开集上的微分同胚。由于$E$仅依赖于$I$和$dI/dE = T/(2\pi) > 0$，有$\varphi' = 2\pi/T = dE/dI$和$I' = 0$。若$\omega = -d\lambda$，则$I$与$\frac1{2\pi}\oint\lambda$相差一个常数。事实上，由斯托克斯定理，两个不同水平上$\oint\lambda$之差等于它们之间$dt \wedge dE$的积分，即$\int T\,dE$。
:::

::: solution exr:larn-top
这里$I_1$和$I_3$是@def:rigb-heavy-top的主转动惯量，不是作用量。

当$0 < \theta < \pi$时，欧拉角$(\varphi, \theta, \psi)$是$SO(3)$的坐标，且由@eq:rigb-top-integrals，有$p_\varphi = M_z$、$p_\psi = M_3$。由@eq:rigb-top-energy
$$ H = \frac{p_\theta^2}{2I_1} + \frac{(p_\varphi - p_\psi\cos\theta)^2}{2I_1\sin^2\theta} + mgl\cos\theta + \frac{p_\psi^2}{2I_3} . $$
$\varphi$和$\psi$都不出现在$H$中。因此在$\{p_\varphi, H\} = \{p_\psi, H\} = \{p_\varphi, p_\psi\} = 0$处。函数$H$、$M_3$和$M_z$在整个$T^*SO(3)$上光滑，它们的泊松括号也光滑。满足$0 < \theta < \pi$的集合稠密，所以由连续性，这些括号处处为零。

满足$\theta \in \{0, \pi\}$的旋转组成的集合，在三维流形$SO(3)$中是两个圆的并集。它在$T^*SO(3)$中的原像测度为零。在其他点，$dH$、$dp_\varphi$、$dp_\psi$线性相关只可能在$\partial H/\partial p_\theta = p_\theta/I_1 = 0$时发生。这个集合的测度也为零。因此该陀螺是刘维尔可积系统。更确切地说，满足$0 < \theta < \pi$的相关点都有$p_\theta = 0$和$\partial H/\partial\theta = 0$。这些就是稳定进动。

在睡眠状态，轴是竖直的，角动量为$M_3\mathbf{e}_3$。$M_z$的流使刚体和它的角动量绕空间的竖直轴转动，$M_3$的流使刚体绕自身的轴转动。在睡眠状态，两者作用相同：都使刚体绕竖直轴转过角度$s$，而角动量作为空间中的矢量保持不变。因此在那里$X_{M_z} = X_{M_3}$，且$dM_z = dM_3$。
:::

::: solution exr:larn-delaunay
给定形式的$\omega$是@eq:larn-canonical，其中$\varphi = (\ell, g, h)$和$I = (\Lambda, M, M_3)$，且$H$只依赖于$I$。$\Lambda, M, M_3$两两处于对合，因为在正则坐标中动量的泊松括号为零。它们线性无关。在给定开集中，它们的水平集是紧致连通的$T^3$形环面。所以，在每个环面附近，这些就是作用-角变量。

频率映射是$\nu = (mk^2/\Lambda^3, 0, 0)$。它的第一个分量不是$0$。因此$\langle z, \nu\rangle = 0$恰好对$z_1 = 0$成立，所有环面都是共振的。每条轨道是使$\ell$变化、而$g$和$h$保持不变的圆。它是闭的，所以它本身就是最小的闭集。矩阵$\partial\nu_i/\partial I_j$只有一个元素不是$0$，所以系统是退化的。

设 $\lambda = \sum p_i\,dq^i$。则 $\eta = \lambda - \Lambda\,d\ell - M\,dg - M_3\,dh$是闭的，因为 $d\lambda = -\omega$。$(\Lambda, M, M_3)$的取值集合是连通的，且曲线 $\gamma_j$在两个环面上是同伦的。因此由 @thm:drc-homotopy-invariance可知，$\oint_{\gamma_j}\eta$对所有环面都是同一个常数。故 $\frac1{2\pi}\oint_{\gamma_1}\lambda = \Lambda + \text{const}$，同样地，对 $M$和 $M_3$也成立。
:::

::: solution exr:larn-liouville-note
*(a)* 由 @thm:implicit-function可知，方程 $F(q, p) = a$在点附近有光滑解 $p = w(q, a)$。固定 $a$时，图像 $q \mapsto (q, w(q, a))$ 是水平集 $M_a$ 的一个开子集。它的所有点都是正则的。由 @prop:larn-lagrangian可知，$\omega$在它上面恒为零。因此 $d(\sum w_i\,dq^i)$——即 $d\lambda = -\omega$ 拉回到该图像上的形式——等于 $0$。由 @thm:drc-poincare-lemma可知，这个闭形式在 $q$ 的一个球上是恰当的。从固定点 $q_0$ 出发沿各线段积分，得到一个函数；由 @lem:li-differentiate-under可知，这个函数关于 $(q, a)$ 是光滑的。

（b）所以 $S(t, q, a) = \int_{q_0}^q\sum w_i\,dq^i - E(a)t$，加上一个关于 $a$ 的函数。沿具有 $F = a$ 的运动，有 $p = w(q(t), a)$ 和 $(q^i)' = \partial H/\partial p_i$。$\partial S/\partial a_j$ 沿此运动的导数是
$$ \frac d{dt}\frac{\partial S}{\partial a_j} = \sum_i\frac{\partial w_i}{\partial a_j}\,\frac{\partial H}{\partial p_i} - \frac{\partial E}{\partial a_j} . $$
对$H(q, w(q, a)) = E(a)$关于$a_j$求导，得到$\sum_i\frac{\partial H}{\partial p_i}\frac{\partial w_i}{\partial a_j} = \frac{\partial E}{\partial a_j}$。因此，导数是$0$。

*(c)* $\partial S/\partial a_j$关于 $q^i$ 的导数是 $\partial w_i/\partial a_j$。矩阵 $(\partial w_i/\partial a_j)$ 是 $(\partial F_i/\partial p_j)$ 的逆矩阵，因此它的行列式不为 $0$。由 @thm:implicit-function可知，方程 $\partial S/\partial a_j(t, q, a) = b_j$ 在点附近把 $q$ 确定为 $t$ 的光滑函数。结合 $p = w(q, a)$，这便是通解，其中有 $2n$ 个常数 $a$ 和 $b$。
:::

::: solution exr:larn-ellipsoid
*(a)* 这个力垂直于 $\mathcal{E}$，而 $x$ 处的法线是 $Bx$。因此有 $x'' = -\mu Bx$，其中 $\mu$ 是一个函数。对 $\langle Bx, x\rangle = 1$ 求两次导：$\langle Bx, x'\rangle = 0$，以及 $\langle Bx', x'\rangle + \langle Bx, x''\rangle = 0$。令 $P = \langle Bx', x'\rangle$，$R = \langle Bx, Bx\rangle > 0$。则 $P = \mu R$，$\mu = P/R$。

*(b)* $P' = 2\langle Bx', x''\rangle = -2\mu\langle Bx', Bx\rangle$，以及 $R' = 2\langle Bx, Bx'\rangle$。所以 $P' = -\mu R' = -PR'/R$，$(PR)' = P'R + PR' = 0$。因此 $J = PR$ 是常数。

*(c)* 这里 $n = 2$。度量把 $T^*\mathcal{E}$ 与数对 $(x, x')$ 的集合等同起来，并且 $H = \frac12\lvert x'\rvert^2$。由 (b) 知，$\{J, H\} = 0$。因此 $H$ 和 $J$ 对合，而它们线性相关的点集测度必为零。

固定 $x$，改变 $x' \in T_x\mathcal{E}$。若 $dH$ 和 $dJ$ 在 $(x, x')$ 处线性相关，则两个二次型 $\lvert x'\rvert^2$ 和 $\langle Bx', x'\rangle$ 在平面 $T_x\mathcal{E}$ 上的导数在 $x'$ 处也线性相关。若 $B$ 限制在这个平面上不是度量的倍数，则这种情况只在 $x'$ 沿两条主轴时发生。这两条主轴是平面内的两条直线。

假设它是倍数，即 $\langle By, y\rangle = c\lvert y\rvert^2$ 对 $y \perp Bx$ 成立。那么形式 $\langle(B - c)y, y\rangle$ 在 $\mathbb{R}^3$ 上在一个平面上为零。因此它是两个线性形式的乘积。这样的乘积的矩阵是奇异的，它没有两个正特征值，也没有两个负特征值。所以 $c$ 是中间的特征值 $1/a_2$。形式 $(\frac1{a_1} - c)y_1^2 - (c - \frac1{a_3})y_3^2$ 恰好在两个平面上为零。所以 $Bx$ 的方向除符号外只有一种可能，这样的点 $x$ 共有四个。

所以相关的点要么位于这四个点之上，要么位于其余每个切平面内的两条直线上。由富比尼定理可知，这个集合的测度为零。该系统是可积的。满足 $H = E > 0$ 的水平集是紧的，因为 $\mathcal{E}$ 是紧的，且 $\lvert x'\rvert$ 是固定的。因此每个正则连通分支都是一个环面 $T^2$，其上的测地流是准周期的。
:::

::: solution exr:larn-compute-period
三步平均法给出 $K = 1.854075$，以及 $T = 4K = 7.416299$。@ex:larn-pendulum 的表格显示了这些步骤。当节点数为 $64$ 时，$2\pi\,dI/dE$ 在 $E = 0$ 处与 $4K$ 的差约为：当 $h = 10^{-2}$ 时为 $3.1 \cdot 10^{-5}$，当 $h = 10^{-3}$ 时为 $3.1 \cdot 10^{-7}$，当 $h = 10^{-4}$ 时为 $3.1 \cdot 10^{-9}$。所以误差的性态像 $h^2$。当 $h$ 小得多时，大小为 $10^{-16}/h$ 的舍入误差就显现出来。包 `actionangle` 中的函数 `PeriodFromAction` 执行这一步，它的测试会检查这些值。
:::

::: solution exr:larn-lean
Mathlib 给出了另一种说法：$\mathbb{R}$ 的子群要么稠密，要么是循环群。该假设排除了第二种情况。

```lean
example (G : AddSubgroup ℝ) (h : ¬ IsAddCyclic G) : Dense (G : Set ℝ) := by
  exact G.dense_or_isCyclic.resolve_right h
```
:::
