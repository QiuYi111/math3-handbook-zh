---
title: 练习
---

::: exercise exr:dsc-subsets-four {level=1}
设$\mathcal{S}$为$[4]$的15个非空子集构成的系统。证明$\operatorname{disc}(\mathcal{S}) = 2$。然后证明$[n]$的所有非空子集构成的系统的偏差为$\lceil n/2 \rceil$。
:::

::: exercise exr:dsc-set-sums {level=1}
设 $n = 6$，并考虑集合 $S_1 = \{1, 2, 3\}$、$S_2 = \{2, 4, 6\}$、$S_3 = \{1, 4, 5\}$ 和 $S_4 = \{3, 5, 6\}$，设 $\chi = (1, -1, -1, 1, 1, -1)$。计算四个和 $\chi(S_i)$ 与 $\operatorname{disc}(\mathcal{S}, \chi)$。找出一种色差为 1 的着色方案，并证明不存在色差为 0 的着色方案。
:::

::: exercise exr:dsc-sylvester-four {level=1}
写出萨维斯特矩阵 $H_4$，并验证 $H_4^{\mathsf T} H_4 = 4 I$。找出四组 @thm:dsc-hadamard-lower，并说明它们的偏差为 2。该定理给出的界限是什么？
:::

::: exercise exr:dsc-progression-count {level=1}
列出$[5]$中的等差数列，并验证共有22个。证明$[n]$中任意两点构成等差数列，因此$\mathcal{P}_n$至少包含$n(n - 1)/2$组两点。
:::

::: exercise exr:dsc-binary-numbers {level=1}
计算$h(0.1)$和$h(0.2)$（保留三位小数），并找出满足$0.6 n - 1 > 0.469 n$的最小$n$。将$\{-1, 1\}^{20}$中到给定点汉明距离至多为2的点数，与@prop:dsc-binomial-sum的界$2^{20 h(0.1)}$进行比较。
:::

::: exercise exr:dsc-random-small-sets {level=2}
设$\mathcal{S}$是一个由$m \ge 1$个集合组成的系统，每个集合至多有$s \ge 1$个点。证明$\operatorname{disc}(\mathcal{S}) \le \sqrt{2 s \ln(2m)}$。计算$m = 10^6$个集合、每个集合至多100个点时的界，并与$n = 10^6$个点时的界@thm:dsc-random进行比较。
:::

::: exercise exr:dsc-binomial-lower {level=2}
设 $0 < \alpha < 1$，设 $k = \alpha n$为整数。证明
$$ \binom{n}{k} \ge \frac{2^{h(\alpha) n}}{n + 1} . $$
证明参数为$n$和$\alpha$的二项分布在$k$处取得最大值。这对@prop:dsc-binomial-sum说明了什么？
:::

::: exercise exr:dsc-hadamard-weak {level=2}
在@thm:dsc-hadamard-lower的证明中，只用$(s + x_1)^2 \ge 0$代替奇偶性步骤。证明某个集合满足$\lvert \chi(S_i) \rvert \ge \sqrt{n - 1}/2$，且对$n \ge 1$有$\sqrt{n - 1}/2 \ge (\sqrt{n} - 1)/2$。对于 Sylvester 矩阵$H_8$，由@thm:dsc-hadamard-lower以及偏差是整数这一事实，能得出哪个下界？
:::

::: exercise exr:dsc-disc-lindisc {level=2}
设$S_1 = [n]$，取$n \ge 1$，求$\operatorname{disc}$、$\operatorname{herdisc}$和$\operatorname{lindisc}$。证明在@def:dsc-hereditary之后，界$\operatorname{disc} \le \operatorname{lindisc}$和$\operatorname{disc} \le \operatorname{herdisc}$都可以是严格的。同时证明，每个含有非空集合的系统都满足$\operatorname{lindisc}(\mathcal{S}) \ge 1$。
:::

::: exercise exr:dsc-lindisc-start {level=2}
设 $H = \operatorname{herdisc}(\mathcal{S})$，且设 $w$的元素属于 $\{-1, -1/2, 0, 1/2, 1\}$。求 $x \in \{-1, 1\}^n$，使得对每个 $i$满足 $\lvert \sum_{j \in S_i} (x_j - w_j) \rvert \le 3H/2$，并进行点的$w_j = \pm 1/2$种着色，其中仍有一个点位于 0。
:::

::: exercise exr:dsc-lean-choose {level=2 lean=true}
在 Lean 4 中使用 Mathlib，证明$\binom{n}{k} \le n^k/k!$在实数上成立，$\binom{n}{k} \le n^k$在自然数上成立。使用`Nat.choose_le_pow_div`和`Nat.choose_le_pow`。也证明$\sum_{i \le k} \binom{n}{i} \le \sum_{i \le k} n^i/i!$，并验证$\sum_{i \le 2} \binom{20}{i} = 211$。
:::

::: exercise exr:dsc-compute-walk {level=2 compute=true}
使用`examples/D4/discrepancy`中的程序，生成一个由200个集合组成的随机系统，共有200个点，集合与点之间的关联概率为$1/2$。计算20种随机着色和着色`Greedy`的偏差。该着色依次为每个点赋予颜色，使各集合和的平方和更小。对@alg:dsc-beck-fiala也做同样的操作，并对@alg:dsc-walk分别取$\gamma = 0.05$$\delta = \sqrt{n}/2$$\sqrt{n}$$2 \sqrt{n}$，每种情况使用五个种子。哪种着色效果最好？它们与@thm:dsc-random相比如何？
:::

::: exercise exr:dsc-box-count-r {level=3}
设 $r > 1$。将 @eq:dsc-box-condition改为 $\sum_i \mathbb{E}[\log_2 (1/w_i(B_i))] \le cn/r$。证明某个盒子至少包含 $(1 - 1/r) \, 2^{(1 - c) n}$种着色。验证 $r = 2$得到 @prop:dsc-box-count。
:::

::: exercise exr:dsc-partial-fifth {level=3}
设$n \ge 13$、$m \ge 1$和$\lambda \ge 2$，以及$m \, e^{-\lambda^2/2} (\lambda^2/\ln 2 + 6) \le n/10$。证明一个包含$m$个集合、在$n$个点上的系统，具有至少$n/5$个染色点，并且对每个$i$都有$\lvert y(S_i) \rvert < \lambda \sqrt{n}$。使用$h(0.2) < 0.722$。
:::

::: exercise exr:dsc-beck-fiala-lindisc {level=3}
设每个点至多属于$t \ge 1$个集合。从$w \in [-1, 1]^n$开始运行@thm:dsc-beck-fiala的浮动着色，对活跃集合采用规则$x(S) = w(S)$。证明该过程最终得到一种着色$x$，使得每个集合$S$都满足$\lvert \sum_{j \in S} (x_j - w_j) \rvert < 2t$。由此推出$\operatorname{lindisc}(\mathcal{S}) < 2t$。并与@thm:dsc-beck-fiala和@thm:dsc-lindisc合起来给出的界进行比较。
:::

::: exercise exr:dsc-intervals {level=3}
设$\mathcal{S}$为$[n]$的区间系统。证明$\operatorname{lindisc}(\mathcal{S}) \le 2$无需@thm:dsc-lindisc。对于$w \in [-1, 1]^n$，依次选取$x_1, x_2, \dots$，使得每一个和$P_k = \sum_{j \le k} (x_j - w_j)$位于$[-1, 1]$内。也找出一个向量$w$以说明$\operatorname{lindisc}(\mathcal{S}) \ge 1$。
:::

::: exercise exr:dsc-six {level=4 source=spencer1985}
在@thm:dsc-spencer的证明中，在$m = n$时对$\lambda_j \ge 2$的各轮使用@exr:dsc-partial-fifth，其中在第$j$轮使用练习题所允许的最小值。证明当$n$足够大时，$n$个点上的$n$个集合的偏差小于$40 \sqrt{n}$。
:::

::: exercise exr:dsc-beck-fiala-matrix {level=4 source=beckfiala1981}
设$A$是一个实$m \times n$矩阵，它的每一列向量都满足$\sum_i \lvert a_{ij} \rvert \le 1$。证明对每个$w \in [-1, 1]^n$，存在$x \in \{-1, 1\}^n$，使得对每个$i$都有$\lvert (A (x - w))_i \rvert < 2$。由此推出@thm:dsc-beck-fiala。
:::
