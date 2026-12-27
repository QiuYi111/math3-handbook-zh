---
title: 答案与解法
---

## 自我检测

::: answer chk:radn-signed
1. 集合$P = \mathbb{R} \setminus \{1\}$是正集，因为它的子集取到$1$或$0$。集合$N = \{1\}$是负集。
2. $\nu([2, 3]) = F(3) - F(2) = \frac32 - 1 = \frac12$。它不是正集：$f < 0$在$(2 + x_0, 3]$上，所以这个子集的值是负的。
3. 对于互不相交的$A_1, \dots, A_n$，令 $A_k = \emptyset$（当$k > n$时）。可数可加性和$\nu(\emptyset) = 0$给出$\nu(A_1 \cup \dots \cup A_n) = \sum_{k \le n} \nu(A_k)$。
:::

::: answer chk:radn-hahn
1. $P = \mathbb{R} \setminus \{1\}$和$N = \{1\}$。最大值是$\nu(P) = 1 + \frac12 = \frac32$。
2. 正集$P = [0, x_0] \cup [2 - x_0, 2 + x_0]$，其中$\nu(P) = 3 \sin \pi x_0 + \frac32 x_0 \approx 3.788$。
3. 由上方连续性得$\nu(B_n)$，由下方连续性得$\nu(P)$。两者都基于可数可加性。$s < \infty$对@exr:radn-hahn-proof的界也要用到它。
:::

::: answer chk:radn-jordan
1. 有$P = \mathbb{R} \setminus \{1\}$、$\nu^+ = \delta_0$、$\nu^- = 2\delta_1$和$|\nu| = \delta_0 + 2\delta_1$。
2. 是。若$|\nu|(X) = 0$，则$\nu^+ = \nu^- = 0$。若$c < 0$，集合$P$和$N$互换角色，所以$|c\nu| = |c| \, |\nu|$。由于$\nu_1 + \nu_2 = (\nu_1^+ + \nu_2^+) - (\nu_1^- + \nu_2^-)$，@thm:radn-jordan的最后一部分给出$|\nu_1 + \nu_2| \le |\nu_1| + |\nu_2|$。
3. 由@prop:radn-density-parts，$|\nu|([0, 1]) = \int_0^1 |2x - 1| \, dx = \frac12$。
:::

::: answer chk:radn-absolute
1. 否：$\delta_0([1, 2]) = 0$但$m([1, 2]) = 1$。再否：$m(\{0\}) = 0$但计数测度给$\{0\}$的值为$1$。
2. 若$m(A) = 0$，则由@prop:lint-zero-ae得$\int_A f \, dm = 0$，所以$\nu \ll m$。由于$f \ge 0$，$\nu$是测度。取$E = C$，由$m(C) = 0$得$\nu(C) = 0$，且$\mu_c(\mathbb{R} \setminus C) = 0$。所以$\nu \perp \mu_c$。
3. Cantor 集$C$带有$\mu_c$，且$m(C) = 0$。它的补集带有$m$，且$\mu_c(\mathbb{R} \setminus C) = 0$。
:::

::: answer chk:radn-theorem
1. $\frac{d\nu}{dm} = e^{-x}$。由于$e^{-x} > 0$，$m \ll \nu$，且由链式法则（用$1 = \frac{dm}{d\nu} \frac{d\nu}{dm}$）得$\frac{dm}{d\nu} = e^x$。
2. 若 $f = f'$ 在一个$\rho$-零集外，则该集也是$\nu$-零集，因为$\nu \le \rho$。所以$\int f \, d\nu = \int f' \, d\nu$。
3. 设$g = \frac{d\nu}{d\mu} \ge 0$和$A = \{g > 1\}$。则$\int_A g \, d\mu = \nu(A) \le \mu(A)$，所以$\int_A (g - 1) \, d\mu \le 0$在$A$上带$g - 1 > 0$。由@prop:lint-zero-ae得$\mu(A) = 0$。
:::

::: answer chk:radn-lebesgue-decomposition
1. $\mu$-零测集不包含$0$，所以$\delta_0 \ll \mu$。又因为$\mu(\{1\}) = 0$且$\delta_1$集中在$\{1\}$上，所以$\delta_1 \perp \mu$。因此$\nu_a = \delta_0$，$\nu_s = \delta_1$。
2. $\nu_{ac}([0, \frac12]) = 0.4 \cdot \frac14 = 0.1$、$\nu_{sc}([0, \frac12]) = 0.35 \, c(\frac12) = 0.175$和$\nu_d([0, \frac12]) = 0.15$。
3. 因为对每个$A$都有$\nu(A) \le \mu(A) + \nu(A) = \rho(A)$。
:::

::: answer chk:radn-conditional
1. 它在$[0, \frac12)$上是$2 \int_0^{1/2} x^2 \, dx = \frac{1}{12}$，在$[\frac12, 1]$上是$2 \int_{1/2}^1 x^2 \, dx = \frac{7}{12}$。
2. $\mathbb{E}[f \mid \mathcal{A}] = f$，由@prop:radn-tower得出。对于$\mathcal{G} = \{\emptyset, X\}$，它是常数$\int f \, d\mu$。
3. 取$G = X$代入@eq:radn-conditional。
:::

::: answer chk:radn-link-p1
1. $\nu(\{1\}) = \mathbb{E}[3 \cdot \mathbf{1}_{\{X = 1\}}] = \frac32$. 自 $\mu_X(\{1\}) = \frac12$、$g(1) = 3$ 以来，同样地，$g(0) = 1$、$g(x) = 2x + 1$ 和 $Z = Y$。
2. $F_X(t) = \mathbb{P}(U \ge e^{-t}) = 1 - e^{-t}$对于$t \ge 0$，所以$\frac{d\mu_X}{dm} = e^{-t}$在$[0, \infty)$上，并且$0$在其他地方。
3. $\mu_X(\{0\}) = \frac12$而$m(\{0\}) = 0$，因此$\mu_X$对$m$不绝对连续。
:::

## 练习题

::: solution exr:radn-hahn-line
$P = [1, 3]$和$N = [0, 1)$。由@prop:radn-density-parts、$\nu^+([0, 3]) = \int_1^3 (x - 1) \, dx = 2$、$\nu^-([0, 3]) = \int_0^1 (1 - x) \, dx = \frac12$和$|\nu|([0, 3]) = \frac52$。作为验证，$\nu([0, 3]) = 2 - \frac12 = \frac32$。
:::

::: solution exr:radn-dirac-lebesgue
否：$m(\{0\}) = 0 < \delta_0(\{0\})$。否：$\delta_0((1, 2)) = 0 < m((1, 2))$。是：with $E = \{0\}$，$m(E) = 0$ 和 $\delta_0(\mathbb{R} \setminus E) = 0$。
:::

::: solution exr:radn-twice
$2\mu(A) = \int_A 2 \, d\mu$，所以$\frac{d(2\mu)}{d\mu} = 2$，且由@thm:radn-radon-nikodym中的唯一性，其他版本在几乎处处意义上是$2$。同样地$\mu(A) = \int_A \frac12 \, d(2\mu)$，所以$\frac{d\mu}{d(2\mu)} = \frac12$。
:::

::: solution exr:radn-variation-sup
对于划分$A_1, \dots, A_k$的$A$，$\sum_i |\nu(A_i)| \le \sum_i |\nu|(A_i) = |\nu|(A)$。划分$A \cap P$，$A \cap N$给出$\nu^+(A) + \nu^-(A) = |\nu|(A)$，因此达到上界。对于$\nu = f \cdot \mu$，@prop:radn-density-parts给出$|\nu|(A) = \int_A |f| \, d\mu$。
:::

::: solution exr:radn-chain-three
这三个测度都是σ-有限的，且$\frac{d\nu}{d\mu} = e^{-x}$，$\frac{d\lambda}{d\mu} = x e^{-x}$。由于$e^{-x} > 0$，$\nu$-零集就是$m$-零集，因此$\lambda \ll \nu$。由@prop:radn-chain-rule知，$x e^{-x} = \frac{d\lambda}{d\nu} e^{-x}$几乎处处成立，所以$\frac{d\lambda}{d\nu} = x$。

也 $\mu \ll \nu$。$\mu \ll \nu \ll \mu$的链式法则给出 $1 = \frac{d\mu}{d\mu} = \frac{d\mu}{d\nu} \frac{d\nu}{d\mu}$ 几乎处处成立，所以 $\frac{d\mu}{d\nu} = e^x = 1 / \frac{d\nu}{d\mu}$。
:::

::: solution exr:radn-dirac-plus-lebesgue
设 $\nu = \delta_0 + m$。则 $m \ll m$ 和 $\delta_0 \perp m$，因为 $m(\{0\}) = 0$ 和 $\delta_0(\mathbb{R} \setminus \{0\}) = 0$。由 @thm:radn-lebesgue-decomposition 中的唯一性，得 $\nu_a = m$，结合密度 $1$，以及 $\nu_s = \delta_0$。

若$\delta_0(A) + m(A) = 0$，则$m(A) = 0$，所以$m \ll \delta_0 + m$。设$g = \mathbf{1}_{\mathbb{R} \setminus \{0\}}$。则$\int_A g \, d(\delta_0 + m) = \delta_0(A \setminus \{0\}) + m(A \setminus \{0\}) = 0 + m(A)$。所以$\frac{dm}{d(\delta_0 + m)} = g$。它在$\delta_0$的原子处是$0$。
:::

::: solution exr:radn-partition
一个$\mathcal{G}$-可测函数在$\{1, 2, 3\}$和$\{4, 5, 6\}$上为常数。平均值给出$\mathbb{E}[f \mid \mathcal{G}] = \frac{1 + 4 + 9}{3} = \frac{14}{3}$在$\{1, 2, 3\}$上的值，以及$\frac{16 + 25 + 36}{3} = \frac{77}{3}$在$\{4, 5, 6\}$上的值。由$\mathcal{H} = \{\emptyset, \Omega\}$可知，$\mathbb{E}[\, \cdot \mid \mathcal{H}]$是均值。等式@prop:radn-tower的两边都是$\frac12 \big( \frac{14}{3} + \frac{77}{3} \big) = \frac{91}{6} = \frac{1 + 4 + 9 + 16 + 25 + 36}{6}$。
:::

::: solution exr:radn-hahn-proof
称 $E \in \mathcal{A}$ 为大，当且仅当 $\sup \{\nu(F) : F \subseteq E\} = \infty$。假设 $X$ 是大的。对于一个大的 $E$，选取满足 $\nu(F) \ge |\nu(E)| + 1$ 的 $F \subseteq E$。则有 $|\nu(F)| \ge 1$ 和 $\nu(E \setminus F) = \nu(E) - \nu(F) \le -1$。每一个 $G \subseteq E$ 都具有 $\nu(G) = \nu(G \cap F) + \nu(G \setminus F)$，因此 $F$ 和 $E \setminus F$ 中必有一个是大的。

从$E_0 = X$开始。给定一个大的$E_{k-1}$，将其如上分割，令$E_k$为一大块，$D_k$为另一块。集合$D_1, D_2, \dots$互不相交，因为$D_j$和$E_j$互不相交，且$D_k \subseteq E_{k-1} \subseteq E_j$对$k > j$成立。每一部分都有$|\nu(D_k)| \ge 1$，因此级数$\sum_k \nu(D_k)$不收敛。这与@def:radn-signed矛盾。所以$\sup \nu < \infty$，并且以$-\nu$代替$\nu$，得$\inf \nu > -\infty$。
:::

::: solution exr:radn-jordan-proof
设$\lambda_1(E) = 0$和$\lambda_2(X \setminus E) = 0$，并令$P' = X \setminus E$和$N' = E$。对于$A \subseteq P'$、$\nu(A) = \lambda_1(A) \ge 0$，以及对于$A \subseteq N'$、$\nu(A) = -\lambda_2(A) \le 0$。因此$(P', N')$是一个Hahn分解，且$\lambda_1(A) = \lambda_1(A \cap P') = \nu(A \cap P')$。

由@thm:radn-hahn可知，集合$P \setminus P'$和$P' \setminus P$对于$\nu$都是零集。因此$\nu(A \cap P') - \nu(A \cap P) = \nu(A \cap (P' \setminus P)) - \nu(A \cap (P \setminus P')) = 0$，且$\lambda_1 = \nu^+$。然后$\lambda_2 = \lambda_1 - \nu = \nu^-$。
:::

::: solution exr:radn-rn-proof
唯一性：设$g, g' \ge 0$都满足@eq:radn-rn，且$X_k$是有限$\nu$测度的集合族，其并集为$X$。对于$A = X_k \cap \{g > g'\}$，有$\int_A g \, d\mu = \nu(A) = \int_A g' \, d\mu \le \nu(X_k) < \infty$。因此$\int_A (g - g') \, d\mu = 0$在$A$上满足$g - g' > 0$，且由@prop:lint-zero-ae得$\mu(A) = 0$。对$k$取并集得到$\mu\{g > g'\} = 0$，同样地可得$\mu\{g' > g\} = 0$。

符号情形：$\nu \ll \mu$给出$\nu^\pm \ll \mu$（@sec:radn-absolute）。这些是有限测度，因此具有导数$g_\pm \ge 0$，且带有$\int g_\pm \, d\mu = \nu^\pm(X) < \infty$。则$g = g_+ - g_-$可积，且$\int_A g \, d\mu = \nu^+(A) - \nu^-(A) = \nu(A)$。若$g'$是另一者，则对$A = \{g > g'\}$、$\int_A (g - g') \, d\mu = \nu(A) - \nu(A) = 0$，有$\mu(A) = 0$，如前所述。
:::

::: solution exr:radn-epsilon-delta-proof
假设对于某个 $\varepsilon > 0$，该命题不成立。那么对于每个 $n$，存在一个 $A_n$，使得 $\mu(A_n) < 2^{-n}$ 且 $|\nu|(A_n) \ge \varepsilon$。令 $U_n = \bigcup_{k \ge n} A_k$ 和 $B = \bigcap_n U_n = \limsup_n A_n$。由于 $\sum_n \mu(A_n) < \infty$，@prop:mct-borel-cantelli 推出 $\mu(B) = 0$，因此 $|\nu|(B) = 0$，因为 $|\nu| \ll \mu$。但 $U_n$ 减少到 $B$、$|\nu|(U_n) \ge |\nu|(A_n) \ge \varepsilon$ 和 $|\nu|$ 是有限的。因此由上连续性可得 $|\nu|(B) \ge \varepsilon$，矛盾。

测度$\nu(A) = \int_A \frac{dx}{x}$关于$m$是绝对连续的，依据@prop:mct-density-measure。但$\nu((0, \delta)) = \infty$而在$m((0, \delta)) = \delta$时，对每一个$\delta$成立。证明在从上连续性处中断，这需要$|\nu|(U_1) < \infty$。
:::

::: solution exr:radn-radon1913
若$\nu = g \cdot m$与$0 \le g \le K$，则$\nu(I) = \int_I g \, dm \le K m(I)$。

反过来，一个开集$\mathbb{R}$是不相交的可数个开区间的并。因此，对于每个相对开集$U \subseteq [0, 1]$，对这些区间求和得到$\nu(U) \le K m(U)$。对于一个贝尔集$A$和$\varepsilon > 0$，@thm:omeas-regularity给出一个开集$U \supseteq A$，满足$m(U \cap [0, 1]) < m(A) + \varepsilon$。然后$\nu(A) \le \nu(U \cap [0, 1]) \le K m(A) + K \varepsilon$。所以$\nu(A) \le K m(A)$对所有贝尔集$A$成立，且$\nu \ll m$。

设 $g = \frac{d\nu}{dm}$，且 $A = \{g > K\}$。则 $\int_A g \, dm = \nu(A) \le K m(A)$，所以 $\int_A (g - K) \, dm \le 0$在 $A$上满足 $g - K > 0$。因此 $m(A) = 0$，我们可以取 $0 \le g \le K$。
:::

::: solution exr:radn-nikodym1930
设$\mathcal{C}$是$C \in \mathcal{A}$中这样的集合构成的类：这些集合是可数多个有限$\nu$测度的集合之并。它对可数并封闭。令$s = \sup \{\mu(C) : C \in \mathcal{C}\} \le \mu(X)$。取$C_j \in \mathcal{C}$，使$\mu(C_j) \to s$。那么$C_0 = \bigcup_j C_j \in \mathcal{C}$，且$\mu(C_0) = s$。

如果$A \subseteq X \setminus C_0$具有$\nu(A) < \infty$，则$C_0 \cup A \in \mathcal{C}$，因此$s + \mu(A) \le s$和$\mu(A) = 0$。所以每一个可测$A \subseteq X \setminus C_0$都有$\nu(A) = \infty$或$\mu(A) = 0$，在第二种情况下$\nu(A) = 0$。

在$C_0$上，$\mu$和$\nu$的限制是σ-有限的，因此@thm:radn-radon-nikodym给出了$g_0$的存在。在$C_0$上定义$g = g_0$，在$X \setminus C_0$上定义$g = \infty$。对于$A \subseteq X \setminus C_0$，$\int_A \infty \, d\mu$在$\mu(A) > 0$时是$\infty$，在$\mu(A) = 0$时是$0$，这两种情况都是$\nu(A)$。将$C_0$内的部分与外部部分相加得到$\nu = g \cdot \mu$。例如，对每一个正长度的集合取$\infty$，对$m$的零测集取$0$的测度是$\infty \cdot m$。
:::

::: solution exr:radn-compute
对于$F(x) = x^2$，$(s, s + w]$上的比值是$\frac{(s + w)^2 - s^2}{w} = 2s + w$。在$0.3$时，比值分别为$0.5625$、$0.5977$、$0.599991$和$0.59999996$，对应于$n = 4$、$8$、$16$和$24$。它们趋于$2 \cdot 0.3 = 0.6$。点$0.5$是其区间的右端点，因此比值为$1 - 2^{-n}$: $0.9375$、$0.99609$、$0.999985$和$0.99999994$。它们趋于$1$，即$0.5$处的密度。

在 $0.5$ 处的康托测度中，每个比值均为 $0$：在第 $n \ge 3$ 层中包含 $0.5$ 的区间位于 $(\frac13, \frac23)$ 内，其中 $c$ 是平坦的。在 $\frac14$ 处，它位于 $C$ 内，比值为 $1.333$、$5.333$、$21.33$ 和 $341.3$。它们在有界因子下增长类似于 $2^{n (1 - \log 2 / \log 3)}$，因为当 $h$ 减少 $9$ 倍时，$c(\frac14) - c(\frac14 - h)$ 减少 $4$ 倍。因此，该处的导数为 $\infty$，正如 $\mu_c \perp m$ 所示。
:::

::: solution exr:radn-lean
具有密度$f$的测度是`μ.withDensity f`，具有`(μ.withDensity f) s = ∫⁻ a in s, f a ∂μ`。常数密度$2$使用`MeasureTheory.withDensity_const`。

```lean
import Mathlib.MeasureTheory.Measure.WithDensity

open MeasureTheory
open scoped ENNReal

theorem withDensity_one_eq {α : Type*} [MeasurableSpace α] (μ : Measure α) :
    μ.withDensity 1 = μ :=
  withDensity_one

theorem withDensity_two_eq {α : Type*} [MeasurableSpace α] (μ : Measure α) :
    μ.withDensity (fun _ ↦ (2 : ℝ≥0∞)) = (2 : ℝ≥0∞) • μ :=
  withDensity_const 2
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
