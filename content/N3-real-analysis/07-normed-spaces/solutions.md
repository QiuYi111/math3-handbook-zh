---
title: 答案与解法
---

## 自测

::: answer chk:nsp-normed
1. 函数$x - x^2$在$[0, 1]$上至少为$0$，最大值为$\tfrac14$，出现在$x = \tfrac12$。因此$\lVert f \rVert_\infty = \tfrac14$且$\lVert f \rVert_1 = \tfrac12 - \tfrac13 = \tfrac16$。
2. 第一个不是范数，因为 $\lVert (0, 1) \rVert = 0$。第二个是范数：它只有在 $x_1 = x_2 = 0$ 时才是 $0$，它具有齐次性，且逐项满足三角不等式。
3. 序列$x^{(n)} = (1, \tfrac12, \dots, \tfrac1n, 0, 0, \dots)$位于$c_{00}$中，且$\lVert x^{(n)} - x \rVert_\infty = \tfrac{1}{n+1}$适用于$x = (1/k)$。因此$x^{(n)} \to x$在$\ell^\infty$中，而$x$不在$c_{00}$中。由@thm:mtop-closure-limits可知，$x$位于$c_{00}$的闭包内，所以$c_{00}$不是闭集。
:::

::: answer chk:nsp-uniform
1. 对于$x > 0$，导数$(1 - n x^2)/(1 + n x^2)^2$在$x = 1/\sqrt n$处为零，且$f_n$是奇函数。因此$\lVert f_n \rVert_\infty = f_n(1/\sqrt n) = 1/(2\sqrt n) \to 0$，且$f_n \to 0$在$\mathbb{R}$上一致成立。
2. 它一致收敛到 $\gamma(t) = (t, 0)$，因为 $d_2(\gamma_n(t), \gamma(t)) = |\sin nt|/n \le 1/n$。
3. 不对。$m \ne n$的突起$f_n$在$n + \tfrac12$处的值为$1$，其中$f_m$是$0$。所以$\sup |f_n - f_m| = 1$。
:::

::: answer chk:nsp-banach
1. 是的。如果$f_n(0) = 0$和$f_n \to f$均匀成立，则$f(0) = 0$。因此该集合是Banach空间$C[0, 1]$的一个闭子空间。第二个集合不是子空间：它不包含$0$。
2. 在$[-1, 1]$上，$|x^k/k^2| \le 1/k^2 = M_k$且$\sum M_k$收敛。尾部估计给出$\lVert f - s_{10} \rVert_\infty \le \sum_{k > 10} 1/k^2 < \int_{10}^\infty dx/x^2 = \tfrac{1}{10}$。尾部为$\pi^2/6 - \sum_{k \le 10} 1/k^2 \approx 0.0952$，在$x = 1$处达到。
3. 是的，范数$\lVert x_k \rVert_1 = 2^{-k}$之和为有限值，且$\ell^1$是完备的。部分和$s_n = (\tfrac12, \dots, 2^{-n}, 0, \dots)$到$(2^{-k})$的距离为$\sum_{k > n} 2^{-k} = 2^{-n}$。因此，该级数的和为序列$(\tfrac12, \tfrac14, \tfrac18, \dots)$。
:::

::: answer chk:nsp-limits
1. 在$C[0, 1]$中，$\lVert x^n/n \rVert_\infty = 1/n \to 0$。在$C^1[0, 1]$中，该序列不收敛。若$h$是$\lVert \cdot \rVert_{C^1}$意义下的极限，那么它也是一致极限，所以$h = 0$。但$\lVert x^n/n \rVert_{C^1} \ge \lVert x^{n-1} \rVert_\infty = 1$。
2. 在$x = 1$处值为$0$，对于$x < 1$，有$n x^n \to 0$。因此极限是$0$。导数在$x = n/(n + 1)$处为零，且$\lVert f_n \rVert_\infty = \big( n/(n + 1) \big)^{n+1} \to 1/e$。收敛不是一致的。然而，$\int_0^1 f_n = n/\big( (n + 1)(n + 2) \big) \to 0$。一致收敛足以保证积分极限，但并非必要。
3. 网格是$0, \tfrac12, 1$，数值为$0, \tfrac14, 0$。因此$m = \tfrac14$。两个单元格都给出$(0 + \tfrac14 + \tfrac12)/2 = \tfrac38$，所以$M = \tfrac38$。真实值是$\tfrac14$，且$M - m = \tfrac18 \le Lh/2 = \tfrac14$。
:::

::: answer chk:nsp-operators
1. 行和为$3$和$4$，因此范数是$4$。向量$(1, 1)$在第二行给出$|3 + 1| = 4$。
2. 用上确界范数时是无界的：$f_n(x) = \sin(nx)$有$\lVert f_n \rVert_\infty \le 1$和$f_n'(0) = n$。用$\lVert \cdot \rVert_{C^1}$时是有界的，因为$|f'(0)| \le \lVert f' \rVert_\infty \le \lVert f \rVert_{C^1}$。
3. 这里 $T1 = x/2$ 和 $Tx = x \int_0^1 y^2 \, dy = x/3$。所以 $T^k 1 = (x/2)(1/3)^{k-1}$ 对于 $k \ge 1$。由 @sec:nsp-operators、$\lVert T \rVert = \tfrac12$，所以 $\lVert T^k \rVert \le 2^{-k}$。级数 $\sum_k T^k$ 在 Banach 空间 $L(C[0, 1])$ 中绝对收敛，所以它由 @thm:nsp-absolute-series 收敛。
:::

::: answer chk:nsp-finite-dim
1. 最佳常数是 $a = \tfrac13$ 和 $b = 1$。向量 $(1, 1, 1)$ 使左边取等，向量 $(1, 0, 0)$ 使右边取等。
2. 是的。该空间具有基$1, x, x^2$，因此是有限维的，且@cor:nsp-finite-dim适用。
3. 取$x = e_1 = (1, 0, 0, \dots)$。对于$y \in Y$，$x - y$的首项是$1$，所以$\lVert x - y \rVert_\infty \ge 1$。
:::

## 练习题

::: solution exr:nsp-norms-practice
1. 对于$f(x) = x^3 - x$：$|f|$在$x = 1/\sqrt3$处取最大值$2/(3\sqrt3) \approx 0.385$，且$\lVert f \rVert_1 = \int_0^1 (x - x^3) \, dx = \tfrac14$。导数$3x^2 - 1$的上确界是$2$，所以$\lVert f \rVert_{C^1} = 2 + 2/(3\sqrt3)$。对于$f(x) = \sin(\pi x)$：$\lVert f \rVert_\infty = 1$，$\lVert f \rVert_1 = 2/\pi$，且$\lVert f \rVert_{C^1} = 1 + \pi$。
2. $\lVert x \rVert_1 = 1$，$\lVert x \rVert_2 = (\sum 4^{-k})^{1/2} = 1/\sqrt3$和$\lVert x \rVert_\infty = \tfrac12$。
3. 该数列位于$\ell^1$中$p > 1$，位于$\ell^2$中$p > \tfrac12$，位于$\ell^\infty$中$p \ge 0$，也位于$c_0$中$p > 0$。
:::

::: solution exr:nsp-uniform-or-not
1. 极限是$0$。在$[0, 1]$上，$\sup |x/n| = 1/n$，且收敛一致。在$\mathbb{R}$上，上确界为无穷大，收敛不一致。
2. 极限是$0$。在$x = 1/n$处的值为$\tfrac12$，因此在$[0, 1]$上收敛不一致。在$[1, 2]$上，$f_n(x) \le nx/(n^2 x^2) \le 1/n$，且收敛一致。
3. 极限是$|x|$，如同@prop:nsp-derivative-limit证明中的$0 \le f_n(x) - |x| \le 1/n$。收敛是均匀的。
4. 极限是圆 $(\cos t, \sin t)$，距离在每个 $t$ 处为 $1/n$。收敛是均匀的。
:::

::: solution exr:nsp-matrix-norms
1. 行和为$3$和$4$，因此是$\lVert A \rVert = 4$。
2. 对于$\lVert x \rVert_1 \le 1$，$\lVert Ax \rVert_1 \le \sum_i \sum_j |a_{ij}| |x_j| = \sum_j |x_j| \sum_i |a_{ij}|$，它不超过最大的列和。取列和最大的那一列，其单位向量$e_j$使等号成立。这里列和为$3$和$4$，所以$\lVert A \rVert = 4$。
3. 矩阵$A^2$的行为$(3, -5)$和$(5, 8)$。它的最大行和与最大列和都是$13$，且$13 \le 16 = \lVert A \rVert^2$。
:::

::: solution exr:nsp-integral-operator-norm
1. 对于$f = 1$，$Tf(x) = \int_a^b k(x, y) \, dy$，所以$\lVert T1 \rVert_\infty$等于@sec:nsp-operators给出的界。该界不超过$\lVert T \rVert$，而$\lVert T \rVert$不超过该界。
2. 这里$\int_0^1 |x - y| \, dy = \tfrac12 (x^2 + (1 - x)^2)$，它在$x = 0$和$x = 1$处取最大值$\tfrac12$。函数$f = -1$给出$Tf(0) = \int_0^1 y \, dy = \tfrac12$。所以$\lVert T \rVert = \tfrac12$。
3. 函数$f_\varepsilon$在$|f_\varepsilon| \le 1$处连续。由于$k^2/(|k| + \varepsilon) = |k| - \varepsilon |k|/(|k| + \varepsilon) \ge |k| - \varepsilon$，
$$ Tf_\varepsilon(x_0) = \int_a^b \frac{k(x_0, y)^2}{|k(x_0, y)| + \varepsilon} \, dy \ge \int_a^b |k(x_0, y)| \, dy - \varepsilon (b - a) . $$
所以对每个$\varepsilon > 0$，$\lVert T \rVert$至少等于该界减去$\varepsilon (b - a)$。
:::

::: solution exr:nsp-c0-closed
1. 趋于$0$的序列之和与倍数也趋于$0$，所以$c_0$是子空间。设$x^{(n)} \in c_0$在$\ell^\infty$中趋于$x$，并设$\varepsilon > 0$。取$n$满足$\lVert x^{(n)} - x \rVert_\infty < \varepsilon/2$，再取$K$使得对$k \ge K$有$|x^{(n)}_k| < \varepsilon/2$。那么对$k \ge K$有$|x_k| < \varepsilon$，所以$x \in c_0$。由@thm:cmpl-closed-subspace和@thm:nsp-ck-banach可知，$c_0$是巴拿赫空间。
2. 设 $x \in c_0$，并让 $x^{(n)}$保留 $x$的前 $n$项，其余项替换为 $0$。则 $\lVert x - x^{(n)} \rVert_\infty = \sup_{k > n} |x_k| \to 0$。
3. 由第1部分和第2部分可知，$c_{00}$的闭包含于$c_0$中，且包含$c_0$。对于$x \in c_0$，$|1 - x_k| \to 1$，所以$\lVert (1, 1, \dots) - x \rVert_\infty \ge 1$。序列$0$给出距离$1$，所以距离为$1$。
:::

::: solution exr:nsp-dini-fails
1. $K$不是紧的：$x^n$在$[0, 1)$上递减到连续极限$0$，其上确界为$1$。
2. $f_n$不连续：在$[0, 1]$上定义$f_n = 1$，在$(0, 1/n)$上且$0$其余地方。该序列递减至$0$，且每个$f_n$的上确界为$1$。
3. 不单调：在$[0, 1]$上，设$f_n$为高度为$1$的帐篷函数，定义在$[0, 2/n]$上，顶点位于$1/n$。则$f_n(0) = 0$，且对$n > 2/x$有$f_n(x) = 0$。因此$f_n \to 0$逐点成立，每个$f_n$的上确界为$1$。
4. 极限不连续：$x^n$在$[0, 1]$上递减，其极限在$1$处跳跃。由@thm:nsp-uniform-limit可知，一致极限应为连续。
:::

::: solution exr:nsp-polynomials-incomplete
1. 多项式 $p_n$在 $[0, 1]$上一致收敛于 $e^x$，因此构成一个柯西序列。若 $p_n \to p$在 $P$中，则 $p = e^x$在 $[0, 1]$上成立。于是对每一个 $k$，$p^{(k)} = e^x$在 $(0, 1)$上成立，但 $p$的阶为 $\deg p + 1$的导数是 $0$。
2. 次数不超过$n$的多项式构成一个维数为$n + 1$的子空间，其基为$1, x, \dots, x^n$。它对@cor:nsp-finite-dim封闭。
3. 这个映射是线性的。多项式$x^n$在$[0, 1]$上具有上确界范数$1$，且在$2$处取得$2^n$。因此不存在常数$M$使得$|p(2)| \le M \lVert p \rVert_\infty$成立。
:::

::: solution exr:nsp-power-series-uniform
1. 在$[-1, 1]$、$|x^n/n^2| \le 1/n^2$上，所以@prop:nsp-m-test成立，且和函数连续。
2. 在$[-r, r]$、$|x^{n-1}/n| \le r^{n-1}$和$\sum r^{n-1}$上收敛。应用@prop:nsp-m-test。
3. 在$[-r, r]$上，部分和级数（第一部分）具有连续导数，且由第二部分知其收敛均匀。由@thm:uniform-limit-derivative可知，$f$在$[-r, r]$上可导，且导数如所述。每一个$x \in (-1, 1)$都位于某个$[-r, r]$内部。
:::

::: solution exr:nsp-volterra
1. 由归纳法：$|V^0 f| \le \lVert f \rVert_\infty$，若$|V^k f(t)| \le \lVert f \rVert_\infty t^k/k!$，则$|V^{k+1} f(x)| \le \int_0^x \lVert f \rVert_\infty t^k/k! \, dt = \lVert f \rVert_\infty x^{k+1}/(k + 1)!$。对$x \in [0, 1]$取上确界。
2. 常数$1$给出$V1 = x$，因此得到$\lVert V \rVert = 1$和$\lVert \lambda V \rVert = |\lambda|$。仍然有$\sum_k \lVert \lambda^k V^k \rVert \le \sum_k |\lambda|^k/k! = e^{|\lambda|}$。空间$L(C[0, 1])$由@thm:nsp-bounded-continuous可知是完备的，所以级数由@thm:nsp-absolute-series收敛。
3. 设 $S_n = \sum_{k \le n} \lambda^k V^k$。则 $(I - \lambda V) S_n = S_n (I - \lambda V) = I - \lambda^{n+1} V^{n+1}$，且 $\lVert \lambda^{n+1} V^{n+1} \rVert \le |\lambda|^{n+1}/(n + 1)! \to 0$。与一个固定的有界映射复合，在 $L(C[0, 1])$ 上是连续的，这由界 $\lVert ST \rVert \le \lVert S \rVert \, \lVert T \rVert$ 可知。因此 $(I - \lambda V) S = S (I - \lambda V) = I$。若 $f - \lambda V f = g$，则 $f = S(I - \lambda V) f = Sg$。反之 $(I - \lambda V) S g = g$。
4. 这里 $V^k 1 = x^k/k!$，所以 $f = \sum_k \lambda^k x^k/k! = e^{\lambda x}$。验证：$e^{\lambda x} - \lambda \int_0^x e^{\lambda t} \, dt = 1$。
:::

::: solution exr:nsp-lean
变量声明实赋范空间 $E$、$F$ 和 $G$。

```lean
variable {E F G : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]
  [NormedAddCommGroup F] [NormedSpace ℝ F] [NormedAddCommGroup G] [NormedSpace ℝ G]

example (T : E →L[ℝ] F) (x : E) : ‖T x‖ ≤ ‖T‖ * ‖x‖ :=
  T.le_opNorm x

example (T : E →L[ℝ] F) {M : ℝ} (hM : 0 ≤ M) (h : ∀ x, ‖T x‖ ≤ M * ‖x‖) : ‖T‖ ≤ M :=
  T.opNorm_le_bound hM h

example (S : F →L[ℝ] G) (T : E →L[ℝ] F) : ‖S.comp T‖ ≤ ‖S‖ * ‖T‖ :=
  S.opNorm_comp_le T

example [CompleteSpace E] (x : ℕ → E) (h : Summable fun k => ‖x k‖) : Summable x :=
  h.of_norm
```
:::

::: solution exr:nsp-certified-sup-compute
1. 程序包`examples/N3/supnorm`实现了这一点。它的测试对$n = 1, 2, 5, 20$和$10$运行网格，分别用$100$和$1000$个单元格。测试验证精确最大值位于$[m, M]$，并且$M - m \le Lh/2$。
2. 对于$n = 20$，最大值为$0.017947\dots$，且$L = 41$。要覆盖$10^{-6}$的间隙，网格上需要$20.5$百万个值，而自适应版本只用$54441$个。对于$n = 1$和$\tau = 10^{-3}$，计数分别为$1500$和$209$。自适应版本只在峰值附近划分单元格，因为那里界限接近最佳值。
3. 函数$s_n - f$的利普希茨常数为$\sum_{k \le n} 1/k + \pi/2$。程序对$n = 2, 5, 10$求得$0.3949341$、$0.1813230$和$0.0951663$，各自使用$73$、$161$和$293$个值。这些数等于尾部$t_n$，正如@ex:nsp-cosine-series所预测的。
:::

::: solution exr:nsp-absolute-series
1. 按 $\varepsilon = \tfrac12$ 的柯西条件选取$n_1$，然后依次选取每个$n_{j+1} > n_j$，分别取$\varepsilon = 2^{-(j+1)}$。
2. 由第1部分，$\lVert x_{n_{j+1}} - x_{n_j} \rVert < 2^{-j}$，因此级数绝对收敛，又由假设知它收敛。其部分和为$x_{n_{j+1}} - x_{n_1}$，所以$(x_{n_j})$收敛。
3. 由@prop:cmpl-cauchy-bounded可知，一个柯西序列若有收敛的子列，则它收敛到相同的极限。
4. 在$\ell^1$中，设$\sum \lVert x^{(j)} \rVert_1 = S$为有限值。对每一个$k$，$\sum_j |x^{(j)}_k| \le S$，因此和$y_k = \sum_j x^{(j)}_k$存在。对每一个$K$，$\sum_{k \le K} |y_k - \sum_{j \le n} x^{(j)}_k| \le \sum_{j > n} \lVert x^{(j)} \rVert_1$。令$K \to \infty$：则$y \in \ell^1$，且部分和趋于$y$。
:::

::: solution exr:nsp-norms-induction
1. 在$Y$上，坐标给出了维数为$n - 1$的范数$\lVert \cdot \rVert_1$。由假设，它在$Y$上与$\lVert \cdot \rVert$等价，因此$Y$完备，因为$\mathbb{R}^{n-1}$完备。由@thm:cmpl-closed-subspace可知，完备子空间是闭的。
2. 若$\delta = 0$，则$Y$中的点可以任意接近$e_n$，而$e_n$属于闭集$Y$，这是不对的。当$c \ne 0$时，$\lVert y + c e_n \rVert = |c| \, \lVert e_n - (-y/c) \rVert \ge |c| \delta$。
3. 设 $x = y + c e_n$。由第2部分可知，$|c| \le \lVert x \rVert/\delta$，因此 $\lVert y \rVert \le \lVert x \rVert + |c| \, \lVert e_n \rVert \le (1 + \lVert e_n \rVert/\delta) \lVert x \rVert$。假设给出 $a' > 0$ 且满足 $\lVert y \rVert \ge a' \lVert y \rVert_1$。所以 $\lVert x \rVert_1 = \lVert y \rVert_1 + |c| \le \big( (1 + \lVert e_n \rVert/\delta)/a' + 1/\delta \big) \lVert x \rVert$。
:::

::: solution exr:nsp-dual-c0
1. 该级数绝对收敛，并满足$|\varphi_a(x)| \le \sum |a_k| |x_k| \le \lVert a \rVert_1 \lVert x \rVert_\infty$。为得到另一个界，取由$a_1, \dots, a_n$的符号构成、其后补零的序列$s$，它满足$\lVert s \rVert_\infty \le 1$和$\varphi_a(s) = \sum_{k \le n} |a_k|$。
2. 取同样的$s$，有$\varphi(s) = \sum_{k \le n} \pm a_k = \sum_{k \le n} |a_k| \le \lVert \varphi \rVert$。令$n \to \infty$：则$a \in \ell^1$，且$\lVert a \rVert_1 \le \lVert \varphi \rVert$。
3. 两个映射$\varphi$和$\varphi_a$在每个$e_k$上一致，因此由线性，在$c_{00}$上一致。两者都连续，且由@exr:nsp-c0-closed知$c_{00}$在$c_0$中稠密。所以它们在$c_0$上一致。
:::

::: solution exr:nsp-riesz-best
1. 设$d$为距离，取$y_n \in Y$满足$\lVert v - y_n \rVert \to d$。$y_n$有界，且由@cor:nsp-finite-dim知$Y$的闭球是紧的。某个子列收敛到某$y_0 \in Y$，且$\lVert v - y_0 \rVert = d$。于是对$\lVert v - y_0 \rVert = d$的情形使用里斯引理，得到$\lVert x - y \rVert \ge 1$。
2. 集合$Y$是连续映射下$\{ 0 \}$的原像，所以是闭集。对$y \in Y$，$|\varphi(x)| = |\varphi(x - y)| \le \lVert \varphi \rVert \, \lVert x - y \rVert$，所以距离至少为$|\varphi(x)|/\lVert \varphi \rVert$。反之，取$z$满足$\lVert z \rVert \le 1$和$\varphi(z) > \lVert \varphi \rVert - \varepsilon$。则$y = x - (\varphi(x)/\varphi(z)) z$属于$Y$，且$\lVert x - y \rVert \le |\varphi(x)|/(\lVert \varphi \rVert - \varepsilon)$。
3. 由@exr:nsp-dual-c0，$\lVert \varphi \rVert = \sum 2^{-k} = 1$。设$x \in c_0$满足$\lVert x \rVert_\infty = 1$。则当$k$充分大时，有$|x_k| < 1$，因此$|\varphi(x)| \le \sum 2^{-k} |x_k| < 1$。由第2部分，点$x$到$Y$的距离小于$1$。
:::

::: solution exr:nsp-power-series-trace
1. 设$\varepsilon > 0$，取$N$使得对$m, n \ge N$和$x \in (a, b)$有$|f_n(x) - f_m(x)| < \varepsilon$。在$x = a$处，函数$f_n - f_m$的值是它在$(a, b)$中各点值的极限，所以$|f_n(a) - f_m(a)| \le \varepsilon$。在$b$处同理。
2. 部分和是多项式，因此第1部分表明它们在$[-1, 1]$上是一致柯西序列。由@prop:nsp-uniformly-cauchy可知，该级数在$[-1, 1]$上一致收敛。特别地，该级数在$1$和$-1$处收敛。
3. 级数$\sum 1/n$发散，所以由第2部分，级数$\sum x^n/n$不能在$(-1, 1)$上一致收敛。对$[0, 1]$用第1部分，对$[0, 1)$也得到同样的结论。当$\sum (-1)^n x^n/n$和$0 \le x \le 1$时，各项大小递减，且由@thm:alternating-series-test可知，$n$项之后的余项不超过$x^{n+1}/(n + 1) \le 1/(n + 1)$。
:::

::: solution exr:nsp-parallelogram
1. 展开$\langle x \pm y, x \pm y \rangle$，并将两个结果相加。
2. 在$\ell^1$中，$\lVert e_1 + e_2 \rVert^2 + \lVert e_1 - e_2 \rVert^2 = 8$和$2 \lVert e_1 \rVert^2 + 2 \lVert e_2 \rVert^2 = 4$。在$\ell^\infty$中，左边是$2$，右边是$4$。在$C[0, 1]$中，取$f$和$g$，其上确界范数均为$1$，其中$f = 0$在$[\tfrac12, 1]$上，$g = 0$在$[0, \tfrac12]$上。于是$\lVert f \pm g \rVert_\infty = 1$，两边分别是$2$和$4$。
3. 这个形式给出$\tfrac14 \lVert 2x \rVert^2 = \lVert x \rVert^2$。它具有对称性，因为$\lVert x - y \rVert = \lVert y - x \rVert$。
4. 对$(x + y, z)$用该法则，得$\lVert x + z + y \rVert^2 + \lVert x - z + y \rVert^2 = 2 \lVert x + y \rVert^2 + 2 \lVert z \rVert^2$。对$(x - y, z)$用该法则，把$y$换成$-y$，也得到相同结果。用第一个方程减去第二个方程：左边变为$4 \langle x + z, y \rangle + 4 \langle x - z, y \rangle$，右边变为$8 \langle x, y \rangle$。取$z = x$时，得$\langle 2x, y \rangle = 2 \langle x, y \rangle$，因为$\langle 0, y \rangle = 0$。现在令$u = x + z$和$u' = x - z$。则$\langle u, y \rangle + \langle u', y \rangle = 2 \langle (u + u')/2, y \rangle = \langle u + u', y \rangle$。
5. 可加性给出了正整数情形的结论，且$\langle -x, y \rangle = -\langle x, y \rangle$由定义得出。对于$c = p/q$，$q \langle c x, y \rangle = \langle p x, y \rangle = p \langle x, y \rangle$。式$\langle cx, y \rangle = c \langle x, y \rangle$两边关于$c$都是连续的，因为范数是连续的。有理数在$\mathbb{R}$中是稠密的，因此该结论对实数$c$也成立。
:::

::: solution exr:nsp-riesz-compact
1. 集合$N$是连续线性映射$I - T$下$\{ 0 \}$的原像，因此是一个闭子空间。
2. 若$x \in N$且$\lVert x \rVert \le 1$，则$x = Tx$属于单位球的像。因此，$N$的闭单位球是紧集的闭子集，所以是紧的。
3. 对赋范空间$N$应用@cor:nsp-compact-ball，可知空间$N$是有限维的。
4. 恒等映射把单位球映到自身。由@cor:nsp-compact-ball知，只有有限维时闭单位球才是紧的。
:::
