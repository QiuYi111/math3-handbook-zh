---
title: 答案与解法
---

## 自我检测

::: answer chk:kkc-opening
1. 极小元是所有大小为$3$的$4$元集合，所以$\ell(\mathcal{F}) = 3$。随机集合属于$\mathcal{F}$，当且仅当它恰好有$3$个或$4$个点，所以$\mu_p(\mathcal{F}) = 4 p^3 (1 - p) + p^4 = 4 p^3 - 3 p^4$。
2. 当$\mathcal{F} = \emptyset$时，对每个$p$都有$\mu_p(\mathcal{F}) = 0$；当$\mathcal{F} = \mathcal{P}(X)$时，有$\mu_p(\mathcal{F}) = 1$。这两种情况下都没有$p$取到值$1/2$。
3. 这里$\mu_p(\mathcal{F}) = p^N$，其中$N = |X|$，所以$p_c(\mathcal{F}) = 2^{-1/N}$。唯一的极小元是$X$，所以$\ell(\mathcal{F}) = N$。
:::

::: answer chk:kkc-expectation
1. 最小元素是$3$对。一个覆盖必须在每一对中取一个元素。用$3$对组成的覆盖花费$3 p^2$，覆盖$\{\{1\}, \{2\}\}$花费$2p$，混合覆盖$\{\{1\}, \{2, 3\}\}$花费$p + p^2$。当$p$接近$0.4$时，最便宜的是$3 p^2$，而$3 p^2 = 1/2$给出$q(\mathcal{F}) = 1/\sqrt{6} \approx 0.4082$。此外，还有$\mu_p(\mathcal{F}) = 3 p^2 - 2 p^3$，以及$p_c(\mathcal{F}) = 1/2$。
2. 空集在每个$p$处的成本为$p^0 = 1 > 1/2$。因此，以$\emptyset$为成员的覆盖，其成本高于$1/2$。
3. 每个极小元素均非空，因此包含一个点。$N$个单点构成一个费用为$N p$的覆盖，其费用至多为$1/2$，适用于$p = 1/(2N)$。
:::

::: answer chk:kkc-conjecture
1. 一个点位于$6$对中的$3$对里，所以大小为$1$的集合$T$的测度是$1/2$，且$\tau \ge 1/2$。当$\tau \ge 6^{-1/2} \approx 0.408$时，一对的测度是$1/6 \le \tau^2$。更大的集合测度为$0$。所以最小的$\tau$是$1/2$。
2. 在$K_4$的每条$6$边上取$g = 1/2$，其余位置取$0$。每个完美匹配有$2$条边，所以和为$1$。在$p$处的成本是$3 p$。该函数取值$1/2$，所以它不是覆盖的指示函数。
3. 对于$T \subseteq S$，$\{ S' \in \mathcal{H} : T \subseteq S' \}$的测度是$1$，所以$\tau^{|T|} \ge 1$对$|T| = 1, \dots, s$成立，且$\tau$的最小值是$1$。该命题给出$q < 1$和$q_f \le 1$，没有新内容。事实上$q = 2^{-1/s}$。
:::

::: answer chk:kkc-park-pham
1. 对于$\ell = 1$，有$r = \lfloor \log_2 1 \rfloor + 1 = 1$，其中$\ell_0 = 1$且$\ell_1 = 0$。在这一单轮中，大小为$1$的片段进入$\mathcal{G}_1$。大小为$0$的片段意味着$W_1$含有$\mathcal{H}$中的一个成员。
2. 由于 $T \cap W = \emptyset$，我们得到 $W = Z \setminus T$。因此，数对 $(Z, T)$ 会回到 $W$。
3. 它在定理证明的第一个公式处用到。如果$W \notin \mathcal{F}$，则$\mathcal{G}$是覆盖；又因$\mathcal{F}$不是$p$-小的，其成本$C$大于$1/2$。由此得到$\mathbb{P}(W \notin \mathcal{F}) \le \mathbb{P}(C > 1/2)$。
:::

::: answer chk:kkc-consequences
1. $K_4$有$3$个哈密顿回路，每条边在其中的$2$个里。取$s = 1$、$c = 1$的公式给出$2^0 \cdot (4 - 1 - 1)! = 2$。
2. 它给出$16 (2e/4)(\lfloor \log_2 2 \rfloor + 1) = 16 e \approx 43.5$。这大于$1$，因此没有用。真值是$p_c = \sqrt{1 - 2^{-1/3}} \approx 0.4542$，来自@ex:kkc-three-families。
3. 最后一步使用了$e^{s + c} \le e^{2s}$，这需要$c \le s$。它成立，因为每个$c$部分都有边。
:::

::: answer chk:kkc-sunflowers
1. 是。前三个集合都含$1$，两两交集都是$\{1\}$。核是$\{1\}$，花瓣是$\{2, 3\}$、$\{4, 5\}$和$\{6, 7\}$。
2. 它们互不相同，且都含$x$。若$S \setminus \{x\} = S' \setminus \{x\}$，则$S = S'$，因为两者都含$x$。
3. 超过$r - 1$个互不相同的单元素，其中就有$r$个两两不相交，即核为空的太阳花。由$r - 1$个点构成的集合，它的$r - 1$个单元素中没有这样的集合。所以界限$r - 1$是最优的。
:::

## 解与提示

::: solution exr:kkc-two-or-one
一个随机集位于$\mathcal{F}$中，当它包含$3$，或者它遗漏$3$且包含$1$和$2$时。因此，$\mu_p(\mathcal{F}) = p + (1 - p) p^2 = p + p^2 - p^3$，以及$p_c(\mathcal{F}) \approx 0.4030$。一个覆盖必须包含一个元素在$\{3\}$内，以及一个元素在$\{1, 2\}$内。空集的成本为$1$，所以便宜的覆盖是$\{\{3\}, \{1\}\}$，成本为$2p$，以及$\{\{3\}, \{1, 2\}\}$，成本为$p + p^2$。对于$0 < p < 1$，后者更便宜。当$p + p^2 > 1$时，即对于$p > (\sqrt{5} - 1)/2$，覆盖$\{\emptyset\}$的成本为$1$，比两者都便宜。成本$1/2$低于此范围，因此$p + p^2 = 1/2$给出$q(\mathcal{F}) = (\sqrt{3} - 1)/2 \approx 0.3660$。
:::

::: solution exr:kkc-triangles
最小元素是$4$个三角形。用$4$个三角形组成的覆盖，当$p = 1/2$时成本为$4 p^3 = 1/2$，所以$q(\mathcal{F}) \ge 1/2$。两条边$\{1, 2\}$和$\{3, 4\}$组成覆盖：每个三角形缺一个顶点，所以含$\{1, 2\}$或$\{3, 4\}$。当$p = 1/4$时成本为$2p = 1/2$。@alg:kkc-expectation-threshold中的程序恰好给出$q(\mathcal{F}) = 1/2$。各大小的集合给出$\mu_p(\mathcal{F}) = 4 p^3 (1 - p)^3 + 12 p^4 (1 - p)^2 + 6 p^5 (1 - p) + p^6$，以及$p_c(\mathcal{F}) \approx 0.5795$。
:::

::: solution exr:kkc-find-sunflower
集合$\{1, 3, 6\}$、$\{2, 5, 7\}$和$\{4, 8, 9\}$两两不相交，所以它们组成核为空的太阳花。在$35$个三元组中搜索，如@alg:kkc-sunflower所述，没有找到别的。该定理要求多于$3! \cdot 2^3 = 48$个集合，所以对$7$个集合没有结论。
:::

::: solution exr:kkc-pm-four
这些是$\mathcal{F}_3$在@ex:kkc-three-families中的最小元素。每条边在$3$个匹配中的$1$个里，所以含一条边的集合$T$测度为$1/3$。含两条边的集合，若为匹配测度为$1/3$，否则为$0$。更大的集合测度为$0$。条件是$1/3 \le \tau$和$1/3 \le \tau^2$，所以$\tau$的最小值是$1/\sqrt{3} \approx 0.5774$。该命题给出$q < 0.5774$和$q_f \le 0.5774$。真值$q = 1/\sqrt{6} \approx 0.4082$小了$\sqrt{2}$倍。
:::

::: solution exr:kkc-rounds-ten
界限是 $10, 5, 2, 1, 0$，所以 $r = 4$，确实 $2^3 \le 10 < 2^4$。界限是 $(2^{-10} + 2^{-5} + 2^{-2} + 2^{-1})/4 \approx 0.1956$。对于 $\rho = 0.1$，$p' = 1 - 0.9^4 = 0.3439$，和 $r \rho = 0.4$。
:::

::: solution exr:kkc-cover-cost
设$\mathcal{G}$为一个覆盖。如同证明@thm:kkc-q-le-pc一样，联合界限给出$\mu_p(\mathcal{F}) \le \sum_{T \in \mathcal{G}} p^{|T|}$。取所有覆盖中的最小代价。若$\mathcal{F}$是$p$-小的，则$c(p) \le 1/2$，因此$\mu_p(\mathcal{F}) \le 1/2$，这就是定理。对于包含$A$的集合，这些集合非空，因为$\mathcal{F}$是非平凡的，故$\mu_p(\mathcal{F}) = p^{|A|}$。一个覆盖包含一个成员$T \subseteq A$，其代价为$p^{|T|} \ge p^{|A|}$，且覆盖$\{A\}$的代价为$p^{|A|}$。所以$c(p) = p^{|A|} = \mu_p(\mathcal{F})$。
:::

::: solution exr:kkc-rows-m
极小元素是$n^m$个横截集，每个$m$个点，所以$\ell(\mathcal{F}) = m$。第一行是成本为$n p$的覆盖，所以$q \ge 1/(2n)$。如@prop:kkc-log-gap的证明那样，随机一致取横截集，当$p = 1/n$时，每个覆盖的成本至少为$1$，所以$q < 1/n$。

各行互不相交，所以$\mu_p(\mathcal{F}) = \big( 1 - (1 - p)^n \big)^m$，且$p = p_c$解$(1 - p)^n = a$，其中$a = 1 - 2^{-1/m} \le (\ln 2)/m$。由$\ln(1 - p) \ge -p/(1 - p)$得到$a \ge e^{-n p_c/(1 - p_c)}$。所以$n p_c / (1 - p_c) \ge \ln(1/a) \ge L$，且$p_c \ge L/(n + L)$。

对于$m = n^3$，有$\ell = n^3$和$L = 3 \ln n - \ln \ln 2$。于是$p_c / q > n L/(n + L)$，当$n$大时约为$3 \ln n = \ln \ell$。所以比值的增长像$\ln \ell$，这是帕克–范定理所允许的。
:::

::: solution exr:kkc-erdos-rado-most
对族$\mathcal{A}$中的每个集合$S$，添加$w - |S|$个新点，不同集合的新点不同。新集合$S^+$互不相同且大小为$w$，所以由@thm:kkc-erdos-rado，某些$S_1^+, \dots, S_r^+$组成核为$K$的太阳花。$S_i^+$的新点不在其他集合中，所以$S_i^+ \cap S_j^+ = S_i \cap S_j$。因此$S_1, \dots, S_r$互不相同，且任意两个的交集都等于$K$。
:::

::: solution exr:kkc-sunflower-graph
取一个最大匹配$M$。若它有$r$条边，则已完成。否则它至多有$r - 1$条边，其至多$2(r - 1)$个顶点覆盖每条边，否则$M$就不是最大的。所以有顶点覆盖多于$2(r - 1)^2 / (2(r - 1)) = r - 1$条边，即至少$r$条。在$K_{r-1, r-1}$中，每个顶点的度为$r - 1$，每个匹配至多有$r - 1$条边，每一部分每个顶点各取一条。
:::

::: solution exr:kkc-fixed-set
设$Y = \sum_{T \subseteq X_p} g(T)$。若$X_p \in \mathcal{F}$，则$Y \ge 1$。如@prop:kkc-fractional的证明，马尔可夫不等式给出$\mu_p(\mathcal{F}) \le \mathbb{E}[Y] = c$。若$\mathcal{F}$是弱$p$-小的，则$\mu_p(\mathcal{F}) \le 1/2$，所以$p \le p_c$，且$q_f \le p_c$。覆盖给出同成本的弱覆盖，所以$q \le q_f$。

对含$A$的集合，弱覆盖满足$\sum_{T \subseteq A} g(T) \ge 1$。其成本至少为$\sum_{T \subseteq A} g(T) \, p^{|T|} \ge p^a$；在$A$处$1$、$0$处为$g$的函数，成本为$p^a$。所以覆盖和弱覆盖的最小成本都是$p^a$，且$\mu_p = p^a$。因此$q = q_f = p_c = 2^{-1/a}$。
:::

::: solution exr:kkc-lean-upset
```lean
import Mathlib.Order.UpperLower.Basic
import Mathlib.Data.Fintype.Basic

/-- The family of the subsets of `Fin 3` that contain `{0, 1}` or `2`. -/
def kkcFamily : Set (Finset (Fin 3)) := {S | ({0, 1} : Finset (Fin 3)) ⊆ S ∨ (2 : Fin 3) ∈ S}

theorem kkcFamily_upper : IsUpperSet kkcFamily := by
  intro S T hST hS
  have h : S ⊆ T := hST
  rcases hS with h1 | h2
  · exact Or.inl (h1.trans h)
  · exact Or.inr (h h2)

theorem kkcFamily_compl_lower : IsLowerSet kkcFamilyᶜ := kkcFamily_upper.compl

/-- The same for the family generated by any finite family `G` of finite sets. -/
theorem upperClosure_isUpper {α : Type*} (G : Finset (Finset α)) :
    IsUpperSet {S : Finset α | ∃ A ∈ G, A ⊆ S} := by
  rintro S T hST ⟨A, hA, hAS⟩
  exact ⟨A, hA, hAS.trans (hST)⟩

example {α : Type*} (G : Finset (Finset α)) :
    IsLowerSet {S : Finset α | ∃ A ∈ G, A ⊆ S}ᶜ := (upperClosure_isUpper G).compl
```

代码用 Lean 4.36.0 和 Mathlib 检查。在`Finset`中，序`S ≤ T`就是关系`S ⊆ T`，所以`IsUpperSet`的假设`hST`是包含关系。
:::

::: solution exr:kkc-compute-ratio
这个检验`TestQBelowPc`做这件事：`examples/D4/thresholds/`用生成器 PCG 测试，种子为$(5, 6)$和$4$，点数到$8$。在它的$50$个族中，最大比值$p_c / (q \ln \ell)$是$1.72$，比$46.2$低$26$倍多。其他种子给出其他数。含$\{1, 2\}$的集合族给出$1/\ln 2 \approx 1.44$，见@sec:kkc-expectation的表。
:::

::: hint exr:kkc-fragment-uniform
照@lem:kkc-fragment的证明做。现在$\mathbb{E}[M_t] = |A| / \binom{N}{w}$，其中$A$是满足$|W| = w$的对$(W, T)$的集合。映射$(W, T) \mapsto (W \cup T, T)$仍是单射，其像落在满足$|Z| = w + t$且$T \subseteq S^*(Z)$的对$(Z, T)$之中。这样的对至多有$\binom{N}{w + t} \binom{m}{t}$个。
:::

::: hint exr:kkc-thirds
设$r = \lfloor \log_3 \ell \rfloor + 1$，因此$3^{r-1} \le \ell < 3^r$，$\ell_{r-1} \ge 1$和$\ell_r = 0$。第$i$轮中一个很大的片段大小为$t > \lfloor m/3 \rfloor$，所以$t \ge (m + 1)/3$，其中$m = \ell_{i-1}$。由于$(1 - \rho) p/\rho \le 1/64$，
$$ \sum_{t \ge (m + 1)/3} \binom{m}{t} 64^{-t} \le 64^{-(m + 1)/3} \, 2^m = \frac{2^{-m}}{4} . $$
其余证明不变，其中包含$p' \le r \rho = 64 r p$。当$\ell$足够大时，第一个上界约为$16 \log_2 \ell \approx 23.1 \ln \ell$乘以$q$，而新上界约为$64 \log_3 \ell \approx 58.3 \ln \ell$乘以$q$，因此减半更优。
:::

::: hint exr:kkc-hamilton-path
有$n!/2$条哈密顿路径，每条包含$\ell = n - 1$条边。设$T$为一个线性森林，有$s \ge 1$条边和$c$条路径。将每条路径收缩成一个单位，剩下$n - s$个单位。给这些单位排序，并为每条路径选定方向。这样得到$2^c (n - s)!$种顶点顺序，而每条哈密顿路径都来自其中$2$种。所以
$$ \mathbb{P}(T \subseteq P) = \frac{2^{c-1} (n - s)!}{n!/2} = \frac{2^c}{n^{\underline{s}}} \le \Big( \frac{2e}{n} \Big)^s , $$
由$c \le s$和@lem:kkc-falling，取$m = n$。然后用@cor:kkc-fknp。
:::

::: hint exr:kkc-partite-matching
一个完美匹配有$\ell = n$条边。它由$k - 1$个从$V_1$到$V_2, \dots, V_k$的双射给出，因此共有$(n!)^{k-1}$个。如果$T$是一个有$s$条边的匹配，那么包含它的完美匹配有$((n - s)!)^{k-1}$个。所以均匀随机的完美匹配$M$满足$\mathbb{P}(T \subseteq M) = (n^{\underline{s}})^{-(k-1)} \le (e/n)^{(k-1)s}$，依据@lem:kkc-falling。然后用@cor:kkc-fknp，取$\tau = (e/n)^{k-1}$。
:::

::: hint exr:kkc-epsilon
固定$p_0 > q(\mathcal{F})$，令$\rho = 16 p_0 / \varepsilon^2$，其中$16 r p_0 < \varepsilon^2$。则$(1 - \rho) p_0/\rho \le \varepsilon^2/16$，且第$i$轮的平均费用至多为
$$ \Big( \frac{\varepsilon^2}{16} \Big)^{(m + 1)/2} 2^m = \frac{\varepsilon}{4} \Big( \frac{\varepsilon}{2} \Big)^m , \qquad m = \ell_{i-1} . $$
对所有不同的$m \ge 1$求和，和小于$(\varepsilon/4)(\varepsilon/2)/(1 - \varepsilon/2) \le \varepsilon/4$。所以$\mathbb{P}(W \notin \mathcal{F}) < \varepsilon/2$，且$\mu_{p'}(\mathcal{F}) > 1 - \varepsilon/2$对$p' \le 16 r p_0/\varepsilon^2$成立。让$p_0$减小到$q(\mathcal{F})$，并利用$\mu_p(\mathcal{F})$关于$p$连续且递增。如果$p = 1$，那么$\mu_1(\mathcal{F}) = 1$。
:::

::: hint exr:kkc-duality
在$p$处，弱覆盖的最小费用是下面线性规划的最优值：最小化$\sum_T g(T) \, p^{|T|}$，满足$\sum_{T \subseteq S} g(T) \ge 1$对所有$S \in \mathcal{H}$成立，且$g \ge 0$。它的对偶是：最大化$\sum_{S \in \mathcal{H}} \lambda_S$，满足$\sum_{S \supseteq T} \lambda_S \le p^{|T|}$对每个$T$成立，且$\lambda \ge 0$。两者都可行，所以最优值相同，且大于$1/2$。令$\nu = \lambda / \sum_S \lambda_S$。则$\nu(\{ S : T \subseteq S \}) < 2 p^{|T|} \le (2p)^{|T|}$对$|T| \ge 1$成立，而$T = \emptyset$的情形是显然的。所以$\nu$是$(2p)$-散布的。

对每个$p > q_f(\mathcal{F})$，该上集不是弱$p$-小的，所以对每个这样的$p$有$\tau^* \le 2p$，且$\tau^* \le 2 q_f(\mathcal{F})$。@prop:kkc-spread-bound给出$q_f(\mathcal{F}) \le \tau$对每个出现的$\tau$成立，所以$q_f(\mathcal{F}) \le \tau^*$[@frankston2021]。
:::
