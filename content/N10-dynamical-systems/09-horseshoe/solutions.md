---
title: 答案与解法
---

## 自我检测

::: answer chk:hors-horseshoe
1. $(\frac14, \frac12) \in V_0$，所以 $f(\frac14, \frac12) = (\frac34, \frac16)$。$(\frac56, \frac13) \in V_1$，所以 $f(\frac56, \frac13) = (3 - \frac52, 1 - \frac19) = (\frac12, \frac89)$。点 $(\frac14, \frac12)$ 在 $S$ 中没有原像，因为 $\frac12$ 既不在 $[0, \frac13]$ 也不在 $[\frac23, 1]$ 中。
2. $T(\frac14) = \frac34$和$T(\frac34) = \frac34$，所以$\frac14$的轨道保持在$[0, \frac13] \cup [\frac23, 1]$和$\frac14 \in C$内。因此$(\frac14, \frac14) \in \Lambda$，而$(\frac14, \frac12)$和$(\frac12, \frac14)$不在$\Lambda$中，因为$\frac12 \notin C$。
3. 条件是$x \in C_2$和$y \in C_1$，所以面积是$\frac49 \cdot \frac23 = \frac{8}{27}$。
:::

::: answer chk:hors-coding
1. 不动点$(\frac34, \frac34)$始终位于$V_1$中，因此其编码为$\ldots 111 \ldots$。点$(\frac{3}{10}, \frac{9}{10})$位于$V_0$中，其像$(\frac{9}{10}, \frac{3}{10})$位于$V_1$中，因此其编码为$\ldots 0101 \ldots$，其中$s_0 = 0$、$s_1 = 1$。
2. 编码重复$001$，因此$s_0 s_1 = 00$且$s_{-2} s_{-1} = s_1 s_2 = 01$。该正方形位于左列和顶行，确实有$\frac{3}{28} < \frac19$和$\frac{27}{28} > \frac89$。
3. $\Lambda$与$\Sigma_2^{\mathbb{Z}}$是同胚的，后者是不可数的，而周期点是可数的：对每个$n$，存在$2^n$个周期为$n$的点。
:::

::: answer chk:hors-hyperbolic-sets
1. 在$(0, 0)$处，导数是主对角线上元素为$3$和$\frac13$的对角矩阵。取$E^s$为$y$轴，$E^u$为$x$轴，此时$C = 1$、$\lambda = \frac13$。
2. 不对。导数是每个点处的对角矩阵，对角线元素为$2$和$1$。向量$e_2 = (0, 1)$在每一个$Df^n$下都不变，因此它不满足条件2和3。@thm:hors-hyperbolic的第1部分会把$e_2$同时归入$E^s_p$和$E^u_p$，所以不存在分裂。
3. $A(2, 1) = (5, 3)$和$A(1, 1) = (3, 2)$。线性映射把这两个向量张成的锥映到它们的像所张成的锥上。
:::

::: answer chk:hors-properties
1. $[p, q] = (x_p, y_q) = (0, \frac{2}{27})$和$[q, p] = (\frac{1}{27}, 0)$。以$3$为底的数$\frac{1}{27} = 0.001$和$\frac{2}{27} = 0.002$只用到数字$0$和$2$，所以它们属于$C$，两个点都属于$C \times C = \Lambda$。还有$\lVert p - q \rVert = \frac{2}{27} < \frac13$。
2. 符号$s_0, \ldots, s_5$把$x$限制在$C_6$的区间内，区间长度为$3^{-6}$；符号$s_{-1}, \ldots, s_{-5}$把$y$限制在$C_5$的区间内，区间长度为$3^{-5}$。所以$\lVert p - q \rVert \le 3^{-5}$。点$f^6(p)$和$f^6(q)$位于不同的条带$V_0$和$V_1$中，它们的第一个坐标至少相差$\frac13$。
3. 任何$c < 1$，因为$d(s, t) \le c < 1$已经给出$d(h(s), h(t)) < 1$，其中$h$是恒等映射。
:::

::: answer chk:hors-henon
1. $H(1, 1) = (1 - 2 + 1, \frac12) = (0, \frac12)$，且$L(0, \frac12) = (0, 2)$。还有$L(1, 1) = (2, 4)$和$F(2, 4) = (2 - 4 + 2, 2) = (0, 2)$。
2. $\beta = 1.3$，阈值为$\frac14 (5 + 2\sqrt5)\, 1.69 = 4.00198$。在$a = 6$处，$R = (1.3 + \sqrt{25.69})/2 = 3.18427$且$m = \sqrt{6 - 1.3 \cdot 3.18427} = 1.36399$。
3. 在$a = 4$处，$R = 2.75297$且$m = 0.64895 < 0.65 = \beta/2$。所以$\theta = \beta/(2m) > 1$，而$T_s$不一定是压缩映射。
:::

::: answer chk:hors-smale-birkhoff
1. $D_0 = \{ \lvert x \rvert \le 0.2/27 \}$，约为$\lvert x \rvert \le 0.0074$；以及$D_1 = \{ x \in [0.0889, 0.1333] \}$，两者中都有$y \in [-0.2, 1.2]$。于是$F(D_0) = [-0.2, 0.2] \times [-0.0074, 0.0444]$且$F(D_1) = [-0.2, 0.2] \times [0.9778, 1.1333]$。
2. $27x = x$和$y/27 = y$给出$(0, 0)$，即鞍点$p$本身。
3. $2^{-n} \cdot 1.2 \le 0.2$等价于$2^n \ge 6$，所以$n = 3$。
:::

::: answer chk:hors-flows
1. 素周期为$7$的点有$2^7 - 2 = 126$个，构成$18$条闭轨；素周期为$8$的点有$2^8 - 2^4 = 240$个，构成$30$条闭轨。
2. 编码为$001$和$011$的轨道分别经过$(\frac{3}{28}, \frac{27}{28})$和$(\frac{3}{13}, \frac{9}{13})$。
3. 对于$1$和$-2 \pm i$，$\rho = 2 > \lambda = 1$，所以该命题不适用。对于$2$和$-1 \pm i$，$\rho = 1 < 2 = \lambda$，命题适用。
:::

## 练习题

::: solution exr:hors-itinerary
1. $p \in V_0$，所以$f(p) = (0.3, 0.26667)$；这又在$V_0$中，所以$f^2(p) = (0.9, 0.08889)$；这在$V_1$中，所以$f^3(p) = (0.3, 0.97037)$。点$p$在$H_1$中，所以$f^{-1}(p) = (1 - \frac{0.1}{3}, 3 - 2.4) = (0.96667, 0.6)$。它的第二个坐标$0.6$落在中间三分之一内，所以它不在$H_0 \cup H_1$中，并且在$S$中没有原像。
2. $x = 0.1 \in V_0$且$y = 0.8 \in H_1$，所以$p$在标号为$10$的盒子中。符号为$s_{-1} = 1$、$s_0 = 0$、$s_1 = 0$、$s_2 = 1$和$s_3 = 0$。
3. 第一个坐标依次为$0.1, 0.3, 0.9, 0.3, 0.9, \ldots$，全部在$[0, \frac13] \cup [\frac23, 1]$中。从$k = 1$开始，$f^k(p)$与点$f^{k-1}(\frac{3}{10}, \frac{9}{10})$的第一个坐标相同，并且位于同一条带中，因此它们第二个坐标的距离每步缩小为原来的$3$分之一。
:::

::: solution exr:hors-henon-inverse
1. $H(H^{-1}(x, y)) = (1 - a y^2/b^2 + x - 1 + a y^2/b^2, \ b \cdot y/b) = (x, y)$，且$H^{-1}(H(x, y)) = (bx/b, \ 1 - a x^2 + y - 1 + a b^2 x^2/b^2) = (x, y)$。
2. $L(H(x, y))$和$F(L(x, y))$都等于$(a - a^2 x^2 + a y, \ a x)$。对$H^{-1}(z)$应用$L \circ H = F \circ L$，得到$L(z) = F(L(H^{-1}(z)))$，所以$L \circ H^{-1} = F^{-1} \circ L$。
3. $H(0, 0) = (1, 0)$，$H^2(0, 0) = (1 - 1.4, 0.3) = (-0.4, 0.3)$和$H^{-1}(0, 0) = (0, -1)$。
:::

::: solution exr:hors-henon-fixed
1. $y = bx$和$x = 1 - a x^2 + bx$给出$a x^2 + (1 - b) x - 1 = 0$。当$a \ne 0$时，它恰好当$(1 - b)^2 + 4a \ge 0$时有实根；当$a = 0$时，只要$b \ne 1$，就有根$1/(1 - b)$。
2. $x = (-0.7 \pm \sqrt{6.09})/2.8$，所以$x = 0.63135$或$x = -1.13135$，固定点为$(0.6314, 0.1894)$，点$p_+$是@ex:hgr-henon的$(-1.1314, -0.3394)$。
3. $u = w$和$u = a - u^2 + bu$得出$u^2 + (1 - b) u - a = 0$。对于$a = 5$和$b = 0.3$，根是$u = (-0.7 \pm \sqrt{20.49})/2$，即$1.91329$和$-2.61329$。
:::

::: solution exr:hors-period-two
1. 横线标出从$0$位开始重复的块。满足$f^2(p) = p$的点是固定点$(0, 0)$和$(\frac34, \frac34)$，它们的编码为$\overline{0}$和$\overline{1}$。另外两个点是$(\frac{3}{10}, \frac{9}{10})$和$(\frac{9}{10}, \frac{3}{10})$，编码为$\overline{01}$和$\overline{10}$。
2. 共$2^4 = 16$个点。周期为$1$或$2$的点是第1部分中的$4$个点，所以$12$个点的素周期为$4$，构成$3$条轨道，对应块$0001$、$0011$和$0111$。
3. $x$满足方程$T_1(T_0(T_0(T_0(x)))) = 3 - 81x = x$，所以$x = \frac{3}{82}$；$y$满足方程$T_0(T_0(T_0(T_1(y)))) = 81 - 81y = y$，所以$y = \frac{81}{82}$。轨道为$(\frac{3}{82}, \frac{81}{82}) \mapsto (\frac{9}{82}, \frac{27}{82}) \mapsto (\frac{27}{82}, \frac{9}{82}) \mapsto (\frac{81}{82}, \frac{3}{82}) \mapsto (\frac{3}{82}, \frac{81}{82})$。
:::

::: solution exr:hors-linear-dimension
1. 第一个坐标在$[0, \frac14]$上按$x \mapsto 4x$变化，在$[\frac34, 1]$上按$x \mapsto 4 - 4x$变化；在$f^{-1}$下，第二个坐标在$[0, \frac15]$上按$y \mapsto 5y$变化，在$[\frac45, 1]$上按$y \mapsto 5 - 5y$变化。@prop:hors-product-cantor的证明可以照搬，只需把$C$换成$C'$和$C''$。
2. $\log 2 / \log 4 = 0.5$ 和 $\log 2 / \log 5 = 0.43068$，和为 $0.93068$。
3. @lem:hors-tent-itinerary与@thm:hors-horseshoe-conjugacy的证明仅使用每个分支将其条带仿射映射到$[0, 1]$这一事实，斜率的模大于$1$，如@exr:hors-two-branches所示。
:::

::: solution exr:hors-cat-cones
1. $A = \begin{pmatrix} F_3 & F_2 \\ F_2 & F_1 \end{pmatrix}$，并且$A^{n+1} = A^n A$的第一行是$(2F_{2n+1} + F_{2n}, F_{2n+1} + F_{2n}) = (F_{2n+3}, F_{2n+2})$，第二行是$(F_{2n+2}, F_{2n+1})$，方法相同。$A^n C$的边是它的列，斜率为$F_{2n}/F_{2n+1}$和$F_{2n-1}/F_{2n}$，并且还有$F_{k-1}/F_k \to S$。
2. 当$v_1, v_2 \ge 0$时，$\lVert A v \rVert = 3 v_1 + 2 v_2 \ge 2 (v_1 + v_2)$。当$v_1 \ge 0 \ge v_2$时，$A^{-1} v = (v_1 - v_2, \ 2 v_2 - v_1)$的符号为$\ge 0$和$\le 0$，并且$\lVert A^{-1} v \rVert = 2 v_1 + 3 \lvert v_2 \rvert \ge 2 \lVert v \rVert$。
3. 这些象限分别起到$C^u$、$C^s$和$\mu = 2$的作用。仿照@prop:hors-cones的证明，使用这些锥和第2部分中的范数，可以得到在此范数下$\lambda = \frac12$的分裂。
:::

::: solution exr:hors-jacobian
1. $DH = \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix}$的行列式为$-b$，$DF = \begin{pmatrix} -2u & b \\ 1 & 0 \end{pmatrix}$也是如此。
2. 鞋带公式给出面积 $1.48139$。由于 $H$将面积乘以 $0.3$，因此 $H^5(Q)$的面积是 $1.48139 \cdot 0.3^5 = 0.0036$。
3. 当$b > 0$时，行列式为负。导数把一个小正方形中按正序排列的一对边映成按负序排列的一对边，所以正方形的像沿相反方向遍历。
:::

::: solution exr:hors-henon-period-two
1. 当$u_{-1} = u_1$时，递推关系变为$u_1 = a - u_0^2 + b u_1$和$u_0 = a - u_1^2 + b u_0$。相减得$(u_1 - u_0)(1 - b) = (u_1 - u_0)(u_1 + u_0)$，因此当$u_0 \ne u_1$时，有$u_0 + u_1 = 1 - b$。相加得$(1 - b)^2 = 2a - (u_0^2 + u_1^2) = 2a - (1 - b)^2 + 2 u_0 u_1$，因此有$u_0 u_1 = (1 - b)^2 - a$。恰好存在两个不同的实根当且仅当$(1 - b)^2 - 4((1 - b)^2 - a) > 0$，即$4a > 3(1 - b)^2$。反之，这样的数对也满足这两个方程。
2. $u^2 - 0.7u - 4.51 = 0$给出$2.50232$和$-1.80232$。利用$u_0 = -1.80232$和$u_1 = 2.50232$，这就是第9.5节中码$01$的轨道。
3. $u^2 - 0.7u - 0.91 = 0$给出$1.36612$和$-0.66612$，$x = u/a$给出$0.97580$和$-0.47580$。这两个点是$(0.97580, -0.14274)$和$(-0.47580, 0.29274)$，$H$把每个点映到另一个点。
:::

::: solution exr:hors-henon-expansive
1. 设$z \ne z'$属于$\Lambda_F$。由@thm:hors-henon可知，它们的编码不同，即在某一位$k$不同。那么$F^k(z)$和$F^k(z')$的第一个坐标$u_k$和$u'_k$符号相反，且模至少为$m$，所以$\lVert F^k(z) - F^k(z') \rVert \ge 2m > c$。
2. 当$a = 5$时，$2m = 2.12394$；当$a = 10$时，$2m = 4.45336$。
3. $\Lambda_F$的所有点都在$Q$中，其中任意两点的最大范数距离不超过$2R$，所以任意两个像之间的距离不超过$2R$。
:::

::: solution exr:hors-model
1. $2^{-n} \cdot 1.2 \le 0.2$给出$n = 3$和$M = 4$。于是$D_0 = \{ \lvert x \rvert \le 0.0125 \}$和$D_1 = \{ 0.1 \le x \le 0.15 \}$都在$D = [-0.2, 0.2] \times [-0.2, 1.2]$内，且$F(D_0) = [-0.2, 0.2] \times [-0.0125, 0.075]$、$F(D_1) = [-0.2, 0.2] \times [0.975, 1.15]$。
2. $8x - 1 = x$ 和 $\frac18 y + 1 = y$ 得到 $(\frac17, \frac87)$。它在 $f$ 作用下的轨道是 $(\frac17, \frac87) \mapsto (\frac27, \frac47) \mapsto (\frac47, \frac27) \mapsto (\frac87, \frac17) \mapsto (\frac17, \frac87)$，周期为 $4$。
3. 当$z_0 \in D_0$且$z_1 = F(z_0) \in D_1$时：$8 \cdot 16 x_0 - 1 = x_0$给出$x_0 = \frac{1}{127}$，$y_0 = \frac18 \cdot \frac{y_0}{16} + 1$给出$y_0 = \frac{128}{127}$。所以$z_0 = (\frac{1}{127}, \frac{128}{127})$且$z_1 = (\frac{16}{127}, \frac{8}{127})$。
:::

::: solution exr:hors-compute
1. `Orbit`返回
$$ \begin{gathered} (-2.74903, -1.70164, 1.27972, 2.85183) \quad \text{for } 0011 , \\ (-2.04250, 1.65198, 1.65822, 2.74590) \quad \text{for } 0111 , \\ (-2.85366, -2.32300, -1.25241, 2.73458) \quad \text{for } 0001 , \end{gathered} $$
残差低于 $10^{-15}$。
2. 对每个$n \le 12$，`Periodic`最多$4096$都返回$2^n$；对$b = -0.3$和$n \le 4$，返回$2^n$。
3. $74847$个盒子带有用于$n = 1$的$4$码，$6433$个盒子带有用于$n = 2$的$16$码，$1755$个盒子带有用于$n = 3$的$64$码，均无未定项。对于$a = 4$，当它低于阈值$4.0020$时，`Orbit`返回错误`ErrSmall`。
:::

::: solution exr:hors-lean
```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring

/-- Hénon's map `H(x, y) = (1 - a x² + y, b x)`. -/
noncomputable def henon (a b : ℝ) (p : ℝ × ℝ) : ℝ × ℝ :=
  (1 - a * p.1 ^ 2 + p.2, b * p.1)

/-- The candidate inverse `(x, y) ↦ (y / b, x - 1 + a y² / b²)`. -/
noncomputable def henonInv (a b : ℝ) (p : ℝ × ℝ) : ℝ × ℝ :=
  (p.2 / b, p.1 - 1 + a * p.2 ^ 2 / b ^ 2)

theorem henon_henonInv (a b : ℝ) (hb : b ≠ 0) (p : ℝ × ℝ) :
    henon a b (henonInv a b p) = p := by
  obtain ⟨x, y⟩ := p
  simp only [henon, henonInv, Prod.mk.injEq]
  constructor
  · field_simp
    ring
  · field_simp

theorem henonInv_henon (a b : ℝ) (hb : b ≠ 0) (p : ℝ × ℝ) :
    henonInv a b (henon a b p) = p := by
  obtain ⟨x, y⟩ := p
  simp only [henon, henonInv, Prod.mk.injEq]
  constructor
  · field_simp
  · field_simp
    ring
```

这对数通过`Prod.mk.injEq`拆分为两个坐标。在每个坐标中，`field_simp`使用`hb`清除分母$b$和$b^2$，再由`ring`完成剩余部分。该文件已对照 Mathlib 检查。
:::

::: solution exr:hors-two-branches
1. $K = \bigcap_n K_n$，其中$K_n$是前$n$次迭代仍在$I_0 \cup I_1$内的点的集合。每个$K_n$都是闭集，因此$K$是紧集。由归纳法，$K_n$是$2^n$个长度至多为$\kappa^{-n} \lvert I \rvert$的区间的并集，所以$K$不含任何区间。
2. @lem:hors-tent-itinerary的证明逐字成立，只需把$T$的分支换成$g_{w_0}$的分支，把$C_n$的区间换成$K_n$的区间。
3. 在该模型中，映射$X$和$Y$属于此类，所以$F$-轨道留在$D_0 \cup D_1$内的点构成$C_X \times C_Y$，而编码是一个共轭，如@thm:hors-horseshoe-conjugacy所述。
:::

::: solution exr:hors-cones
设 $L_n(p) = Df^{-n}(f^n(p))\, C^s$。在 $f^{n+1}(p)$ 处的条件（S）给出 $L_{n+1}(p) \subset L_n(p)$。每个 $L_n(p)$ 都是 $C^s$ 中若干直线的闭并集，每条直线与 $\{ v_2 = 1 \}$ 交于一点，因此 $E^s_p = \bigcap_n L_n(p)$ 包含一条直线。对 $v \in E^s_p$、$Df^n(p) v \in C^s$，把（S）应用 $n$ 次得到 $\lvert v_2 \rvert \ge \mu^n \lvert (Df^n(p) v)_2 \rvert$，所以 $\lVert Df^n(p) v \rVert \le \mu^{-n} \lVert v \rVert$。若 $E^s_p$ 含两个线性无关的向量，则由线性性，$Df^n(p) w \to 0$ 对每个 $w$ 成立，特别对 $e_1 = (1, 0) \in C^u$ 成立，而（U）给出 $\lVert Df^n(p) e_1 \rVert \ge \mu^n$。最后 $Df(p) L_n(p) = L_{n-1}(f(p))$，所以 $Df(p) E^s_p = E^s_{f(p)}$。
:::

::: solution exr:hors-henon-bound
1. 两条轨道都在$Q$内，所以$e_k \le 2R$。对$\lvert k \rvert \le n$，符号$\epsilon_k$一致；如同@thm:hors-henon的证明，$e_k \le (e_{k+1} + \lvert b \rvert e_{k-1})/(2m) \le \theta \max(e_{k-1}, e_{k+1})$。
2. 设 $\Phi$ 把序列 $x$ 映射为：当 $\lvert k \rvert \le n$ 时取 $\Phi(x)_k = \theta \max(x_{k-1}, x_{k+1})$，否则取 $\Phi(x)_k = 2R$。它保持序，$e \le \Phi(e)$，且对常值序列 $x^0 = 2R$ 有 $e \le x^0$。因此对一切 $j$ 有 $e \le \Phi^j(x^0)$。对 $j$ 用归纳法，$\Phi^j(x^0)_k = 2R\theta^{\min(j, n + 1 - \lvert k \rvert)}$，所以 $e_k \le 2R \theta^{n + 1 - \lvert k \rvert}$。特别地，$e_0 \le 2R\theta^{n+1}$ 和 $e_{-1} \le 2R\theta^n$。
3. 设 $z_j \in \Lambda_F$，且 $h(z_j) \to h(z)$。对每个 $n$，当 $j$ 充分大时，$z_j$ 与$z$ 的码在位置 $\lvert k \rvert \le n$ 处一致，于是 $\lVert z_j - z \rVert \le 2R\theta^n$。因此 $z_j \to z$，从而 $h^{-1}$ 连续。给定符号 $s_{-n}, \ldots, s_{n-1}$ 的码在位置 $\lvert k \rvert \le n - 1$ 处一致，所以该集合的直径至多为 $2R\theta^{n-1}$。当 $a = 5$、$b = 0.3$ 时，这等于 $5.957 \cdot 0.612^{n-1}$，因为 $2R = 5.957$ 且 $\theta = 0.612$。
:::

::: solution exr:hors-hyperbolic-limit
设 $v, w \in K_n(p)$ 的第一个坐标都是 $1$。它们的差 $d = (0, d_2)$ 属于 $C^s$，所以（S）给出 $\lVert Df^{-n}(p) d \rVert \ge \mu^n \lvert d_2 \rvert$。另一方面，$Df^{-n}(p) v$ 和$Df^{-n}(p) w$ 都属于 $C^u$，且（U）给出 $\lVert Df^{-n}(p) v \rVert \le \mu^{-n}$，如同@eq:hors-cone-bound；对$w$也是如此。因此 $\lvert d_2 \rvert \le 2\mu^{-2n}$。

对于满足$v \ne 0$的$v \in C^u$，向量$Df^n(f^{-n}(p)) v$属于$K_n(p)$，$E^u_p$也是如此。因此，过$Df^n(f^{-n}(p)) v$的直线与$E^u_p$的斜率之差至多为$2\mu^{-2n}$，即一个几何速率。取$v = e_1$。对于固定的$n$，$Df^n(f^{-n}(p)) e_1$的斜率$\sigma_n(p)$关于$p$连续，因为$f^{-n}$和$Df^n$连续。$\sigma_n$中的这些斜率关于$p$一致收敛到$E^u_p$的斜率，而连续函数的一致极限是连续的。
:::

::: solution exr:hors-smale-source
正如@fig:hors-opening和@fig:hors-nested所示，斯梅尔（Smale）将一个正方形沿正向和反向追踪。始终留在其中的点位于层层嵌套的条带交集里，每个点由它经过的条带序列来命名，这就把映射变成了一个移位。一个横截同宿点会在其轨道附近给出一个迭代，它把一个细长矩形按这种方式映过自身，见9.6节。因此该迭代有一个不变康托集，在其上是移位；而这个微分同胚在同宿轨道附近有无穷多个周期点 [@smale1965]。
:::

::: solution exr:hors-henon-source
Hénon 映射 $(x, y) \mapsto (1 + y - a x^2, b x)$ 就是 @eq:hors-henon，他的取值 $a = 1.4$ 和 $b = 0.3$ 取自 @fig:hors-henon-attractor。一个程序把四边形的四条边映射过去，检查它们的像是否落在四边形内部，边距为 $0.0007$，与图程序的做法相同。Hénon 把不动点附近的一个小方框放大了好几次。在每个尺度上，他都看到几条平行曲线，它们分裂成更多的曲线组，呈现出曲线构成的康托集结构 [@henon1976]。
:::
