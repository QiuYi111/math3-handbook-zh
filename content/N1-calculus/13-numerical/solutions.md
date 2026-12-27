---
title: 答案与解法
---

## 自我检测

::: answer chk:num-floating
1. $10^6$在$[2^{19}, 2^{20})$内，因此间距是$2^{19 - 52} = 2^{-33} \approx 1.16 \cdot 10^{-10}$。$10^{-3}$在$[2^{-10}, 2^{-9})$内，因为$2^{-10} \approx 9.77 \cdot 10^{-4}$，所以间距是$2^{-62} \approx 2.17 \cdot 10^{-19}$。
2. 是的：$1 + 2^{-52} = (2^{52} + 1) \cdot 2^{-52}$。数$1 + 3 \cdot 2^{-54} = 1 + 0.75 \cdot 2^{-52}$位于相邻的浮点数$1$和$1 + 2^{-52}$之间，更靠近第二个，所以$\operatorname{fl}(1 + 3 \cdot 2^{-54}) = 1 + 2^{-52}$。
3. $2u/h = 2 \cdot 1.11 \cdot 10^{-16}/10^{-12} \approx 2.2 \cdot 10^{-4}$，接近观察到的$2.7 \cdot 10^{-4}$。
:::

::: answer chk:num-bisection
1. 我们需要$1/2^{n+1} < 10^{-9}$，也就是$2^{n+1} > 10^9$。由于$2^{29} \approx 5.4 \cdot 10^8$且$2^{30} \approx 1.07 \cdot 10^9$，答案是$n = 29$。
2. $\lvert e_1 \rvert \le 10 \cdot 10^{-4} = 10^{-3}$，$\lvert e_2 \rvert \le 10^{-5}$和$\lvert e_3 \rvert \le 10^{-9}$。
3. $e_{n+1}/e_n = 3^{-(2n + 1)} \to 0$，所以收敛是线性的，收敛速度之比趋于$C > 0$。它不是二次收敛的：$e_{n+1}/e_n^2 = 3^{n^2 - 2n - 1} \to \infty$。
:::

::: answer chk:num-fixed-point
1. $\cos$在$[0, 1]$上递减，且$\cos 1 \approx 0.540$，因此它将$[0, 1]$映射到$[0.540, 1]$。它的导数满足$\lvert -\sin x \rvert \le \sin 1 \approx 0.842$，所以由@prop:num-derivative-contraction得$L = 0.85$。
2. 我们需要$0.9^n/0.1 \le 10^{-6}$，也就是$n \ge 7/\log_{10}(1/0.9) \approx 152.98$，所以$n = 153$。
3. $x^2 = x$给出$0$和$1$。由于$g'(0) = 0$，点0是吸引的；由于$g'(1) = 2$，点1是排斥的。
:::

::: answer chk:num-newton
1. $x_{n+1} = x_n - (x_n^2 - 5)/(2 x_n) = (x_n + 5/x_n)/2$。所以$x_1 = \tfrac94$，$x_2 = \tfrac{161}{72}$。
2. $K \lvert e_3 \rvert \le (K \lvert e_0 \rvert)^8 = 0.2^8$，所以$\lvert e_3 \rvert \le 0.2^8/2 \approx 1.3 \cdot 10^{-6}$。
3. $x_1 = 1 - 2/2 = 0$，且$f'(0) = 0$，所以下一步无定义。没有实根可求。
:::

::: answer chk:num-quadrature
1. 取$h = 1$，得$T_2 = 0/2 + 1 + 8/2 = 5$和$S_2 = \tfrac13 (0 + 4 + 8) = 4$。辛普森法则是精确的，因为它对三次多项式是精确的。
2. 我们需要$h^2 \cdot 2/12 \le 10^{-4}$，也就是$n \ge \sqrt{1/(6 \cdot 10^{-4})} \approx 40.8$，所以$n = 41$。
3. 不。在$[0, \pi]$上$\sin'' = -\sin \le 0$，所以@lem:num-trapezoid-panel中的每个$\int w f''$都至少为0，且$T_n(f) \le \int_0^\pi \sin$。
:::

::: answer chk:num-richardson
1. $(4 \cdot \tfrac{17}{24} - \tfrac34)/3 = \tfrac{25}{36} = S_2$.
2. 取$p = 1$，由@eq:num-richardson得$2 A(h/2) - A(h)$。
3. 取$h = \tfrac12$，得$T_2 - h^2/16 = \tfrac{17}{24} - \tfrac1{64} = \tfrac{133}{192} \approx 0.692708$，误差为$-4.4 \cdot 10^{-4}$，而$T_2$的误差为$1.5 \cdot 10^{-2}$。
:::

## 习题

::: solution exr:num-float-facts
1. $[1024, 2048) = [2^{10}, 2^{11})$，因此间距为$2^{10 - 52} = 2^{-42} \approx 2.3 \cdot 10^{-13}$。
2. $0.375 = 3 \cdot 2^{-3}$是1，包含$m = 3 \cdot 2^{51}$和$e = -54$。数字$0.2$不是，因为它的二进制展开不会终止。$10^{20} = 5^{20} \cdot 2^{20}$，而$5^{20} \approx 9.5 \cdot 10^{13}$位于$2^{46}$和$2^{47}$之间，因此$m = 5^{20} \cdot 2^6$和$e = 14$成立：它是1。$2^{-1050}$不是，因为定义中的最小正数是$2^{-1022}$；该格式将其存储为具有较少位数的较小数值之一。
:::

::: solution exr:num-contraction-check
1. $g'(x) = \tfrac12 - 1/x^2$在$I$上属于$[-\tfrac12, \tfrac14]$。$g$的最小值是$g(\sqrt 2) = \sqrt 2$，最大值是$g(1) = g(2) = \tfrac32$，所以$g(I) \subseteq I$。这是一个压缩映射，收缩因子为$L = \tfrac12$；不动点是$\sqrt 2$。这就是海伦迭代。
2. $g$将$I$映射到$[0, \tfrac19]$中，且$\lvert g' \rvert = 2x \le \tfrac23$。这是一个压缩映射，收缩因子为$L = \tfrac23$，不动点为0。
3. $g$递减，且$g(\tfrac32) = \tfrac53$、$g(2) = \tfrac32$，所以$g(I) \subseteq I$，且$\lvert g'(x) \rvert = 1/x^2 \le \tfrac49$。这是一个压缩映射，收缩因子为$L = \tfrac49$；不动点是$(1 + \sqrt 5)/2 \approx 1.618$。
4. 不是压缩映射。$g$将$I$映射到$[-\tfrac38, \tfrac38]$中，但对$y = 0$和$x = 1/n$，当$n$足够大时$\lvert g(x) - g(0) \rvert / \lvert x \rvert = 1 - 1/n^2$，这超过每个$L < 1$。
:::

::: solution exr:num-trapezoid-hand
1. $T_2 = \tfrac{31}{40} = 0.775$，$T_4 = \tfrac{5323}{6800} \approx 0.782794$和$S_4 = \tfrac{8011}{10200} \approx 0.785392$。
2. 这些误差是$-1.04 \cdot 10^{-2}$、$-2.60 \cdot 10^{-3}$和$-6.0 \cdot 10^{-6}$。对于$T_2$，误差界为$h^2/6 = \tfrac1{24} \approx 4.2 \cdot 10^{-2}$；对于$T_4$，为$\tfrac1{96} \approx 1.0 \cdot 10^{-2}$；对于$S_4$，为$24 h^4/180 \approx 5.2 \cdot 10^{-4}$。
:::

::: solution exr:num-panels
对于$[1, 3]$上的$1/x$，$M_2 = 2$和$M_4 = 24$。梯形公式的误差界为$2 h^2 \cdot 2/12 = h^2/3$，而$h^2/3 \le 10^{-8}$结合$h = 2/n$要求$n^2 \ge 4/(3 \cdot 10^{-8})$，即$n \ge 11548$。辛普森公式的误差界为$2 h^4 \cdot 24/180 = 4h^4/15$，这要求$h \le 0.013916$，即$n \ge 144$。
:::

::: solution exr:num-heron-newton
1. $f'(x) = -1/x^2$，所以$x - (1/x - a)/(-1/x^2) = x + x - a x^2 = x(2 - ax)$。
2. $1 - a x (2 - a x) = 1 - 2ax + a^2 x^2 = (1 - ax)^2$。所以$r_n = 1 - a x_n$满足$r_n = r_0^{2^n}$，它趋于0当且仅当$\lvert r_0 \rvert < 1$，即$0 < x_0 < 2/a$。由于$e_n = -r_n/a$，故$e_{n+1} = -a e_n^2$。
:::

::: solution exr:num-exactness
1. 代入$t \mapsto t - c$保持次数不变，因此取$c = 0$。对于$1$：$\int_{-h}^h 1 = 2h = \tfrac{h}{3}(1 + 4 + 1)$。对于$t$：两边均为0。对于$t^2$：$\int_{-h}^h t^2 = \tfrac{2h^3}{3} = \tfrac{h}{3}(h^2 + 0 + h^2)$。两边关于函数是线性的，因此该公式对所有$q = \alpha + \beta t + \gamma t^2$成立。
2. 对于$t^3$，两边都是0，因为$t^3$是奇函数。对于$t^4$，左边是$\tfrac{2h^5}{5}$，右边是$\tfrac{2h^5}{3}$。
:::

::: solution exr:num-cube-root
1. $x - (x^3 - 2)/(3x^2) = (2x^3 + 2)/(3x^2) = \tfrac13 (2x + 2/x^2)$.
2. $x_1 = \tfrac43$、$x_2 = \tfrac{91}{72}$、$x_3 = \tfrac{1126819}{894348}$，误差分别为$7.3 \cdot 10^{-2}$、$4.0 \cdot 10^{-3}$和$1.2 \cdot 10^{-5}$。下一次迭代的误差为$1.2 \cdot 10^{-10}$。
3. 在$(0, \infty)$上，$f'(x) = 3x^2 > 0$且$f''(x) = 6x > 0$。当$x_0 \ge \sqrt[3]{2}$时，由@prop:num-newton-convex在$[\sqrt[3]{2}, x_0]$上的性质可得收敛。当$0 < x_0 < \sqrt[3]{2}$时，算术—几何平均不等式给出$x_1 = \tfrac13 (x_0 + x_0 + 2/x_0^2) \ge \sqrt[3]{x_0 \cdot x_0 \cdot 2/x_0^2} = \sqrt[3]{2}$，而从$x_1$起适用第一种情形。
:::

::: solution exr:num-richardson-difference
1. 泰勒定理取到五阶余项，给出$f(x \pm h) = f \pm h f' + \tfrac{h^2}{2} f'' \pm \tfrac{h^3}{6} f''' + \tfrac{h^4}{24} f^{(4)} \pm \tfrac{h^5}{120} f^{(5)}(\xi_\pm)$，其中导数值在$x$处取值。在差值中，偶次项相消，得到$D(h) = f'(x) + \tfrac{h^2}{6} f'''(x) + \tfrac{h^4}{240} (f^{(5)}(\xi_+) + f^{(5)}(\xi_-))$。
2. $D(0.1) = -1.0101010$、$D(0.05) = -1.0025063$和$(4 D(0.05) - D(0.1))/3 = -0.9999747$。误差分别为$1.0 \cdot 10^{-2}$、$2.5 \cdot 10^{-3}$和$2.5 \cdot 10^{-5}$。
:::

::: solution exr:num-compute
1. 迭代值为 $2.1$、$2.094568121104185$、$2.094551481698199$、$2.0945514815423265$，第五步无变化：四步可得到所有数字。对 $[2, 3]$进行二分法需51步，直到两端相邻。
2. $T_n$的误差为$-1/(6n^2)$，已有很多位数字，因此需要约41000个子区间。$S_n$需要$n = 28$，误差为$-8.2 \cdot 10^{-11}$。每将$n$加倍一次，误差就缩小为原来的1/64，因为$f'''(0) = f'''(1) = 0$使梯形公式误差中的$h^4$项为0。罗姆伯格方法在第5行达到目标，用到33个$f$的值；项$R(5, 3)$的误差为$2.4 \cdot 10^{-13}$。
:::

::: solution exr:num-simpson-sharp
取$h = 1$，则$S_2 = \tfrac13 (1 + 0 + 1) = \tfrac23$且$\int_{-1}^1 x^4\,dx = \tfrac25$，所以误差是$\tfrac4{15}$。误差界为$(b - a) h^4 M_4/180 = 2 \cdot 24/180 = \tfrac4{15}$。
:::

::: hint exr:num-double-root
对于第1部分，用$f' = (x - p)(2q + (x - p) q')$计算$N(x) = x - f(x)/f'(x)$，并求出$(N(x) - p)/(x - p)$。对于第2部分，同样计算，再乘以因子2。对于第3部分，$f$在$p$附近没有变号，且$\lvert f(x) \rvert \le \eta$对所有满足$(x - p)^2 \lvert q(x) \rvert \le \eta$的$x$成立，这个区间半宽约为$\sqrt{\eta/\lvert q(p) \rvert}$。
:::

::: hint exr:num-midpoint
在一个面板$[c, d]$上，取中点$\bar t$，在$[c, \bar t]$处使用权重$v(t) = (t - c)^2/2$，在$[\bar t, d]$处使用权重$(t - d)^2/2$，并像@lem:num-trapezoid-panel中一样进行两次分部积分。对于第3部分，将左右两边分别用节点和中点处的值表示。
:::

::: hint exr:num-secant
对于第2部分，用差商$f[x, y] = (f(y) - f(x))/(y - x)$和$f[x, y, z] = (f[y, z] - f[x, y])/(z - x)$把该步写成$x_{n+1} - p = (x_n - p)(x_{n-1} - p) \cdot \dfrac{f[x_{n-1}, x_n, p]}{f[x_{n-1}, x_n]}$，并两次使用@thm:mean-value。对于第3部分，尝试$d_n = \alpha^n$。
:::

::: hint exr:num-kantorovich
对于第1部分，$\phi$是一个凸二次函数，满足$\phi(0) = \eta > 0$，并且有一个根，因为$\kappa \le \tfrac12$；将@prop:num-newton-convex用于$[-t^*, 0]$上的$\psi(s) = \phi(-s)$，从$s_0 = 0$出发；对$\psi$使用牛顿法，得到迭代值$-t_n$。对于第2部分，$f(x_{n+1}) = f(x_{n+1}) - f(x_n) - f'(x_n)(x_{n+1} - x_n)$，且$\lvert f'(x_{n+1}) \rvert \ge (1 - \beta\gamma t_{n+1})/\beta$。
:::
