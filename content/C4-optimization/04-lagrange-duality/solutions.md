---
title: 答案与解法
---

## 自我检测

::: answer chk:ldual-function
拉格朗日函数$x^2 + \lambda (2 - x)$在$x$上的最小值为$x = \lambda / 2$，所以$q(\lambda) = 2\lambda - \frac14 \lambda^2$。这个凹函数在$\lambda = 4$处取得最大值，值等于$4$。它等于$p^* = 4$，在$x = 2$处达到。
:::

::: answer chk:ldual-weak
由@eq:ldual-running及$q$的公式得$q(1.8) = (1 + 16.2 - 3.24)/2.8 = 13.96/2.8 \approx 4.9857$。弱对偶性给出$q(1.8) \le p^* \le f(2.1) = 5.41$。因此$f(2.1)$至多比$p^*$高$5.41 - 4.9857 \approx 0.424$。事实上$p^* = 5$，真实距离为$0.41$。
:::

::: answer chk:ldual-saddle
对于每一个$x$，$\sin(x + y)$在$y$上的上确界是$1$，因此右边是$1$。对于每一个$y$，$x$上的下确界是$-1$，因此左边是$-1$。不等式$-1 \le 1$是严格的，且$F$没有鞍点。
:::

::: answer chk:ldual-strong
只有$x = 0$可行，故$p^* = 0$。当$\lambda > 0$时，函数$x + \lambda x^2$的最小值$-\frac{1}{4\lambda}$在$x = -\frac{1}{2\lambda}$处取得，且$q(0) = -\infty$。所以$d^* = \sup_{\lambda > 0} \big( -\frac{1}{4\lambda} \big) = 0 = p^*$，不存在对偶间隙。没有任何$\lambda$达到上确界，所以没有对偶最优解。Slater 条件不成立，因为没有$x$满足$x^2 < 0$。
:::

::: answer chk:ldual-sensitivity
约束条件为$x \ge 1 - u$。当$u \le 1$时，最小值在$x = 1 - u$处取得，所以$p^*(u) = (1 - u)^2$；当$u \ge 1$时，最小值$0$在$x = 0$处取得。在$u = 0$处，KKT 条件$2x - \lambda = 0$在$x = 1$处成立，给出$\lambda^* = 2$，即$-\frac{d}{du} p^*(0)$。界@eq:ldual-sensitivity为$p^*(u) \ge 1 - 2u$。在$u = -1$处它给出$4 \ge 3$，在$u = 2$处它给出$0 \ge -3$。
:::

::: answer chk:ldual-fenchel
取$f(x) = \frac12 x^2$和$g(z) = \lvert z - 1 \rvert$。然后$f^*(y) = \frac12 y^2$，对于$\lvert w \rvert \le 1$和$+\infty$则取$g^*(w) = \sup_z ( wz - \lvert z - 1 \rvert ) = w$。对偶问题是“在$\lvert y \rvert \le 1$的约束下最大化$y - \frac12 y^2$”，满足$y^* = 1$和$d^* = \frac12$。原问题函数在$x < 1$时递减，在$x > 1$时递增，因此$x^* = 1$和$p^* = \frac12$。条件@eq:ldual-fenchel-kkt成立：$1 \in \partial f(1)$和$-1 \in \partial g(1) = [-1, 1]$。
:::

::: answer chk:ldual-applications
由$y_1 = -1$和$y_2 = 1$，方程$\sum_k \lambda_k y_k = 0$得$\lambda_1 = \lambda_2 = c$和$\sum_k \lambda_k y_k a_k = 2c$。对偶目标是$2c - 2c^2$，在$c = \frac12$处取最大值。因此$w^* = 1$，且$\beta^* = y_2 - w^* a_2 = -1$。超平面是点$1$，带状区域是$[0, 2]$，其宽度为$2 / \lvert w^* \rvert = 2$。两个值均为$\frac12$。
:::

## 习题

::: solution exr:ldual-one-constraint
当$\lambda = 0$时，$x$的下确界是$-\infty$。当$\lambda > 0$时，函数$x + \lambda (x^2 - 1)$的最小值在$x = -\frac{1}{2\lambda}$处取得，所以$q(\lambda) = -\frac{1}{4\lambda} - \lambda$。其导数$\frac{1}{4\lambda^2} - 1$在$\lambda = \frac12$处为零，且$d^* = q(\frac12) = -1$。最小点为$x = -1$，所以$p^* = -1 = d^*$。
:::

::: solution exr:ldual-weak-disc
当$\lambda > 0$时，$x + y + \lambda (x^2 + y^2 - 2)$的最小值在$x = y = -\frac{1}{2\lambda}$处取得，所以$q(\lambda) = -\frac{1}{2\lambda} - 2\lambda$。最大值在$\lambda^* = \frac12$处取得，对应$d^* = -2$。点$(-1, -1)$可行，且$f = -2$，所以$-2 = d^* \le p^* \le -2$，对偶间隙为$0$。
:::

::: solution exr:ldual-lp-inequality
拉格朗日函数为$\langle c, x \rangle + \langle \lambda, Ax - b \rangle = \langle c + A^{\mathsf T} \lambda, x \rangle - \langle b, \lambda \rangle$。关于$x$的线性函数只有为零时才有下界，所以当$A^{\mathsf T} \lambda + c = 0$时$q(\lambda) = -\langle b, \lambda \rangle$，否则$-\infty$。作为最小化问题，对偶问题是“最小化$\langle b, \lambda \rangle$，满足$A^{\mathsf T} \lambda + c = 0$和$-\lambda \le 0$”。它以乘子$\nu$和$\mu \ge 0$构造的拉格朗日函数为$\langle b + A \nu - \mu, \lambda \rangle + \langle c, \nu \rangle$。只有当$\mu = b + A\nu$时，它关于$\lambda$才有下界，而$\mu \ge 0$表示$A\nu \ge -b$。所以第二个对偶问题是“最大化$\langle c, \nu \rangle$，满足$A\nu \ge -b$”。取$x = -\nu$后，它成为“最大化$-\langle c, x \rangle$，满足$Ax \le b$”，就是把原问题目标函数的符号取反。
:::

::: solution exr:ldual-least-norm
$q(\nu) = -\frac14 \lVert A^{\mathsf T} \nu \rVert^2 - \langle b, \nu \rangle$的梯度为$-\frac12 A A^{\mathsf T} \nu - b$。矩阵$A A^{\mathsf T}$的行线性无关，故可逆，所以梯度在$\nu^* = -2 (A A^{\mathsf T})^{-1} b$处为零，这是凹函数$q$的最大值点。拉格朗日函数的最小点是$x = -\frac12 A^{\mathsf T} \nu^* = A^{\mathsf T} (A A^{\mathsf T})^{-1} b$，且$Ax^* = b$。最后$d^* = -\langle b, (AA^{\mathsf T})^{-1} b \rangle + 2 \langle b, (AA^{\mathsf T})^{-1} b \rangle = \langle b, (AA^{\mathsf T})^{-1} b \rangle = \lVert x^* \rVert^2$。
:::

::: solution exr:ldual-partition-ones
展开$(\sum_i x_i)^2 = \sum_i x_i^2 + \sum_{i \ne j} x_i x_j = n + \langle x, Wx \rangle$。当$n = 3$时，三个符号之和为奇数，所以$p^* = 1 - 3 = -2$。当$n = 4$时，该和可以取$0$，所以$p^* = -4$。$J - I$的特征值为$n - 1$和$-1$，所以界为$-n$。点$\nu = \mathbf 1$是对偶可行的，因为$W + I = J$半正定，其值为$-n$。对偶问题在指标置换下不变。由凹性，对偶可行点$\nu$的各置换副本取平均后仍对偶可行，且值不变小。它形如$t \mathbf 1$，而$J + (t - 1) I \succeq 0$需要$t \ge 1$，所以它的值$-nt$至多为$-n$。因此$d^* = -n$。当$n = 3$时，间隙为$1$。当$n = 4$时，不存在间隙。一般地，当$n$为奇数时，间隙为$1$；当$n$为偶数时，间隙为$0$。
:::

::: solution exr:ldual-game
行最小值为$-1$和$-2$，所以$\max_i \min_j A_{ij} = -1$。列最大值为$3$和$1$，所以$\min_j \max_i A_{ij} = 1$。两者不等，所以纯策略没有鞍点。如果行玩家按权重$(s, 1 - s)$选择两行，两列分别给出$5s - 2$和$1 - 2s$。它们在$s = \frac37$处相等，此时都为$\frac17$。如果列玩家以$(r, 1 - r)$选择两列，两行分别给出$4r - 1$和$1 - 3r$，在$r = \frac27$处相等，值为$\frac17$。双方都能保证$\frac17$，所以这是零和游戏的博弈值，策略$(\frac37, \frac47)$和$(\frac27, \frac57)$都是最优的。
:::

::: solution exr:ldual-five-points
猜测支持向量$(1, 0)$、$(0, 1)$和$(2, 2)$，即最靠近另一类的点。取$\lambda_1 = \lambda_5 = 0$时，方程给出$\lambda_4 = \lambda_2 + \lambda_3$和$w = (\lambda_2 + 2\lambda_3, \ 2\lambda_2 + \lambda_3)$。对偶目标$2(\lambda_2 + \lambda_3) - \frac12 \lVert w \rVert^2$的梯度为$(2 - 5\lambda_2 - 4\lambda_3, \ 2 - 4\lambda_2 - 5\lambda_3)$，它在$\lambda_2 = \lambda_3 = \frac29$处为零。所以$\lambda = (0, \frac29, \frac29, \frac49, 0)$、$w^* = (\frac23, \frac23)$和$\beta^* = 1 - \langle w^*, (2, 2) \rangle = -\frac53$。宽度为$2 / \lVert w^* \rVert = 3 / \sqrt2 \approx 2.12$。$y_k (\langle w^*, a_k \rangle + \beta^*)$的值为$\frac53, 1, 1, 1, \frac73$，均至少为$1$。所以$(w^*, \beta^*)$可行，其值为$\frac49$，等于对偶值，猜测正确。
:::

::: solution exr:ldual-die
1. 拉格朗日函数为$\sum_k p_k \log p_k - \langle \theta, \sum_k p_k f_k - m \rangle + \nu (\sum_k p_k - 1)$。它对$p_k$的导数为$\log p_k + 1 - \langle \theta, f_k \rangle + \nu$，在$p_k = e^{\langle \theta, f_k \rangle - 1 - \nu}$处为零。在此处，$p_k$各项相加为$-p_k$，所以下确界为$\langle \theta, m \rangle - e^{-1-\nu} Z(\theta) - \nu$。它对$\nu$的导数在$e^{-1-\nu} Z(\theta) = 1$处为零，即$\nu = \log Z(\theta) - 1$，此处的值为$\langle \theta, m \rangle - \log Z(\theta)$。
2. 在$\theta = 0$处，分布$p_0$是均匀分布，均值为$3.5$，所以由@prop:ldual-max-entropy得$\nabla \phi(0) = 0$和$\theta^* = 0$。
3. 取$r = e^{\theta}$和$p_\theta(k) = r^k / \sum_l r^l$时，均值$4.5$等价于$\sum_k (k - 4.5) r^k = 0$。左边在$r = 1$处为$-6$，在$r = 2$处为$75$。因为$\phi$在$\theta$上严格凸，所以$r > 0$只有一个根。二分法给出$r \approx 1.4493$。
:::

::: solution exr:ldual-diet-range
对于$\varepsilon \le \frac12$，前两个约束的角点$(1 + \varepsilon, 2 - \varepsilon)$处有$x + 3y = 7 - 2\varepsilon \ge 6$，成本为$7 + \varepsilon$，对偶点$(1, 1, 0)$的值仍相同。对于$\frac12 \le \varepsilon \le 8$，第一个和第三个约束是起作用的：$2x + y = 4 + \varepsilon$和$x + 3y = 6$给出$((6 + 3\varepsilon)/5, (8 - \varepsilon)/5)$。此处$x + y = (14 + 2\varepsilon)/5 \ge 3$和$y \ge 0$。成本为$(34 + 7\varepsilon)/5$，对偶点$(\frac75, 0, \frac15)$可行，且值相同。对于$\varepsilon \ge 8$，点$((4 + \varepsilon)/2, 0)$是最优解，成本为$6 + \frac32 \varepsilon$，对偶点为$(\frac32, 0, 0)$。$N_1$的价格从$1$上升到$\frac75$，再到$\frac32$，因此成本是$\varepsilon$的凸函数，正如@prop:ldual-value-convex所述。
:::

::: solution exr:ldual-lasso-scalar
对于 $x > 0$，导数是 $x - b + \tau$；对于 $x < 0$，导数是 $x - b - \tau$。因此，$x^* = b - \tau$ 当且仅当 $b > \tau$，$x^* = b + \tau$ 当且仅当 $b < -\tau$，$x^* = 0$ 当且仅当 $\lvert b \rvert \le \tau$。对偶在 $by - \frac12 y^2$ 上最大化 $\lvert y \rvert \le \tau$，因此 $y^*$ 是 $b$ 截断到 $[-\tau, \tau]$。在三种情况 $y^* = \tau$、$-\tau$ 和 $b$ 中，每次都是 $y^* = b - x^*$。
:::

::: solution exr:ldual-svm-compute
程序返回三个支持向量索引处的乘子$1.0204$、$0.8242$和$0.1962$，其余位置为$0$，其中$w$和$\beta$按所述对应于$10^{-9}$。移除一个满足$\lambda_k = 0$的点后，旧的$(w^*, \beta^*)$和剩余的乘子仍满足较小问题的KKT条件。因此由@prop:ldual-kkt-gap可知答案相同，程序会再次找到该结果。
:::

::: solution exr:ldual-partition-compute
试遍全部$4096$个点得到$p^* = -142$，$W$的最小特征值约为$-12.923$，因此界约为$-155.07$。若$\nu$是对偶可行的，则$\lambda_{\min}(W + \operatorname{diag} \nu) \ge 0$，所以含$\mu = \nu$的表达式至少为$-\sum_i \nu_i$。反过来，对任意$\mu$，点$\nu = \mu - \lambda_{\min}(W + \operatorname{diag} \mu) \mathbf 1$可行，且$-\sum_i \nu_i$等于该表达式。因此两个最大值都是$d^*$。函数$\mu \mapsto \lambda_{\min}(W + \operatorname{diag} \mu)$是凹函数，它是单位向量上线性函数$\langle v, (W + \operatorname{diag} \mu) v \rangle$的最小值；在$\mu$处，特征向量$v$对应的向量$(v_i^2)_i$是一个超梯度。步长为$1/k$的步骤达到约$-143.17$，因此间隙至多为$1.2$，远小于特征值界的$13$。
:::

::: solution exr:ldual-lean-weak
```lean
import Mathlib

theorem weak_duality (f g : ℝ → ℝ) (lam x : ℝ) (hlam : 0 ≤ lam) (hx : g x ≤ 0)
    (hb : BddBelow (Set.range fun y => f y + lam * g y)) :
    ⨅ y, (f y + lam * g y) ≤ f x :=
  calc ⨅ y, (f y + lam * g y) ≤ f x + lam * g x := ciInf_le hb x
    _ ≤ f x := by linarith [mul_nonpos_of_nonneg_of_nonpos hlam hx]
```

第一步是低于某个值的下确界。第二步是$\lambda g(x) \le 0$，即@thm:ldual-weak中的步骤。
:::

::: solution exr:ldual-saddle-proof
由于$h_j(x^*) = 0$和$g_i(x^*) \le 0$，
$$ f(x^*) = q(\lambda^*, \nu^*) \le \mathcal{L}(x^*, \lambda^*, \nu^*) = f(x^*) + \sum_i \lambda^*_i g_i(x^*) \le f(x^*) . $$
所以$\sum_i \lambda^*_i g_i(x^*) = 0$，并且由于每一项至多为$0$，每一项都是$0$。于是$\mathcal{L}(x^*, \lambda^*, \nu^*) = f(x^*)$。对于$\lambda \ge 0$和任意$\nu$，有$\mathcal{L}(x^*, \lambda, \nu) = f(x^*) + \sum_i \lambda_i g_i(x^*) \le f(x^*)$，这是@eq:ldual-saddle的第一个不等式。对于$x \in D$，有$\mathcal{L}(x, \lambda^*, \nu^*) \ge q(\lambda^*, \nu^*) = f(x^*)$，这是第二个不等式。
:::

::: solution exr:ldual-sensitivity-proof
设$G(u, v) = p^*(u, v) - p^* + \langle \lambda^*, u \rangle + \langle \nu^*, v \rangle$。由@eq:ldual-sensitivity得$G \ge 0$和$G(0, 0) = 0$。因此$(0, 0)$是$G$的极小值点。若$p^*$在$(0, 0)$处可微，则$G$也可微，且由费马法则，其在该处的梯度为零。$G$的偏导数为$\frac{\partial p^*}{\partial u_i} + \lambda^*_i$和$\frac{\partial p^*}{\partial v_j} + \nu^*_j$。
:::

::: solution exr:ldual-subgradient-dual
一个方向是@thm:ldual-sensitivity。对于另一个方向，设不等式成立。更大的$u_i$允许更多点，因此对$t > 0$有$p^*(t e_i, 0) \le p^*$，而$p^* - t \lambda_i \le p^*$给出$\lambda_i \ge 0$。对于$x \in D$，取$u = g(x)$和$v = h(x)$。则$x$以$(u, v)$满足约束，所以$f(x) \ge p^*(u, v) \ge p^* - \langle \lambda, g(x) \rangle - \langle \nu, h(x) \rangle$。因此对所有$x \in D$有$\mathcal{L}(x, \lambda, \nu) \ge p^*$，且$q(\lambda, \nu) \ge p^*$。结合弱对偶性，得$q(\lambda, \nu) = p^*$。
:::

::: solution exr:ldual-von-neumann
1. 集合$K = \{ Ax + u : x \in \Delta_n , \ u \ge 0 \}$是凸的，它是紧集与闭锥之和，因此是闭集。若$0 \in K$，则对某个$x \in \Delta_n$有$Ax = -u \le 0$。否则，@thm:cvxs-separation给出向量$y$，使得对所有$z \in K$有$\langle y, z \rangle > 0$。由于$u \ge 0$可以任意大，所以$y \ge 0$，且$y \ne 0$，因此可将$y$缩放到$\Delta_m$。取$x = e_j$和$u = 0$，得$\langle y, A e_j \rangle > 0$。两种情况不能同时发生：$y \ge 0$和$Ax \le 0$给出$\langle y, Ax \rangle \le 0$，而第二种情况给出$\langle y, Ax \rangle = \sum_j x_j \langle y, A e_j \rangle > 0$。
2. 对于$x \in \Delta_n$和$y \in \Delta_m$，有$\langle y, (A - tJ) x \rangle = \langle y, Ax \rangle - t$。若某个$x \in \Delta_n$满足$(A - tJ) x \le 0$，则$\max_y \langle y, Ax \rangle \le t < v$，这与$v$的定义矛盾。因此第1部分给出$y \in \Delta_m$，且对所有$x \in \Delta_n$有$\langle y, Ax \rangle > t$，而定理左边大于$t$。这对每个$t < v$都成立，所以左边至少为$v$，极小极大不等式@prop:ldual-minimax-inequality给出另一方向。
:::

::: solution exr:ldual-cortes-vapnik
1. $\langle a, a \rangle = 2$给出$K = 9$。这四个点中任意两个不同的点，彼此的$\langle a, b \rangle = 0$为$-2$，且都给出$K = 1$。
2. 核函数对偶问题最大化$\sum_k \lambda_k - \frac12 \sum_{k, l} \lambda_k \lambda_l y_k y_l K(a_k, a_l)$，约束为$\lambda \ge 0$和$\sum_k \lambda_k y_k = 0$。它对$\lambda_k$的梯度为$1 - y_k \sum_l \lambda_l y_l K(a_k, a_l)$。当对所有$l$有$\lambda_l = c$时，总和为$c y_k (9 - 1) = 8c y_k$，因为$\sum_l y_l = 0$。因此梯度为$1 - 8c$，在$c = \frac18$处为零。该点可行，且由于目标函数是凹函数、梯度为零，它是最优的。
3. 展开$(1 + \langle a_k, a \rangle)^2 = 1 + 2\langle a_k, a \rangle + \langle a_k, a \rangle^2$。和$\sum_k y_k$与$\sum_k y_k a_k$都是$0$，且$\sum_k y_k \langle a_k, a \rangle^2 = 2(a_1 + a_2)^2 - 2(a_1 - a_2)^2 = 8 a_1 a_2$。所以总和为$\frac18 \cdot 8 a_1 a_2 = a_1 a_2$。每个点都是支持向量，且$\beta = y_k - a_{k1} a_{k2} = 0$。分类器$\operatorname{sign}(a_1 a_2)$正确标记了全部四个点。
:::
