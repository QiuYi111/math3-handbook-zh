---
title: 答案与解法
---

## 自我检测

::: answer chk:lll-opening
1. 没有边时，每个$J_i$是$[n] \setminus \{i\}$。如果事件相互独立，则$\mathbb{P}(A_i \cap \bigcap_{j \in K} C_j) = \mathbb{P}(A_i) \prod_{j \in K} \mathbb{P}(C_j) = \mathbb{P}(A_i) \, \mathbb{P}(\bigcap_{j \in K} C_j)$由@prop:cp-independent-complements得出。反之，如果每个$A_i$与其他事件相互独立，则对$T = \{i_1, \dots, i_r\}$有$\mathbb{P}(\bigcap_{j \in T} A_j) = \mathbb{P}(A_{i_1}) \, \mathbb{P}(\bigcap_{j \in T \setminus \{i_1\}} A_j)$，对$r$进行归纳可得乘积。
2. $A_1$属于第一行。它与两个列、一条对角线以及其他任何行共享一个点。因此$A_1$与$\{A_2, A_6\}$相互独立。
3. 四条边覆盖边界上的8个点，相邻的边共用一个顶点。因此，四条边都单色当且仅当这8个点同色，概率为$2 \cdot 2^{-8} = 2^{-7}$。乘积为$(1/4)^4 = 2^{-8}$，取其一半。这些事件并非互不相容。
:::

::: answer chk:lll-statement
1. 上界估计需要$100/40 < 1$，以及$100/40 = 2.5$，因此不成立。@cor:lll-symmetric需要$e \cdot (1/40) \cdot 9 \le 1$，以及$9e/40 \approx 0.61$，因此适用。
2. 在（b）的证明中，除以了因子$1 - x_j$，这些因子必须为正。相同的因子在（a）中给出$\mathbb{P}(C_S) > 0$，因此（b）中的条件概率是有定义的。最后一行使用了它来得到@eq:lll-product中的严格不等式。
3. 然后 $\mathbb{P}(A \cup B) = 0.6$，所以 $\mathbb{P}(A \cap B) = 0$。取10个等可能的点，$A = \{1, 2, 3\}$ 和 $B = \{4, 5, 6\}$。以相等权重 $x$ 时，条件为 $0.3 \le x (1 - x)$，但 $x (1 - x) \le 1/4$。因此 @thm:lll-general 没有提供信息，尽管 $\mathbb{P}(A^c \cap B^c) = 0.4$。
:::

::: answer chk:lll-property-b
1. $e(d + 1) \le 32$表示$d + 1 \le 11.77$，因此$d \le 10$。
2. 当其每一个$k$字面项为假时，该子句被违反。每个字面项为假的概率是$1/2$，而$k$个变量互不相同，因此这些事件相互独立。包含$x_1$和$\neg x_1$的子句始终为真，因此可以删除。
3. 并集界所需边数少于$2^{4} = 16$，因此@thm:fmm-property-b-lower不适用。@thm:lll-property-b需要$e \cdot 5 \approx 13.6 \le 16$，因此适用。
:::

::: answer chk:lll-ramsey
1. 对于$k = 4$和$n \ge 4$我们有$\binom{n}{2} \ge 6$，所以@eq:lll-ramsey的左边至少为$e \cdot 37 \cdot 2^{-5} \approx 3.1 > 1$。
2. 有 $N = \binom{n}{k}$ 个事件 $B_S$，每个事件几乎都与它们相邻。因子 $(1 - z)^N$ 接近 $e^{-zN}$，因此只有当 $z$ 的数量级为 $1/N$ 或更小时，它才远离 0。事件 $B_S$ 非常稀少，因此这个小权重仍然足够。
3. 公差为$r$的等差数列有$n - (k - 1) r$种可能的首项。当$R = \lfloor (n - 1)/(k - 1) \rfloor$时，这个数值是$f(R) = R n - (k - 1) R (R + 1)/2$。作为实数$R$的函数，$f$在$R = n/(k - 1) - 1/2$处取得最大值，最大值为$(n - (k - 1)/2)^2/(2(k - 1)) = n^2/(2(k - 1)) - n/2 + (k - 1)/8$。对于$n > (k - 1)/4$，该值小于$n^2/(2(k - 1))$。因此，单色等差数列的平均数量小于$n^2 2^{1 - k}/(2(k - 1)) = n^2/((k - 1) 2^k)$。当$n = \lfloor \sqrt{(k - 1) 2^k} \rfloor$时，它小于1，因此存在一种$[n]$的染色方式，使得其中没有单色等差数列，且$W(k) > n$。由于$W(k)$是整数，故$W(k) > \sqrt{(k - 1) 2^k}$。
:::

::: answer chk:lll-colorings
1. $|L(v)| \ge 6e \approx 16.3$，因此17种颜色的列表就足够了。
2. 删除弧不会增加入度，且可以使每个出度恰好为 $\delta$。较小图中的一个环是 $D$ 的一个环。
3. 两个事件都取决于$u$的颜色。如果$\delta = 1$，$N^+(v) = \{u\}$和$N^+(u) = \{v\}$，那么$A_v$和$A_u$是同一个事件“$u$和$v$有一种颜色”，概率为$1/2$，且$\mathbb{P}(A_v \cap A_u) = 1/2 \ne 1/4$。
:::

::: answer chk:lll-moser-tardos
1. 以$x_i = 1/21$而言，界限@eq:lll-moser-tardos在平均意义上为$5000 \cdot (1/21)/(20/21) = 5000/20 = 250$次重采样。
2. $A_4$靠近根节点$A_3$，因此第7步变为深度为1的根节点的子节点。树的其余部分也随之改变：第4步现在位于这个新顶点之下，深度为2。
3. 两个相等的标签彼此靠近，因为$i \in \Gamma(i) \cup \{i\}$。根据事实2，同一深度上的顶点具有不靠近的标签。
:::

::: answer chk:lll-beyond
1. 两个细胞的事件并不与远处的事件相互独立，因此事件的依赖图必须连接任意两个事件。其度数远远过大。
2. 是的：$(100 - 1)/(4e) \approx 9.1 \ge 9$。
3. 随机排列的取值$\pi(1), \dots, \pi(n)$不是独立变量，而@def:lll-resampling需要独立变量。
:::

## 解与提示

::: solution exr:lll-symmetric-numbers
这里 $e \cdot 101/2^9 \approx 0.536 \le 1$。该定理允许 $d + 1 \le 2^9/e \approx 188.4$，因此 $d \le 187$。对于 $k = 11$，$d + 1 \le 2^{10}/e \approx 376.7$，所以 $d \le 375$。
:::

::: solution exr:lll-3sat-dependencies
@eq:lll-ksat问$e(d + 1) \le 8$，所以$d + 1 \le 2.94$和$d \le 1$。如果每个子句最多与另一个子句共享一个变量，则这些子句分为一组或两组，且不同组之间没有公共变量。对于一个子句，使其一个文字为真。对于两个子句$C$和$C'$，使$C$的一个文字为真。这固定了一个变量，而$C'$有三个不同的变量，因此其一个文字对应于自由变量；使其为真。不同组的选择互不干扰。
:::

::: solution exr:lll-union-fails
并界需要$m \, 2^{1 - k} < 1$，但$m \, 2^{1 - k} \ge 1$。对于局部引理，$e (2^{k - 3} + 1) \le 2^{k - 1}$意味着$e (1/4 + 2^{1 - k}) \le 1$，而对于$k \ge 5$，左边至多为$e (1/4 + 1/16) \approx 0.85$。对于$d = 2^{k - 2}$，我们得到$e (2^{k - 2} + 1)/2^{k - 1} > e/2 > 1$。
:::

::: solution exr:lll-ramsey-numbers
直接搜索得到 $n = 96$ 对于 $k = 10$，以及 $n = 7739$ 对于 $k = 20$。@ex:lll-ramsey-twenty 得到 104 和 7753。计数 $\binom{k}{2} \binom{n}{k - 2}$ 统计一个与给定图形共享 $i$ 个顶点的集合，共计 $\binom{i}{2}$ 次。因此它大于精确值 $d$，而最大的 $n$ 更小。
:::

::: solution exr:lll-even-cycle-regular
条件是 $e (\delta^2 + 1) 2^{-\delta} \le 1$。对于 $\delta = 8$，它是 $e \cdot 65/256 \approx 0.69$。对于 $\delta = 7$，它是 $e \cdot 50/128 \approx 1.06$，而对于 $\delta = 1, \dots, 6$，值为 $2.72$、$3.40$、$3.40$、$2.89$、$2.21$ 和 $1.57$。因此最小的 $\delta$ 是 8。
:::

::: solution exr:lll-erdos-lovasz-condition
由于$d \ge 1$、$p \le 1/4$和$x = 2p \le 1/2 < 1$。每个$\Gamma(i)$至多有$d$个元素，因此由伯努利不等式
$$ x \prod_{j \in \Gamma(i)} (1 - x) \ge 2p (1 - 2p)^d \ge 2p (1 - 2pd) \ge 2p \cdot \frac{1}{2} = p \ge \mathbb{P}(A_i) . $$
所以@eq:lll-general成立，而@thm:lll-general得出该结论。
:::

::: solution exr:lll-property-b-degree
每条边的$k$顶点最多位于$\Delta - 1$条其他边上，因此每条边最多与$k(\Delta - 1)$条其他边相交。应用@thm:lll-property-b与$d = k (\Delta - 1)$。对于$k = 10$，条件是$10 \Delta - 9 \le 512/e \approx 188.4$，因此为$\Delta \le 19$。
:::

::: solution exr:lll-ksat-variable-degree
每个变量最多出现在$\ell \le 2^k/(ek)$个子句中。每个子句中的$k$个变量最多分别出现在$\ell - 1$个其他子句中，因此$d \le k (\ell - 1)$。于是$e (d + 1) \le e \, k \ell \le 2^k$，且@thm:lll-ksat成立。对于$k = 2$和$k = 3$，界限$2^k/(ek)$小于1，因此没有变量出现，公式没有子句；它是可满足的。
:::

::: solution exr:lll-vdw-colors
设$n$为右边的整数，用$r$种颜色独立且均匀地对$[n]$进行着色。一个进制是单色的概率为$r \cdot r^{-k} = r^{1 - k}$。命题@prop:lll-van-der-waerden的证明过程中的计数与颜色无关，因此$d + 1 < k^2 n/(k - 1)$，且
$$ e \, r^{1 - k} (d + 1) < \frac{e k^2 n}{r^{k - 1} (k - 1)} \le 1 . $$
@cor:lll-symmetric给出了$[n]$的一种着色，其中不存在单色的$k$项等差数列。
:::

::: solution exr:lll-sharpness
在$[d + 1]$和$A_i = \{i\}$上取均匀概率。包含$[d + 1]$个顶点的完全图是事件的依赖图，其最大度为$d$和$\mathbb{P}(A_i) = 1/(d + 1)$。其中一个事件总是发生，但$p (d + 1) = 1$。因此条件$p (d + 1) \le 1$不足以成立。
:::

::: solution exr:lll-resample-compute
测验`TestResampleScan`在`examples/D4/locallemma/locallemma_test.go`中完成此项计算。对每个$m$，它构建一个超图，包含`RandomHypergraph(2m, m, 8, 6, rng)`和生成器`rand.NewPCG(m, 0)`。它使用生成器`rand.NewPCG(seed, 0)`对种子1到100运行`ColorHypergraph`。它验证$d \le 40$，因此$e \cdot 2^{-7} (d + 1) \le e \cdot 41/128 \approx 0.87 \le 1$，即每种染色都是合适的，并且均值低于$m/d$。输出如下。

| $m$ | $d$ | 平均值 | $m/128$ | $m/d$ |
| --- | --- | --- | --- | --- |
| 100 | 34 | 0.90 | 0.78 | 2.94 |
| 200 | 35 | 1.77 | 1.56 | 5.71 |
| 400 | 37 | 3.08 | 3.13 | 10.81 |
| 800 | 38 | 6.34 | 6.25 | 21.05 |
| 1600 | 40 | 13.71 | 12.50 | 40.00 |

平均值接近$m/128$，即初始时单色边的平均数量，约为上限的三分之一。@fig:lll-resample-count使用了Python的随机数，因此其超图和平均值略有不同。
:::

::: solution exr:lll-lean-exp
Mathlib 有 `Real.one_sub_le_exp_neg`。借助 $x = -1/d$ 可得 $1 + 1/d \le e^{1/d}$。两边均为正数，因此 $d$ 次幂保持顺序，且 $(e^{1/d})^d = e$。

```lean
import Mathlib.Analysis.Complex.Exponential

open Real

example (x : ℝ) : 1 - x ≤ exp (-x) :=
  one_sub_le_exp_neg x

example (d : ℕ) (hd : 0 < d) : (1 + 1 / (d : ℝ)) ^ d ≤ exp 1 := by
  have h : 1 + 1 / (d : ℝ) ≤ exp (1 / d) := by
    simpa using one_sub_le_exp_neg (-(1 / (d : ℝ)))
  calc (1 + 1 / (d : ℝ)) ^ d ≤ exp (1 / d) ^ d := by gcongr
    _ = exp 1 := by
      rw [← exp_nat_mul]
      congr 1
      field_simp
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: hint exr:lll-conditional
设 $R = [n] \setminus T$，并将 $C_S$如 @thm:lll-general的证明中所示写出。则 $\mathbb{P}(B \mid C_{[n]}) \le \mathbb{P}(B \cap C_R)/\mathbb{P}(C_{[n]}) = \mathbb{P}(B) \, \mathbb{P}(C_R)/\mathbb{P}(C_{[n]})$。利用乘法法则及证明中的（b）项，从下方对 $\mathbb{P}(C_{[n]} \mid C_R)$进行估计。
:::

::: hint exr:lll-list-coloring-resampling
使用证明@thm:lll-list-coloring中的事件，将列表切割为$\ell = \lceil 2ed \rceil$种颜色。事件总数至多为$n \ell d/2$个，每个事件至多有$D = 2\ell d - 2$个邻居。在$x_i = 1/(D + 1)$中，@eq:lll-moser-tardos平均最多产生$(n \ell d/2)/D$次重采样，而$\ell d \ge 2$产生$D \ge \ell d$次。
:::

::: hint exr:lll-even-cycle-mod-k
用$\mathbb{Z}_k$给顶点着色，设$A_v$为事件：$v$的任意出邻点都不具有颜色$c(v) + 1$。该事件的概率为$(1 - 1/k)^\delta$，且证明@prop:lll-even-cycle的依赖图仍然有效。若$A_v$没有发生，则沿颜色增加 1 的弧行走。这样得到的行走中，任何环的长度都能被$k$整除。
:::

::: hint exr:lll-witness-path
没有其他事件，因此$\tau(t)$是标记为$A$的$t$个顶点的一条路径。每次重采样都会抽到新的值，因此重采样的次数$N$满足$\mathbb{P}(N \ge r) = p^r$，且$\mathbb{E} N = p/(1 - p)$。当满足$x = p$时，条件@eq:lll-general成立，且界$x/(1 - x)$保持不变。对于发生在不相交变量上的两个事件，一个事件的重采样不会影响另一个事件，且该界再次精确成立。
:::

::: hint exr:lll-erdos-lovasz-paper
形如$4 p d \le 1$的@exr:lll-erdos-lovasz-condition，在$p = 2^{1 - k}$时给出$d \le 2^{k - 3}$。@thm:lll-property-b允许$d \le 2^{k - 1}/e - 1$，它大约大$4/e$倍。
:::

::: hint exr:lll-moser-tardos-paper
@lem:lll-witness-tree与@thm:lll-moser-tardos的证明不使用该规则，只用到它不考察未来的抽样。在并行形式中，每轮重新抽样一组“成立事件”构成的极大集合，且其中任意两个事件都不相邻。证明：在第$t$轮被重新抽样的事件，其见证树深度至少为$t - 1$。于是，一个留有余量的条件能使深度很大的树不太可能出现。
:::
