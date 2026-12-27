---
title: 答案与解法
---

## 自我检测

::: answer chk:anex-opening
1. 这些项$i, -1, -i, 1$循环重复，每四项之和为0。当$N = 100$时，和为0。当$N = 102$时，和为$i - 1$，大小为$\sqrt2$。
2. 不对。$|S(\alpha)|^2$的平均值至少为$N \ge 2$，所以存在$\alpha$，使得$|S(\alpha)|^2 \ge 2$。
:::

::: answer chk:anex-slow
1. 这个上界是 $\min(1000, \frac{1}{0.02}) = 50$。
2. 它给出$\cot \frac{\pi\lambda}{2}$，当$\lambda$较小时，约为$\frac{2}{\pi\lambda} = \frac{0.64}{\lambda}$。几何和给出$\frac{0.5}{\lambda}$，后者要好$\frac4\pi$倍。
:::

::: answer chk:anex-weyl
1. 括号里的量约为$\frac{3}{985}$，所以上界是$985 \cdot \sqrt{\frac{3}{985}} = \sqrt{3 \cdot 985} = 54.4$。
2. 当$q$较小时（直到$N$的一个小幂次），以及当$q$接近$N^k$或更大时。
:::

::: answer chk:anex-van-der-corput
1. 这里$f'' = \lambda = 0.01$，且$R = 1$。上界是$3 \cdot 1000 \cdot 0.1 + \frac{6}{0.1} = 360$。
2. 这些差函数的导数大小$h\lambda$，$h$最大到$H$。我们对所有这些$h$使用该上界，且$h\lambda$不必很小。
:::

::: answer chk:anex-uses
1. 当$N$的大小为$t^{2/3}$时。于是$t^{1/2} N^{-1/2} = t^{1/6}$，同时$N^{1/2} t^{-1/6} = t^{1/6}$。
2. 这里$u = 5.5$，所以$k = 7$。该引理省下$N^{2^{-7.5}} = N^{0.0055}$。
:::

::: answer chk:anex-vaughan
1. 第一项是0。第二项是$\log 6 - \log 3 = \log 2$，由$d = 1$和$d = 2$得到。第三项是$-\Lambda(2) \mu(1) = -\log 2$。第四项是0，因为没有$mk = 6$同时满足$m > 2$和$k > 2$。总和是$0 = \Lambda(6)$。
2. 当$M = \sqrt N$时，$M + \frac NM$最小。
:::

::: answer chk:anex-primes
1. 并无新意：该上界为$O(N \log^4 N)$，其比平凡上界更差。
2. 第三步，因为@lem:anex-small-q用到@thm:ansg-siegel-walfisz。
:::

::: answer chk:anex-complete
1. 1、2、3、4 模5的逆分别是1、3、2、4。所以和为$e(\frac25) + 1 + 1 + e(\frac85) = 2 + 2 \cos \frac{4\pi}{5} = 0.382$。
2. 这正是$e(\frac{n^2 + hn}{q})$的和。配方后，它等于一个二次高斯和乘以一个模长为1的因子。所以它的大小是$\sqrt q$。
:::

::: answer chk:anex-computing
1. 误差至多为$10^{16} \cdot 2^{-64} = 5.4 \cdot 10^{-4}$。这对相位的三位数字足够。要更多位数，需要128位的乘积。
2. 四个部分必须对所有选择的$U$和$V$相加得到直和。在每一个单独的$n$处，各部分之和必须等于$\Lambda(n)$。
:::

## 练习题

::: solution exr:anex-root-of-unity
@lem:anex-geometric证明中的公式给出$|\frac{e(N/q) - 1}{e(1/q) - 1}| = \frac{|\sin(\pi N/q)|}{\sin(\pi/q)}$。它等于0当且仅当$q \mid N$。当$q$为偶数时，最大值为$\frac{1}{\sin(\pi/q)}$，在$N = \frac q2$时达到。所以当$q = 2$时，达到引理的上界。
:::

::: solution exr:anex-distance-period
数列$an$取遍模$q$的所有剩余类，所以和为$\sum_{r \bmod q} \lVert \frac rq \rVert$。当$q$为奇数时，取$m = \frac{q - 1}{2}$。此时和为$2 \sum_{r \le m} \frac rq = \frac{m(m + 1)}{q} = \frac{q^2 - 1}{4q}$。当$q$为偶数时，剩余类$\frac q2$贡献$\frac12$，其余类贡献$\frac{1}{q} (\frac q2 - 1) \frac q2 = \frac q4 - \frac12$。
:::

::: solution exr:anex-real
代换$x \to -x$把$\bar x$映射到$-\bar x$。它重排各项，并把和变成其复共轭。代换$x \to \bar x$交换$a$和$b$。
:::

::: solution exr:anex-near-half
这里$\lVert f'(x) \rVert \ge \frac14$。由@thm:anex-kusmin-landau，上界为$\cot \frac\pi8 = 1 + \sqrt2$。当$f' = \frac12$时，各项每步变号，和的大小为0或1。
:::

::: solution exr:anex-weyl-two
和@lem:anex-differencing的证明一样，$|S|^2 = \sum_{|h| < N} S_h$，且$S_h$是$e(2hn\alpha)$的若干项之和，至多差一个常数因子。所以$|S|^2 \le N + 2 \sum_{h < N} \min(N, \frac{1}{2 \lVert 2h\alpha \rVert})$。这些数$m = 2h$互不相同，且至多为$2N$。对@lem:anex-sum-minima(a)取$M = 2N$，便得结论。
$$ |S|^2 \le N + 2 \Big( \frac{2N}{q} + 1 \Big) (3N + q \log 8q) = \frac{12 N^2}{q} + 7N + (4N + 2q) \log 8q . $$
因为$\log 8q > 2$，所以$7N \le 4N \log 8q$，命题得证。
:::

::: solution exr:anex-squares-rate
1. 如同上一解法，$|S_k|^2 \le N + 2 \sum_{h < N} \min(N, \frac{1}{2 \lVert 2hk\alpha \rVert})$。将$k \le H$相加，并代入$m = 2hk \le 2HN$。每个$m$最多来自$\tau(m) = O_\varepsilon((HN)^\varepsilon)$对$(h, k)$。由@lem:anex-sum-minima(a)可知，对$m$的和至多为$(\frac{2HN}{q} + 1)(3N + q \log 8q)$。这等于$O_\varepsilon(q^\varepsilon (\frac{HN^2}{q} + HN + q))$。
2. $\sqrt2$的渐近分数分母为$1, 2, 5, 12, \dots$，且每一项都小于前一项的三倍。因此存在一个满足$N \le q \le 3N$的分母。由第1部分及柯西-施瓦茨不等式可知，对每个$H \ge 1$都有$\sum_{k \le H} |S_k| = O_\varepsilon((HN)^\varepsilon H \sqrt N)$。

对于$0 \le c < d \le 1$，$c \le \{x\} < d$的指示函数是$d - c + b(x - d) - b(x - c)$。检查$[0, 1)$的三个部分。对$n^2 \sqrt2 - d$和$n^2 \sqrt2 - c$这两个数应用@eq:anex-sawtooth-sum，取$K = N$。平移不改变$|S_k|$。因此误差至多为$2 + 2 \sum_k \min(\frac1k, \frac{N}{k^2}) |S_k|$。块$H < k \le 2H$给出$O_\varepsilon((HN)^\varepsilon \sqrt N \min(1, \frac NH))$。对$H = 1, 2, 4, \dots$求和。结果是$O_\varepsilon(N^{1/2 + 3\varepsilon})$。
:::

::: solution exr:anex-heilbronn
这个界与$\alpha$无关。有理数$\alpha$是无理数的极限，所以不妨设$\alpha$是无理数。取$\varepsilon < \frac12$，取充分大的$N$，并令$K = \lfloor N^{1/2 - \varepsilon} \rfloor$和$Q = \lfloor N^{3/2} \rfloor$。由@prop:cfr-dirichlet可知，存在最简分数$\frac aq$，满足$q \le Q$和$|\alpha - \frac aq| < \frac{1}{qQ}$。

*情形$q \le N$。* 取$n = q$。则$\lVert q^2\alpha \rVert \le q^2 |\alpha - \frac aq| < \frac qQ \le 2 N^{-1/2}$。

*情形$q > N$。* 假设对所有$n \le N$都有$\lVert n^2\alpha \rVert \ge \frac1K$。函数$\max(0, 1 - K \lVert x \rVert)$的平均值为$\frac1K$，且当$k \neq 0$时，它的傅里叶系数介于 0 和$\min(\frac1K, \frac{K}{k^2})$之间。它在所有$n^2\alpha$处的值为 0。对$n$求和：
$$ \frac NK \le 2 \sum_{k \ge 1} \min\Big( \frac1K, \frac{K}{k^2} \Big) |S_k| . $$
由@exr:anex-squares-rate取$N < q \le N^{3/2}$可得，对每个$\eta > 0$有$\sum_{k \le H} |S_k| = O_\eta((HN)^\eta (H \sqrt N + \sqrt H \, N^{3/4}))$。将关于$k$的求和分成若干块。右边为$O_\eta(N^{3\eta} (\sqrt N + K^{-1/2} N^{3/4})) = O_\eta(N^{1/2 + \varepsilon/2 + 3\eta})$。但$\frac NK \ge N^{1/2 + \varepsilon}$。对$\eta = \frac{\varepsilon}{12}$和充分大的$N$，这是不可能的。
:::

::: solution exr:anex-difference-theorem
设$k \neq 0$为整数，且对所有$n \le N$都有$z_n = e(k x_n)$。由@lem:anex-van-der-corput除以$N^2$得，
$$ \Big|\frac1N \sum_{n \le N} e(k x_n) \Big|^2 \le \frac{N + H - 1}{HN} \Big( 1 + 2 \sum_{h = 1}^{H - 1} \Big|\frac1N \sum_{n \le N - h} e(k(x_{n + h} - x_n)) \Big| \Big) . $$
对固定的$H$和$N \to \infty$，内层平均值由@lem:anex-weyl-criterion趋于 0。因此，对每个$H$，左边的上极限至多为$\frac1H$。故它为 0，同一引理给出结论。
:::

::: solution exr:anex-zeta-block
用@thm:anex-second-derivative取$f(u) = \frac{t}{2\pi} \log u$、$R = 4$和$\lambda = \frac{t}{8\pi N^2}$。这两项是$12 N \sqrt\lambda = \frac{12}{\sqrt{8\pi}} \sqrt t \le 2.4 \sqrt t$和$\frac{6}{\sqrt\lambda} = 6 \sqrt{8\pi} \, \frac{N}{\sqrt t} \le 30.1 \frac{N}{\sqrt t}$。当$N$大于$\sqrt t$的常数倍且$t$充分大时，这比$N$更好。当$N \ge \frac t\pi$时，@ex:anex-log-phase给出$\frac{8N}{t}$，它要小得多。
:::

::: solution exr:anex-mobius-sum
设$q \le N$，因为对$q > N$结论是平凡的。令$\ell = \log 8N$。在@eq:anex-vaughan-mobius中，前两项给出$O(N^{1/3})$。

第三个和的系数为$a_r = \sum_{md = r} \mu(m) \mu(d)$，其中$m \le U$且$d \le V$。因此$|a_r| \le \tau(r)$且$r \le N^{2/3}$。对$r \le D = N^{1/3}$，使用@lem:anex-geometric和柯西-施瓦茨不等式：
$$ \sum_{r \le D} \tau(r) \min\Big( \frac Nr, \frac{1}{2 \lVert r\alpha \rVert} \Big) \le \Big( N \sum_{r \le D} \frac{\tau(r)^2}{r} \Big)^{1/2} \Big( \sum_{r \le D} \min\Big( \frac Nr, \frac{1}{2 \lVert r\alpha \rVert} \Big) \Big)^{1/2} . $$
由于$\tau(r)^2 \le \tau_4(r)$，第一个和至多为$(1 + \log D)^4$。由@lem:anex-sum-minima(b)可知，乘积为$O((\frac{N}{\sqrt q} + N^{2/3} + \sqrt{Nq}) \ell^{5/2})$。

其中$N^{1/3} < r \le N^{2/3}$的项是二类和，系数为$a_r$和 1。第四个和也是二类和，其中$N^{1/3} \le M \le 2N^{2/3}$，其系数至多为 1 和$\tau(k)$。两种情形下，一个块的平方和的乘积为$O(N \ell^3)$。由@lem:anex-type-two知，一个块为$O((\frac{N}{\sqrt q} + N^{5/6} + \sqrt{Nq}) \ell^2)$。共有$O(\ell)$个块。
:::

::: solution exr:anex-last-digit
当$p$的末位数字为 3 时，数$\frac{1}{10} \sum_{j = 0}^9 e(\frac{j(p - 3)}{10})$等于 1；否则为 0。因此当$h \neq 0$时，
$$ \sum_{\substack{p \le N \\ p \equiv 3 \bmod 10}} e(hp\alpha) = \frac{1}{10} \sum_{j = 0}^9 e(-\tfrac{3j}{10}) \sum_{p \le N} e\Big( p \Big( h\alpha + \frac{j}{10} \Big) \Big) . $$
每个数$h\alpha + \frac{j}{10}$都是无理数。由@thm:anex-alpha-p的证明，每个内层和都是$o(\frac{N}{\log N})$。由@thm:ansg-siegel-walfisz取$q = 10$可知，不超过$N$的这样的素数约有$\frac{N}{4 \log N}$个。因此平均值趋于 0，@lem:anex-weyl-criterion适用。
:::

::: solution exr:anex-small-inverses
每个$n \le N$对应一个类$\bar n$，我们计数满足$\bar n \in \{1, \dots, M\}$的$n$，按模$p$计。这个指示函数等于$\frac1p \sum_{h \bmod p} c_h \, e(\frac{h \bar n}{p})$，其中$c_h = \sum_{m \le M} e(-\frac{hm}{p})$。因此$c_0 = M$，且对$1 \le |h| < \frac p2$有$|c_h| \le \frac{p}{2|h|}$。类$h = 0$给出$\frac{MN}{p}$。由@ex:anex-inverses可知，其他每个类至多给出$\frac{1}{2|h|} \cdot O(p^{3/4} \log p)$。对$h$求和。

同样的证明对$mn \equiv b \pmod p$且$p \nmid b$的情形成立。因此当$M = N$大于$p^{7/8} \log p$的常数倍时，每个这样的类都包含两个不超过$N$的数的乘积。
:::

::: solution exr:anex-zeta-one
设$L = \log t$，$v = \log L$，且取充分大的$t$。由@lem:anzf-approximation取$x = t$可知$\zeta(1 + it) = \sum_{n \le t} n^{-1 - it} + O(1)$。含$n \le 2 t^{1/v}$的项至多给出$\frac Lv + O(1)$。其余的$n$位于$O(L)$个块中，其中$N = t^{1/u}$和$1 \le u \le v$。由分部求和及@lem:anex-dyadic-power可知，每个块至多为$52 N^{-2^{-u - 2}} = 52 \exp(-\frac Lu 2^{-u - 2})$。这里$2^{-u} \ge e^{-0.7 v} = L^{-0.7}$。因此该块至多为$52 \exp(-\frac{L^{0.3}}{4v})$，全部块合起来为$O(1)$。
:::

::: solution exr:anex-piltz
设$M = \lfloor x^{2/5} \rfloor$，$y = \frac xM$，于是$y$的大小为$x^{3/5}$。对所有$u \ge 1$设$T(u) = \sum_{n \le u} \tau(n) = u (\log u + 2\gamma - 1) + O(u^{1/3} \log 2u)$。计数满足$mk \le x$的配对$(m, k)$，权为$\tau(k)$。要么$m \le M$，要么$k \le y$，或两者都成立。因此
$$ \sum_{n \le x} \tau_3(n) = \sum_{m \le M} T\Big( \frac xm \Big) + \sum_{k \le y} \tau(k) \Big\lfloor \frac xk \Big\rfloor - M \, T(y) . $$
所有误差都是$O(x^{3/5} \log x)$：

- 在第一个和中，$x^{1/3} \log x \sum_{m \le M} m^{-1/3} = O(x^{1/3} M^{2/3} \log x)$；
- 在第二个和中，若去掉整数部分，至少为$T(y)$；
- 在第三项中为$M y^{1/3} \log x$，它与第一项大小相同。

主要部分是关于$m \le M$对$\frac1m$和$\frac{\log m}{m}$的求和。它们分别是$\log M + \gamma + O(\frac1M)$和$\frac12 \log^2 M + c_1 + O(\frac{\log 2M}{M})$，其中$c_1$为常数。由分部求和得$\sum_{k \le y} \frac{\tau(k)}{k} = \frac{T(y)}{y} + \int_1^y \frac{T(u)}{u^2} du = \frac12 \log^2 y + 2\gamma \log y + c_2 + O(y^{-2/3} \log 2y)$。误差分别乘以$x \log x$、$x$和$x$后，仍是$O(x^{3/5} \log x)$。

设$\ell = \log x$且$\mu = \log M$，于是$\log y = \ell - \mu$。主要部分除以$x$后，分别为$(\ell + 2\gamma - 1)(\mu + \gamma) - \frac12 \mu^2$、$\frac12 (\ell - \mu)^2 + 2\gamma (\ell - \mu)$和$-(\ell - \mu)$，差一个常数因子。所有含$\mu$的项都抵消。因此$P(\ell) = \frac12 \ell^2 + (3\gamma - 1) \ell + c$。
:::

::: solution exr:anex-kloosterman-powers
1. 我们有$r \bar r + q \bar q \equiv 1 \pmod{qr}$，因为它在模$q$和模$r$下均成立。因此对每个整数$u$有$e(\frac{u}{qr}) = e(\frac{\bar r u}{q}) \, e(\frac{\bar q u}{r})$。取$u = ax + b\bar x$。由中国剩余定理，满足$\gcd(x, qr) = 1$的模$qr$的同余类$x$是模$q$和模$r$的此类同余类的配对。因此该和等于乘积。
2. 写作$x = u + p^m s$。这里$u$遍历模$p^m$且满足$p \nmid u$的同余类代表元，而$s$按模$p^m$取值。则$\bar x \equiv \bar u - \bar u^2 p^m s \pmod{p^{2m}}$，这可通过乘以$x$看出。关于$s$的$e(\frac{(a - b \bar u^2) s}{p^m})$之和，当$a u^2 \equiv b \pmod{p^m}$时等于$p^m$，否则为 0。对奇$p$，当$p \nmid ab$时，这个同余式最多有两个解$u$。因此$|S(a, b; q)| \le 2 p^m$。
:::

::: solution exr:anex-exponent-pairs
1. 指数是$\frac{33}{100}$，略低于$\frac13$。
2. 差值$f(n + h) - f(n)$的导数大小约为$\frac{hD}{N}$。因此@eq:anex-difference-step把$|S|^2$界定为$\frac{N^2}{H} + N (\frac{HD}{N})^\kappa N^\lambda$的常数倍。当$H^{\kappa + 1} = N^{1 + \kappa - \lambda} D^{-\kappa}$时，两项相等。由此得到$|S| = O(D^{\frac{\kappa}{2\kappa + 2}} N^{\frac{\kappa + \lambda + 1}{2\kappa + 2}})$。
3. 第二个过程由$(0, 1)$得到$(\frac12, \frac12)$。这是@thm:anex-second-derivative中的第一项。第一个过程接着给出$(\frac16, \frac23)$，即@thm:anex-third-derivative中的第一项。对$\zeta(\frac12 + it)$，我们有$D = \frac tN$，借助函数方程只需$N \le \sqrt t$。当$\lambda \ge \kappa + \frac12$时，指数为$\frac{\kappa + \lambda}{2} - \frac14$。因此$(0, 1)$给出$\frac14$，$(\frac16, \frac23)$给出$\frac16$。更多步骤会得到更小的指数，例如由$(\frac{11}{82}, \frac{57}{82})$得到$\frac{27}{164} = 0.1646$。
:::

::: solution exr:anex-discrepancy
有 78498 个素数，且$78498^{-1/2} = 0.0036$。将数$\{p\alpha\}$排序，满足$y_1 \le \dots \le y_n$。最大差值为$\frac1n + \max_i(\frac in - y_i) - \min_i(\frac in - y_i)$。`examples/T3/exponential/sums.go`中的函数`PrimePoints`和`Discrepancy`对这三个数分别给出 0.0040、0.0025 和 0.0030。因此，素数的倍数分布得和随机点差不多一样均匀。
:::

::: solution exr:anex-lean
在Lean中，数字`1 / 0`是0。因此，我们把第二个上界写成乘积$2 \lVert \alpha \rVert \cdot |S| \le 1$，它对整数$\alpha$也成立。项$e(n\alpha)$是$z = e(\alpha)$的幂。步骤`h1`、`h2`和`h3`分别是公式$|z - 1|$、正弦函数的界以及$|z^N - 1|$的界。

```lean
import Mathlib

open Finset

/-- The geometric sum with the phase `n * α`. The number `|α - round α|` is `‖α‖`. -/
theorem geometric_sum_bound (α : ℝ) (N : ℕ) :
    ‖∑ n ∈ range N, Complex.exp (Complex.I * (2 * Real.pi * α : ℝ)) ^ n‖ ≤ N ∧
    2 * |α - round α| *
      ‖∑ n ∈ range N, Complex.exp (Complex.I * (2 * Real.pi * α : ℝ)) ^ n‖ ≤ 1 := by
  set z := Complex.exp (Complex.I * (2 * Real.pi * α : ℝ)) with hz
  have hz1 : ‖z‖ = 1 := Complex.norm_exp_I_mul_ofReal _
  constructor
  · calc _ ≤ ∑ n ∈ range N, ‖z ^ n‖ := norm_sum_le _ _
      _ = N := by simp [hz1]
  · -- the distance from `z` to 1
    have h1 : ‖z - 1‖ = 2 * |Real.sin (Real.pi * (α - round α))| := by
      rw [hz, Complex.norm_exp_I_mul_ofReal_sub_one, mul_sub, mul_comm Real.pi (round α : ℝ),
        Real.sin_sub_int_mul_pi, abs_mul, abs_neg_one_zpow, one_mul]
      rw [show 2 * Real.pi * α / 2 = Real.pi * α by ring]
      simp
    have h2 : 2 * |α - round α| ≤ |Real.sin (Real.pi * (α - round α))| := by
      have hr : |Real.pi * (α - round α)| ≤ Real.pi / 2 := by
        rw [abs_mul, abs_of_pos Real.pi_pos]
        nlinarith [abs_sub_round α, Real.pi_pos]
      have := Real.mul_abs_le_abs_sin hr
      rwa [abs_mul, abs_of_pos Real.pi_pos, ← mul_assoc,
        div_mul_cancel₀ _ Real.pi_ne_zero] at this
    have h3 : ‖∑ n ∈ range N, z ^ n‖ * ‖z - 1‖ ≤ 2 := by
      rw [← norm_mul, geom_sum_mul]
      calc ‖z ^ N - 1‖ ≤ ‖z ^ N‖ + ‖(1 : ℂ)‖ := norm_sub_le _ _
        _ = 2 := by simp [hz1]; norm_num
    rw [h1] at h3
    nlinarith [norm_nonneg (∑ n ∈ range N, z ^ n)]
```
:::
