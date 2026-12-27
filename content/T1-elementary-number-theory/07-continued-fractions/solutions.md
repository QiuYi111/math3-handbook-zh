---
title: 答案与解法
---

## 自我检测

::: answer chk:cfr-finite
1. $43/19 = [2; 3, 1, 4]$和$19/43 = [0; 2, 3, 1, 4]$。由于$19/43 = 0 + 1/(43/19)$，第二个展开式是第一个展开式在前面加上一个0。
2. $[3; 4] = \frac{13}{4}$，所以 $[2; 3, 4] = 2 + \frac{4}{13} = \frac{30}{13}$ 和 $[1; 2, 3, 4] = 1 + \frac{13}{30} = \frac{43}{30}$。
3. $5/3 = [1; 1, 2] = [1; 1, 1, 1]$.
:::

::: answer chk:cfr-convergents
1. 用$a_n = 2, 3, 1, 4$，表格给出$p_n = 2, 7, 9, 43$和$q_n = 1, 3, 4, 19$。在$n = 3$时，$p_3 q_2 - p_2 q_3 = 43 \cdot 4 - 9 \cdot 19 = 172 - 171 = 1 = (-1)^2$。
2. $x = 4$，$y = 9$是解。如同@sec:cfr-convergents，所有解都是$x = 4 + 19t$，$y = 9 + 43t$带有$t \in \mathbb{Z}$。
3. 对于$n \geq 1$，$q_n = a_n q_{n-1} + q_{n-2} \geq q_{n-1}$，因为$a_n \geq 1$和$q_{n-2} \geq 0$。对于$n \geq 2$，$q_{n-2} \geq 1$，所以不等式是严格的。
:::

::: answer chk:cfr-infinite
1. $\sqrt 2 - 1 = [0; 2, 2, 2, \dots]$，以及 $1/\sqrt 2 = [0; 1, 2, 2, 2, \dots]$，因为 $1/x = [0; a_0, a_1, \dots]$ 对于 $x > 1$。
2. $41/29 = p_4/q_4$，以及$q_5 = 70$。所以$1/(29 \cdot 99) < |\sqrt 2 - 41/29| < 1/(29 \cdot 70)$，也就是说，在$1/2871$和$1/2030$之间。真值约为$1/2378$。
3. 奇收敛分数$\frac32$和$\frac{17}{12}$大于$\sqrt 2$。偶收敛分数$1$和$\frac75$则更小。
:::

::: answer chk:cfr-best
1. $\frac75 = p_2/q_2$是$n \geq 1$的收敛式，因此是一个最佳逼近。$\frac43$不是：$|2\sqrt 2 - 3| \approx 0.172$小于$|3\sqrt 2 - 4| \approx 0.243$，且分母更小为2。
2. $|\pi - 22/7| \approx 0.00126$和$1/(2 \cdot 7^2) \approx 0.0102$。该准则成立，且确实$\frac{22}{7} = p_1/q_1$。
3. 连分数的收敛项是 $\frac11, \frac32, \frac75$，下一个分母12超过10。所以 $t = \lfloor (10 - 2)/5 \rfloor = 1$，中间分数是 $\frac{3 + 7}{2 + 5} = \frac{10}{7}$。由于 $|\sqrt 2 - \frac75| \approx 0.01421$ 和 $|\sqrt 2 - \frac{10}{7}| \approx 0.01436$，答案是 $\frac75$。
:::

::: answer chk:cfr-periodic
1. $y = [\overline{2; 1}]$满足$y = 2 + 1/(1 + 1/y) = 2 + y/(y + 1)$，所以$y^2 - 2y - 2 = 0$和$y = 1 + \sqrt 3$，具有$P = Q = 1$和$d = 3$。
2. 三元组$(P_k, Q_k, a_k)$是$(0, 1, 3)$、$(3, 5, 1)$、$(2, 2, 2)$、$(2, 5, 1)$、$(3, 1, 6)$，然后又是$(3, 5, 1)$。所以$\sqrt{14} = [3; \overline{1, 2, 1, 6}]$。
3. 否：它的共轭$(1 - \sqrt{13})/2 \approx -1.30$小于$-1$。所以该展开不是纯周期的。事实上$(1 + \sqrt{13})/2 = [2; \overline{3}]$，且$x_1 = (3 + \sqrt{13})/2$已约简。
:::

::: answer chk:cfr-famous
1. 利用$a_n = 2, 1, 2, 1, 1, 4$，递推关系得到$p_n = 2, 3, 8, 11, 19, 87$和$q_n = 1, 1, 3, 4, 7, 32$。
2. 该展开是无限的，所以$e$是无理数，且$A \neq 0$。这类方程在$A \neq 0$时的根会是二次无理数，由@thm:cfr-lagrange-periodic可知其展开是周期的。周期展开只取有限多个值，但$e$的部分商$2k$是无界的。
3. $\log_2 \frac43 + \log_2 \frac98 + \log_2 \frac{16}{15} = \log_2 \frac{4 \cdot 9 \cdot 16}{3 \cdot 8 \cdot 15} = \log_2 \frac{576}{360} = \log_2 \frac85$.
:::

## 练习题

::: solution exr:cfr-expand-rationals
$355/113 = [3; 7, 16]$，其收敛项为$3, \frac{22}{7}, \frac{355}{113}$。接着，$89/55 = [1; 1, 1, 1, 1, 1, 1, 1, 2]$，其收敛项为$1, 2, \frac32, \frac53, \frac85, \frac{13}{8}, \frac{21}{13}, \frac{34}{21}, \frac{89}{55}$，即斐波那契数的商。最后，$-17/5 = -4 + \frac35$，因此$-17/5 = [-4; 1, 1, 2]$，其收敛项为$-4, -3, -\frac72, -\frac{17}{5}$。
:::

::: solution exr:cfr-sqrt-small
对于$\sqrt 3$，三元组$(P_k, Q_k, a_k)$为$(0, 1, 1)$、$(1, 2, 1)$、$(1, 1, 2)$，因此$\sqrt 3 = [1; \overline{1, 2}]$。收敛项为$\frac11, \frac21, \frac53, \frac74, \frac{19}{11}, \frac{26}{15}, \frac{71}{41}$，而$p^2 - 3q^2$取值为$-2, 1, -2, 1, -2, 1, -2$。

对于$\sqrt 7$，三元组为$(0, 1, 2)$、$(2, 3, 1)$、$(1, 2, 1)$、$(1, 3, 1)$、$(2, 1, 4)$，因此$\sqrt 7 = [2; \overline{1, 1, 1, 4}]$。收敛项为$\frac21, \frac31, \frac52, \frac83, \frac{37}{14}, \frac{45}{17}, \frac{82}{31}, \frac{127}{48}$，而$p^2 - 7q^2$取值为$-3, 2, -3, 1, -3, 2, -3, 1$。在两种情况下，每个周期末尾的值都是1。
:::

::: solution exr:cfr-linear
$43/19 = [2; 3, 1, 4]$有$p_2/q_2 = 9/4$，和$43 \cdot 4 - 19 \cdot 9 = 1$。乘以5：$x = 20$，$y = 45$解$43x - 19y = 5$。如同@sec:cfr-convergents，欧几里得引理给出所有解$x = 20 + 19t$，$y = 45 + 43t$满足$t \in \mathbb{Z}$。

对于$89/55$，倒数第二个收敛项是$34/21$，且$89 \cdot 21 - 34 \cdot 55 = -1$。因此$89 \cdot (-21) + 55 \cdot 34 = 1$，所有解为$x = -21 + 55t$、$y = 34 - 89t$，满足$t \in \mathbb{Z}$。
:::

::: solution exr:cfr-value
设 $y = [\overline{2; 3}]$。则 $y = 2 + 1/(3 + 1/y) = 2 + y/(3y + 1)$，所以 $3y^2 - 6y - 2 = 0$ 和 $y = 1 + \sqrt{15}/3$，取正根。然后
$$
[1; \overline{2, 3}] = 1 + \frac1y = 1 + \frac{3}{3 + \sqrt{15}} = 1 + \frac{3(\sqrt{15} - 3)}{6} = \frac{-1 + \sqrt{15}}{2} .
$$
作为验证，$(\sqrt{15} - 1)/2 \approx 1.4365$，且展开式从$1, 2, 3, 2, 3$开始。
:::

::: solution exr:cfr-constant
值$x = [a; a, a, \dots]$满足$x = a + 1/x$，因为$x_1$的展开式与$x$相同。所以$x^2 - ax - 1 = 0$，而$x > 0$给出$x = \bigl(a + \sqrt{a^2 + 4}\bigr)/2$。对于$a = 1$，它是$\varphi = (1 + \sqrt 5)/2$，对于$a = 2$，它是$(2 + \sqrt 8)/2 = 1 + \sqrt 2$。
:::

::: solution exr:cfr-sqrt-families
由于$a^2 < a^2 + 1 < (a + 1)^2$，$\sqrt{a^2 + 1}$的整数部分是$a$。然后$x_1 = 1/(\sqrt{a^2 + 1} - a) = \sqrt{a^2 + 1} + a$，其整数部分为$2a$，且$x_1 - 2a = \sqrt{a^2 + 1} - a = 1/x_1$。因此$x_2 = x_1$，且$\sqrt{a^2 + 1} = [a; \overline{2a}]$。

因为$a^2 < a^2 + 2 < (a + 1)^2$对于$a \geq 1$，再次$a_0 = a$。现在$x_1 = 1/(\sqrt{a^2 + 2} - a) = (\sqrt{a^2 + 2} + a)/2$。分子介于$2a$和$2a + 2$之间，所以$a_1 = a$，且$x_1 - a = (\sqrt{a^2 + 2} - a)/2$。然后$x_2 = 2/(\sqrt{a^2 + 2} - a) = \sqrt{a^2 + 2} + a$，所以$a_2 = 2a$和$x_3 = 1/(\sqrt{a^2 + 2} - a) = x_1$。因此$\sqrt{a^2 + 2} = [a; \overline{a, 2a}]$。

对于$a \geq 2$，相同的步骤得到$\sqrt{a^2 - 1} = [a - 1; \overline{1, 2a - 2}]$。这里$x_1 = (\sqrt{a^2 - 1} + a - 1)/(2a - 2)$的整数部分是1，且$x_2 = \sqrt{a^2 - 1} + a - 1$。对于$a = 2$，这是$\sqrt 3 = [1; \overline{1, 2}]$。
:::

::: solution exr:cfr-between
记$\delta = p_{n+1} q_n - p_n q_{n+1} = \pm 1$。行列式为$\pm 1$，所以存在整数$u$和$v$，满足$p = u p_n + v p_{n+1}$和$q = u q_n + v q_{n+1}$。于是
$$
p q_n - p_n q = v \delta, \qquad p_{n+1} q - p q_{n+1} = u \delta .
$$
由于$p/q$严格位于两个收敛分数之间，$p/q - p_n/q_n$和$p_{n+1}/q_{n+1} - p/q$的符号都与$\delta$相同。所以$u \geq 1$和$v \geq 1$，且$q = u q_n + v q_{n+1} \geq q_n + q_{n+1} > q_{n+1}$。分母最小的是$u = v = 1$，即分数$(p_n + p_{n+1})/(q_n + q_{n+1})$。
:::

::: solution exr:cfr-reverse
对于$n = 0$，$p_0/p_{-1} = a_0 = [a_0]$。对于$n \geq 1$，递推关系给出
$$
\frac{p_n}{p_{n-1}} = a_n + \frac{p_{n-2}}{p_{n-1}} = a_n + \frac{1}{p_{n-1}/p_{n-2}} ,
$$
对$n$用归纳法即得结论。这里$a_0 \geq 1$使所有$p_n \geq 1$都成立。同样的论证也适用于$q_n/q_{n-1}$，从$q_1/q_0 = a_1$出发即可。对于$67/29 = [2; 3, 4, 2]$，有$p_3/p_2 = 67/30 = [2; 4, 3, 2]$和$q_3/q_2 = 29/13 = [2; 4, 3]$。
:::

::: solution exr:cfr-periods
循环计算$d$并使用`Sqrt`只需不到一秒。在非平方数$d \leq 10^5$中，有11486个周期长度为奇数。最长周期长度为750，出现在$d = 95131$处。对于$d \leq 200$，最长周期长度为22，出现在$d = 166$处，如@fig:cfr-sqrt-periods所示。
:::

::: solution exr:cfr-best-converse
设$p/q$为最佳逼近。由于$q \geq 1 = q_0$和$q_n \to \infty$，存在最大的$n$满足$q_n \leq q$，然后得到$q < q_{n+1}$。假设$p/q \neq p_n/q_n$。则@thm:cfr-best-approximation给出$|qx - p| > |q_n x - p_n|$。但$q_n \leq q$，这与最佳逼近的定义矛盾。所以$p/q = p_n/q_n$。

收敛的$p_0/q_0 = a_0$并不总是1。对于$x = \varphi \approx 1.618$，$|1 \cdot x - 2| \approx 0.382$小于$|1 \cdot x - 1| \approx 0.618$。通常情况下，$a_0$恰好在$a_1 = 1$时失效。
:::

::: solution exr:cfr-two-consecutive
由@prop:cfr-alternating知，$x$严格位于两个收敛分数之间，所以由@prop:cfr-determinant
$$
\left| x - \frac{p_n}{q_n} \right| + \left| x - \frac{p_{n+1}}{q_{n+1}} \right| = \left| \frac{p_{n+1}}{q_{n+1}} - \frac{p_n}{q_n} \right| = \frac{1}{q_n q_{n+1}} .
$$
假设两个误差对其$q$至少都是$1/(2q^2)$。那么$1/(q_n q_{n+1}) \geq 1/(2q_n^2) + 1/(2q_{n+1}^2)$。但$1/(2q_n^2) + 1/(2q_{n+1}^2) \geq 1/(q_n q_{n+1})$，因为差值是$(1/q_n - 1/q_{n+1})^2/2$。所以处处相等，且$|x - p_n/q_n| = 1/(2q_n^2)$。这使得$x$有理，矛盾。
:::

::: solution exr:cfr-gauss-measure
$1/x$的小数部分$y$至多为$t$，当且仅当存在整数$k \geq 1$，使得$1/(k + t) \leq x < 1/k$。这些事件互斥，因此，记$G(s) = \log_2(1 + s)$，
$$
P(y \leq t) = \sum_{k \geq 1} \Bigl( G\bigl(\tfrac1k\bigr) - G\bigl(\tfrac{1}{k + t}\bigr) \Bigr) = \sum_{k \geq 1} \Bigl( \log_2 \frac{k + 1}{k} - \log_2 \frac{k + 1 + t}{k + t} \Bigr) .
$$
对$k \leq K$求和后裂项相消，得$\log_2(K + 1) - \log_2 \frac{K + 1 + t}{1 + t}$，它趋于$\log_2(1 + t)$。类似地，$\lfloor 1/x \rfloor = k$当且仅当$1/(k + 1) < x \leq 1/k$，其概率为
$$
\log_2 \frac{k + 1}{k} - \log_2 \frac{k + 2}{k + 1} = \log_2 \frac{(k + 1)^2}{k(k + 2)} = \log_2 \Bigl( 1 + \frac{1}{k(k + 2)} \Bigr) .
$$
所以，如果$x = [0; a_1, a_2, \dots]$具有这种分布，那么它的所有完全商减去其整数部分也具有这种分布，且每一个$a_n$都恰好符合高斯-库兹明定律。库兹明定理指出，$x_n - a_n$的分布趋向于这种分布，无论初始分布如何，只要它是合理的，例如均匀分布。
:::

::: solution exr:cfr-hurwitz-proof
假设 $|x - p_k/q_k| \geq 1/(\sqrt 5\, q_k^2)$ 对于 $k = n$ 和 $k = n + 1$。如同 @exr:cfr-two-consecutive 中所述，
$$
\frac{1}{q_n q_{n+1}} = \left| x - \frac{p_n}{q_n} \right| + \left| x - \frac{p_{n+1}}{q_{n+1}} \right| \geq \frac{1}{\sqrt 5} \left( \frac{1}{q_n^2} + \frac{1}{q_{n+1}^2} \right) .
$$
乘以$\sqrt 5\, q_n q_{n+1}$得$\lambda + 1/\lambda \leq \sqrt 5$，其中$\lambda = q_{n+1}/q_n$。所以$\lambda^2 - \sqrt 5 \lambda + 1 \leq 0$，且$\lambda$位于根$1/\varphi$和$\varphi$之间。由于$\lambda$是有理数，故$\lambda < \varphi$。

若对$k = n + 2$的界限也失效，则同样的论证会得到$\mu = q_{n+2}/q_{n+1} < \varphi$。但$\mu = a_{n+2} + q_n/q_{n+1} \geq 1 + 1/\lambda > 1 + 1/\varphi = \varphi$。因此每三个连续的连分数近似值中有一个满足该界限，且这样的分数有无穷多个。
:::

::: solution exr:cfr-galois
第一步：设$x$已约化，且满足$a_0 = \lfloor x \rfloor \geq 1$。则有$x_1 = 1/(x - a_0) > 1$，共轭得$x_1' = 1/(x' - a_0)$。由于$x' < 0$，故$x' - a_0 < -1$，所以$-1 < x_1' < 0$。因此$x_1$已约化，且由归纳法可知每个$x_k$也已约化。

第 2 步。由$x' = a_0 + 1/x_1'$得$-1/x_1' = a_0 - x'$，它介于$a_0$和$a_0 + 1$之间，因为$-1 < x' < 0$。所以$a_0 = \lfloor -1/x_1' \rfloor$和$x = a_0 + 1/x_1$由$x_1$唯一确定。

步骤3。由@thm:cfr-lagrange-periodic，得$x_j = x_{j+l}$，其中$j \geq 0$且$l \geq 1$。若$j \geq 1$，则$x_{j-1}$和$x_{j-1+l}$经步骤1化简，步骤2给出$x_{j-1} = x_{j-1+l}$。逐步向下递推，得$x_0 = x_l$，因此$x$的展开是纯周期的。

步骤4。设$x = [\overline{a_0; \dots, a_{k-1}}]$。则$a_0 = a_k \geq 1$，所以$x > 1$。又由$x = [a_0; \dots, a_{k-1}, x]$，根据@thm:cfr-recurrence可知$x$是$f(t) = q_{k-1} t^2 + (q_{k-2} - p_{k-1}) t - p_{k-2}$的根。另一个根是$x'$。现在$f(0) = -p_{k-2} < 0$，且$f(-1) = (q_{k-1} - q_{k-2}) + (p_{k-1} - p_{k-2}) > 0$，因为$a_0 \geq 1$。所以$f$在$(-1, 0)$中有一个根，且它是$x'$，因为$x > 1$。因此$x$是约化的。

反向周期的矩阵乘积@sec:cfr-convergents给出
$$
\begin{pmatrix} p_{k-1} & p_{k-2} \\ q_{k-1} & q_{k-2} \end{pmatrix} = \begin{pmatrix} a_0 & 1 \\ 1 & 0 \end{pmatrix} \cdots \begin{pmatrix} a_{k-1} & 1 \\ 1 & 0 \end{pmatrix} .
$$
每个因子都是对称的，所以转置等于反序乘积。因此$z = [\overline{a_{k-1}; \dots, a_0}]$满足$z = (p_{k-1} z + q_{k-1})/(p_{k-2} z + q_{k-2})$，即$p_{k-2} z^2 + (q_{k-2} - p_{k-1}) z - q_{k-1} = 0$。令$z = -1/t$，并乘以$-t^2$：这给出$f(t) = 0$。方程$f$的根是$x$和$x'$，所以$-1/z$是$x$或$x'$。由于$z > 1$，$-1/z$位于$(-1, 0)$内，所以$-1/z = x'$和$z = -1/x'$。
:::

::: solution exr:cfr-niven
展开$(a - bx)^n$：得$f(x) = \frac{1}{n!} \sum_{j=n}^{2n} c_j x^j$，其中$c_j$是整数。因此$f^{(j)}(0) = 0$对$j < n$和对$j > 2n$成立，且$f^{(j)}(0) = j!\, c_j/n!$是整数，当$n \leq j \leq 2n$时。另外$f(\pi - x) = f(x)$，因为$a - b(a/b - x) = bx$。所以$f^{(j)}(\pi) = (-1)^j f^{(j)}(0)$也是整数，$F(0)$和$F(\pi)$也是整数。

因为$f^{(2n+2)} = 0$，我们有$F'' + F = f$。所以
$$
\frac{d}{dx} \bigl( F'(x) \sin x - F(x) \cos x \bigr) = F''(x) \sin x + F(x) \sin x = f(x) \sin x ,
$$
并且$\int_0^\pi f(x) \sin x \, dx = F(\pi) + F(0)$是整数。

对于$0 < x < \pi$，我们有$x^n < \pi^n$和$0 < a - bx < a$，从而$0 < f(x) \sin x < \pi^n a^n/n!$。于是该积分严格介于 0 与$\pi (\pi a)^n/n!$之间，而当$n$充分大时，该值小于 1。0 与 1 之间没有整数，故$\pi$是无理数。
:::
