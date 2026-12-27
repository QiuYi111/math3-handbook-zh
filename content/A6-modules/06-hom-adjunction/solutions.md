---
title: 答案与解法
---

## 自我检测

::: answer chk:hadj-hom
1. $\gcd(6, 9) = 3$，因此该群是$\mathbb{Z}/3$。它的映射是$x \mapsto 3cx$，其中$c = 0, 1, 2$，即$0$、$x \mapsto 3x$和$x \mapsto 6x$。
2. 由@prop:hadj-sums-products和@ex:hadj-cyclic的第一部分可知，它是$\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Q}/\mathbb{Z}) \times \operatorname{Hom}(\mathbb{Z}, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/4 \oplus \mathbb{Q}/\mathbb{Z}$。
3. $y$的每一个元素在$\mathbb{Q}/\mathbb{Z}$中都有$ny = 0$对应某个$n \geq 1$。于是$nf(y) = 0$在$\mathbb{Z}$中，因此$f(y) = 0$。
4. 由@eq:hadj-hom-groups可知，最大公约数为$3, 3, 3, 9$，因此阶为$3 \cdot 3 \cdot 3 \cdot 9 = 243$。
:::

::: answer chk:hadj-left-exact
1. $\operatorname{Hom}(\mathbb{Z}/3, \mathbb{Z}) = 0$和$\operatorname{Hom}(\mathbb{Z}/3, \mathbb{Z}/3) \cong \mathbb{Z}/3$。结果是$0 \to 0 \to 0 \to \mathbb{Z}/3 \to 0$。在$\mathbb{Z}/3$处精确性失效，因为映射$0 \to \mathbb{Z}/3$不是满射。
2. $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}) = 0$和$\operatorname{Hom}(\mathbb{Z}, \mathbb{Q}) \cong \mathbb{Q}$。结果是$0 \to 0 \to \mathbb{Q} \xrightarrow{2} \mathbb{Q}$，乘以$2$是单射且满射。因此该序列是精确的，即使以$\to 0$结尾。第七章解释了这一点：$\mathbb{Q}$是单射的。
3. $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$，但$x \mapsto 2x$是一个非零映射$\mathbb{Z}/2 \to \mathbb{Z}/4$。
:::

::: answer chk:hadj-dual
1. 由@ex:hadj-duals可知，秩为$2$；由@prop:hadj-double-dual的第3部分可知，核是挠群$\mathbb{Z}/5$。
2. $\varphi = 2e_1^* + 3e_2^*$，因为$\varphi(e_1) = 2$和$\varphi(e_2) = 3$。
3. 由@prop:hadj-cyclic-hom的第一部分及$I = (2)$，$(\mathbb{Z}/2)^*$是$\mathbb{Z}/4$中被$2$消去的元素集合，即$\{0, 2\} \cong \mathbb{Z}/2$。
4. 该矩阵将$(x, y)$映射为$(x + 2y)e_1$。因此它是$\theta\bigl((e_1^* + 2e_2^*) \otimes e_1\bigr)$。
:::

::: answer chk:hadj-adjunction
1. $\gcd(6, 10, 4) = 2$，所以这个群是 $\mathbb{Z}/2$。
2. $\Phi(\beta)(e_1)$是$x \mapsto -x_2$，且$\Phi(\beta)(e_2)$是$x \mapsto x_1$。所以$\Phi(\beta)(e_1) = -e_2^*$且$\Phi(\beta)(e_2) = e_1^*$，矩阵是$\begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$。对$\beta(x, y) = x^{\mathsf T} B y$而言，这就是$B$。
3. 由@thm:hadj-adjunction对$R = S = \mathbb{Z}$，该群是$\operatorname{Hom}(N, \operatorname{Hom}(\mathbb{Z}/n, P))$。由@prop:hadj-cyclic-hom的第一部分，得$\operatorname{Hom}(\mathbb{Z}/n, P) \cong P[n]$。
:::

::: answer chk:hadj-scalars
1. 由@thm:hadj-scalars可知，它是$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}^2 \oplus \mathbb{Z}/3, \mathbb{Q}) \cong \mathbb{Q}^2 \oplus 0$，维度为$2$。
2. 代表是 $e$ 和 $g$，所以 $x_0 = e \otimes 1$ 和 $x_1 = g \otimes 1$ 是一组基。然后是 $gx_0 = x_1$ 和 $gx_1 = g^2 \otimes 1 = e \otimes g^2 \cdot 1 = x_0$。因此 $g$ 交换这两个基向量。
3. 它是$\dim \operatorname{Hom}_{k[H]}(k, k^3)$，即被$(1\,2)$固定的向量的维数。这些是$(a, a, c)$，因此维数为$2$。
:::

::: answer chk:hadj-commuting
1. 不变因子是 $x - 3$、$(x - 2)(x - 3)$ 和 $(x - 2)(x - 3)$，因此 @eq:hadj-commutant 得到 $5 \cdot 1 + 3 \cdot 2 + 1 \cdot 2 = 13$。直接地，$X$ 与矩阵相容当且仅当它保持两个特征子空间，所以 $X$ 是块对角矩阵，块的大小为 $2$ 和 $3$：$4 + 9 = 13$。
2. 矩阵 $\begin{bmatrix} a & b \\ 0 & a \end{bmatrix} = aI + bN$。
3. 不变因子是$x^2$和$x - \lambda$，当且仅当$\lambda \neq 0$时，gcd为$1$。
:::

::: answer chk:hadj-functors
1. 将@prop:hadj-left-adjoint的第4部分应用于$(S, R)$-双模$M = S$。
2. 该证明利用：对$P = X$，$u^*$是满射，由此求得$v$；对$P = Y$，$u^*$是单射。
3. 序列$\mathbb{Z}/4 \xrightarrow{6} \mathbb{Z}/4 \to \mathbb{Z}/4 \otimes \mathbb{Z}/6 \to 0$是精确的，具有$\mathbb{Z}/4 \otimes \mathbb{Z} \cong \mathbb{Z}/4$。乘以$6$的像为$\{0, 2\}$，所以$\mathbb{Z}/4 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/2$。
:::

## 练习题

::: solution exr:hadj-z6-z4
1. $\gcd(6, 4) = 2$，且这些映射是 $x \mapsto 2cx$：零映射和 $x \mapsto 2x$。
2. 阶为$\gcd(12, 18) = 6$，且$x \mapsto 3x$生成该群。
3. 带有$1 \mapsto \tfrac16$的映射（@ex:hadj-cyclic）。
:::

::: solution exr:hadj-q-q
1. 对于$n \geq 1$，$nf(\tfrac mn) = f(m) = mf(1)$，所以$f(\tfrac mn) = \tfrac mn f(1)$。两个映射$x \mapsto qx$和$x \mapsto q'x$的和是$x \mapsto (q + q')x$，复合是$x \mapsto qq'x$。
2. 若$f: \mathbb{Z}/n \to \mathbb{Q}$，则$nf(y) = f(ny) = 0$，因此$f(y) = 0$。商映射$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$不是$0$。
:::

::: solution exr:hadj-dual-z3
1. 形式$(x, y, t) \mapsto x$和$(x, y, t) \mapsto y$是$A^* \cong \mathbb{Z}^2$的一组基（@ex:hadj-duals）。由@prop:hadj-sums-products和@ex:hadj-cyclic可知$\operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z}) \cong (\mathbb{Q}/\mathbb{Z})^2 \oplus \mathbb{Z}/3$。只有第二个群能看到$\mathbb{Z}/3$。
2. 由@prop:hadj-sums-products可知，$\operatorname{Hom}(A, \mathbb{Z}/3) \cong (\mathbb{Z}/3)^2 \oplus \mathbb{Z}/3$的阶为$27$，$\operatorname{Hom}(A, \mathbb{Z}/2) \cong (\mathbb{Z}/2)^2 \oplus 0$的阶为$4$。
:::

::: solution exr:hadj-end-zn
1. 根据@prop:hadj-sums-products的第3部分，自同态是映射$\mathbb{Z}/n \to \mathbb{Z}/n$构成的$2 \times 2$矩阵，复合就是矩阵乘积。每个这样的映射都具有$x \mapsto cx$的形式，其中$c \in \mathbb{Z}/n$。将$x \mapsto cx$与$x \mapsto c'x$复合得到$x \mapsto cc'x$。
2. 自同构是$M_2(\mathbb{Z}/n)$的单位。在$\mathbb{F}_2$上的可逆矩阵有$6$个。一个$\mathbb{Z}/4$上的矩阵可逆当且仅当其行列式为奇数，即其对$2$取模后的结果可逆。每个$\mathbb{F}_2$上的$6$个矩阵有$2^4$个提升，因此共有$96$个。
:::

::: solution exr:hadj-diag-112
1. $d_1 = x - 1$ 和 $d_2 = (x - 1)(x - 2)$，以及 @eq:hadj-commutant 得到 $3 \cdot 1 + 1 \cdot 2 = 5$。
2. $XA = AX$ 当且仅当 $X$ 保持特征子空间 $\langle e_1, e_2 \rangle$ 和 $\langle e_3 \rangle$。因此，$X$ 是块对角矩阵，由任意 $2 \times 2$ 块和任意 $1 \times 1$ 块构成：$4 + 1 = 5$。
3. $p(A) = \operatorname{diag}(p(1), p(1), p(2))$. 这些是其 $2 \times 2$ 块为标量、维度为 $2 = \deg d_2$ 的 $X$。
:::

::: solution exr:hadj-nilpotent
1. 不变因子是 $x^{p_s} \mid \dots \mid x^{p_1}$ 和 $\gcd(x^a, x^b) = x^{\min(a, b)}$。应用 @thm:hadj-commuting-dimension。
2. $\min(p_i, p_j)$是满足$l \leq p_i$和$l \leq p_j$的$l \geq 1$的个数。先对$i$和$j$求和，得到$\sum_l q_l^2$。
3. $\min(p_i, p_j)$的表各行为$3, 2, 1$；$2, 2, 1$；$1, 1, 1$，总和为$14$。又有$q = (3, 2, 1)$和$9 + 4 + 1 = 14$。
:::

::: solution exr:hadj-compute
1. 最小多项式以$\chi_A$的每个根为根（@cor:canf-char-min）。它有$6$个不同的根，次数为$6$，因此$s = 1$和@eq:hadj-commutant给出$6$。在随机整数矩阵上，这两个函数一致。只要矩阵的$\chi_A$没有重根，测试`TestExercises`就会给出$6$。
2. 每个$P$给出$10$个，因为$X \mapsto PXP^{-1}$将$J$的交换子空间映满到$A$的交换子空间上。对每个特征值，各块为$(2, 1)$，其中$5$如@fig:hadj-commuting所示。
3. $d_1 = (x - 1)(x - 2)$、$d_2 = (x - 1)^2(x - 2)^2$和$e_1 = e_2 = e_3 = (x - 1)(x - 2)$。每个$6$的最大公因式（gcd）的次数为$2$，因此维数是$12$。
:::

::: solution exr:hadj-lean
第一个命题是`TensorProduct.lift.equiv`，其中$\sigma$是$R$的恒等式。第二个命题是`TensorProduct.lift.equiv_apply`，它同样由`rfl`成立。

```lean
open scoped TensorProduct

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] :
    (M →ₗ[R] N →ₗ[R] P) ≃ₗ[R] (M ⊗[R] N →ₗ[R] P) :=
  TensorProduct.lift.equiv (RingHom.id R) M N P

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] (f : M →ₗ[R] N →ₗ[R] P) (m : M) (n : N) :
    TensorProduct.lift.equiv (RingHom.id R) M N P f (m ⊗ₜ n) = f m n :=
  TensorProduct.lift.equiv_apply (RingHom.id R) M N P f m n
```
:::

::: solution exr:hadj-finite-rank
1. 将$t \in V^* \otimes W$写成$\sum_i \varphi_i \otimes w_i$。把每个$w_i$用$w_i$张成空间的一组基表示，并合并同类项。于是$t = \sum_{i=1}^r \varphi_i \otimes w_i$，且$w_1, \dots, w_r$线性无关。若$\theta(t) = 0$，则对每个$v$都有$\sum_i \varphi_i(v) w_i = 0$，所以每个$\varphi_i = 0$，从而$t = 0$。$\theta(t)$的像包含在$w_i$的张成空间中，所以$\theta(t)$的秩有限。反之，设$f$的像以$w_1, \dots, w_r$为基。写出$f(v) = \sum_i \varphi_i(v) w_i$。坐标$\varphi_i$是线性的，所以$f = \theta\bigl(\sum_i \varphi_i \otimes w_i\bigr)$。
2. 如果$V$或$W$是有限维的，那么每个映射$V \to W$的秩都有限。如果两者都是无限维的，就从$V$的一组基中取无穷多个向量$v_1, v_2, \dots$，并在$W$中取线性无关的向量$w_1, w_2, \dots$。令映射满足$v_i \mapsto w_i$，而在其余基向量上取值$0$，则它的秩无限。
:::

::: solution exr:hadj-right-adjunction
1. $gr$是$S$-线性的，因为$(gr)(ns) = g(rns) = g(rn)s$。此外还有$((gr)r')(n) = (gr)(r'n) = g(rr'n) = (g(rr'))(n)$。求和规则也按同样方式验证。
2. 如同证明@thm:hadj-adjunction中交换边的处理方式一样。映射$n \mapsto f(m \otimes n)$是$S$-线性的，而$f(mr \otimes n) = f(m \otimes rn)$说明$m \mapsto f(m \otimes -)$是$R$-线性的。反过来，对于$g$，映射$\beta(m, n) = g(m)(n)$是平衡的，因为$g(mr)(n) = (g(m)r)(n) = g(m)(rn)$。因此@thm:tnsm-universal给出一个加法映射，且是$S$-线性的，因为$g(m)(ns) = g(m)(n)s$。这两个映射互为逆映射。
3. 对于$u: M' \to M$和$v: P \to P'$，第2部分的同构将$v f (u \otimes 1)$变为$v_* \Phi(f) u$，正如@thm:hadj-adjunction的第3部分那样。现在把@prop:hadj-left-adjoint第3和第4部分的证明改到右模上重复一遍。
:::

::: solution exr:hadj-pontryagin
1. 写出 $A \cong \bigoplus_i \mathbb{Z}/n_i$（@cor:snf-abelian-groups）。由 @prop:hadj-sums-products 和 @ex:hadj-cyclic，得 $\widehat{A} \cong \bigoplus_i \operatorname{Hom}(\mathbb{Z}/n_i, \mathbb{Q}/\mathbb{Z}) \cong \bigoplus_i \mathbb{Z}/n_i$。
2. 以这种形式 $a = (a_i)$ 加上一些 $a_j \neq 0$，比如 $0 < a_j < n_j$。设 $\chi(x) = x_j/n_j$。则 $\chi(a) = a_j/n_j \neq 0$ 在 $\mathbb{Q}/\mathbb{Z}$ 中。
3. $\mathrm{ev}$是可加的。如果$\mathrm{ev}(a) = 0$，则对每个$\chi$都有$\chi(a) = 0$，因此由第2部分得$a = 0$。由第1部分两次可知，$\widehat{\widehat{A}}$与$A$具有相同的阶，所以$\mathrm{ev}$是满射的。最后，$\mathrm{ev}_A(a)(\widehat{f}(\chi)) = \chi(f(a)) = \mathrm{ev}_B(f(a))(\chi)$。
:::

::: solution exr:hadj-frobenius1910
1. 由@eq:hadj-commutant可知，维数为$n + \sum_i 2(s - i) \deg d_i$。每个$d_i$的次数至少为$1$，因此总和为$0$当且仅当$s = 1$。
2. 由@thm:canf-jordan可知，$A$相似于各块$J_{p_i(\lambda)}(\lambda)$的直和，而相似矩阵的交换子代数维数相同。块$J_e(\lambda)$只有一个不变因子$(x - \lambda)^e$，因此$V_A \cong \bigoplus_{\lambda, i} k[x]/\bigl((x - \lambda)^{p_i(\lambda)}\bigr)$。由@prop:hadj-sums-products和@prop:hadj-cyclic-hom可知，维数是$\deg \gcd\bigl((x - \lambda)^a, (x - \mu)^b\bigr)$在若干对直和项上的和。当$\lambda \neq \mu$时，它等于$0$；当$\lambda = \mu$时，它等于$\min(a, b)$。
3. 由@thm:canf-rational可知，$V_A = \bigoplus_i k[x]v_i$，其中$v_i$的消去子为$(d_i)$。由于$A$与$A$可交换，$Y$与$A$可交换，因此$Y$是$k[x]$-线性的。投影到直和项$k[x]v_i$上与$A$可交换，所以$Y$将每个直和项映入自身。因此$Yv_s = pv_s$对多项式$p$成立。由于$d_i \mid d_s$，存在$k[x]$-线性映射$\psi_i$，它在其他直和项上取$\psi_i = 0$，且满足$\psi_i(qv_s) = qv_i$。它与$A$可交换，所以$Yv_i = Y\psi_i(v_s) = \psi_i(pv_s) = pv_i$。因此，$k[x]$-线性映射$Y$和$p(A)$在生成元$v_i$及$Y = p(A)$上取值一致，故二者相等。
:::

::: solution exr:hadj-kan1958
1. 将规则应用于$v = f: X \to P$和$1_X$：$\beta_P(f) = \beta_P(f 1_X) = f\beta_X(1_X) = fu$。因此，对每个$P$，$\beta_P = u^*$既是单射又是满射；由@prop:hadj-left-adjoint的第2部分可知，$u$是同构。
2. 令$\beta_P = \Phi^{-1}\alpha_P: \operatorname{Hom}_S(T, P) \to \operatorname{Hom}_S(M \otimes_R N, P)$。对$u = 1$应用@thm:hadj-adjunction的第3部分，得$\Phi(vf) = v_*\Phi(f)$，因此$\Phi^{-1}(v_*g) = v\Phi^{-1}(g)$。于是$\beta_{P'}(vf) = \Phi^{-1}(v_*\alpha_P(f)) = v\beta_P(f)$，再由第1部分得到同构$M \otimes_R N \to T$。
:::
