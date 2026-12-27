---
title: 答案与解法
---

## 自我检测

::: answer chk:ri-area
1. $L_5 = \frac{4 \cdot 5 \cdot 9}{6 \cdot 125} = \frac{6}{25} = 0.24$和$U_5 = \frac{5 \cdot 6 \cdot 11}{6 \cdot 125} = \frac{11}{25} = 0.44$。它们的差是$\frac{5}{25} = \frac15$。
2. 函数$1 - x^2$在$[0, 1]$上递减，因此每一段的右端点对应内矩形，左端点对应外矩形。内面积为$\frac1n \sum_{k=1}^{n} \big(1 - (\tfrac kn)^2\big) = 1 - U_n$，外面积为$1 - L_n$。
3. 若$A \ne \tfrac13$，则$|A - \tfrac13| > 0$，由@cor:reals-one-over-n可知存在$n$，使得$\frac1n < |A - \tfrac13|$。这与$|A - \tfrac13| \le \frac1n$矛盾。所以，对所有$n$都不等式成立，这说明$A = \tfrac13$。
:::

::: answer chk:ri-darboux
1. 这个函数递减。在$[0, \tfrac12]$上，$m_1 = 2.5$且$M_1 = 3$；在$[\tfrac12, 2]$上，$m_2 = 1$且$M_2 = 2.5$。所以$L(f, P) = 1.25 + 1.5 = 2.75$且$U(f, P) = 1.5 + 3.75 = 5.25$。
2. 现在这些分段是$[0, \tfrac12]$、$[\tfrac12, 1]$和$[1, 2]$，所以$L = 1.25 + 1 + 1 = 3.25$且$U = 1.5 + 1.25 + 2 = 4.75$。确实有$2.75 \le 3.25 \le 4.75 \le 5.25$。
3. $P \cup Q = \{0, \tfrac13, \tfrac12, 1\}$.
:::

::: answer chk:ri-definition
1. 在每个划分的某一段上，函数在$\mathbb{R}$中没有上确界或没有下确界，所以下和或上和没有定义。定义要求函数有界。
2. 积分在$[L(f, P), U(f, P)]$中，所以$2.37 \le \int_a^b f < 2.38$。
3. 分成$n$等份，$L_n = \frac1n \sum_{k=0}^{n-1} \frac kn = \frac{n - 1}{2n}$和$U_n = \frac{n + 1}{2n}$。间隙为$\frac1n \to 0$，两个和都趋近于$\tfrac12$。所以$\int_0^1 x \, dx = \tfrac12$。
:::

::: answer chk:ri-integrable-classes
1. 函数$\sqrt x$递增，所以上下两和之差是$\frac{(f(4) - f(0))(4 - 0)}{n} = \frac8n$。当$n > 8000$时，这个差小于$10^{-3}$。
2. 对$x, y \in [-1, 1]$，有$|x^3 - y^3| = |x - y| \, |x^2 + xy + y^2| \le 3|x - y|$。证明要求$|f(x) - f(y)| < \varepsilon/(b - a) = 0.1/2 = 0.05$，所以取$\delta = 0.05/3 = \tfrac1{60}$即可。
3. 对$x \in (\tfrac{1}{n + 1}, \tfrac1n]$，有$f(x) = \tfrac1n \le \tfrac{2}{n + 1} < 2x$。所以对$x > 0$有$0 \le f(x) < 2x$；当$x \to 0^+$时$f(x) \to 0 = f(0)$，因此$f$在0处连续。由@thm:monotone-integrable，它是可积的。
:::

::: answer chk:ri-properties
1. $\int_0^1 (x^2 - 2x + 1) \, dx = \tfrac13 - 2 \cdot \tfrac12 + 1 = \tfrac13$.
2. 在$[0, 1]$上，有$x(1 - x) = \tfrac14 - (x - \tfrac12)^2 \le \tfrac14$，所以$0 \le x^2(1 - x)^2 \le \tfrac1{16}$。把常函数$\tfrac1{16}$代入顺序法则，就得到这个界。
3. $\int_2^5 f - \int_3^5 f = \int_2^5 f + \int_5^3 f = \int_2^3 f$.
:::

::: answer chk:ri-mean-value
1. 由@exr:ri-integral-x得$\int_a^b x \, dx = (b^2 - a^2)/2$，所以$\mu = (a + b)/2$，并且$c = (a + b)/2$就是中点。
2. $\int_{-1}^1 x^2 \, dx = \tfrac23$，所以$\mu = \tfrac13$；由$c^2 = \tfrac13$得$c = \pm 1/\sqrt3$。
3. 权函数$g(x) = x$在$[0, 1]$上连续且不小于0，并且$\int_0^1 x \, dx = \tfrac12$。由@prop:ri-weighted-mean-value可得$\int_0^1 x f(x) \, dx = f(c) \cdot \tfrac12$。
:::

::: answer chk:ri-riemann-sums
1. 标记点是$\tfrac14$、$\tfrac34$和$\tfrac32$，宽度分别为$\tfrac12$、$\tfrac12$和1。和式为$\tfrac1{16} \cdot \tfrac12 + \tfrac9{16} \cdot \tfrac12 + \tfrac94 \cdot 1 = \tfrac{41}{16} = 2.5625$。积分为$\tfrac83 \approx 2.667$。
2. 各段宽度为$0.1$、$0.4$、$0.1$和$0.4$，所以细度为$0.4$。加细后的划分$\{0, 0.1, 0.3, 0.5, 0.6, 0.8, 1\}$细度为$0.2$。
3. $\frac{n + k}{n^2} = \frac1n \big( 1 + \frac kn \big)$是$1 + x$在$[0, 1]$上的黎曼和。其极限为$\int_0^1 (1 + x) \, dx = 1 + \tfrac12 = \tfrac32$。
:::

::: answer chk:ri-not-integrable
1. 每一段都含有无理点，所以对每个$P$，$m_k = 0$且$L(f, P) = 0$。有理点稠密，所以$M_k = x_k$，即右端点；并且$U(f, P_n) = \frac1n \sum_{k=1}^{n} \frac kn = \frac{n + 1}{2n}$。对每个$P$，$U(f, P)$都是$x$的上和，且至少为$\tfrac12$。所以$U(f) \ge \tfrac12 > 0 = L(f)$，从而$f$不可积。
2. 用长度为$\varepsilon/2^{n+1}$的开区间覆盖$\tfrac1n$。这些长度之和为$\varepsilon/2 < \varepsilon$。
3. 该函数在每个$\tfrac1n$处和0处不连续，在其他点连续。这个集合可数，所以测度为零，函数可积。
:::

## 练习题

::: solution exr:ri-sums-by-hand
1. 这个函数递增，所以$m_k$和$M_k$是两端点的值。于是$L(f, P) = 1 \cdot \tfrac12 + 2 \cdot \tfrac12 + 3 \cdot 1 = 4.5$且$U(f, P) = 2 \cdot \tfrac12 + 3 \cdot \tfrac12 + 5 \cdot 1 = 7.5$。
2. 分段$[0, \tfrac12]$分成两个宽度为$\tfrac14$的小段。它的下项$0.5$变为$1 \cdot \tfrac14 + 1.5 \cdot \tfrac14 = 0.625$，上项$1$变为$1.5 \cdot \tfrac14 + 2 \cdot \tfrac14 = 0.875$。所以$L = 4.625$且$U = 7.375$：两个和都各自改变了$0.125$。积分值为6。
3. 在四块上，$(m_k, M_k)$是$(\tfrac14, 1)$、$(0, \tfrac14)$、$(0, \tfrac14)$和$(\tfrac14, 1)$，每块的宽度是$\tfrac12$。所以$L = \tfrac12 \cdot \tfrac12 = \tfrac14$和$U = \tfrac12 \cdot \tfrac52 = \tfrac54$。
:::

::: solution exr:ri-integral-x
1. 把$[0, b]$分成$n$等份，增函数$x$满足$L_n = \frac bn \sum_{k=0}^{n-1} \frac{kb}{n} = \frac{b^2 (n - 1)}{2n}$和$U_n = \frac{b^2(n + 1)}{2n}$。间隙$b^2/n$趋于0，两个和都趋于$b^2/2$。对于$x^2$，@ex:ri-squares的和多出因子$b^3$：$L_n = b^3 \frac{(n - 1)(2n - 1)}{6n^2}$和$U_n = b^3 \frac{(n + 1)(2n + 1)}{6n^2}$，间隙为$b^3/n$，极限为$b^3/3$。
2. 在$[-c, 0]$上，函数$x^2$递减，对$n$等份的下和是$\frac cn \sum_{k=0}^{n-1} (\frac{kc}{n})^2$，即函数$x^2$在$[0, c]$上的下和；上和的情形相同。因此积分是$c^3/3$。函数$x$在$[-c, 0]$上递增，满足$L_n = \frac cn \sum_{k=1}^{n} (-\frac{kc}{n}) = -\frac{c^2(n + 1)}{2n}$和$U_n = -\frac{c^2(n - 1)}{2n}$，所以积分是$-c^2/2$。
3. 对每个实数$a$，有$\int_0^a x^2 \, dx = a^3/3$：当$a > 0$时由第1部分得出，当$a = 0$时由约定得出，当$a < 0$时因为$\int_0^a x^2 \, dx = -\int_a^0 x^2 \, dx = -|a|^3/3 = a^3/3$得出。同样地，$\int_0^a x \, dx = a^2/2$。由@eq:ri-additivity-any-order可得$\int_a^b = \int_a^0 + \int_0^b = \int_0^b - \int_0^a$，这就给出了两个公式。
:::

::: solution exr:ri-bounds
1. 在$[0, 1]$上，$1 \le 1 + x^3 \le 2$，因此$1 \le \sqrt{1 + x^3} \le \sqrt2$。函数连续，所以可积，由@eq:ri-integral-bounds得上下界。它递增，所以对$\{0, \tfrac12, 1\}$，下和是$\tfrac12 (1 + \sqrt{9/8}) \approx 1.0303$，上和是$\tfrac12 (\sqrt{9/8} + \sqrt2) \approx 1.2374$。积分在$[1.030, 1.238]$内。
2. 在$[0, 1]$上，$1 \le 1 + x \le 2$，所以$\tfrac12 x^2 \le \frac{x^2}{1 + x} \le x^2$。顺序法则和@ex:ri-x-squared得到$\tfrac16 \le \int_0^1 \frac{x^2}{1 + x} \, dx \le \tfrac13$。
:::

::: solution exr:ri-mean-values
1. $\int_0^3 x^2 \, dx = 9$，所以$\mu = 3$。方程$c^2 = 3$在$[0, 3]$内有一个根，$c = \sqrt3$。
2. $\int_0^2 (2x + 1) \, dx = 4 + 2 = 6$，所以 $\mu = 3$，而 $2c + 1 = 3$给出 $c = 1$。
3. $\int_{-1}^2 x^2 \, dx = \frac{8 + 1}{3} = 3$，所以$\mu = 1$，而$c^2 = 1$给出$c = -1$和$c = 1$，两者都在$[-1, 2]$中。
:::

::: solution exr:ri-change-one-point
设$h = g - f$，它除在点$p_1, \dots, p_m$处外都是0，并设$B$是$|h|$的上界。设$\eta > 0$，并设$P$是一个划分，满足$\operatorname{mesh}(P) < \eta$。每个$p_j$至多在两段中，所以至多$2m$段含有其中一个点。在其余段上$h = 0$，因此$m_k = M_k = 0$。在这至多$2m$段上，$-B \le m_k \le M_k \le B$。因此$U(h, P) \le 2mB\eta$和$L(h, P) \ge -2mB\eta$。由@thm:riemann-criterion，$h$可积，且对每个$\eta > 0$，其积分都在$[-2mB\eta, 2mB\eta]$内，所以积分为0。由线性性，$g = f + h$可积，且$\int g = \int f + 0$。
:::

::: solution exr:ri-step-functions
在段$[x_{k-1}, x_k]$上，函数$s$除至多两个端点外都等于常数$c_k$。由@ex:ri-constant，该常数可积，积分是$c_k (x_k - x_{k-1})$，所以由@exr:ri-change-one-point，$s$在这一段上也可积，积分相同。把可加性（@thm:integral-properties的第2部分）用$n - 1$次，就得到$s$在$[a, b]$上可积，积分等于各段积分之和。
:::

::: solution exr:ri-abs-integral
1. 由@thm:integral-properties的第4部分，函数$|f|$可积。因为$-|f| \le f \le |f|$，由顺序法则和线性性得$-\int |f| \le \int f \le \int |f|$，即$|\int f| \le \int |f|$。
2. $|f| \le B$，所以$\int |f| \le B(b - a)$由顺序法则和@ex:ri-constant得出。结合第一部分。
3. 在每个点处都有$|2D - 1| = 1$，这是常数，可积。如果$2D - 1$可积，那么由线性性，$D = \frac12 \big( (2D - 1) + 1 \big)$也可积，这与@prop:ri-dirichlet矛盾。
:::

::: solution exr:ri-odd-even
1. 由可加性，$f$在$[0, c]$和$[-c, 0]$上都可积。设$S_n$是$f$在$[0, c]$上将$n$等分、以各段右端点$t_k = kc/n$为标记点的黎曼和。$[-c, 0]$的镜像划分以$-kc/n$为分点，以$-t_k$为标记点，每段一个，其黎曼和为$\sum f(-t_k) \frac cn = -S_n$。两个网度都趋于0，所以由@cor:ri-riemann-sequence，$\int_{-c}^0 f = \lim (-S_n) = -\int_0^c f$。由可加性得$\int_{-c}^c f = 0$。
2. 同样地，镜像和是$S_n$，所以$\int_{-c}^0 f = \int_0^c f$，总和是$2 \int_0^c f$。
3. 多项式$x^5 - 3x^3$是奇函数且连续，因此其积分值为0。函数$x^2$是偶函数，所以其积分值为$2 \cdot \tfrac83 = \tfrac{16}{3}$。答案是$\tfrac{16}{3}$。
:::

::: solution exr:ri-sums-compute
1. 当$n = 10$时：$L = 0.2025$和$U = 0.3025$。当$n = 100$时：$L = 0.245025$和$U = 0.255025$。当$n = 1000$时：$L = 0.24950025$和$U = 0.25050025$。
2. $L_n = \frac1n \sum_{k=0}^{n-1} \frac{k^3}{n^3} = \frac{1}{n^4} \Big( \frac{(n - 1)n}{2} \Big)^2 = \frac{(n - 1)^2}{4n^2}$，同样地 $U_n = \frac{(n + 1)^2}{4n^2}$。
3. $U_n - L_n = \frac{(n + 1)^2 - (n - 1)^2}{4n^2} = \frac1n$，且两个和都趋于$\tfrac14$。由@cor:ri-sequence-of-partitions，积分是$\tfrac14$。当$n > 10^6$时，间隙小于$10^{-6}$，所以最小的$n$是$1000001$。
4. 这些中点和是$0.24875$、$0.2499875$和$0.249999875$。用所给公式，中点和是$\frac{1}{n^4} \cdot \frac{n^2(2n^2 - 1)}{8} = \frac14 - \frac{1}{8n^2}$，所以误差是$\frac{1}{8n^2}$。
:::

::: solution exr:ri-positive
1. 如果对某个$x_0$有$f(x_0) > 0$，那么由@prop:ri-positive-integral得$\int_a^b f > 0$。所以处处有$f = 0$。
2. 设 $f(\tfrac12) = 1$，而在其他地方 $f(x) = 0$。由 @exr:ri-change-one-point，$\int_0^1 f = 0$。
3. 取 $g = f$。则 $f^2$连续且至少为 0，满足 $\int f^2 = 0$，所以由第 1 部分得 $f^2 = 0$，且 $f = 0$。
:::

::: solution exr:ri-limits-of-sums
1. $\sum_{k=1}^{n} \frac{k}{n^2} = \frac1n \sum_{k=1}^{n} \frac kn$是$x$在$[0, 1]$上的黎曼和。其极限为$\tfrac12$。
2. $\frac{(n + k)^2}{n^3} = \frac1n \big( 1 + \frac kn \big)^2$是$x^2$在$[1, 2]$上的黎曼和，分为$n$等份，以右端点为标记点。其极限为$\int_1^2 x^2 \, dx = \frac{8 - 1}{3} = \frac73$。
3. $\frac{k(n - k)}{n^3} = \frac1n \cdot \frac kn \big( 1 - \frac kn \big)$是$x - x^2$在$[0, 1]$上的黎曼和。其极限为$\tfrac12 - \tfrac13 = \tfrac16$。
:::

::: solution exr:ri-product
对于一段中的$x, y$，
$$ f(x) g(x) - f(y) g(y) = f(x) \big( g(x) - g(y) \big) + g(y) \big( f(x) - f(y) \big) , $$
所以$|f(x) g(x) - f(y) g(y)| \le B |g(x) - g(y)| + B |f(x) - f(y)|$。由@lem:ri-oscillation，$fg$在每一段上的振幅至多是$B$乘$g$的振幅再加上$B$乘$f$的振幅。乘以$\Delta x_k$再相加：
$$ U(fg, P) - L(fg, P) \le B \big( U(g, P) - L(g, P) \big) + B \big( U(f, P) - L(f, P) \big) . $$
给定$\varepsilon > 0$，取一个公共加细$P$，使两个振幅都小于$\varepsilon/(2B)$，且满足$B > 0$。于是$fg$的振幅小于$\varepsilon$，便可应用@thm:riemann-criterion。
:::

::: solution exr:ri-thomae
一个划分的每一段都含有无理点，在这些点处$T = 0$，所以对每个$P$有$L(T, P) = 0$。设$\varepsilon > 0$。在$[0, 1]$中满足$T(x) \ge \varepsilon/2$的点，是分母$q \le 2/\varepsilon$的分数$p/q$，构成有限集；设$m$为其点的个数。取划分$P$，满足$\operatorname{mesh}(P) < \varepsilon/(8m)$。至多$2m$段含有这些点中的一个，在这些段上$M_k \le 1$；它们的项之和至多为$2m \cdot \varepsilon/(8m) = \varepsilon/4$。在其余段上$M_k \le \varepsilon/2$，这些段上的项之和至多为$\varepsilon/2$。所以$U(T, P) < \varepsilon$。由@thm:riemann-criterion，$T$可积，且对每个$\varepsilon > 0$，其积分都在$[0, \varepsilon)$内，所以积分为0。
:::

::: hint exr:ri-finitely-many-discontinuities
设$|f| \le B$，并假设$f$在$(a, b]$上连续。给定$\varepsilon > 0$，取$\eta$，使$0 < \eta < b - a$且$2B\eta < \varepsilon/2$。函数在$[a + \eta, b]$上连续，所以可积，且$[a + \eta, b]$有一个划分，其振幅小于$\varepsilon/2$。再加上点$a$：段$[a, a + \eta]$至多使振幅增加$2B\eta$。$b$处有间断点时论证相同。一般地，在间断点之间把$[a, b]$切开，使每一段只在端点处有间断点，再用可加性。
:::

::: hint exr:ri-darboux-mesh
第1部分：选取$P_0$，使$U(f, P_0) < U(f) + \varepsilon/2$，并重复@thm:riemann-sums-converge的证明中$U(f, P)$与$U(f, P \cup P_0)$的比较：对$\operatorname{mesh}(P) < \delta$，得到$U(f, P) < U(f, P_0) + 2NB\delta$。第2部分：$P_n$的网度趋于0，所以由第1部分，$U(f, P_n) \to U(f)$且$L(f, P_n) \to L(f)$，振幅趋于$U(f) - L(f)$。
:::

::: solution exr:ri-cauchy-schwarz
1. 由@exr:ri-product，函数$f^2$、$fg$和$g^2$都可积。对每个实数$t$，$(f + tg)^2 \ge 0$，所以
$$ 0 \le \int_a^b (f + tg)^2 = \int_a^b f^2 + 2t \int_a^b fg + t^2 \int_a^b g^2 . $$
如果$\int g^2 > 0$，这个关于$t$的二次多项式没有两个不同的实根，所以其判别式至多为0：$4 (\int fg)^2 - 4 \int f^2 \int g^2 \le 0$。如果$\int g^2 = 0$，则对一切$t$，表达式$\int f^2 + 2t \int fg$都非负，这迫使$\int fg = 0$，不等式成立。
2. 在$[0, 1]$上取$g = 1$，其中$\int_0^1 g^2 = 1$。
:::
