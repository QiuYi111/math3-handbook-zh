---
title: 练习
---

::: exercise exr:expo-triangles {level=1}
设$T$为$G(n, p)$中由$n \ge 3$构成的三角形个数。求最小的$c$，使得改变一对元素会使$T$的变化量最多为$c$。求最小的$c'$，使得改变一个顶点上的各对元素会使$T$的变化量最多为$c'$。在@thm:expo-bounded-differences给出的关于$T$的两个窗口中，哪一个更小？
:::

::: exercise exr:expo-independence-lipschitz {level=1}
证明独立数$\alpha$是边利普希茨的。找出一个图以及一对顶点，其边的改变使$\alpha$恰好增加1。对色数也做同样的事情。
:::

::: exercise exr:expo-azuma-hundred {level=1}
一个鞅 $(X_i)_{0 \le i \le 100}$ 满足 $|X_i - X_{i-1}| \le 1$ 对每个 $i$ 成立。利用 P3 的第1部分及 @prop:mart-azuma，找出使得它给出 $\mathbb{P}(X_{100} - X_0 \ge s) \le 0.01$ 的最小 $s$。当 $X_{100} - X_0$ 是100个独立随机变量的中心化和，且这些变量取值在 $\{0, 1\}$ 中时，同样地求出对应的最小 @thm:expo-bounded-differences。
:::

::: exercise exr:expo-clique-three {level=1}
设$X_0, X_1, X_2, X_3$为图$G(3, 1/2)$的团数的边暴露鞅。求$X_0$以及$X_1$的两个值，并验证其期望为$X_0$。
:::

::: exercise exr:expo-which-lipschitz {level=1}
取$[n]$上图的四个函数：边数、孤立顶点数、最大度以及分支数。对每一个函数，求最小的$c$，使得改变一对顶点至多使其改变$c$。
:::

::: exercise exr:expo-vertex-edges {level=2}
设$e(H)$为$H$的边数。求$e(G(n, p))$的顶点暴露鞅$(Y_i)$的闭式表达，并证明$|Y_i - Y_{i-1}| \le i - 1$。这些步骤下，@thm:expo-bounded-differences给出了什么？
:::

::: exercise exr:expo-from-azuma {level=2}
设$f$和$c_k$如@thm:expo-bounded-differences所述。利用P3的第一部分、@prop:mart-azuma以及证明中的鞅$(M_k)$，得到$\mathbb{P}(Z - \mathbb{E}Z \ge t)$的一个上界。将其与$t = \lambda \sqrt{C}$处的@eq:expo-bounded-differences比较。
:::

::: exercise exr:expo-clique-windows {level=2}
使用@thm:expo-bounded-differences求$G(n, 1/2)$的团数的窗口，一次采用边暴露，一次采用顶点暴露。将两者与@thm:smm-clique-two-point比较。
:::

::: exercise exr:expo-distinct-values {level=2}
设 $\xi_1, \dots, \xi_N$ 在 $[K]$ 上独立且均匀分布，设 $X$ 为其中不同取值的个数。证明 $X$ 是可验证的，并且改变一个 $\xi_i$ 会使 $X$ 至多改变 1。@cor:expo-median 对 $X$ 有何贡献？
:::

::: exercise exr:expo-lis-compute {level=2 compute=true}
对$L_n$抽样 400 次，分别取$n = 10^3$、$10^4$和$10^5$，抽样时使用@alg:expo-patience的长度。输出均值、中位数和样本标准差，并把标准差分别除以$n^{1/4}$和$n^{1/6}$。哪个尺度适合这些样本？
:::

::: exercise exr:expo-lean-azuma {level=2 lean=true}
在 Lean 中使用 Mathlib，证明 Azuma 不等式和霍夫丁不等式在每一步使用同一参数$c$的情形。证明：若$Y_0$成立，且后续每一步在给定过去的情况下，其矩母函数都是参数为$c$的亚高斯矩母函数，则$\mathbb{P}(\sum_{i < n} Y_i \ge s) \le \exp(-s^2/(2nc))$对$s \ge 0$成立。使用`ProbabilityTheory.measure_sum_ge_le_of_hasCondSubgaussianMGF`。
:::

::: exercise exr:expo-cube-half {level=2}
设$n$为偶数，设$A \subseteq \{0, 1\}^n$为至多含$n/2$个1的点的集合。证明$A$至少有$2^{n-1}$个点，且$d_H(x, A) = \max(0, |x| - n/2)$，其中$|x|$是1的个数。利用霍夫丁不等式（P1，@thm:hoeffding）求出满足$\mathbb{P}(d_H(\xi, A) \ge r) \le \varepsilon$的半径$r$，并与@thm:expo-cube的半径比较。
:::

::: exercise exr:expo-five-values {level=3}
设$k \ge 3$，$\alpha > 1/2 + 1/k$，$c > 0$，$p = n^{-\alpha}$。证明：以高概率，从$G(n, p)$中任取至多$c\sqrt{n}$个顶点，由它们导出的子图是$k$可着色的。由此推得，当$\alpha > 3/4$时，$G(n, p)$的色数以高概率取五个连续值之一。
:::

::: exercise exr:expo-talagrand-hamming {level=3}
证明 $d_T(x, A) \ge d_H(x, A)/\sqrt{N}$。从 @thm:expo-talagrand 推导出形式如 @thm:expo-cube 的界，并比较两个半径。
:::

::: exercise exr:expo-lcs-talagrand {level=3}
设$r \ge 1$，修改@def:expo-certifiable，使得集合$I$满足$|I| \le rs$。证明此时@thm:expo-certifiable成立，其中用$t\sqrt{rb}$代替$t\sqrt{b}$。把这一结论用于$r = 2$，取两个在有限字母表上、长度为$n$的独立均匀随机字的最长公共子序列长度，并与 P3 的@exr:mart-azuma-lcs比较。
:::

::: exercise exr:expo-matching {level=3}
设$\nu$为$G(n, p)$中不相交边的最大数量。证明$\nu$作为对偶指示变量的函数是可验证的且具有边Lipschitz性质。对于$p = n^{-3/2}$，比较@cor:expo-median的窗口与@cor:expo-graph-lipschitz的窗口。
:::

::: exercise exr:expo-bounded-values {level=4 source=shamirspencer1987}
阅读 Shamir 和 Spencer 的论文。找出 $1/2 < \alpha \le 5/6$ 对 $\chi(G(n, n^{-\alpha}))$ 的取值个数的界限，并说明 @thm:expo-shamir-spencer 证明过程中哪一步发生了变化。
:::

::: exercise exr:expo-talagrand-general {level=4 source=talagrand1995}
阅读塔拉格兰的论文。在一般概率空间乘积的情形下，找出其中@thm:expo-talagrand的表达形式，并将其证明与本章的证明进行比较。
:::
