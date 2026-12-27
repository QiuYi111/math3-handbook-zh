---
title: 答案与解法
---

## 自我检测

::: answer chk:linm-opening
1. $46.217 - 7.647 \cdot 4 = 15.63$ 英里每加仑。
2. 残差向量与列空间正交，而全1向量位于其中。所以 $\mathbf{1}^{\mathsf T} e = \sum_i e_i = 0$。
3. 重量的系数衡量的，是当重量增加而其他预测变量保持不变时，拟合值的变化。重量与马力的相关系数为0.865，因此模型中包含马力后，部分重量的影响会转移到马力上。
:::

::: answer chk:linm-computing
1. 若$X = U \Sigma V^{\mathsf T}$，则$X^{\mathsf T} X = V \Sigma^2 V^{\mathsf T}$，其奇异值为$\sigma_i^2$。因此其条件数为$\sigma_1^2/\sigma_p^2 = \kappa_2(X)^2$。
2. 这里$m = 1$和$v = 1$，所以$\kappa + 1/\kappa = 3$和$\kappa = (3 + \sqrt 5)/2 \approx 2.618$。
3. 截距发生变化，因为它变成了在平均重量处的拟合值。斜率和残差不变，因为列空间相同。
:::

::: answer chk:linm-basis
1. $3 + 1 + 4 = 8$.
2. 它固定基函数的组合，因此拟合结果线性地依赖于系数。对于最小二乘法而言，重要的只是$\beta$中的线性。
3. $B_{j,3}$仅在$(t_j, t_{j+4})$上非零，因此满足$j = 2, 3, 4, 5$的B-样条。
:::

::: answer chk:linm-categorical
1. 六：截距、$d_{\mathrm E}$、$d_{\mathrm J}$、$x$、$x d_{\mathrm E}$和$x d_{\mathrm J}$。再加入第七个指标$d_{\mathrm{USA}}$及其乘积，列就会线性相关，因为$d_{\mathrm{USA}} + d_{\mathrm E} + d_{\mathrm J} = \mathbf{1}$，与$x$相乘后也成立。
2. 一辆日本车和一辆同样重量的美国车：日本车每加仑可多行驶 2.327 英里。
3. 在第一部分，移位把$x d_g$改变$d_g$的某个倍数，而这个倍数位于列空间中，因此列空间和拟合结果都不变。在第二部分，指示变量缺失，所以$x d_g - c\, d_g$离开了原来的列空间。
:::

::: answer chk:linm-diagnostics
1. 残差对拟合值作图时，若呈系统性的弯曲，就说明曲线关系没设对，并伴有残差符号的连续出现。残差方差不等时，残差带状区域的宽度会变化，宽窄不一，呈漏斗状。
2. Cook 距离随残差和杠杆值（@eq:ols-cook-formula）的增大而增大。一辆接近预测变量均值的汽车，杠杆值较小，所以即使残差很大，对拟合的影响也不大。
3. $e^{-0.35} - 1 = -0.295$，因此$y$大约下降了29.5%。
:::

::: answer chk:linm-robust
1. $\rho_2(1) = 0.5$，$\rho_2(5) = 2 \cdot 5 - 2 = 8$和$\psi_2(5) = 2$。
2. 残差的标准差本身会被异常值拉高，于是这些异常值会落在损失函数的二次部分内。MAD 的崩溃点接近$1/2$，所以少数异常值不会使它改变很多。
3. 满足$\lvert r_i \rvert \le c$的点，即落在损失函数二次部分内的点。
:::

::: answer chk:linm-quantile
1. $\rho_{0.9}(2) = 1.8$ 和 $\rho_{0.9}(-2) = 0.2$。
2. $n\tau = 1.5$不是整数，因此唯一的最小值点是$y_{(2)} = 2$。
3. 由@eq:linm-quantile-count，对下面的数$b$有$b \le 25 \le b + 3$。因此$b$是 22、23、24 或 25 之一。
:::

## 解法

::: solution exr:linm-spline-dim
次数为$k$、有$K$个结点的样条有$k + 1 + K$个系数（@prop:linm-spline-dimension），即$3 + 1 + 5 = 9$。基函数为$1, x, x^2, x^3, (x - \xi_1)_+^3, \ldots, (x - \xi_5)_+^3$。线性样条有$1 + 1 + 5 = 7$个系数。
:::

::: solution exr:linm-huber-value
对于$\lvert r \rvert > 1.5$，$\rho_c(r) = 1.5 \lvert r \rvert - 1.125$。所以数值为$4.875$、$0.5$、$0.125$和$3.375$，其和为$8.875$。$\psi_c$的值为$-1.5$、$-1$、$0.5$和$1.5$，对应的权重为$0.375$、$1$、$1$和$0.5$。注意$w_i r_i = \psi_c(r_i)$。
:::

::: solution exr:linm-median-compute
排序后的数值中，$y_{(196)} = 22.5$，$y_{(197)} = 23.0$。由于$n/2 = 196$是整数，$[22.5, 23.0]$中的每个$q$都使$\sum_i \lvert y_i - q \rvert$达到最小，最小值为 2557.4。通常的中位数 22.75 就是其中一个。取均值 23.45 时得到 2565.9。对$\tau = 0.1$，$n\tau = 39.2$，所以使目标最小的取值是$y_{(40)} = 14.0$。有 33 个数小于 14.0，有 52 个数不超过 14.0，且$33 \le 39.2 \le 52$。14 处有很多重复值，所以这个区间很宽。
:::

::: solution exr:linm-centring
利用$T = n(1 + v + m^2)$和$D = n^2 v$，特征值为$\lambda_{1,2} = \frac12 \bigl( T \pm \sqrt{T^2 - 4D} \bigr)$。所以
$$ \kappa_2(X) = \sqrt{\frac{\lambda_1}{\lambda_2}} = \frac{1 + v + m^2 + \sqrt{(1 + v + m^2)^2 - 4v}}{2\sqrt v} , $$
较大的根是$\kappa^2 - \frac{1 + v + m^2}{\sqrt v} \kappa + 1 = 0$，即@eq:linm-centring。函数$\kappa \mapsto \kappa + 1/\kappa$在$\kappa \ge 1$时递增，所以$\kappa_2$在$(1 + v + m^2)/\sqrt v$取最小时最小，即在$m = 0$处。对于中心化并按$s$缩放的$x$，方差为$s^2 v$，所以$\kappa + 1/\kappa = (1 + s^2 v)/(s\sqrt v) = s\sqrt v + 1/(s\sqrt v)$，该式等于 2 当且仅当$s\sqrt v = 1$。于是$\kappa = 1$。若权重以磅为单位，则$\sqrt v = 848.3$，中心化后$\kappa_2 = 848.3$。以 1000 磅为单位时，$\sqrt v = 0.8483$和$\kappa_2 = 1/0.8483 = 1.179$。
:::

::: solution exr:linm-huber-convex
当$\lvert r \rvert < c$时，$\rho_c'(r) = r$；当$\lvert r \rvert > c$时，$\rho_c'(r) = c \operatorname{sign}(r)$。在$r = \pm c$处，两段的函数值都是$c^2/2$，斜率都是$\pm c$，所以$\rho_c$在该处也可微，且$\rho_c' = \psi_c$。函数$\psi_c$连续、非减，并以$c$为界。一元可微函数若导数非减，则是凸函数。每个$\beta \mapsto \rho_c(y_i - x_i^{\mathsf T}\beta)$都是仿射映射的复合，是凸函数，所以$F$作为它们的和也是凸函数。它的梯度是$-\sum_i \psi_c(y_i - x_i^{\mathsf T}\beta)\, x_i$。可微凸函数的图像在其切平面之上，即$F(\beta') \ge F(\beta) + \nabla F(\beta)^{\mathsf T} (\beta' - \beta)$。所以若$\nabla F(\beta) = 0$，则对一切$\beta'$都有$F(\beta') \ge F(\beta)$。反之，可微函数在极小值点处的梯度为 0。这就是@eq:linm-huber-equations。
:::

::: solution exr:linm-breakdown-median
替换$k = \lceil n/2 \rceil$和$m < k$的数值。则$n - m > n/2$个旧数值保留，且它们都位于$[a, b]$，即旧数据的取值范围之内。新数据的中位值，其严格一侧最多有$\lfloor n/2 \rfloor$个数值。若它高于$b$，则所有$n - m > n/2$个旧数值都将低于它，中位值将高于超过一半的数据。因此，中位值及其平均值位于$[a, b]$。无论替换哪些数值，中位数始终有界。

现在把$k$个数换成一个大数$t$。当$n = 2k - 1$为奇数时，中间值$y_{(k)}$是$k$个值之一；一旦$t$超过原有数据，它就成了$t$，所以中位数是$t$。当$n = 2k$为偶数时，值$t$占据位置$k + 1, \ldots, 2k$，所以两个中间值一个是旧值，一个是$t$，中位数至少是$t/2 + a/2$。两种情形下，它都随$t$趋于$\infty$。所以$\varepsilon^* = k/n$。
:::

::: solution exr:linm-quantile-lp-write
变量是$(\beta_0^+, \beta_1^+, \beta_0^-, \beta_1^-, u_1, u_2, u_3, v_1, v_2, v_3) \ge 0$。取$X = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix}$时，约束为$[X \ {-X} \ I \ {-I}]\, z = (1, 0, 4)$，目标值为$(0, 0, 0, 0, \frac12, \frac12, \frac12, \frac12, \frac12, \frac12)$。由@thm:linm-quantile-lp，某条最优直线经过其中两点。过$(0, 1)$和$(1, 0)$的直线为$1 - x$，在第三点处的残差为 5。过$(1, 0)$和$(2, 4)$的直线为$-4 + 4x$，在$x = 0$处的残差为 5。过$(0, 1)$和$(2, 4)$的直线为$1 + 1.5x$，在$x = 1$处的残差为$-2.5$。所以中位数直线为$1 + 1.5x$，绝对残差之和为 2.5，目标值为$1.25$。最小二乘直线为$\frac16 + 1.5x$，残差为$\frac56$、$-\frac53$和$\frac56$，绝对值之和为$\frac{10}{3} \approx 3.33$。
:::

::: solution exr:linm-irls-general
@thm:linm-irls-descent 的证明仅利用了 $g$ 在 $(0, \infty)$ 上关于 $g'(r^2) = \rho'(r)/(2r) = \frac12 w(r)$ 的凹性和可微性。凹函数 $g$ 的切线不等式给出 $\rho(r) \le \rho(r_0) + \frac12 w(r_0)(r^2 - r_0^2)$。对 $i$ 求和得到一个带权重的二次型 $G \ge F$，其权重为 $G(\beta^t) = F(\beta^t)$，该二次型在步长下被最小化，得到 $F(\beta^{t+1}) \le G(\beta^{t+1}) \le G(\beta^t) = F(\beta^t)$。有限极限 $w(0)$ 表明每个残差的权重为 0，由于所有权重均为正且 $X$ 的秩为 $p$，矩阵 $X^{\mathsf T} W X$ 为正定矩阵，因此该步长是唯一的。

对 Huber 损失，定理的证明表明$g$是凹的，且$w = \min(1, c/\lvert r \rvert)$。对$\rho(r) = \sqrt{1 + r^2} - 1$，$g(u) = \sqrt{1 + u} - 1$满足$g''(u) = -\frac14 (1 + u)^{-3/2} < 0$，且$w(r) = 1/\sqrt{1 + r^2}$。对$\rho(r) = \log(1 + r^2)$，$g(u) = \log(1 + u)$满足$g'' = -(1 + u)^{-2} < 0$，且$w(r) = 2/(1 + r^2)$。最后这个损失不是凸的，所以 IRLS 仍会下降，但可能停在局部极小值处。
:::

::: solution exr:linm-quantile-subgradient
函数$\rho_\tau$是凸的：当$u > 0$时导数为$\tau$，当$u < 0$时为$\tau - 1$，在 0 处的次微分为$[\tau - 1, \tau]$。由 C4 第 2 章的法则，$F_\tau$在$\beta$处的次微分是$-\sum_i d_i x_i$的集合，其中$d_i = \tau$（若$r_i > 0$）、$d_i = \tau - 1$（若$r_i < 0$）、$d_i \in [\tau - 1, \tau]$（若$r_i = 0$）。凸函数在$\beta$处取最小值，当且仅当 0 是其在该处的次梯度，也就是当且仅当对这样的$d$有$X^{\mathsf T} d = 0$。令$a = d + (1 - \tau)\mathbf{1}$。则$a_i = 1$（当$r_i > 0$），$a_i = 0$（当$r_i < 0$），$a_i \in [0, 1]$（当$r_i = 0$），于是$X^{\mathsf T} d = 0$变为$X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$。

如果$X$有一列全为 1，则方程的对应行为$\sum_i a_i = (1 - \tau) n$。这个和至少等于线上方的点数$A$，至多等于上方及线上的点数。所以$A \le (1 - \tau)n \le n - B$，其中$B$是线上点数，由此得$B \le n\tau$；又有$(1 - \tau)n \ge A = n - B - Z$，其中$Z$是在线上点数，由此得$n\tau \le B + Z$。这就是@eq:linm-quantile-count。
:::

::: solution exr:linm-quantile-dual
写成标准形式，@eq:linm-quantile-lp中的$A = [X \ {-X} \ I \ {-I}]$、$b = y$和$c = (0, 0, \tau\mathbf{1}, (1 - \tau)\mathbf{1})$分别为上述各项。@def:lpsx-dual的对偶问题是最大化$y^{\mathsf T} d$，约束为$A^{\mathsf T} d \le c$。四个分块分别给出$X^{\mathsf T} d \le 0$、$-X^{\mathsf T} d \le 0$、$d \le \tau\mathbf{1}$和$-d \le (1 - \tau)\mathbf{1}$。前两个说明$X^{\mathsf T} d = 0$，后两个说明$\tau - 1 \le d_i \le \tau$。于是$a = d + (1 - \tau)\mathbf{1}$满足$0 \le a_i \le 1$和$X^{\mathsf T} a = X^{\mathsf T} d + (1 - \tau) X^{\mathsf T}\mathbf{1} = (1 - \tau)X^{\mathsf T}\mathbf{1}$。

对$X = \mathbf{1}$，约束是$\sum_i a_i = (1 - \tau)n$，目标$y^{\mathsf T} a$减去常数后，在权重移向最大的$y_i$时最大。所以最优的$a$把$a_i = 1$赋给最大的那些值，直到用完总和$(1 - \tau)n$。若$\tau \le (R_i - 1)/n$，则$(1 - \tau)n \ge n - R_i + 1$，所以权重 1 赋给最大的$n - R_i + 1$个值，而$y_i$是其中之一。所以$a_i = 1$。若$\tau \ge R_i/n$，则$n - R_i$个较大的值就用完了总和，所以$a_i = 0$。介于两者之间时，较大的$n - R_i$个值权重为 1，且$a_i = (1 - \tau)n - (n - R_i) = R_i - n\tau$。所以
$$ \int_0^1 a_i(\tau)\, d\tau = \frac{R_i - 1}{n} + \int_{(R_i - 1)/n}^{R_i/n} (R_i - n\tau)\, d\tau = \frac{R_i - 1}{n} + \frac{1}{2n} = \frac{R_i - 1/2}{n} . $$
:::

::: solution exr:linm-bases-same
展开$(x - y)^k = \sum_{r=0}^{k} \binom{k}{r} x^r (-y)^{k-r}$。马尔登恒等式两边都是关于$y$的多项式，所以它们关于$y^{k-r}$的系数相等。右边的系数是$\sum_j c_{j,r} B_{j,k}(x)$，其中$c_{j,r}$是$\psi_j(y)$中$y^{k-r}$的系数。所以$\binom{k}{r} (-1)^{k-r} x^r$是B-样条的线性组合，$x^r$也是。

现在取一个简单的内部结点$y = \xi_m = t_q$。当$q$属于$j + 1, \ldots, j + k$时，即当$q - k \le j \le q - 1$时，有$\psi_j(t_q) = 0$。其余项分成$j \le q - k - 1$和$j \ge q$两部分。满足$j \le q - k - 1$的B样条在$[t_q, b]$上为0，因为它的支撑区间$[t_j, t_{j+k+1}]$在$t_q$处或之前结束。满足$j \ge q$的B样条在$[a, t_q]$上为0。令$s(x) = \sum_{j \ge q} \psi_j(t_q) B_{j,k}(x)$。当$x \le t_q$时，$s(x) = 0$。当$x \ge t_q$时，满足$j \le q - k - 1$的项都消失了，所以$s(x) = (x - t_q)^k$。所以$s = (x - \xi_m)_+^k$。

所以，$K + k + 1$个B-样条函数张成所有@eq:linm-truncated-power类函数，这些函数构成维数为$K + k + 1$的样条空间的一个基。它们也属于该空间。一个空间中维数为$K + k + 1$的向量组构成该空间的基，因此B-样条函数是线性无关的。
:::

::: solution exr:linm-koenker
每个结论都可由对$F_\tau$作变量替换得到。
1. 对$\lambda > 0$有$\rho_\tau(\lambda u) = \lambda \rho_\tau(u)$，所以$F_\tau(\lambda b; \lambda y) = \lambda F_\tau(b; y)$。因此，$b$在$y$上取得最小值，当且仅当$\lambda b$在$\lambda y$上取得最小值。
2. $\rho_\tau(-u) = \rho_{1-\tau}(u)$，因为对$u \ne 0$有$-u(\tau - \mathbf{1}[-u < 0]) = u(1 - \tau - \mathbf{1}[u < 0])$。所以$F_\tau(-b; -y) = F_{1-\tau}(b; y)$。
3. $(y + X\gamma) - X(b + \gamma) = y - Xb$，所以 $F_\tau(b + \gamma; y + X\gamma) = F_\tau(b; y)$。
4. $XA(A^{-1}b) = Xb$，所以 $F_\tau(A^{-1}b; y, XA) = F_\tau(b; y, X)$。

每种情况下，两个最小化解集合之间的映射都是双射，因此一个问题的任一个最小化解都对应另一个问题的一个最小化解。若$y_i = x_i^{\mathsf T}\beta + e_i$中的误差与$x_i$独立，并服从分布函数$G$，则$y$在$x$处的条件$\tau$分位数为$x^{\mathsf T}\beta + G^{-1}(\tau)$。加入截距项后，所有分位数线斜率相同，截距相差$G^{-1}(\tau)$，因此它们互相平行。@fig:linm-quantile的三条直线斜率分别为$-5.83$、$-7.10$和$-8.86$，所以对汽车而言，误差的离散程度随重量变化，误差独立的模型不再成立。
:::

::: solution exr:linm-huber
对于$\lvert x \rvert > c$，有$e^{-\rho_c(x)}/\sqrt{2\pi} = \varphi(c)\, e^{-c(\lvert x \rvert - c)}$，并且$\int_c^\infty \varphi(c) e^{-c(x - c)}\, dx = \varphi(c)/c$。所以
$$ \int f_0 = (1 - \varepsilon) \Bigl( 2\Phi(c) - 1 + \frac{2\varphi(c)}{c} \Bigr) = (1 - \varepsilon) \Bigl( 1 + \frac{2\varphi(c)}{c} - 2\Phi(-c) \Bigr) , $$
这等于1，当且仅当$\varepsilon/(1 - \varepsilon) = 2\varphi(c)/c - 2\Phi(-c)$。由于$\rho_c(x) \le x^2/2$，所以$f_0 \ge (1 - \varepsilon)\varphi$。因此$h = (f_0 - (1 - \varepsilon)\varphi)/\varepsilon$非负且积分为$(1 - (1 - \varepsilon))/\varepsilon = 1$，是一个密度函数。$\mu$的对数似然为$n \log(1 - \varepsilon) - \frac{n}{2}\log(2\pi) - \sum_i \rho_c(x_i - \mu)$，所以最大似然估计量最小化$\sum_i \rho_c(x_i - \mu)$。这就是Huber估计量。当$c = 1.345$时，$2\varphi(c)/c - 2\Phi(-c) = 0.0615$，所以$\varepsilon = 0.0615/1.0615 = 0.058$。所以，通常的截断点能抵御约6%的污染。
:::

::: solution exr:linm-poly-table
残差平方和与映射后的条件数与@sec:linm-basis中的表一致。在双精度下，当$d = 1$时，原始条件数依次为$322$、$1.29 \cdot 10^5$、$5.53 \cdot 10^7$、$2.73 \cdot 10^{10}$、$1.32 \cdot 10^{13}$和$6.86 \cdot 10^{15}$，与表中一致。当$d = 7$时，得到的条件数依次为$4.51 \cdot 10^{18}$、$9.71 \cdot 10^{20}$、$5.2 \cdot 10^{23}$和$1.58 \cdot 10^{27}$，而对应值应为$3.88 \cdot 10^{18}$、$2.30 \cdot 10^{21}$、$1.26 \cdot 10^{24}$和$7.01 \cdot 10^{26}$。从$d = 7$起，$\kappa_2$已超过$1/u \approx 9.0 \cdot 10^{15}$。此时算出的最小奇异值约为$u\, \sigma_1$，没有正确的有效数字，所以算出的比值只有正确的数量级。
:::

::: solution exr:linm-lean
该引理即`Submodule.sub_starProjection_mem_orthogonal`。属于`Kᗮ`按定义就是与每个`w ∈ K`正交，所以第二个结论是把第一个结论用于`w`得到的。

```lean
import Mathlib.Analysis.InnerProductSpace.Projection.Basic

open scoped InnerProductSpace

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (K : Submodule ℝ E) [K.HasOrthogonalProjection] (y : E) :
    y - K.starProjection y ∈ Kᗮ :=
  K.sub_starProjection_mem_orthogonal y

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (K : Submodule ℝ E) [K.HasOrthogonalProjection] (y w : E) (hw : w ∈ K) :
    ⟪w, y - K.starProjection y⟫_ℝ = 0 :=
  K.sub_starProjection_mem_orthogonal y w hw
```

对于秩为$p$的设计矩阵$X$，取`K`为列空间在`EuclideanSpace ℝ (Fin n)`中的部分。则`K.starProjection y`为$Hy = \hat y$，残差$y - \hat y$与每一列正交。
:::

::: solution exr:linm-log-log
同时使用两个自变量时，$\log y = 10.110 - 0.6735 \log w - 0.3598 \log \text{hp}$，其中$R^2 = 0.796$；只使用$\log w$时，$\log y = 11.515 - 1.0575 \log w$，其中$R^2 = 0.765$。在第二个拟合中，重量每增加1%，$y$就乘以$1.01^{-1.0575}$，即下降约1.05%。在第一个拟合中，马力固定时，下降约0.67%。弹性不随重量变化，这正是这里适合用对数尺度的原因。
:::

::: solution exr:linm-model-year
加入年份后，$\hat y = -13.719 - 6.4477\, x - 0.0050\, \text{hp} + 0.7487\, \text{year}$，其中$\mathrm{RSS} = 4565.65$、$R^2 = 0.808$，而不含年份时为0.706。马力现在几乎不起作用。去掉马力时，$\hat y = -14.347 - 6.6321\, x + 0.7573\, \text{year}$，其中$\mathrm{RSS} = 4568.95$，$R^2 = 0.808$仍一样。所以在重量固定时，燃油经济性每年提高约0.76英里/加仑。平均燃油经济性从1970年29辆车的17.69升到1982年30辆车的32.0，每年约提高1.19英里/加仑。差别来自重量：这些年平均重量从3373磅降到2434磅，模型把这归为$6.63 \cdot 0.939 = 6.2$英里/加仑，年份的贡献为$12 \cdot 0.757 = 9.1$英里/加仑。该模型对这两组数据并非完全拟合，所以和15.3接近观测值14.3，但并不相等。
:::

::: solution exr:linm-quantile-fuel-use
这些线条分别代表每百英里 gallons 的$-0.6359 + 1.5333\, x$、$-0.2709 + 1.6894\, x$和$0.0004 + 1.9288\, x$。它们下方分别有 38、194 和 352 辆车。中位线上有 3 辆车，以及$194 \le 196 \le 197$。在 2000 磅时，0.9 线与 0.1 线之间的差距为 1.43，在 5000 磅时为 2.61。在每加仑英里数上，重载车辆的线条趋于一致，而在燃油消耗上则逐渐分离。@sec:linm-diagnostics的离散程度显示了同样的反转现象：在$100/y$尺度上，燃油消耗较高的重型车辆表现出最大的离散程度。目前最陡的线条是 0.9 线，代表那些对重量而言燃油消耗最高的车辆。
:::
