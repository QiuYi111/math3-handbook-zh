---
title: 答案与解法
---

## 检验自己

::: answer chk:injf-injective
1. 通过$1 \mapsto 3$把$\mathbb{Z}/3$放入$\mathbb{Z}/9$。若有补子群$C$，它应有阶$3$，且与$\{0, 3, 6\}$的交为$0$。但$\{0, 3, 6\}$是循环群$\mathbb{Z}/9$中唯一的阶为$3$的子群。所以这个单射不分裂。
2. 一个扩张$g$满足$3g(1) = g(3) = 1$，因此$g(1) = 1/3$。这样的扩张恰好只有一个，即$g(x) = x/3$。
3. $E$的恒等映射可延拓为$r: B \to E$，使得对每个$e \in E$都有$r(e) = e$。于是$fr$是延拓$f$的同态$B \to M$。
:::

::: answer chk:injf-baer
1. $R = \mathbb{Z}/9$的理想是$0$、$3R = \{0, 3, 6\}$和$R$。对$I = 3R$和线性映射$f: I \to R$，令$c = f(3)$。则$3c = f(9) = 0$，所以对某个$d$有$c = 3d$，于是$g(x) = dx$延拓了$f$。当$I = 0$或$I = R$时，无需证明。
2. $\mathbb{Z} \oplus \mathbb{Q}$不是可除群，因为$2y = (1, 0)$没有解。$\mathbb{Q}/\mathbb{Z} \oplus \mathbb{Q}$是可除群，所以它是内射的。在$\mathbb{Z}[1/2]$中，$3y = 1$无解。所以只有第二个是内射的。
3. $n = 2$和$d = 1$：$2$在$\mathbb{Z}/6$中的倍数是$0$、$2$和$4$。
:::

::: answer chk:injf-divisible
1. $H_2 = \{0, 1/9, 2/9, \dots, 8/9\}$。$3y = 1/3$的解是$1/9$、$4/9$和$7/9$。
2. $1/12 = 3/4 + 1/3$属于$\mathbb{Q}/\mathbb{Z}$，因为$3/4 + 1/3 = 13/12$。
3. 令$\varphi(a, b) = b/6$。它是良定义的，因为$6 \cdot 1/6 = 0$在$\mathbb{Q}/\mathbb{Z}$中，且$\varphi(0, 3) = 1/2$。
:::

::: answer chk:injf-flat
1. 在$\mathbb{Z}$上乘以$3$是单射。与$\mathbb{Z} \oplus \mathbb{Z}/3$作张量后，它是在$\mathbb{Z} \oplus \mathbb{Z}/3$上乘以$3$，把$(0, 1)$映到$0$。
2. $\mathbb{Z}[1/2]$和$\mathbb{Z}^3 \oplus \mathbb{Q}$是无挠的，所以由@thm:injf-flat-torsion-free它们是平坦的。$\mathbb{Q}/\mathbb{Z}$有挠元，所以它不是平坦的。
3. 由@prop:tnsm-unit和$\mathbb{Z}/4 \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$可知$\mathbb{Z}/2 \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$不等于$0$。该映射把$1 \otimes 1$映到$2 \otimes 1 = 1 \otimes 2 = 0$。所以它在非零群上是$0$，而$\mathbb{Z}/2$不是平坦的$\mathbb{Z}/4$-模。
:::

::: answer chk:injf-localization
1. 数$2$不在$3\mathbb{Z}$中，并且消去$9$。没有与$3$互素的数能消去另一个非零元素。所以$\ker \lambda = \{0, 9\}$，并且$(\mathbb{Z}/18)_{(3)} \cong \mathbb{Z}/9$，正如@eq:injf-zp-zn所示。
2. 在$2$处它是$\mathbb{Z}/2 \oplus \mathbb{Z}/4$，在$3$处它是$\mathbb{Z}/9$。
3. 由@thm:injf-localization-tensor可知该群是$S^{-1}(\mathbb{Z}/6)$。数$2$消去$\{0, 3\}$，所以这是$\lambda$的核。$2$的每个幂在模$3$下都是单位，所以$\lambda$是满射，如同@ex:injf-z12的情形，并且该群是$\mathbb{Z}/6 / \{0, 3\} \cong \mathbb{Z}/3$。
:::

::: answer chk:injf-local
1. $f_{(2)}$是在$\mathbb{Z}/4$上乘以$2$，它消去$2$。$f_{(3)}$是在$\mathbb{Z}/3$上乘以$2$，它是双射。在其他素数处，两边都是$0$。所以$p = 2$是唯一符合条件的素数。
2. 数$p \neq q$属于$S = \mathbb{Z} \setminus q\mathbb{Z}$，并且消去$\mathbb{Z}/p$。所以$M_{(q)} \cong (\mathbb{Z}/q)_{(q)} \cong \mathbb{Z}/q$。
3. 在$p = 2$和$p = 3$处，数$6$不是$\mathbb{Z}_{(p)}$的单位，所以$1$不在像中。在其他素数处，$6$是单位，且$f_{(p)}$是满射。由@thm:injf-local-global可知，$f$不是满射。
:::

## 练习题

::: solution exr:injf-q-mod-z
1. $y = a/(nb)$.
2. 这些解与$1/30$相差$10y = 0$的解，后者为$i/10$。所以它们是$(1 + 3i)/30$对$i = 0, \dots, 9$的解：$1/30$、$2/15$、$7/30$、$1/3$、$13/30$、$8/15$、$19/30$、$11/15$、$5/6$和$14/15$。
3. 只有$1/3$的阶是$3$的幂。在@alg:injf-prufer的情形，$p = 3$、$k = 1$、$j = 0$、$m = 10$，其中$m' = 1$，所以$y_0 = 1/3$是唯一的解。
:::

::: solution exr:injf-z-not-divisible
1. 扩张$g$会给出$2g(1) = g(2) = 1$，但$2g(1) = 0$在$\mathbb{Z}/2$中。
2. 取$x = (1, 0)$。对$y = (a, q)$，$ny = (na, nq) = (0, nq)$，而这不是$x$，因为$1 \neq 0$在$\mathbb{Z}/n$中。
3. $n = 3$和$x = 1$。若$y = a/2^k$，则$3a = 2^k$，这不可能。
:::

::: solution exr:injf-zp-tensor
1. 由@eq:injf-zp-zn可知$\mathbb{Z}/p^k$，且$0$，因为$q^k$是$\mathbb{Z}_{(p)}$的单位，能消去$\mathbb{Z}/q^k$。
2. 由@prop:tnsm-direct-sums和@eq:injf-zp-zn可知$\mathbb{Z}/3 \oplus \mathbb{Z}_{(3)}$。
3. 数$4$消去$\{0, 3, 6, 9\}$，且没有满足$n \neq 0$的元素$(x, n)$会被非零整数消去。核是$\{(x, 0) : x \in \{0, 3, 6, 9\}\}$。
:::

::: solution exr:injf-quotient-divisible
1. 给定$\pi: D \to D/H$和$\pi(x)$。选取满足$ny = x$的$y$；则$n\pi(y) = \pi(x)$。在和或积中，对每个坐标分别作除法。
2. $\mathbb{R}$是可除群，所以它的商$\mathbb{R}/\mathbb{Z}$也是。在$\mathbb{C}^\times$中，记$z = re^{i\theta}$。则$w = r^{1/n} e^{i\theta/n}$满足$w^n = z$。
3. $\mathbb{Z} \subseteq \mathbb{Q}$.
:::

::: solution exr:injf-prufer-index
1. 设$H$的指数为$n$。则对每个$x$有$nx \in H$，所以$n\mathbb{Z}(p^\infty) \subseteq H$。但$n\mathbb{Z}(p^\infty) = \mathbb{Z}(p^\infty)$，因为该群是可除的。
2. 映射$x \mapsto p^k x$是满射，因为该群是可除群。它的核是阶整除$p^k$的全体$x$，即为$H_k$。
3. 第1部分的证明适用于每个可除群，因此也适用于$\mathbb{Q}$。子群$\mathbb{Z}$的指数是无限的，因为$\mathbb{Q}/\mathbb{Z}$是无限的。
:::

::: solution exr:injf-z6
1. $(\mathbb{Z}/6)_{(2)} \cong \mathbb{Z}/2$，其核为$\{0, 2, 4\}$，被$3$消去。$(\mathbb{Z}/6)_{(3)} \cong \mathbb{Z}/3$，其核为$\{0, 3\}$，被$2$消去。$(\mathbb{Z}/6)_{(5)} = 0$，因为$6$在$S$中，且核为$\mathbb{Z}/6$。
2. 数$3$消去$\{0, 2, 4\}$，且$3$的每个幂都是模$2$的单位。如同@ex:injf-z12，$S^{-1}(\mathbb{Z}/6) \cong \mathbb{Z}/2$，其核为$\{0, 2, 4\}$。
3. 每个$m/s$等于$6m/(6s) = 0$。由@prop:tnsm-direct-sums、$S^{-1}(\mathbb{Z}/6 \oplus \mathbb{Z}) \cong S^{-1}\mathbb{Z} = \mathbb{Z}[1/6]$可知，分数$a/6^k$。
:::

::: solution exr:injf-products
1. 设$i: A \to B$是单射且$f: A \to \prod_k E_k$。每个坐标$f_k = \pi_k f$可延拓至$g_k: B \to E_k$。映射$g = (g_k)$具有$gi = f$。
2. 设$E = E' \oplus E''$，包含$\iota$，并具有$\pi$作为$E'$的投影。对于$f: A \to E'$，将$\iota f$延拓至$g: B \to E$。则$\pi g$延拓了$f$。
3. $(\mathbb{Q}/\mathbb{Z})^{\mathbb{N}}$是若干单射模的乘积。如果$\mathbb{Q} \oplus \mathbb{Z}$是单射的，那么其子模$\mathbb{Z}$也将是单射的，根据第2部分。
:::

::: solution exr:injf-z6-ring
1. 理想是 $0$、$2R = \{0, 2, 4\}$、$3R = \{0, 3\}$ 和 $R$。然后 $R = 2R \oplus 3R$，因为 $1 = 4 + 3$，且 $R = 0 \oplus R$。
2. 设$M$为$R$-模，$I$是理想且满足$R = I \oplus J$，$f: I \to M$是线性的。定义$g(i + j) = f(i)$。则$g$是线性的，并且延拓了$f$。因此，@thm:injf-baer的条件对$M$成立。
3. 是的，根据第2部分。不，因为$\mathbb{Z}/2$不可整除。
:::

::: solution exr:injf-local-groups
1. 在$\mathbb{Q}$中，没有$s \neq 0$使非零元素变为零，因此$\lambda$是单射。另外$x/s = (x/s)/1$，所以$\lambda$是满射。在$\mathbb{Z}(q^\infty)$中，每个元素都被$q$的某次幂所杀死，而该幂次属于$S$。因此局部化是$0$。
2. 由@thm:injf-localization-tensor和@prop:tnsm-direct-sums，局部化保持直和。由@prop:injf-prufer的第3部分及第1部分，得$(\mathbb{Q}/\mathbb{Z})_{(p)} \cong \mathbb{Z}(p^\infty)_{(p)}$。在$\mathbb{Z}(p^\infty)$上，每个$s$与$p$互素的元素不杀死任何非零元素。由@alg:injf-prufer与$j = 0$，$sy = x$有解$y$，因此$x/s = y/1$成立。所以$\lambda$是双射。
3. 精确序列$0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$在局部化后仍保持精确。结合第一部分，得到精确序列$0 \to \mathbb{Z}_{(p)} \to \mathbb{Q} \to (\mathbb{Q}/\mathbb{Z})_{(p)} \to 0$，第二部分完成证明。
:::

::: solution exr:injf-zp-not-projective
1. 设$f: \mathbb{Z}_{(p)} \to \mathbb{Z}$和$a = f(1)$。对每个与$p$互素的$n$，有$n f(1/n) = a$，所以每个这样的$n$都能整除$a$，且$a = 0$。则$s f(r/s) = f(r) = ra = 0$，因此$f(r/s) = 0$。对于$\mathbb{Z}[1/2]$，对每个$k$用同样的方法使用$n = 2^k$。
2. 它在@prop:injf-localization-exact的第2部分中是平坦的。假设它是投射的。由@thm:proj-equivalent可知，它是某个自由群的直和因子，且该自由群中的某个坐标函数在其上非零。这给出了到$\mathbb{Z}$的一个非零映射，与第1部分矛盾。同样的证明也适用于$\mathbb{Z}[1/2]$。
3. $py = 1$无解：$y = a/s$结合$p \nmid s$会得到$pa = s$。因此$\mathbb{Z}_{(p)}$不可整除，且@thm:injf-pid-divisible的第一部分完成证明。
:::

::: solution exr:injf-compute
1. $360 = 2^3 \cdot 3^2 \cdot 5$，所以局部化分别是 $\mathbb{Z}/8$、$\mathbb{Z}/9$ 和 $\mathbb{Z}/5$，以及 $8 \cdot 9 \cdot 5 = 360$。
2. 不变因子是 $12 \mid 360 \mid 2520$。在 $2$处：$\mathbb{Z}/4 \oplus \mathbb{Z}/8 \oplus \mathbb{Z}/8$。在 $3$处：$\mathbb{Z}/3 \oplus \mathbb{Z}/9 \oplus \mathbb{Z}/9$。在 $5$处：$\mathbb{Z}/5 \oplus \mathbb{Z}/5$。在 $7$处：$\mathbb{Z}/7$。阶分别是 $256$、$243$、$25$ 和 $7$，乘积为 $10886400 = 12 \cdot 360 \cdot 2520$。`TestLocalize`验证了这一点。
3. 对于 $12y = 1/8$：$j = 2$、$m = 3$ 和 $m' = 11$ 模 $32$，结果为 $y_0 = 11/32$。解为 $3/32$、$11/32$、$19/32$ 和 $27/32$。对于 $12y = 1/9$：$j = 1$、$m = 4$ 和 $m' = 7$ 模 $27$。解为 $7/27$、$16/27$ 和 $25/27$。`TestDivide` 同时验证两者。
:::

::: solution exr:injf-lean
取$r = q/n$。应用`nsmul_eq_mul`后，目标是`n * (q / n) = q`。只要`field_simp`知道`(n : ℚ) ≠ 0`，就能证明这一目标。

```lean
example : ∀ (q : ℚ) (n : ℕ), n ≠ 0 → ∃ r : ℚ, n • r = q := by
  intro q n hn
  have h : (n : ℚ) ≠ 0 := Nat.cast_ne_zero.mpr hn
  refine ⟨q / n, ?_⟩
  rw [nsmul_eq_mul]
  field_simp
```
:::

::: solution exr:injf-reduced
1. 设 $x = x_1 + \dots + x_r$ 在可除子群 $D_i$ 中满足 $x_i$，且设 $n \geq 1$。选取 $y_i \in D_i$ 满足 $ny_i = x_i$。则 $y = y_1 + \dots + y_r$ 属于 $dA$ 且属于 $ny = x$。
2. 由@thm:injf-pid-divisible可知$dA$是单射，所以由@prop:injf-injective-forms和$A = dA \oplus C$可知包含映射$dA \to A$分裂。$C$的可除子群包含于$dA \cap C = 0$。
3. 对于$\mathbb{Q} \oplus \mathbb{Z}/4$：可除子群$D$投影到$\mathbb{Z}/4$的一个有限可除子群，即为$0$（@exr:injf-z-not-divisible）。所以$D \subseteq \mathbb{Q}$，$dA = \mathbb{Q}$和$C = \mathbb{Z}/4$。同样地，在第二种情况下，$dA = \mathbb{Z}(2^\infty)$和$C = \mathbb{Z}$，因为$\mathbb{Z}$除了$0$外没有其他可除子群。
:::

::: solution exr:injf-hom-local
1. 若$f/s = f'/s'$，则$u(s'f - sf') = 0$对某个$u \in S$成立。则$u(s'f(m) - sf'(m)) = 0$，所以$f(m)/(st) = f'(m)/(s't)$。若$m/t = m'/t'$与$v(t'm - tm') = 0$，应用$f$得$f(m)/(st) = f(m')/(st')$。该映射以同样的方式是线性的。
2. 两边在$M$中都是可加的，且$\theta$保持有限和，因此只需取$M = R$。然后由$f \mapsto f(1)$得$\operatorname{Hom}_R(R, N) \cong N$，同样方式得$\operatorname{Hom}_{S^{-1}R}(S^{-1}R, S^{-1}N) \cong S^{-1}N$。在此基础上，$\theta$是$S^{-1}N$的单位元。
3. $\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$，所以左边是 $0$。对于 $S = \mathbb{Z} \setminus \{0\}$，$S^{-1}\mathbb{Q} = \mathbb{Q}$，由于每个 $s$ 已经是 $\mathbb{Q}$ 的单位。所以右边是 $\operatorname{Hom}_{\mathbb{Q}}(\mathbb{Q}, \mathbb{Q}) \cong \mathbb{Q}$。
:::

::: solution exr:injf-flat-local
1. 设$N$是无挠的，且$a \cdot x/s = 0$具有$a \neq 0$。则$uax = 0$对某个$u \in S$成立，且$ua \neq 0$，因此$x = 0$。反之，设$T$是$N$的挠子群。由@prop:injf-localization-exact知，$T_{(p)}$是$N_{(p)}$的子群。每个$t/s$被$t$的阶所消去，所以$T_{(p)}$是挠群，因而$0$。由@thm:injf-local-global知，$T = 0$。
2. 在$\mathbb{Z}$上，平坦意味着挠为零（@thm:injf-flat-torsion-free），第一部分成立。
3. $(\mathbb{Q}/\mathbb{Z})_{(p)} \cong \mathbb{Z}(p^\infty)$在每个素数处是挠的 $p$。对于 $N = \mathbb{Z}/2$，$N_{(p)} = 0$适用于 $p \neq 2$，而 $N_{(2)} \cong \mathbb{Z}/2$不是平坦的。
:::

::: solution exr:injf-eckmannschopf1953
1. 一个非零的 $\mathbb{Q}$ 子群包含某个 $a/b \neq 0$，于是其中包含一个非零整数 $a = b \cdot a/b$。一个非零的 $\mathbb{Z}(p^\infty)$ 子群包含 $H_1$（由 @prop:injf-prufer 的第2部分可知），以及 $H_1 \subseteq H_n$，即 $\mathbb{Z}/p^n$ 的像。
2. $\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$ 位于可除的 $\mathbb{Z}(2^\infty) \oplus \mathbb{Z}(3^\infty)$ 中。非零子群包含一个阶为 $2$ 或 $3$ 的元素，而这类元素仅有 $H_1 \oplus H_1 \cong \mathbb{Z}/6$ 中的那些。$\mathbb{Q}/\mathbb{Z}$ 的子群 $\mathbb{Z}(5^\infty)$ 与 $\mathbb{Z}/6$ 在 $0$ 中的像相交。
3. 一个链中每个子模都以$M$为本质的并集仍然是一个子模，因此由 Zorn 引理得到$K$。再次由 Zorn 引理，选取满足$L \cap K = 0$的极大$L \subseteq E$。则$K \to E/L$是单射，且由$L$的选择可知其像是本质的。由于$E$是单射，包含映射$K \to E$可延拓为$h: E/L \to E$。$h$的核与$K$的像的交为$0$，所以$h$是单射。像$h(E/L)$包含$K$，且$M$在其中是本质的。由$K$的选择可知$h(E/L) = K$。所以$E \to E/L \to K$是$K$上的恒等映射，且$K$是$E$的直和因子。由@exr:injf-products可知$K$是单射。
:::

::: solution exr:injf-baer1940
1. 若$x \in T$和$ny = x$，则$y$有有限阶，因此$T$可被整除。由@thm:injf-pid-divisible和@prop:injf-injective-forms得$D = T \oplus V$。群$V \cong D/T$是可除且无挠的，所以$ny = x$在$V$中恰好有一个解。这使得$V$成为$\mathbb{Q}$上的向量空间。
2. @prop:injf-prufer 的第3部分的证明给出了每个扭系数群的 $T = \bigoplus_p T_p$。如果满足 $x \in T_p$ 和 $ny = x$ 以及 $n = p^j m$，则 $y$ 是扭系数，且 $y = \sum_q y_q$ 和 $y_q \in T_q$ 成立。对比各部分可得 $ny_p = x$，因此 $T_p$ 可被整除。
3. 设$E = \bigoplus_B \mathbb{Z}(p^\infty)$，它可被$E[p] \cong T_p[p]$整除。由于$T_p$是单射，映射$E[p] \to T_p$可延拓至$g: E \to T_p$。每个非零子群$E$都有阶为$p$的元素，因此$\ker g = 0$。然后$T_p = g(E) \oplus C$，因为$g(E)$是单射。阶为$p$的元素位于$g(E)$中，所以$C$中没有这样的元素，且$C = 0$。
4. 第1至第3部分给出$D \cong \bigoplus_I \mathbb{Q} \oplus \bigoplus_p \bigoplus_{B_p} \mathbb{Z}(p^\infty)$。$I$的大小是$D/T$关于$\mathbb{Q}$的维数。$B_p$的大小是$D[p]$关于$\mathbb{Z}/p$的维数。两者仅依赖于$D$。
:::

::: solution exr:injf-lambek1964
1. 由@thm:hadj-adjunction，$\operatorname{Hom}_R(-, \operatorname{Hom}_R(N, E)) \cong \operatorname{Hom}_R(- \otimes_R N, E)$。若$N$是平展的，则右边将单射映射变为满射映射。反之，取$E = \operatorname{Hom}_{\mathbb{Z}}(R, \mathbb{Q}/\mathbb{Z})$，它由@thm:injf-enough-injectives知为单射。则$\operatorname{Hom}_R(N, E) \cong \operatorname{Hom}_{\mathbb{Z}}(R \otimes_R N, \mathbb{Q}/\mathbb{Z}) \cong N^+$成立，且@prop:injf-lambek适用。
2. 对于右$R$-模$A$，映射$\varphi \mapsto (a \mapsto (n \mapsto \varphi(a \otimes n)))$是同构$(A \otimes_R N)^+ \cong \operatorname{Hom}_R(A, N^+)$。其证明是@thm:hadj-adjunction的证明将两边互换得到。结合@prop:injf-character的第2部分，@prop:injf-lambek的证明则无需改变地适用。
3. 同态 $\mathbb{Z}/2 \to \mathbb{Q}/\mathbb{Z}$将 $1$映射到 $0$或 $1/2$，因此 $(\mathbb{Z}/2)^+ \cong \mathbb{Z}/2$。它在 $\mathbb{Z}/4$上不是单射，因为从 $1 \mapsto 2$到 $\mathbb{Z}/4$的嵌入不拆分：$\{0, 2\}$是唯一阶为 $2$的子群。所以 $\mathbb{Z}/2$不是平坦的，正如 @chk:injf-flat所发现的。
:::
