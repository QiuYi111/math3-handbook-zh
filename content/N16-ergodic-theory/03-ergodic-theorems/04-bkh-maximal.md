---
title: 最大遍历定理
---

在$L^2$中收敛是说，$A_N f$在一个大集合上接近其极限，但这个集合可能随$N$而变。要得到几乎每个点处的极限，必须同时控制所有$N$。所以我们问：某个平均较大的点所成的集合有多大。

::: theorem thm:bkh-maximal (最大遍历定理)
设$f \in L^1(\mu)$为实数，且设$E = \{ x : \sup_{N \ge 1} A_N f(x) > 0 \}$。则
$$ \int_E f \, d\mu \ge 0 . $$ {#eq:bkh-maximal}
:::

这是**最大遍历定理**。证明出自Garsia的[@garsia1965]。它仅使用了$f \mapsto f \circ T$保持顺序和积分这一性质，因此$T$无需可逆或遍历。

::: proof
设 $M_N = \max(S_0 f, S_1 f, \dots, S_N f)$。这个函数是可积的，且 $M_N \ge S_0 f = 0$。设 $E_N = \{ M_N > 0 \}$。对于 $1 \le n \le N$，我们有
$$ S_n f = f + (S_{n-1} f) \circ T \le f + M_N \circ T . $$
在$E_N$中的点处，最大$M_N$是$S_1 f, \dots, S_N f$中的一个数。所以在$E_N$上有$M_N \le f + M_N \circ T$，且
$$ \int_{E_N} f \, d\mu \ge \int_{E_N} M_N \, d\mu - \int_{E_N} M_N \circ T \, d\mu \ge \int_X M_N \, d\mu - \int_X M_N \circ T \, d\mu = 0 . $$
第二步用到$M_N = 0$在$E_N$外成立，以及$M_N \circ T \ge 0$处处成立。最后一步用@prop:mps-integral。集合$E_N$递增到$E$，且$\lvert f \rvert$是可积上界。由控制收敛定理，$\int_{E_N} f \, d\mu \to \int_E f \, d\mu$。
:::

这个定理有一幅图。沿着一条轨道走，画出和$S_0 f(x), S_1 f(x), \dots$。由@eq:bkh-cocycle，点$T^n x$属于$E$当且仅当对某个$m > n$有$S_m f(x) > S_n f(x)$：后面某个和更大。@fig:bkh-maximal标出这些时刻。它们组成若干块。设一块已标时刻从$a$开始，$b$是它之后第一个未标的时刻。我们断言$S_b f(x) > S_a f(x)$。设$m$是$[a, b]$中使和在区间内取最大值的最后时刻。若$m < b$，则$m$已标，所以后面某个和大于$S_m f(x)$。由$m$的选取，这个和出现在$b$之后，并且大于$S_b f(x)$。这就会标出$b$。所以$m = b$。由于$a$已标，后面某个和大于$S_a f(x)$。无论这个和出现在$b$之前还是$b$之后，它都不超过$S_b f(x)$。

所以$f$的值在$E$中每个已结束的时间块上之和为正。这就是它在$E$上的积分非负的原因。

::: figure fig:bkh-maximal {fig=n16-bkh-maximal width=0.95}
沿一条轨道的和$S_n f(x)$。若某个后续和更大，则时刻$n$被标记。在每个标记时刻块上，和递增。
:::

::: corollary cor:bkh-weak-bound (最大平均值的弱上界)
设 $f \in L^1(\mu)$ 和 $\lambda > 0$。则
$$ \mu \Big\{ \sup_{N \ge 1} \lvert A_N f \rvert > \lambda \Big\} \le \frac{\lVert f \rVert_1}{\lambda} . $$ {#eq:bkh-weak-bound}
:::

::: proof
由于$\lvert A_N f \rvert \le A_N \lvert f \rvert$，可取$f \ge 0$。对$f - \lambda$应用@thm:bkh-maximal。这里$A_N(f - \lambda) = A_N f - \lambda$，所以$E = \{ \sup_N A_N f > \lambda \}$，且$0 \le \int_E (f - \lambda) \, d\mu \le \lVert f \rVert_1 - \lambda \mu(E)$。
:::

对固定的$N$，这是马尔可夫不等式（@prop:lint-markov）。推论对所有$N$同时给出同样的界。其形式类似哈代–利特尔伍德不等式（@thm:ldiff-maximal-inequality），后者对球取平均，常数是$3^n$而非$1$。

::: example ex:bkh-weak-sharp (上限被达到)
设$T$是$\mathbb{Z}/k$上的循环步$j \mapsto j + 1$，每点测度为$\frac1k$，并设$f = 1_{\{0\}}$。$-i$在$0 \le i < k$下的轨道首次到达$0$的时刻为$i$，所以其最大平均值为$\frac{1}{i + 1}$。对$\lambda < \frac1k$，@eq:bkh-weak-bound中的集合是整个空间；当$\lambda \to \frac1k$时，界$\frac{1}{k \lambda}$趋于$1$。常数$1$不能更小。
:::

::: check chk:bkh-maximal
1. 给出一个系统及@thm:bkh-maximal中的$f$，使$\int_E f \, d\mu = 0$且$\mu(E) = 1$；或证明这不可能。
2. 在证明中，为什么是$\int_{E_N} M_N \circ T \, d\mu \le \int_X M_N \, d\mu$？
3. 对于哪些$\lambda$，@eq:bkh-weak-bound没有说明？
:::
