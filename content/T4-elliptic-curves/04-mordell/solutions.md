---
title: 答案与解法
---

## 自我检测

::: answer chk:mord-statement
1. 在$E(\mathbb{Q}) \cong \mathbb{Z}^r \times E(\mathbb{Q})_{\mathrm{tors}}$中，点$P$在$\mathbb{Z}^r$中有非零分量，否则其阶会是有限的。因此$\mathbb{Z}^r \neq 0$且$r \geq 1$。2. $E(\mathbb{Q})/2E(\mathbb{Q}) \cong (\mathbb{Z}/2\mathbb{Z})^2 \times \mathbb{Z}/2\mathbb{Z}$，共有8个元素。3. 第三个：$h(2x) \leq h(x) + \log 2$，所以$h(2x) \geq 4h(x) - \kappa$对大的$h(x)$不成立。
:::

::: answer chk:mord-heights
1. 两者都是5，因为$-\tfrac{10}{4} = -\tfrac52$已化为最简形式。2. $-1$、$0$和$1$。3. $P$、$2P$和$3P$，以及$x = 0$、$1$、$-1$。第一个性质允许高度为0的点是有限个，而这些点也是有限个。
:::

::: answer chk:mord-descent
1. 这里 $\kappa = 0$ 和 $\kappa' = 2$，所以 $B = 2$。然后 $13 = 1 + 2 \cdot 6$、$6 = 0 + 2 \cdot 3$、$3 = 1 + 2 \cdot 1$ 和 $h(1) = 1 \leq 2$ 停止。所以 $13 = 1 + 2 \cdot 0 + 4 \cdot 1 + 8 \cdot 1$。2. $(n + Q)^2 \leq 2n^2 + 2Q^2$，因为 $2n^2 + 2Q^2 - (n + Q)^2 = (n - Q)^2 \geq 0$。并且 $h(2n) = 4n^2 = 4h(n)$。3. 从 $\tfrac12 h(P_j) + \tfrac14 B$ 到 $\tfrac34 h(P_j)$ 的步骤使用了 $\tfrac14 B < \tfrac14 h(P_j)$。
:::

::: answer chk:mord-height-lemmas
1. 这里 $a = b = 0$，$c = -2$ 和 $(x_0, y_0) = (3, 5)$，所以 $x(P + Q) = (-10y + 3x^2 + 9x - 4)/(x - 3)^2$。2. $\Psi$ 有因子 $Z$，而 $\Phi(1, 0) = 1$ 表明 $Z$ 不整除 $\Phi$。3. 对于一个阶为 2 的点 $T$，有 $h(2T) = h(O) = 0$，因此 $h(2T) \geq 4h(T) - \kappa$ 需要 $\kappa \geq 4h(T)$。
:::

::: answer chk:mord-weak
1. 由$b = -2$：$\phi(-1, 1) = (1/1, 1 \cdot (1 + 2)/1) = (1, 3)$，及$1 + 8 = 9 = 3^2$在$\bar{E} : y^2 = x^3 + 8x$上。2. $\pm 1$，$\pm 2$，$\pm 3$，$\pm 6$。3. 直线$y = -x$与曲线相交于$T$，$(-1, 1)$和$(2, -2)$，因此$(2, 2) = (-1, 1) + T$。由于$\alpha$是同态，且类的阶至多为2，故$\alpha(2, 2)\,\alpha(-1, 1) = \alpha(T)\,\alpha(-1, 1)^2 = \alpha(T)$。确实$2 \cdot (-1) = -2 = b$。
:::

::: answer chk:mord-general
1. 6. 这些根是$\sqrt[3]{2}\,\zeta$，其中$\zeta^3 = 1$，而$K = \mathbb{Q}(\sqrt[3]{2}, \zeta_3)$的次数为$3 \cdot 2$。2.$K/\mathbb{Q}$是伽罗瓦扩张，所以$\sigma(K) = K$；并且$\sigma$保持曲线方程不变，因为它的系数是有理数。3.$(iy)^2 = -y^2 = -x^3 + 2x = (-x)^3 - 2(-x)$。
:::

::: answer chk:mord-canonical
1. $\hat{h}(2P) = 4\hat{h}(P) = 0.2044$和$\hat{h}(3P) = 9\hat{h}(P) = 0.4600$。2. $O$的序列全为0，因此$\hat{h}(O) = 0$。然后$4\hat{h}(T) = \hat{h}(2T) = \hat{h}(O) = 0$。3. 每个值都减半，所以极限变为$0.0256$。
:::

## 练习题

::: solution exr:mord-two-heights
$H(-\tfrac32) = 3$和$h = \log 3 = 1.0986$。分数$\tfrac{129}{100}$是最简分数，因为$129 = 3 \cdot 43$。所以$H = 129$$h = \log 129 = 4.8598$。
:::

::: solution exr:mord-count-three
它们是$0$、$\pm 1$、$\pm 2$、$\pm 3$、$\pm \tfrac12$、$\pm \tfrac13$、$\pm \tfrac32$、$\pm \tfrac23$，共 15 个。取$M = 3$时，下界$(2M + 1)M$等于 21。它还计入了像$(2, 2)$这样不是最简分数的数对。
:::

::: solution exr:mord-rank-x3-plus-1
$E(\mathbb{Q}) \cong \mathbb{Z}/6\mathbb{Z}$是有限的，因此$r = 0$以及挠子群就是$E(\mathbb{Q})$全体。设$P = (2, 3)$为生成元。则$2E(\mathbb{Q}) = \{O, 2P, 4P\}$，所以索引为$6/3 = 2$。唯一的二阶点是$3P = (-1, 0)$，所以$|E(\mathbb{Q})[2]| = 2 = 2^0 \cdot 2$。
:::

::: solution exr:mord-model-heights
对于$5P$：$H(\tfrac14) = 4$，$X = 1$，所以$H = 1$。对于$7P$：$H(-\tfrac59) = 9$，$X = -\tfrac{20}{9}$，所以$H = 20$。两者都在界限内：$1 \leq 1 \leq 16$，$\tfrac94 \leq 20 \leq 36$。

一般地，设$x = p/q$是最简分数，且$g = \gcd(4, q) \in \{1, 2, 4\}$。则$4x = (4p/g)/(q/g)$也是最简分数，所以$H(4x) = \max(4|p|, q)/g$。它至多为$4\max(|p|, q)$，至少为$\max(|p|, q)/4$。
:::

::: solution exr:mord-torsion-height-zero
$x(P) = 2$，$x(2P) = 0$，$x(4P) = 0$，$8P = 2P$，所以$x(8P) = 0$。数值依次为$\log 2 = 0.6931$、0、0、0。极限为 0，这正是@prop:mord-canonical-quadratic的第（c）部分对 6 阶的$P$所要求的。
:::

::: solution exr:mord-lean-doubling
每个恒等式都是在$\mathbb{Q}$中的一次计算，而`norm_num`计算两边。

```lean
import Mathlib.Tactic.NormNum

/-- The tangent slope at (3, 5) on y^2 = x^3 - 2 is 3x^2/(2y) = 27/10. -/
example : ((3 : ℚ) * 3 ^ 2) / (2 * 5) = 27 / 10 := by norm_num

/-- Then x(2P) = slope^2 - 2x = 129/100. -/
example : ((27 : ℚ) / 10) ^ 2 - 2 * 3 = 129 / 100 := by norm_num

/-- The point (129/100, -383/1000) lies on y^2 = x^3 - 2. -/
example : ((-383 : ℚ) / 1000) ^ 2 = ((129 : ℚ) / 100) ^ 3 - 2 := by norm_num
```
:::

::: solution exr:mord-alpha-x3-minus-x
这里$a = 0$，$b = -1$，所以候选值是$1$和$-1$。两者都出现：$\alpha(O) = \alpha(1, 0) = 1$，$\alpha(T) = \alpha(-1, 0) = -1$。所以$\alpha(\Gamma) = \{1, -1\}$，全是候选值。
:::

::: solution exr:mord-double-three-five
$h(P) = \log 3$，$h(2P) = \log 129$，所以$h(2P) - 4h(P) = \log(129/81) = 0.4654$。接下来，$\Phi(129, 100) = 129^4 + 16 \cdot 129 \cdot 100^3 = 2340922881$和$\Psi(129, 100) = 4 \cdot 129^3 \cdot 100 - 8 \cdot 100^4 = 58675600$，最大公约数为 1。所以$h(4P) = \log 2340922881 = 21.5738$，且$h(4P) - 4h(2P) = 21.5738 - 19.4392 = 2.1346$。两个差值（$0.4654$和$2.1346$）都小于$\log 17 \approx 2.8332$，符合（c）的要求。
:::

::: solution exr:mord-x3-plus-1-mod-2
（a）代入$x \mapsto x - 1$：$y^2 = (x - 1)^3 + 1 = x^3 - 3x^2 + 3x$，所以$a = -3$，$b = 3$。这些点是$T = (0, 0)$、$(1, \pm 1)$和$(3, \pm 3)$。其伴随曲线是$\bar{E} : y^2 = x^3 + 6x^2 - 3x$。

（b）候选值是$\pm 1$、$\pm 3$。当$x < 0$时，$x^2 - 3x + 3 > 0$，所以$x(x^2 - 3x + 3) < 0$不是平方数，负类没有被取到。$\alpha(O) = 1$，$\alpha(T) = 3$。所以$\alpha(\Gamma) = \{1, 3\}$。

（c）$\bar{\alpha}(\bar{T}) = \bar{b} = -3$。当$d = -1$时，@eq:mord-quartic写成$N^2 = -M^4 + 6M^2e^2 + 3e^4$，其中$\gcd(M, e) = 1$可由$\gcd(m, e) = 1$得到。模 3 时，这等于$N^2 \equiv -M^4$。若$3 \nmid M$，则$-M^4 \equiv 2$，它不是模 3 的平方。若$3 \mid M$，则$3 \mid N$，而$3e^4 = N^2 + M^4 - 6M^2e^2$能被 9 整除，所以$3 \mid e$，矛盾。所以$-1$没有被取到。像是一个群，它包含$-3$但不包含$-1$，所以它也漏掉$3 = (-1)(-3)$。因此$\bar{\alpha}(\bar{\Gamma}) = \{1, -3\}$。

（d）$a^2 - 4b = -3$不是平方数，所以$\varepsilon = 2$，$[\Gamma : 2\Gamma] = 2 \cdot 2/2 = 2$。另外$2^r = 4/4 = 1$，所以$r = 0$，与欧拉定理一致。
:::

::: solution exr:mord-x3-minus-x-rank
由@exr:mord-alpha-x3-minus-x，得$|\alpha(\Gamma)| = 2$。其伴随曲线是$\bar{E} : y^2 = x^3 + 4x$，候选值是$\pm 1$、$\pm 2$。当$\bar{x} < 0$时，$\bar{x}(\bar{x}^2 + 4) < 0$，所以负类没有被取到。$\bar{\alpha}(\bar{T}) = 4 = 1$，且$(2, 4)$在$\bar{E}$上，因为$8 + 8 = 16$，所以取到 2。因此$|\bar{\alpha}(\bar{\Gamma})| = 2$，$2^r = 2 \cdot 2/4 = 1$，所以$r = 0$。这里$a^2 - 4b = 4$是平方数，所以$\varepsilon = 1$，$[\Gamma : 2\Gamma] = 4$。
:::

::: solution exr:mord-x3-plus-x-rank
这里$a = 0$，$b = 1$，候选值是$\pm 1$。当$x < 0$时，$x(x^2 + 1) < 0$，所以$\alpha(\Gamma) = \{1\}$，其中$\alpha(T) = 1$。其伴随曲线是$\bar{E} : y^2 = x^3 - 4x$，候选值是$\pm 1$、$\pm 2$。$\bar{\alpha}(\bar{T}) = -4 = -1$，且$(2, 0)$在$\bar{E}$上，其中$\bar{\alpha} = 2$。像是一个群，所以它就是$\{\pm 1, \pm 2\}$全体。然后$2^r = 1 \cdot 4/4 = 1$，且$r = 0$。
:::

::: solution exr:mord-canonical-37a
$n = 0, \dots, 12$的值为$0$、$0$、$0.0433217$、$0.0502949$、$0.0511006$、$0.0511008$、$0.0511014$、$0.0511034$、$0.0511106$，然后从$n = 9$到12为$0.0511114$。因此$\hat{h}(P) = 0.05111$保留四位数字。从$n = 8$开始，前四位数字为5111。$x(2^{12}P)$的分子约有372 000位数字。
:::

::: solution exr:mord-descent-m
设$Q_1, \dots, Q_k$是$m\Gamma$的陪集代表，置$\kappa' = \max_i \kappa_{-Q_i}$，$B = \kappa + \kappa'$。记$P_j = Q_{i_j} + mP_{j+1}$。则
$$ m^2h(P_{j+1}) \leq h(mP_{j+1}) + \kappa = h(P_j - Q_{i_j}) + \kappa \leq 2h(P_j) + B . $$
若$h(P_j) > B$，则得到$h(P_{j+1}) < 3h(P_j)/m^2 \leq \tfrac34 h(P_j)$。所以高度严格下降，而$P_j$是集合$\{R : h(R) \leq h(P)\}$中的不同点，由（a）知这个集合是有限的。所以这个过程会停在某个$P_n$，且$h(P_n) \leq B$。于是$P = Q_{i_0} + mQ_{i_1} + \dots + m^{n-1}Q_{i_{n-1}} + m^nP_n$。所以$Q_i$和高度至多为$B$的有限点集生成$\Gamma$。
:::

::: solution exr:mord-second-lemma
（a）$X^7$的系数为 0，因为$f_1$没有$X^3$项，且$Z$整除$\Psi$。$X^6Z$的系数是$-12 + 3 \cdot 4 = 0$。$X^5Z^2$到$XZ^6$的系数在展开时也抵消。$Z^7$的系数是
$$ (4a^2 - 16b)(b^2 - 4ac) + 4c(2ab - 27c) = 4(a^2b^2 - 4a^3c - 4b^3 + 18abc - 27c^2) = 4D . $$

（b）设$g$是最大公约数。由（a），$g$整除$4De^{14}$。若素数$p$整除$g$和$e$，则$\Phi(m, e^2) \equiv m^4$模$p$，所以$p \mid m$，与$\gcd(m, e) = 1$矛盾。所以$g$与$e$互素，且整除$4D$。

（c）令$A = 2(1 + 2|b| + 8|c| + |b^2 - 4ac|)$，$S = s(f_1) + s(g_1)$。设$P = (m/e^2, n/e^3)$，其中$2P \neq O$，并令$H = H(P)$。则$H(2P) = \max(|\Phi|, |\Psi|)/g$，其中$\Phi$和$\Psi$在$(m, e^2)$处取值。

若$|m| \geq Ae^2$，则$H = |m|$。$2|b|m^2e^4$、$8|c||m|e^6$、$|b^2 - 4ac|e^8$每一项至多等于其系数乘以$m^4/A^2$。它们的和至多为$m^4/2$，所以$|\Phi| \geq m^4/2$，$H(2P) \geq H^4/(8|D|)$。

若$|m| < Ae^2$，则$H \leq Ae^2$，且（a）得$4|D|e^{14} \leq SH^3\max(|\Phi|, |\Psi|)$。由$e^{14} \geq H^7/A^7$和$g \leq 4|D|$可得$H(2P) \geq H^4/(A^7S)$。

所以$h(2P) \geq 4h(P) - \log C$，其中$C = \max(8|D|, A^7S)$。
:::

::: solution exr:mord-alpha-hom
$\bar{E}$形如@eq:mord-two-torsion，其中$\bar{a}$，$\bar{b}$，所以@prop:mord-alpha-hom适用于它。它的伴随曲线是$y^2 = x^3 + 4ax^2 + 16bx$，把它上面的映射$\psi$与$E$中$(x, y) \mapsto (4x, 8y)$复合，得$\phi$：
$$ \frac{(8y)^2}{4(4x)^2} = \frac{y^2}{x^2} , \qquad \frac{8y\,(16x^2 - 16b)}{8 \cdot 16x^2} = \frac{y(x^2 - b)}{x^2} . $$
所以$\bar{\alpha}$是一个同态，其核为$\phi(\Gamma)$。

现在考虑原像。令$u = w^2 - a$，$s = \bar{y}/w$。把$\bar{E}$在$\bar{x} = w^2$处的方程代入，得$s^2 = u^2 - 4b$。结合$x = (u + s)/2$，这说明$b/x = (u - s)/2$。所以$x + a + b/x = u + a = w^2$，对$y = wx$而言这就是$y^2 = x^3 + ax^2 + bx$。又有$\phi(x, y) = (w^2, w(x - b/x)) = (w^2, ws) = (\bar{x}, \bar{y})$。最后$x \neq 0$，因为若$u + s = 0$，就会得到$4b = u^2 - s^2 = 0$。
:::

::: solution exr:mord-index-formula
（a）设$P_1, \dots, P_r \in \Gamma$线性无关。若$\sum n_i\phi(P_i) = \bar{O}$，则$\sum n_iP_i \in \ker \phi$，所以$2\sum n_iP_i = O$，且所有$n_i = 0$。所以$\bar{\Gamma}$的秩至少为$r$。由$\psi$的对称性，两个秩相等。

（b）变换$(x, y) \mapsto (4x, 8y)$把$E$映满$y^2 = x^3 + 4ax^2 + 16bx$。$4x$的类就是$x$的类，而$16b$在$b$的类中，所以两个映射$\alpha$的像相同。$\bar{E}$的公式给出$2^{\bar{r}} = |\bar{\alpha}(\bar{\Gamma})|\,|\alpha(\Gamma)|/4$，值相同。

（c）对$\bar{E}$而言，$a^2 - 4b$所起的作用由$\bar{a}^2 - 4\bar{b} = 16b$承担，而它当且仅当$b$是平方数时也是平方数。所以$\varepsilon[\Gamma : 2\Gamma]$和$\bar{\varepsilon}[\bar{\Gamma} : 2\bar{\Gamma}]$都等于$|\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})|$。
:::

::: solution exr:mord-mordell1922
（a）若$2Q = P$，则$y(Q) \neq 0$，且$x(2Q) = \Phi(X, 1)/\Psi(X, 1)$在$X = x(Q)$处由@eq:mord-phi-psi得到。所以$X$是$\Phi(X, 1) - x_1\Psi(X, 1)$的一个根，这是一个首项系数为1的四次方程。

（b）这个四次多项式有一个复根$X_0$。则$f(X_0) \neq 0$：在$f$的根$e_i$处，$\Psi(e_i, 1) = 0$，$\Phi(e_i, 1) = f'(e_i)^2 \neq 0$。满足$x(Q) = X_0$的点$Q$有$x(2Q) = x_1$，所以$2Q = \pm P$，把$Q$换成$-Q$得$2Q = P$。解为$Q + T$，对应四个$T \in E[2]$。若$x(Q + T) = x(Q + T')$满足$T \neq T'$，则$Q + T = -(Q + T')$，所以$P = 2Q \in E[2]$，这是不允许的。

(c) 这里 $\Phi = X^4 + 16X$ 和 $\Psi = 4X^3 - 8$。将四次方程乘以 100 得到
$$ 100X^4 - 516X^3 + 1600X + 1032 = (X - 3)(100X^3 - 216X^2 - 648X - 344) . $$
三次因式是$4(25X^3 - 54X^2 - 162X - 86)$，而候选值$\pm 1, \pm 2, \pm 43, \pm 86$除以 1、5 或 25 后都不是根。所以$X = 3$是唯一的有理根，点是$(3, \pm 5)$。由于$2(3, -5) = -P$，唯一的有理点半是$Q = (3, 5)$。
:::

::: solution exr:mord-weil1929
（a）$[i]$是变化$x = u^2x'$，$y = u^3y'$与$u = i$。它保持$a_4 = -2$，因为$u^4 = 1$。所以它将$E$映射到自身，是群的一个自同构，依据@def:glaw-change。然后$[i]^2(x, y) = [i](-x, iy) = (x, -y) = -(x, y)$。

(b) 在$P$处，斜率为$(3 - 2)/2 = \tfrac12$，因此$x(2P) = \tfrac14 + 2 = \tfrac94$。在@thm:tors-nagell-lutz的记号中，该曲线是$y^2 = x^3 + ax + b$，具有$a = -2$、$b = 0$和$D = 4a^3 + 27b^2 = -32 \neq 0$。点$2P$的坐标不是整数。由@thm:tors-nagell-lutz可知，$2P$的阶为无穷，因此$P$也具有无穷阶。

(c) 假设$mP + n[i]P = O$。应用$[i]$得到$m[i]P - nP = O$。于是$m(mP + n[i]P) - n(m[i]P - nP) = (m^2 + n^2)P = O$，所以$m = n = 0$。因此$P$和$[i]P$线性无关，而$E(K)$由@thm:mord-weil有限生成，所以其秩至少为2。
:::
