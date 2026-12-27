---
title: 自伴扩展
---

设$A$为闭对称算子。满足$A \subset B$的自伴算子$B$是$A$的一个**自伴延拓**。在$A \subset B = B^*$中取伴随得$B \subset A^*$，因此每一个自伴延拓都位于$A$与$A^*$之间。根据冯·诺依曼公式，它是$A^*$在$D(A)$加上$K_+ \oplus K_-$的一个子空间上的限制。本节将找出相应的子空间。

## 边界形式

对于$y, z \in D(A^*)$设
$$ [y, z] = \langle A^* y, z \rangle - \langle y, A^* z \rangle . $$ {#eq:sadj-boundary-form}
这个名字来源于微分算子，其中这是分部积分的边界项。当$y$或$z$位于$D(A)$内时，根据$A^*$的定义，该形式为零。因此，对于$y = x + u_+ + u_-$和$z = x' + v_+ + v_-$如@eq:sadj-von-neumann-formula所述的情况，只有缺损部分有贡献，展开使用$A^* u_\pm = \pm i u_\pm$可得
$$ [y, z] = 2 i \big( \langle u_-, v_- \rangle - \langle u_+, v_+ \rangle \big) . $$ {#eq:sadj-boundary-form-deficiency}
设$B$为一个具有$A \subset B \subset A^*$的算子。则$B^* \subset A^*$，且$y \in D(A^*)$属于$D(B^*)$当且仅当对所有$z \in D(B)$有$\langle y, B z \rangle = \langle A^* y, z \rangle$。由于$B z = A^* z$，这给出
$$ D(B^*) = \{ y \in D(A^*) : [y, z] = 0 \text{ for all } z \in D(B) \} , \qquad B^* = A^* \text{ on } D(B^*) . $$ {#eq:sadj-extension-adjoint}
特别地，$B$在所有$y, z \in D(B)$上对称当且仅当$[y, z] = 0$。

::: theorem thm:sadj-extensions (冯·诺依曼扩展定理)
设$A$是闭合且对称的，其缺项子空间为$K_\pm$。

1. 对于从$K_+$到$K_-$的每一个幺正映射$U$，算子$A_U$具有
$$ D(A_U) = \{ x + u + U u : x \in D(A), \ u \in K_+ \} , \qquad A_U(x + u + U u) = A x + i u - i U u , $$
是$A$的自伴延拓。
2. $A$的每个自伴延拓都是恰好一个$A_U$，即恰好对应一个$U$。
3. $A$有自伴延拓，当且仅当$n_+ = n_-$。若$n_+ = n_- = n < \infty$，则$A$的自伴延拓恰好是满足$A \subset B$和$\dim D(B) / D(A) = n$的对称算子$B$。
:::

这就是**冯·诺依曼延拓定理**。$K_\pm$的维数是希尔伯特维数，即某个规范正交基的基数。

::: proof
第一部分：$A_U$是$A^*$在$D(A_U)$上的限制，对于$u, v \in K_+$，@eq:sadj-boundary-form-deficiency给出$[u + U u, v + U v] = 2 i (\langle U u, U v \rangle - \langle u, v \rangle) = 0$。因此$A_U$是对称的。令$y = x + u_+ + u_- \in D(A_U^*)$。由@eq:sadj-extension-adjoint知，对所有$v \in K_+$、$0 = [y, v + U v] = 2 i \big( \langle u_-, U v \rangle - \langle u_+, v \rangle \big) = 2 i \langle U^{-1} u_- - u_+, v \rangle$，由于$U^{-1} = U^*$。所以$u_+ = U^{-1} u_-$，即$u_- = U u_+$，且$y \in D(A_U)$。故$A_U^* \subset A_U$，且$A_U$是自伴的。

第2部分。设 $B$ 为自伴扩张。则 $A \subset B \subset A^*$。又因为 $D(A) \subset D(B)$，空间 $D(B)$ 是 $D(A) \oplus M$ 与 $M = D(B) \cap (K_+ \oplus K_-)$ 的直和。若 $u_+ + u_- \in M$，则 $[y, y] = 0$ 和 @eq:sadj-boundary-form-deficiency 给出 $\lVert u_+ \rVert = \lVert u_- \rVert$。因此 $u_+$ 决定了 $u_-$，且 $M$ 是一个从子空间 $D_U \subset K_+$ 到 $K_-$ 的等距映射 $U$ 的图象 $\{ u + U u : u \in D_U \}$。若 $v \in K_+$ 与 $D_U$ 正交，则 $[v, x + u + U u] = -2 i \langle v, u \rangle = 0$ 在 $D(B)$ 上成立，于是 $v \in D(B^*) = D(B)$，即 $v \in D_U$ 且 $U v = 0$，从而 $v = 0$。同样，$U$ 的值域在 $K_-$ 中稠密。$U$ 的定义域和值域都是闭的，因为 $M$ 在 $D(A^*)$ 中闭，且 $U$ 是等距的。因此 $U$ 是从 $K_+$ 到 $K_-$ 的酉映射，且 $B = A_U$。映射 $U$ 由 $D(B)$ 唯一决定。

第3部分。从 $K_+$ 到 $K_-$ 的酉映射存在，当且仅当两个空间的维数相同，所以第一个结论可由第1部分和第2部分推出。设 $n_\pm = n < \infty$。每个 $A_U$ 都满足 $\dim D(A_U) / D(A) = n$。反之，设 $B \supset A$ 对称且满足 $\dim D(B) / D(A) = n$。则 $B \subset B^* \subset A^*$。并且与第2部分一样，空间 $M$ 是一个从 $K_+$ 的 $n$ 维子空间到 $K_-$ 的等距映射的图象，该子空间就是 $K_+$。同维数有限维空间之间的等距映射是酉映射，故 $B = A_U$。
:::

若 $n_+ = n_- = 0$，唯一的扩张就是 $A$ 本身，此时它是自伴的。若 $n_+ \ne n_-$，则没有扩张。若 $n_+ = n_- = n \ge 1$，自伴扩张构成酉群 $U(n)$ 的一个副本，是实维数为 $n^2$ 的流形。

::: example ex:sadj-momentum-extensions (动量的圆)
对 $(0, 1)$ 上的 $\bar A_c$，由 @ex:sadj-momentum-indices 得 $K_+ = \mathbb{C} e^{-x}$ 和 $K_- = \mathbb{C} e^{x}$；又因 $e^{x - 1} = e^{-(1 - x)}$，有 $\lVert e^{x - 1} \rVert = \lVert e^{-x} \rVert$。所以酉映射为 $U e^{-x} = \alpha e^{x - 1}$，其中 $|\alpha| = 1$；以及 $D(A_U) = H^1_0(0, 1) \oplus \mathbb{C} f$，其中 $f(x) = e^{-x} + \alpha e^{x - 1}$。现在由 $f(0) = 1 + \alpha e^{-1}$ 和 $f(1) = e^{-1} + \alpha$ 可得：每个 $u \in D(A_U)$ 都满足 $u(1) = \beta u(0)$，其中 $\beta = \frac{\alpha + e^{-1}}{1 + e^{-1} \alpha}$。对 $|\alpha| = 1$，有 $|\alpha + e^{-1}| = |\bar\alpha(\alpha + e^{-1})| = |1 + e^{-1} \bar \alpha| = |1 + e^{-1} \alpha|$，所以 $|\beta| = 1$，且 $\alpha \mapsto \beta$ 是单位圆上的双射（一个保持圆的莫比乌斯映射）。$D(A_U)$ 和 $D(A_\theta)$（其中 $e^{i\theta} = \beta$）都包含 $H^1_0(0, 1)$，余维数为 $1$；又 $D(A_U) \subset D(A_\theta)$，因此二者相等。所以，$A_c$ 的自伴扩张恰好是满足 $\theta \in [0, 2\pi)$ 的算子 $A_\theta$，其中 @sec:sadj-opening。

在 $(0, \infty)$ 上，指标为 $(1, 0)$；而 $C_c^\infty(0, \infty)$ 上的 $-i \frac{d}{dx}$ 根本没有自伴扩张。半直线上在 $0$ 处有墙的粒子没有动量可观测量，但其能量 $-\frac{d^2}{dx^2}$ 没有问题（@exr:sadj-half-line-indices 和 @sec:sadj-weyl）。
:::

## 区间上的二阶导数

设 $A = -\frac{d^2}{dx^2}$ 作用在 $C_c^\infty(0, 1)$ 上。由 @lem:sadj-weak-derivative（取 $m = 2$）和 @ex:sadj-momentum-adjoint 的论证，$A^*$ 是 $H^2(0, 1)$ 上的 $-\frac{d^2}{dx^2}$。方程 $-u'' = \pm i u$ 各自有两个线性无关的光滑解，都在 $L^2(0, 1)$ 中，因此指标为 $(2, 2)$，自伴扩张构成 $U(2)$ 的一个副本，实维数为 $4$。两次分部积分给出 $y, z \in H^2(0, 1)$ 的边界形式：
$$ [y, z] = \overline{y(1)} z'(1) - \overline{y'(1)} z(1) - \overline{y(0)} z'(0) + \overline{y'(0)} z(0) . $$ {#eq:sadj-boundary-form-interval}

设 $\beta(u) = (u(0), u'(0), u(1), u'(1)) \in \mathbb{C}^4$。次数不超过 $3$ 的多项式取遍 $\beta$ 的所有值，所以 $\beta$ 是满射。若 $x \in D(\bar A)$，则对每个 $z \in H^2(0, 1)$ 都有 $[z, x] = 0$，因为 $\bar A = A^{**}$；取为多项式的 $z$，可得 $\beta(x) = 0$。由于 $\dim H^2(0, 1) / D(\bar A) = n_+ + n_- = 4 = \dim H^2(0, 1) / \ker \beta$，我们得到 $D(\bar A) = \ker \beta$。由 @thm:sadj-extensions 的第3部分，自伴扩张是 $A^*$ 在 $\{ u \in H^2(0, 1) : \beta(u) \in L \}$ 上的限制，其中 $L \subset \mathbb{C}^4$ 是一个使形式 @eq:sadj-boundary-form-interval 为零的 $2$ 维子空间。四类例子：

1. 狄利克雷：$u(0) = u(1) = 0$，算子 $A_D$ 由 @ex:sadj-dirichlet 给出，特征值为 $(k\pi)^2$，$k \ge 1$。
2. 诺伊曼：$u'(0) = u'(1) = 0$，特征值为 $(k\pi)^2$，$k \ge 0$，特征函数为 $\cos k\pi x$。
3. 周期：$u(0) = u(1)$ 和 $u'(0) = u'(1)$，特征值为 $(2\pi k)^2$，对 $k \ge 1$ 每个都是 $2$ 重。
4. 罗宾：$u'(0) = h u(0)$ 和 $u'(1) = -h u(1)$，其中 $h$ 为实数。该形式 @eq:sadj-boundary-form-interval 为 $-h \overline{y(1)} z(1) + h \overline{y(1)} z(1) - h \overline{y(0)} z(0) + h \overline{y(0)} z(0) = 0$。

求特征值时，注意到罗宾条件关于$x \mapsto 1 - x$对称，因此特征函数可取关于$\frac{1}{2}$为偶函数或奇函数。对于$\lambda = k^2 > 0$，偶函数$\cos k(x - \frac{1}{2})$和奇函数$\sin k(x - \frac{1}{2})$恰好满足该条件的情形是：
$$ F_e(\lambda) = k \sin \tfrac{k}{2} - h \cos \tfrac{k}{2} = 0 , \qquad F_o(\lambda) = \cos \tfrac{k}{2} + \frac{h}{k} \sin \tfrac{k}{2} = 0 . $$ {#eq:sadj-robin-equations}
对于$\lambda = -\kappa^2 < 0$，函数$\cosh$和$\sinh$给出$F_e = -\kappa \sinh \frac{\kappa}{2} - h \cosh \frac{\kappa}{2}$和$F_o = \cosh \frac{\kappa}{2} + \frac{h}{\kappa} \sinh \frac{\kappa}{2}$，在$\lambda = 0$处，得到$F_e = -h$和$F_o = 1 + \frac{h}{2}$。两个函数在$\lambda$内均连续。

特征值在哪里？对于定义域中的 $u$，分部积分给出 $\langle u, -u'' \rangle = \int_0^1 |u'|^2 \, dx + h \big( |u(0)|^2 + |u(1)|^2 \big)$，所以当 $h \ge 0$ 时，所有特征值都 $\ge 0$。当 $h < 0$ 时，负根 $\lambda = -\kappa^2$ 满足 $\kappa = |h| \tanh \frac{\kappa}{2}$ 或 $\kappa \tanh \frac{\kappa}{2} = |h|$，两者都推出 $\kappa < 2 |h| + 2$。所以从 $-(2|h| + 2)^2$ 开始扫描即可找到全部特征值。

::: algorithm alg:sadj-robin-eigenvalues (用二分法求罗宾特征值)
1. 输入：参数 $h$，特征值的个数 $n$，步长 $\delta$（我们取 $\delta = 0.01$）
2. 设$L = -1$若$h \ge 0$，且$L = -(2|h| + 2)^2 - 1$若$h < 0$
3. 对 @eq:sadj-robin-equations 中的 $F_e$ 和 $F_o$ 分别沿 $\lambda = L, L + \delta, L + 2\delta, \dots$ 逐个前进；当 $F$ 在 $[\lambda, \lambda + \delta]$ 上变号时，二分到宽度 $10^{-12}$，并保留该根
4. 当每个函数都有 $n$ 个根时停止，并按递增顺序返回最小的 $n$ 个根
:::

函数`RobinEigenvalues`在`examples/N12/extensions/extensions.go`中实现@alg:sadj-robin-eigenvalues。

偶根和奇根分别求出，所以即使两个特征值几乎相等（如 $h = -10$ 时），也不会漏掉。表中列出前三个特征值；@fig:sadj-robin 显示它们随 $h$ 在整个实数轴上的变化。

| $h$ | $\lambda_1$ | $\lambda_2$ | $\lambda_3$ |
| --- | --- | --- | --- |
| $-10$ | $-100.0181$ | $-99.9818$ | $15.0716$ |
| $0$ | $0$ | $9.8696$ | $39.4784$ |
| $10$ | $6.9047$ | $28.1677$ | $65.0787$ |
| $100$ | $9.4865$ | $37.9473$ | $85.3867$ |

当 $h \to \infty$ 时，它们升至狄利克雷值 $\pi^2$，$4\pi^2$ 和 $9\pi^2$；当 $h \to -\infty$ 时，前两个像 $-h^2$ 一样下降（@exr:sadj-robin-compute）。

::: figure fig:sadj-robin {fig=n12-sadj-robin width=0.9}
$-\frac{d^2}{dx^2}$ 在 $(0, 1)$ 上满足罗宾条件 $u'(0) = h u(0)$，$u'(1) = -h u(1)$ 时的前三个特征值随 $\arctan h$ 的变化，以便容纳整个参数轴。在 $h = 0$ 时它们是诺伊曼值 $0$，$\pi^2$，$4\pi^2$；当 $h \to \infty$ 时趋于狄利克雷值 $\pi^2$，$4\pi^2$，$9\pi^2$（虚线）；当 $h \to -\infty$ 时其中两个降至 $-\infty$。
:::

## 常见错误

1. 因为算子在其定义域上满足 $\langle y, A x \rangle = \langle A y, x \rangle$ 就称其为自伴。这其实是 symmetry；自伴还要求 $D(A^*) = D(A)$，而 $A_c$ 在 $(0, 1)$ 上显示了其中的差距。
2. 由 $n_+ = n_-$ 断定自伴扩张唯一。指标相等只给出存在性；唯一性需要 $n_+ = n_- = 0$。

::: check chk:sadj-extensions
1. @ex:sadj-momentum-extensions 中哪个 $\alpha$ 给出周期条件 $u(1) = u(0)$？
2. 证明条件 $u(0) = 0$，$u'(1) = 0$ 给出 $-\frac{d^2}{dx^2}$ 在 $C_c^\infty(0, 1)$ 上的自伴扩张，并求其特征值。
:::
