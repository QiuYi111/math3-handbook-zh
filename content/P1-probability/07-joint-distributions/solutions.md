---
title: 答案与解法
---

## 自我检测答案

::: answer chk:jd-random-vectors
1. $F_{X,Y}(3.5, 2) = \mathbb{P}(X \le 3) \, \mathbb{P}(Y \le 2) = \frac{3 \cdot 2}{36} = \frac16$。矩形公式给出$\mathbb{P}(2 < X \le 4, \ 1 < Y \le 3) = \frac{4 \cdot 3 - 2 \cdot 3 - 4 \cdot 1 + 2 \cdot 1}{36} = \frac{4}{36} = \frac19$。
2. $\{X \le x, X \le y\} = \{X \le \min(x, y)\}$，所以 $F_{X,Y}(x, y) = F_X(\min(x, y))$。
3. $F_X(x) = 1 - e^{-x}$，$F_Y(y) = 1 - e^{-2y}$，其中$x, y \ge 0$。于是$\mathbb{P}(X \le 1, Y > 1) = F_X(1) - F(1, 1) = (1 - e^{-1}) e^{-2} \approx 0.086$。
:::

::: answer chk:jd-joint-densities
1. $\mathbb{P}(X = Y) = p(0, 0) + p(1, 1) + p(2, 2) = \frac18 + \frac28 + \frac18 = \frac12$，和 $\mathbb{P}(Y - X = 1) = p(0, 1) + p(1, 2) + p(2, 3) = \frac12$。
2. $\int_0^1 \int_0^2 xy \, dy \, dx = \frac12 \cdot 2 = 1$，所以$c = 1$。接着$f_X(x) = \int_0^2 xy \, dy = 2x$在$[0, 1]$上，$f_Y(y) = \int_0^1 xy \, dx = \frac{y}{2}$在$[0, 2]$上。
3. 密度在三角形$0 < x < y < 1$上为2。带有$y > 2x$的部分是顶点为$(0, 0)$、$(0, 1)$和$(\frac12, 1)$的三角形，面积为$\frac14$。所以$\mathbb{P}(Y > 2X) = 2 \cdot \frac14 = \frac12$。
4. $\mathbb{P}(\max(X, Y) = k) = \frac{2k - 1}{36}$，所以 $\mathbb{E}[\max(X, Y)] = \frac{1 + 6 + 15 + 28 + 45 + 66}{36} = \frac{161}{36} \approx 4.47$。
:::

::: answer chk:jd-independence
1. 这个格点$(0, 2)$：$p(0, 2) = 0$，但$\mathbb{P}(X = 0) \, \mathbb{P}(Y = 2) = \frac14 \cdot \frac38 > 0$。
2. 是的：$6 e^{-2x - 3y} = 2e^{-2x} \cdot 3 e^{-3y}$，是两个密度的乘积，这两个密度正是边缘密度。
3. 不。若$X + Y > 1.8$，则$X > 0.8$和$Y > 0.8$，所以$|X - Y| < 0.2$。因此$\mathbb{P}(X + Y > 1.8, \ X - Y > 0.2) = 0$，但两个事件都有正概率。
:::

::: answer chk:jd-sums
1. $\mathbb{P}(X + Y = s)$对$s = 0, 1, 2, 3, 4$依次取$\frac19$，$\frac29$，$\frac39$，$\frac29$，$\frac19$。
2. 总呼叫次数服从$\operatorname{Poisson}(3)$，这是由@thm:jd-poisson-sum得到的，因此概率为$e^{-3} \approx 0.050$。
3. 和的密度在$[0, 1]$上是$s$，所以$\mathbb{P}(U_1 + U_2 \le 0.5) = \int_0^{0.5} s \, ds = \frac18$。单位正方形内，满足$u_1 + u_2 \le 0.5$的三角形面积为$\frac12 \cdot 0.5^2 = \frac18$。
:::

::: answer chk:jd-covariance
1. $\operatorname{Var}(2X - Y) = 4 \cdot 4 + 9 = 25$，和 $\operatorname{Cov}(X + Y, X - Y) = \operatorname{Var}(X) - \operatorname{Var}(Y) = -5$。
2. $\operatorname{Cov}(X, -3X + 5) = -3 \operatorname{Var}(X)$ 和 $\sigma(-3X + 5) = 3 \sigma(X)$，所以 $\rho = -1$。
3. $T = 10 - H$，所以 $\operatorname{Cov}(H, T) = -\operatorname{Var}(H) = -2.5$ 和 $\rho(H, T) = -1$。
:::

::: answer chk:jd-change-of-variables
1. $\mathbb{P}(R \le r) = \frac{\pi r^2}{\pi} = r^2$，其中$0 \le r \le 1$，所以$R$在$[0, 1]$上的密度为$2r$。
2. $\mathbb{P}(R > 2) = e^{-2} \approx 0.135$。角度与$R$独立且服从均匀分布，所以$\mathbb{P}(Y > 0, R \le 1) = \frac12 (1 - e^{-1/2}) \approx 0.197$。
3. 当且仅当$|\sin(\Delta/2)| > \frac12$时，弦长$2 |\sin(\Delta / 2)|$大于1。角$\Delta / 2$在$[0, \pi)$上均匀分布，而该条件只在$(\frac{\pi}{6}, \frac{5\pi}{6})$上成立。所以概率为$\frac23$。
:::

::: answer chk:jd-bivariate-normal
1. $\operatorname{Var}(X + Y) = 1 + 1 + 2 \cdot 0.6 = 3.2$，和$X + Y \sim \mathcal{N}(0, 3.2)$。所以$\mathbb{P}(X + Y > 2) = 1 - \Phi(2 / \sqrt{3.2}) \approx 1 - \Phi(1.12) \approx 0.13$。
2. $\operatorname{Cov}(X, Y - aX) = \rho - a$，所以 $a = \rho$。是的，根据@prop:jd-bivariate-normal的第3部分。
3. 沿 $y = -x$。半轴之比为 $\sqrt{(1 - \rho)/(1 + \rho)} = \sqrt{1.3 / 0.7} \approx 1.36$。
:::

## 练习题

::: solution exr:jd-table-marginals
1. $X$取值$0, 1, 2$，对应的概率为$0.3$，$0.5$，$0.2$；$Y$取值$0, 1$，对应的概率为$0.4$，$0.6$。
2. 不对：$p(0, 0) = 0.1$，但$\mathbb{P}(X = 0) \, \mathbb{P}(Y = 0) = 0.12$。
3. $\mathbb{P}(X > Y) = p(1, 0) + p(2, 0) + p(2, 1) = 0.4$。接下来，$\mathbb{E}[XY] = 1 \cdot 0.3 + 2 \cdot 0.1 = 0.5$、$\mathbb{E}[X] = 0.9$和$\mathbb{E}[Y] = 0.6$，所以$\operatorname{Cov}(X, Y) = 0.5 - 0.54 = -0.04$。
:::

::: solution exr:jd-cdf-rectangle
1. $F_X(x) = F(x, 1) = \frac12 x(x + 1)$在$0 \le x \le 1$时成立。
2. $F(1, 1) - F(\frac12, 1) - F(1, \frac12) + F(\frac12, \frac12) = 1 - \frac38 - \frac38 + \frac18 = \frac38$.
3. 由$F = \frac12 (x^2 y + x y^2)$可得$\frac{\partial F}{\partial x} = xy + \frac12 y^2$和$\frac{\partial^2 F}{\partial x \, \partial y} = x + y$，这就是@ex:jd-x-plus-y的密度。
:::

::: solution exr:jd-factor-check
1. 由$f_X(x) = e^{-x}$和$f_Y(y) = e^{-y}$得$f = f_X f_Y$，所以它们相互独立。
2. $f_X(x) = \int_x^1 8xy \, dy = 4x(1 - x^2)$和$f_Y(y) = \int_0^y 8xy \, dx = 4y^3$在$(0, 1)$上成立。当$x > y$时，乘积为正；其中$f = 0$，所以它们不独立（@pit:jd-region-not-product）。
3. $f_X(x) = \frac14 \int_{-1}^1 (1 + xy) \, dy = \frac12$在$[-1, 1]$上成立，$f_Y = \frac12$也是这样。它们的乘积是$\frac14 \ne f$，所以它们不独立。
:::

::: solution exr:jd-exponential-sum
1. $f_{X+Y}(s) = \int_0^s \lambda e^{-\lambda x} \lambda e^{-\lambda (s - x)} \, dx = \lambda^2 e^{-\lambda s} \int_0^s dx = \lambda^2 s e^{-\lambda s}$在$s > 0$时成立。
2. 由@prop:jd-functions-independent可知，前$n$个变量的和$S_n$与$X_{n+1}$相互独立。若$S_n$具有所述的密度，则$f_{S_{n+1}}(s) = \int_0^s \frac{\lambda^n x^{n-1} e^{-\lambda x}}{(n-1)!} \lambda e^{-\lambda (s - x)} dx = \frac{\lambda^{n+1} e^{-\lambda s}}{(n-1)!} \cdot \frac{s^n}{n}$，这就是$n + 1$的密度公式。
3. 取$\lambda = 1$，得$\mathbb{P}(X + Y > 3) = \int_3^\infty s e^{-s} \, ds = (1 + 3) e^{-3} \approx 0.199$。
:::

::: solution exr:jd-indicator-covariance
1. 每种抽球顺序都是等可能的，所以第$i$次抽到的球是每一个球的概率都是$\frac1N$。第$i$次和第$j$次抽到的两个球组成的有序对，是每一个有序对的概率都是$\frac{1}{N(N-1)}$。数一数红球的个数和红球组成的有序对的个数。
2. $\operatorname{Cov}(I_i, I_j) = \frac{K(K-1)}{N(N-1)} - \frac{K^2}{N^2} = -\frac{p(1 - p)}{N - 1}$。第$i$次抽到红球后，第$j$次能抽到的红球就少了。
3. $\operatorname{Var}\big( \sum_i I_i \big) = np(1-p) - n(n-1) \frac{p(1-p)}{N-1} = np(1 - p) \frac{N - n}{N - 1}$.
:::

::: solution exr:jd-min-max
1. $\mathbb{E}[m] = \int_0^1 x \cdot 2(1 - x) \, dx = \frac13$ 和 $\mathbb{E}[M] = \int_0^1 y \cdot 2y \, dy = \frac23$。
2. $\{m, M\} = \{U, V\}$，所以$mM = UV$和$\mathbb{E}[mM] = \mathbb{E}[U] \, \mathbb{E}[V] = \frac14$。因此$\operatorname{Cov}(m, M) = \frac14 - \frac29 = \frac{1}{36}$。
3. $\mathbb{E}[m^2] = \int_0^1 x^2 \cdot 2(1 - x) \, dx = \frac16$，所以$\operatorname{Var}(m) = \frac16 - \frac19 = \frac{1}{18}$。同理，$\operatorname{Var}(M) = \frac12 - \frac49 = \frac{1}{18}$。因此$\rho(m, M) = \frac{1/36}{1/18} = \frac12$。
:::

::: solution exr:jd-binomial-sum
1. 取$q = 1 - p$，得$\mathbb{P}(X + Y = j) = \sum_k \binom{m}{k} p^k q^{m-k} \binom{n}{j-k} p^{j-k} q^{n-j+k} = p^j q^{m+n-j} \sum_k \binom{m}{k} \binom{n}{j-k} = \binom{m+n}{j} p^j q^{m+n-j}$。
2. 一个由$j$人组成的小组中，有$k$名女性和$j - k$名男性，对应一个$k$，这样的小组共有$\binom{m}{k} \binom{n}{j-k}$个。
3. 设$X$为前$m$次$m + n$试验中的成功次数，$Y$为后$n$次试验中的成功次数，两者相互独立。由@prop:jd-functions-independent，它们相互独立，所以$X + Y$就是全部试验中的成功次数。
:::

::: solution exr:jd-lean-covariance
```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} {X Y : Ω → ℝ}
    (h : IndepFun X Y μ) (hX : MemLp X 2 μ) (hY : MemLp Y 2 μ) :
    cov[X, Y; μ] = 0 := by
  exact h.covariance_eq_zero hX hY
```

`MemLp X 2 μ`指出：$X$几乎处处可测，且$\mathbb{E}[X^2] < \infty$，即@prop:jd-covariance-rules的二阶矩有限。
:::

::: solution exr:jd-bertrand-sim
1. 以种子$(2026, 7)$运行软件包的这项测试时，会打印出@sec:jd-change-of-variables的表格。
2. 模型函数像中点模型那样，用拒绝法在圆内取一点，再取一个在$[0, \pi)$上均匀分布的角$\varphi$。弦到圆心的距离为$|x \sin \varphi - y \cos \varphi|$。在$10^6$条弦和种子$(2026, 11)$下，长弦的频率为$0.6081$。
3. 当$R |\sin \Phi| < \frac12$时，弦是长的。对于$R \le \frac12$，这总成立。对于$R = r > \frac12$，其概率为$\frac{2}{\pi} \arcsin \frac{1}{2r}$。利用$R$的密度$2r$以及分部积分，
$$ \frac14 + \int_{1/2}^1 2r \cdot \frac{2}{\pi} \arcsin \frac{1}{2r} \, dr = \frac13 + \frac{\sqrt3}{2\pi} \approx 0.6090 . $$
模拟结果与该值的偏差在2个标准差以内，$0.0005$为每个标准差。每个新模型都给出一个新答案。
:::

::: hint exr:jd-convolution-general
1. $\mathbb{P}(S \le t) = \int_{-\infty}^{\infty} \int_{-\infty}^{t - x} f(x, y) \, dy \, dx$。在内层积分中令$y = s - x$，然后交换积分次序。
2. 对于$s \le 1$，被积函数$f(x, s - x) = s$在$0 \le x \le s$时非零；对于$s \ge 1$，在$s - 1 \le x \le 1$时非零。
3. $\mathbb{E}[S] = \frac76$，以及 $\mathbb{E}[X] + \mathbb{E}[Y] = 2 \cdot \frac{7}{12}$。
:::

::: hint exr:jd-uncorrelated-dependent
1. $\mathbb{E}[XY] = \frac12 \mathbb{E}[\sin 2\Theta] = 0$，但$X^2 + Y^2 = 1$。
2. 若$X = a + bI$和$Y = c + dJ$带有示性变量$I$、$J$，则由$\operatorname{Cov}(I, J) = 0$可得$\mathbb{P}(I = 1, J = 1) = \mathbb{P}(I = 1) \, \mathbb{P}(J = 1)$。其余三个情形可由相减得到。
3. 设$(X, Y)$在四个点$(\pm 1, 0)$和$(0, \pm 1)$上均匀分布。
:::

::: hint exr:jd-ratio-cauchy
1. $X = R \cos \Theta$ 和 $Y = R \sin \Theta$。
2. 正切函数的周期是$\pi$，所以$\tan \Theta$与$(-\frac{\pi}{2}, \frac{\pi}{2})$中均匀分布的角的$\tan$服从相同分布。于是$\mathbb{P}(\tan \Theta \le t) = \frac12 + \frac{1}{\pi} \arctan t$。
3. $X$通常接近0，因此比值往往很大。
:::

::: hint exr:jd-ellipse-probability
1. @prop:jd-bivariate-normal的第3部分说明，$(X, W)$与$(Z_1, Z_2)$服从相同的分布。
2. 使用 @eq:jd-complete-square。
3. 该区域为$X^2 + W^2 \le c$；使用@ex:jd-polar-normal。
4. 取$c = -2 \log(1 - q)$时，概率$q$为：$0.58$、$1.39$、$2.77$和$5.99$。
:::

::: hint exr:jd-bertrand
1. 设$\ell \in [0, 2]$：在端点模型中，$\mathbb{P}(L \le \ell) = \frac{2}{\pi} \arcsin \frac{\ell}{2}$；在半径模型中，$1 - \sqrt{1 - \ell^2/4}$；在中点模型中，$\ell^2 / 4$。当$\ell = \sqrt 3$时，这三个值分别为$\frac23$、$\frac12$和$\frac34$，长弦的概率分别为$1 - \frac23 = \frac13$、$1 - \frac12 = \frac12$和$1 - \frac34 = \frac14$。
2. 杰恩斯要求，圆相对吸管旋转、缩放或稍作移动时，答案都不变。只有半径模型满足这一要求，其答案为$\frac12$，他用吸管的实验结果也与之相符[@jaynes1973]。
3. 数一数长弦的个数，并把所占比例与$\frac13$、$\frac12$和$\frac14$比较，标准差为$\sqrt{p(1-p)/n}$。
:::
