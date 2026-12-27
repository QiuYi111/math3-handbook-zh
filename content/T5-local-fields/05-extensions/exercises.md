---
title: 练习
---

::: exercise exr:lext-root-minus-three {level=1}
计算$\lvert 1 + \sqrt{-3} \rvert$在$\mathbb{Q}_2(\sqrt{-3})$和$\mathbb{Q}_3(\sqrt{-3})$中的值。然后在两个域中计算$\lvert \sqrt{-3} \rvert$。
:::

::: exercise exr:lext-quartic-polygon {level=1}
画出$x^4 + 3x^2 + 27$在$\mathbb{Q}_3$上的牛顿多边形。求四个根的赋值，并为每个不可约因式求$e$和$f$。
:::

::: exercise exr:lext-two-quadratic {level=1}
求$\mathbb{Q}_5(\sqrt2)$和$\mathbb{Q}_5(\sqrt5)$相对于$\mathbb{Z}_5$的$e$、$f$、一致化元及赋值环的基。
:::

::: exercise exr:lext-quintic-valuations {level=1}
求$x^5 + 10x^2 + 25$在$\mathbb{Q}_5$和$\mathbb{Q}_2$上的根的赋值。在$\mathbb{Q}_5$上不可约因式的次数有哪些？
:::

::: exercise exr:lext-dumas {level=2 source=dumas1906}
设$K$是一个具有离散赋值的域，无论是否完备。设$g(x) = a_nx^n + \dots + a_0 \in K[x]$的牛顿多边形仅有一条边，且$v(a_0) - v(a_n)$与$n$互素。

1. 证明 $g(x)$ 在 $K$ 上不可约。
2. 推导艾森斯坦准则。
3. 证明 $x^3 + 4x + 4$在 $\mathbb{Q}$上不可约。Eisenstein 判别法是否适用于 $p = 2$？
:::

::: exercise exr:lext-exponential {level=2}
设 $g_n(x) = 1 + x + \frac{x^2}{2!} + \dots + \frac{x^n}{n!}$。

1. 画出 $g_6(x)$ 在 $\mathbb{Q}_2$ 上的牛顿多边形，并求根的赋值。
2. 设$p$为一个整除$n$的素数。证明：在$\bar{\mathbb{Q}}_p$中，$g_n(x)$的每一个根的赋值$m$满足$0 < m < \frac1{p - 1}$。利用$v_p(k!) < \frac k{p - 1}$对$k \geq 1$进行处理。
3. 推出：当$n \geq 2$时，$g_n(x)$没有有理根。
:::

::: exercise exr:lext-not-equivalent {level=2}
多项式$x^2 - 2$有一个根$c \in \mathbb{Z}_7$，其具有$c \equiv 3 \pmod 7$。设$\lvert y \rvert_1$和$\lvert y \rvert_2$为$\mathbb{Q}(\sqrt2)$上的绝对值，它们分别由$7$-进绝对值通过$\sqrt2 \mapsto c$和$\sqrt2 \mapsto -c$得到。证明它们是$\mathbb{Q}$-向量空间$\mathbb{Q}(\sqrt2)$上的范数，且不等价。使用某一个元素的幂次。
:::

::: exercise exr:lext-gaussian-tensor {level=2}
将$\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{Q}_p$表示为$p = 2, 3, 5$的域的乘积，其中包含$e$和$f$。对于$p = 5$，找出张量积中对应于$(1, 0) \in \mathbb{Q}_5 \times \mathbb{Q}_5$的元素。
:::

::: exercise exr:lext-krasner-root-two {level=2}
1. 对于哪些实数$r$，克拉索夫斯基引理断言：每个满足$\lvert b - \sqrt2 \rvert < r$的$b \in \bar{\mathbb{Q}}_2$都有$\sqrt2 \in \mathbb{Q}_2(b)$？
2. 计算 $\lvert \sqrt{10} - \sqrt2 \rvert$ 在 $\bar{\mathbb{Q}}_2$ 中的值，并证明第一部分中最大的 $r$ 无法被更大的数值替代。
:::

::: exercise exr:lext-trace-onto {level=2}
设 $K$ 是一个完备的离散赋值域，$L/K$ 是其有限扩张，具有 $e = 1$ 且具有可分离的残值扩张 $\ell/k$。证明迹映射 $\mathcal{O}_L$ 映满到 $\mathcal{O}_K$。用 $\mathbb{Q}_2(\sqrt2)$ 说明这在一般情况下不成立。
:::

::: exercise exr:lext-one-side {level=3}
设$K$完备并带有离散赋值$v = v_K$，设$g \in K[x]$为次数为$n$的首一多项式，其牛顿多边形有一边，从$(0, h)$到$(n, 0)$，长度为$\gcd(h, n) = 1$。设$\alpha$为$g(x)$的一个根。

1. 证明$K(\alpha)/K$具有$e = n$和$f = 1$，且当$sh + tn = 1$成立时，$\alpha^s\pi^t$是统一生成元。
2. 反过来，设$L/K$是次数为$n$且满足$e = n$的扩张，并设$\alpha \in L$满足$v_L(\alpha)$与$n$互素。证明$L = K(\alpha)$，且$\alpha$的最小多项式具有上述形式的牛顿多边形。
3. 求 $\mathbb{Q}_3(\sqrt[5]{27})$ 的统一生成元及其最小多项式。
:::

::: exercise exr:lext-finitely-between {level=3}
1. 证明：对$\mathbb{Q}_p$的有限扩张，只含有有限多个包含$\mathbb{Q}_p$的子域。
2. 设 $K = \mathbb{F}_p(s)((t))$ 和 $L = K(\sigma, \tau)$，其中 $\sigma^p = s$ 和 $\tau^p = t$。求 $e$、$f$ 及 $L/K$ 的次数。
3. 证明具有$K(\sigma + c\tau)$和$c \in K$的域都互不相同。因此$K$配备了一个离散赋值，而$L/K$之间有无穷多个域。
:::

::: exercise exr:lext-fourth-root {level=3}
设 $L = \mathbb{Q}(\alpha)$ 与 $\alpha^4 = 2$。

1. 求$L$在$2$、$5$和$7$上的素点处的完备化，并求出$e$和$f$。
2. 计算$\lvert 2 - \alpha \rvert_w$在所有$w$处关于$2$和关于$7$的值，并检验@cor:lext-local-norm的第2部分。
:::

::: exercise exr:lext-cp-invariants {level=3}
1. 证明$\mathbb{C}_p$的值群为$p^{\mathbb{Q}}$，剩余域为$\bar{\mathbb{F}}_p$。
2. 证明：$\mathbb{C}_p$中属于$\mathbb{Q}$的代数元素在$\mathbb{C}_p$中是稠密的。因此$\mathbb{C}_p$有一个可数的稠密子集。
3. 证明不存在以$\{x : \lvert x \rvert \leq r\}$为中心、半径为$r > 0$、包含$\mathbb{C}_p$的紧致球。
:::

::: exercise exr:lext-henselian-unique {level=3}
设$K$是一个带有非阿基米德绝对值的域，其赋值环为$\mathcal{O}$。证明$\mathcal{O}$是赫纳塞尔的（@def:lhen-henselian）当且仅当$K$的绝对值对$K$的每一个有限扩张都有唯一的延拓。

1. 假设扩张是唯一的。证明：对于一个首一不可约多项式$g \in \mathcal{O}[x]$，其模约化$\bar g(x)$是某个不可约多项式的幂。
2. 设 $v$ 是 $K$ 的位置。假设存在至少两个位于有限伽罗瓦扩张 $N/K$ 的 $v$ 上的位置，其伽罗瓦群为 $G$。设 $w$ 是这些位置之一，$Z$ 是由 $D_w$ 固定的域。求 $b \in Z$，使得对所有其他位于 $v$ 上的位置 $w'$，有 $\lvert b - 1 \rvert_w < 1$ 和 $\lvert b \rvert_{w'} < 1$。$b$ 关于 $K$ 的极小多项式的约化是什么？
:::

::: exercise exr:lext-not-spherical {level=4 source=robert2000}
若非阿基米德域中每个由闭圆盘$D_n = \{x : \lvert x - a_n \rvert \leq r_n\}$组成的序列$D_1 \supseteq D_2 \supseteq \dots$都满足$r_n > 0$，且有公共点，则称该域是*球面完备的*。

1. 证明：一个具有离散赋值的完备域是球面完备的。
2. 证明$\mathbb{C}_p$不是球面完备的。利用可数稠密子集$\{c_1, c_2, \dots\}$，选取$D_n$，使得$c_n \notin D_n$。
:::

::: exercise exr:lext-compute-degrees {level=2 compute=true}
取多项式 $g(x) = x^4 + ax + b$ 与 $1 \leq a, b \leq 10$。排除 $x^4 + 4x + 3 = (x + 1)^2(x^2 - 2x + 3)$，因其有重根，故剩下 $99$。对于 $p = 2$ 和 $p = 3$，找出其在 $\mathbb{Q}_p$ 上不可约因式的配对 $(e, f)$ 与 @alg:lext-places。每种类型各出现多少次？对于哪些多项式该算法无法判断，又该如何判断这些情况？
:::

::: exercise exr:lext-lean-spectral {level=2 lean=true}
在 Lean 中使用 Mathlib，设`K`为非阿基米德赋范域，`L`为代数扩张。若`K`完备，则函数`spectralNorm K L`为@thm:lext-extension的绝对值。证明它在`K`上取给定的值，并证明满足`a ^ 2 = algebraMap K L c`的元素`a : L`的大小为`‖c‖ ^ (1 / 2 : ℝ)`。
:::

::: lean exr:lext-lean-spectral
:::

## 谈谈它

- 向朋友解释：为什么$3 + \sqrt2$对素数$2$只有一个大小，而对素数$7$有两个大小？对素数$3$又会怎样？
- 克拉索夫斯基引理将点到$a$的距离与点到其共轭点的距离进行比较。画出$\mathbb{C}$上$\mathbb{R}$的图示。通常三角不等式中必须加上哪个因子？
- 对于 $\mathbb{R}$，一个 $-1$ 的平方根就足以得到一个代数闭域。而对于 $\mathbb{Q}_p$，会发生什么问题？为什么需要两个无穷步骤？
- 项目：选择一个次数为$4$且系数为整数的多项式，求它在$\mathbb{Q}_p$上的所有$p < 50$的因式分解。整理因式分解的类型。你预期的伽罗瓦群是什么？
