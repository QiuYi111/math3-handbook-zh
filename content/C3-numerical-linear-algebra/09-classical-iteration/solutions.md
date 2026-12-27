---
title: 答案与解法
---

## 自我检测

::: answer chk:cit-opening
1. 这里 $h = 1/4$，所以最大的特征值是 $\cos(\pi/4) = 0.7071$，最小的是 $-0.7071$。
2. $\rho_J = \cos(\pi/64)$，以及$6 \ln 10 / (-\ln \cos(\pi/64)) \approx 11{,}463$步，约为$m = 31$的2,863的4倍。
3. $\rho(G_{GS}) = \rho(G_J)^{2}$，所以$-\ln \rho$是两倍大。
:::

::: answer chk:cit-m-matrices
1. 是的。它是Z-矩阵，$s = 3$，$B = \begin{pmatrix} 0 & 1 \\ 2 & 0 \end{pmatrix}$，且$\rho(B) = \sqrt{2} < 3$。
2. $a_{ii} = s - b_{ii}$，且由@lem:cit-nonnegative得$b_{ii} \le \rho(B) < s$，因为$B \ge b_{ii} E_{ii}$，其中$E_{ii}$是第$(i, i)$个位置为1、其余位置为0的矩阵。
3. 不对。单位矩阵是一个M-矩阵，而它的逆矩阵中就有零元素。当$B$不可约时，逆矩阵才是正矩阵。
:::

::: answer chk:cit-regular
1. $A^{-1} N = \frac{1}{3} \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$，所以 $\tau = 1$ 和 $\tau/(1 + \tau) = 1/2 = \rho(G_J)$。
2. $G = 0$、$\tau = 0$和$\rho(G) = 0$：一步即可得到解。
3. $A$的对角线以外只要有一个正的$L$或$U$元素，就有$L, U \ge 0$不成立。
:::

::: answer chk:cit-young
1. $\sqrt{1 - 0.36} = 0.8$，所以 $\omega_{\mathrm{opt}} = 2/1.8 = 1.111$ 和 $\rho = 0.111$。
2. 性质A只取决于图，因此这个图具有性质A。随机排序通常不是一致有序的，这时@thm:cit-young未必成立。
3. $1.9 > \omega_{\mathrm{opt}} = 1.446$，因此$\rho(G_{1.9}) = 0.9$。
:::

::: answer chk:cit-chebyshev
1. $\alpha = 2/12 = 1/6$，$\kappa = 5$，收敛速率是$4/6 = 2/3$。
2. $\sigma = 3/2$，收敛速率是$1/(\sigma + \sqrt{\sigma^{2} - 1}) = (\sqrt{5} - 1)/(\sqrt{5} + 1) = 0.382$。
3. 切比雪夫多项式满足三项递推关系，$p_k$不是某一项多项式的幂。
:::

::: answer chk:cit-ssor
1. 当$\omega = 1$时。
2. $M = (D - \omega L) D^{-1} (D - \omega U) / (\omega(2 - \omega))$在$U = L^{\mathsf T}$时是对称的。
3. 光滑部分是沿特征值$k$和$l$都较小的特征向量方向的分量。
:::

## 练习题

::: solution exr:cit-omega-08
1. $\rho(G_{GS}) = 0.64$. $\sqrt{1 - 0.64} = 0.6$，所以 $\omega_{\mathrm{opt}} = 2/1.6 = 1.25$ 和 $\rho = 0.25$。
2. $6 \ln 10 / (-\ln \rho)$得到62、31和10步。$\omega_{\mathrm{opt}}$处的若尔当块使SOR多走几步。
:::

::: solution exr:cit-m-2x2
1. $A = 2I - B$，其中$B = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，$\rho(B) = 1 < 2$。$A^{-1} = \frac{1}{3} \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} \ge 0$。取$x = (1, 1)^{\mathsf T}$时，$Ax = (1, 1)^{\mathsf T} > 0$。
2. 这里$\rho(B) = a$，所以它当且仅当$0 \le a < 2$时是M-矩阵。当$a = 2$时它是奇异的。
:::

::: solution exr:cit-richardson-19
1. $\alpha = 2/10 = 0.2$，$\rho = 8/10 = 0.8$，所以需要$6 \ln 10 / (-\ln 0.8) \approx 62$步。
2. $1 - 0.25 \cdot 9 = -1.25$，所以$\rho = 1.25$。沿特征值9对应的特征向量方向的分量每步增长1.25倍，迭代发散。
:::

::: solution exr:cit-line-numbers
取$c = \cos(\pi/16)$时：

| 方法 | $\rho$ | 值 | 步骤 |
| --- | --- | --- | --- |
| 雅可比 | $c$ | 0.98079 | 713 |
| 高斯-赛德尔 | $c^{2}$ | 0.96194 | 357 |
| 线雅可比 | $c/(2 - c)$ | 0.96230 | 360 |
| 线高斯-赛德尔 | $(c/(2 - c))^{2}$ | 0.92601 | 180 |
:::

::: solution exr:cit-gs-square-2x2
1. $G_J = \begin{pmatrix} 0 & -a \\ -b & 0 \end{pmatrix}$的特征值为$\pm \sqrt{ab}$，所以$\rho(G_J) = \sqrt{\lvert ab \rvert}$。$(D - L)^{-1} = \begin{pmatrix} 1 & 0 \\ -b & 1 \end{pmatrix}$，$G_{GS} = \begin{pmatrix} 0 & -a \\ 0 & ab \end{pmatrix}$，所以$\rho(G_{GS}) = \lvert ab \rvert$。
2. 设$u$和$l$分别是$D^{-1} U$和$D^{-1} L$的对角线外元素，则$J(\alpha) = \begin{pmatrix} 0 & \alpha^{-1} u \\ \alpha l & 0 \end{pmatrix}$的特征多项式是$\lambda^{2} - ul$，它与$\alpha$无关。
:::

::: solution exr:cit-tridiagonal
$(S G_J S^{-1})_{ij} = \alpha^{i - j} (G_J)_{ij}$，即$j = i - 1$处的元素是$\alpha$，$j = i + 1$处的元素是$\alpha^{-1}$，合起来就是$J(\alpha)$。块情形取$S = \operatorname{diag}(I, \alpha I, \alpha^{2} I, \dots)$。
:::

::: solution exr:cit-property-a
1. 将$(i, j, k)$放入$S_1$当$i + j + k$为偶数时。邻居改变一个坐标值1，因此会改变奇偶性。
2. 点$(i, j)$、$(i + 1, j)$和$(i + 1, j + 1)$两两相邻。其中两点落在同一集合中，这是不允许的。
:::

::: solution exr:cit-dominant-m
取$x = e$时，$(Ae)_i = a_{ii} - \sum_{j \ne i} \lvert a_{ij} \rvert > 0$，所以条件3 of @thm:cit-m-matrix成立，且$A^{-1} \ge 0$。雅可比法和高斯-赛德尔法都是正则分裂，因此由@thm:cit-regular-splitting收敛。
:::

::: solution exr:cit-chebyshev-omegas
1. $4\sigma^{2} = 25/4$。$\omega_2 = 1/(1 - 8/25) = 25/17$，$\omega_3 = 1/(1 - 4/17) = 17/13$，$\omega_4 = 1/(1 - 68/325) = 325/257 \approx 1.265$。极限是$1.25$。
2. 设$f(\omega) = 1/(1 - \omega/(4\sigma^{2}))$，它在$[0, 4\sigma^{2})$上递增。它的不动点是方程$\omega^{2} - 4\sigma^{2} \omega + 4\sigma^{2} = 0$的根，即$\omega_\pm = 2/(1 \mp \sqrt{1 - \sigma^{-2}})$，且$\omega_- < 2 < \omega_+$。在两根之间，$f(\omega) < \omega$。现在$\omega_2 = f(2)$位于$(\omega_-, 2)$内。由归纳法得$\omega_- < \omega_{k+1} = f(\omega_k) < \omega_k$，其极限是不动点，因此是$\omega_-$。
:::

::: solution exr:cit-ssor-2x2
1. $M = (D - L) D^{-1} (D - L^{\mathsf T}) = \begin{pmatrix} 2 & -1 \\ -1 & 5/2 \end{pmatrix}$ 和 $N = L D^{-1} L^{\mathsf T} = \begin{pmatrix} 0 & 0 \\ 0 & 1/2 \end{pmatrix}$。
2. $M^{-1} N = \begin{pmatrix} 0 & 1/8 \\ 0 & 1/4 \end{pmatrix}$的特征值是0和$1/4$，所以$M^{-1} A$的特征值是1和$3/4$。谱半径$1/4$等于$\rho(G_{GS}) = \rho(G_J)^{2}$。
:::

::: solution exr:cit-block-young
1. @thm:cit-young的证明可以推广到块矩阵。$L_B = D^{-1} L$是严格下块三角矩阵，因此$\det(I - \omega L_B) = 1$；由@exr:cit-tridiagonal可知，$J(\alpha)$与$G_J$相似。
2. 结合$\rho_J = c/(2 - c) = 0.96230$和$c = \cos(\pi/16)$，得$\omega_{\mathrm{opt}} = 1.5723$和$\rho = 0.5723$。点SOR的$\omega_{\mathrm{opt}} = 1.6735$和$\rho = 0.6735$分别如下。$-\ln \rho$的两值之比为1.41，约为$\sqrt{2}$。
:::

::: solution exr:cit-stein-rosenberg-pf
设$L_B = D^{-1} L$且$U_B = D^{-1} U$，两者皆$\ge 0$。如同对@thm:cit-young的证明，当一个数$s > 0$是$G_{GS}$的特征值时，它也是$s L_B + U_B$的特征值。设$\psi(s) = \rho(L_B + s^{-1} U_B)$，其中$s > 0$。依据@lem:cit-nonnegative、$\psi(1) = \rho_J \ge 1$和$\psi(s) \to \rho(L_B) = 0$，它是连续且递减的。因此存在$s^{*} \ge 1$使得$\psi(s^{*}) = 1$。于是$\rho(s^{*} L_B + U_B) = s^{*}$，且由@lem:cit-nonnegative可知$s^{*}$是$s^{*} L_B + U_B$的特征值，因而也是$G_{GS}$的特征值。由于$s^{*} L_B + U_B \ge L_B + U_B$，得$s^{*} \ge \rho_J$。故$\rho(G_{GS}) \ge s^{*} \ge \rho_J$。
:::

::: solution exr:cit-m-real-eigenvalues
若$A = sI - B$且$\rho(B) < s$，则$A$有一个实特征值$s - \beta$，且$\beta$是$B$的一个实特征值，并且$\beta \le \rho(B) < s$。反之，设$s$为最大的对角元素，且$B = sI - A \ge 0$。由@lem:cit-nonnegative知，$\rho(B)$是$B$的特征值，因此$s - \rho(B)$是$A$的一个实特征值。它为正数，所以$\rho(B) < s$。
:::

::: solution exr:cit-chebyshev-optimal
设 $E = 1/T_k(\sigma)$。在 $k + 1$ 点 $\lambda_j$ 处，当 $y(\lambda_j) = \cos(j\pi/k)$ 时，$p_k$ 取值为 $\pm E$，且符号交替。设 $q$ 的次数至多为 $k$，在 $q(0) = 1$ 和 $\lvert q \rvert \le E$ 上定义于 $[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$。则 $d = p_k - q$ 具有 $d(\lambda_j) \ge 0$，其中 $p_k(\lambda_j) = E$ 和 $d(\lambda_j) \le 0$ 满足 $p_k(\lambda_j) = -E$。如同证明 @thm:bap-chebyshev-minimal 中所述，$d$ 在 $[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$ 内有 $k$ 个零点，计重数。由 $d(0) = 0$ 得到 $k + 1$ 个零点，因此 $d = 0$。
:::

::: solution exr:cit-compute-omega
搜索得到最少步数为92，在$\omega = 1.83$处。公式给出$\omega_{\mathrm{opt}} = 1.8215$和94步。公式使渐近速率最小。在$\omega_{\mathrm{opt}}$处，矩阵$G_\omega$有一个若尔当块，误差按$k \rho^{k}$衰减。稍大的$\omega$半径稍大但没有若尔当块，对于六位精度而言更好。@fig:cit-omega的曲线在$\omega_{\mathrm{opt}}$右侧仅以斜率1上升，因此损失很小。
:::

::: solution exr:cit-lean-omega
将$\sqrt{1 - \rho^{2}}$限制在0和1之间，并消去分母：

```lean
example (ρ : ℝ) (h0 : 0 ≤ ρ) (h1 : ρ < 1) :
    1 ≤ 2 / (1 + Real.sqrt (1 - ρ ^ 2)) ∧ 2 / (1 + Real.sqrt (1 - ρ ^ 2)) < 2 := by
  have hpos : 0 < 1 - ρ ^ 2 := by nlinarith
  have hs : 0 < Real.sqrt (1 - ρ ^ 2) := Real.sqrt_pos.mpr hpos
  have hle : Real.sqrt (1 - ρ ^ 2) ≤ 1 := by
    calc Real.sqrt (1 - ρ ^ 2) ≤ Real.sqrt 1 := Real.sqrt_le_sqrt (by nlinarith)
      _ = 1 := Real.sqrt_one
  constructor
  · rw [le_div_iff₀ (by linarith)]
    linarith
  · rw [div_lt_iff₀ (by linarith)]
    linarith
```

下界用到$\sqrt{1 - \rho^{2}} \le 1$，严格上界用到$\sqrt{1 - \rho^{2}} > 0$，这需要$\rho < 1$。
:::

::: hint exr:cit-chebyshev-omegas
画出$f$的图像和直线$y = \omega$。
:::

::: hint exr:cit-block-young
仅使用了关于$L_B$和$J(\alpha)$的两个事实。
:::

::: hint exr:cit-stein-rosenberg-pf
研究 $s \mapsto \rho(L_B + s^{-1} U_B)$。
:::

::: hint exr:cit-m-real-eigenvalues
对于逆命题，使用$B$的特征值$\rho(B)$。
:::

::: hint exr:cit-chebyshev-optimal
数一数$p_k - q$的零点，别忘了点 0。
:::

::: hint exr:cit-ordering-vector
使用以$\alpha^{\gamma_i}$为对角元的对角矩阵。
:::

::: hint exr:cit-strict-comparison
比较$A^{-1} N_1 \le A^{-1} N_2$，并对正矩阵使用佩龙-弗罗贝尼乌斯定理。
:::
