---
title: 唯一性与乘积
---

我们希望借助函数进行计算，并把结果读成关于数列的陈述。为此，一个函数只能对应一个系数序列。当$\sigma$很大时，狄利克雷级数的首项远大于其余各项：$\zeta(20) = 1.00000095\ldots$。因此，令$\sigma \to \infty$取极限可得$a_1$。减去$a_1$，再乘以$2^\sigma$，取极限可得$a_2$。

::: theorem thm:ands-uniqueness (系数的唯一性)
设$F(s) = \sum a_n n^{-s}$和$G(s) = \sum b_n n^{-s}$是两个狄利克雷级数，各自在某一点收敛。若对一切足够大的实数$\sigma$都有$F(\sigma) = G(\sigma)$，则对一切$n$都有$a_n = b_n$。
:::

::: proof
设 $c_n = a_n - b_n$。级数 $H(s) = \sum c_n n^{-s}$在某处收敛，因此由 @prop:ands-abscissas可知，它在某个实数 $\sigma_1$处绝对收敛。假设并非所有 $c_n$都为 0，令 $m$为满足 $c_m \ne 0$的最小下标。对于 $\sigma \ge \sigma_1$
$$ \big\lvert m^\sigma H(\sigma) - c_m \big\rvert \le \sum_{n > m} \lvert c_n \rvert \Big( \frac mn \Big)^\sigma \le \Big( \frac{m}{m + 1} \Big)^{\sigma - \sigma_1} \sum_{n > m} \lvert c_n \rvert \Big( \frac mn \Big)^{\sigma_1} . $$
最后一个和与$\sigma$无关，因此当$\sigma \to \infty$时，右侧趋于 0。但对于很大的$\sigma$，有$H(\sigma) = 0$成立，所以左侧为$\lvert c_m \rvert$。这产生矛盾。
:::

少一点也够。由恒等定理（@thm:cif-identity），只要$F$和$G$在两者都收敛的某半平面内一个有极限点的集合上取值相同，就足够了。

## 乘积

两个级数$\sum f(n) n^{-s}$和$\sum g(n) n^{-s}$相乘如同@eq:ands-tau-series。$f(a) a^{-s}$与$g(b) b^{-s}$的乘积属于$n = ab$。所有带有$ab = n$的配对共同构成@def:arf-convolution的狄利克雷卷积$(f * g)(n) = \sum_{ab = n} f(a) g(b)$。

::: theorem thm:ands-product (两个狄利克雷级数的乘积)
设$F(s) = \sum f(n) n^{-s}$和$G(s) = \sum g(n) n^{-s}$都在$s$处绝对收敛。那么$f * g$的狄利克雷级数在$s$处绝对收敛，其和为$F(s)\, G(s)$。
:::

::: proof
设 $f_1(n) = \lvert f(n) \rvert n^{-\sigma}$ 和 $g_1(n) = \lvert g(n) \rvert n^{-\sigma}$。对每一个 $N$
$$ \sum_{n \le N} \frac{\lvert (f * g)(n) \rvert}{n^\sigma} \le \sum_{ab \le N} f_1(a)\, g_1(b) \le \sum_{a = 1}^\infty f_1(a) \sum_{b = 1}^\infty g_1(b) , $$
所以级数$f * g$绝对收敛。其值可通过比较部分和来求得。
$$ \sum_{a \le N} \frac{f(a)}{a^s} \sum_{b \le N} \frac{g(b)}{b^s} - \sum_{n \le N} \frac{(f * g)(n)}{n^s} = \sum_{\substack{a, b \le N \\ ab > N}} \frac{f(a) g(b)}{(ab)^s} . $$
右侧的每一项中，有$a > \sqrt N$或$b > \sqrt N$。因此右侧的绝对值至多为$\sum_{a > \sqrt N} f_1(a) \sum_b g_1(b) + \sum_a f_1(a) \sum_{b > \sqrt N} g_1(b)$，且当$N \to \infty$时它趋于 0。
:::

这个定理是关于绝对收敛的。当$F$和$G$仅在$s$处条件收敛时，证明第一步就不成立。但在三个级数的收敛横坐标$\sigma_c$的右侧，对每个$s$，等式$F(s) G(s) = \sum (f * g)(n) n^{-s}$仍然成立。这三个函数在该区域内解析，且等式对较大的$\sigma$成立。

## 由一个恒等式得到三个级数

常数序列 $\mathbf{1}$ 的级数为 $\zeta(s)$。卷积的恒等式 $\varepsilon$，以 $\varepsilon(1) = 1$ 和 $\varepsilon(n) = 0$ 代入 $n > 1$，其级数为 1。根据该定理，T1中的每一个恒等式都变为函数之间的方程。

::: proposition prop:ands-first-series (μ、Λ 和 φ 的级数)
对于$\sigma > 1$我们有$\zeta(s) \ne 0$和
$$ \sum_{n = 1}^\infty \frac{\mu(n)}{n^s} = \frac{1}{\zeta(s)} , \qquad \sum_{n = 1}^\infty \frac{\Lambda(n)}{n^s} = -\frac{\zeta'(s)}{\zeta(s)} . $$ {#eq:ands-mu-lambda}
对于 $\sigma > 2$
$$ \sum_{n = 1}^\infty \frac{\varphi(n)}{n^s} = \frac{\zeta(s - 1)}{\zeta(s)} . $$ {#eq:ands-phi-series}
这三个级数在这些半平面内都绝对收敛。
:::

::: proof
由于$\lvert \mu(n) \rvert \le 1$，第一个级数在$\sigma > 1$处绝对收敛。由@prop:arf-mobius-sum$\mu * \mathbf{1} = \varepsilon$可知，其与$\zeta(s)$的乘积为1。特别地，$\zeta(s) \ne 0$。

由@ex:arf-mangoldt-inversion$\Lambda * \mathbf{1} = \log$可知，我们有$0 \le \Lambda(n) \le \log n$，且$\log n = O_\varepsilon(n^\varepsilon)$，因此$\Lambda$的级数在$\sigma > 1$时绝对收敛。由@thm:ands-convergence可知，$\log n$的级数是$-\zeta'(s)$。所以$\Lambda$乘以$\zeta(s)$的级数是$-\zeta'(s)$。

由@prop:arf-phi-mobius$\varphi = \mu * \mathrm{id}$可知。$\mathrm{id}(n) = n$的级数在$\sigma > 2$处是$\sum n^{1 - s} = \zeta(s - 1)$。
:::

在$s = 2$处，第一个公式表明$\sum \frac{\mu(n)}{n^2} = \frac{6}{\pi^2} = 0.6079$。它的前十个项给出$0.6163$。现在从函数的角度看第二个公式。商式$-\zeta'/\zeta$在$\zeta$的每个零点和每个极点处都有极点。而关于$\Lambda(n)$的和式是素数的加权计数。这是素数与零点之间的桥梁，第 3、6、7 章跨过了这座桥。

::: check chk:ands-uniqueness
1. 哪个数列对应函数$\zeta(s)^2 \cdot \frac{1}{\zeta(s)}$，这又是 T1 中的哪个恒等式？
2. 求狄利克雷级数$\frac{1}{\zeta(s)^2}$的前四项系数。
3. $\sin s$能否是某个狄利克雷级数在$\sigma > 1$时的和？考察实数$s$。
:::
