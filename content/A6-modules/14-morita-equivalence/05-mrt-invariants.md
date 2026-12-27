---
title: 环的Morita不变量
---

环的一个性质是Morita不变量，是指：若$R \sim S$，且$R$具有该性质，则$S$也具有该性质。

## 中心

::: lemma lem:mrt-center-functor (从模范畴看中心) {lean="none: the proof needs the natural transformations of the identity functor of a module category, a long argument that is not in Lean yet"}
设$\mathcal{Z}(R)$是恒等函子$R\text{-Mod}$到自身的所有自然变换$\alpha$构成的集合，它在加法和复合下构成一个环。则$a \mapsto (m \mapsto am)$是环同构$Z(R) \to \mathcal{Z}(R)$，其逆为$\alpha \mapsto \alpha_R(1)$。
:::

::: proof
对中心的$a$，映射$m \mapsto am$是$R$-线性的，并且与每个$R$-线性映射相容，所以它是自然的。反之，设$\alpha$是自然的，且$a = \alpha_R(1)$。对$m \in M$，映射$\rho_m \colon R \to M$，$x \mapsto xm$，是$R$-线性的，由自然性得$\alpha_M(m) = \alpha_M(\rho_m(1)) = \rho_m(\alpha_R(1)) = am$。对$b \in R$，映射$x \mapsto xb$在$R$上是$R$-线性的，所以$\alpha_R(b) = \alpha_R(1)b = ab$。又$\alpha_R(b) = b\alpha_R(1) = ba$，因为$\alpha_R$是$R$-线性的。所以$a$是中心的。这两个映射互为逆，乘法对应于复合。
:::

::: theorem thm:mrt-center (中心是Morita不变量) {lean="none: the proof rests on the center as the natural transformations of the identity functor, which is not in Lean yet"}
如果$R$和$S$是Morita等价的，则$Z(R) \cong Z(S)$。
:::

::: proof
设$F$、$G$、$\eta$、$\varepsilon$构成一个等价。对$\alpha \in \mathcal{Z}(R)$，令$\beta_N = \varepsilon_N F(\alpha_{GN})\varepsilon_N^{-1}$。这对$N$是自然的，因为$\varepsilon$和$\alpha$都是自然的，且$\alpha \mapsto \beta$是环同态$\mathcal{Z}(R) \to \mathcal{Z}(S)$。同样，$\beta \mapsto \alpha'$与$\alpha'_M = \eta_M^{-1}G(\beta_{FM})\eta_M$构成一个反方向的环同态。我们证明$\alpha' = \alpha$；另一个复合是恒等，证明相同。

$\alpha$对$\eta_M \colon M \to GFM$的自然性给出$\alpha_{GFM} = \eta_M\alpha_M\eta_M^{-1}$。所以$\beta_{FM} = \theta^{-1}F(\alpha_M)\theta$，其中$\theta = (\varepsilon_{FM}F(\eta_M))^{-1}$是$FM$的自同构。由于$F$是满忠实函子，$\theta = F(c)$对$M$的某个自同构$c$成立。由$\alpha$对$c$的自然性得$c\alpha_M = \alpha_Mc$，所以$\theta$与$F(\alpha_M)$交换，且$\beta_{FM} = F(\alpha_M)$。再由$\eta$的自然性得$\alpha'_M = \eta_M^{-1}GF(\alpha_M)\eta_M = \alpha_M$。结合@lem:mrt-center-functor，得$Z(R) \cong \mathcal{Z}(R) \cong \mathcal{Z}(S) \cong Z(S)$。
:::

::: theorem thm:mrt-commutative (交换环) {lean="none: the proof rests on the Morita invariance of the center, which is not in Lean yet"}
交换环Morita等价当且仅当它们同构。
:::

::: proof
对交换环，$Z(R) = R$且$Z(S) = S$，所以由@thm:mrt-center得$R \cong S$。同构的环是Morita等价的。
:::

所以$\mathbb{Z}$与每个$M_n(\mathbb{Z})$Morita等价，但不与除$\mathbb{Z}$以外的任何交换环Morita等价。

## 理想

$R$的双边理想$I$给出左$M$-模组成的类$\mathcal{C}_I$，其中$IM = 0$；也就是$R/I$上的模。

::: proposition prop:mrt-ideals (理想是Morita不变量) {lean="none: the classes of modules killed by an ideal and their closure properties need a long argument with annihilators, which is not in Lean yet"}
1. 左$R$-模的一个类$\mathcal{C}$是$\mathcal{C}_I$，当且仅当它对子模、商模和乘积封闭。此时$I$唯一，且$I \subseteq J$当且仅当$\mathcal{C}_J \subseteq \mathcal{C}_I$。
2. 若$R \sim S$，则$R$的双边理想与$S$的双边理想之间存在保持包含关系的双射。特别地，$R$是单环当且仅当$S$是单环。
:::

::: proof
1. $\mathcal{C}_I$如所述是闭合的。反之，设$\mathcal{C}$是闭合的，令$I$为满足$a$且对所有$M \in \mathcal{C}$有$aM = 0$的元素构成的集合，这是一个双边理想。对每个$a \notin I$，选取$X_a \in \mathcal{C}$和$y_a \in X_a$使得$ay_a \neq 0$成立。映射$R \to \prod_{a \notin I} X_a$$x \mapsto (xy_a)_a$的核为$I$：它包含$I$，且不包含任何$a \notin I$。因此$R/I$是乘积中的一个子模，且属于$\mathcal{C}$。每个$R/I$上的模都是若干个$R/I$的直和的商模，而直和是乘积中的一个子模，故$\mathcal{C}_I \subseteq \mathcal{C}$。此外，由$I$的选择可知$\mathcal{C} \subseteq \mathcal{C}_I$成立。理想$I$是由满足$a$且对所有$a(R/I) = 0$成立的元素构成的集合，因此是唯一的，最后的结论由此得出。

2. 由@thm:mrt-keeps，等价保持单射和满射。它也保持乘积，因为积是一个模，带有映射$\pi_i$，使得映入它的映射恰好是映入各因子的映射族，而$F$是满忠实的。每个$S$-模都同构于某个$FM$。因此，$F$和$G$在取到同构意义下的像时，给出$R\text{-Mod}$的封闭类和$S\text{-Mod}$的封闭类之间的互逆双射。最后由1完成证明。
:::

## 半单环

::: proposition prop:mrt-semisimple (半单环的Morita类) {lean="none: the proof rests on the Morita theorem, which is not in Lean yet"}
设$R = M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r)$，其中$D_i$为除环。与$R$Morita等价的环，在同构意义下，是形如$M_{m_1}(D_1) \times \dots \times M_{m_r}(D_r)$的环，其中所有$m_i \geq 1$。
:::

::: proof
由 @thm:mrt-morita 及其逆命题可知，环 $S$ 与 $R \sim S$ 是环 $\operatorname{End}_R(P)^{\mathrm{op}}$ 与 $P$ 的投射生成元。设 $V_i = D_i^{n_i}$ 为因子 $M_{n_i}(D_i)$ 的简单模，由 $\operatorname{End}_R(V_i) \cong D_i^{\mathrm{op}}$ 和 @thm:artw-matrix-simple 给出。每个模都是半单的，由 @thm:ssm-ring-modules 得出。一个简单模 $U$ 是 $e_iU$，对应于因子中的一个中心幂等元 $e_i$，因此 $U \cong V_i$ 由 @thm:artw-matrix-simple 得出。所以每个有限生成模都是 $P = V_1^{m_1} \oplus \dots \oplus V_r^{m_r}$，且由于 $R$ 是半单的，它也是投射模。由于 $R \cong V_1^{n_1} \oplus \dots \oplus V_r^{n_r}$，@thm:flen-krull-schmidt 表明 $R$ 是某个 $P^n$ 的直接和，当且仅当所有 $m_i \geq 1$ 成立。因此这些就是投射生成元。由 @thm:ssm-end-isotypic、$\operatorname{End}_R(P) \cong \prod_i M_{m_i}(D_i^{\mathrm{op}})$ 及其转置可得 $\operatorname{End}_R(P)^{\mathrm{op}} \cong \prod_i M_{m_i}(D_i)$。
:::

::: check chk:mrt-invariants
1. $\mathbb{Q} \times \mathbb{Q}$和$M_2(\mathbb{Q})$是Morita等价的吗？
2. $M_3(\mathbb{Q} \times \mathbb{Q})$的中心是什么？
3. $M_5(\mathbb{Z}/6)$有多少个双边理想？
:::
