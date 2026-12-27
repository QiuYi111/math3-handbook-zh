---
title: 答案与解法
---

## 自我检测

::: answer chk:isog-isogenies
1. 是。若$y^2 = x^3 - x$，则像$(X, Y) = (x + 1, y)$满足$Y^2 = (X - 1)^3 - (X - 1)$，且$O$映到$O$。该映射次数为1，逆映射为$(x - 1, y)$，所以它是同构，即容许的坐标变换。2. 对于$[-1](x, y) = (x, -y)$，$r = x$和$s = -1$。对于$[i](x, y) = (-x, iy)$，$r = -x$和$s = i$。3. 定义要求非常值映射。常数映射是$\operatorname{Hom}(E, E')$中的元素0，是通过约定加入同源之中的。
:::

::: answer chk:isog-degree
1. 两者都有$r = \pm x$，所以次数为1，且$r' = \pm1 \neq 0$，所以两者都是可分离的。2. 否：$c_{[3]} = 3 = 0$在$\mathbb{F}_3$中。所以由@thm:isog-kernel-degree得$\#E[3] < 9$，事实上由@prop:isog-deg-n得$\#E[3]$为1或3。3. 复合映射由@lem:isog-field-degree知次数为15，且由$c_{\psi\phi} = c_\psi c_\phi \neq 0$知是可分离的。所以$\#\ker(\psi\phi) = 15$。
:::

::: answer chk:isog-velu
1. 这里$f = x^3 + x$，$x_Q = 0$的阶为2，$v = f'(0) = 1$和$w = 0$。所以$E'$是$y^2 = x^3 - 4x$。2. $\deg \phi = \#E[2] = 4$。$\phi$和$[2]$的核都是$E[2]$，所以$\phi = \lambda[2]$，其中由@lem:isog-factor知$\lambda$是同构，且$E/E[2] \cong E$。3. 这样的同态核是$\{O, (e, 0)\}$，其中$e \in \mathbb{F}_p$，而$(e, 0)$是$E(\mathbb{F}_p)$中的2阶点。则由拉格朗日定理得$2 \mid \#E(\mathbb{F}_p)$。
:::

::: answer chk:isog-dual
1. $\deg[i] = 1$和$(-[i])[i] = -[-1] = 1$，所以$\widehat{[i]} = -[i] = [-i]$。2. $\hat{\phi}\phi = 5$，所以$\hat{\phi}\phi\hat{\phi} = 5\hat{\phi}$。3. 不是。由@prop:isog-deg-n的第3部分，$E[7]$是平凡群，或在特征7时为7阶循环群。
:::

::: answer chk:isog-endomorphisms
1. $\hat{\alpha} = 1 - [i]$，所以$t = 2$和$\deg \alpha = 2$。方程是$\alpha^2 - 2\alpha + 2 = 0$；确实$(1 + [i])^2 = 1 + 2[i] - 1 = 2[i]$。2. 由@lem:ecff-char-poly得$\deg(1 - \varphi) = 1 + 3 + 5 = 9$。由于$1 - \varphi$可分离，这就是$E(\mathbb{F}_5)$的点数。3. 对于$p \equiv 1 \pmod 4$，$i \in \mathbb{F}_p$，所以$i^p = i$和$\varphi[i] = [i]\varphi$。于是$E$是常曲线，因为由@sec:ecff-supersingular得$a_p = 2A \neq 0$，且$|a_p| \leq 2\sqrt{p} < p$。所以它的自同态环是交换的。
:::

::: answer chk:isog-weil
1. $e_3(2P, Q) = 4^2 = 2$。对于$P + Q$和$P - Q$，$ad - bc = -1 - 1 = -2 \equiv 1$，所以值为4。2. 在$\mathbb{F}_{13}$上可能发生，因为$4 \mid 12$。例如$y^2 = x^3 + 5$在$\mathbb{F}_{13}$上有16个点，全被4消去。在$\mathbb{F}_{11}$上不可能，因为$4 \nmid 10$。3. 对每个单位根都有$c(\zeta) = \zeta^{-1}$，所以$\det \rho_\ell(c) = \chi_\ell(c) = -1$。
:::

::: answer chk:isog-link-a6
1. $\det \varphi_\ell = \deg \varphi = 5$和$\operatorname{tr} \varphi_\ell = a = -3$。验证：$\det(I - \varphi_\ell) = 1 + 3 + 5 = 9 = \#E(\mathbb{F}_5)$。2. $[2]$以$2I$作用，而映射@eq:isog-tate-rep是单射。
:::

## 练习题

::: solution exr:isog-two-kernel
(a) 这里$r = (x^2 - 1)/x$的分母为$x$。所以$\phi(P) = O'$当且仅当$x(P) = 0$或$P = O$，且$\ker \phi = \{O, (0, 0)\}$。(b) 在$x = \pm1$处得$x - 1/x = 0$和$y = 0$，所以两点都映到$(0, 0)$。(c) 由@thm:isog-homomorphism，$\phi(Q) = \phi(P)$当且仅当$Q - P \in \ker \phi$，即$Q \in \{P, P + (0, 0)\}$。
:::

::: solution exr:isog-deg-three
第3章仅在特征0下给出了$x([3]P) = (x\psi_3^2 - \psi_2\psi_4)/\psi_3^2$（@prop:tors-division-recursion）。该公式在除2以外的每个特征下都成立，且分子分母互素[@washington2008，3.2节]。由命题第1部分，$\psi_3^2$的首项为$9x^8$。又有$\psi_2\psi_4 = 8y^2(x^6 + \dots) = 8x^9 + \dots$，所以分子首项为$x^9$，且$\deg[3] = 9$。对于$p \neq 3$，$c_{[3]} = 3 \neq 0$，所以$[3]$可分离，且由@thm:isog-kernel-degree得$\#E[3] = 9$。8个3阶点满足$y \neq 0$，因为它们不是2阶点。它们组成4对$\pm P$，每对对应$\psi_3$的一个根，所以$\psi_3$有4个互异根。
:::

::: solution exr:isog-negation
由群律，$-(x, y) = (x, -y)$，所以该映射是$[-1]$。它有$r = x$和$s = -1$，所以次数为1且$c_{[-1]} = r'/s = -1$。由@thm:isog-dual的第5部分，$\widehat{[-1]} = [-1]$。直接计算，$[-1][-1] = 1 = [\deg[-1]]$。
:::

::: solution exr:isog-frobenius-degrees
(a) 由@lem:ecff-char-poly，$\deg(r + s\varphi) = r^2 - 3rs + 5s^2$。由此得$1 + 3 + 5 = 9$、$1 - 3 + 5 = 3$和$9 - 9 + 5 = 5$。(b) 由于$\varphi$满足$r(x) = x^5$，$r' = 0$和$c_\varphi = 0$。由@lem:isog-differential，$c_{r + \varphi} = r$，即$-1$、$1$或$3$，且在$\mathbb{F}_5$中非零。所以三者都是可分离的，核分别有9、3和5个点。(c) 在$E(\mathbb{F}_5)$上，映射$\varphi$是恒等映射，所以$\varphi + 3$以$4$作用。该群的阶为9，且$\gcd(4, 9) = 1$，所以由$4P = O$得$P = O$。
:::

::: solution exr:isog-lean-partner
有$a'^2 - 4b' = 4a^2 - 4a^2 + 16b = 16b$。像曲线是$y^2 = x(x^2 + a'x + b')$。其三次多项式有互异根，当且仅当$b' \neq 0$和$a'^2 - 4b' \neq 0$。这里$b' = a^2 - 4b \neq 0$和$b \neq 0$，因为$E$非奇异，且$16 \neq 0$，因为$p \neq 2$。

```lean
import Mathlib.Tactic.Ring

example (a b : ℤ) : (-2 * a) ^ 2 - 4 * (a ^ 2 - 4 * b) = 16 * b := by
  ring
```
:::

::: solution exr:isog-image-x3-x2-x
(a) 取$a = b = 1$，由@prop:isog-two-isogeny得$y^2 = x^3 - 2x^2 - 3x = x(x - 3)(x + 1)$。用$x_Q = 0$代入韦卢公式得$v = f'(0) = 1$和$w = 0$，所以$y^2 = x^3 + x^2 - 4x - 4 = (x + 1)(x^2 - 4)$。代换$x \mapsto x - 1$把根$-1, 2, -2$变为$0, 3, -1$，所以两种答案一致。(b) 对于$y^2 = x^3 + ax^2 + bx$，$j = 256(a^2 - 3b)^3/(b^2(a^2 - 4b))$。所以$j(E) = 256 \cdot (-8)/(-3) = 2048/3$和$j(E') = 256 \cdot 13^3/(9 \cdot 16) = 35152/9$。j不变量不同，所以这两条曲线在$\overline{\mathbb{Q}}$上不同构。
:::

::: solution exr:isog-i-squared
(a) 若$y^2 = x^3 - x$，则$(iy)^2 = -y^2 = (-x)^3 - (-x)$，且$O$映到$O$。于是$[i]^2(x, y) = [i](-x, iy) = (x, i^2y) = (x, -y) = [-1](x, y)$。(b) $r = -x$和$s = i$，所以$\deg[i] = 1$和$c_{[i]} = -1/i = i$。(c) $(-[i])[i] = -[-1] = 1 = [\deg[i]]$，所以由@thm:isog-dual的第1部分得$\widehat{[i]} = -[i]$。另外$-[i](x, y) = (-x, -iy) = [-i](x, y)$和$[i]^3 = [-1][i] = -[i]$。
:::

::: solution exr:isog-three-isogenous
(a) $\psi_3 = 3x(x^3 + 4)$，所以另外两个根满足$x_0^3 = -4$。由于$-4$在$\mathbb{Q}$中不是立方，$x_0 \notin \mathbb{Q}$，且这三个子群被伽罗瓦群置换。所以它们都不定义在$\mathbb{Q}$上。(b) 这里$g = 3x_0^2$，$v = 6x_0^2$，$u = 4(x_0^3 + 1) = -12$和$w = -12 + 6x_0^3 = -36$。所以$a_4 = -30x_0^2$和$a_6 = 1 + 252 = 253$。(c) $4a_4^3 = -4 \cdot 27000 \cdot 16 = -1728000$和$27 \cdot 253^2 = 1728243$，其和为243。所以对每个$x_0$有$j = 1728 \cdot (-1728000)/243 = -12288000$。
:::

::: solution exr:isog-weil-two
(a) $f_{2,T_i} = \ell_{T_i,T_i}/v_O$。在$T_i$处的切线是竖直的，因为$2T_i = O$，所以$\ell_{T_i,T_i} = x - e_i$，且$v_O = 1$。(b) $e_2(T_i, T_j) = (e_j - e_i)/(e_i - e_j) = -1$。(c) $T_1 + T_2 = T_3$，所以左边为$e_2(T_3, T_1) = -1$。右边为$1 \cdot (-1) = -1$。
:::

::: solution exr:isog-velu-compute
(a) 根是 17 和 28。(b) 根 28 给出$y^2 = x^3 + 4x + 84$，其中$j = 15$；根 17 给出$y^2 = x^3 + 7x + 62$，其中$j = 82$。两者都有 105 个点，正如@exr:isog-isogenous-count 所预测的。(c) $f(28)$ 是$\mathbb{F}_{101}$ 中的平方，所以核有 3 个有理点，且$E(\mathbb{F}_{101})$ 的像有 35 个点。$f(17)$ 不是平方，所以核与$E(\mathbb{F}_{101})$ 只在$O$ 处相交，并且该映射是双射$E(\mathbb{F}_{101}) \to E'(\mathbb{F}_{101})$。测试`TestThreeIsogenyFp` 检查曲线、它们的 j-不变量、核的点数和像的大小。(d) 该曲线满足$j = 74$，其所在分量有 12 个顶点。j-不变量 28、30 和 65 构成一个三角形。它们各有一个额外的邻点，分别是 27、98 和 60，且每个这样的邻点有两片叶子：45 和 68，22 和 74，39 和 62。曲线$y^2 = x^3 + 2x + 3$ 有 96 个点，所以迹为 6。测试`TestVolcano101` 检查这个形状。
:::

::: solution exr:isog-isogenous-count
(a) 把$\phi = (R_1, R_2)$ 写成系数在$\mathbb{F}_q$ 中的形式。于是$R_i(x, y)^q = R_i(x^q, y^q)$，所以$\varphi_{E'}\phi = \phi\varphi_E$。由于$\phi$ 是同态，$(\varphi_{E'} - 1)\phi = \phi(\varphi_E - 1)$。比较次数，得$\deg(\varphi_{E'} - 1) = \deg(\varphi_E - 1)$。两个映射都可分，所以次数是$\#E'(\mathbb{F}_q)$ 和$\#E(\mathbb{F}_q)$。(b) 这里$e = 100 = -1$ 和$v = f'(-1) = 5$。所以$a_4 = 2 - 25 = 78$ 和$a_6 = 3 - 7 \cdot (-1) \cdot 5 = 38$，而$E'$ 是$y^2 = x^3 + 78x + 38$。计数得到每条曲线有 96 个点。
:::

::: solution exr:isog-homomorphism-tori
(a) 由@thm:ctor-maps，环面的映射是$z \mapsto cz$，其中$c\Lambda \subseteq \Lambda'$。一致化是群同构，且$z \mapsto cz$ 是可加的，所以$\phi$ 是同态。(b) $z + \Lambda$ 在核中当且仅当$cz \in \Lambda'$。所以$\ker \phi = c^{-1}\Lambda'/\Lambda$，并且乘以$c$ 把它同构地映到$\Lambda'/c\Lambda$ 上。(c) 对$[n]$，有$c = n$，且$\ker[n] = \tfrac1n\Lambda/\Lambda$ 有$n^2$ 个元素。
:::

::: solution exr:isog-deg-quadratic
由@thm:isog-dual 第 1 部分和第 4 部分，得$\deg(\phi + \psi) = (\hat{\phi} + \hat{\psi})(\phi + \psi) = \deg \phi + \hat{\phi}\psi + \hat{\psi}\phi + \deg \psi$。当$\phi + \psi = 0$ 时，这也成立。所以$B(\phi, \psi) = \hat{\phi}\psi + \hat{\psi}\phi$ 是整数，因为其余各项都是整数。它是对称的，并且对$\psi$ 是线性的，因为复合对加法可分配，对偶是可加的。另外，$B(\phi, \phi) = 2\hat{\phi}\phi = 2\deg \phi$ 成立。非零的$\phi$ 不是常数，所以$\deg \phi \geq 1$。不等式的推导与@lem:ecff-quadratic 中相同：$r^2\deg \phi - rsB(\phi, \psi) + s^2\deg \psi = \deg(r\phi - s\psi)$ 这个形式在$\mathbb{Z}^2$ 上非负，因此在$\mathbb{R}^2$ 上也非负，所以其判别式至多为 0。
:::

::: solution exr:isog-roots-of-unity
(a) 设$\zeta = e_n(P, Q)$，其中$P, Q \in E[n] \subseteq E(K)$。$\overline{K}$ 在$K$ 上的每个自同构$\sigma$ 都固定$P$ 和$Q$，所以由第 4 部分得$\sigma(\zeta) = \zeta$。由于$p \nmid n$，$\zeta$ 在$K$ 上可分，所以$\zeta \in K$。由第 3 部分，$\mu_n$ 的每个元素都是这样的值。(b) $\mathbb{Q}$ 中 1 的根只有$\pm1$，所以$\mu_n \subseteq \mathbb{Q}$ 迫使$n \leq 2$。(c) $x^n - 1$ 和它的导数$nx^{n - 1}$ 没有公共根，所以$\mu_n$ 有$n$ 个元素。它是$\mathbb{F}_q^{\times}$ 的子群，所以$n \mid q - 1$。(d) 不能，因为$5 \nmid 18$。
:::

::: solution exr:isog-no-zero-divisors
(a) 若$\alpha\beta = 0$，则由@lem:isog-field-degree 得$\deg \alpha \deg \beta = 0$，所以$\alpha = 0$ 或$\beta = 0$。(b) 由@prop:isog-deg-n 得$\deg(n\phi) = \deg[n]\deg \phi = n^2\deg \phi$。若$n\phi = 0$，它等于 0，所以$\phi = 0$。(c) 若$\alpha\beta = 1$，则$\deg \alpha \deg \beta = 1$，所以$\deg \alpha = 1$。若$\deg \alpha = 1$，则由@thm:isog-dual 得$\hat{\alpha}\alpha = 1$ 和$\alpha\hat{\alpha} = 1$，所以$\alpha$ 是单位。对$y^2 = x^3 - x$，四个单位$\pm1$ 和$\pm[i]$ 的次数为 1。
:::

::: solution exr:isog-dual-frobenius
(a) 由@lem:ecff-char-poly，$\hat{\varphi} = a - \varphi$。由@lem:isog-differential，$c_{\hat{\varphi}} = c_{[a]} - c_\varphi = a - 0 = a$。(b) 映射$\varphi$ 是$E(\overline{\mathbb{F}}_p)$ 上的双射，因为$x \mapsto x^p$ 是$\overline{\mathbb{F}}_p$ 的双射。所以$\#E[p] = \#\ker \hat{\varphi}$，其中$\deg \hat{\varphi} = p$。若$p \nmid a$，则$\hat{\varphi}$ 是可分的，且由@thm:isog-kernel-degree 得$\#E[p] = p$。若$p \mid a$，则$\hat{\varphi}$ 是不可分的，且$\#E[p] < p$。由@prop:isog-deg-n，$E[p]$ 是平凡群。(c) 曲线是超奇异的，当且仅当$p \mid a$，所以$\mathbb{F}_p$ 上的超奇异曲线没有$p$ 阶点；普通曲线有$p$ 个这样的点，其中不计$O$。
:::

::: solution exr:isog-velu1971
(a) 写成$f(x) = (x - e)g(x)$，则$g(e) = f'(e)$，且$g(x) - g(e) = (x - e)(x + 2e + a_2)$。过$P$ 和$T$ 的弦的斜率是$\lambda = y/(x - e)$，所以$\lambda^2 = g(x)/(x - e) = f'(e)/(x - e) + x + 2e + a_2$。于是$x(P + T) = \lambda^2 - a_2 - x - e = e + f'(e)/(x - e)$。(b) 取$S = \{T\}$，有$v_T = f'(e)$ 和$u_T = 4f(e) = 0$，所以@eq:isog-velu-map 是$X = x + f'(e)/(x - e)$，也就是$x(P) + x(P + T) - e$。(c) 由于$2T = O$，$X(P + T) = x(P + T) + x(P) - e = X(P)$。(d) 这里$v = b$ 和$w = 0$，所以$E'$ 是$y^2 = x^3 + ax^2 - 4bx - 4ab = (x + a)(x^2 - 4b)$。把$x$ 换成$x - a$，得到$x(x^2 - 2ax + a^2 - 4b)$，即曲线$y^2 = x^3 - 2ax^2 + (a^2 - 4b)x$。
:::

::: solution exr:isog-deuring1941
(a) 由@exr:isog-i-squared，$\hat{\beta} = -\beta$。由于$a_p = 0$，$\hat{\gamma} = -\gamma$，且$\widehat{\beta\gamma} = \hat{\gamma}\hat{\beta} = \gamma\beta = -\beta\gamma$。所以$\hat{\alpha} = a - b\beta - c\gamma - d\beta\gamma$。(b) 令$X = b\beta + c\gamma + d\beta\gamma$，则$\deg \alpha = (a - X)(a + X) = a^2 - X^2$。我们有$\beta^2 = -1$，$\gamma^2 = -p$ 和$(\beta\gamma)^2 = -\beta^2\gamma^2 = -p$。交叉项相消：$\beta\gamma + \gamma\beta = 0$，$\beta(\beta\gamma) + (\beta\gamma)\beta = -\gamma + \gamma = 0$，和$\gamma(\beta\gamma) + (\beta\gamma)\gamma = -\beta\gamma^2 + \beta\gamma^2 = 0$。所以$X^2 = -b^2 - pc^2 - pd^2$，且$\deg \alpha = a^2 + b^2 + p(c^2 + d^2)$。(c) 若$\alpha = 0$，则$\deg \alpha = 0$，这迫使$a = b = c = d = 0$。(d) 对$\beta\gamma$，$t = \beta\gamma - \beta\gamma = 0$ 和$\deg = p$，所以$(\beta\gamma)^2 + p = 0$。对$1 + \gamma$，$t = 2$ 和$\deg = 1 + p$，且$(1 + \gamma)^2 - 2(1 + \gamma) + 1 + p = \gamma^2 + p = 0$。
:::
