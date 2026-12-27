---
title: 极大函数
---

微分定理的证明必须同时控制所有小半径下的平均值。所以我们取其中最大的。

::: definition def:ldiff-maximal (哈代-利特伍德极大函数)
设 $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$。函数 $f$ 的**哈代-利特伍德极大函数**为
$$ Mf(x) = \sup_{r > 0} A_r |f|(x) = \sup_{r > 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} |f| \, dm , $$ {#eq:ldiff-maximal}
取值于$[0, \infty]$。
:::

由@prop:ldiff-continuous-averages可知，每个$A_r |f|$都连续，因此对每个$\alpha$，$\{ Mf > \alpha \} = \bigcup_{r > 0} \{ A_r |f| > \alpha \}$是开集。所以$Mf$下半连续，特别是博雷尔可测的。由定义，$M(f + g) \le Mf + Mg$和$M(tf) = |t| \, Mf$成立；当$|f| \le L$几乎处处成立时，$Mf \le L$也成立。@fig:ldiff-maximal画出了高斯函数$Mf$。

::: figure fig:ldiff-maximal {fig=n6-ldiff-maximal width=0.95}
函数$f(x) = e^{-x^2}$（墨色）及其极大函数$Mf$（强调色），半径在细网格上取值计算得到。$Mf(0) = 1$，且$Mf \ge f$。当$|x|$较大时，最佳球几乎包含全部质量$\int f = \sqrt{\pi}$，且$Mf(x)$的变化近似于$\frac{\sqrt{\pi}}{2 |x|}$（虚线），但比值缓慢趋近于$1$。当$x = 6$时，$Mf(x) \approx 0.118$，而$\frac{\sqrt{\pi}}{12} \approx 0.148$。
:::

::: proposition prop:ldiff-maximal-not-integrable (极大函数不可积)
设$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$在正测度集上非零。则存在$\kappa > 0$和$R > 0$，满足$Mf(x) \ge \kappa \, |x|^{-n}$对$|x| \ge R$成立，且$Mf$在$\mathbb{R}^n$上不可积。
:::

::: proof
由单调收敛定理，$\int_{B(0, k)} |f| \to \int |f| > 0$，故对某个$R$，$\beta = \int_{B(0, R)} |f| > 0$。若$|x| \ge R$，则$B(0, R) \subseteq B(x, 2|x|)$，因此$Mf(x) \ge \beta / m(B(x, 2|x|)) = \kappa \, |x|^{-n}$，其中$\kappa = \beta / (2^n m(B(0, 1)))$。在环形区域$D_k = \{ 2^k R \le |x| < 2^{k+1} R \}$上，其测度为$(2^n - 1) \, 2^{kn} R^n \, m(B(0, 1))$，我们有$|x|^{-n} > 2^{-(k+1)n} R^{-n}$。所以$\int_{D_k} Mf \ge \kappa (1 - 2^{-n}) \, m(B(0, 1))$，对每个$k \ge 0$都是同一个正数，且这些环形区域互不相交。
:::

所以即使对于$f \in L^1$，$Mf$也不属于$L^1$。不过它很接近。马尔可夫不等式给出$m\{ |f| > \alpha \} \le \frac{1}{\alpha} \lVert f \rVert_1$（@prop:lint-markov），而$Mf$满足同样的上界，只差一个常数。

::: theorem thm:ldiff-maximal-inequality (哈代-利特伍德极大不等式)
对于$f \in L^1(\mathbb{R}^n)$和$\alpha > 0$，
$$ m\{ Mf > \alpha \} \le \frac{3^n}{\alpha} \lVert f \rVert_1 . $$ {#eq:ldiff-weak-type}
:::

::: proof
设$E = \{ Mf > \alpha \}$，它是开集，并设$K \subseteq E$是紧集。对每个$x \in K$，存在半径$r_x$使$A_{r_x} |f|(x) > \alpha$，即
$$ m(B(x, r_x)) < \frac{1}{\alpha} \int_{B(x, r_x)} |f| \, dm . $$
开球$B(x, r_x)$覆盖$K$，因此其中的有限多个覆盖$K$。@thm:ldiff-vitali-lemma的第1部分给出这些球中互不相交的球$B_1, \dots, B_j$，满足
$$ m(K) \le 3^n \sum_{l=1}^{j} m(B_l) \le \frac{3^n}{\alpha} \sum_{l=1}^{j} \int_{B_l} |f| \, dm \le \frac{3^n}{\alpha} \lVert f \rVert_1 . $$
由@thm:omeas-regularity——它在$\mathbb{R}^n$上成立，依据是@sec:omeas-rn——对每个$\varepsilon > 0$存在闭集$F \subseteq E$，满足$m(E \setminus F) < \varepsilon$。紧集$F \cap \{ |x| \le k \}$的测度递增趋于$m(F)$，所以对每个$\varepsilon$，$m(E) \le \frac{3^n}{\alpha} \lVert f \rVert_1 + \varepsilon$。
:::

对一切$f$和$\alpha > 0$，界$m\{ |Tf| > \alpha \} \le \frac{C}{\alpha} \lVert f \rVert_1$是映射$T$的**弱型不等式**。由马尔可夫不等式，恒等映射取$C = 1$即可满足。@fig:ldiff-weak-type检验了它对一个函数满足@eq:ldiff-weak-type。

::: figure fig:ldiff-weak-type {fig=n6-ldiff-weak-type width=0.95}
函数$f$有两个隆起$\max(0, 1 - 4|x|)$和$\max(0, 1 - 2|x - 2|)$，$\lVert f \rVert_1 = 0.75$（墨色），以及$Mf$（强调色）。对于$\alpha = 0.3$，集合$\{ Mf > \alpha \}$是坐标轴上的两段粗线段，总长度约为$1.45$。@eq:ldiff-weak-type给出的界是$3 \cdot 0.75 / 0.3 = 7.5$。
:::

当$p > 1$时，对所有$\alpha$的弱型界相加，得到$L^p$中的一个界。

::: proposition prop:ldiff-maximal-lp ($L^p$中的极大不等式)
设$1 < p \le \infty$和$f \in L^p(\mathbb{R}^n)$。则$\lVert Mf \rVert_p \le C_p \lVert f \rVert_p$，其中$C_\infty = 1$和$C_p = 2 \big( \frac{3^n p}{p - 1} \big)^{1/p}$适用于$p < \infty$。
:::

::: proof
$p = \infty$的情形是$Mf \le \lVert f \rVert_\infty$。设$p < \infty$且$\alpha > 0$。将$f = f_1 + f_2$拆成$f_1 = f \mathbf{1}_{\{ |f| > \alpha/2 \}}$。则$|f_2| \le \alpha/2$，所以$Mf \le Mf_1 + \frac{\alpha}{2}$，且$\{ Mf > \alpha \} \subseteq \{ Mf_1 > \alpha/2 \}$。另外，$f_1 \in L^1$，因为$|f_1| \le |f|^p (2/\alpha)^{p-1}$。由@thm:ldiff-maximal-inequality，
$$ m\{ Mf > \alpha \} \le \frac{2 \cdot 3^n}{\alpha} \int_{\{ |f| > \alpha/2 \}} |f| \, dm . $$
和@prop:fub-layer-cake的证明一样，托内利定理给出$\int (Mf)^p = p \int_0^\infty \alpha^{p-1} m\{ Mf > \alpha \} \, d\alpha$。利用该界并再次应用托内利定理，
$$ \int (Mf)^p \, dm \le 2 \cdot 3^n p \int |f(x)| \int_0^{2|f(x)|} \alpha^{p-2} \, d\alpha \, dx = \frac{2^p \, 3^n p}{p - 1} \int |f|^p \, dm . $$
内层积分是有限的，因为 $p > 1$。
:::

证明只在最后一步对$p = 1$失效：此处$\int_0 \alpha^{-1} \, d\alpha = \infty$，而@prop:ldiff-maximal-not-integrable表明$L^1$中不存在任何界。

同样的想法也适用于数列。对于$a_1, \dots, a_N$，令其他整数$j$处的$a_j = 0$，并令$Ma(i)$为$|a_j|$在窗口$i - k \le j \le i + k$上的最大值，其中窗口长度取$k \ge 0$。对整数窗口，贪心选择@alg:ldiff-vitali有效，并给出$\#\{ i : 1 \le i \le N, \ Ma(i) > \alpha \} \le \frac{3}{\alpha} \sum_j |a_j|$。

::: algorithm alg:ldiff-maximal (离散极大函数)
1. 给定数 $a_1, \dots, a_N$
2. 令$S_0 = 0$，并对$j = 1, \dots, N$令$S_j = S_{j-1} + |a_j|$
3. 对每个$i$，令$Ma(i)$为在$k = 0, \dots, N$下$(S_{\min(i+k, N)} - S_{\max(i-k, 1) - 1}) / (2k + 1)$的最大值
4. 返回 $Ma$
:::

```go file=examples/N6/maximal/maximal.go region=maximal
for i := range n {
    for k := 0; k <= n; k++ {
        lo, hi := max(i-k, 0), min(i+k+1, n)
        avg := (s[hi] - s[lo]) / float64(2*k+1)
        m[i] = max(m[i], avg)
    }
}
```

前缀和使每个窗口和一步即可求出，所以该算法只需$O(N^2)$步，而逐个累加每个窗口需要$O(N^3)$步。当$k > N$时，窗口只添加零，因此会拉低平均值。

::: check chk:ldiff-maximal
1. 设$f = \mathbf{1}_{[0, 1]}$在$\mathbb{R}$上。证明$Mf(3) \ge \frac16$，其中球为$B(3, 3)$。
2. 为什么在$f$连续的每一点上都有$Mf(x) \ge |f(x)|$？
3. 求序列 $a = (0, 3, 0)$ 的 $Ma$。
:::
