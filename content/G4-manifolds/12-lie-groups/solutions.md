---
title: 答案与解法
---

## 自我检验

::: answer chk:lgp-lie-groups
1. 矩阵$(x, y, z)$与矩阵$(x', y', z')$的乘积是矩阵$(x + x', y + y', z + z' + xy')$，矩阵$(x, y, z)$的逆是矩阵$(-x, -y, xy - z)$。两者均为多项式，因此该群是定义在流形$\mathbb{R}^3$上的李群。
2. $(1 + i)(1 + j) = 1 + i + j + k$和$(1 + j)(1 + i) = 1 + i + j - k$。两者的范数都是$2 = \sqrt{2} \cdot \sqrt{2}$。
3. $L_{(a, b)}(x, y) = (ax, by)$的微分是$\operatorname{diag}(a, b)$，所以有$E_1 = x \, \partial/\partial x$和$E_2 = y \, \partial/\partial y$。
:::

::: answer chk:lgp-matrix-groups
1. $6$、$8$和$9$。
2. 取$a = b = c = d = \frac{1}{2}$时，矩阵是$\frac{1}{2}\begin{pmatrix} 1 + i & -1 - i \\ 1 - i & 1 - i \end{pmatrix}$，行列式为$\frac{1}{4}\big( (1 + i)(1 - i) + (1 + i)(1 - i) \big) = 1$。
3. 这两个集合是开的、不交的，并且覆盖$\mathrm{GL}_n(\mathbb{R})$。第二个是第一个在$A \mapsto \operatorname{diag}(-1, 1, \dots, 1) A$这个同胚下的像，所以它也连通。单位分支是$\det > 0$。
:::

::: answer chk:lgp-lie-algebra
1. $L_a(x) = ax$，所以左不变向量场是$c \, x \, \partial/\partial x$。当$c = 1$时，经过$1$的积分曲线满足$x' = x$，所以它是$e^t$。
2. $\mathbf{a} \times \mathbf{b} = (0, -1, 1)$，而这两个矩阵的交换子是$\mathbf{w} = (0, -1, 1)$的矩阵$\hat{\mathbf{w}}$。
3. $EF = \operatorname{diag}(1, 0)$和$FE = \operatorname{diag}(0, 1)$，所以$EF - FE = H$。
:::

::: answer chk:lgp-exponential
1. $\operatorname{diag}(e^t, e^{-t})$和$\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$，因为第二个矩阵的平方是$0$。
2. $\gamma(t) = (1, t)$：由@eq:lgp-affine、$(1, s)(1, t) = (1, s + t)$和$\gamma'(0) = \partial/\partial b$。
3. 不对。它的迹是$-2$；由@prop:lgp-sl2-not-onto的证明，迹为$-2$的指数只能是$-I$。
:::

::: answer chk:lgp-closed-subgroups
1. 对$\mathbf{x} \in \mathbb{R}^3$，有$R \hat{\mathbf{w}} R^{\mathsf{T}} \mathbf{x} = R(\mathbf{w} \times R^{\mathsf{T}}\mathbf{x}) = R\mathbf{w} \times RR^{\mathsf{T}}\mathbf{x} = R\mathbf{w} \times \mathbf{x}$。
2. 若对一切$t$，$e^{tX}$都是上三角矩阵，且对角元为$1$，则它在$t = 0$处的导数$X$是严格上三角矩阵。反过来，$e^{tcE} = I + tcE$。因此，李代数由$E$张成。
3. 是的：$e^{i\theta} \mapsto R_{2\theta}$是光滑且乘性的。它的导数将$i$映射到$2J_2$，其核是$\{1, -1\}$。
:::

::: answer chk:lgp-actions
1. 轨道是$\{0\}$，稳定子是$SO(2)$；还有圆周$\lVert x \rVert = r > 0$，其稳定子平凡。每个圆周是$SO(2)/\{I\}$，该点是$SO(2)/SO(2)$。
2. $\operatorname{Im}\frac{az + b}{cz + d} = \frac{\operatorname{Im} z}{|cz + d|^2} > 0$，并且映射的复合对应矩阵的乘法。方程$ai + b = i(ci + d)$给出$a = d$和$b = -c$，其中$a^2 + b^2 = 1$，它是旋转矩阵。维数之差为$3 - 1 = 2$。
3. $\exp(tv_1) = (e^t, 0)$按$x \mapsto e^t x$作用，生成元是$V_1 = x \, \partial/\partial x$。$\exp(tv_2) = (1, t)$按$x \mapsto x + t$作用，生成元是$V_2 = \partial/\partial x$。那么$[V_1, V_2] = -\partial/\partial x = -V_2$，而$[v_1, v_2] = v_2$，正如@sec:lgp-actions所述。
:::

::: answer chk:lgp-su2-so3
1. $q = \cos\frac{\pi}{4} + \sin\frac{\pi}{4} j$给出绕$e_2$旋转$\pi/2$的矩阵。取$a = c = 1/\sqrt{2}$和$b = d = 0$后，@eq:lgp-rotation-matrix得到行依次为$(0, 0, 1)$、$(0, 1, 0)$、$(-1, 0, 0)$的矩阵，它把$e_1$映到$-e_3$，把$e_3$映到$e_1$。
2. $\pm\mathbf{n}$给出绕$\mathbf{n}$旋转$\pi$，而$\pm 1$给出恒等变换。
3. 由于$\mathbf{n}^2 = -1$，曲线$\varphi \mapsto \cos\varphi + \sin\varphi \, \mathbf{n}$是$S^3$的一个一参数子群，其速度为$\mathbf{n}$，如同$e^{i\varphi}$。因此它是$\exp(\varphi\mathbf{n})$。由@thm:lgp-su2-so3的第2部分以及@eq:lgp-rodrigues、$\rho(\exp(\frac{\theta}{2}\mathbf{n})) = R(\mathbf{n}, \theta) = \exp(\theta\hat{\mathbf{n}})$和$d\rho_1(\frac{\theta}{2}\mathbf{n}) = \theta\hat{\mathbf{n}}$可知。
:::

::: answer chk:lgp-link-g2
1. $RK_1 - K_1R = E_{23} + E_{32} = K_2$，并且$K_1K_2 - K_2K_1 = E_{12} - E_{21} = -R$，其中$E_{ij}$是在$(i, j)$位置放$1$的矩阵。
2. $[K_2 - R, K_2 + R] = 2[K_2, R] = -2[R, K_2] = 2K_1$是$H$的像。
3. 矩阵$\operatorname{diag}(Q, 1)$，其中$Q \in O(2)$。其中$\det Q = -1$的是绕$e_3$的平面反射，会改变定向。
:::

## 习题

::: solution exr:lgp-so4-dimension
矩阵$E_{ij} - E_{ji}$与$i < j$构成$\mathfrak{so}(4)$的一个基，共包含$\binom{4}{2} = 6$个。$\dim U(2) = 4$。群$SL(2, \mathbb{C})$由$\mathrm{GL}_2(\mathbb{C})$中通过复方程$\det = 1$（两个实方程）割出，其实维数为$8$，因此其维数是$6$。群$SO(4)$与$U(2)$是紧群，因为它们是矩阵的闭且有界的集合。$SL(2, \mathbb{C})$不是紧群，因为它包含对所有$t > 0$的$\operatorname{diag}(t, 1/t)$。
:::

::: solution exr:lgp-so3-commutator
$\mathbf{a} \times \mathbf{b} = (2 \cdot (-1) - 0 \cdot 1, \ 0 \cdot 0 - 1 \cdot (-1), \ 1 \cdot 1 - 2 \cdot 0) = (-2, 1, 1)$。这两个矩阵的乘积给出$\hat{\mathbf{a}}\hat{\mathbf{b}} - \hat{\mathbf{b}}\hat{\mathbf{a}} = \begin{pmatrix} 0 & -1 & 1 \\ 1 & 0 & 2 \\ -1 & -2 & 0 \end{pmatrix}$，当$\mathbf{w} = (-2, 1, 1)$时它是$\hat{\mathbf{w}}$。
:::

::: solution exr:lgp-rotation-exp
由$J_2^{2m} = (-1)^m I$和$J_2^{2m+1} = (-1)^m J_2$，得$e^{tJ_2} = \cos t \, I + \sin t \, J_2 = R_t$。于是$e^{sJ_2}e^{tJ_2} = e^{(s + t)J_2}$，因为$sJ_2$和$tJ_2$可交换；而$R_t = I$当且仅当$t \in 2\pi\mathbb{Z}$。
:::

::: solution exr:lgp-gl-bracket
取$g = \begin{pmatrix} p & q \\ r & s \end{pmatrix}$，在坐标$(p, q, r, s)$下，$A^L = (0, p, 0, r)$和$B^L = (q, 0, s, 0)$为分量。于是$D B^L \, A^L = (p, 0, r, 0)$和$D A^L \, B^L = (0, q, 0, s)$，所以$[A^L, B^L] = (p, -q, r, -s)$。这就是$gH$，其中$H = AB - BA = \operatorname{diag}(1, -1)$。对右不变场，$A^R = (r, s, 0, 0)$和$B^R = (0, 0, p, q)$，所以$[A^R, B^R] = (0, 0, r, s) - (p, q, 0, 0) = (-p, -q, r, s)$，即$-Hg$。符号相反。
:::

::: solution exr:lgp-log-rotation
1. 由@lem:smf-axis，在$0 \le \theta \le \pi$下，$R = R(\mathbf{n}, \theta)$。由@eq:lgp-rodrigues得$\operatorname{tr} R = 3 + (1 - \cos\theta) \operatorname{tr} K^2 = 3 - 2(1 - \cos\theta) = 1 + 2\cos\theta$，因为$\operatorname{tr} K^2 = -2$。这些条件排除了$\theta = 0$和$\theta = \pi$。项$I$和$K^2$是对称的，$K$是反对称的，所以$R - R^{\mathsf{T}} = 2\sin\theta \, K$。
2. 该矩阵的列是$e_2, e_3, e_1$，迹是$0$，所以$\cos\theta = -\frac{1}{2}$，$\theta = 2\pi/3$。然后$R - R^{\mathsf{T}} = \hat{\mathbf{w}}$，其中$\mathbf{w} = (1, 1, 1)$；又有$\mathbf{n} = (1, 1, 1)/\sqrt{3}$。
:::

::: solution exr:lgp-det-diagonal
由级数得$e^A = P e^D P^{-1}$，所以$\det e^A = \det e^D = \prod e^{d_i} = e^{\sum d_i} = e^{\operatorname{tr} D} = e^{\operatorname{tr} A}$。有$n$个互异特征值的矩阵是可对角化的；每个矩阵都是这类矩阵的极限，这可由稍微改动其三角形式对角线上的元素得到。$\det e^A$和$e^{\operatorname{tr} A}$都连续依赖于$A$，所以该恒等式在闭包上成立，而闭包就是整个$M(n, \mathbb{C})$。
:::

::: solution exr:lgp-unitary-sphere
1. 每个单位向量$z$都是某个酉矩阵的最后一列：用格拉姆-施密特方法将它扩充为$\mathbb{C}^n$的一组标准正交基。若$Ae_n = e_n$，则其余各列与$e_n$正交，所以$A = \operatorname{diag}(B, 1)$，其中$B \in U(n - 1)$。
2. $n^2 - (n - 1)^2 = 2n - 1$.
3. 由@eq:lgp-su2可知，一个$SU(2)$矩阵由其第一列$(\alpha, \beta)$确定，而第一列可以是$\mathbb{C}^2$中的任意单位向量。因此$A \mapsto Ae_1$是一个双射$SU(2) \to S^3$，且$e_1$的稳定子是$\{I\}$。
:::

::: solution exr:lgp-section
1. $A$保持$e_1$不动，并把$e_2 \mapsto e_3$和$e_3 \mapsto -e_2$分别映到，因此$\operatorname{tr} A = 1$、$A_{32} = 1$和$A_{23} = -1$。然后$a = \frac{1}{2}\sqrt{2}$、$b = 2/(4a) = \frac{1}{2}\sqrt{2}$和$c = d = 0$。所以$s(A) = (1 + i)/\sqrt{2} = \cos\frac{\pi}{4} + \sin\frac{\pi}{4} i$，正如定理的第2部分对$\mathbf{n} = i$和$\theta = \pi/2$所给出的。
2. 在$M(3, \mathbb{R})$中满足$1 + \operatorname{tr} A > 0$的开集上，公式@eq:lgp-section是光滑的，因为平方根在$(0, \infty)$上是光滑的，并且$4a > 0$。所以$s$是某个光滑映射在子流形$V_I$上的限制。
3. 如果$S$存在，那么$t \mapsto S(\gamma(t))$就是$\gamma$的一个连续提升，定义在$q_0 = S(I)$上，并且在$t = 2\pi$处取值为$S(I)$。提升$q_0 \tilde{\gamma}(t)$也从$q_0$开始，所以由@lem:lgp-lifting的唯一性，二者一致。但$q_0 \tilde{\gamma}(2\pi) = -q_0 \ne q_0$。
:::

::: solution exr:lgp-right-invariant
有$R_{(c, d)}(a, b) = (ac, ad + b)$，所以$v_1^R(c, d) = c \, \partial/\partial a + d \, \partial/\partial b$和$v_2^R = \partial/\partial b$。由@prop:vff-bracket-coordinates，$[v_1^R, v_2^R] = -\partial/\partial b = -v_2^R$，而$[E_1, E_2] = E_2$。对一般情形，有$\iota \circ L_g = R_{g^{-1}} \circ \iota$，且$d\iota_e = -\mathrm{id}$，因为$\iota(\exp tv) = \exp(-tv)$。所以$d\iota_g\big( v^L(g) \big) = d(R_{g^{-1}})_e(-v) = -v^R(g^{-1})$：场$v^L$与$-v^R$是$\iota$相关的。由@thm:vff-bracket-jacobi第4项，$[v, w]^L$与$[-v^R, -w^R] = [v^R, w^R]$是$\iota$相关的，它也与$-[v, w]^R$是$\iota$相关的。所以$[v^R, w^R] = -[v, w]^R$。
:::

::: solution exr:lgp-gl2-not-onto
1. 有$-I = e^{\pi J_2}$，其中$J_2$来自@exr:lgp-rotation-exp。若$X$有实特征值$\lambda$，则$e^X$有特征值$e^\lambda > 0$，所以$e^X \ne -I$。
2. $X$与$X$的每一幂都可交换，因此也与$e^X = g$可交换。由于$g = -I + E$，它与$E$可交换。写$X = \begin{pmatrix} p & q \\ r & s \end{pmatrix}$，关系$XE = EX$给出$r = 0$和$p = s$，所以$X = pI + qE$。
3. 于是$e^X = e^p(I + qE)$，其中特征值$e^p > 0$。但$g$有特征值$-1$。
:::

::: solution exr:lgp-so4
1. $|p x \bar{q}| = |x|$，所以$F_{(p, q)}$是正交的，且$F_{(p, q)}F_{(p', q')}(x) = pp' x \bar{q}' \bar{q} = F_{(pp', qq')}(x)$。其元素是多项式，且$\det F = 1$在连通的$S^3 \times S^3$上成立，因为它在$(1, 1)$处为$1$。
2. 若对所有$x$都有$p x \bar{q} = x$，则由$x = 1$得$p = q$，于是$p$与所有$x$可交换，所以$p = \pm 1$。核为$\{(1, 1), (-1, -1)\}$。
3. 导数对纯$u$和纯$w$是$(u, w) \mapsto (x \mapsto ux - xw)$。若对所有$x$都有$ux = xw$，则由$x = 1$得$u = w$，于是$u$与所有$x$可交换，所以$u = 0$。所以导数是从维数为$6$的空间到维数为$6$的空间$\mathfrak{so}(4)$的单射。
:::

::: solution exr:lgp-closed-real
1. 这个集合是$\mathbb{R}$的线性子空间，所以它是$\{0\}$或$\mathbb{R}$。
2. 若存在$x_k \in H$，满足$x_k \ne 0$和$x_k \to 0$，则对每个$t$，取$m_k$为$t/x_k$的整数部分，则数$m_k x_k$属于$H$，并趋于$t$。所以$t \in H$，第1部分中的集合是$\mathbb{R}$。所以在第一种情形$H \cap (-\varepsilon, \varepsilon) = \{0\}$，$H$是离散的。若$H \ne \{0\}$，令$c$为最小正元素，它存在，因为$H$是闭的且离散的。对$h \in H$有$h - c\lfloor h/c \rfloor \in H \cap [0, c)$，所以它等于$0$，从而$H = c\mathbb{Z}$。在第二种情形$H = \mathbb{R}$。
3. $S^1$的闭子群在$t \mapsto e^{it}$下的原像$H$是$\mathbb{R}$中的闭集，它包含$2\pi\mathbb{Z}$。所以$H = \mathbb{R}$或$H = c\mathbb{Z}$，其中$2\pi = mc$，而像为$S^1$或$m$阶循环群。
:::

::: solution exr:lgp-lie1888
1. $e^{tE}$以$x \mapsto x + t$作用，$e^{tH}$以$x \mapsto e^{2t}x$作用，$e^{tF}$以$x \mapsto x/(tx + 1)$作用。它们在$t = 0$处的导数分别为$1$、$2x$和$-x^2$。
2. 在直线上$[f\,\partial/\partial x, g\,\partial/\partial x] = (fg' - gf')\,\partial/\partial x$。所以$[V_E, V_H] = 2V_E$、$[V_F, V_H] = -2V_F$和$[V_E, V_F] = -2x\,\partial/\partial x = -V_H$。每一个都是@eq:lgp-sl2-brackets中括号的$-V$，即左作用的符号。
3. $[x^2\,\partial/\partial x, x^3\,\partial/\partial x] = (3x^4 - 2x^4)\,\partial/\partial x = x^4\,\partial/\partial x$，它不在该张成空间中。
:::

::: solution exr:lgp-vonneumann1929
1. $\gamma$在$\gamma(0) = I$处连续，且$\log$的定义域是$I$的一个邻域。
2. 有$\gamma(t/2)^2 = \gamma(t)$，而$2\log\gamma(t/2)$和$\log\gamma(t)$都是$\gamma(t)$的小对数，所以由$\exp$在$0$附近的单射性，二者相等。由归纳法得$\log\gamma(t/2^k) = 2^{-k}\log\gamma(t)$，进而$\log\gamma(mt/2^k) = m 2^{-k} \log\gamma(t)$，而$m/2^k \le 1$，因为$\gamma(mt/2^k) = \gamma(t/2^k)^m$保持在$I$附近。
3. 固定一个很小的$t_0$，令$A = \log\gamma(t_0)/t_0$。则$\gamma(s) = e^{sA}$对$s = rt_0$成立，其中$r$在$[0, 1]$中是二进有理数；由连续性，对所有$s \in [0, t_0]$成立；由同态性质，对所有$s$成立。
:::

::: solution exr:lgp-hamilton1844
1. 对$q = a + v$，其中$v$为纯虚四元数，$q\bar{q} = (a + v)(a - v) = a^2 - v^2 = a^2 + |v|^2$。所以$q \cdot \bar{q}/|q|^2 = 1$。
2. 写$p = a + bi + cj + dk$和$q = e + fi + gj + hk$，并展开$|p|^2 |q|^2 = |pq|^2$。$pq$的实部是$ae - bf - cg - dh$，其余部分给出欧拉恒等式$(a^2 + b^2 + c^2 + d^2)(e^2 + f^2 + g^2 + h^2) = (ae - bf - cg - dh)^2 + (af + be + ch - dg)^2 + (ag - bh + ce + df)^2 + (ah + bg - cf + de)^2$。
3. 对$q = a + v$，$q^2 = a^2 - |v|^2 + 2av$。若$q^2 = -1$，则$av = 0$且$a^2 - |v|^2 = -1$。情形$v = 0$给出$a^2 = -1$，这不可能，所以$a = 0$且$|v| = 1$。
:::

::: solution exr:lgp-rodrigues1840
1. 有$\cos\frac{\theta}{2}(1 + \tan\frac{\theta}{2}\mathbf{n}) = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$，且@thm:lgp-su2-so3的第2部分适用。
2. 由@eq:lgp-pure-product得$q_2 q_1 = c_1 c_2 (1 + \mathbf{r}_2)(1 + \mathbf{r}_1) = c_1 c_2 (1 - \mathbf{r}_2 \cdot \mathbf{r}_1 + \mathbf{r}_1 + \mathbf{r}_2 + \mathbf{r}_2 \times \mathbf{r}_1)$，其中$c_i = \cos\frac{\theta_i}{2}$。其向量部分除以实部得$\mathbf{r}$。
3. 由$\mathbf{r}_1 = e_1$和$\mathbf{r}_2 = e_2$得$\mathbf{r} = e_1 + e_2 - e_3$。所以$\tan\frac{\theta}{2} = \sqrt{3}$，即绕$(1, 1, -1)/\sqrt{3}$旋转$2\pi/3$。
:::

::: solution exr:lgp-compute
1. 对$\mathbf{w} = (1, 2, 2)$，两个矩阵在约$10^{-15}$的精度内一致。对$t = 10, 100, 1000$，差异约为$2 \cdot 10^{-14}$、$2 \cdot 10^{-13}$和$10^{-12}$。误差来自反复平方，大约与$\lVert t\mathbf{w} \rVert$成正比，且始终远低于任何可见误差。
2. 在$\mathbb{C}^2$的实坐标$(x_1, y_1, x_2, y_2)$下，这些坐标由@sec:lgp-matrix-groups的坐标重排得到，$\operatorname{diag}(i, -i)$的实形式是块矩阵$\operatorname{diag}(J_2, -J_2)$，其指数为$\operatorname{diag}(R_t, R_{-t})$。它首次在$t = \pi$处等于$-I$，并首次在$t = 2\pi$处等于$I$；程序在搜索的步长精度内找到这些点。
3. 对种子为$7$的随机矩阵，两边都是$1.82005310643$，相对差异接近$6 \cdot 10^{-15}$。对$q = \frac{1}{2}(1 + i - j + k)$，$q$和$-q$的矩阵完全一致，因为每个元素都是两个坐标的乘积。
:::

::: solution exr:lgp-lean
```lean
import Mathlib.Geometry.Manifold.Instances.Sphere
open scoped Manifold ContDiff

example : LieGroup (𝓡 1) ω Circle := inferInstance

example : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => z⁻¹) :=
  contMDiff_inv (𝓡 1) ω

example (w : Circle) : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => w * z) :=
  contMDiff_const.mul contMDiff_id
```
该实例由`inferInstance`得出，来自证明其成立的球面文件。逆运算由`contMDiff_inv`保证，这在任意李群中均成立。左平移是常值映射与恒等映射的乘积，因此`ContMDiff.mul`适用。该文件已对照Mathlib进行验证。
:::
