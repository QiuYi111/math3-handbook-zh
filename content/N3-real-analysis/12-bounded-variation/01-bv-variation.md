---
title: 总变差
---

将 $[a, b]$ 分割将函数的图像分成若干部分。在每一部分上，我们记录函数从一端到另一端的位移，并将这些位移相加。越细的分割能观察到更多的运动情况，而所有分割的上确界则衡量了图像的完整上下移动。

## 函数的变差

如同N1（@def:ri-partition）中所述，$[a, b]$的一个分割$P$是一个有限点集$a = x_0 < x_1 < \dots < x_m = b$。对于函数$f \colon [a, b] \to \mathbb{R}$，我们记
$$ V(f, P) = \sum_{i = 1}^{m} |f(x_i) - f(x_{i-1})| . $$ {#eq:bv-variation-sum}

::: definition def:bv-variation (总变差)
$f \colon [a, b] \to \mathbb{R}$的**总变差**为
$$ V_a^b(f) = \sup_P V(f, P) , $$
即对所有$[a, b]$的分割$P$取上确界。它是$[0, \infty]$中的一个数。
:::

::: lean def:bv-variation
:::

若在$x_{i-1}$与$x_i$之间加一个点$y$，则项$|f(x_i) - f(x_{i-1})|$变为$|f(y) - f(x_{i-1})| + |f(x_i) - f(y)|$，由三角不等式可知它至少同样大。因此$P$的一个加细$Q$给出
$$ V(f, Q) \ge V(f, P) . $$ {#eq:bv-refinement}
分割 $\{a, b\}$ 得到 $V_a^b(f) \ge |f(b) - f(a)|$。对于函数 @fig:bv-opening，在四个极值点处的分割得到和 $6.08$，每次细化都保持这个值，因为 $f$ 在极值点之间是单调的。所以 $V_0^3(f) = 6.08$。

::: definition def:bv-bounded-variation (有界变差)
一个函数$f \colon [a, b] \to \mathbb{R}$在$V_a^b(f) < \infty$时具有**有界变差**。我们用$BV[a, b]$表示这类函数的集合。
:::

::: lean def:bv-bounded-variation
:::

有界变差的函数是有界的。对于$x \in [a, b]$，划分$\{a, x, b\}$得到$|f(x) - f(a)| \le V_a^b(f)$，因此$|f(x)| \le |f(a)| + V_a^b(f)$。三角不等式给出$V(f + g, P) \le V(f, P) + V(g, P)$和$V(cf, P) = |c| \, V(f, P)$。所以，有界变差函数的和与倍数仍有有界变差，且$BV[a, b]$构成一个向量空间。乘积在@exr:bv-algebra中讨论。

## 单调函数与利普希茨函数

对增函数，@eq:bv-variation-sum中的各项为$f(x_i) - f(x_{i-1})$，对每个分割，其和逐项相消得$f(b) - f(a)$。所以增函数有$V_a^b(f) = f(b) - f(a)$，减函数有$V_a^b(f) = f(a) - f(b)$。光滑函数也有有界变差。

::: proposition prop:bv-lipschitz (利普希茨函数与光滑函数) {lean="none: this library has only part 1, the bound for a Lipschitz function, not the integral formula of part 2"}
1. 若 $|f(x) - f(y)| \le L |x - y|$ 对所有 $x, y \in [a, b]$ 成立，则 $V_a^b(f) \le L (b - a)$。
2. 若$f$在$[a, b]$上具有连续导数，则
$$ V_a^b(f) = \int_a^b |f'(x)| \, dx . $$ {#eq:bv-variation-integral}
:::

::: proof
1. 对每个分割，$V(f, P) \le \sum L (x_i - x_{i-1}) = L (b - a)$。
2. 由微积分基本定理（@thm:ftc-second），得$|f(x_i) - f(x_{i-1})| = \big| \int_{x_{i-1}}^{x_i} f' \big| \le \int_{x_{i-1}}^{x_i} |f'|$。对$i$求和，得$V(f, P) \le \int_a^b |f'|$。为证反向不等式，由中值定理（@thm:mean-value），存在点$s_i \in (x_{i-1}, x_i)$使$f(x_i) - f(x_{i-1}) = f'(s_i)(x_i - x_{i-1})$。所以$V(f, P) = \sum |f'(s_i)| (x_i - x_{i-1})$至少是对$P$的$|f'|$的下和。对$P$取所有下和的上确界得$\int_a^b |f'|$，所以$V_a^b(f) \ge \int_a^b |f'|$。
:::

例如，$V_0^{2\pi}(\sin) = \int_0^{2\pi} |\cos x| \, dx = 4$。正弦函数上升$1$，下降$2$，再上升$1$。函数$x^2 \sin(1/x)$在$0$处取值为$0$，其导数对$x \ne 0$为$2x \sin(1/x) - \cos(1/x)$，并在$0$处等于$0$。导数在$[0, 1]$上以$3$为界，因此由中值定理，该函数是利普希茨的，常数为$3$，并在$[0, 1]$上有有界变差。因子$x^2$起关键作用。

::: example ex:bv-xsin (无界变差的连续函数)
设 $f(x) = x \sin(1/x)$对于 $0 < x \le 1$，且 $f(0) = 0$。界值 $|f(x)| \le x$使 $f$在 $0$处连续，因此 $f$在 $[0, 1]$上连续。在点 $x_k = 1/((k + \frac12)\pi)$处，正弦值为 $\pm 1$，且 $f(x_k) = (-1)^k x_k$。划分 $0 < x_n < x_{n-1} < \dots < x_1 < 1$给出
$$ V(f, P) \ge \sum_{k = 1}^{n - 1} |f(x_k) - f(x_{k+1})| = \sum_{k = 1}^{n - 1} (x_k + x_{k+1}) \ge \frac{1}{\pi} \sum_{k = 1}^{n - 1} \frac{1}{k + 1} . $$
调和级数发散，所以 $V_0^1(f) = \infty$。@fig:bv-xsin显示了高度 $x_k$，这些高度被相加了两次。
:::

::: figure fig:bv-xsin {fig=n3-bv-xsin width=0.85}
函数$x \sin(1/x)$在$[0, 0.4]$上介于直线$y = \pm x$之间。在点$x_k = 1/((k + \frac12)\pi)$处，它与直线相切。从$x_{k+1}$到$x_k$每一步，函数值变化$x_k + x_{k+1}$，且这些高度按$2/(\pi k)$减小，因此它们的和发散。
:::

## 变差在区间上叠加。

::: proposition prop:bv-additive (变差的可加性)
设 $a < c < b$。则 $V_a^b(f) = V_a^c(f) + V_c^b(f)$，遵循 $\infty$的通常规则。特别地，$f$在 $[a, b]$上具有有界变差，当且仅当它在 $[a, c]$和 $[c, b]$上都具有有界变差。
:::

::: proof
$P_1$是$[a, c]$的划分，$P_2$是$[c, b]$的划分，两者合起来构成$[a, b]$的划分$P$，满足$V(f, P) = V(f, P_1) + V(f, P_2)$。先对$P_1$取上确界，再对$P_2$取上确界，得到$V_a^b(f) \ge V_a^c(f) + V_c^b(f)$。反之，设$P$是$[a, b]$的划分，且$Q = P \cup \{c\}$。由@eq:bv-refinement和$V(f, P) \le V(f, Q)$可知，$Q$可分成$[a, c]$与$[c, b]$的划分。因此$V(f, P) \le V_a^c(f) + V_c^b(f)$，取上确界亦然。
:::

::: lean prop:bv-additive
:::

## 计算变差

定义取所有划分的上确界，而程序只能尝试有限个划分。对于连续函数，使用均匀划分就足够了。

::: proposition prop:bv-mesh-limit (变差作为极限)
设$f$在$[a, b]$上连续。那么当$P$的网眼趋于$0$时，有$V(f, P) \to V_a^b(f)$。特别地，把区间分成$n$等份的均匀分划所对应的和趋于$V_a^b(f)$，无论这个极限是有限还是无限。
:::

::: proof
由@thm:mcont-heine-cantor可知，函数$f$一致连续。设$\omega(\delta)$是$|f(u) - f(v)|$在$|u - v| \le \delta$上的上确界，于是当$\delta \to 0$时，$\omega(\delta) \to 0$。取数$s < V_a^b(f)$及划分$P_0$，满足$V(f, P_0) > s$，且$k$个点在$(a, b)$内。设$P$的网格细度为$\delta$。在$x_{i-1}$与$x_i$之间加入一个点$y$时，和最多增加$|f(y) - f(x_{i-1})| + |f(x_i) - f(y)| \le 2 \omega(\delta)$。因此$V(f, P) \ge V(f, P \cup P_0) - 2 k \, \omega(\delta) \ge V(f, P_0) - 2 k \, \omega(\delta)$；当$\delta$很小时，该值超过$s$。又对每个$P$都有$V(f, P) \le V_a^b(f)$，命题得证。
:::

::: algorithm alg:bv-variation (采样函数的变差)
1. 给定$f$、$a < b$和分段数$n$
2. 设定 $x_i = a + i (b - a)/n$ 为 $i = 0, \dots, n$
3. 设 $V = 0$
4. 对于$i = 1, \dots, n$
5. | 集合 $V = V + |f(x_i) - f(x_{i-1})|$
6. 返回 $V$
:::

兰兰的 Go 程序`stieltjes`遵循该算法。第3至5步为以下几行。

```go file=examples/N3/stieltjes/stieltjes.go region=variation
v := 0.0
prev := f(x[0])
for _, xi := range x[1:] {
    cur := f(xi)
    if cur > prev {
        v += cur - prev
    } else {
        v += prev - cur
    }
    prev = cur
}
```

对于函数@fig:bv-opening，分段数为$n = 16$、$256$、$4096$时，和分别为$5.9968$、$6.0759$、$6.0762$。对于$x \sin(1/x)$在$[0, 1]$上，分段数为$n = 2^8$、$2^{12}$、$2^{16}$、$2^{20}$时，和分别为$2.32$、$3.21$、$4.06$、$4.97$。每次把$n$乘以$16$，和约增长$0.88 = (\log 16)/\pi$，因而按$(\log n)/\pi$增长；@prop:bv-mesh-limit证实它们没有有限极限。

::: check chk:bv-variation
1. 求$V_{-1}^{2}(f)$，其中$f(x) = x^2$。
2. 设$f$在$[0, 1)$上为$0$，在$[1, 2]$上为$1$，并设$g = f$，其中$g(1) = 3$。求$V_0^2(f)$和$V_0^2(g)$。
3. 证明$V_a^b(f) = 0$当且仅当$f$是常数。
:::
