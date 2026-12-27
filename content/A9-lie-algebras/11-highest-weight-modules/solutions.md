---
title: 答案与解法
---

## 自我检测

::: answer chk:hwm-opening
1. 向量 $e_i \otimes e_j^*$ 的权是 $\varepsilon_i - \varepsilon_j$。因此，权包括六个根和 $0$，前者的重数为 $1$，后者的重数为 $3$。伴随模在 $0$ 处的重数为 $2$。其余各点一致。
2. $e_1^ie_2^je_3^k$与$i + j + k = 3$的乘积的权是$i\varepsilon_1 + j\varepsilon_2 + k\varepsilon_3$。十个权是顶点$3\varepsilon_i$处的三个点、每条边上的两个点，以及中心的$0$，取自$e_1e_2e_3$。所有重数都是$1$。该向量是$e_1^3$。
3. 设 $v = \sum_{i \leq j} c_{ij}e_ie_j$。则 $E_{12}v = c_{12}e_1^2 + 2c_{22}e_1e_2 + c_{23}e_1e_3$，所以 $c_{12} = c_{22} = c_{23} = 0$。现在 $E_{23}v = c_{13}e_1e_2 + 2c_{33}e_2e_3$，所以 $c_{13} = c_{33} = 0$。这就剩下 $v = c_{11}e_1^2$。
:::

::: answer chk:hwm-weights
1. $\varepsilon_1 = \omega_1$、$\varepsilon_2 = -\omega_1 + \omega_2$和$\varepsilon_3 = -\omega_2$。只有$\varepsilon_1$是支配权。
2. 对于$A_2$有$-\omega_1 = (-1, 0)$，然后$s_1$给出$(1, -1)$，$s_2$给出$(0, 1)$，所以答案是$\omega_2$。对于$B_2$和$G_2$，元素$-1 = w_0$属于$W$，所以答案是$\omega_1$。
3. 对于$\mathfrak{sl}_2$成立：$\langle\tfrac12\alpha_1, \alpha_1\rangle = 1$，且它是$V(1)$的最高权。对于$\mathfrak{sl}_3$不成立，因为$\langle\tfrac12\alpha_1, \alpha_2\rangle = -\tfrac12$不是整数。
:::

::: answer chk:hwm-highest
1. $E_{1n}$就是这样的一个例子：当$i < j$时，括号$[E_{ij}, E_{1n}]$为$0$，因为$j \neq 1$且$i \neq n$。它的权是$\varepsilon_1 - \varepsilon_n = \alpha_1 + \dots + \alpha_{n-1}$。
2. 不能。假设$(v, v')$是权为$\nu$的最高权向量，并生成$V \oplus V'$。那么$v$生成$V$，$v'$生成$V'$。所以二者都不是$0$，且都是权为$\nu$的最高权向量。一个模的最高权是唯一的，所以两个最高权都等于$\nu$。但它们不同。
:::

::: answer chk:hwm-verma
1. $\min(4, 2) + 1 = 3$。对于$\gamma = \alpha_1 + \alpha_2$，单项式是$E_{21}E_{32}v_\lambda$和$E_{31}v_\lambda$。
2. 平凡模$\mathbb{C}$是最高权为$0$的不可约最高权模，所以它是$L(0)$。模$N(0)$的权都是$-\gamma$，其中$\gamma \in Q^+$，$\gamma \neq 0$，重数为$p(\gamma)$。
:::

::: answer chk:hwm-sl2
1. 由$c$的标量作用，$M(\lambda)$只能落在$M(\lambda)$和$M(-\lambda - 2)$中。由@prop:hwm-sl2-verma，第二种情形发生在$m = -\lambda - 2$取整数值$\geq 0$时。所以答案是满足$\lambda \leq -2$的整数。
2. $e$把每个$v_i$映到$(\lambda - i + 1)v_{i-1}$。所以核由$v_0$以及满足$i \geq 1$和$i = \lambda + 1$的$v_i$张成。若$\lambda$是整数且$\geq 0$，维数为$2$；否则为$1$。
3. $\lambda(h_{\alpha_1}) = 2$和$\lambda(h_{\alpha_2}) = 0$。这些向量是权为$2\varepsilon_1 - 3\alpha_1 = -\varepsilon_1 + 3\varepsilon_2$的$E_{21}^3v_\lambda$，以及权为$2\varepsilon_1 - \varepsilon_2 + \varepsilon_3$的$E_{32}v_\lambda$。
:::

::: answer chk:hwm-finite
1. 仅当$\lambda = 0$时成立。维数为$1$的模只有一个权空间，所以$W$确定$\lambda$，而$s_i\lambda = \lambda$对所有$i$给出$\langle\lambda, \alpha_i\rangle = 0$。该模$L(0)$是平凡模。
2. 仅$f_2$。这里$\langle\lambda, \alpha_2\rangle = 0$，所以$f_2v = 0$，就像在@thm:hwm-dominant-finite的证明中那样。如果$f_1$的某次幂零化$v$，那么$U(S_1)v$就是有限维的，由@thm:sltw-classification可知$\tfrac12$是整数。
3. 满足$\leq (2, 0)$的支配权是$(2, 0)$和$(0, 1)$。轨道是$(2, 0), (-2, 2), (0, -2)$和$(0, 1), (1, -1), (-1, 0)$。它们是对称平方的六个点。
:::

::: answer chk:hwm-examples
1. 它是$L(\omega_2)$，其中$\omega_2 = \varepsilon_1 + \varepsilon_2$。它的对偶是$L(\omega_{4-2})$，所以它同构于自己的对偶。
2. 它是$L(0, 2)$，其权为$-2\varepsilon_i$和$-\varepsilon_i - \varepsilon_j$，其中$i < j$。
3. 伴随模是不可约的$L(\theta)$。基灵型给出$\mathfrak{g}$与$\mathfrak{g}^*$之间的同构。所以$L(\theta) \cong L(-w_0\theta)$，且$-w_0\theta = \theta$。
:::

::: answer chk:hwm-limits
1. 条件是$(\lambda + \rho)(h) = \lambda + 1$为整数且$\geq 1$。所以$\lambda$是整数且$m \geq 0$，而这一步给出$-m - 2$。这些是可约模$M(m)$及其子模。
2. 对$i = 1, 2$，$(\lambda + \rho)(h_{\alpha_i}) = \tfrac12$不是整数。对于$\beta = \alpha_1 + \alpha_2$，有$h_\beta = h_{\alpha_1} + h_{\alpha_2}$和$(\lambda + \rho)(h_\beta) = 1$。所以对$\beta$的一步得到$\lambda - \alpha_1 - \alpha_2$。这里没有单根能给出这样的步骤。
:::

## 练习题

::: solution exr:hwm-fundamental-a2
1. 对于$\omega_1 = x\alpha_1 + y\alpha_2$，方程是$2x - y = 1$和$-x + 2y = 0$。所以$x = 2y$，$3y = 1$和$\omega_1 = \tfrac13(2\alpha_1 + \alpha_2)$。交换两个根得到$\omega_2$。
2. 当$(\alpha_i, \alpha_i) = 2$时，有$\langle\lambda, \alpha_i\rangle = (\lambda, \alpha_i)$。所以$(\omega_1, \omega_1) = \tfrac13(2 \cdot 1 + 0) = \tfrac23$，也有$(\omega_2, \omega_2) = \tfrac23$，而$(\omega_1, \omega_2) = \tfrac13(2 \cdot 0 + 1) = \tfrac13$。长度为$\sqrt{2/3}$。夹角的余弦是$\tfrac12$，所以角是$60^\circ$。
:::

::: solution exr:hwm-index-a2
1. 由@exr:hwm-fundamental-a2，得$a\omega_1 + b\omega_2 = \tfrac13(2a + b)\alpha_1 + \tfrac13(a + 2b)\alpha_2$。由于$2a + b = 3a - (a - b)$和$a + 2b = 3b + (a - b)$，两个系数都是整数当且仅当$3$整除$a - b$。
2. 映射$\Lambda \to \mathbb{Z}/3$，$a\omega_1 + b\omega_2 \mapsto a - b$是满同态，其核为$Q$。它把$0$、$\omega_1$、$\omega_2$分别映到$0$、$1$、$-1$。
:::

::: solution exr:hwm-triangles
1. $\varepsilon_1$、$\varepsilon_2 = \varepsilon_1 - \alpha_1$和$\varepsilon_3 = \varepsilon_1 - \alpha_1 - \alpha_2$。对偶方面：$-\varepsilon_3$、$-\varepsilon_2 = -\varepsilon_3 - \alpha_2$和$-\varepsilon_1 = -\varepsilon_3 - \alpha_1 - \alpha_2$。
2. $h_{\alpha_1} = \operatorname{diag}(1, -1, 0)$和$h_{\alpha_2} = \operatorname{diag}(0, 1, -1)$。所以$\varepsilon_1, \varepsilon_2, \varepsilon_3$给出$(1, 0)$、$(-1, 1)$和$(0, -1)$。权$-\varepsilon_3, -\varepsilon_2, -\varepsilon_1$给出$(0, 1)$、$(1, -1)$和$(-1, 0)$。
:::

::: solution exr:hwm-partition
1. 根$\alpha_1 + \alpha_2$出现$c$次，$\alpha_1$和$\alpha_2$各出现$2 - c$次，占有$c = 0, 1, 2$的比例。
2. 有三种：$\alpha_1 + 2\alpha_2$一次；$\alpha_1 + \alpha_2$和$\alpha_2$各一次；$\alpha_1$一次，$\alpha_2$两次。
3. 单根是正根。所以$\gamma$的系数给出$\gamma$的一个族，当$p(\gamma) \geq 1$时。在$k\alpha_i$的族中，任何正根在另一个单根处的系数都不能为正。唯一不带这种系数的正根是$\alpha_i$，因为$\alpha_i$的其他正倍数都不是根。所以$\alpha_i$出现$k$次，且这是唯一的族。
:::

::: solution exr:hwm-index-rank-two
1. 对于$B_2$，有$\omega_1 = \alpha_1 + \alpha_2$和$\omega_2 = \tfrac12(\alpha_1 + 2\alpha_2)$。所以$a\omega_1 + b\omega_2 = (a + \tfrac b2)\alpha_1 + (a + b)\alpha_2$，它属于$Q$当且仅当$b$为偶数。商的阶是$2$。对于$G_2$，令$\omega = 2\alpha_1 + \alpha_2$。那么$\langle\omega, \alpha_1\rangle = 4 - 3 = 1$和$\langle\omega, \alpha_2\rangle = -2 + 2 = 0$，所以$\omega = \omega_1$。同样地，$\langle 3\alpha_1 + 2\alpha_2, \alpha_1\rangle = 6 - 6 = 0$和$\langle 3\alpha_1 + 2\alpha_2, \alpha_2\rangle = -3 + 4 = 1$。所以$\Lambda = Q$。
2. $\Lambda$中的每个元素都是某个$\sum c_i\varepsilon_i$限制到$H$的结果，其中$c_i$为整数，因为$\omega_k = \varepsilon_1 + \dots + \varepsilon_k$。这些整数在给全体加同一个整数后唯一。所以$\sum c_i$在模$n$意义下良定义，得到同态$\Lambda \to \mathbb{Z}/n$，其中$\omega_1 \mapsto 1$。它是满射。若$\sum c_i = nc$，则从每个$c_i$中减去$c$，不妨设$\sum c_i = 0$。于是$\sum c_i\varepsilon_i = \sum_k (c_1 + \dots + c_k)\alpha_k \in Q$。反过来，根映到$0$。所以核是$Q$，而$\Lambda/Q \cong \mathbb{Z}/n$由$\omega_1$的类生成。
:::

::: solution exr:hwm-finite-dominant
1. 对于$\beta = \sum k_i\alpha_i \in \Phi^+$，有$(\lambda + \beta)(h) = \lambda(h) + \sum k_i$加上$\sum k_i \geq 1$。所以$\lambda + \beta$不是权，且$L_\beta v \subseteq V_{\lambda + \beta} = 0$。
2. 向量$v$生成$V$，所以$V$是最高权为$\lambda$的最高权模。由@thm:hwm-structure，每个其他权都是$\mu = \lambda - \sum k_i\alpha_i$，其中$k_i \geq 0$为整数且不全为$0$。所以$\lambda(h) - \mu(h) = \sum k_i \geq 1$。
3. 由@prop:hwm-weights-integral，$\lambda \in \Lambda$，且$s_i\lambda = \lambda - \langle\lambda, \alpha_i\rangle\alpha_i$是一个权。所以由第2部分，$\lambda(h) - (s_i\lambda)(h) = \langle\lambda, \alpha_i\rangle$是$0$或至少是$1$。故$\lambda$是支配的，且由@thm:hwm-classification得$V \cong L(\lambda)$。$\lambda$的唯一性见第2部分：数$\lambda(h)$只是对一个权取得最大。
:::

::: solution exr:hwm-sl-n-fundamental
1. 设$w = \sum c_Se_S$被所有$E_{i,i+1}$零化，并设$S \neq \{1, \dots, k\}$。那么存在$i$，满足$i + 1 \in S$和$i \notin S$。向量$E_{i,i+1}w$是所有$\pm c_Te_{T'}$之和，其中$T$满足$i + 1 \in T$和$i \notin T$，而$T'$是把$T$中的$i$换成$i + 1$所得。这些集合$T'$互不相同，所以$c_S = 0$。因此$w$是$e_1 \wedge \dots \wedge e_k$的倍数。由韦伊定理，该模是不可约模的直和。每个不可约模都有一个最高权向量（@prop:hwm-finite-dominant），且这些向量线性无关。所以只有一个直和项。
2. 设 $u_k = e_1 \wedge \dots \wedge e_k$，取每个 $k$ 的 $\Lambda^k\mathbb{C}^n$ 个因子 $p_k$。设 $u$ 为向量 $u_k$ 的张量积，每个 $p_k$ 次。它不是 $0$。元素 $x \in \mathfrak{g}$ 对张量积的作用是其对各个因子作用的和。因此 $\mathfrak{n}^+u = 0$，且 $u$ 的权重为 $\sum p_k\omega_k$。当所有 $p_k$ 均为 $0$ 时，取平凡模。
3. 子模$U(\mathfrak{g})u$是有限维的最高权模，其最高权为$\lambda = \sum p_k\omega_k$。由@cor:hwm-irreducible知它是不可约的，因此是$L(\lambda)$。由@prop:hwm-lattice-basis可知，每一个主导权都具有这种形式。
:::

::: solution exr:hwm-verma-free
1. 设 $h_i' = h_i - \lambda(h_i)$。对于固定的指数 $a$ 和 $c$，乘积 $y^ah_1^{b_1} \cdots h_\ell^{b_\ell}x^c$ 与 $y^a(h_1')^{b_1} \cdots (h_\ell')^{b_\ell}x^c$ 张成同一个空间，因为 $h_i$ 可交换。第二个乘积的展开式中，第一个乘积是最高次项。因此，根据 PBW 定理，乘积 $y^a(h')^bx^c$ 也是 $U(\mathfrak{g})$ 的一组基。设 $J$ 为那些满足 $(b, c) \neq (0, 0)$ 的项的张成空间。其余的项是 $y^a$，构成 $U(\mathfrak{n}^-)$ 的一组基。所以 $U(\mathfrak{g}) = U(\mathfrak{n}^-) \oplus J$，我们必须证明 $J = I_\lambda$。

若$(b, c) \neq (0, 0)$，则$y^a(h')^bx^c$的最后一个因子是某个$x_j$或$h_i'$。所以$J \subseteq I_\lambda$。反过来，设$\chi : U(\mathfrak{b}) \to \mathbb{C}$是代数同态，满足$\chi(h) = \lambda(h)$和$\chi(\mathfrak{n}^+) = 0$。它存在，因为$[\mathfrak{b}, \mathfrak{b}] \subseteq \mathfrak{n}^+$。它在基元素$(h')^bx^c$（其中$(b, c) \neq (0, 0)$）上取$0$，在$1$上取$1$。所以这些元素的张成空间$K$是$\chi$的核，且$K$是$U(\mathfrak{b})$的理想。现在$U(\mathfrak{g}) = U(\mathfrak{n}^-)U(\mathfrak{b})$且$J = U(\mathfrak{n}^-)K$。$I_\lambda$的生成元都在$K$中，所以
$$ I_\lambda \subseteq U(\mathfrak{g})K = U(\mathfrak{n}^-)U(\mathfrak{b})K = U(\mathfrak{n}^-)K = J . $$

2. 由第1部分可知，$y^a$的类构成一组基。设$\overline{1}$为$1$的类。它不是$0$，且生成整个商空间。对于$h \in H$，有$h\overline{1} = \lambda(h)\overline{1}$，因为$h - \lambda(h) \in I_\lambda$。同样，对$x \in \mathfrak{n}^+$，有$x\overline{1} = 0$。

3. 由泛性质可知，存在同态$\varphi : M(\lambda) \to U(\mathfrak{g})/I_\lambda$，满足$\varphi(v_\lambda) = \overline{1}$。元素$u \otimes 1$张成$M(\lambda)$，且每个$u$都是形如$y^aw$的乘积之和，其中$w \in U(\mathfrak{b})$。由于$y^aw \otimes 1 = \chi(w)y^a \otimes 1$，向量$y^av_\lambda$张成$M(\lambda)$。现在$\varphi$把它们映到第2部分的基。因此它们线性无关，且$\varphi$是双射。
:::

::: solution exr:hwm-sl2-verma
1. 数$\lambda - 2i$两两不同，所以每个权空间都是直线$\mathbb{C}v_i$。由@lem:hwm-weights，$W$是其中若干条直线的和，并且$i$存在。若$i \geq 1$，则$ev_i \in W$是$v_{i-1}$的倍数，而它在$W$中。所以$ev_i = 0$。对$i = 0$这也成立。
2. 向量$v_i$是权重为$\mu = \lambda - 2i$的最高权向量。至于$v_0$，$cv_i = \tfrac12\mu(\mu + 2)v_i$。所以
$$ 0 = (\lambda - \mu)(\lambda + \mu + 2) = 4i(\lambda - i + 1) . $$
所以$i = 0$或$i = \lambda + 1$。在第二种情形下，$\lambda = i - 1$是整数$\geq 0$。向量$f^kv_i$是$v_{i+k}$的非零倍数，因此$W$包含所有满足$j \geq i$的$v_j$，不含其他向量。所以子模是$0$和$M(\lambda)$；当整数$\lambda \geq 0$时，还有$v_{\lambda+1}, v_{\lambda+2}, \dots$的张成空间。这个张成空间是子模，因为$ev_{\lambda+1} = 0$。
3. 同态$M(\mu) \to M(\lambda)$对应于$M(\lambda)$中权为$\mu$且满足$ew = 0$的向量$w$。该权空间是直线或$0$。所以，当$\mu = \lambda$，或当$\lambda$是整数$\geq 0$且$\mu = -\lambda - 2$时，维数为$1$。其余情形下维数为$0$。
:::

::: solution exr:hwm-endomorphisms
1. 设$v$生成$V$，设$\varphi : V \to V$是同态。则$\varphi(v)$的权为$\lambda$，且$V_\lambda = \mathbb{C}v$。所以$\varphi(v) = sv$，其中$s$是数。对$u \in U(\mathfrak{g})$，有$\varphi(uv) = u\varphi(v) = suv$。所以在$V = U(\mathfrak{g})v$上$\varphi = s$。
2. 设$z$属于中心。映射$w \mapsto zw$与$U(\mathfrak{g})$可交换，因此是同态$V \to V$。由第1部分可知，它是数。设$z$以数$s$作用在$M(\lambda)$上。则它在$M(\lambda)$的每个商模上以$s$作用，而$V$就是其中之一。
:::

::: solution exr:hwm-depth
1. 在深度$k$处，$(a, b) = (k, 0), (k - 1, 1), \dots, (0, k)$的值为$1$；$1, 1$；$1, 2, 1$；$1, 2, 2, 1$；$1, 2, 3, 2, 1$。因此$d_0, \dots, d_4 = 1, 2, 4, 6, 9$。在$(1, 1)$处的值是$2$，在$(2, 2)$处的值是$3$。
2. 按相同顺序，数值为$1$；$1, 1$；$1, 2, 1$；$1, 2, 3, 1$；$1, 2, 4, 3, 1$。和为$1, 2, 4, 7, 11$。
3. 一个使用$\alpha_1 + \alpha_2$恰好$c$次、且$\alpha_1$和$\alpha_2$一起出现$k - 2c$次的序列，其深度为$k$。这样共有$k - 2c + 1$个序列。所以$d_k = \sum_{0 \leq c \leq k/2} (k - 2c + 1)$。对$k = 2r$，这是从$1$到$2r + 1$的奇数之和，等于$(r + 1)^2 = (k + 2)^2/4$。对$k = 2r + 1$，这是从$2$到$2r + 2$的偶数之和，等于$(r + 1)(r + 2) = ((k + 2)^2 - 1)/4$。两种情形下都是$\lfloor (k + 2)^2/4 \rfloor$。
:::

::: solution exr:hwm-lean
```lean
import Mathlib

example (L M : Type*) [LieRing L] [LieAlgebra ℂ L] [LieRing.IsNilpotent L]
    [AddCommGroup M] [Module ℂ M] [LieRingModule L M] [LieModule ℂ L M]
    (χ ψ : L → ℂ) (h : χ ≠ ψ) :
    Disjoint (LieModule.genWeightSpace M χ) (LieModule.genWeightSpace M ψ) := by
  exact (LieModule.iSupIndep_genWeightSpace ℂ L M).pairwiseDisjoint h
```

定理说明，每个空间与其余所有空间之和的交集是$0$。引理`iSupIndep.pairwiseDisjoint`取其余空间中的一个。
:::

::: solution exr:hwm-structure
1. 设$w \in V'$，$u' \in U(\mathfrak{g})$。则对所有$u$，$\xi(uu'w) = 0$，所以$u'w \in V'$。因此$V'$是子模。由于$\xi(1 \cdot v) = 1$，$v \notin V'$，且$V' \neq V$。设$W \neq V$是子模，$w \in W$。若$\xi(w) \neq 0$，则$w$在$V_\lambda = \mathbb{C}v$中的分量是$v$的非零倍数。由@lem:hwm-weights，它在$W$中，于是$W = V$，矛盾。所以在$W$上$\xi = 0$。对$w \in W$和$u \in U(\mathfrak{g})$，有$uw \in W$和$\xi(uw) = 0$。所以$W \subseteq V'$。
2. 设$w \in V$，对所有$u \in U(\mathfrak{n}^+)$有$\xi(uw) = 0$。由 PBW 定理，$U(\mathfrak{g})$由乘积$y^ah^bx^c$张成，其中$h^b$是$h_1, \dots, h_\ell$的单项式。若$a \neq 0$，则$y^ah^bx^cw$属于空间$L_{-\beta}V_\mu \subseteq V_{\mu - \beta}$的和。所有$\mu$都满足$\leq \lambda$，所以$\mu - \beta \neq \lambda$，且$\xi$在其上取值为$0$。若$a = 0$，则$h^b$把权为$\lambda$的分量乘以数$s$，且$\xi(h^bx^cw) = s\xi(x^cw) = 0$。
3. 写$e_1 = E_{12}$、$e_2 = E_{23}$、$f_1 = E_{21}$、$f_2 = E_{32}$。我们使用$[e_i, f_i] = h_{\alpha_i}$和$[e_1, f_2] = [e_2, f_1] = 0$。向量$f_2v$在$h_{\alpha_2}$时取值为$b - 2$，在$h_{\alpha_1}$时取值为$a + 1$。所以$e_1f_1f_2v = (a + 1)f_2v$和$e_2f_1f_2v = bf_1v$。同样地，$e_1f_2f_1v = af_2v$和$e_2f_2f_1v = (b + 1)f_1v$。这给出了下表。

| | $f_1f_2v$ | $f_2f_1v$ |
|---|---|---|
| $e_2e_1$ | $(a + 1)b\,v$ | $ab\,v$ |
| $e_1e_2$ | $ab\,v$ | $a(b + 1)\,v$ |

向量$f_1f_2v$和$f_2f_1v$是权$\lambda - \alpha_1 - \alpha_2$的权空间的一组基，因为$[f_1, f_2] = -E_{31}$。乘积$e_2e_1$和$e_1e_2$张成$U(\mathfrak{n}^+)$中把该权提升到$\lambda$的那部分。所以由第2部分可知，该权处的空间$N(\lambda)$是该矩阵的核，而$\dim L(\lambda)_{\lambda - \alpha_1 - \alpha_2}$是它的秩。行列式是
$$ ab\bigl((a + 1)(b + 1) - ab\bigr) = ab(a + b + 1) . $$
当$ab(a + b + 1) \neq 0$时，秩是$2$。当$a = b = 0$时，秩是$0$。其他情况下，有的元素不是$0$，秩是$1$。

伴随模具有 $a = b = 1$。秩为 $2$，是六边形中心处的重数。对于 $\mathbb{C}^3$ 与 $(1, 0)$，其对偶模与 $(0, 1)$ 和 $S^2\mathbb{C}^3$ 以及 $(2, 0)$ 的秩为 $1$，如图所示。
:::

::: solution exr:hwm-dominant-finite
1. 由@lem:hwm-simple-step可知，每个$f_i^{m_i+1}v$都是权为$\lambda - (m_i + 1)\alpha_i$的最高权向量。它生成的子模的权是$\leq \lambda - (m_i + 1)\alpha_i < \lambda$。因此$N'_\lambda = 0$，且$v$在$V = M(\lambda)/N'$中的像$\bar v$不是$0$。
2. 由$N'$的定义，在$V$中我们有$f_i^{m_i+1}\bar v = 0$。$L(\lambda)$的不可约性仅用于这第一步。被$f_i$的某个幂零化的向量全体，由@eq:hwm-leibniz构成一个子模，并且它包含生成$V$的$\bar v$。$V$的权为$\leq \lambda$，因此$e_i$的幂零化每个向量。最后两步仅用到这一点、@thm:hwm-structure和@prop:sltw-symmetric。因此$W$置换$V$的权，而这些权只有有限多个，所以$\dim V$是有限的。
3. $V$是有限维最高权模，因此不可约（@cor:hwm-irreducible）。所以$N'$是极大子模，且是唯一的，即$N(\lambda)$（@thm:hwm-structure）。
4. 这里$m_1 = 1$和$m_2 = 0$，所以关系是$f_1^2v = 0$和$f_2v = 0$。权为$\lambda - \alpha_1 - \alpha_2$的空间由$f_1f_2v = 0$和$f_2f_1v$张成。由$f_1^2v$生成的$N'$的权是$\leq \lambda - 2\alpha_1$，所以不含这个权。在由$f_2v$生成的子模中，只有$f_1f_2v$的倍数有这个权。该空间在$M(\lambda)$中维数是$2$，所以维数是$2 - 1 = 1$。它是$\mathbb{C}^3$的权$\varepsilon_3$。
:::

::: solution exr:hwm-dual
1. 由@thm:hwm-dominant-finite，得$\dim V_{w_0\lambda} = \dim V_\lambda = 1$。若$w_0\lambda - \alpha_i$为一个质量，则$w_0^{-1}(w_0\lambda - \alpha_i) = \lambda - w_0^{-1}\alpha_i$也应为一个质量。由于$w_0^{-1}\alpha_i$是负根，此质量为$> \lambda$，矛盾。因此$f_iu = 0$。
2. 对于$h \in H$，$(h\xi)(x) = -\xi(hx)$是$-(w_0\lambda)(h)\xi(x)$在每个权重空间中的$x$。因此，$\xi$具有权重$-w_0\lambda$。向量$e_i\xi$是$x \mapsto -\xi(e_ix)$。它只能在$V_{w_0\lambda - \alpha_i} = 0$上非零，所以$e_i\xi = 0$。由@lem:hwm-generators，$\xi$是最高权向量。子模$N = U(\mathfrak{g})\xi$维数有限，所以$N \cong L(-w_0\lambda)$由@cor:hwm-irreducible。在$V$上的所有$N$作用为$0$的向量构成一个子模，且不包含$u$，所以它是$0$。因此，$N = V^*$。
3. 映射$v \otimes w \mapsto v \wedge w$与$\mathfrak{g}$可交换，因为$x$作用于楔积时，等于其在各个因子上的作用之和。一个$x \in \mathfrak{sl}_n$作用于$e_1 \wedge \dots \wedge e_n$时，等同于其迹，即$0$。因此，$v \mapsto (w \mapsto v \wedge w)$是同态$\Lambda^k\mathbb{C}^n \to (\Lambda^{n-k}\mathbb{C}^n)^*$。它不是$0$，因为在$S$的补集$S'$上，有$e_S \wedge e_{S'} \neq 0$。两个模都是不可约的，所以它是同构。交换$k$与$n - k$。
4. $L(a, b)^* \cong L(b, a)$，所以条件是$a = b$。
:::

::: solution exr:hwm-small-modules
1. 坐标为$(p_1, p_2)$的权重依次是$(0, 1)$、$(0, 1) - (-1, 2) = (1, -1)$、$(1, -1) - (2, -2) = (-1, 1)$和$(-1, 1) - (-1, 2) = (0, -1)$。这些值各不相同。设$v_1 = v$、$v_2 = f_2v_1$、$v_3 = f_1v_2$和$v_4 = f_2v_3$。由@ex:hwm-b2知，所有权重的重数都是$1$。因此，任何未列出的$f_i$或$e_i$都会给出一个不存在的权重，所以它们的取值为$0$。对$S_2$，向量$v_1$是权重为$1$的本原向量，所以$v_2 \neq 0$且$e_2v_2 = v_1$。对$S_1$，向量$v_2$是权重为$1$的本原向量，所以$v_3 \neq 0$且$e_1v_3 = v_2$。对$S_2$，向量$v_3$是权重为$1$的本原向量，所以$v_4 \neq 0$且$e_2v_4 = v_3$。因此非零值为$f_2v_1 = v_2$、$f_1v_2 = v_3$、$f_2v_3 = v_4$、$e_2v_2 = v_1$、$e_1v_3 = v_2$和$e_2v_4 = v_3$。
2. 权重是四个点$\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2)$中任意两点之和。我们得到$\pm\varepsilon_1 \pm \varepsilon_2$各一次，$\pm\varepsilon_1$和$\pm\varepsilon_2$各两次，$0$出现四次：$4 + 8 + 4 = 16$。最高权重是$2\omega_2$，且$L(0, 2)$是一个直和项。它是伴随模，八个根各出现一次，$0$出现两次。剩下的权重是$\pm\varepsilon_1$、$\pm\varepsilon_2$各一次和$0$两次。其中最高的是$\omega_1$，它给出$L(1, 0)$，其中$0$出现一次。最后一个权重$0$给出$L(0, 0)$。所以该模是$L(0, 2) \oplus L(1, 0) \oplus L(0, 0)$，维数分别为$10 + 5 + 1$。
3. 若$x \neq 0$的权重为$\mu$，且$e_ix = 0$、$m = \langle\mu, \alpha_i\rangle > 0$，则对$k \leq m$有$f_i^kx \neq 0$（@thm:sltw-classification）。从$\omega_1 = 2\alpha_1 + \alpha_2$开始，其中$\langle\omega_1, \alpha_1\rangle = 1$。路径上的权重依次为$2\alpha_1 + \alpha_2$、$\alpha_1 + \alpha_2$、$\alpha_1$、$0$、$-\alpha_1$、$-\alpha_1 - \alpha_2$、$-2\alpha_1 - \alpha_2$。我们需要的值是$\langle\alpha_1 + \alpha_2, \alpha_2\rangle = 1$、$\langle\alpha_1, \alpha_1\rangle = 2$、$\langle-\alpha_1, \alpha_2\rangle = 1$和$\langle-\alpha_1 - \alpha_2, \alpha_1\rangle = 1$。在每一串的起始处，$e_i$给出$0$。对$\alpha_1 + 2\alpha_2$，$2\alpha_1$、$-\alpha_1 + \alpha_2$和$-\alpha_2$既不是短根，也不是$0$，所以它们不是权重。因此这七个向量都非零。
4. 权重是六个短根和$0$构成的列表中两个不同元素之和。长根是两个短根以夹角$60^\circ$相加，只有一种方式。短根$\beta$等于$\beta + 0$，也是六边形中其两个邻根之和，所以重数为$2$。权重$0$在$3$中出现$\beta + (-\beta)$次。总和为$6 + 12 + 3 = 21$。最高权重是$\omega_2$，所以$L(0, 1)$是一个直和项，所有根各出现一次，$0$出现两次。剩下的是各短根各一次，以及$0$一次，它们正是$L(1, 0)$的权重。由@cor:hwm-finite-classification，其余部分是形如$L(\mu)$的模的直和，其最高权重$\omega_1$给出直和项$L(1, 0)$，维数为$7$。
:::

::: solution exr:hwm-verma-maps
写出$e_1 = E_{12}$和$e_2 = E_{23}$。由于$E_{13} = [e_1, e_2]$，被$e_1$和$e_2$零化的权重向量是最高权向量或$0$。我们有$\lambda(h_{\alpha_1}) = A - 1$和$\lambda(h_{\alpha_2}) = B - 1$。在$U(\mathfrak{n}^-)$中令$f_3 = [f_1, f_2] = -E_{31}$。它与$f_1$和$f_2$交换，因为$2\alpha_1 + \alpha_2$和$\alpha_1 + 2\alpha_2$不是根。

1. 设 $w = (c_1f_1f_2 + c_2f_2f_1)v_\lambda$。交换关系给出
$$ e_1w = (c_1A + c_2(A - 1))f_2v_\lambda, \qquad e_2w = (c_1(B - 1) + c_2B)f_1v_\lambda . $$
当$B = 1 - A$时，第二个系数是$-(c_1A + c_2(A - 1))$。因此$c_1 = A - 1$，$c_2 = -A$是一个解，且两个数不全为$0$。向量$f_1f_2v_\lambda$和$f_2f_1v_\lambda$线性无关，所以$w \neq 0$。

2. 算子$\operatorname{ad} f_1$是$U(\mathfrak{n}^-)$的导子，满足$f_2 \mapsto f_3 \mapsto 0$。所以
$$ (\operatorname{ad} f_1)^k(f_2^n) = n(n - 1) \cdots (n - k + 1)\, f_2^{n-k}f_3^k , $$
这就是$0$对于$k > n$。在PBW基$f_1^if_2^jf_3^k$中，元素$F(A)$是不同单项式$f_1^{n-k}f_2^{n-k}f_3^k$的组合。$k = 0$的系数是$1$。所以$F(A) \neq 0$。

设$l$和$r$分别为左乘和右乘$f_1$。它们交换，且$r = l - \operatorname{ad} f_1$。因此对整数$A \geq n$
$$ f_2^nf_1^A = r^A(f_2^n) = \sum_{k=0}^{A} (-1)^k \binom{A}{k} f_1^{A-k}(\operatorname{ad} f_1)^k(f_2^n) = f_1^{A-n}F(A) , $$
因为含有$k > n$的项是$0$。

3. 由于$\lambda(h_{\alpha_1}) = A - 1 \geq 0$是整数，$f_1^Av_\lambda$是权重为$\lambda - A\alpha_1$（@lem:hwm-simple-step）的最高权向量。该权重在$h_{\alpha_2}$处的值为$B - 1 + A = n - 1 \geq 0$。因此由同一引理，$f_2^nf_1^Av_\lambda$是$0$或一个最高权向量。设$z = F(A)v_\lambda$和$q = A - n \geq 0$。由第2部分，$e_1$和$e_2$零化$f_1^qz$。

由@cor:pbw-domain和@prop:hwm-verma-free可知，$f_1$在$M(\lambda)$上是单射的。由于$e_2$与$f_1$可交换，故$f_1^qe_2z = e_2f_1^qz = 0$。因此$e_2z = 0$成立。$z$的权为$\lambda - n\beta$，其在$h_{\alpha_1}$处的取值为$A - 1 - n = q - 1$。若$q = 0$，则$e_1z = 0$已成立。若$q \geq 1$，则由@eq:sltw-commutation可知……
$$ 0 = e_1f_1^qz = f_1^qe_1z + qf_1^{q-1}(h_{\alpha_1} - q + 1)z = f_1^qe_1z , $$
且$e_1z = 0$。由第2部分，$z \neq 0$。所以$z$是最高权向量。

4. 固定$n$，让$A$变化，且$B = n - A$。在PBW基中，$F(A)$的系数是$A$的多项式。对基中的$u$，$e_iuv_\lambda$是若干基向量的线性组合，其系数是$\lambda(h_{\alpha_1}) = A - 1$和$\lambda(h_{\alpha_2}) = n - A - 1$的多项式。因此$e_iF(A)v_\lambda$的系数是$A$的多项式。由第3部分，对所有整数$A \geq n$，它们都是$0$。有无穷多个零点的多项式是$0$。所以对每个$A \in \mathbb{C}$，$e_1$和$e_2$都零化$F(A)v_\lambda$，且由第2部分，该向量不$0$。

对根$\beta$走一步，得到一个非零同态$M(\lambda - n\beta) \to M(\lambda)$。对单根，@lem:hwm-simple-step也给出一个。所有这些映射都是单射（@prop:hwm-verma-injective）。所以沿一条链的映射复合不为$0$。
:::

::: solution exr:hwm-harish-chandra
1. 由PBW定理，乘积$y^ah^bx^c$是$U(\mathfrak{g})$的一组基，其中$h^b$是$h_1, \dots, h_\ell$中的单项式。满足$a = 0$且$c = 0$的那些构成$U(H)$的一组基。我们证明其余的项张成$R = \mathfrak{n}^-U(\mathfrak{g}) + U(\mathfrak{g})\mathfrak{n}^+$。每一项都以某个$y_j$开头或以某个$x_j$结尾，所以属于$R$。反之，设$y \in \mathfrak{n}^-$。乘积$y\,y^ah^bx^c$是形如$y^{a'}h^bx^c$的项之和。这里$yy^a$属于$\mathfrak{n}^-U(\mathfrak{n}^-)$，所以只出现$a' \neq 0$的那些项：满足$\mathfrak{n}^- \mapsto 0$的代数同态$U(\mathfrak{n}^-) \to \mathbb{C}$把$yy^a$映到$0$，并取出$1$的系数。同理，$y^ah^bx^cx$与$x \in \mathfrak{n}^+$的乘积是含$c' \neq 0$的项之和。

2. 若$u \in U(H)$，则$\pi(uh) = uh$且$\psi(uh) = \psi(u)\lambda(h)$。若$u \in \mathfrak{n}^-U(\mathfrak{g})$，则$uh$也在其中，两边都是$0$。若$u = u'x$且$x \in \mathfrak{n}^+$，则$uh = u'hx + u'[x, h]$。这属于$U(\mathfrak{g})\mathfrak{n}^+$，且两边都是$0$。由第1部分，这三种情况足够了。第二个等式成立，因为$ux \in U(\mathfrak{g})\mathfrak{n}^+$和$\pi(ux) = 0$。

3. 设$u \in J_\lambda$和$u'' \in U(\mathfrak{g})$。则对一切$u'$都有$\psi(u'u''u) = 0$，所以$u''u \in J_\lambda$。因此$J_\lambda$是左理想。由于$\psi(1 \cdot 1) = 1$，故$1 \notin J_\lambda$。由第2部分，对一切$u'$有$\psi(u'x) = 0$和$\psi(u'(h - \lambda(h))) = 0$。所以$J_\lambda$包含这些元素。

4. 设$K \neq U(\mathfrak{g})$是包含$\mathfrak{n}^+$以及所有$h - \lambda(h)$的左理想。模$V = U(\mathfrak{g})/K$由类$\overline{1} \neq 0$生成。该类的权为$\lambda$，并且$\mathfrak{n}^+$使它变为零。因此$V$是最高权模，且$V_\lambda = \mathbb{C}\overline{1}$（@thm:hwm-structure）。

设 $u \in U(\mathfrak{g})$。由第1部分可知，可将 $u = \pi(u) + u_1 + u_2$ 用 $u_1 \in \mathfrak{n}^-U(\mathfrak{g})$ 和 $u_2 \in U(\mathfrak{g})\mathfrak{n}^+$ 表示。则有 $\pi(u)\overline{1} = \psi(u)\overline{1}$ 和 $u_2\overline{1} = 0$。向量 $u_1\overline{1}$ 位于空间 $V_\mu$ 与 $\mu \neq \lambda$ 的和中，因为 $\mathfrak{n}^-$ 降低了权重。所以 $\psi(u)$ 是 $\overline{1}$ 在 $u\overline{1}$ 中的系数。若 $u \in K$，则 $u\overline{1} = 0$，因此 $\psi(u) = 0$。对于 $u \in K$ 和 $u' \in U(\mathfrak{g})$，有 $u'u \in K$，且 $\psi(u'u) = 0$。故 $K \subseteq J_\lambda$。

所以$J_\lambda$包含每一个这样的$K$。一个不同于$U(\mathfrak{g})$且包含$J_\lambda$的左理想就是这样的$K$，因此$J_\lambda$是极大的。它是唯一包含这些元素的极大理想。商模$U(\mathfrak{g})/J_\lambda$是不可约的，并且是最高权为$\lambda$的最高权模。由@thm:hwm-classification可知，它同构于$L(\lambda)$。
:::
