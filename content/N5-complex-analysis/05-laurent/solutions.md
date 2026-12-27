---
title: 答案与解法
---

## 自我检测

::: answer chk:laur-annulus
1. $\sum_{n \ge 0} 2^{-n} z^n$的部分在$|z| < 2$时收敛，$\sum_{n \ge 1} 2^{-n} z^{-n}$的部分在$|z| > \frac12$时收敛。因此该级数在$\frac12 < |z| < 2$上收敛，和为$\frac{2}{2 - z} + \frac{1}{2z - 1}$。
2. 取 $\rho = 2$ 代入 @eq:laur-estimate。然后 $M(2) \le 5$，所以 $|c_n| \le 5 \cdot 2^{-n}$。
3. 级数在满足 $|z| > 2$ 的一点收敛，说明非负次幂部分的收敛半径满足 $R > 2$。在 $0$ 附近的点收敛，则说明负次幂部分对应的内半径 $r$ 足够小。因此级数在 $r < |z| < R$ 内收敛，这个圆环包含 $1 < |z| < 2$。
:::

::: answer chk:laur-examples
1. 填入$u = z - 1$。对于$|u| > 1$，$\frac1z = \frac{1}{u} \cdot \frac{1}{1 + 1/u} = \sum_{n \ge 1} (-1)^{n-1} u^{-n}$。因此$f = \frac1u - \frac1z = \sum_{n \ge 2} (-1)^n (z - 1)^{-n}$。
2. $\sin^2 z = z^2 (1 - \frac{z^2}{3} + \frac{2z^4}{45} - \cdots)$，所以 $\frac{1}{\sin^2 z} = \frac{1}{z^2} + \frac13 + \frac{z^2}{15} + \cdots$。
3. 在$z^2 e^{1/z} = \sum_n z^{2 - n}/n!$中，幂$z^{-1}$具有$n = 3$。将积分除以$2\pi i$得到$c_{-1} = \frac16$。
:::

::: answer chk:laur-classification
1. $\frac{1 - \cos z}{z^2} = \frac12 - \frac{z^2}{24} + \cdots$有一个可去奇点，其值为$\frac12$。$\frac{\cos z}{z^3}$有一个极点。$z \sin \frac1z = \sum_k (-1)^k z^{-2k}/(2k + 1)!$有一个本性奇点。
2. $\frac{e^z}{z^2} = \frac{1}{z^2} + \frac1z + \frac12 + \cdots$，所以主部是 $\frac{1}{z^2} + \frac1z$。
3. $|z f(z)| \le |z|^{1/2} \to 0$，因此@thm:laur-riemann-removable的一般形式成立。该扩展在$0$处连续，所以$f$在$0$附近有界。
:::

::: answer chk:laur-poles
1. $z^2 \sin z$在$0$处有阶数为$3$的零点，因此第一个函数在该点有阶数为$3$的极点。在第二个情形中，$e^z - 1$有一个一阶零点，所以@eq:laur-quotient产生一个阶数为$3$的极点。
2. 利用$g(z) = z$和$h(z) = z^4 - 1$，得$c_{-1} = g(i)/h'(i) = i/(4i^3) = -\frac14$。
3. $e^z - 1$的零点是点$2\pi i k$，且该处的导数$e^z = 1$不等于$0$。因此极点是点$2\pi i k$的$k \in \mathbb{Z}$，且它们都是单极点。
:::

::: answer chk:laur-essential
1. 我们需要 $1/z = 2\pi i k$ 与 $k \ne 0$，所以 $z = -i/(2\pi k)$。然后 $|z| < 0.01$ 恰好当且仅当 $|k| \ge 16$。
2. 由@thm:laur-casorati-weierstrass与$w = 0$可知，每个$D'(a, 1/n)$都包含一个点$z_n$，且满足$|f(z_n)| < 1/n$。
3. 该级数$\sin \frac1z = \sum_k (-1)^k z^{-2k - 1}/(2k + 1)!$有无穷多个负次幂。由于$\sin(\frac{\pi}{2} + iy) = \cosh y$，点$z_n = 1/(\frac{\pi}{2} + 2\pi n + i \ln(2 + \sqrt3))$满足$\sin(1/z_n) = 2$和$z_n \to 0$。
:::

::: answer chk:laur-infinity
1. $\frac{z^3 + 1}{z - 2}$在$\infty$处有阶为$2$的极点。$\sin z$在该点处有本性奇点。$e^{1/z}$在该点处有可去奇点，其值为$1$。
2. 放入 $g(w) = f(1/w)$，然后对 $0 < |w| \le 1$ 放入 $|w^3 g(w)| \le 5$，因此 $w^3 g(w)$ 在 $0$ 处有一个可去奇点，而 $g$ 在该点处要么有一个至多为 $3$ 阶的极点，要么是一个可去奇点。由 @thm:laur-entire-polynomial 可知，$f$ 是一个次数至多为 $3$ 的多项式。
3. $\frac{z^3}{z^2 - 1} = z + \frac{z}{z^2 - 1} = z + z^{-1} + z^{-3} + \cdots$ 对应 $|z| > 1$，因此在 $\infty$ 处的主部为 $z$。
:::

::: answer chk:laur-partial-fractions
1. $\frac{z^3}{z^2 - 1} = z + \frac{1/2}{z - 1} + \frac{1/2}{z + 1}$.
2. 在$2$处，系数是$\frac14$。在$0$处，$g(z) = 1/(z - 2)$给出$g(0) = -\frac12$和$g'(0) = -\frac14$。所以$\frac{1}{z^2(z - 2)} = -\frac{1}{2z^2} - \frac{1}{4z} + \frac{1}{4(z - 2)}$。
3. 两边同时乘以 $z$，令 $z \to \infty$。左边当 $n \ge 2$时趋于 $0$，右边趋于 $\frac1n \sum_k \omega^k$。
:::

## 练习题

::: solution exr:laur-annuli
1. 写 $f = \frac{1}{z - 2} - \frac{1}{z - 1}$。在 $|z| < 1$，写 $f(z) = \sum_{n \ge 0} (1 - 2^{-n-1}) z^n$。在 $1 < |z| < 2$，写 $f(z) = -\sum_{n \ge 1} z^{-n} - \sum_{n \ge 0} 2^{-n-1} z^n$。在 $|z| > 2$，写 $\frac{1}{z - 2} = \sum_{n \ge 1} 2^{n-1} z^{-n}$，因此写 $f(z) = \sum_{n \ge 2} (2^{n-1} - 1) z^{-n}$。
2. $\frac{1}{z^2(1 - z)} = \sum_{n \ge 0} z^{n - 2} = z^{-2} + z^{-1} + 1 + z + \cdots$.
:::

::: solution exr:laur-types
1. $\frac{z^2 - 1}{z - 1} = z + 1$在$z \ne 1$处：可去奇点，取值为$2$。$\frac{\sin z}{z^2} = \frac1z - \frac{z}{6} + \cdots$：一阶极点。
2. $z^2 \sin \frac1z = \sum_k (-1)^k z^{1 - 2k}/(2k + 1)!$和$\cos \frac1z = \sum_k (-1)^k z^{-2k}/(2k)!$都有无穷多个负幂：两者都是本质的。
3. 由@eq:laur-bernoulli，$\frac{1}{e^z - 1} = \frac1z \cdot \frac{z}{e^z - 1} = \frac1z - \frac12 + \frac{z}{12} - \cdots$。因此奇点是可去的，其值为$-\frac12$。
:::

::: solution exr:laur-pole-orders
1. $(z^2 + 1)^2 = (z - i)^2 (z + i)^2$ 在 $i$ 处有阶数为 $2$ 的零点，是一个阶数为 $2$ 的极点。在 $0$ 处，$\sin^2 z$ 有阶数为 $2$ 的零点，$z$ 有阶数为 $1$ 的零点，因此 @eq:laur-quotient 产生一个单极点。
2. $z(e^z - 1)$ 在 $0$ 处有阶数为 $2$ 的零点，是一个阶数为 $2$ 的极点。在 $\pi$ 处，$\sin^2 z$ 有阶数为 $2$ 的零点，$z - \pi$ 有阶数为 $1$ 的零点：一个单极点。
:::

::: solution exr:laur-principal-parts
1. $e^z = e \cdot e^{z - 1} = e (1 + (z - 1) + \cdots)$，所以位于$1$的主部为$\frac{e}{(z - 1)^2} + \frac{e}{z - 1}$。
2. $z \sin z = z^2 (1 - \frac{z^2}{6} + \cdots)$，所以 $\frac{1}{z \sin z} = \frac{1}{z^2} + \frac16 + \cdots$。主部是 $\frac{1}{z^2}$。
3. $\cot$具有周期$\pi$，所以$\cot z = \cot(z - k\pi)$，而@eq:laur-cot给出主部$\frac{1}{z - k\pi}$。
:::

::: solution exr:laur-integrals
1. $z^k e^{1/z} = \sum_{n \ge 0} z^{k - n}/n!$，且幂$z^{-1}$具有$n = k + 1$。因此该积分在$k \ge -1$处为$2\pi i/(k + 1)!$，在$k \le -2$处为$0$。
2. 圆$C(0, 2)$位于$|z| > 1$内，其中级数@ex:laur-three-annuli没有幂$z^{-1}$。因此第一个积分是$0$。圆$C(0, 1)$位于$0 < |z| < \pi$内，其中@eq:laur-cot有$c_{-1} = 1$。因此第二个积分是$2\pi i$。
:::

::: solution exr:laur-bessel
1. 对于$z \ne 0$，级数$\sum_j z^j/j!$和$\sum_k z^{-k}/k!$绝对收敛，因此可以任意改变其项的顺序相加。收集含有$j - k = n$的项：$c_n = \sum_{k \ge \max(0, -n)} \frac{1}{(k + n)! \, k!}$。这是$n \ge 0$的所给公式。该函数在$z$被替换为$1/z$时不变，所以$c_{-n} = c_n$等于@prop:laur-uniqueness。
2. 取@eq:laur-coefficients中的$\rho = 1$和$\zeta = e^{it}$：$c_n = \frac{1}{2\pi} \int_0^{2\pi} e^{2 \cos t} e^{-int} \, dt$。代入$t \mapsto 2\pi - t$可知，含有$\sin nt$的部分是$0$，而余弦部分在$[0, 2\pi]$上的积分是其在$[0, \pi]$上积分的两倍。
3. $c_0 = \sum 1/(k!)^2 = 2.279585$ 和 $c_1 = \sum 1/(k! (k + 1)!) = 1.590637$。
:::

::: solution exr:laur-bernoulli-numbers
1. 由$n = 6$：$1 - \frac72 + \frac{21}{6} - \frac{35}{30} + 7B_6 = 0$，得$B_6 = \frac{1}{42}$。由$n = 8$：$1 - \frac92 + 6 - \frac{126}{30} + \frac{84}{42} + 9B_8 = 0$，得$B_8 = -\frac{1}{30}$。
2. 由$c = \cot z$、$2 \cot 2z = (c^2 - 1)/c$可知$\cot z - 2\cot 2z = 1/c = \tan z$。由@eq:laur-cot，
$$ \tan z = \sum_{k \ge 1} \frac{(-4)^k (1 - 4^k) B_{2k}}{(2k)!} z^{2k - 1} = z + \frac{z^3}{3} + \frac{2z^5}{15} + \cdots , $$
对于$0 < |z| < \pi/2$，其中两个级数都收敛。含有$k = 0$的项相互抵消。
3. 半径是 $\pi/2$。函数 $\tan z$在 $|z| < \pi/2$上是全纯的，且在 $\pm \pi/2$附近无界。
:::

::: solution exr:laur-tan-cot
1. $\sin z$的零点是点$k\pi$（@prop:cps-trig-zeros）和$\cos k\pi = \pm 1 \ne 0$。因此它们是单零点，$\cot z$在那里有单极点，而@eq:laur-simple-pole给出$c_{-1} = \cos k\pi / \cos k\pi = 1$。
2. $\cos z$的零点是点$a = \frac{\pi}{2} + k\pi$，其中$\sin a = \pm 1$。因此$c_{-1} = \sin a / (-\sin a) = -1$。
3. 当$h(z) = \sin \pi z$时，$h'(n) = \pi \cos \pi n = (-1)^n \pi$。因此$\pi \cot \pi z$有$c_{-1} = \pi \cos \pi n / h'(n) = 1$，$\pi/\sin \pi z$有$c_{-1} = \pi/h'(n) = (-1)^n$。
:::

::: solution exr:laur-infinity-types
1. $\sin z = \sum (-1)^k z^{2k+1}/(2k + 1)!$有无穷多个正幂：在$\infty$处为本质奇点。对于$|z| > 1$，$\frac{z}{z^2 + 1} = z^{-1} - z^{-3} + \cdots$：在$\infty$处为可去奇点，取值为$0$。$P(1/z)$仅有非正幂：在$P(0)$处为可去奇点。
2. $A(0; 0, \infty)$上的洛朗级数就是$0$处和$\infty$处的级数。在$0$处可去，意味着当$n < 0$时$c_n = 0$；在$\infty$处可去，意味着当$n > 0$时$c_n = 0$。因此$f = c_0$。
3. 在$0$处的极点会留下有限个$n < 0$，并带有$c_n \ne 0$；在$\infty$处的极点会留下有限个$n > 0$。
:::

::: solution exr:laur-laurent-proof
1. 设$|z - a| < \rho < \rho' < R$。函数$\zeta \mapsto f(\zeta)/(\zeta - z)$在环域$A(a; \max(r, |z - a|), R)$上全纯，该环域包含两个圆周，因此由@eq:cint-annulus可知两积分相等。对固定的$\rho$，把$t \in [0, 2\pi]$上的积分写成以$\zeta = a + \rho e^{it}$表示的形式。被积函数关于$(t, z)$连续，关于$z \in D(a, \rho)$全纯，因此由@prop:cif-integral-holomorphic可知$f_1$在$D(a, \rho)$上全纯。这些圆盘覆盖$D(a, R)$。
2. 同样的论证适用于 $|z - a| > \rho$。设 $M = \max_{C(a, \rho)} |f|$。对于 $|z - a| \ge 2\rho$，$|\zeta - z| \ge |z - a|/2$，因此 $|f_2(z)| \le 2\rho M/|z - a| \to 0$。
3. 由@eq:cif-annulus得$f = f_1 + f_2$。若还有$f = g_1 + g_2$，则在环域上成立$f_1 - g_1 = g_2 - f_2$。因此，在$D(a, R)$上等于$f_1 - g_1$、在$|z - a| > r$上等于$g_2 - f_2$的函数良定义，且是整函数。它在$\infty$处趋于$0$，因此有界，由@thm:cif-liouville可知它是常数$0$。
4. @thm:laur-laurent的几何级数证明得到$f_1(z) = \sum_{n \ge 0} c_n (z - a)^n$和$f_2(z) = \sum_{n \ge 1} c_{-n} (z - a)^{-n}$。
:::

::: solution exr:laur-riemann-proof
1. $(h(z) - h(a))/(z - a) = (z - a) f(z) \to 0$，所以$h'(a) = 0$。
2. 函数$h$在$D'(a, r)$上全纯，在$a$处复可微，因此在$D(a, r)$上全纯。由@thm:cif-analytic可知，该级数在$a_0 = h(a) = 0$和$a_1 = h'(a) = 0$处成立，$h(z) = \sum_n a_n (z - a)^n$。因此对$z \ne a$有$f(z) = \sum_{n \ge 2} a_n (z - a)^{n - 2}$，该级数在$D(a, r)$上全纯。
3. $f(z) = 1/(z - a)$有$(z - a) f(z) = 1$，但$a$是极点。
:::

::: solution exr:laur-cw-proof
1. 由@thm:laur-casorati-weierstrass可知，每个$D'(a, 1/n)$都包含一个点$z_n$，且该点满足$|f(z_n) - w| < 1/n$。
2. 由@thm:laur-entire-polynomial可知，$\infty$是$f$的本质奇点，因此$g(u) = f(1/u)$在$0$处也是本质奇点。第一部分给出$u_n \to 0$，其中$g(u_n) \to w$。令$z_n = 1/u_n$。
3. 如果$f^2$在$a$附近有界，那么$f$在$a$附近也有界，且$a$对$f$是可去奇点。如果$|f^2| \to \infty$，则$|f| \to \infty$，且$a$是$f$的极点。所以$f^2$在$a$附近既不有界，也不趋于$\infty$，其奇点是本质奇点。
:::

::: solution exr:laur-rational-proof
1. 在$a_j$附近，由@thm:laur-pole-order得$f = g_j/(z - a_j)^{m_j}$，因此$Qf$在该处有可去奇点，并可延拓为整函数。在$\infty$处，$f$有界，或有某阶$m$的极点，因此当$|z|$很大时$|f(z)| \le C |z|^m$，且$|Q f| \le C' |z|^{m + \deg Q}$。于是$u^{m + \deg Q} (Qf)(1/u)$在$0$附近有界，所以$Qf$在$\infty$处有极点或可去奇点。由@thm:laur-entire-polynomial可知$Qf$是$f = (Qf)/Q$。
2. 写出$f = P/Q$去掉公因式，$p = \deg P$，$q = \deg Q$。在$\mathbb{C}$中，$f$有$p$个零点和$q$个极点，按重数计算，根据代数基本定理（@thm:cif-fta）及@eq:laur-quotient。由$P^*(u) = u^p P(1/u)$和$Q^*(u) = u^q Q(1/u)$可知，多项式在$0$、$f(1/u) = u^{q - p} P^*(u)/Q^*(u)$处非零。因此，在$\infty$处若$q > p$成立，则存在阶数为$q - p$的零点；若$p > q$成立，则存在阶数为$p - q$的极点。总计有$\max(p, q)$个零点和$\max(p, q)$个极点。
3. 对$w \in \mathbb{C}$，$f - w$是有理函数，极点与$f$相同，因此有$\max(p, q)$个零点。在极点处取到的值$\infty$共$\max(p, q)$次。
:::

::: solution exr:laur-little-picard
函数$f - a$与$f$具有相同的有限阶，并且没有零点。根据第11章中的结论，$f - a = e^{p}$对多项式$p$成立。现在$e^{p}$省略了值$b - a \ne 0$，因此$p$省略了值$\operatorname{Log}(b - a)$。根据@thm:cif-fta，非常数的多项式取遍所有值。所以$p$是常数，$f$也是常数。
:::

::: solution exr:laur-largest-annulus
1. 设$\rho_+ = 1/\limsup |c_n|^{1/n}$和$\rho_- = \limsup |c_{-n}|^{1/n}$。该级数在$A(a; r, R)$上收敛，因此$\rho_- \le r < R \le \rho_+$。它的和在$A(a; \rho_-, \rho_+)$上全纯，在$A(a; r, R)$上等于$f$，因此$f$可延拓到$A(a; \rho_-, \rho_+)$。反过来，设$F$把$f$延拓到$A(a; r', R')$。$F$的洛朗级数在$A(a; r, R)$上收敛到$f$，因此由@prop:laur-uniqueness可知它的系数是$c_n$。它在$A(a; r', R')$上收敛，因此$\rho_- \le r'$和$\rho_+ \ge R'$。所以$\rho_- = r^*$和$\rho_+ = R^*$。
2. 由于$1/\rho_2 > \limsup |c_n|^{1/n}$，$|c_n| \le \rho_2^{-n}$对所有$n$在某个$n_0$之后成立。对于$c_{-n}$也成立，条件为$\rho_1^n$。取$C$足够大，以涵盖其余有限个$n$。
3. $1/\sin z$在$0 < |z| < \pi$上全纯，在$0$和$\pm\pi$附近无界。因此$r^* = 0$，$R^* = \pi$，且$\limsup |c_n|^{1/n} = 1/\pi$。
:::

::: solution exr:laur-compute
1. 该程序给出$c_0 = 2.2795853$、$c_{\pm 1} = 1.5906369$、$c_{\pm 2} = 0.6889484$和$c_{\pm 3} = 0.2127400$，这些结果与@exr:laur-bessel在所有打印数字上一致。通过@eq:laur-aliasing可知，误差接近$c_{32} < 10^{-35}$，小于舍入误差。
2. 这些值是$-1.7558$、$-1.2274$和$-1.0356$，而$c_0 = -1$。在$|z| < 1$上，当$n \ge 0$时$c_{-n} = 0$；当$n \ge 2$时$c_n = -1$。因此由@eq:laur-aliasing得$\tilde c_0 = -1 - \sum_{l \ge 1} 0.9^{lN} = -1 - 0.9^N/(1 - 0.9^N)$，这就是计算值。该圆接近位于$1$的极点，所以误差随$N$减小得很慢。
:::

::: solution exr:laur-lean
证明在圆盘上用$2\|z\|$界住$\|\sin z\|$，依据是`Complex.sin_bound`，然后除以$\|z\|$。

```lean
import Mathlib

open Metric Set

example : DifferentiableOn ℂ
    (Function.update (fun z : ℂ => Complex.sin z / z) 0
      ((nhdsWithin (0 : ℂ) {0}ᶜ).limUnder (fun z : ℂ => Complex.sin z / z)))
    (ball (0 : ℂ) 1) := by
  apply Complex.differentiableOn_update_limUnder_of_bddAbove (ball_mem_nhds 0 one_pos)
  · intro z hz
    have hz0 : z ≠ 0 := fun h => hz.2 (by simp [h])
    exact ((Complex.differentiable_sin z).div differentiableAt_id hz0).differentiableWithinAt
  · refine ⟨2, ?_⟩
    rintro _ ⟨z, ⟨hz1, hz0⟩, rfl⟩
    have h1 : ‖z‖ ≤ 1 := le_of_lt (by simpa using hz1)
    have hz0' : z ≠ 0 := fun h => hz0 (by simp [h])
    have hpos : 0 < ‖z‖ := norm_pos_iff.mpr hz0'
    have hb := Complex.sin_bound h1
    have h3 : ‖z - z ^ 3 / 6‖ ≤ ‖z‖ + ‖z‖ ^ 3 / 6 := by
      calc ‖z - z ^ 3 / 6‖ ≤ ‖z‖ + ‖z ^ 3 / 6‖ := norm_sub_le _ _
        _ = ‖z‖ + ‖z‖ ^ 3 / 6 := by simp [norm_pow]
    have h5 : ‖z‖ ^ 5 ≤ ‖z‖ := by
      simpa using pow_le_pow_of_le_one (norm_nonneg z) h1 (by norm_num : 1 ≤ 5)
    have h3' : ‖z‖ ^ 3 ≤ ‖z‖ := by
      simpa using pow_le_pow_of_le_one (norm_nonneg z) h1 (by norm_num : 1 ≤ 3)
    have hs : ‖Complex.sin z‖ ≤ 2 * ‖z‖ := by
      calc ‖Complex.sin z‖ = ‖(Complex.sin z - (z - z ^ 3 / 6)) + (z - z ^ 3 / 6)‖ := by
            rw [sub_add_cancel]
        _ ≤ ‖Complex.sin z - (z - z ^ 3 / 6)‖ + ‖z - z ^ 3 / 6‖ := norm_add_le _ _
        _ ≤ ‖z‖ ^ 5 / 100 + (‖z‖ + ‖z‖ ^ 3 / 6) := add_le_add hb h3
        _ ≤ 2 * ‖z‖ := by linarith
    show ‖Complex.sin z / z‖ ≤ 2
    rw [norm_div, div_le_iff₀ hpos]
    exact hs
```
:::
