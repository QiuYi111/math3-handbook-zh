---
title: 答案与解法
---

## 自我检测

::: answer chk:ept-opening
1. 特征多项式是 $z^{8} - 10^{-16}$，所以特征值是 $10^{-2} e^{2 \pi i k / 8}$，模为 $0.01$。
2. $T$是对称的，因此其特征向量矩阵是正交的且$\kappa(V) = 1$。
3. 每一点都在半径约为$0.1$的圆盘内，是某个在$10^{-16}$中与$J_{16}$距离不超过的矩阵的特征值。
:::

::: answer chk:ept-left-right
1. $y = e_2$ 和 $x = (c, 1)$，所以 $\lvert y^{*} x \rvert = 1$ 和 $\kappa(2) = \lVert x \rVert = \sqrt{1 + c^{2}}$。
2. $A x = \lambda x$与实数$\lambda$相乘得到$x^{*} A = \lambda x^{*}$，因此$y = x$。
3. 关于$\lVert E \rVert$在间隙$0.001$上的情况，即$10^{-3}$弧度。
:::

::: answer chk:ept-normality
1. $A$是三角形，其两个一在$N$中，所以$\operatorname{dep}(A) = \sqrt{2}$。
2. 然后 $A = Q D Q^{*}$ 以 $D$ 为对角线，且 $D$ 与 $D^{*}$ 可交换。
3. $\theta = 2 \cdot 10^{-8}$，且上界为$\theta^{1/2} = 1.4 \cdot 10^{-4}$。
:::

::: answer chk:ept-hermitian
1. $A + E$的特征值为$1.6 \pm 0.51$，即$1.090$和$2.110$。动作$0.090$和$0.110$位于$\lVert E \rVert = 0.2$下方，它们的平方和为$0.020 \le \lVert E \rVert_F^{2} = 0.04$。
2. 各项非负，且$W$的每一行和每一列都是单位向量。
3. $\lvert \lambda - 2 \rvert \le 10^{-4} / 1 = 10^{-4}$.
:::

::: answer chk:ept-subspaces
1. $X^{\mathsf T} Y = \operatorname{diag}(1, 0)$，所以角度为 0 和 $\pi / 2$。
2. 依韦伊所述，$A + E$在1和2附近的特征值位于$[0.9, 2.1]$中，因此$\delta = 7.9$且正弦值至多为$0.1 / 7.9 = 0.013$。
3. 扰动后的特征值位于$[0.99, 1.01]$，因此其与$1.001$之间的差距$\delta$最多为$0.011$。所以该上界至少约为0.9，且无实际意义。
:::

::: answer chk:ept-pseudospectra
1. 0 和 1 附近半径为 $0.6$ 的开圆盘的并集（@prop:ept-normal-pseudospectra），是连通的。
2. $E = 10^{-16} e_{16} e_1^{\mathsf T}$，由@eq:ept-corner得出。
3. $z I - U^{*} A U = U^{*} (z I - A) U$的奇异值为$z I - A$。
:::

::: answer chk:ept-field
1. 从1到$i$的线段，以及$\omega(A) = 1$。
2. 共轭对称部分的行是$(0, 1)$和$(1, 0)$，因此$\omega(A) = 1$，而$\lVert e^{tA} \rVert = \lVert I + t A \rVert$开始以斜率1增长。
3. $\lVert \sum_k A^k / z^{k + 1} \rVert \le \sum_k \lVert A \rVert^{k} / \lvert z \rvert^{k + 1} = 1 / (\lvert z \rvert - \lVert A \rVert)$。所以$\Lambda_\varepsilon(A)$位于圆盘$\lvert z \rvert < \lVert A \rVert + \varepsilon$内。
:::

## 练习题

::: solution exr:ept-kappa-2x2
1. 第1题：$x = e_1$和$y = (1, -c)$。第2题：$x = (c, 1)$和$y = e_2$。在两种情况下都是$\lvert y^{*} x \rvert = 1$和$\kappa = \sqrt{1 + c^{2}}$。
2. $J_2 x = 0$给出$x = e_1$，且$y^{*} J_2 = 0$给出$y = e_2$。
:::

::: solution exr:ept-field-diagonal
1. $x^{*} A x = \lvert x_1 \rvert^{2} + 2 \lvert x_2 \rvert^{2}$与$\lvert x_1 \rvert^{2} + \lvert x_2 \rvert^{2} = 1$在$[1, 2]$中取遍所有值。
2. $\lvert x_1 \rvert^{2} + i \lvert x_2 \rvert^{2} - \lvert x_3 \rvert^{2}$沿顶点为1、$i$和$-1$的闭合三角形运行。
:::

::: solution exr:ept-diagonal-pseudospectra
0 和 1 附近的开圆盘（半径为 $\varepsilon$）的并集（@prop:ept-normal-pseudospectra）。它在 $\varepsilon > 1/2$ 时连通。
:::

::: solution exr:ept-dep-2x2
1. 由@eq:ept-dep，$\operatorname{dep}(A)^{2} = 1 + c^{2} + 4 - 1 - 4 = c^{2}$。$J_n$是其自身的舒尔形式，具有$\lVert N \rVert_F^{2} = n - 1$。
2. 在$A A^{\mathsf T} = A^{\mathsf T} A$中，$(1, 1)$项给出$q^{2} = r^{2}$，而$(1, 2)$项给出$(p - s)(r - q) = 0$。反之，这两种矩阵都与它们的转置可交换。
:::

::: solution exr:ept-elliptical
1. 焦点是1和3，半短轴是$\operatorname{dep}(A) / 2 = 1$，半长轴是$\sqrt{1 + 1}$。所以$(u - 2)^{2} / 2 + v^{2} \le 1$。
2. 两个焦点都在原点，短轴长度为 2。显然，$x^{*} A x = 2 \bar{x}_1 x_2$取模不超过 1 的所有值。
3. $r(A) \le \lVert A \rVert$是清楚的。写出$A = H + i K$的埃尔米特形式$H$，$K$。然后$x^{*} H x = \operatorname{Re} x^{*} A x$，因此$\lVert H \rVert \le r(A)$，同样地$\lVert K \rVert \le r(A)$，所以$\lVert A \rVert \le 2 r(A)$。在第二部分，$\lVert A \rVert = 2$和$r(A) = 1$。
:::

::: solution exr:ept-field-basic
$W(A)$ 是紧致单位球面的连续像。$x \mapsto U x$ 将球面映射到自身，$x^{*} (\alpha A + \beta I) x = \alpha x^{*} A x + \beta$ 也是如此。若 $A = U \Lambda U^{*}$，则有 $x^{*} A x = \sum_i \lvert c_i \rvert^{2} \lambda_i$ 且 $c = U^{*} x$，权重 $\lvert c_i \rvert^{2}$ 遍历所有凸权重。
:::

::: solution exr:ept-nonnormal
1. $A + E$的特征值为$\pm \sqrt{t \delta}$，因此平方移动的总和为$2 t \delta$，在$\lVert E \rVert_F^{2} = \delta^{2}$之上当$2 t > \delta$时成立。
2. $A x - \theta x = t \sin^{2} \varphi \, (\sin \varphi, -\cos \varphi)$. $\lvert \theta \rvert$ 与残差的比值为 $\lvert \cot \varphi \rvert$，当 $\varphi \to 0$ 时该比值无界。
:::

::: solution exr:ept-canonical-svd
$X^{\mathsf T} Y$ 的行是 $(1/2, 1/2)$ 和 $(1/2, -1/2)$，它是正交矩阵的 $1 / \sqrt{2}$ 倍。两个角都是 45 度。$\operatorname{span}(e_1, e_2)$ 的每个单位向量都是主向量，例如 $e_1$ 对应 $(1, 0, 1, 0) / \sqrt{2}$。
:::

::: solution exr:ept-kato-temple-2x2
记 $s = \sin \varphi$、$c = \cos \varphi$，则 $\theta = 1 + 2 s^{2}$，$r = (-2 s^{2} c, 2 c^{2} s)$，所以 $\lVert r \rVert = 2 s c = \sin 2 \varphi$。于是 $\beta - \theta = 2 c^{2}$，$\theta - \lVert r \rVert^{2} / (\beta - \theta) = 1 + 2 s^{2} - 2 s^{2} = 1$。
:::

::: solution exr:ept-wilkinson
特征多项式 $z^{2} - 3 z + 2 - c e$ 的判别式为 $1 + 4 c e$，在 $e = -1 / (4 c) = -0.0025$ 时为零。界值 @eq:ept-wilkinson 约为 $\lVert A \rVert / c \approx 1$，大了约 400 倍。
:::

::: solution exr:ept-henrici-2x2
1. 当 $n = 2$ 时，证明给出 $\delta^{2} \le \lVert E \rVert \delta + \nu \lVert E \rVert$。该二次方程的正根不超过 $\lVert E \rVert + (\nu \lVert E \rVert)^{1/2}$。
2. $\theta = n \varepsilon$，因此该上界是 $n^{1/n} \varepsilon^{1/n}$，大了 $n^{1/n} < 1.45$ 倍。
:::

::: solution exr:ept-davis-kahan-residual
令 $S = X_2^{*} \hat{X}$，则 $X_2^{*} R = \Lambda_2 S - S M$。如同 @thm:ept-davis-kahan 的证明，取 $c = (a + b) / 2$ 和 $\rho = (b - a) / 2$，得 $\lVert (\Lambda_2 - c I) S \rVert \ge (\rho + \delta) \lVert S \rVert$ 和 $\lVert S (M - c I) \rVert \le \rho \lVert S \rVert$，因为 $M - c I$ 是埃尔米特矩阵，特征值在 $[-\rho, \rho]$ 中。所以 $\delta \lVert S \rVert \le \lVert R \rVert$。
:::

::: solution exr:ept-pseudospectra-components
1. $\sigma_{\min}(z I - A)$ 关于 $z$ 连续，且 $\sigma_{\min}(z I - A) \ge \lvert z \rvert - \lVert A \rVert$。
2. $\bar{z} I - A^{*} = (z I - A)^{*}$.
3. 设 $\Omega$ 是一个不含特征值的连通分支。在其边界上 $\lVert (z I - A)^{-1} \rVert \le 1 / \varepsilon$。由最大原理，解析函数 $u^{*} (z I - A)^{-1} v$ 在 $\Omega$ 上的模不超过 $1 / \varepsilon$。在单位向量 $u$、$v$ 上取最大值，得到 $\lVert (z I - A)^{-1} \rVert \le 1 / \varepsilon$ 在 $\Omega$ 上成立，矛盾。
:::

::: solution exr:ept-support
1. $\operatorname{Re}(e^{-i \phi} x^{*} A x) = x^{*} H_\phi x$，它在单位向量 $x$ 上的最大值为 $\lambda_1(H_\phi)$。
2. 由第 1 部分，$W(A)$ 位于每个半平面中。紧凸集 $W(A)$ 外的点可被一条直线与它严格分离，因此位于其中一个半平面之外。
:::

::: solution exr:ept-kreiss
1. 当 $r > 1$ 时，圆的周长为 $2 \pi r$，且 $\lVert (z I - A)^{-1} \rVert \le K(A) / (r - 1)$ 在圆上。所以 $\lVert A^k \rVert \le r^{k + 1} K(A) / (r - 1)$。取 $r = 1 + 1 / (k + 1)$，这不超过 $e (k + 1) K(A)$。
2. 分部积分得 $A^k = -\frac{1}{2 \pi i (k + 1)} \oint z^{k + 1} R'(z) \, dz$，其中 $R(z) = (z I - A)^{-1}$。对单位向量 $u$ 和 $v$，$f = u^{*} R v$ 是次数为 $n$ 的有理函数，而 $\oint \lvert f' \rvert \lvert dz \rvert$ 是圆在 $f$ 下的像的弧长。Spijker 引理给出上界 $2 \pi n$ 乘以该函数在圆上的最大模 [@spijker1991]，此处为 $K(A) / (r - 1)$。所以对同一个 $r$，$\lvert u^{*} A^k v \rvert \le n r^{k + 1} K(A) / ((k + 1)(r - 1)) \le e n K(A)$ 成立。
:::

::: solution exr:ept-gershgorin
令 $F = V^{-1} E V$。$\Lambda + F$ 的第 $i$ 个圆盘位于以 $\lambda_i$ 为圆心、半径为 $\lVert F \rVert_\infty$ 的圆盘内。若这些圆盘两两不相交，则由 @thm:man-gershgorin，每个圆盘恰含一个特征值。在 $D^{-1} (\Lambda + F) D$ 中，大的 $d_i$ 将第 $i$ 行对角线外的元素除以 $d_i$，但将第 $i$ 列乘以 $d_i$，所以其他圆盘变大。
:::

::: solution exr:ept-convection
1. 这里下面元素为 $a = -54.12$，上面元素为 $c = -13.12$ 和 $d = 67.24$。由于 $a c > 0$，$D = \operatorname{diag}((a / c)^{j / 2})$ 使 $D^{-1} A D$ 对称。特征值 $d - 2 \sqrt{a c} \cos(k \pi / 41)$ 从 $14.10$ 到 $120.38$。
2. 在 $z = 67.24$ 处，$\sigma_{\min}(z I - A) \approx 2.5 \cdot 10^{-11}$；在 $67.24 + 20 i$ 处约为 $3 \cdot 10^{-5}$。所以 $\Lambda_{0.001}(A)$ 延伸到离轴 20 个单位远处。这些集合填满了由 $d + a e^{i t} + c e^{-i t}$ 描出的椭圆的大部分。
3. $\kappa(D) = 4.125^{19.5} \approx 10^{12}$。该矩阵远非正规矩阵，其实特征值几乎不能说明 $A + E$ 的情况。
:::

::: solution exr:ept-lean
对角线外的行和分别为 $1 < 4$ 和 $2 < 5$。该引理把断言归结为这两个和，`fin_cases` 将各行分开，而 `simp` 配合 `norm_num` 计算这些和。

```lean
import Mathlib

theorem ept_nonsingular : (!![(4 : ℝ), 1; 2, 5]).det ≠ 0 := by
  apply det_ne_zero_of_sum_row_lt_diag
  intro k
  rw [Finset.sum_erase_eq_sub (Finset.mem_univ _)]
  fin_cases k <;> simp [Fin.sum_univ_two] <;> norm_num
```
:::
