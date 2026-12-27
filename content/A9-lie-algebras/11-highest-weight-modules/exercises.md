---
title: 练习
---

::: exercise exr:hwm-fundamental-a2 {level=1}
1. 解$A_2$的$\langle\omega_i, \alpha_j\rangle = \delta_{ij}$，其中$\omega_i = x\alpha_1 + y\alpha_2$。证明$\omega_1 = \tfrac13(2\alpha_1 + \alpha_2)$和$\omega_2 = \tfrac13(\alpha_1 + 2\alpha_2)$。
2. 设根的长度为$\sqrt2$。求$\lvert\omega_1\rvert$以及$\omega_1$与$\omega_2$之间的夹角。
:::

::: exercise exr:hwm-index-a2 {level=1}
设$\Lambda$和$Q$是$A_2$的格。不要用@prop:hwm-index。

1. 证明 $a\omega_1 + b\omega_2 \in Q$当且仅当 $a - b$能被 $3$整除。
2. 推出$\Lambda/Q$的阶为$3$，且它的元素可由$0$、$\omega_1$、$\omega_2$代表。
:::

::: exercise exr:hwm-triangles {level=1}
设$\mathfrak{g} = \mathfrak{sl}_3$，其单根为$\alpha_1$和$\alpha_2$。

1. 把$\mathbb{C}^3$及其对偶的权重写成$\lambda - k\alpha_1 - l\alpha_2$的形式，其中$\lambda$是最高权重。
2. 对六个权重$\mu$中的每一个，求出数对$(\mu(h_{\alpha_1}), \mu(h_{\alpha_2}))$。
:::

::: exercise exr:hwm-partition {level=1}
1. 对$\mathfrak{sl}_3$，列出$p(2\alpha_1 + 2\alpha_2) = 3$所计数的那些族。
2. 设正根为$\alpha_1$、$\alpha_2$、$\alpha_1 + \alpha_2$、$\alpha_1 + 2\alpha_2$，如$B_2$中那样。列出$\alpha_1 + 2\alpha_2$对应的族。
3. 证明：对每个$\gamma \in Q^+$都有$p(\gamma) \geq 1$；对每个单根$\alpha_i$和每个整数$k \geq 0$，都有$p(k\alpha_i) = 1$。
:::

::: exercise exr:hwm-index-rank-two {level=2}
1. 对$B_2$，直接证明$a\omega_1 + b\omega_2 \in Q$当且仅当$b$为偶数。对$G_2$，直接证明$\omega_1$和$\omega_2$属于$Q$。
2. 对$A_{n-1}$，证明$\Lambda/Q$是由$\omega_1$的类生成的$n$阶循环群。使用映射$\sum c_i\varepsilon_i \mapsto \sum c_i$。
:::

::: exercise exr:hwm-finite-dominant {level=2}
这是@prop:hwm-finite-dominant的第二个证明。设$V$是有限维不可约模，设$h \in H$是满足对所有$i$都有$\alpha_i(h) = 1$的元素。

1. 设$\lambda$为$V$的一个权，使得$\lambda(h)$的实部尽可能大。证明每一个非零$v \in V_\lambda$都是最高权向量。
2. 证明对$V$的每个其他权重$\mu$都有$\mu(h) < \lambda(h)$，即$\lambda(h) - \mu(h)$是整数$\geq 1$。
3. 将此应用于$\mu = s_i\lambda$，推出$\lambda$是支配的。
:::

::: exercise exr:hwm-sl-n-fundamental {level=2}
设 $\mathfrak{g} = \mathfrak{sl}_n$。

1. 证明一个被$E_{12}, E_{23}, \dots, E_{n-1,n}$作用为零的$\Lambda^k\mathbb{C}^n$向量是$e_1 \wedge \dots \wedge e_k$的倍数。由韦伊定理可得$\Lambda^k\mathbb{C}^n$不可约。
2. 设 $p_1, \dots, p_{n-1} \geq 0$ 为整数。在 $\mathbb{C}^n$ 的外幂张量积中，求一个权为 $\sum p_k\omega_k$ 的最高权向量。
3. 不借助@thm:hwm-dominant-finite，推出$L(\lambda)$对$\mathfrak{sl}_n$的每个支配权重$\lambda$都是有限维的。
:::

::: exercise exr:hwm-verma-free {level=2}
这是@prop:hwm-verma-free的第二个证明，不用张量积的直和。设$I_\lambda$是$U(\mathfrak{g})$由$\mathfrak{n}^+$和所有满足$h \in H$的$h - \lambda(h)$生成的左理想。

1. 证明作为向量空间有$U(\mathfrak{g}) = U(\mathfrak{n}^-) \oplus I_\lambda$。
2. 证明$U(\mathfrak{g})/I_\lambda$是最高权模，其最高权为$\lambda$，且单项式$y^a$的类构成该模的一个基。
3. 证明$U(\mathfrak{g})/I_\lambda \cong M(\lambda)$。推出向量$y^av_\lambda$线性无关。
:::

::: exercise exr:hwm-sl2-verma {level=2}
设$\mathfrak{g} = \mathfrak{sl}_2$且$\lambda \in \mathbb{C}$。本题用第二种方法求$M(\lambda)$的子模。只用公式@eq:hwm-sl2-action，以及这一事实：$c$是$M(\lambda)$上的数$\tfrac12\lambda(\lambda + 2)$。

1. 设$W \neq 0$为一个子模，设$i$是满足$v_i \in W$的最小指标。证明$i$存在，并且$v_i$是一个最高权向量。
2. 利用$c$证明$i = 0$，或证明以下情形之一：$\lambda$是整数$\geq 0$且$i = \lambda + 1$。求$M(\lambda)$的所有子模。
3. 对所有$\lambda, \mu \in \mathbb{C}$，求$\dim \operatorname{Hom}(M(\mu), M(\lambda))$。
:::

::: exercise exr:hwm-endomorphisms {level=2}
设$V$是以$\lambda$为最高权重的最高权重模。

1. 证明每个同态$V \to V$都是乘以一个数。
2. 证明$U(\mathfrak{g})$的中心中的每个元素在$V$上都按乘以一个数的方式作用，且这个数只依赖于$\lambda$。
:::

::: exercise exr:hwm-depth {level=2 compute=true}
$M(\lambda)$ 的权重 $\lambda - (k_1\alpha_1 + \dots + k_\ell\alpha_\ell)$ 的深度为 $k_1 + \dots + k_\ell$。

1. 用@alg:hwm-verma-dims计算$\mathfrak{sl}_3$中所有满足$a + b \leq 4$的$p(a\alpha_1 + b\alpha_2)$。设$d_k$是深度$k$处重数之和。求$d_0, \dots, d_4$。
2. 对$B_2$进行相同处理，取@exr:hwm-partition的正根。
3. 证明：$d_k = \lfloor (k + 2)^2/4 \rfloor$ 对于 $\mathfrak{sl}_3$ 和所有 $k \geq 0$ 成立。
:::

::: exercise exr:hwm-lean {level=2 lean=true}
在Mathlib中，`LieModule.genWeightSpace M χ`是幂零李代数上模`M`中函数`χ`的广义权空间。`M`的维数可能是无穷。请在Lean中证明：不同函数对应的两个这样的空间交集为$0$。使用`LieModule.iSupIndep_genWeightSpace`，它说明所有这些空间相互独立。

```lean
import Mathlib

example (L M : Type*) [LieRing L] [LieAlgebra ℂ L] [LieRing.IsNilpotent L]
    [AddCommGroup M] [Module ℂ M] [LieRingModule L M] [LieModule ℂ L M]
    (χ ψ : L → ℂ) (h : χ ≠ ψ) :
    Disjoint (LieModule.genWeightSpace M χ) (LieModule.genWeightSpace M ψ) := by
  sorry
```
:::

::: exercise exr:hwm-structure {level=3}
设$V$是以$\lambda$为最高权重、由最高权重向量$v$生成的最高权重模。定义线性函数$\xi : V \to \mathbb{C}$，使$\xi(v) = 1$，且对所有$\mu \neq \lambda$都有$\xi(V_\mu) = 0$。设
$$ V' = \{w \in V : \xi(uw) = 0 \text{ for all } u \in U(\mathfrak{g})\} . $$

1. 证明$V'$是子模，$V' \neq V$，且$V'$包含每个子模$W \neq V$。这是@thm:hwm-structure第4部分的第二个证明。
2. 证明只需检验$u \in U(\mathfrak{n}^+)$的条件即可。
3. 设$\mathfrak{g} = \mathfrak{sl}_3$且$V = M(\lambda)$，并令$a = \lambda(h_{\alpha_1})$$b = \lambda(h_{\alpha_2})$。将$E_{23}E_{12}$和$E_{12}E_{23}$作用在$E_{21}E_{32}v$和$E_{32}E_{21}v$上。对所有$a, b \in \mathbb{C}$，求$L(\lambda)$在权重$\lambda - \alpha_1 - \alpha_2$处的维数。将结果与@sec:hwm-opening中的图比较。
:::

::: exercise exr:hwm-dominant-finite {level=3}
设$\lambda$为支配权重，$m_i = \langle\lambda, \alpha_i\rangle$，并设$v = v_\lambda$为$M(\lambda)$的最高权重向量。设$N'$是由向量$f_1^{m_1+1}v, \dots, f_\ell^{m_\ell+1}v$生成的$M(\lambda)$的子模。

1. 证明 $M(\lambda)/N' \neq 0$。
2. 证明$M(\lambda)/N'$具有有限维。
3. 推导出 $N' = N(\lambda)$。
4. 对于$\mathfrak{sl}_3$和$\lambda = \omega_1$，从这些关系中求出$L(\lambda)$在$\lambda - \alpha_1 - \alpha_2$处的维数。
:::

::: exercise exr:hwm-dual {level=3}
设 $V = L(\lambda)$ 与 $\lambda \in \Lambda^+$。

1. 证明$V_{w_0\lambda}$可由一个向量$u$张成，且对所有$i$有$f_iu = 0$。
2. 设$\xi \in V^*$在$u$上为$1$，在所有其他权重空间上为$0$。证明$\xi$是$V^*$的一个最高权向量，并求其权重。由此再次推导@prop:hwm-dual，使用韦伊定理或@cor:hwm-irreducible。
3. 证明外积给出一个非零的$\mathfrak{sl}_n$-同态$\Lambda^k\mathbb{C}^n \otimes \Lambda^{n-k}\mathbb{C}^n \to \Lambda^n\mathbb{C}^n$，且最后一个模是平凡的。推导出$(\Lambda^k\mathbb{C}^n)^* \cong \Lambda^{n-k}\mathbb{C}^n$。
4. 对于哪些$(a, b)$，模$L(a, b)$的$\mathfrak{sl}_3$与其对偶模同构？
:::

::: exercise exr:hwm-small-modules {level=3}
1. 设$\mathfrak{g}$为类型$B_2$，且设$v$是$L(0, 1)$的一个最高权向量。证明$v$、$f_2v$、$f_1f_2v$和$f_2f_1f_2v$构成一组基。求$e_1, e_2, f_1, f_2$在此基上的作用。
2. 求$L(0, 1) \otimes L(0, 1)$的权重及其重数，并将此模分解为不可约模。
3. 设$\mathfrak{g}$为类型$G_2$，且设$v$是$L(1, 0)$的一个最高权向量。证明$f_1f_2f_1^2f_2f_1v \neq 0$，并列出路径上的七个向量所具有的权。
4. 对于$G_2$求权重$\Lambda^2L(1, 0)$的重数。证明$\Lambda^2L(1, 0) \cong L(0, 1) \oplus L(1, 0)$。
:::

::: exercise exr:hwm-verma-maps {level=4 source=verma1968}
设 $\mathfrak{g} = \mathfrak{sl}_3$, $\beta = \alpha_1 + \alpha_2$, $f_1 = E_{21}$ 和 $f_2 = E_{32}$。对 $\lambda \in H^*$，取 $A = (\lambda + \rho)(h_{\alpha_1})$ 和 $B = (\lambda + \rho)(h_{\alpha_2})$。则 $(\lambda + \rho)(h_\beta) = A + B$。假设 $n = A + B$ 是整数 $\geq 1$。我们寻找 $M(\lambda)$ 中权为 $\lambda - n\beta$ 的最高权向量。

1. 对于$n = 1$，找出不全为$0$的数$c_1, c_2$，使得$(c_1f_1f_2 + c_2f_2f_1)v_\lambda$是最高权向量。
2. 对每一个$A \in \mathbb{C}$，令
$$ F(A) = \sum_{k=0}^{n} (-1)^k \binom{A}{k} f_1^{n-k} (\operatorname{ad} f_1)^k(f_2^n) \in U(\mathfrak{n}^-) . $$
证明 $F(A) \neq 0$，以及对所有整数 $A \geq n$，有 $f_1^{A-n}F(A) = f_2^nf_1^A$。
3. 设 $A \geq n$ 为一个整数。证明 $F(A)v_\lambda$ 是一个最高权向量。
4. 证明对每一个$A \in \mathbb{C}$都成立。由此对$\mathfrak{sl}_3$推得：若$\mu \preceq \lambda$，则存在一个非零同态$M(\mu) \to M(\lambda)$。
:::

::: exercise exr:hwm-harish-chandra {level=4 source=harishchandra1951}
本题构造不可约模$L(\lambda)$作为$U(\mathfrak{g})$的商模，无需使用张量积。令$\lambda \in H^*$。

1. 证明 $U(\mathfrak{g}) = U(H) \oplus \bigl(\mathfrak{n}^-U(\mathfrak{g}) + U(\mathfrak{g})\mathfrak{n}^+\bigr)$。
2. 设$\pi : U(\mathfrak{g}) \to U(H)$为投影，设$\psi(u)$为$\lambda$在$\pi(u)$上的值：将具有$h \mapsto \lambda(h)$的代数同态$U(H) \to \mathbb{C}$作用于$\pi(u)$。证明$\psi(uh) = \lambda(h)\psi(u)$与$\psi(ux) = 0$对$u \in U(\mathfrak{g})$成立，$h \in H$与$x \in \mathfrak{n}^+$也成立。
3. 设 $J_\lambda = \{u \in U(\mathfrak{g}) : \psi(u'u) = 0 \text{ for all } u' \in U(\mathfrak{g})\}$。证明 $J_\lambda$ 是一个非 $U(\mathfrak{g})$ 的左理想，它包含 $\mathfrak{n}^+$ 以及所有 $h - \lambda(h)$。
4. 证明$J_\lambda$是唯一包含这些元素的最大左理想，并且$U(\mathfrak{g})/J_\lambda \cong L(\lambda)$。
:::
