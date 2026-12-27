---
title: 答案与解法
---

## 自我检测

::: answer chk:jul-quadratic
1. 这里 $\alpha = 2$, $\beta = 4$, $\gamma = 1$, 所以 $c = 2 + 2 - 4 = 0$, 而 $h(z) = 2z + 2$给出 $h(p(z)) = 4z^2 + 8z + 4 = h(z)^2$。
2. $R = 3$，则$f(2.5) = 3.25 > R$，而$2 \mapsto 1 \mapsto -2 \mapsto 1$有界。
3. $f(-z) = f(z)$，所以$z$和$-z$的轨道从第一步起就相同。
:::

::: answer chk:jul-examples
1. $z^2$：$z^3 = 1$的根除了$1$之外，即$e^{\pm 2\pi i/3}$。$z^2 - 2$：$z^2 + z - 1$的根，即$(-1 \pm \sqrt5)/2$。
2. $w^2 - 3w + 1 = 0$给出$w = (3 + \sqrt5)/2$；另一个根$(3 - \sqrt5)/2$是它的逆。
3. $f^n(z) = h(w^{2^n})$的模至少为$|w|^{2^n} - |w|^{-2^n}$，它趋近于$\infty$。
:::

::: answer chk:jul-basins
1. $f'(0) = 0$，并且$\lambda = f'(0) f'(-1) = 0$。两者都是超吸引的。
2. 不动点是方程$z^2 - z + c$=0 的根，它们的和为$1$，所以$2z_1 + 2z_2 = 2$。
3. 它的轨道是常值轨道。因此，只有当它本身就在该吸引周期上时，它才趋向这个吸引周期，而这时它自己也会吸引其他点。
:::

::: answer chk:jul-properties
1. 当$c = 0$时，$f^{-1}(0) = \{0\}$。当$c = -1$时，$f^{-1}(0) = \{1, -1\}$，而$1$不在该集合中。
2. 当$d \ge 2$时，$P'(0)$为$0$，而界是$r^{d-1}$。当$d = 1$时，两边都是$1$，所以这个界是最优的。
3. $\beta = \frac12 + \sqrt{9/4} = 2$. 若 $z \in [-2, 2]$，则 $z + 2 \in [0, 4]$ 和 $\pm\sqrt{z + 2} \in [-2, 2]$。
:::

::: answer chk:jul-mandelbrot
1. $c = -2$: $0, -2, 2, 2, \ldots$. $c = i$: $0, i, -1 + i, -i, -1 + i, \ldots$. 两者均有界。
2. 对于$c = 0$，$\lambda = 0$。对于$c = -3/4$，$\lambda^2 - 2\lambda - 3 = 0$给出$\lambda = -1$（或$3$，另一个不动点）。
3. 不是，因为$\frac12 > \frac14$。轨道$\frac12, 0.75, 1.0625, 1.6289, 3.1533$在第$5$步离开$D_2$。
:::

::: answer chk:jul-dichotomy
1. $c = i$在$M$中，所以$K_i$连通。$c = 3i$不在其中，所以$K_{3i}$是 Cantor 集，且$|3i| = 3$在证明的适用范围之内。
2. $V_0$位于开半平面$H$内，$V_1$位于$-H$中。
3. $G_0$的不动点，也就是在$V_0$中$f$的不动点。
:::

## 练习题

::: solution exr:jul-escape-3i
$R = 3$，于是$|f(0)| = |3i| = 3$，它不超过$R$，而$f^2(0) = -9 + 3i$的模为$\sqrt{90} = 9.4868 > 3$。所以$n = 2$，$3i \notin M$。由@thm:jul-dichotomy，$K_{3i} = J_{3i}$是 Cantor 集；又因为$3 \ge 2.7247$，@thm:jul-cantor的证明涵盖它。对于$c = -2.1$，$R = 2.1$，$|f(0)| = 2.1$不超过$R$，且$f^2(0) = 4.41 - 2.1 = 2.31 > 2.1$。所以同样有$n = 2$，$-2.1 \notin M$，$K_{-2.1}$是 Cantor 集。这里$2.1 < 2.368034$，所以@thm:jul-cantor的证明以及@exr:jul-cantor-extend中它的推广都不适用于它，但@thm:jul-dichotomy适用。
:::

::: solution exr:jul-orbit-i
$0 \mapsto i \mapsto -1 + i \mapsto -i \mapsto -1 + i$，因为$(-1 + i)^2 = -2i$且$(-i)^2 = -1$。轨道有界，所以$0 \in K_i$且$i \in M$。不动点$z_\pm = \frac12 \pm \sqrt{\frac14 - i}$的乘子为$2z_\pm = 1 \pm \sqrt{1 - 4i}$。Go 包给出它们的模为$2.885147$和$1.386411$。两者都大于$1$，所以两个不动点都是排斥的，并由@prop:jul-repelling知它们都在$J_i$中。
:::

::: solution exr:jul-fixed-chebyshev
$z^2 - z - 2 = (z - 2)(z + 1)$。乘子为$f'(2) = 4$和$f'(-1) = -2$，两者的模都大于$1$，所以两点都排斥，并由@prop:jul-repelling知它们都在$J_{-2}$中。$2 = 2\cos 0$和$-1 = 2\cos(2\pi/3)$；换成角度，$t \mapsto 2t$把$t = 0$和$t = 2\pi/3$都固定到至多差一个符号。
:::

::: solution exr:jul-conjugacy
1. @prop:jul-normal-form与$\alpha = 1$、$\beta = a$、$\gamma = b$结合，得到$h(z) = z + a/2$和$c = b + a/2 - a^2/4$。
2. $\mu x(1 - x) = -\mu x^2 + \mu x$，所以$\alpha = -\mu$，$\beta = \mu$，$\gamma = 0$，且$c = \mu/2 - \mu^2/4$。于是$h(x) = -\mu x + \mu/2 = \mu(\frac12 - x)$。
3. $\mu$和$2 - \mu$给出相同的$c$。因此$f_\mu$和$f_{2 - \mu}$都与$f_c$共轭，所以彼此共轭；这由$y = \frac12 - \mu(\frac12 - x)/(2 - \mu)$在$\mu \ne 0, 2$时给出。
4. 由$c = 1.6 - 2.56 = -0.96$，且$|c + 1| = 0.04 < 1/4$。因此$f_c$有一个周期为$2$的吸引轨道。由共轭关系，参数为$\mu = 3.2$的逻辑斯蒂映射也有一个吸引轨道，该参数介于$3$和$1 + \sqrt6$之间。
:::

::: solution exr:jul-period-two
1. 两边都等于$z^4 + 2cz^2 - z + c^2 + c$。
2. $c = -1$：$z^2 + z = 0$，即轨道$0, -1$。$c = 0$：$z^2 + z + 1 = 0$，即轨道$e^{2\pi i/3}, e^{4\pi i/3}$。
3. 两个因式的公共根也是它们之差$2z + 1$的根，所以$z = -\frac12$且$c = z - z^2 = -3/4$。在此处第二个因式是$(z + \frac12)^2$，不动点$-\frac12$的乘数是$2 \cdot (-\frac12) = -1$。
4. 对于$c = -2$，第二个因式为$z^2 + z - 1$，其根为$(-1 \pm \sqrt5)/2$，约为$0.618$和$-1.618$。两根都在$[-2, 2]$内，符合@thm:jul-chebyshev的要求。用角度表示，它们分别是$2\cos(2\pi/5)$和$2\cos(4\pi/5)$，在$t \mapsto 2t$下只差一个符号就互换。
:::

::: solution exr:jul-disc-boundary
乘数是$4z_1 z_2 = 4(c + 1) = e^{i\theta}$。实点有$\theta = 0$、$c = -3/4$，此处乘数为$1$，该轨道与不动点$-\frac12$合并；还有$\theta = \pi$、$c = -5/4$，此处乘数为$-1$，轨道的周期加倍到$4$。这两点是逻辑斯蒂族的$\mu = 3$和$\mu = 1 + \sqrt6$。
:::

::: solution exr:jul-real-steps
由@prop:jul-real-line的证明，$x_n \ge n(c - \frac14)$，所以只要$n > 2/(c - \frac14)$，就有$x_n > 2$。对于$c = 0.26$，界是$201$步，而轨道实际需要$30$步。对于$c = \frac14 + 10^{-4}$，界是$20001$步，而实际需要$312$步。该界按$1/\varepsilon$增长，实际步数按$\pi/\sqrt\varepsilon$增长。大部分时间花在$x = \frac12$附近，那里的步数接近$c - \frac14$。
:::

::: solution exr:jul-cardioid-third
取$\lambda = e^{2\pi i/3}$，则$c = \lambda/2 - \lambda^2/4 = -\frac18 + \frac{3\sqrt3}{8} i = -0.1250 + 0.6495 i$。兔子位于该点上方，在$M$中在那里附着于心形线的部分内（@fig:jul-mandelbrot）。它的不动点$\alpha$已失去稳定性，但其乘数的转角是$0.333176$圈，接近$\frac13$。这与$K_c$在$\alpha$处相接的三部分相符，这三部分被$f$置换。
:::

::: solution exr:jul-misiurewicz
由@exr:jul-orbit-i，$0$的轨道在第$2$步到达$-1 + i$，然后与$-i$交替。这个循环的乘数是$4(-1 + i)(-i) = 4(1 + i)$，模为$4\sqrt2 = 5.657$，所以该循环是排斥的。如果$f_i$有吸引循环，那么由@rem:jul-one-cycle，$0$的轨道会趋向它。但$0$的轨道停留在排斥循环上。
:::

::: solution exr:jul-escape-sharp
1. 设$\varphi(s) = s^2 - s - |c|$，它在$s > r_0$时为正且递增。若$|z| > r_0$，则$|f(z)| - |z| \ge |z|^2 - |c| - |z| = \varphi(|z|) > 0$。由归纳法，模长每一步至少增加$\varphi(|z|)$，所以它们趋于$\infty$。
2. 若$|c| \le 2$，则$r_0 \le \frac12 + \frac32 = 2$，等号仅在$|c| = 2$时成立。若$|c| > 2$，则$r_0 < |c|$等价于$\frac14 + |c| < (|c| - \frac12)^2$，即$|c| > 2$。
3. 对于$c = -|c|$，点$r_0$是一个实固定点，因为$r_0^2 - r_0 = |c|$，所以$r_0 \in K_c$。
4. 对于$c = i$，$r_0 = \frac12 + \sqrt{5/4} = (1 + \sqrt5)/2$，约为$1.618$，远在$R = 2$之内。
:::

::: solution exr:jul-chebyshev-cycles
由$z = 2\cos t$与$t \in [0, \pi]$可知，$f^n(z) = z$等价于$2^n t \equiv \pm t \pmod{2\pi}$，因此$t = 2\pi k/(2^n - 1)$或$t = 2\pi k/(2^n + 1)$。在$[0, \pi]$中，第一类值有$2^{n-1}$个，第二类值有$2^{n-1} + 1$个，且仅有$t = 0$个属于两类皆有。因此共有$2^n$个点，均为$f^n(z) - z$的根，该多项式次数为$2^n$。对$f^n(2\cos t) = 2\cos(2^n t)$求导得$(f^n)'(z) = 2^n \sin(2^n t)/\sin t = \pm 2^n$，当$\sin t \ne 0$时成立。点$z = -2$不是周期点，而在$z = 2$处导数为$4^n$。因此每个周期都排斥，角度$2\pi k/(2^n - 1)$在$[0, \pi]$中稠密。
:::

::: solution exr:jul-circle-two
设$|c| = 2$，则$R = 2$。于是$|f^2(0)| = |c|\,|c + 1| = 2|c + 1|$，且$|c + 1| \ge |c| - 1 = 1$，等号仅在$c$是负实数、即$c = -2$时成立。对于$c \ne -2$，$|f^2(0)| > 2$，由@thm:jul-mandelbrot-disc得$c \notin M$。对于$c = -2$，轨道$0, -2, 2, 2, \ldots$有界。
:::

::: solution exr:jul-cantor-extend
满足$r^2 - r \ge |c|$的最小$r$是$r_* = \frac12 + \sqrt{\frac14 + |c|}$。条件$r_* < |c| - \frac14$即$\frac14 + |c| < (|c| - \frac34)^2$，也就是$|c|^2 - \frac52 |c| + \frac{5}{16} > 0$，这对$|c| > (5 + 2\sqrt5)/4$成立。取$[r_*, |c| - \frac14)$中的任意$r$。证明的第1步只用了$r^2 - r \ge |c|$，第2步只用了$r < |c|$，第4步给出$\kappa = 1/(2\sqrt{|c| - r}) < 1$，所以第5至第7步成立。对于$|c| = 2.5$，$r_* = 2.1583$，而$r = 2.2$给出$r^2 - r = 2.64 \ge 2.5$和$\kappa = 1/(2\sqrt{0.3}) = 0.9129$。
:::

::: solution exr:jul-area-compute
Go 语言包提供了：

| $h$ | $n_{\max} = 100$ | $10^3$ | $10^4$ | 边界在 $10^4$ |
|---|---|---|---|---|
| $0.01$ | $1.54580$ | $1.51120$ | $1.50660$ | $0.17820$ |
| $0.005$ | $1.54630$ | $1.51130$ | $1.50790$ | $0.11005$ |
| $0.0025$ | $1.54670$ | $1.51032$ | $1.50683$ | $0.06506$ |

通过$n_{\max}$步测试的细胞可能在更多步骤中失败，如@pit:jul-slow所示，因此计数会下降。边界项表示被$\partial M$切割的细胞，其取决于$h$，而非$n_{\max}$。若它与$h$成正比，则$h = 0.0025 \cdot 0.065^{-1} \cdot 0.01 = 0.00038$即可成立。测得的比率$0.62$和$0.59$每经过一次$h$的减半都大于$\frac12$，因此需要更小的$h$。
:::

::: solution exr:jul-two-methods-compute
逃逸时间会覆盖网格的每一个边界单元，因为它检测每个单元，但无法区分靠近$J_c$的单元和包含其中一点的单元。逆迭代把每个点都（在舍入误差范围内）精确放到$J_c$上，但它所占的边界单元比例随点数的增加而增长缓慢，正如@fig:jul-inverse的程序所检验的那样。对于$c = -1$和哪个点最后到达的兔子，它都会到达$K_c$各部分相交的狭窄处：两个或三个部分相接触的不动点$\alpha$，以及它的原像。对$c = -1$而言，这就是$\alpha = (1 - \sqrt5)/2$。
:::

::: solution exr:jul-lean
```lean
import Mathlib.Analysis.Complex.Norm
import Mathlib.Dynamics.FixedPoints.Basic

open Function

/-- The map `z ↦ z ^ 2 - 2` on `ℂ`. -/
def g (z : ℂ) : ℂ := z ^ 2 - 2

theorem fixed_two : IsFixedPt g 2 := by
  unfold IsFixedPt g
  norm_num

theorem orbit_bounded (n : ℕ) : ‖g^[n] 0‖ ≤ 2 := by
  rcases n with _ | _ | n
  · simp
  · show ‖g 0‖ ≤ 2
    norm_num [g]
  · show ‖g^[n + 2] 0‖ ≤ 2
    rw [iterate_add_apply]
    have h2 : g^[2] 0 = 2 := by
      show g (g 0) = 2
      norm_num [g]
    have h3 : g^[n] 2 = 2 := fixed_two.iterate n
    rw [h2, h3]
    norm_num
```
轨道为$0, -2, 2, 2, \ldots$。两步之后它到达不动点，`IsFixedPt.iterate`使它保持在那里。文件用本书的 Mathlib 进行验证。
:::

::: solution exr:jul-dense-cycles
1. $h_n(z) = 0$表示$f^n(z) = g_1(z)$，且$h_n(z) = 1$表示$f^n(z) = g_2(z)$。
2. $h_n$在$U$上是全纯的，并且省略了$0$和$1$，因此构成一个正规族。由于$f^n = g_1 + (g_2 - g_1) h_n$与$g_2 - g_1$永不$0$，$f^n$的一个子列在局部一致收敛，收敛到一个函数或到$\infty$。所以$U \subseteq F_c$，这与$U \cap J_c \ne \emptyset$和@prop:jul-fatou矛盾。
3. 所以对某些$z \in U$和$n \ge 1$，有$f^n(z) = g_i(z)$，于是$f^{n+1}(z) = f(g_i(z)) = z$。每个与$J_c$相交的开集都含有一个更小的圆盘，它与$J_c$相交且避开$c$，因为$J_c$没有孤立点（事实1）。所以周期点可以任意接近$J_c$的每一点。只有有限多个循环不排斥：吸引的循环由@rem:jul-one-cycle可知是有限的，中性的循环则可由法图（Fatou）进一步的论证说明 [@milnor2006]。所以排斥循环也是稠密的。
:::

::: solution exr:jul-full
1. 记$P(c_0 + u) = \sum_k a_k u^k$。如@lem:jul-coefficient的证明，$P(c_0 + re^{it})$对$t$的平均值是$a_0 = P(c_0)$，而$|P(c_0 + re^{it})|^2$的平均值是$\sum_k |a_k|^2 r^{2k}$。如果$|P|$在$\overline{W}$上的最大值$m$取在$c_0 \in W$，那么对小的$r$有$\sum_k |a_k|^2 r^{2k} \le m^2 = |a_0|^2$，所以对$k \ge 1$有$a_k = 0$。于是$P$是常数，它在$\partial W$上也取值$m$。
2. $W$是开集，因为$M$是闭集，且$\partial W \subseteq M$。在$M$上，由@thm:jul-mandelbrot-disc，$|P_n| \le 2$，所以对所有$n$，$|P_n| \le 2$在$W$上成立。由同一定理也有$W \subseteq M$。这与$W \cap M = \emptyset$矛盾。
:::
