---
title: 答案与解法
---

## 检查你的理解

::: answer chk:hwt-opening
1. 这里$n = 2$，$p = 3$。所以$M$恰好在$-2 < a < 4$时有界。
2. 对于$f = 1_{[1, 2]}$，右边是$0$。在$[0, 1]$上，有$Mf \ge \frac16$，所以左边为正。
3. 在除以$f_Q$时。若$f_Q$可能是无穷大，就在$Q$上取$f = (w + \varepsilon)^{-1/(p-1)}$，它是有界的。于是$f^p w \le f$，然后在除法之后令$\varepsilon \to 0$。
:::

::: answer chk:hwt-condition
1. 是同一个数。第一个因子乘以$5$，第二个因子乘以$(5^{-1/(p-1)})^{p-1} = \frac15$。
2. 它是$\frac32$，因为$p = p' = 2$。该权属于$A_1$。如同@ex:hwt-log-weight，设$|a| \le b$。$[a, b]$上的平均值至多在$2 (\frac b2)^{-1/2}$于$[0, \frac b2]$上的平均，而这个值是$2 \sqrt2 \, w(b)$。
3. 在近处。柯尔莫哥洛夫不等式有因子$\frac{1}{1-s}$。函数$Mf_1$仅在弱$L^1$中，且它在$Q$上的积分可以是无穷大。
:::

::: answer chk:hwt-weak
1. 由@eq:hwt-share，$\frac14 \le 4 \, \frac{w(E)}{w(Q)}$。所以所占比例至少为$\frac{1}{16}$。
2. 对于中心球，@thm:hmx-radon对每个拉东测度都成立，常数只依赖于$n$。对于包含$x$的所有球，我们没有这样的定理，所以常数可能还以另一种方式依赖于$w$。
3. 对于$p > 2$。此时由@prop:hwt-power，$M$在$L^p(|x| \, dx)$上有界，所以弱型界成立。对于$1 < p \le 2$，$|x|^{-1/(p-1)}$在$[0, 1]$上的平均值为无穷大，所以$|x|$不在$A_p$中。对于$p = 1$，条件@eq:hwt-a1也不成立，因为$|x|$在$[0, 1]$上的本质下确界是$0$。
:::

::: answer chk:hwt-reverse-holder
1. 仅对$\varepsilon < 1$成立，因为$w^{1 + \varepsilon} = |x|^{-(1 + \varepsilon)/2}$必须在$0$附近可积。
2. 取$2^{nk}$时，$|Q_j \cap U_{k+1}|$的界会是$\frac{2^n \alpha_k}{\alpha_{k+1}} |Q_j| = |Q_j|$，这什么也说明不了。两个高度之比必须大于$2^n$。
3. 在$L^4(w)$上是的，因为$A_3 \subseteq A_4$。在$L^{2.9}(w)$上这取决于$w$。我们知道对某些$q < 3$有$w \in A_q$，但$q$可以高于$2.9$。一个例子是$|x|^{1.95}$，它只在$q > 2.95$时属于$A_q$。
:::

::: answer chk:hwt-factors
1. 对于$S = 0$，它给出$\mathcal{R} h = h$。对于$Sh = h$和$B = 1$，它给出$\mathcal{R} h = \sum_k 2^{-k} h = 2h$，所以性质2中的因子$2$可以达到。
2. $|x|^{1/2} = \frac{1}{|x|^{-1/2}}$，其中$w_1 = 1$，$w_2 = |x|^{-1/2}$。
3. 当$h = 0$时也成立$g = \mathcal{R} h = 0$。那么$w_1$和$w_2$是$0$，它们不是权。
:::

::: answer chk:hwt-singular
1. 证明用到集合$\{T^* f > \alpha\}$是开集，并且点$z$处的所有截断积分至多为$\alpha$。函数$Tf$只在几乎处处有定义，而$|Tf(z)| \le \alpha$对截断积分什么也说明不了。
2. 条件$A_p$用于@thm:hwt-muckenhoupt：用于$I_N < \infty$，以及@eq:hwt-t-by-m的最后一个不等式。对于@eq:hwt-good-lambda，类$A_\infty$就足够了。
3. 不是。权$|x|$不在$A_2$中，且@prop:hwt-necessary适用。
:::

::: answer chk:hwt-extrapolation
1. $W = w \cdot (\mathcal{R}' h) (\mathcal{R} k)^{-1} = w$.
2. 若$f = 0$在一大集合或处处成立，证明仍需一个正函数$\mathcal{R} k$。否则，$W$的因子$(\mathcal{R} k)^{1 - r}$为无穷大。
3. 不。设$\mathcal{F}$为所有具有$\lVert g \rVert_r \le \lVert f \rVert_r$的数对的集合。对于$p > r$，其中包含一个具有$f \in L^p$和$g \notin L^p$的数对，例如$f = c \, 1_{[0, 1]^n}$和$g = |x|^{-b} \, 1_{\{|x| < 1\}}$具有$\frac np < b < \frac nr$。
:::

::: answer chk:hwt-sharp
1. 幂 $\frac12$ 和 $2$。
2. 不对。每个长度的区间总长度为$1$，所以$\sum_Q |Q| = \infty$。但互不相交的集合$E_Q \subseteq [0, 1)$具有$|E_Q| \ge \eta |Q|$，将导致$\eta \sum_Q |Q| \le 1$。
3. 在$M_w^\tau$与$M_v^\tau$的范围内，由@thm:hmx-dyadic可知，它们的范数对所有测度至多为$p$和$p'$。原因在于最大dyadic立方体互不相交。
:::

::: answer chk:hwt-computing
1. 一个细胞得到乘积$1$。两个细胞都得到$\frac52 \cdot \frac58 = \frac{25}{16}$，这是结果。
2. 每个旧细胞块也是新的细胞块，具有相同的平均值。因此，最大值覆盖了更多的块。
3. 各项变得越来越小，因此$g$更接近于$h$，性质1和性质2仍然成立。但性质3中含有因子$2B$，所以它变得较弱。
:::

## 练习题

::: solution exr:hwt-two-values
对于$p = 2$，积是$\frac{a + b}{2} \cdot \frac12 \big( \frac1a + \frac1b \big) = \frac{(a + b)^2}{4ab}$。对于一般情况$p$，它是
$$ \frac{a + b}{2} \, \Big( \frac{a^{-1/(p-1)} + b^{-1/(p-1)}}{2} \Big)^{p-1} . $$
只有商 $\frac ba$ 重要。如果它趋近于 $0$ 或趋近于 $\infty$，则乘积趋近于 $\infty$。
:::

::: solution exr:hwt-dual
设 $v = w^{1-p'}$。由于 $(1 - p')(1 - p) = 1$，可知 $v^{-1/(p'-1)} = v^{1-p} = w$。因此，$v$与$p'$的中间项之积为 $v_Q \, (w_Q)^{p'-1} = \big( w_Q \, (v_Q)^{p-1} \big)^{p'-1}$，因为 $(p-1)(p'-1) = 1$。对 $Q$ 的上确界是 $[w]_{A_p}^{p'-1}$。这是有限的。函数 $v$ 是一个权函数，因为 $w_Q > 0$，所以 $v_Q < \infty$。

对于$w = |x|$和$p = 3$我们有$p' = \frac32$和$v = |x|^{-1/2}$。对$[0, 1]$求平均值得到$\frac12$和$2$。两个乘积分别为$\frac12 \cdot 2^2 = 2$和$2 \cdot (\frac12)^{1/2} = \sqrt2 = 2^{p'-1}$。
:::

::: solution exr:hwt-constant
$1 = w^{1/2} w^{-1/2}$ 不等式对 $Q$ 中的每个立方体给出 $1 \le w_Q \, (\frac1w)_Q$，其中第二个平均值可以为无穷大。因此有 $[w]_{A_2} \ge 1$。设 $[w]_{A_2} = 1$。则对每个立方体都成立等式，且 $w^{1/2}$ 几乎处处是 $w^{-1/2}$ 的常数倍在 $Q$ 上。因此 $w$ 在 $Q$ 上几乎处处为常数。对于立方体 $[-i, i]^n$、$i = 1, 2, \dots$，常数一致，所以 $w$ 在几乎处处为常数。
:::

::: solution exr:hwt-dilation
集合$\{rx : x \in Q\}$是一个立方体。代换$y = rx$表明，$W$与$W^{-1/(p-1)}$在$Q$上的平均值等于$w$与$w^{-1/(p-1)}$在这个立方体上的平均值。如果$Q$遍历所有立方体，那么这个立方体也遍历所有立方体。因此$[W]_{A_p} = [w]_{A_p}$。
:::

::: solution exr:hwt-power
必要性，$a \le -n$。设$f$为$\{1 < |x| < 2\}$的指示函数。则$\int |f|^p \, |x|^a \, dx < \infty$。对于$|x| < 1$，球$B_3(x)$包含$\{1 < |y| < 2\}$，所以$Mf(x) \ge c > 0$。由于$\int_{|x| < 1} |x|^a \, dx = \infty$，函数$Mf$不在$L^p(|x|^a \, dx)$中。

必要性，$a \ge n(p - 1)$。设$f(x) = \frac{1}{|x|^n \log(1/|x|)}$对于$|x| < \frac12$，且$f = 0$在其他地方成立。对于$|x| < \frac12$，我们有$|x|^a \le |x|^{n(p-1)}$。在极坐标下
$$ \int f^p \, |x|^a \, dx \le n \omega_n \int_0^{1/2} \frac{dr}{r \log^p (1/r)} = \frac{n \omega_n}{(p-1) (\log 2)^{p-1}} , \qquad \int f \, dx = n \omega_n \int_0^{1/2} \frac{dr}{r \log(1/r)} = \infty . $$
所以$f \in L^p(|x|^a \, dx)$和$Mf = \infty$处处皆是。

*$A_1$中的幂.* 设$0 \le b < n$和$u = |x|^{-b}$是局部可积的。设$Q$是一个直径为$d = \sqrt n \, \ell(Q)$的立方体，且$x \in Q$、$x \ne 0$。若对所有$y \in Q$有$|y| \ge d$，则对这些$y$有$|x| \le |y| + d \le 2 |y|$和$u(y) \le 2^b u(x)$。因此$u_Q \le 2^b u(x)$。在另一种情况下，$Q$位于球$\{|y| < 2d\}$内。则$u(x) \ge (2d)^{-b}$，且
$$ u_Q \le \frac{1}{\ell(Q)^n} \int_{|y| < 2d} |y|^{-b} \, dy = \frac{n \omega_n}{n - b} \cdot \frac{(2d)^{n-b}}{\ell(Q)^n} \le \frac{n \omega_n (2 \sqrt n)^n}{n - b} \, u(x) . $$
所以 $u \in A_1$，而 $[u]_{A_1}$至多等于 $2^b$与最后一个常数中的较大者。

*充分性。* 设 $-n < a < n(p-1)$。由 @ex:hwt-factor-power、$|x|^a = w_1 w_2^{1-p}$，其中一个是 $1$，另一个是幂 $|x|^{-b}$，且 $0 \le b < n$。两者均属于 $A_1$，因此由 @eq:hwt-jones 得 $|x|^a \in A_p$。@thm:hwt-muckenhoupt 给出了 $M$ 的上界。
:::

::: solution exr:hwt-nested
设 $\theta = \frac{q-1}{p-1} > 1$ 和 $u = w^{-1/(q-1)}$。则 $u^\theta = w^{-1/(p-1)}$。由詹森不等式得 $(u_Q)^\theta \le (u^\theta)_Q$。我们将此式取幂 $p - 1$，得到 $(u_Q)^{q-1} \le \big( (w^{-1/(p-1)})_Q \big)^{p-1}$。乘以 $w_Q$，并对 $Q$ 取上确界。

由@prop:hwt-power和@thm:hwt-muckenhoupt可知，$|x|^{1/2}$属于$A_q$对于$\frac12 < q - 1$，即对于$q > \frac32$。对于$1 < q \le \frac32$则不然。
:::

::: solution exr:hwt-doubling
在立方体$rQ$中，用@eq:hwt-share表示集合$E = Q$。正如$\frac{|Q|}{|rQ|} = r^{-n}$，我们得到$r^{-np} \le [w]_{A_p} \, \frac{w(Q)}{w(rQ)}$。这是第一个结论。

设 $Q$ 为立方体。立方体 $3Q$ 包含一个与 $Q$ 除零测集外不相交的 $Q$ 的平移 $Q'$。由 @eq:hwt-share，当 $c = \frac{3^{-np}}{[w]_{A_p}}$ 时 $w(Q') \ge c \, w(3Q)$，且 $0 < c < 1$。因此 $w(3Q) \ge w(Q) + w(Q') \ge w(Q) + c \, w(3Q)$，且 $w(3Q) \ge \frac{w(Q)}{1 - c}$。由归纳法 $w(3^k Q) \ge (1 - c)^{-k} \, w(Q)$，它趋于 $\infty$。
:::

::: solution exr:hwt-jump-general
设区间的一个部分$\theta$位于$x > 0$中。若$0 < \theta < 1$，则均值为$1 - \theta + \theta t$，本质下确界为$1$。对于$\theta \to 1$，商趋于$t$，且始终不超过$t$。若$\theta = 0$或$\theta = 1$，则商为$1$。因此$[w]_{A_1} = t$。

如$[w]_{A_p} \le [w]_{A_1}$，上界得证。对于下界，取$\theta = \frac12$。$w$的平均值至少为$\frac t2$。函数$w^{-1/(p-1)}$在一半区间上是$1$，因此其平均值至少为$\frac12$。乘积至少为$\frac t2 \cdot 2^{-(p-1)} = 2^{-p} \, t$。
:::

::: solution exr:hwt-small-power
如$0 < s < 1$，对于凹函数$y^s$，詹森不等式给出$(w^s)_Q \le (w_Q)^s$。对于$v = w^{-1/(p-1)}$，它给出$(v^s)_Q \le (v_Q)^s$。这里$v^s = (w^s)^{-1/(p-1)}$。所以
$$ (w^s)_Q \, \big( (v^s)_Q \big)^{p-1} \le \big( w_Q \, (v_Q)^{p-1} \big)^s \le [w]_{A_p}^s . $$
函数$w^s$几乎处处为正，且第一个不等式表明它是局部可积的。因此它是一个权重。
:::

::: solution exr:hwt-log
*第一部分.* 设 $b = \log w$。由于 $|b| \le w + \frac1w$，函数 $b$ 是局部可积的。由指数函数的詹森不等式 $e^{b_Q} \le w_Q$ 和 $e^{-b_Q} \le (\frac1w)_Q$。因此
$$ (e^{b - b_Q})_Q = w_Q \, e^{-b_Q} \le w_Q \Big( \frac1w \Big)_Q \le [w]_{A_2} , \qquad (e^{b_Q - b})_Q = \Big( \frac1w \Big)_Q e^{b_Q} \le [w]_{A_2} . $$
如$e^{|y|} \le e^y + e^{-y}$，$e^{|b - b_Q|}$在$Q$上的平均值至多为$2 [w]_{A_2}$。詹森不等式再次给出$\exp \big( \frac{1}{|Q|} \int_Q |b - b_Q| \, dx \big) \le 2 [w]_{A_2}$。取对数并关于$Q$取上确界。

*第二部分.* 如果$\lVert b \rVert_{\mathrm{BMO}} = 0$，则$b$几乎处处为常数，且$[e^{cb}]_{A_2} = 1$。否则@eq:hbm-exponential适用。$e^{c(b - b_Q)}$和$e^{-c(b - b_Q)}$在$Q$上的平均值均不超过$1 + \frac{ea}{1-a}$。在$e^{cb}$与$e^{-cb}$平均值的乘积中，因子$e^{c b_Q}$和$e^{-c b_Q}$相互抵消。因此该乘积不超过$\big( 1 + \frac{ea}{1-a} \big)^2$。
:::

::: solution exr:hwt-necessary
设$I$和$J$为长度为$\ell$的相邻区间，设$f \ge 0$在$f = 0$处被限制于$I$之外。对几乎所有的$x \in J$，有$Hf(x) = \frac1\pi \int_I \frac{f(y)}{x - y} \, dy$。数$x - y$对所有$y \in I$符号一致，且$|x - y| \le 2 \ell$。所以
$$ |Hf(x)| \ge \frac{1}{2 \pi \ell} \int_I f \, dy = \frac{f_I}{2\pi} \qquad \text{for almost every } x \in J . $$
该假设给出
$$ (f_I)^p \, w(J) \le (2\pi B)^p \int_I f^p \, w \, dx . $$
对于$f = 1_I$这是$w(J) \le (2\pi B)^p \, w(I)$。我们交换$I$和$J$，得到$w(I) \le (2\pi B)^p \, w(J)$。

现在设 $\varepsilon > 0$ 和 $f = (w + \varepsilon)^{-1/(p-1)} 1_I$。这个函数是有界的，且 $f^p w \le f$。因此假设中的不等式给出 $(f_I)^p \, w(J) \le (2\pi B)^p \, \ell f_I$。我们除以 $\ell f_I$，于是 $\varepsilon \to 0$ 得到 $w_J \, (v_I)^{p-1} \le (2\pi B)^p$，其中 $v = w^{-1/(p-1)}$。由于 $w_I \le (2\pi B)^p \, w_J$，故有 $w_I \, (v_I)^{p-1} \le (2\pi B)^{2p}$。区间 $I$ 是任意的。
:::

::: solution exr:hwt-riesz
设$j = 1$；对于其他$j$交换坐标。设$f(x) = \frac{1}{|x|^n \log (1/|x|)}$对于$|x| < \frac12$，其余部分为$f = 0$。由@exr:hwt-power的解得$f \in L^p(w)$和$\int f \, dx = \infty$。对于$i \ge 3$，设$f_i = f$其中$|x| > \frac1i$，其余部分为$f_i = 0$。这些函数有界且具有紧支集。此外$\lVert f_i \rVert_{L^p(w)} \le \lVert f \rVert_{L^p(w)}$和$\lVert f_i \rVert_1 \to \infty$。

设 $G = \{x : 2 < |x| < 3, \ x_1 > \frac12 |x|\}$。对于 $x \in G$ 和 $|y| < \frac12$，我们有 $x_1 - y_1 \ge 1 - \frac12 = \frac12$ 和 $|x - y| \le 4$。所以
$$ R_1 f_i(x) = c_n \int \frac{x_1 - y_1}{|x - y|^{n+1}} \, f_i(y) \, dy \ge \frac{c_n}{2 \cdot 4^{n+1}} \, \lVert f_i \rVert_1 \qquad (x \in G) . $$
因此 $\lVert R_1 f_i \rVert_{L^p(w)} \ge \frac{c_n}{2 \cdot 4^{n+1}} \, w(G)^{1/p} \, \lVert f_i \rVert_1 \to \infty$。$f_i$的范数有界，所以不存在常数 $C$。
:::

::: solution exr:hwt-fefferman-stein
由@thm:hwt-buckley可知，算子$T_j = M$满足@cor:hwt-vector的假设条件，且具有$\varphi(t) = C t$。权重$w = 1$属于$A_p$，且满足$[w]_{A_p} = 1$。因此，对所有具有紧支集的有界函数序列，@eq:hlp-fefferman-stein成立。

现设函数$f_j$可测。因$M f_j$只依赖于$|f_j|$，令$f_j \ge 0$。对$|x| \le i$令$f_{j,i} = \min(f_j, i)$，其余处令$f_{j,i} = 0$。当$i \to \infty$时，这些函数递增到$f_j$。由单调收敛定理，它们在每个球上的平均值递增到$f_j$的平均值。所以$M f_{j,i}$在每一点递增到$M f_j$。对每个$i$，该不等式对函数$f_{j,i}$成立，且其右边至多等于$f_j$的右边。在左边应用单调收敛定理，得到该不等式对$f_j$成立。
:::

::: solution exr:hwt-sharp-exponent
设$0 < \delta < 1$。我们有$w = 1 \cdot u^{1-p}$，其中$u = |x|^{-(1-\delta)}$。由@exr:hwt-power中$n = 1$和$b = 1 - \delta$情形的解，得$[u]_{A_1} \le \frac4\delta$。所以由@eq:hwt-jones得$[w]_{A_p} \le \big( \frac4\delta \big)^{p-1}$。

在$(0, 1)$上，$f^p w = x^{(\delta - 1) p + (1 - \delta)(p-1)} = x^{\delta - 1}$。所以$\lVert f \rVert_{L^p(w)}^p = \frac1\delta < \infty$。对$0 < x < 1$，以$x$为中心、半径为$(0, 2x)$的球给出
$$ Mf(x) \ge \frac{1}{2x} \int_0^x y^{\delta - 1} \, dy = \frac{x^{\delta - 1}}{2 \delta} = \frac{f(x)}{2 \delta} . $$
所以$\lVert Mf \rVert_{L^p(w)} \ge \frac{1}{2\delta} \lVert f \rVert_{L^p(w)}$。由于$[w]_{A_p} \ge 1$，可以假设$s \ge 0$。所设的界说明，对所有很小的$\delta$，都有$\frac{1}{2 \delta} \le C \big( \frac4\delta \big)^{s(p-1)}$成立。所以$s(p-1) \ge 1$。
:::

::: solution exr:hwt-rubio-de-francia
*第一部分，从权重到序列。* 设$F = (\sum_j |f_j|^2)^{1/2}$和$G = (\sum_j |T_j f_j|^2)^{1/2}$。由于$s$是$\frac p2$的对偶指数，$\lVert G \rVert_p^2 = \lVert G^2 \rVert_{p/2}$是$\int G^2 u \, dx$在满足$\lVert u \rVert_s = 1$的$u \ge 0$上的上确界。对于函数$U$（其中$u$），我们有
$$ \int G^2 \, u \, dx = \sum_j \int |T_j f_j|^2 \, u \, dx \le B^2 \sum_j \int |f_j|^2 \, U \, dx = B^2 \int F^2 \, U \, dx \le B^2 \, \lVert F \rVert_p^2 . $$

第一部分，从序列到权重。设$u \ge 0$，其中$\lVert u \rVert_s = 1$。其他函数$u \ne 0$乘以一个因子，对于$u = 0$取$U = 0$。集合$E = \{U \in L^s : U \ge 0, \ \lVert U \rVert_s \le 1\}$在范数下是凸且闭的，因此是弱闭的。它位于$L^s$的单位球内，而该单位球由@prop:refl-ellp和@thm:wtop-reflexive-ball可知是弱紧的。所以$E$是弱紧的。对于$T \in \mathcal{T}$和$f \in L^p$，函数
$$ \Lambda_{T, f}(U) = \int |Tf|^2 \, u \, dx - B^2 \int |f|^2 \, U \, dx $$
在$E$上弱连续，因为$|f|^2 \in L^{p/2}$。我们要找一个$U \in E$，使得对所有$T$和$f$都有$\Lambda_{T, f}(U) \le 0$成立。集合$\{U \in E : \Lambda_{T, f}(U) \le 0\}$是弱闭的。由紧性，只需找到$U$，使它对有限多个对$(T_1, f_1), \dots, (T_N, f_N)$都成立。

假设对这些对不存在这样的$U$。令$\Lambda = (\Lambda_{T_1, f_1}, \dots, \Lambda_{T_N, f_N})$。集合$\Lambda(E) \subset \mathbb{R}^N$是紧的，而且是凸的，因为每个分量都是仿射的。它与闭凸集$(-\infty, 0]^N$不相交。由@thm:hahn-separation-strict知存在$\lambda \in \mathbb{R}^N$，使得
$$ \sup \Big\{ \sum_j \lambda_j y_j : y \in (-\infty, 0]^N \Big\} < \min_{U \in E} \sum_j \lambda_j \Lambda_{T_j, f_j}(U) . $$
上确界是有限的，所以所有$\lambda_j \ge 0$，且上确界是$0$。令$g_j = \lambda_j^{1/2} f_j$、$F = (\sum_j |g_j|^2)^{1/2}$和$G = (\sum_j |T_j g_j|^2)^{1/2}$。由$|T_j g_j|^2 = \lambda_j |T_j f_j|^2$，得
$$ \int G^2 \, u \, dx > B^2 \int F^2 \, U \, dx \qquad \text{for all } U \in E . $$
选取$U \in E$使$\int F^2 U \, dx = \lVert F^2 \rVert_{p/2}$。对$F \ne 0$，这是$F^{p-2}$的倍数；对$F = 0$，取$U = 0$。于是$\lVert G^2 \rVert_{p/2} \ge \int G^2 u \, dx > B^2 \lVert F^2 \rVert_{p/2}$。这与第一个结论矛盾。

*第二部分。* 设$u_0 = u$，并令$u_{k+1}$为$u_k$上的函数$U$。则$\lVert u_k \rVert_s \le \lVert u \rVert_s$。令$W = \sum_{k \ge 0} 2^{-k} u_k$。所以$W \ge u$，且$\lVert W \rVert_s \le 2 \lVert u \rVert_s$。由单调收敛定理
$$ \int |Tf|^2 \, W \, dx = \sum_{k=0}^\infty 2^{-k} \int |Tf|^2 \, u_k \, dx \le B^2 \sum_{k=0}^\infty 2^{-k} \int |f|^2 \, u_{k+1} \, dx \le 2 B^2 \int |f|^2 \, W \, dx . $$
设$\mathcal{T} = \{H\}$，且关于序列的界在$L^p(\mathbb{R})$上成立。若$u > 0$，则$W$是权重，因为$L^s \subset L^1_{\mathrm{loc}}$。由@prop:hwt-necessary得$W \in A_2$。因此，$L^s$中每个$u > 0$在$A_2$中都有一个控制函数，其范数至多为$2 \lVert u \rVert_s$，并且$[W]_{A_2}$的界只依赖于$B$。

论文[@rubiodefrancia1984]在这些等价关系的基础上建立了因子理论和外推理论。对所有$p$和所有$w \in A_p$，过渡到$L^p(w)$这一步在文中用@thm:hwt-extrapolation的更简方法处理。
:::

::: solution exr:hwt-a2-theorem
*第一部分。* 对$k \in \mathbb{Z}$，令$\alpha_k = 2^{(n+1)k}$，并令$U_k$为满足$f_Q > \alpha_k$的极大二进立方体$Q$的并。它们是存在的，因为对大立方体，$f_Q \le \frac{\lVert f \rVert_1}{|Q|}$很小。它们像@eq:hwt-stopping中那样满足$\alpha_k < f_Q \le 2^n \alpha_k < \alpha_{k+1}$。所以每个立方体至多被选入一个$k$。令$\mathcal{S}$为所有这些立方体的族。对$U_k$中的立方体$Q$，令$E_Q = Q \setminus U_{k+1}$。如同@thm:hwt-reverse-holder的证明，用$f$代替$w$，得$|Q \cap U_{k+1}| \le \frac12 |Q|$。所以$|E_Q| \ge \frac12 |Q|$。同一个$U_k$中的立方体互不相交，且$E_Q \subseteq U_k \setminus U_{k+1}$。所以所有集合$E_Q$互不相交，且$\mathcal{S}$是稀疏族。

设$M_d f(x) > 0$。这个数是有限的，因为$f$有界。选取$k$使$\alpha_k < M_d f(x) \le \alpha_{k+1}$。则$x$落在$U_k$中的一个立方体$Q$内，且$M_d f(x) \le \alpha_{k+1} = 2^{n+1} \alpha_k < 2^{n+1} f_Q \le 2^{n+1} \mathcal{A}_{\mathcal{S}} f(x)$。

*第二部分。* 设$f$有界且具有紧支集。将@thm:hwt-sparse用于$|f|$，@eq:hwt-domination右边的每个范数至多为$\frac4\eta [w]_{A_2} \lVert f \rVert_{L^2(w)}$。由此得到对这样的$f$成立的@eq:hwt-a2-theorem。它们在$L^2(w)$中稠密，且@thm:hwt-singular的延拓有同样的界。不等式@eq:hwt-domination是我们引用的部分。在[@lerner2013]中，它的证明首先用稀疏族的立方体上的振荡来控制$Tf$。

*第三部分。* 取$w = |x|^{1 - \delta}$和$f = |x|^{\delta - 1} 1_{[0, 1]}$，如@exr:hwt-sharp-exponent中$p = 2$的情形。则$[w]_{A_2} \le \frac4\delta$，且$f \in L^2(w)$。对$0 < x < 1$和$0 < y < x$，我们有$x + y < 2x$，所以
$$ |Hf(-x)| = \frac1\pi \int_0^1 \frac{y^{\delta - 1}}{x + y} \, dy \ge \frac{1}{2 \pi x} \int_0^x y^{\delta - 1} \, dy = \frac{x^{\delta - 1}}{2 \pi \delta} . $$
因为$w$是偶函数，所以$\lVert Hf \rVert_{L^2(w)} \ge \frac{1}{2 \pi \delta} \lVert f \rVert_{L^2(w)}$。截断$\min(f, i)$有界，且它们在$-x$处的值除符号外递增到$Hf(-x)$。由于$[w]_{A_2} \ge 1$，可以假设$s \ge 0$。所以，由有界函数时的界，对所有很小的$\delta$都有$\frac{1}{2 \pi \delta} \le C \big( \frac4\delta \big)^s$成立。从而$s \ge 1$。
:::

::: solution exr:hwt-compute-hilbert
令$y_i = w_i^{1/2} x_i$。则范数是矩阵$\frac1\pi w_i^{1/2} \frac{1}{i - j} w_j^{-1/2}$在$\ell^2$上的范数，对角线上为$0$。对矩阵乘其转置做幂法，经$40$步（`HilbertNorm`）后给出下界：

| $a$ | $\frac{1}{1 - a^2}$ | $N = 100$ | $N = 200$ | $N = 400$ |
|---|---|---|---|---|
| $0$ | $1$ | $0.984$ | $0.990$ | $0.993$ |
| $\pm 0.5$ | $1.333$ | $1.456$ | $1.533$ | $1.602$ |
| $0.8$ | $2.778$ | $1.935$ | $2.103$ | $2.263$ |
| $0.9$ | $5.263$ | $2.144$ | $2.359$ | $2.569$ |

$a$与$-a$的值相同。$-a$的矩阵是$a$的矩阵的转置乘以$-1$。

对$a = 0.9$，$N$每翻一倍，就增加约$0.21$，所以这些数与范数相差很远。在直线上，$H$把$|x|^{-b}$且$b = \frac{1 + a}{2}$的映射为$\operatorname{sgn}(x) \, |x|^{-b}$的倍数，倍数为$\tan \frac{\pi b}{2}$。$|x|^{-2b} |x|^a = \frac{1}{|x|}$的积分像对数一样发散。所以必须把这个函数截断，而每边只有$N$个格点的表只看到它约$\log N$的部分。这说明$a = 0.9$的范数至少为$\tan \frac{\pi \cdot 0.95}{2} = 12.7$。这个数是$2.4$乘以$\frac{1}{1 - a^2}$，正如$A_2$定理所允许的。
:::

::: solution exr:hwt-lean
双重求和$\sum_{i,j} \frac{(w_i - w_j)^2}{w_i w_j}$等于$2 \big( \sum_i w_i \big) \big( \sum_i \frac{1}{w_i} \big) - 2n^2$，因为每一项都是$\frac{w_i}{w_j} + \frac{w_j}{w_i} - 2$。它的各项是$\ge 0$，当所有$w_i$相等时，其和恰好为$0$。

```lean
import Mathlib.Algebra.Order.BigOperators.Group.Finset
import Mathlib.Algebra.BigOperators.Field
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic

theorem one_le_mean_mul_mean_inv {ι : Type*} {s : Finset ι} (hs : s.Nonempty)
    {w : ι → ℝ} (hw : ∀ i ∈ s, 0 < w i) :
    1 ≤ (∑ i ∈ s, w i) / s.card * ((∑ i ∈ s, (w i)⁻¹) / s.card) ∧
    ((∑ i ∈ s, w i) / s.card * ((∑ i ∈ s, (w i)⁻¹) / s.card) = 1 ↔
      ∀ i ∈ s, ∀ j ∈ s, w i = w j) := by
  have key : ∑ i ∈ s, ∑ j ∈ s, (w i - w j) ^ 2 / (w i * w j) =
      2 * ((∑ i ∈ s, w i) * ∑ i ∈ s, (w i)⁻¹) - 2 * (s.card * s.card) := by
    have h1 : ∀ i ∈ s, ∀ j ∈ s, (w i - w j) ^ 2 / (w i * w j) =
        w i * (w j)⁻¹ + (w i)⁻¹ * w j - 2 := by
      intro i hi j hj
      have := (hw i hi).ne'
      have := (hw j hj).ne'
      field_simp
      ring
    rw [Finset.sum_congr rfl fun i hi => Finset.sum_congr rfl (h1 i hi)]
    simp only [Finset.sum_sub_distrib, Finset.sum_add_distrib, ← Finset.mul_sum,
      ← Finset.sum_mul, Finset.sum_const, nsmul_eq_mul]
    ring
  have h0 : ∀ i ∈ s, ∀ j ∈ s, 0 ≤ (w i - w j) ^ 2 / (w i * w j) := fun i hi j hj =>
    div_nonneg (sq_nonneg _) (mul_pos (hw i hi) (hw j hj)).le
  have hn : (0 : ℝ) < s.card := by exact_mod_cast hs.card_pos
  have hS := Finset.sum_nonneg fun i hi => Finset.sum_nonneg (h0 i hi)
  rw [div_mul_div_comm, one_le_div (mul_pos hn hn), div_eq_one_iff_eq (mul_pos hn hn).ne']
  refine ⟨by linarith, fun h i hi j hj => ?_, fun h => ?_⟩
  · have h2 := (Finset.sum_eq_zero_iff_of_nonneg fun i hi =>
      Finset.sum_nonneg (h0 i hi)).1 (by linarith) i hi
    have h3 := (Finset.sum_eq_zero_iff_of_nonneg (h0 i hi)).1 h2 j hj
    have h4 := (div_eq_zero_iff.1 h3).resolve_right (mul_pos (hw i hi) (hw j hj)).ne'
    linarith [pow_eq_zero_iff two_ne_zero |>.1 h4]
  · have h2 : ∑ i ∈ s, ∑ j ∈ s, (w i - w j) ^ 2 / (w i * w j) = 0 :=
      Finset.sum_eq_zero fun i hi => Finset.sum_eq_zero fun j hj => by simp [h i hi j hj]
    linarith
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
