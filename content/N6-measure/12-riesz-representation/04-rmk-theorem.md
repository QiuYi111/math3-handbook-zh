---
title: Riesz 表示定理
---

::: theorem thm:rmk-riesz (正泛函的 Riesz 表示定理)
设$\Lambda$是$C_c(X)$上的正线性泛函。则在$X$上存在唯一的 Radon 测度$\mu$，使得
$$ \Lambda f = \int f \, d\mu \qquad \text{for every } f \in C_c(X) . $$
对开集$U$和紧集$K$，它满足
$$ \mu(U) = \sup \{ \Lambda f : f \prec U \} , \qquad \mu(K) = \inf \{ \Lambda f : K \prec f \} . $$ {#eq:rmk-formulas}
:::

**正泛函的 Riesz 表示定理**也以 Riesz、Markov 和 Kakutani 的名字命名。这些公式说明了如何求出$\mu$。在@fig:rmk-opening中，帐篷函数$t_h \prec (1, 2)$给出值$\Lambda t_h$，这些值递增趋于$\mu((1, 2))$；满足$[1, 2] \prec T_h$的帐篷函数$T_h$给出值，这些值递减趋于$\mu([1, 2])$。

::: proof
唯一性。设$\mu$是 Radon 测度，在$C_c(X)$上满足$\Lambda f = \int f \, d\mu$。若$f \prec U$，则$f \le \mathbf{1}_U$，所以$\Lambda f \le \mu(U)$。若$K \subseteq U$是紧集，由@thm:rmk-urysohn-lch可得$f$，满足$K \prec f \prec U$，并且$\Lambda f \ge \mu(K)$。现在，$U$上的内正则性给出@eq:rmk-formulas的第一个公式。因此，$\Lambda$在开集上确定了$\mu$，再由外正则性确定它在所有 Borel 集上的值。

存在性。对开集$U$，用@eq:rmk-formulas定义$\mu(U)$。若$U \subseteq V$，则由$f \prec U$可得$f \prec V$，所以$\mu(U) \le \mu(V)$。对每个集合$E \subseteq X$，令
$$ \mu^*(E) = \inf \{ \mu(U) : U \supseteq E, \ U \text{ open} \} . $$
于是在开集上$\mu^* = \mu$。我们证明五个断言。

(1) $\mu^*$是外测度。只有$f = 0$满足$f \prec \varnothing$，所以$\mu^*(\varnothing) = 0$；且$\mu^*$是单调的。设$U = \bigcup_j U_j$，其中$U_j$为开集，且$f \prec U$。有限个$U_j$覆盖紧集$\operatorname{supp} f$，记作$U_1, \dots, U_n$。由@prop:rmk-partition-unity可得$h_j \prec U_j$，满足在$\operatorname{supp} f$上$\sum_j h_j = 1$。于是$f = \sum_j f h_j$且$f h_j \prec U_j$，所以$\Lambda f = \sum_j \Lambda(f h_j) \le \sum_j \mu(U_j)$。因此$\mu(U) \le \sum_j \mu(U_j)$。对任意集合$E_j$，选取开集$U_j \supseteq E_j$，满足$\mu(U_j) \le \mu^*(E_j) + \varepsilon 2^{-j}$。则$\mu^*(\bigcup_j E_j) \le \sum_j \mu^*(E_j) + \varepsilon$。

(2) 开集是 Carathéodory 意义下可测的。设$V$为开集。我们证明当$\mu^*(E) < \infty$时，$\mu^*(E) \ge \mu^*(E \cap V) + \mu^*(E \setminus V)$成立。首先设$E = U$为开集。取$f \prec U \cap V$使$\Lambda f > \mu(U \cap V) - \varepsilon$成立，再取$g \prec U \setminus \operatorname{supp} f$使$\Lambda g > \mu(U \setminus \operatorname{supp} f) - \varepsilon$成立。$f$与$g$的支撑集互不相交，所以$f + g \prec U$，且
$$ \mu(U) \ge \Lambda f + \Lambda g > \mu(U \cap V) + \mu^*(U \setminus V) - 2 \varepsilon , $$
因为$U \setminus V \subseteq U \setminus \operatorname{supp} f$。对一般的$E$，取开集$U \supseteq E$，满足$\mu(U) < \mu^*(E) + \varepsilon$，并应用$U$的情形。由@thm:omeas-caratheodory，$\mu^*$是$\sigma$-代数上的测度，该代数包含所有开集，从而包含所有 Borel 集。令$\mu$为其在$\mathcal{B}(X)$上的限制。按定义，它具有外正则性。

(3) @eq:rmk-formulas的第二个公式成立，所以$\mu(K) < \infty$。设$K \prec f$和$0 < \varepsilon < 1$。开集$U_\varepsilon = \{f > 1 - \varepsilon\}$包含$K$。若$g \prec U_\varepsilon$，则$g \le f/(1 - \varepsilon)$，所以$\mu(K) \le \mu(U_\varepsilon) \le \Lambda f/(1 - \varepsilon)$。令$\varepsilon \to 0$。反之，对开集$U \supseteq K$，取$f$，满足$K \prec f \prec U$。则$\Lambda f \le \mu(U)$，且由外正则性得到下确界。

(4) $\mu$在开集上是内正则的。设$c < \mu(U)$，并取$f \prec U$，满足$\Lambda f > c$。设$K = \operatorname{supp} f$。对每个开集$V \supseteq K$，都有$f \prec V$，所以$\Lambda f \le \mu(V)$。由外正则性，得$\mu(K) \ge \Lambda f > c$。因此$\mu$是拉东测度。

(5) $\Lambda f = \int f \, d\mu$. 两边都是线性的，且与 $f = f^+ - f^-$ 和 $f^\pm \in C_c(X)$ 相关。因此我们可以取 $0 \le f \le 1$。固定 $N \ge 1$。令 $K_0 = \operatorname{supp} f$、$K_j = \{f \ge j/N\}$ 为 $j = 1, \dots, N$，且
$$ f_j = \min\Big( \max\Big( f - \frac{j - 1}{N}, 0 \Big), \frac1N \Big) , \qquad j = 1, \dots, N . $$
然后 $f = f_1 + \dots + f_N$，函数 $N f_j$在 $K_j$上是 $1$，其支撑集位于 $K_{j-1}$。因此 $K_j \prec N f_j$，且对每个开集 $U \supseteq K_{j-1}$有 $N f_j \prec U$。由（3）和外正则性，得 $\mu(K_j) \le N \Lambda f_j \le \mu(K_{j-1})$。同样的界限也适用于 $N \int f_j \, d\mu$，因为 $\mathbf{1}_{K_j} \le N f_j \le \mathbf{1}_{K_{j-1}}$。对 $j$求和：$\Lambda f$和$\int f \, d\mu$均介于 $\frac1N \sum_{j=1}^{N} \mu(K_j)$与 $\frac1N \sum_{j=0}^{N-1} \mu(K_j)$之间。所以 $|\Lambda f - \int f \, d\mu| \le (\mu(K_0) - \mu(K_N))/N \le \mu(\operatorname{supp} f)/N$。令 $N \to \infty$。
:::

@fig:rmk-construction展示了从下方趋近于$f \prec U$的函数$\mu(U)$。

::: figure fig:rmk-construction {fig=n6-rmk-construction width=0.95}
开集$U = (0, 1) \cup (1.5, 3)$（阴影部分）和$\Lambda f = \int f \, dx$。函数$f_r$在$[a + r, b - r]$之外是$0$，在$[a + 2r, b - 2r]$上是$1$，在每个区间$(a, b)$上属于$U$，因此$f_r \prec U$。它绘制于$r = 0.1, 0.05, 0.02$，具有$\Lambda f_r = 2.5 - 6r = 1.9, 2.2, 2.38$。这些值增加到$\mu(U) = 2.5$。
:::

对于由程序给出的$C_c(\mathbb{R})$上的泛函，@fig:rmk-opening中的帐篷函数给出区间测度的界。

::: algorithm alg:rmk-measure (区间长度的上下界)
1. 给定一个正泛函$\Lambda$在$C_c(\mathbb{R})$上的定义，一个区间$[a, b]$以及宽度$h$满足$4h < b - a$
2. 对每种宽度 $h$
3. | 设$t_h$在$[a + h, b - h]$之外为$0$，在$[a + 2h, b - 2h]$上为$1$，在两者之间是线性的
4. | 让 $T_h$ 等于 $1$ 在 $[a, b]$ 上，$0$ 位于 $(a - h, b + h)$ 外部且在两者之间线性分布
5. | 记录 $\Lambda t_h \le \mu((a, b))$ 和 $\mu([a, b]) \le \Lambda T_h$
6. 返回记录的边界
:::

```go file=examples/N6/riesz/riesz.go region=bounds
for _, h := range hs {
    lower = append(lower, L(InnerTent(a, b, h)))
    upper = append(upper, L(OuterTent(a, b, h)))
}
return lower, upper
```

因为$t_h \prec (a, b)$和$[a, b] \prec T_h$，由@eq:rmk-formulas可得这些界成立。当$h$减小时，$t_h$递增趋于$\mathbf{1}_{(a, b)}$，而$T_h$递减趋于$\mathbf{1}_{[a, b]}$。因此由单调收敛定理和控制收敛定理，这些界分别趋于$\mu((a, b))$和$\mu([a, b])$。Go 测试以精度$10^{-9}$检查@fig:rmk-opening、$1 - 3h$和$\frac32 + h$的值。

::: check chk:rmk-theorem
1. 设$\Lambda f = f(0)$在$C_c(\mathbb{R})$上。从@eq:rmk-formulas中求出$\mu((-1, 1))$和$\mu((0, 1))$。
2. 在第(2)条中，为何是$f + g \le 1$？
3. 取$\Lambda f = \int f \, dx$在$C_c(\mathbb{R})$上，并取$f(x) = \max(0, 1 - |x|)$和$N = 2$为声明（5）中的函数。求$K_0$、$K_1$、$K_2$以及$\Lambda f$的两个界。
:::
