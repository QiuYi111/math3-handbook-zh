---
title: 答案与解法
---

## 自我检测

::: answer chk:imgp-opening
1. 它有$307200$个像素。左下角是$(479, 0)$。
2. 当$h[0, 1] = 1$、其他元素均为$0$时，掩码为：则$g[i, j] = f[i, j-1]$。
3. 直接计算$225$，分两遍计算$30$。
:::

::: answer chk:imgp-gaussian
1. 它在圆上并不恒定：在$(1, 0)$处为$e^{-1}$，在$\frac{1}{\sqrt2}(1, 1)$处为$e^{-\sqrt2}$。
2. $\sqrt{13^2 - 5^2} = 12$.
3. $f$的两个界限是同一个数，因此$u$对所有$t$都是这个常数。
:::

::: answer chk:imgp-edges
1. 沿着边缘图像不变，因此在这个方向上的导数是 $0$。
2. 差值看不出常数，所以边缘保持不变。图像乘以$2$时，梯度加倍。两个阈值都加倍时，边缘保持不变；用原阈值时，边缘可能更多。
3. 没有，因为每条链必须从至少大小为`high`的像素开始。
:::

::: answer chk:imgp-nonlinear
1. 不变。函数$T$保持数值的顺序，所以第二遍分到的份额相同。
2. 它可能是错误值，只要它位于两个正确值之间。由$r = 4$结合@prop:imgp-median的第3部分可知，它不可能超出这些正确值的范围。
3. $(0, 0, 1, 0, 0)$: 一条一像素的亮线消失了。
:::

::: answer chk:imgp-deblurring
1. $\hat v[k, l] = 0$. 在这个频率下，数据仅包含噪声。
2. 在每个频率上，当$S_f[k, l] > 0$时，$\hat v[k, l] \to \frac{1}{\hat h[k, l]}$。
3. 它加倍，因为误差是$\hat w / \hat h$。
:::

::: answer chk:imgp-total-variation
1. $2 + \sqrt2$。该像素本身的差值为$(-1, -1)$，长度是$\sqrt2$；它的左邻和上邻各有一个大小为$1$的差值。
2. $u = f$：两项都在$0$那里。
3. 由$2 (\frac1{10} + \frac1{40}) = 0.25$可得。
:::

::: answer chk:imgp-jpeg
1. 相减后所有值都是$12$，所以$Y[0,0] = 8 \cdot 12 = 96$，其他系数都是$0$。步长为$16$，文件中依次存放$6$，然后全是零。
2. 至多$12$，半步。
3. $\frac{5}{\sqrt9} = 1.67$，或 $2.22$ 分贝。
:::

::: answer chk:imgp-radon
1. 它是$\hat f(0) = \int f$，由带有$\sigma = 0$的切片定理得出。它不依赖于$\varphi$。
2. 在$s = \langle (1, 1), \theta \rangle$处，即$1$，$\sqrt2$和$0$。
3. 右边的三个结果。没有滤波器时，每条边缘都会被抹开，图像会变模糊。
:::

::: answer chk:imgp-link-d12
1. $\frac12 + \frac14 + \frac18 + \frac1{16} + \frac1{16} = 1$.
2. 长度为$2, 2, 2, 3, 3$，因此需要$20 \cdot 12 = 240$位。
3. 步幅越大，越多的数字被四舍五入到$0$和其他较小的数值。这些数值更常见，因此有简短的名称。
:::

## 解法

::: solution exr:imgp-mean
沿每一行，超出边界的像素取最近的像素，于是$(0, 0, 9, 9)$变为$(0, 3, 6, 9)$。零行不变。包含行$0, 1, 2, 3$的三行窗口中有$3, 2, 1, 0$个亮行。所以第二遍把$(0, 3, 6, 9)$乘以$1, \frac23, \frac13, 0$。结果是
$$ \begin{pmatrix} 0 & 3 & 6 & 9 \\ 0 & 2 & 4 & 6 \\ 0 & 1 & 2 & 3 \\ 0 & 0 & 0 & 0 \end{pmatrix} . $$
:::

::: solution exr:imgp-median-rows
第一个窗口包含$1, 1, 1, 1, 1, 5, 5, 5, 9$，中位数为$1$，平均值为$\frac{29}{9} = 3.22$。第二个窗口包含$1, 1, 5, 5, 5, 5, 5, 5, 9$，中位数为$5$，平均值为$\frac{41}{9} = 4.56$。因此，中位数恢复了边缘并去除了$9$。
:::

::: solution exr:imgp-binomial
是。它是$u u^{\mathsf T}$，其中$u = (1, 2, 1)$。各元素之和为$16$，所以除以$16$。
:::

::: solution exr:imgp-separable
一个非零矩阵$u v^{\mathsf T}$的秩为$1$，因为它的所有列都是$u$的倍数，其中一列不是$0$。反之，设$h$的秩为$1$。所有列都是某一列$u$的倍数。设$v[l]$为列$l$的因子。则$h = u v^{\mathsf T}$。

设 $\pi(i)$ 是 $0, \dots, M - 1$ 中最接近 $i$ 的行，$\pi'(j)$ 是列中对应的行。最接近 $(i, j)$ 的像素是 $(\pi(i), \pi'(j))$。第一遍对图像的第 $i$ 行得到 $q[i, j] = \sum_l v[l] \, f[i, \pi'(j - l)]$。第二遍得到
$$ \sum_k u[k] \, q[\pi(i - k), j] = \sum_k \sum_l u[k] v[l] \, f[\pi(i-k), \pi'(j-l)] , $$
这就是掩码$h$的输出。
:::

::: solution exr:imgp-ramp
每行的中心差分都是$\alpha$，权重$\frac14(1, 2, 1)$保持它不变。所以第一个掩码给出$\alpha$，同样，第二个掩码给出$\beta$。斜坡的梯度方向和大小都完全准确。

在第一列中，左侧的像素被替换成该像素本身。差异是 $\frac12 (f[i, 1] - f[i, 0]) = \frac\alpha2$。
:::

::: solution exr:imgp-equalization
设 $t \in [0, 1]$。设 $v$ 是图像中满足 $T(v) \le t$ 的最大灰度值。若不存在，则该比例为 $0$。否则，因为 $T$ 非递减，一个像素满足 $T(f[i,j]) \le t$ 当且仅当 $f[i,j] \le v$。这些像素的比例为 $T(v) \le t$。若对图像中的某个灰度值 $v'$ 有 $t = T(v')$，则 $v \ge v'$，所以 $t = T(v') \le T(v) \le t$，该比例为 $t$。

对于恒定图像，$T = 1$ 处处成立；对每个 $t < 1$，比例都是 $0$。
:::

::: solution exr:imgp-median
将窗口排序为 $z_0 \le \dots \le z_{2r}$。中位数是 $z_r$。

1. 对于非递减的$\varphi$，也有$\varphi(z_0) \le \dots \le \varphi(z_{2r})$，所以中间值是$\varphi(z_r)$。
2. 设序列非递减。在两端取最近值后，它在所有整数上仍非递减。关于$n$的窗口已经排好序，中间值位于$n$。对于非递增序列，窗口按相反顺序排列，中间值相同。
3. 至少有$r + 1$个值不变。如果它们全都小于中位数$z_r$，就会有$r + 1$个值小于$z_r$。但只有$z_0, \dots, z_{r-1}$能小于它。所以$z_r$至多等于这些不变值中的最大值。同理，它至少等于其中的最小值。

对于窗口$(0, 1)$，中间偏下的值是$0$。在$\varphi(z) = -z$下，窗口变为$(0, -1)$，中间偏下的值是$-1$，且$\varphi(0) = 0$。
:::

::: solution exr:imgp-square
在$0^\circ$处，直线$x_1 = s$与正方形在长度$1$上相交，持续了$|s| \le \frac12$。因此，投影在$1$处存在，并在$0$处延伸，其积分值为$1$。

在$45^\circ$处，正方形变成菱形，顶点在$s = \pm \frac{1}{\sqrt2}$。过$0$的直线是对角线，长度为$\sqrt2$；长度线性减小，到顶点处为$0$。所以当$|s| \le \frac{1}{\sqrt2}$时，投影为$\sqrt2 - 2|s|$。积分为$\frac12 \cdot \sqrt2 \cdot \sqrt2 = 1$，即正方形的面积。
:::

::: solution exr:imgp-two-pixels
特征值是$1 + \rho$和$1 - \rho$，特征向量是$\frac{1}{\sqrt2}(1, 1)$和$\frac{1}{\sqrt2}(1, -1)$。所以变换给出两个值之和与差，都除以$\sqrt2$。对于$N = 2$，余弦是$c_0 = \frac{1}{\sqrt2}(1, 1)$和$c_1 = (\cos\frac\pi4, \cos\frac{3\pi}{4}) = \frac{1}{\sqrt2}(1, -1)$，即同样的向量。增益是$\frac{1}{\sqrt{(1+\rho)(1-\rho)}} = (1 - \rho^2)^{-1/2}$。对于$\rho = 0.95$，这是$3.20$，即$5.05$ dB。
:::

::: solution exr:imgp-ramp-kernel
指数中的正弦部分关于$\sigma$是奇函数，积分为$0$。所以$K(ld) = 2 \int_0^{1/(2d)} \sigma \cos(2\pi l d \sigma) \, d\sigma$。对于$l = 0$，这是$\frac{1}{4d^2}$。对于$l \ne 0$，令$b = 2\pi l d$。$\sigma \cos(b\sigma)$的一个原函数是$\frac{\sigma \sin(b\sigma)}{b} + \frac{\cos(b\sigma)}{b^2}$。在$\sigma = \frac{1}{2d}$处有$b\sigma = \pi l$，所以正弦是$0$，余弦是$(-1)^l$。因此
$$ K(ld) = \frac{2 \big( (-1)^l - 1 \big)}{4\pi^2 l^2 d^2} , $$
当$l$为偶数时它是$0$；当$l$为奇数时它是$-\frac{1}{\pi^2 l^2 d^2}$。
:::

::: solution exr:imgp-dct
设 $\beta = \frac{\pi k}{N}$，且对所有整数 $n$ 有 $x[n] = \cos(\beta(n + \frac12))$。则 $x[n-1] + x[n+1] = 2 \cos\beta \, x[n]$，所以 $2x[n] - x[n-1] - x[n+1] = (2 - 2\cos\beta) \, x[n]$。端点处的规则成立：$x[-1] = \cos(-\frac\beta2) = x[0]$。又因为 $\cos(\pi k \pm z) = (-1)^k \cos z$，所以 $x[N] = \cos(\pi k + \frac\beta2)$ 和 $x[N-1] = \cos(\pi k - \frac\beta2)$ 相等。因此 $c_k$ 是特征向量。它不是 $0$，因为当$0 \le k < N$时$x[0] = \cos\frac\beta2 > 0$。

矩阵$T$对称：对角线两侧的元素在两个方向上都是$-1$，边界规则只改变对角线的第一个和最后一个元素。$\frac{\pi k}{N}$都在$[0, \pi)$内，而余弦在其中严格递减。所以$N$个特征值互不相同，特征向量两两正交。接下来求它们的长度。当$k = 0$时，平方和为$N \alpha_0^2 = 1$。当$k \ge 1$时，
$$ \sum_{n=0}^{N-1} \cos^2 \big( \beta (n + \tfrac12) \big) = \frac N2 + \frac12 \sum_{n=0}^{N-1} \cos(\beta(2n + 1)) = \frac N2 . $$
最后的和为$0$，因为$2 \sin\beta \cos(\beta(2n+1)) = \sin(2\beta(n+1)) - \sin(2\beta n)$相加得$\sin(2\pi k) - 0 = 0$，且$\sin\beta \ne 0$。所以$\alpha_k^2 \cdot \frac N2 = 1$。
:::

::: solution exr:imgp-gradient-norm
1. 对于每一个差值 $(a - b)^2 \le 2a^2 + 2b^2$。一个像素最多出现在四个差值中，分别位于其右侧、左侧、下方和上方。因此，所有差值的平方和最多为 $4 \cdot 2 \lVert u \rVert^2$。

2. 一行差值的平方和为$\langle x, Tx \rangle$，对应的矩阵是$T$，由@prop:imgp-dct给出。所以对于$u = c_k c_l^{\mathsf T}$，映射$D^{\mathsf T} D$在列方向和行方向分别作用$T$，再把结果相加。这$N^2$幅图像构成一组标准正交的特征向量基，特征值为$4 - 2\cos\frac{\pi k}{N} - 2\cos\frac{\pi l}{N}$。最大的特征值对应$k = l = N - 1$。它是
$$ 4 + 4 \cos \frac\pi N = 8 \cos^2 \frac{\pi}{2N} . $$
这是一个最小常数。它小于$8$，在$N \to \infty$中趋近于$8$。
:::

::: solution exr:imgp-box
我们猜测所有跳跃保持不变。在左侧的$n_1$个零点上，$p$从$0$线性上升到$1$。在方框区域内，它从$1$线性下降到$-1$，在右侧的$n_2$个零点上，它又上升到$0$。因此，在三段上，$(D^{\mathsf T} p)[j] = p[j-1] - p[j]$等于$-\frac{1}{n_1}$、$\frac2w$和$-\frac{1}{n_2}$。于是$u = f - \lambda D^{\mathsf T} p$的取值为
$$ \frac{\lambda}{n_1} , \qquad h - \frac{2\lambda}{w} , \qquad \frac{\lambda}{n_2} . $$
这个区域是可接受的，上台阶处为$p = 1$，下台阶处为$p = -1$。因此，如果$h - \frac{2\lambda}{w}$至少为$\frac{\lambda}{n_1}$且至少为$\frac{\lambda}{n_2}$，则@thm:imgp-chambolle的第3部分适用。这意味着$\lambda \big( \frac2w + \frac{1}{\min(n_1, n_2)} \big) \le h$。盒子越窄，其高度损失越多。

在例题中，条件是$1.25 \le 3$。解在两边都是$0.25$，在框内是$2$。
:::

::: solution exr:imgp-wiener
我们用$x, y, z$表示像素，用$k$表示频率，两者均具有两个分量，用$e_k(x)$表示$\omega_M^{k_1 x_1} \omega_N^{k_2 x_2}$。因此$\hat f[k] = \sum_x f[x] e_k(x)$。

1. 由$y = x + z$可得
$$ \mathbb{E} \, \overline{\hat f[k]} \, \hat f[k'] = \sum_x \sum_y r_f[y - x] \, \overline{e_k(x)} \, e_{k'}(y) = \sum_z r_f[z] \, e_{k'}(z) \sum_x \overline{e_k(x)} \, e_{k'}(x) . $$
当$k \ne k'$时，最后一个和是$0$；当$k = k'$时，它是$MN$。因此，当$k = k'$时，期望是$MN \, S_f[k]$。同样的结论也适用于$w$。$f$的任一系数与$w$的任一系数的乘积，其期望是$0$。

2. $Vg - f$的变换是$\hat v \hat g - \hat f$，其中$\hat g = \hat h \hat f + \hat w$。由第1部分可知，当$k \ne k'$时$\mathbb{E} \, \overline{\hat g[k']} \, (\hat v \hat g - \hat f)[k] = 0$成立；当$k = k'$时，它是
$$ MN \big( \hat v \, (|\hat h|^2 S_f + S_w) - \overline{\hat h} \, S_f \big) = 0 $$
由$\hat v$的选择可知。$Vg - f$与$g$的元素都是这些变换的线性组合，且$g$为实数。因此$\mathbb{E}\,(Vg - f)[x] \, g[y] = 0$。

3. 掩模 $v$ 是实数，因为 $\hat h[-k] = \overline{\hat h[k]}$，且 $S_f$ 和 $S_w$ 是实数且为偶函数。写出 $Bg - f = (B - V)g + (Vg - f)$。矩阵 $(B - V) g$ 的元素是 $g[y]$ 的线性组合，因此交叉项的期望值为 $0$。这是第3部分的方程。所以 $V$ 是最佳映射。

设$B$是另一个最佳映射。则$C = B - V$具有$\mathbb{E} \lVert Cg \rVert^2 = 0$。对于$C$的每一行$c$，由第1部分及帕塞瓦尔恒等式可得$0 = \mathbb{E} \langle c, g \rangle^2 = \frac{1}{MN} \sum_k |\hat c[k]|^2 (|\hat h[k]|^2 S_f[k] + S_w[k])$。括号内的所有因子均为正数，因此$\hat c = 0$且$c = 0$。所以$B = V$。

为使误差最小，设 $q = |\hat h|^2 S_f + S_w$。第1部分给出 $\mathbb{E} |\hat v \hat g - \hat f|^2 = MN (|\hat v|^2 q - 2 \operatorname{Re}(\hat v \hat h) S_f + S_f) = MN \big( S_f - \frac{|\hat h|^2 S_f^2}{q} \big) = MN \frac{S_f S_w}{q}$。由帕塞瓦尔恒等式，$\mathbb{E} \lVert Vg - f \rVert^2$等于$\frac{1}{MN}$乘以对$k$的求和。再除以$MN$个像素。
:::

::: hint exr:imgp-zero-crossings
第1部分使用 @eq:imgp-heat 和 @prop:imgp-scale-space 的第1部分，且 $f$ 为常数。第2部分中，$\Delta G_s$ 是两个可分离掩模的和，如 @eq:imgp-laplace-mask 所示，但其本身并非乘积。第3部分从 @sec:imgp-edges 开始：对于 $R = 20$ 和 $s = 2$，两个距离分别为 $19.90$ 和 $20.10$。计算其他值下的这两个距离，并与 $\frac{s^2}{R}$ 比较差距。第4部分寻找上升曲线斜率最小的点。
:::

::: hint exr:imgp-scale-axioms
对于第1部分，写出带$n$个因子的$k = k_{1/n} * \dots * k_{1/n}$。因此$k$是$\frac{1}{\sqrt n}(X_1 + \dots + X_n)$的密度，其中各个$X_i$相互独立，密度为$k$。然后在@thm:clt中令$n \to \infty$。
:::

::: solution exr:imgp-compute
这些误差是$0.393$、$0.216$、$0.112$、$0.074$和$0.063$。大约从$64$个角度起，误差开始缓慢下降。剩余的误差有三个来源：带状区域$|\sigma| \le \frac{1}{2d}$无法显示图像的跳跃；像素构成网格；正方形的角点位于投影覆盖的圆盘$|x| \le 1$之外。

这段代码从`angles`个投影中生成图像`f`及其重建图像`g`，并使用$n = 64$。误差为`RMS(f, g)`。

```go file=examples/C6/imaging/radon.go region=rebuild
d := 1 / float64(n)
x := func(j int) float64 { return float64(2*j+1-n) * d }
back := BackProject(Sinogram(e, angles, n, d), d)
f = New(n, n, func(i, j int) float64 { return Value(e, x(j), -x(i)) })
g = New(n, n, func(i, j int) float64 { return back(x(j), -x(i)) })
```
:::

::: solution exr:imgp-lean
该引理`Real.exp_add`将乘积化为一个指数。

```lean
import Mathlib

example (x y : ℝ) :
    Real.exp (-x ^ 2) * Real.exp (-y ^ 2) = Real.exp (-(x ^ 2 + y ^ 2)) := by
  rw [← Real.exp_add]
  congr 1
  ring
```

它属于逆命题，这很容易：高斯函数是乘积形式，仅依赖于$x^2 + y^2$。该定理说明，没有任何其他函数同时具备这两个性质。
:::
