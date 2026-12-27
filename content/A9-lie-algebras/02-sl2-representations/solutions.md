---
title: 答案与解法
---

## 自我检测

::: answer chk:sltw-opening
1. 由@eq:sltw-on-monomials及$m = 5$和$i = 1$，得$e(x^4y) = x^5$，$h(x^4y) = 3x^4y$和$f(x^4y) = 4x^3y^2$。
2. 只有$x^3$的倍数。$x^2y$、$xy^2$、$y^3$的像分别是$x^3$、$2x^2y$、$3xy^2$，它们线性无关。
3. 不对。常数张成一个子模，次数为$1$的多项式也张成一个子模。
:::

::: answer chk:sltw-weights
1. $f^3v$的权是$5 - 6 = -1$。$e^2fv$的权是$5 - 2 + 4 = 7$。
2. 不，因为$e(x^2y) = x^3 \ne 0$。算子$e$消去$x^3 + x^2$，但$h(x^3 + x^2) = 3x^3 + 2x^2$不是它的倍数。所以它不是原始向量。
3. 由@eq:sltw-ef-primitive，$ef^4v = 4(3 - 4 + 1)f^3v = 0$。
:::

::: answer chk:sltw-irreducible
1. $e$的行是$(0, 1), (0, 0)$，$f$的行是$(0, 0), (1, 0)$。它们是@eq:lalg-efh的矩阵。
2. 不对。$V(m)$的权是$m, m - 2, \dots, -m$，都是同一奇偶性。
3. 维数至少为$7$，因为该向量生成了一个$V(6)$的副本。
:::

::: answer chk:sltw-weight-diagrams
1. $a_4 = 1$、$a_2 = 2 - 1 = 1$和$a_0 = 2 - 2 = 0$。该模是$V(4) \oplus V(2)$。
2. 不。这里$n_1 = 2$和$n_{-1} = 1$，但由@prop:sltw-symmetric得$n_{-1} = n_1$。
3. 三。权$0$在$V(4)$中出现两次，权$1$在$V(5)$中出现一次，所以$\dim V_0 + \dim V_1 = 2 + 1 = 3$。
:::

::: answer chk:sltw-triples
1. 对于$t = E_{11} - E_{33}$，有$[t, E_{13}] = (1 + 1)E_{13} = 2E_{13}$和$[t, E_{31}] = -2E_{31}$。还有$[E_{13}, E_{31}] = E_{11} - E_{33} = t$。
2. 不，因为$[2E_{12}, 2E_{21}] = 4(E_{11} - E_{22})$。三元组$(2E_{12}, E_{11} - E_{22}, \tfrac12 E_{21})$是一个 sl₂-三元组。
3. 不。如果$L$是交换的，则$t = [x, y] = 0$，$2x = [t, x] = 0$和$2y = -[t, y] = 0$。但这三个元素不全是$0$。
:::

::: answer chk:sltw-tensor
1. $V(4) \otimes V(1) = V(5) \oplus V(3)$，其中$5 \cdot 2 = 10 = 6 + 4$。
2. 共有$4$个加项：$V(10)$、$V(8)$、$V(6)$和$V(4)$。最小的是$V(4)$。
3. $(V(2) \oplus V(0)) \otimes V(1) = V(3) \oplus V(1) \oplus V(1)$。所以$V(3)$出现一次，$V(1)$出现两次。
:::

::: answer chk:sltw-casimir
1. 在$V(8)$上，有$c = 8 \cdot 10/2 = 40$。对于$c = 5$，我们需要$m(m + 2) = 10$。但$2 \cdot 4 = 8$和$3 \cdot 5 = 15$，所以不存在这样的$m$。
2. 迹是$3 \cdot 4 + 2 \cdot \tfrac32 = 15$。
3. 在$f^mv \ne 0$中成立，因为$f^mv = m!\, v_m$，以及在最后除以$m + 1$的时候。
:::

::: answer chk:sltw-limits
1. $5$在$f(x^5) = 5x^4y$和$e(y^5) = 5xy^4$中的系数。其他的系数是$1, 2, 3, 4$，不是$0$。
2. 是，因为$-2$不是整数$\ge 0$。由$c = 2fe + h + \tfrac12h^2$作用于$v_0$可知，该标量为$-2 + 2 = 0$。
3. $L_k$在$\mathbb{C}^3$上的作用为$w \mapsto \mathbf{e}_k \times w$。向量$v = \mathbf{e}_1 + i\mathbf{e}_2$满足$e'v = v \times v = \mathbf{0}$和$h'v = 2i\, \mathbf{e}_3 \times v = 2i(\mathbf{e}_2 - i\mathbf{e}_1) = 2v$。所以它是权为$2$的原始向量。
:::

::: answer chk:sltw-link-d2
1. 这些划分是$\emptyset$；$(1)$；$(2)$和$(1, 1)$；$(2, 1)$；$(2, 2)$。因此权$4, 2, 0, -2, -4$的重数为$1, 1, 2, 1, 1$和$S^2V(2) = V(4) \oplus V(0)$。
2. 权$ab$。原始向量是$v_0^a$。
3. 在$2 \times 4$框中，大小为$0, 1, 2, 3, 4$的形状有$1, 1, 2, 2, 3$个划分。所以$S^2V(4) = V(8) \oplus V(4) \oplus V(0)$，维数为$15 = 9 + 5 + 1$。
:::

## 练习题

::: solution exr:sltw-v3-matrices
由@eq:sltw-action，其中$\lambda = 3$，$ev_1 = 3v_0$，$ev_2 = 2v_1$，$ev_3 = v_2$和$fv_0 = v_1$，$fv_1 = 2v_2$，$fv_2 = 3v_3$。所以
$$ e = \begin{bmatrix} 0 & 3 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{bmatrix}, \qquad f = \begin{bmatrix} 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 2 & 0 & 0 \\ 0 & 0 & 3 & 0 \end{bmatrix}, \qquad h = \operatorname{diag}(3, 1, -1, -3) . $$
积是$ef = \operatorname{diag}(3 \cdot 1, 2 \cdot 2, 1 \cdot 3, 0) = \operatorname{diag}(3, 4, 3, 0)$和$fe = \operatorname{diag}(0, 3, 4, 3)$。差是$\operatorname{diag}(3, 1, -1, -3) = h$。
:::

::: solution exr:sltw-weights-of-tensor
两个因子的权是$2, 0, -2$和$1, -1$。六个和是$3, 1, 1, -1, -1, -3$。所以$n_3 = 1$和$n_1 = 2$，而由@eq:sltw-multiplicity得$a_3 = 1$和$a_1 = 1$。该模是$V(3) \oplus V(1)$，维数为$4 + 2 = 6$。
:::

::: solution exr:sltw-adjoint
向量$v_0 = e$满足$[h, e] = 2e$和$[e, e] = 0$，所以它是权为$2$的原始向量。然后$v_1 = [f, e] = -h$和$v_2 = \tfrac12[f, -h] = \tfrac12[h, f] = -f$。由@thm:sltw-classification可知，这三个向量按@eq:sltw-action和$\lambda = 2$；它们构成$\mathfrak{sl}_2$的一组基。因此，把$V(2)$的标准基$x^2, 2xy, y^2$映到$e, -h, -f$的线性映射是模的同构。作为验证，$[e, v_1] = -[e, h] = 2e = 2v_0$和$[e, v_2] = -[e, f] = -h = v_1$，正如@eq:sltw-action所述。
:::

::: solution exr:sltw-read-multiplicities
由@eq:sltw-multiplicity，$a_4 = 1$，$a_3 = 2$，$a_2 = 2 - 1 = 1$，$a_1 = 2 - 2 = 0$和$a_0 = 3 - 2 = 1$。该模是$V(4) \oplus 2V(3) \oplus V(2) \oplus V(0)$。维数为$5 + 8 + 3 + 1 = 17$。加项的个数为$5 = n_0 + n_1$。
:::

::: solution exr:sltw-commutation
1. 在$k = 1$时两者都成立：$[h, e] = 2e$和$[f, e] = -h$。如果它们对$k$成立，则$[h, e^{k+1}] = [h, e^k]e + e^k[h, e] = 2ke^{k+1} + 2e^{k+1} = 2(k + 1)e^{k+1}$。第二条规则用$he = e(h + 2)$：
$$ \begin{aligned} [f, e^{k+1}] &= [f, e^k]e + e^k[f, e] = -ke^{k-1}(h + k - 1)e - e^kh \\ &= -ke^k(h + k + 1) - e^kh = -(k + 1)e^k(h + k) . \end{aligned} $$
这是$k + 1$的规则。
2. 由@eq:sltw-ef-primitive得$ef^kv = k(\lambda - k + 1)f^{k-1}v$。再用$e$，把$k - 1$换成$k$，依此类推。经过$k$步后，
$$ e^kf^kv = k!\, \lambda(\lambda - 1) \cdots (\lambda - k + 1)\, v . $$
所以$s$是乘积$k!\, \lambda(\lambda - 1) \cdots (\lambda - k + 1)$。
:::

::: solution exr:sltw-c-scalar
由@eq:sltw-action，其中$\lambda = m$，$efv_i = (i + 1)(m - i)v_i$，$fev_i = i(m - i + 1)v_i$和$h^2v_i = (m - 2i)^2v_i$。所以$cv_i = s_iv_i$，其中
$$ \begin{aligned} s_i &= (im - i^2 + m - i) + (im - i^2 + i) + \tfrac12(m^2 - 4im + 4i^2) \\ &= m + \tfrac12m^2 = \tfrac12m(m + 2) . \end{aligned} $$
含$i$的项全部抵消，所以$c$就是这个标量。迹是$(m + 1) \cdot \tfrac12m(m + 2) = \tfrac12m(m + 1)(m + 2)$。
:::

::: solution exr:sltw-count
1. 由@prop:sltw-complete-reducibility，$V$是模$V(m_j)$的直和，且$\ker e$是各加项中核的直和。在$V(m)$中，$ev_0 = 0$和$ev_i = (m - i + 1)v_{i-1}$，系数不为$0$，其中$1 \le i \le m$。所以在那里$\ker e$由$v_0$张成，维数为$1$。因此$\dim \ker e$是加项的个数。
2. 只需对$V = V(m)$证明。设$\lambda \ge -1$。若$\lambda + 2$不是$V(m)$的权，则无需证明。若是，则$V_{\lambda+2}$由若干$v_i$张成，满足$m - 2i = \lambda + 2 \ge 1$。所以$i < m$，而由$ev_{i+1} = (m - i)v_i$和$m - i \ne 0$可知$e$是满射。
3. 由于$h(ev) = (\lambda + 2)ev$，其中$v \in V_\lambda$，一个向量属于$\ker e$当且仅当它的权空间分量都属于。所以$\dim \ker e$是$\lambda$上$e$在$V_\lambda$上核的维数之和。对于$\lambda < 0$，这个核是$0$，因为原始向量的权至少为$0$。对于$\lambda \ge 0$，由第2部分可知它是$\dim V_\lambda - \dim V_{\lambda+2}$。在对$\lambda = 0, 1, 2, \dots$的求和中，除$\dim V_0 + \dim V_1$外所有项都抵消。
:::

::: solution exr:sltw-square-of-v2
1. 六个乘积$v_iv_j$，其中$i \le j$，构成$S^2V(2)$的基，它们的权是$4, 2, 0, 0, -2, -4$。所以$a_4 = 1$，$a_2 = 1 - 1 = 0$和$a_0 = 2 - 1 = 1$，得到$V(4) \oplus V(0)$。乘积$v_0 \wedge v_1$，$v_0 \wedge v_2$，$v_1 \wedge v_2$构成$\Lambda^2V(2)$的基，权是$2, 0, -2$。所以$\Lambda^2V(2) \cong V(2)$。
2. 重量$0$属于$v_1^2$和$v_0v_2$。由$ev_1 = 2v_0$和$ev_2 = v_1$得到$e(v_1^2) = 2v_1 \cdot 2v_0 = 4v_0v_1$和$e(v_0v_2) = v_0v_1$。因此$v_1^2 - 4v_0v_2$是重量为$0$的本原形式。它是系数为$v_0, v_1, v_2$的二次多项式的判别式。
:::

::: solution exr:sltw-sl3
1. 设$U_i$是由$u_i$生成的子模。由@thm:sltw-classification可知它不可约，并且它有一组以$u_i$开头的标准基。在这组基下，$e$只消去$u_i$的倍数。设$N$是求和映射$U_1 \oplus \dots \oplus U_r \to V$的核。若$N \ne 0$，则由@prop:sltw-primitive-exists可知，$N$包含一个本原向量$(w_1, \dots, w_r)$。每个$w_i \in U_i$都被$e$消去，所以$w_i = b_iu_i$，其中$b_i$是某个标量。于是$b_1u_1 + \dots + b_ru_r = 0$，因此所有$b_i$都是$0$，矛盾。所以$N = 0$，并且这个和是直和。
2. 对于三元组@eq:sltw-root-triple，$\operatorname{ad} E_{12}$杀死$E_{12}$、$E_{13}$、$E_{32}$和$\operatorname{diag}(1, 1, -2)$。它们的权重是$2, 1, 1, 0$。它们线性无关，因此根据第1部分，它们生成$V(2) \oplus V(1) \oplus V(1) \oplus V(0)$，维数为$3 + 2 + 2 + 1 = 8 = \dim \mathfrak{sl}_3$。对于三元组@eq:sltw-principal-triple、$[x', E_{13}] = 0$和$[x', x'] = 0$，其权重为$4$和$2$。所以$E_{13}$和$x'$生成$V(4) \oplus V(2)$，维数为$5 + 3 = 8$。在两种情况下，和均为$\mathfrak{sl}_3$。
:::

::: solution exr:sltw-dual
对偶模具有$(z\varphi)(v) = -\varphi(zv)$。我们取$v_j$中的向量@eq:sltw-action来求值，其中$\varphi_{-1} = \varphi_{m+1} = 0$。首先，$(h\varphi_i)(v_j) = -(m - 2j)\varphi_i(v_j)$，所以$h\varphi_i = -(m - 2i)\varphi_i$。接着，只有当$j = i + 1$时$(e\varphi_i)(v_j) = -(m - j + 1)\varphi_i(v_{j-1})$才不为$0$，所以$e\varphi_i = -(m - i)\varphi_{i+1}$。最后，只有当$j = i - 1$时$(f\varphi_i)(v_j) = -(j + 1)\varphi_i(v_{j+1})$才不为$0$，所以$f\varphi_i = -i\varphi_{i-1}$。

所以$e\varphi_m = 0$且$h\varphi_m = m\varphi_m$，而$\varphi_m$是权重为$m$的本原形式。由@thm:sltw-classification可知，它生成一个$V(m)$的副本，其维数为$m + 1 = \dim V(m)^*$，因此它就是整个$V(m)^*$。这个同构把$v_k$映到
$$ \frac{1}{k!}f^k\varphi_m = \frac{(-1)^k}{k!}m(m - 1) \cdots (m - k + 1)\, \varphi_{m-k} = (-1)^k\binom{m}{k}\varphi_{m-k} . $$
:::

::: solution exr:sltw-triple-product
兰兰调用`Tensor(Tensor(Irreducible(4), Irreducible(3)), Irreducible(2))`得到维数为$60$的模。权重$9, 7, 5, 3, 1$的重数为$1, 3, 6, 9, 11$。函数`Summands`返回
$$ V(9) \oplus 2V(7) \oplus 3V(5) \oplus 3V(3) \oplus 2V(1) . $$
维数之和为$10 + 16 + 18 + 12 + 4 = 60 = 5 \cdot 4 \cdot 3$。直和项的个数为$1 + 2 + 3 + 3 + 2 = 11$。所有权重都是奇数，所以$\dim V_0 + \dim V_1 = 0 + 11$，正如@cor:sltw-count所述。
:::

::: solution exr:sltw-lean
```lean
import Mathlib.Algebra.Lie.Sl2

example (K L V : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [AddCommGroup V] [Module K V] [LieRingModule L V] [LieModule K L V]
    [FiniteDimensional K V] {h e f : L} (t : IsSl2Triple h e f) (v : V) (μ : K)
    (P : t.HasPrimitiveVectorWith v μ) : ∃ n : ℕ, μ = n := by
  exact P.exists_nat
```

名字`exists_nat`是@thm:sltw-classification的第$\lambda = m$部分。Mathlib 对特征为$0$、无零因子的标量环，以及无挠的诺特模陈述了这一结论。有限维$K$向量空间具有这些性质，Lean 能找到它们。
:::

::: solution exr:sltw-clebsch-gordan-vectors
1. 由@eq:sltw-action，$e(v_i \otimes w_{s-i}) = (m - i + 1)v_{i-1} \otimes w_{s-i} + (n - s + i + 1)v_i \otimes w_{s-i-1}$。$eu_s$中$v_i \otimes w_{s-1-i}$的系数是
$$ c_{i+1}(m - i) + c_i(n - s + i + 1) \qquad (0 \le i \le s - 1) . $$
对于$i \le s - 1 < m$我们有$m - i \ne 0$。所以$eu_s = 0$当且仅当$c_{i+1} = -c_i(n - s + i + 1)/(m - i)$对所有这些$i$成立。所以$c_0$固定了所有$c_i$，解是这些倍数。
$$ c_i = (-1)^i(n - s + i)!\,(m - i)! \qquad (0 \le i \le s) . $$
2. 所有$c_i$都非零，所以$u_s \ne 0$。它是权重为$m + n - 2s$的本原向量。$s = 0, \dots, n$的权重互不相同，所以这些$u_s$线性无关。由@exr:sltw-sl3的第1部分可知，它们生成的子模之和是直和，且$u_s$生成一个$V(m + n - 2s)$的副本。这个和的维数是
$$ \sum_{s=0}^{n}(m + n - 2s + 1) = (n + 1)(m + n + 1) - n(n + 1) = (n + 1)(m + 1) , $$
即$V(m) \otimes V(n)$的维数。所以这个和就是整个模。
3. 这里$m = 3$，$n = 2$，$s = 1$，所以$c_0 = 1! \cdot 3! = 6$且$c_1 = -2! \cdot 2! = -4$。除以$2$后得$u_1 = 3v_0 \otimes w_1 - 2v_1 \otimes w_0$。验算：$eu_1 = 3 \cdot 2\, v_0 \otimes w_0 - 2 \cdot 3\, v_0 \otimes w_0 = 0$。
:::

::: solution exr:sltw-second-proof
1. 商$V/W$的维数为$1$，因此它是$V(0)$，且$\mathfrak{sl}_2$通过$0$作用于它。设$W \cong V(m)$。

   若$m \ge 1$，则$c$在$0$上是$V/W$，所以$cV \subseteq W$。在$W$上它是标量$m(m + 2)/2 \ne 0$，所以$cV = W$且$W \cap \ker c = 0$。$c$的核维数为$\dim V - \dim W = 1$，并且它是子模，因为$c$是中心元。所以$V = W \oplus \ker c$。

   若$m = 0$，则$\mathfrak{sl}_2$中每个元素都把$V$映入$W$，并把$W$映到$0$。因此两个算子的乘积都是$0$。于是$h = ef - fe = 0$，且$2e = [h, e] = 0$与$2f = -[h, f] = 0$。这个作用是$0$，而除$W$外的每条直线都是它的补。
2. 若$W = 0$或$W$不可约，则由第1部分得证。否则取一个子模$W'$，使$0 \ne W' \ne W$。在$V/W'$中，子模$W/W'$的余维数为$1$，且维数小于$W$。由归纳假设，它有补模$V'/W'$，满足$V' + W = V$、$V' \cap W = W'$和$\dim V' = \dim W' + 1$。因为$\dim W' < \dim W$，由归纳假设，存在子模$X$满足$V' = W' \oplus X$，其维数为$1$。于是$X \cap W \subseteq X \cap V' \cap W = X \cap W' = 0$。所以$V = W \oplus X$。
3. 线性映射$V \to W$构成一个模，因为在$z(z'\varphi) - z'(z\varphi)$中，项$z\varphi(z'v)$和$z'\varphi(zv)$相互抵消。剩下的是$[z, z']\varphi(v) - \varphi([z, z']v)$。

   设$A$是定义在$\varphi$上的、在$W$上为标量的映射构成的空间，设$B$是定义在$W$上为$0$的映射构成的空间。若$\varphi$是$W$上的标量$a$，则$(z\varphi)(w) = z(aw) - a(zw) = 0$对$w \in W$成立。因此$zA \subseteq B$，且$A$与$B$是子模。$A$的维数为$\dim B + 1$，因为$W \ne 0$以及$V$到$W$的线性投影属于$A$而不属于$B$。由第2部分可知，对子模$\mathbb{C}\psi$有$A = B \oplus \mathbb{C}\psi$。我们将$\psi$缩放，使其在$W$上为单位映射。维数为$1$的模是平凡的，故$z\psi = 0$，即表示$z\psi(v) = \psi(zv)$。因此$\psi : V \to W$是模之间的同态，满足$\psi(w) = w$对$w \in W$成立。其核是一个子模，且$V = W \oplus \ker \psi$。

现在对$\dim V$归纳，得到命题：若$V$既不是$0$，也不可约，则它是两个更小的非零子模的直和，即$W \oplus W'$。
:::

::: solution exr:sltw-char-three
1. 在$K$中，$h$在$x^3, x^2y, xy^2, y^3$上的特征值为$0, 1, -1, 0$和$1 \ne -1$。假设对某个子模$C$有$V = T \oplus C$。因为$h$在$V$上可对角化，所以它在$C$上也可对角化。在$V/T \cong C$上它有特征值$1$，所以$C$包含$1$的一个特征向量。$1$在$V$中的特征子空间为$Kx^2y$，所以$x^2y \in C$。于是$e(x^2y) = x^3 \in C \cap T = 0$，矛盾。半单模的每个子模都有补模（@thm:ssm-equivalent），所以$V$不是半单模。
2. 算子$e$、$h$、$f$都消去$T$，所以$T$的每个子空间都是子模。设$W$是不包含在$T$中的子模。它是它与$h$的各特征子空间之交的和。所以它包含$x^2y$或$xy^2$。因为$f(x^2y) = 2xy^2$与$e(xy^2) = 2x^2y$且$2 \ne 0$在$K$中，所以它两者都包含。于是$e(x^2y) = x^3$和$f(xy^2) = y^3$都在$W$中，进而$W = V$。所以子模是$V$以及$T$的子空间。
:::

::: solution exr:sltw-verma
1. 由@eq:sltw-action、$efv_i = (i + 1)(\lambda - i)v_i$和$fev_i = i(\lambda - i + 1)v_i$。在@exr:sltw-c-scalar的解答中，用$\lambda$代替$m$计算，得到对所有$i$都有$cv_i = (\lambda + \tfrac12\lambda^2)v_i$。
2. 这里$ev_{m+1} = 0$，所以$N$在$e$下不变，在$h$和$f$下也不变。设$W$是不同于$0$和$M_m$的子模。$v_i$是$h$对应于不同特征值的特征向量，所以$W$由其中包含的$v_i$张成。设$i$是满足$v_i \in W$的最小下标。由$f$的公式，对所有$j \ge i$有$v_j \in W$。因为$W \ne M_m$，所以$i \ge 1$。于是$ev_i = (m - i + 1)v_{i-1} \in W$且$v_{i-1} \notin W$，所以$i = m + 1$且$W = N$。

   向量$v_{m+1}$是权重为$m - 2(m + 1) = -m - 2$的本原向量。对所有$j \ge 0$，向量$f^jv_{m+1}/j!$都是$v_{m+1+j}$的非零倍数，因此构成$N$的一组基。由@thm:sltw-classification的第1部分可知，它们服从@eq:sltw-action，其中用$-m - 2$代替$\lambda$。所以$N \cong M_{-m-2}$。因为除去$0$和$M_m$，$N$是唯一的子模，所以它没有补模。
3. $M_\lambda$的权重是$\lambda, \lambda - 2, \dots$。除$\lambda$外，每个权重加上$2$后仍是权重，所以$M_\lambda$固定$\lambda$。因此，对$\lambda \ne \mu$有$M_\lambda \not\cong M_\mu$。当$\lambda(\lambda + 2) = \mu(\mu + 2)$时标量一致，即$(\lambda - \mu)(\lambda + \mu + 2) = 0$。所以当$\lambda \ne \mu$时，它们一致当且仅当$\mu = -\lambda - 2$，这与$M_m$及其子模$N$的情形相同。
:::

::: solution exr:sltw-partitions-in-a-box
1. 设$v_\pi = v_{i_1} \cdots v_{i_a}$，其中$\pi$的各个部分是$i_1 \ge \dots \ge i_a \ge 0$。由@eq:sltw-symmetric-action可知，每次$f$把一个因子$v_i$替换为$(i + 1)v_{i+1}$，或者在$i = b$时替换为$0$。若下标$i < b$出现$q_i$次，则做$q_i$次替换得到相同的乘积。所以
$$ fv_\pi = \sum_{i < b,\ q_i > 0} q_i(i + 1)\, v_{\pi'_i} , $$
其中，当一部分$i$变为$i + 1$时，$\pi'_i$来自$\pi$。在图中，这使长度为$i$的第一行多出一个单元格。这些就是在方框内给$\pi$添加单元格的全部方法，其系数均为正整数。
2. 由@eq:sltw-box-weight，$P_s$的张成空间是$\lambda = ab - 2s > 0$的权重空间。该模是若干模的直和，即$V(k)$。在$V(k)$中，算子$f$只消去$v_k$的倍数，这些倍数的权重为$-k \le 0$。因此，$f$在每个正权重空间上都是单射。它将$P_s$的张成空间映入$P_{s+1}$的张成空间，所以$p(s) \le p(s + 1)$。
3. $f$从$P_s$的张成空间到$P_{s+1}$的张成空间的矩阵，其秩为$p(s)$。因此它有一个大小为$p(s)$的方子阵，其行列式不为$0$。在这个行列式的展开式中，某个乘积不为$0$。它给每个$\pi \in P_s$选一个不同的$\pi' \in P_{s+1}$，且对应位置的元素非零。由第1部分，$\pi'$是将$\pi$添加一个单元格得到的。
4. 令$M = \lfloor ab/2 \rfloor$。若$s < M$，则$2s < ab$，且第3部分给出一个单射$P_s \to P_{s+1}$。方框中的补集将$P_s$变为$P_{ab-s}$，并反转包含关系。若$s \ge M$，则$2(ab - s - 1) < ab$。因此，对大小$ab - s - 1$应用第3部分，得到单射$P_{s+1} \to P_s$，它删去一个单元格。

   将每个划分与其在这些映射下的像连接起来。在大小$M$以下，每个划分恰好连接到下一个较大大小中的一个，且至多连接到下一个较小大小中的一个，因为这些映射是单射。在大小$M$以上，情况相同，只是较大与较小互换。因此，方框中的划分按包含关系分成若干个互不相交的链，每条链恰好包含$P_M$中的一个元素。共有$p(M)$条链。反链在每条链中至多有一个元素，因此至多有$p(M)$个元素。
:::

::: solution exr:sltw-spin
1. 每个迹为$0$的复矩阵$z$，都可写成$a + ib$，其中$a = \tfrac12(z - z^*)$，$b = \tfrac{1}{2i}(z + z^*)$属于$\mathfrak{su}_2$。这种分解的两部分唯一，因为$i\,\mathfrak{su}_2$由满足$z^* = z$且迹为$0$的矩阵组成。因此，$\mathfrak{sl}_2(\mathbb{C}) = \mathfrak{su}_2 \oplus i\,\mathfrak{su}_2$。若$\mathfrak{su}_2$通过复线性映射作用于$V$，则令$(a + ib)v = av + i(bv)$。模法则对$\mathfrak{su}_2$成立，且两边都是复双线性的，所以它对$\mathfrak{sl}_2(\mathbb{C})$也成立。反过来，我们限制这个作用。对这两个代数来说，不变的复子空间是相同的。因此，不可约模是$V(m)$，每个维度$m + 1 = 2j + 1$对应一个，其中$j = m/2$。
2. $J_k = iu_k = \tfrac12\sigma_k$。所以$J_1 = \tfrac12(e + f)$，$J_2 = \tfrac12(-ie + if)$，且$J_3 = \tfrac12h$。作为模上的算子，
$$ J_1^2 + J_2^2 = \tfrac14(e + f)^2 - \tfrac14(e - f)^2 = \tfrac12(ef + fe), \qquad J_3^2 = \tfrac14h^2 . $$
这个和是$\tfrac12(ef + fe + \tfrac12h^2) = \tfrac12c$。在$V(2j)$上，$J_3$的特征值为$j, j - 1, \dots, -j$。算子$\tfrac12c$是标量$\tfrac14 \cdot 2j(2j + 2) = j(j + 1)$。
3. $V(1) \otimes V(1) = V(2) \oplus V(0)$，因此总自旋为$1$或$0$。以$V(1)$的基$x, y$表示，自旋$1$的状态由$x \otimes x$、$x \otimes y + y \otimes x$、$y \otimes y$张成，自旋$0$的状态为$x \otimes y - y \otimes x$。
4. $u_3 = -iJ_3 = -\tfrac{i}{2}h$通过$v_k$作用于$-\tfrac{i}{2}(m - 2k)$。所以$e^{2\pi u_3}$通过$v_k$作用于$e^{-\pi i(m - 2k)} = (-1)^{m - 2k} = (-1)^m$。在$SU(2)$中，矩阵$e^{2\pi u_3}$等于$-I$，它表示绕第三轴旋转一整圈。对于自旋$\tfrac12$，$m = 1$，旋转一整圈会使态向量乘以$-1$。旋转两整圈得到单位矩阵。
:::
