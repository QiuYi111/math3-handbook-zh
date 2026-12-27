---
title: 答案与解法
---

## 自我检测

::: answer chk:cbd-opening
1. $A_3(2, 2) = 3$，因为 $d = n$。由引理的第三部分可知，$A_2(3, 2) = A_2(2, 1) = 4$。
2. $A_2(10, 4) = A_2(9, 3) = 40$ 和 $A_2(10, 6) = A_2(9, 5) = 6$。
3. 将一个码字加到所有码字上，并不会改变任何距离，且会将该码字移动到 0。
:::

::: answer chk:cbd-singleton
1. $k \le 10 - 4 + 1 = 7$. 不存在二元线性码能达到它，因为一个二元MDS码若具有$2 \le k \le n - 1$，则具有$d = 2$。
2. 例如第$1011$行和第$0112$行。任意两列$(1, 0)$、$(0, 1)$、$(1, 1)$、$(1, 2)$都是线性无关的。
3. 如果每组$k$个位置都是信息集，则$C$是MDS码，依据@prop:cbd-mds-columns。但二元线性MDS码具有$k = 1$、$k = n - 1$或$k = n$。
:::

::: answer chk:cbd-hamming
1. $V_2(9, 1) = 10$，因此该上界为$\lfloor 512/10 \rfloor = 51$。真实值是40。
2. 对于$t = 0$，即对于$d = 1$和$d = 2$。
3. $V_3(4, 1) = 1 + 4 \cdot 2 = 9$，和 $9 \cdot 9 = 81 = 3^4$。
:::

::: answer chk:cbd-plotkin
1. 这里 $\theta n = 8/3$，所以界为 $3/(1/3) = 9$。四元码达到这个界。
2. 不对，上界是$12/(12 - 10) = 6$。
3. 在最后一步，当我们除以$d - \theta n$时。对于$d \le \theta n$，不等式$M (d - \theta n) \le d$对每一个$M$都成立。
:::

::: answer chk:cbd-gv
1. $V_2(7, 2) = 1 + 7 + 21 = 29$和$128/29 \approx 4.4$，因此上界是5。真实值是16。
2. 该条件是$V_2(n - 1, 1) = n < 2^{n - k}$。在$r = n - k$中，最长长度为$2^r - 1$，即汉明码的长度。因此对于$d = 3$，定理给出了汉明码。
3. 选择在每个词与某个码字的距离最多为$d - 1$时停止。因此，半径为$d - 1$的球覆盖了整个空间。半径较小的球彼此不相交，但不一定能覆盖整个空间。
:::

::: answer chk:cbd-asymptotic
1. 是的，因为$1 - h(0.2) \approx 0.278 > 0.25$，且该下界对任意长度都成立。对于速率$0.55$，不成立，因为$\alpha_2(0.2) \le 1 - h(0.1) \approx 0.531$。
2. 不对。相对距离是1，但速率$1/n$趋近于0。
3. 对于$\delta > \theta$，函数$h_q$递减，且$1 - h_q(\delta)$为正。但Plotkin界给出$\alpha_q(\delta) = 0$。因此该命题为假。
:::

::: answer chk:cbd-explicit
1. 不，因为$\delta = 101/n$趋近于 0。
2. 对于$q = 4$它是0，对于$q = 9$它是$1/2$。在$\mathbb{F}_4$上，该线段没有说明，因为$R + \delta > 0$对每一个码都成立。
3. 不对。速率$1 - 1/n$趋近于1，但$\delta = 2/n$趋近于0。
:::

## 练习题

::: solution exr:cbd-singleton-743
这个界限是$k + d \le 8$，该码具有$k + d = 7$。对于$k = 4$，这个界限允许$d = 4$。一个二进制$[7, 4, 4]$码将是一个MDS码，具有$2 \le k \le n - 1$。由@prop:cbd-binary-mds可知，它将是偶权码，其具有$k = 6$。
:::

::: solution exr:cbd-hamming-ten
兰兰、本和小金都有 $t = 2$。$V_2(10, 2) = 56$ 给出 $\lfloor 1024/56 \rfloor = 18$。$V_2(11, 2) = 1 + 11 + 55 = 67$ 给出 $\lfloor 2048/67 \rfloor = 30$。$V_3(10, 2) = 1 + 20 + 180 = 201$ 给出 $\lfloor 59049/201 \rfloor = 293$。由于 $A_2(10, 5) = A_2(11, 6)$，18 和 30 都是它的上界，而 18 更优。
:::

::: solution exr:cbd-plotkin-eight
这里 $\theta n = 4$，所以 $A_2(8, 5) \le 5/(5 - 4) = 5$。由 @lem:cbd-change-length，得 $A_2(8, 5) = A_2(9, 6) \le 6/(6 - 4.5) = 4$。词语 $00000000$、$11111000$、$00011111$ 和 $11100111$ 的距离分别是 5、5、6、6、5 和 5。所以 $A_2(8, 5) = 4$。
:::

::: solution exr:cbd-exact-distance
设$C$有$A_q(n, d) \ge q \ge 2$个字，且所有字之间的距离至少为$d$，令$e$为其最小距离。若$e = d$，则结论成立。若$e > d$，取码字$c$和$c'$，它们之间的距离为$e$。将$c$的一个字母改写为$c'$在对应位置上的字母。此时$c$到$c'$的距离变为$e - 1$，而$c$与其他码字之间的距离最多减少1。因此所有距离均不小于$e - 1 \ge d$。新码的大小不变，最小距离为$e - 1$。经过$e - d$步后，它变为$d$。
:::

::: solution exr:cbd-singleton
应用引理的第一部分 $d - 1$ 次，得到 $A_q(n, d) \le A_q(n - d + 1, 1) = q^{n - d + 1}$。

设$C$为一个线性$[n, k, d]_q$码，其长度为$1 \le k \le n - 1$。它的校验矩阵有$n - k$行，因此任意$n - k + 1$列是相关的。由@thm:lcod-columns得$d \le n - k + 1$。对于$k = n$，有$d = 1$。
:::

::: solution exr:cbd-hamming
以$t$为半径围绕$M$个码字的球彼此不相交，因此它们的并集包含$M \, V_q(n, t)$个字。这等于$q^n$当且仅当每个字都位于某个球内，且此时它恰好位于一个球内。

设$C$为这样的码，满足$M \ge 2$，且设$c$为一个码字。另一个码字到$c$的距离至少为$2t + 1$，所以$n \ge 2t + 1$。选取一个字$y$，它与$c$的距离为$t + 1$。它位于码字$c' \ne c$的球内。因此$d(c, c') \le (t + 1) + t = 2t + 1$，最小距离为$2t + 1$。
:::

::: solution exr:cbd-mds-dual
设 $C$ 为 MDS，且设 $x \in C^{\perp}$ 非零且满足 $\operatorname{wt}(x) \le k$。选择一个包含 $x$ 支持集的 $k$ 个位置的集合 $S$。由 @prop:cbd-mds-columns 知，$S$ 是一个信息集。因此，对于任一位置 $i$ 满足 $x_i \ne 0$，存在一个码字 $c$ 满足 $c_i = 1$ 且对其他 $j \in S$ 满足 $c_j = 0$。于是得到 $x \cdot c = x_i \ne 0$，矛盾。因此，$C^{\perp}$ 的最小距离至少为 $k + 1$。其维数为 $n - k$，因此 Singleton 不等式给出至多 $k + 1$，故 $C^{\perp}$ 为 MDS。另一方向由 $(C^{\perp})^{\perp} = C$ 得出。
:::

::: solution exr:cbd-binary-mds
三个长度为$d + 1$的二进制词的汉明距离之和至多为$2(d + 1)$，因为每个坐标会将三个配对中的0个或2个分开。若所有距离都至少为$d$，则$3d \le 2d + 2$，这在$d \ge 3$中为假。所以$A_2(d + 1, d) = 2$。对@lem:cbd-change-length的第二部分应用$n - d - 1$次，得到$A_2(n, d) \le 2^{n - d - 1} \cdot 2 = 2^{n - d}$。
:::

::: solution exr:cbd-plotkin-even
设$C$有$M$个词。对于$M \le 2$，该命题成立，因为$d \le n$给出$d/(2d - n) \ge 1$。设$M \ge 3$。一个包含$m$个1的列将$m(M - m)$对分开。这至多为$M^2/4$，且当$M$为奇数时，至多为$(M^2 - 1)/4$。在$M(M - 1)/2$对上的距离之和至少为$dM(M - 1)/2$。

如果$M$是偶数，则$dM(M - 1)/2 \le nM^2/4$，因此$M(2d - n) \le 2d$和$M/2 \le d/(2d - n)$。由于$M/2$是整数，我们可以向下取整。如果$M$是奇数，则$dM(M - 1)/2 \le n(M - 1)(M + 1)/4$。所以$2dM \le n(M + 1)$，这等于$(M + 1)(2d - n) \le 2d$。整数$(M + 1)/2$最多为$d/(2d - n)$，且$M < M + 1 \le 2 \lfloor d/(2d - n) \rfloor$。

对于$(7, 5)$的上界是$2 \lfloor 5/3 \rfloor = 2$，对于$(8, 6)$的上界是$2 \lfloor 6/4 \rfloor = 2$。总存在两个词，因此两个值都是2。
:::

::: solution exr:cbd-clique
界限向下取整。对于$n = 6$和$n = 7$，我们有$d \le n/2$，且无法应用Plotkin界。

| $n$ | $A_2(n, 3)$ | 单一码 | 海明码 | 波特克码 |
|:--|:--|:--|:--|:--|
| 3 | 2 | 2 | 2 | 2 |
| 4 | 2 | 4 | 3 | 3 |
| 5 | 4 | 8 | 5 | 6 |
| 6 | 8 | 16 | 9 | |
| 7 | 16 | 32 | 16 | |

现在 $A_2(n, 3) = A_2(n + 1, 4)$。对于 $n + 1 = 4, 5, 6, 7$，习题给出 $2 \lfloor 4/(8 - n - 1) \rfloor = 2, 2, 4, 8$。对于 $n + 1 = 8 = 2d$，命题给出 $4d = 16$。
:::

::: solution exr:cbd-lean-singleton
```lean
import Mathlib.InformationTheory.Hamming
import Mathlib.Data.Fintype.CardEmbedding
import Mathlib.Data.Fintype.BigOperators

theorem singleton_bound {q n d : ℕ} (hd : 1 ≤ d) (hdn : d ≤ n)
    (C : Finset (Fin n → Fin q))
    (hC : ∀ x ∈ C, ∀ y ∈ C, x ≠ y → d ≤ hammingDist x y) :
    C.card ≤ q ^ (n - d + 1) := by
  let f : C → (Fin (n - d + 1) → Fin q) :=
    fun x i => x.1 (Fin.castLE (by omega) i)
  have hf : Function.Injective f := by
    intro x y hxy
    by_contra hne
    have hdist := hC x.1 x.2 y.1 y.2 (fun h => hne (Subtype.ext h))
    have hsub : (Finset.univ.filter fun i => x.1 i ≠ y.1 i) ⊆
        Finset.univ.filter fun i : Fin n => n - d + 1 ≤ i.1 := by
      intro i hi
      simp only [Finset.mem_filter, Finset.mem_univ, true_and] at hi ⊢
      by_contra hlt
      exact hi (congrFun hxy ⟨i.1, by omega⟩)
    have hcard : (Finset.univ.filter fun i : Fin n => n - d + 1 ≤ i.1).card ≤ d - 1 := by
      rw [← Finset.card_map Fin.valEmbedding]
      calc _ ≤ (Finset.Ico (n - d + 1) n).card := by
            apply Finset.card_le_card
            intro j hj
            simp only [Finset.mem_map, Finset.mem_filter, Finset.mem_univ, true_and] at hj
            obtain ⟨i, hi, rfl⟩ := hj
            simp [Finset.mem_Ico, hi, i.2]
        _ = d - 1 := by simp; omega
    have := Finset.card_le_card hsub
    unfold hammingDist at hdist
    omega
  simpa using Fintype.card_le_of_injective f hf
```
如果两个码字具有相同的像，则它们仅在位置 $i \ge n - d + 1$ 处不同。共有 $d - 1$ 个这样的码字，这与 `hdist` 相矛盾。具体的运算交由 `omega` 完成。
:::

::: solution exr:cbd-plotkin
在@thm:cbd-plotkin的证明中，我们有$M(M - 1) d \le S \le \theta n M^2$。题设说明$M(d - \theta n) = d$，所以$M(M - 1) d = \theta n M^2$，且两个不等式均为等式。和$S$共有$M(M - 1)$项，每一项至少为$d$，因此每一项都是$d$。在每个坐标中，必须有$\theta M^2$个有序对不同，所以$\sum_a (m_a - M/q)^2 = 0$。这意味着对于每一个字母$a$，都有$m_a = M/q$。
:::

::: solution exr:cbd-varshamov
对长度@thm:cbd-varshamov和距离$n - 1$应用$d - 1$。这里$1 \le k \le (n - 1) - 1$和$2 \le d - 1 \le n - 1$，且条件就是给定条件。我们得到一个$[n - 1, k]$码，其最小距离至少为$d - 1$。添加一位使每个重量都为偶数。新码是线性的，维数为$k$。其非零重量均为偶数且至少为$d - 1$，而这是奇数，因此它们至少为$d$.

如同@eq:cbd-ball-split，$V_2(n - 1, d - 2) = V_2(n - 2, d - 2) + V_2(n - 2, d - 3) \ge 2 V_2(n - 2, d - 3)$。因此$V_2(n - 1, d - 2) < 2^{n - k}$蕴含新的条件。对于$n = 8$和$k = d = 4$，旧条件是$V_2(7, 2) = 29 < 16$，这是假的。新条件是$V_2(6, 1) = 7 < 8$，这是真的。所以存在一个$[8, 4, 4]$码。
:::

::: solution exr:cbd-random-linear
对于固定的$m \ne 0$，词$mG$在$\mathbb{F}_q^n$上是均匀分布的，因此$\operatorname{wt}(mG) < d_0$的概率为$V_q(n, d_0 - 1)/q^n$。共有$q^k - 1$个词$m \ne 0$。所以所求概率至多为$(q^k - 1) V_q(n, d_0 - 1)/q^n$。如果这个值小于1，则存在某个$G$，对所有$m \ne 0$都有$\operatorname{wt}(mG) \ge d_0 \ge 1$。其行相互独立，因此生成一个最小距离至少为$d_0$的$[n, k]_q$码。

$V = V_q(n, d_0 - 1)$. 若 $(q^k - 1) V < q^n$，则 $(q^k - 1)(V - 1) < q^n - (q^k - 1) \le q^n - 1$。因此，此处的条件蕴含命题中的一个条件。它是更强的条件，而该命题给出了更多的内容。
:::

::: solution exr:cbd-asymptotic
$q$的条件说明了$\delta < \theta$。由定义可知$h_q(\delta) = \delta \log_q (q - 1) + h(\delta)/\log_2 q$。这里$\log_q (q - 1) \le 1$和$h(\delta) \le 1$，所以$h_q(\delta) \le \delta + 1/\log_2 q$。现在@thm:cbd-asymptotic给出了@eq:cbd-large-q的所有部分。由于$1/\log_2 q \to 0$，极限是$1 - \delta$。

设$\delta > \theta$和$d = \lceil \delta n \rceil$。函数$x/(x - \theta n)$在$x > \theta n$上递减，因此Plotkin界给出$A_q(n, d) \le \delta/(\delta - \theta)$。这与$n$无关，所以$\alpha_q(\delta) = 0$。对于$\delta = \theta$及任意$\delta' < \theta$，有$\alpha_q(\theta) \le \alpha_q(\delta') \le 1 - \delta'/\theta$，因为$A_q(n, d)$不随$d$增大而增加。设$\delta' \to \theta$。
:::

::: solution exr:cbd-singleton-paper
1. 删除其他$n - k = d - 1$的位置。$q^k$个码字依然互不相同，正如@thm:cbd-singleton的证明中那样，且长度为$k$的字仅有$q^k$个。
2. 设$k = 2$，并固定一个码字$c$。由第1部分可知，每个字母在某一位置恰好出现在$q$个码字中。因此，在每个位置$i$上，有$q - 1$个其他码字与$c$在$i$处一致。由于$d = n - 1$，除$c$外，没有任何码字在两个位置上与$c$一致，所以这些$n$个集合互不相交。由此得到$n(q - 1) \le q^2 - 1$和$n \le q + 1$。设$k \ge 3$。由第1部分可知，末位字母固定的码字有$q^{k-1}$个。去掉这个字母后，它们构成一个长度为$n - 1$的码，距离至少为$d = (n - 1) - (k - 1) + 1$，再次达到Singleton界。经过$k - 2$步后，得到$k = 2$，码长为$n - k + 2 \le q + 1$。
3. 设$T$为一个包含$d$个位置的集合，且设$i \in T$。$T$的补集有$k - 1$个位置，与$i$一起构成一个信息集。因此，恰有$q$个码字在$T$之外为零，每个对应$i$处的一个字母。其中$q - 1$个非零码字的权值至少为$d$，所以它们的支持集是$T$。这样的集合$\binom{n}{d}$共有$T$个，每个权值为$d$的码字属于其中一个。四元码有$\binom{4}{3} \cdot 2 = 8$个权值为3的码字，这些就是它全部的非零码字。
:::
