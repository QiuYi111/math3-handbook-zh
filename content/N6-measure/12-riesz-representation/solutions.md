---
title: 答案与解法
---

## 自我检测

::: answer chk:rmk-radon
1. $\mu((0, 1]) = 1$，从点$1$出发。开集$U = (0, 2)$包含$(0, 1]$，且$\mu(U) = 1$。
2. 每个集合都是其有限子集的并，而有限子集是紧的；对无限集来说，其有限子集的测度是没有上界的。
3. 在步骤$\mu(U \setminus E) = \mu(U) - \mu(E)$中，若$\mu(E) = \infty$，则此差值无意义。
:::

::: answer chk:rmk-cc
1. 不对，它永远不是$0$，因此其支撑集是$\mathbb{R}$，不具有紧性。
2. 设$f$在$[0, 1]$上取$1$，在$(-\frac12, \frac32)$外取$0$，中间线性。其支撑集是$[-\frac12, \frac32]$。
3. $K \subseteq \{f = 1\} \subseteq \operatorname{supp} f$，以及$\operatorname{supp} f \subseteq U$由$f \prec U$的定义得出。
:::

::: answer chk:rmk-functionals
1. 不能。设$f \ge 0$属于$C_c(\mathbb{R})$，且$f(0) = 0$、$f(1) = 1$成立，则得到$\Lambda f = -1$。
2. $\Lambda 1 = \int_0^1 2x \, dx + \frac12 = \frac32$ 和 $\Lambda g = \int_0^1 2x^2 \, dx + \frac14 = \frac{11}{12}$。
3. 设$\varphi$在$[0, 2]$上取$1$，在$(-\frac12, \frac52)$外取$0$，中间线性。则$\Lambda \varphi = \varphi(0) + \varphi(1) + \varphi(2) = 3$，所以当$\operatorname{supp} f \subseteq [0, 2]$时$|\Lambda f| \le 3 \lVert f \rVert_X$。
:::

::: answer chk:rmk-theorem
1. $\mu((-1, 1)) = 1$：存在函数$f \prec (-1, 1)$，满足$f(0) = 1$。$\mu((0, 1)) = 0$：每个$f \prec (0, 1)$都满足$f(0) = 0$。因此在这些集合上$\mu = \delta_0$。
2. 两者都至多为$1$，且每一点上其中有一个为$0$，因为$\operatorname{supp} g \subseteq U \setminus \operatorname{supp} f$。
3. $K_0 = [-1, 1]$、$K_1 = [-\frac12, \frac12]$和$K_2 = \{0\}$，它们的测度分别为$2$、$1$、$0$。边界值为$\frac12 (1 + 0) = \frac12$和$\frac12 (2 + 1) = \frac32$，而$\Lambda f = 1$介于两者之间。
:::

::: answer chk:rmk-regularity
1. $U$是集合$[\frac1k, 1 - \frac1k]$（对$k \ge 3$）的并。
2. 它赋予紧集 $[0, 1]$ 以测度 $\infty$。
3. 只要$\mu(U \setminus K) > 0$，就有$\lVert \mathbf{1}_{U \setminus K} \rVert_\infty = 1$，所以这个界不会变小。
:::

::: answer chk:rmk-dual
1. $\{|f| \ge \varepsilon\}$是有界闭区间或空集，因此$f \in C_0(\mathbb{R})$。函数$\sin x$不是：$\{|\sin x| \ge \frac12\}$无界。
2. $\mu = 2 \delta_0$ 和 $\lVert \Lambda \rVert = \mu(\mathbb{R}) = 2$。
3. $\delta_0$，因为对每一个连续的 $f$ 都有 $\frac12 (f(-1/n) + f(1/n)) \to f(0)$。
:::

::: answer chk:rmk-haar
1. $\int_1^e dx/x = 1$，以及$3E = [3, 3e]$也有$\int_3^{3e} dx/x = 1$。
2. 是。它是拉东测度（@ex:rmk-radon-examples），并且$\#(k + E) = \#E$。
3. $\mu(E) = \int_E dx/|x|$在$\mathbb{R} \setminus \{0\}$上。
:::

## 练习题

::: solution exr:rmk-which-radon
每一个开集都是$\mathbb{R}$的$\sigma$-紧集，因此由@thm:rmk-regular可知，博雷尔测度正是当且仅当它在紧集上有限时才是拉东测度。（a）是：$\delta_0(K) + m(K) \le 1 + m(K) < \infty$。（b）是：紧集包含有限个整数。（c）否：$\mu([-1, 1]) = 2 \int_0^1 x^{-2} \, dx = \infty$。
:::

::: solution exr:rmk-urysohn-explicit
该函数在$0$上为$x \le -\frac12$，在$x \ge 2$上为$1$，在$[0, 1]$上为$-\frac12 \le x \le 0$。对于$d(x, \mathbb{R} \setminus V) = x + \frac12$、$d(x, K) = -x$，因此$f(x) = 2x + 1$。对于$1 \le x \le 2$、$d(x, \mathbb{R} \setminus V) = 2 - x$、$d(x, K) = x - 1$，因此$f(x) = 2 - x$。所以$0 \le f \le 1$在$f = 1$上为$K$，且$\operatorname{supp} f = [-\frac12, 2]$是紧集，并位于$(-1, 3)$内。
:::

::: solution exr:rmk-not-positive
(a) 正的。 (b) 不是正的：一个在 $(-1, 0)$ 中有支撑的函数 $f \ge 0$ 且在 $f \ne 0$ 上给出负值。 (c) 不是正的：$f(x) = \max(0, 1 - |x|/r)$ 在 $r < 1$ 上给出 $r - 1 < 0$。
:::

::: solution exr:rmk-sum-measure
设 $\nu = \mu_1 + c \mu_2$。它在紧集上有限，且 $\int f \, d\nu = \int f \, d\mu_1 + c \int f \, d\mu_2$，首先对简单函数成立，然后由单调收敛定理对 $f \ge 0$成立，再由线性性对 $f \in C_c(X)$成立。因此 $\nu$表示 $\Lambda_1 + c \Lambda_2$。它在外正则于 $E$：若 $\nu(E) < \infty$且 $c > 0$，取开集 $U_i \supseteq E$满足 $\mu_i(U_i) < \mu_i(E) + \varepsilon$，且 $U = U_1 \cap U_2$。则 $\nu(U) < \nu(E) + (1 + c) \varepsilon$。它在开集 $U$上内正则：紧集 $K_i \subseteq U$满足 $\mu_i(K_i)$且在 $\mu_i(U)$附近，或当 $\mu_i(U) = \infty$较大时，给出紧集 $K_1 \cup K_2$。所以 $\nu$是Radon测度，且其测度为 $\Lambda_1 + c \Lambda_2$，由 @thm:rmk-riesz中的唯一性得出。
:::

::: solution exr:rmk-compact-space
每一个闭集都是$X$，因此$C_c(X)$对所有连续函数成立，其中包括$1$。由$-\lVert f \rVert_X \le f \le \lVert f \rVert_X$可得$|\Lambda f| \le \lVert f \rVert_X \Lambda 1$，且在$f = 1$时取等号。所以$\lVert \Lambda \rVert = \Lambda 1$。最后$\mu(X) = \int 1 \, d\mu = \Lambda 1$。
:::

::: solution exr:rmk-haar-positive-reals
在$f = 0$之外$[a, b] \subseteq (0, \infty)$。Riemann积分的代换$x = e^t$$dx/x = dt$给出
$$ \int_0^\infty f(cx) \, \frac{dx}{x} = \int_{\mathbb{R}} f(c e^t) \, dt = \int_{\mathbb{R}} f(e^{t + \log c}) \, dt = \int_{\mathbb{R}} f(e^u) \, du = \int_0^\infty f(x) \, \frac{dx}{x} , $$
以$u = t + \log c$。勒贝格测度不具有不变性：$m([1, 2]) = 1$，但$m(2 \cdot [1, 2]) = m([2, 4]) = 2$。
:::

::: solution exr:rmk-weak-riemann
设$f$以常数$L$满足利普希茨条件。对于$\nu_n$，每个单元格的误差至多为$\int_{(k-1)/n}^{k/n} L (x - \frac{k-1}{n}) \, dx = \frac{L}{2n^2}$，因此总误差至多为$\frac{L}{2n}$。对于$\rho_n$，到中点的距离在每个单元格内产生$\frac{L}{4n^2}$，总计为$\frac{L}{4n}$。弱极限的结论如同证明@prop:rmk-riemann-sums中的情形。对于$f(x) = x^2$，
$$ \int f \, d\nu_n = \frac{(n - 1)(2n - 1)}{6 n^2} = \frac13 - \frac1{2n} + \frac1{6n^2} , \qquad \int f \, d\rho_n = \frac1{n^3} \sum_{k=1}^{n} \Big( k - \frac12 \Big)^2 = \frac13 - \frac1{12 n^2} . $$
错误是$\frac1{2n} - \frac1{6n^2}$和$\frac1{12 n^2}$。
:::

::: solution exr:rmk-dirac-limit
对于有界连续函数$f$，$\int f \, d\delta_{1/n} = f(1/n) \to f(0)$。若$f \in C_c(\mathbb{R})$，则对大的$n$有$f(n) = 0$。假设$\delta_n$弱收敛于有限的Radon测度$\mu$。则对每一个$f \in C_c(\mathbb{R})$有$\int f \, d\mu = 0$，所以由@thm:rmk-riesz中的唯一性得$\mu = 0$。但$f = 1$给出$\mu(\mathbb{R}) = \lim_n 1 = 1$。
:::

::: solution exr:rmk-cc-dense-l1
由于$m(\mathbb{Q}) = 0$，我们有$f = 0$几乎处处成立于$m$，但$f(0) = 1$适用于$\delta_0$。设$g(x) = \max(0, 1 - |x|/r)$。则$\int |f - g| \, d\mu = |1 - g(0)| + \int |f - g| \, dm = 0 + \int g \, dm = r$。取$r < \varepsilon$。
:::

::: solution exr:rmk-cc-not-dense-linf
假设 $d = \lVert \mathbf{1}_{[0, \infty)} - g \rVert_\infty < \frac12$。集合 $A$中的 $x > 0$满足 $|1 - g(x)| \le d$，在 $(0, \infty)$中是闭集，因为 $g$是连续的，且其在 $(0, \infty)$中的补集是一个零测集，所以 $A$是稠密的。因此 $A = (0, \infty)$，且 $|1 - g(0)| \le d$由连续性得出。同样地，$|g(0)| \le d$成立。于是 $1 \le |1 - g(0)| + |g(0)| \le 2d < 1$，这与事实相矛盾。特别地，这对每一个 $g \in C_c(\mathbb{R})$都成立。
:::

::: solution exr:rmk-dual-signed
$\nu = \delta_0 - \delta_1$，结合$\nu^+ = \delta_0$和$\nu^- = \delta_1$，得$|\nu| = \delta_0 + \delta_1$与$|\nu|(\mathbb{R}) = 2$。此$|\nu|$由@thm:rmk-regular知为Radon测度。由于$|\Lambda f| \le 2 \lVert f \rVert_X$，故$\lVert \Lambda \rVert \le 2$。函数$f(x) = \max(0, 1 - 2|x|) - \max(0, 1 - 2|x - 1|)$具有$\lVert f \rVert_X = 1$和$\Lambda f = 2$。因此$\lVert \Lambda \rVert = 2 = |\nu|(\mathbb{R})$。
:::

::: solution exr:rmk-support
点$x$不在$S$中，当且仅当存在一个开集$U \ni x$满足$\mu(U) = 0$。因此$X \setminus S$是测度为$0$的这些开集的并集$W$，所以它是开集。紧集$K \subseteq W$被有限个测度为$0$的开集覆盖，所以$\mu(K) = 0$。对$W$用内正则性，得到$\mu(W) = 0$。对$\mathbb{R}$上的测度$m$，每个非空开集的测度都为正，所以$S = \mathbb{R}$。对$\delta_x$，有$S = \{x\}$。对$[0, 1]$上的$\mu_n$，有$S = \{\frac1n, \frac2n, \dots, 1\}$。
:::

::: solution exr:rmk-lusin
第一步：设$0 \le f < 1$，其中$f = 0$在紧集$C$外。设$s_0 = 0$和$s_k = \lfloor 2^k f \rfloor / 2^k$。则$s_k - s_{k-1}$仅取值$0$和$2^{-k}$，因此它是$2^{-k} \mathbf{1}_{T_k}$在Borel集$T_k \subseteq C$上，且$f = \sum_k 2^{-k} \mathbf{1}_{T_k}$，因为$0 \le f - s_k < 2^{-k}$。由@thm:rmk-urysohn-lch可知存在一个开集$V \supseteq C$，其闭包为紧集。@prop:rmk-inner-finite与外正则性给出紧集$C_k$和开集$V_k$，满足$C_k \subseteq T_k \subseteq V_k \subseteq V$和$\mu(V_k \setminus C_k) < 2^{-k} \varepsilon$。取$h_k$满足$C_k \prec h_k \prec V_k$，令$g = \sum_k 2^{-k} h_k$。级数一致收敛，所以$g$连续，且$g = 0$在$V$外，故$g \in C_c(X)$。在$V_k \setminus C_k$外有$h_k = \mathbf{1}_{T_k}$。因此$g = f$在$\bigcup_k (V_k \setminus C_k)$外，这是一个测度小于$\varepsilon$的集合。

步骤2. 将$f = 0$置于$A$之外，并用$\mu(A) < \infty$。集合$A \cap \{|f| > M\}$随着$M \to \infty$减少到$\varnothing$，因此其中有一个集合的测度小于$\varepsilon/3$。由@prop:rmk-inner-finite可知，存在一个紧集$C \subseteq A$，满足$\mu(A \setminus C) < \varepsilon/3$。令$f_1 = f \mathbf{1}_{C \cap \{|f| \le M\}}$，它在测度小于$2 \varepsilon/3$的集合外等于$f$。将步骤1应用于$\varepsilon/6$到$f_1^+/(2M)$和$f_1^-/(2M)$，它们取值于$[0, \frac12]$。由此得到$g^+$和$g^-$，且$g = 2M (g^+ - g^-)$在测度小于$\varepsilon/3$的集合外等于$f_1$。
:::

::: solution exr:rmk-weak-cdf
修正 $x$ 和 $h > 0$。设 $g$ 为 $1$ 在 $(-\infty, x]$ 上，$0$ 在 $[x + h, \infty)$ 上且在两者之间线性变化，设 $G(y) = g(y + h)$。两者均有界且连续，且 $G \le \mathbf{1}_{(-\infty, x]} \le g$。所以
$$ F(x - h) \le \int G \, d\mu = \lim_n \int G \, d\mu_n \le \liminf_n F_n(x) \le \limsup_n F_n(x) \le \lim_n \int g \, d\mu_n = \int g \, d\mu \le F(x + h) . $$
设 $h \to 0$。若 $F$在 $x$处连续，两端趋于 $F(x)$。
:::

::: solution exr:rmk-riesz1909
对于$a < t < b$，斜坡$h_{t, n}$的@eq:bv-riesz-ramp随$\mathbf{1}_{[a, t]}$递减至$n \to \infty$，且$0 \le h_{t, n} \le 1$，由于$\mu([a, b]) < \infty$可积，根据控制收敛定理，有$\alpha(t) = \lim_n \Lambda h_{t, n} = \lim_n \int h_{t, n} \, d\mu = \mu([a, t])$。此外，$\alpha(b) = \Lambda 1 = \mu([a, b])$。由于$\alpha(a) = 0$，在$a$处存在一个点质量，表现为在$a$处从右侧的跳跃$\alpha$：$\lim_{t \downarrow a} \alpha(t) = \mu(\{a\})$，由@thm:salg-continuity得证。
:::

::: solution exr:rmk-haar1933
设 $k$ 的平移覆盖 $V_N$ 的平移覆盖 $[0, a]$。它们的并是包含 $[0, a]$ 的开集，因此它包含某个 $\eta > 0$ 的 $[-\eta, a + \eta]$，并且包含 $k/N \ge a + 2\eta > a$。所以 $k \ge \lfloor aN \rfloor + 1$。反之，设 $k = \lfloor aN \rfloor + 1$，于是 $k/N > a$。对小的 $\eta > 0$，由 $-\eta + j (\frac1N - \eta)$、$j = 0, \dots, k - 1$ 的平移相互重叠并覆盖 $(-\eta, k/N - k \eta)$，而后者包含 $[0, a]$。设 $K$ 为互不相交的闭区间 $[a_i, b_i]$、$i = 1, \dots, q$ 的并。当 $1/N$ 小于它们之间的每一个间隙时，$V_N$ 的一个平移至多与其中一个相交。所以 $(K : V_N) = \sum_i (\lfloor (b_i - a_i) N \rfloor + 1)$，并且
$$ \frac{(K : V_N)}{([0, 1] : V_N)} = \frac{\sum_i (\lfloor (b_i - a_i) N \rfloor + 1)}{N + 1} \to \sum_i (b_i - a_i) = m(K) . $$
:::

::: solution exr:rmk-compute
Go程序给出了$0.375$和$2.875$作为$k = 2$的界限，给出了$1.49890137$和$2.50036621$作为$k = 12$的界限。它们分别是$\frac32 (1 - 3h)$和$\frac32 (1 + h) + 1$。帐篷关于$\frac32$对称，因此$\int x \, t_h(x) \, dx = \frac32 \int t_h \, dx$和$t_h(1) = 0$，而$T_h(1) = 1$。界限是$\mu((1, 2)) = \int_1^2 x \, dx = \frac32$和$\mu([1, 2]) = \frac32 + 1 = \frac52$。位于$1$的点质量在$[1, 2]$中，但不在$(1, 2)$中。对于$\Lambda f = f(1)$，每个$h$的界限是$0$和$1$：测度是$\delta_1$。
:::

::: solution exr:rmk-lean
Dirac测度是有限的，因此它在紧集上也是有限的。

```lean
import Mathlib.MeasureTheory.Integral.RieszMarkovKakutani.Real

open MeasureTheory

#check @RealRMK.rieszMeasure
#check @RealRMK.integral_rieszMeasure

example {X : Type*} [TopologicalSpace X] [MeasurableSpace X] (x : X) :
    IsFiniteMeasureOnCompacts (Measure.dirac x) :=
  ⟨fun K _ => measure_lt_top (Measure.dirac x) K⟩
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
