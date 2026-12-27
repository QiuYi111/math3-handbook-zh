---
title: 练习
---

::: exercise exr:club-which-filters {level=1}
下列$\omega$的子集族中，哪些是滤子，哪些是理想，哪些都不是？对每个滤子，说明它是否是主滤子。

1. 包含$3$的集合。
2. 有限集。
3. 包含每个$10$的倍数的集合。
4. 至少有两个元素的集合。
5. 补集至多有三个元素的集合。
:::

::: exercise exr:club-three-point {level=1}
设 $S = \{a, b, c\}$。

1. 列出$S$上的超滤子。每个超滤子有多少个成员？哪些包含$\{a, b\}$？
2. 证明$\{\{a, b\}, \{a, c\}, \{b, c\}, \{a, b, c\}\}$不是滤子。@def:club-filter的哪条性质不成立？
3. $S$上有多少个滤子包含$\{a, b\}$？
:::

::: exercise exr:club-clubs-omega1 {level=1}
下列集合中哪些是$\omega_1$中的俱乐部？每个答案都要给出理由。

1. $\{\alpha : \omega^\omega \le \alpha < \omega_1\}$.
2. $\{\omega \cdot \alpha + 1 : \alpha < \omega_1\}$.
3. 可数的极限序数，且它不是极限序数的极限。
4. 小于$\omega_1$的艾普西隆数。
5. $\{\omega \cdot n : n \in \omega\} \cup \{\omega^2\}$.
:::

::: exercise exr:club-ultrafilter-char {level=2}
设$U$是定义在$S$上的滤子。

1. 证明$U$是超滤子，当且仅当：对$S$的任意有限个两两不相交的集合$A_1, \dots, A_k$构成的划分，恰有一个$A_i$属于$U$。
2. 由第1部分推出@prop:club-ultrafilter-char的第3部分。
3. 若$U$是超滤子且$A \in U$，则$\{B \cap A : B \in U\}$是$A$上的超滤子。
:::

::: exercise exr:club-finite-principal {level=2}
1. 证明：一个滤子$F$是主滤子当且仅当其所有成员的交集属于$F$。
2. 找一个$\omega$上的非主滤子，它既不是超滤子，也不是 Fréchet 滤子。
3. 证明：一个在$S$上的非主超滤子包含$S$的每一个余有限子集。
:::

::: exercise exr:club-two-clubs {level=2}
1. 证明，不使用@thm:club-club-filter，两个俱乐部$C$与$D$在$\omega_1$中的交集是一个俱乐部。依次从$C$和$D$中选取点$c_0 < d_0 < c_1 < d_1 < \dots$。
2. 设$C$是$\omega_1$中的一个俱乐部。证明：由满足$\sup(C \cap \alpha) = \alpha$的极限序数$\alpha < \omega_1$组成的集合$C'$是一个俱乐部，且$C' \subseteq C$。
:::

::: exercise exr:club-stationary-unbounded {level=2}
设$\kappa$是正则不可数基数。

1. 证明$\kappa$的每个平稳子集都是无界的。
2. 证明上共尾为$\omega_1$的序数在$\omega_2$中构成一个平稳集。
3. 由此推出$\omega_2$上的俱乐部滤子不是超滤子。
:::

::: exercise exr:club-ultralimit {level=2}
设$U$是$\omega$上的超滤子，设$(x_n)$和$(y_n)$是实数的有界序列。

1. 证明$\lim_U (x_n + y_n) = \lim_U x_n + \lim_U y_n$和$\lim_U (x_n y_n) = \lim_U x_n \cdot \lim_U y_n$。
2. 证明：若对每个$n$，都有$x_n \le y_n$，则$\lim_U x_n \le \lim_U y_n$。
3. 设$U$是非主的。证明：当$x_n \to L$以通常意义成立时，有$\lim_U x_n = L$；并找出一个有界序列，使其沿$U$的极限取决于$U$。
:::

::: exercise exr:club-count-filters {level=2 compute=true}
使用程序包 `examples/F3/filter`。

1. 对$n \le 4$运行 @alg:club-filters 和 @alg:club-ultrafilters，并检查计数$2^n - 1$和$n$。
2. 取消@alg:club-filters中对交集条件的检测。程序现在为$n = 0, 1, 2, 3, 4$找出多少个族？
3. 用族列表来解释$n = 2$第 2 部分的计数。
:::

::: exercise exr:club-ultrafilter-exists {level=3}
用 Tukey 引理（@prop:cho-tukey）代替 Zorn 引理，再证明@thm:club-ultrafilter-exists。设$\mathcal{T}$为所有满足$F \cup \mathcal{B}$具有有限交性质的族$\mathcal{B} \subseteq \mathcal{P}(S)$组成的集合。证明$\mathcal{T}$具有有限特征，且$\mathcal{T}$的极大元$\mathcal{B}$是一个包含$F$的超滤子。
:::

::: exercise exr:club-ramsey {level=3}
1. 不用选择公理证明@thm:club-ramsey。构造无限集合$X_0 \supseteq X_1 \supseteq \dots$和点$h_k = \min X_k$，其中$X_{k+1}$是$m \in X_k$中的无限集，且$c(h_k, m)$在每个满足$m > h_k$的该集合上取常值。然后使用$h_k$的颜色。
2. 证明这一定理对$r$种颜色的着色情形成立，其中$r \ge 2$。
3. 推导出：每一个由不同实数构成的数列都包含一个单调子列。
:::

::: exercise exr:club-fodor {level=3}
设$\kappa$是正则不可数基数，设$S \subseteq \kappa$不是平稳集。证明存在$S$上的回归函数$f$，使得对每个$\gamma$，$\{\alpha \in S : f(\alpha) = \gamma\}$都有界。于是@thm:club-fodor的逆命题成立。取与$S$不相交的俱乐部$C$，并令$f(\alpha) = \sup(C \cap \alpha)$。
:::

::: exercise exr:club-ulam {level=3}
设$\lambda$是无限基数。证明：不存在$\lambda^+$上的非主超滤子，使其对其任意至多$\lambda$个成员交成的族取交后仍包含该交。仿照@thm:club-ulam的证明，对$\beta < \lambda^+$使用单射$f_\beta : \beta \to \lambda$。
:::

::: exercise exr:club-tarski {level=4 source=tarski1930}
兰兰1930年的论文标题是“对测度理论的一个贡献”[@tarski1930]。该论文包含了超滤子引理的第一个证明。找出对应于@thm:club-ultrafilter-exists的陈述，并用本章的语言表述出来。证明使用了选择公理的哪种形式？它与利用佐恩引理的证明相比如何？
:::

::: exercise exr:club-fodor-paper {level=4 source=fodor1956}
阅读福多1956年关于回归函数的笔记[@fodor1956]。用本章的语言表述他的主要定理。他对集合的假设与“平稳”相比如何？他的证明与@thm:club-fodor中用对角交集的证明相比如何？
:::

::: exercise exr:club-ulam-paper {level=4 source=ulam1930}
阅读乌拉姆1930年关于一般集合论中测度的论文[@ulam1930]。找出@thm:club-ulam的矩阵，以及他对大小为$\aleph_1$的集合所得出的结论。他对测度提出了哪些假设？他是否考虑了取值为$0$和$1$之外的测度？
:::

::: exercise exr:club-ramsey-paper {level=4 source=ramsey1930}
阅读拉姆齐在论文《形式逻辑的一个问题》中关于着色的引理[@ramsey1930]。陈述其无限形式和有限形式。无限形式与@thm:club-ramsey有何不同？拉姆齐为何需要这一定理来解决一个逻辑问题？
:::
