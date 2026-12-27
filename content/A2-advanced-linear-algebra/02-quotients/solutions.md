---
title: 答案与解法
---

## 自测

::: answer chk:quo-cosets
1. $(5, 5) - (3, 1) = (2, 4) = 2(1, 2)$位于$W$中，所以前两个陪集相等。$(4, 4) - (3, 1) = (1, 3)$不是$(1, 2)$的倍数，所以后两个不相等。
2. 它们是垂直线$\{(a, b, t) : t \in \mathbb{R}\}$，对应平面$z = 0$中的每一个点$(a, b)$。
3. 该子空间有 $2^2 = 4$ 个向量，陪集将 $\mathbb{F}_2^4$ 的 16 个向量分割为 $16/4 = 4$ 个，每组含 4 个向量。
:::

::: answer chk:quo-quotient-space
1. 这条直线具有阶梯基 $(1, 1, 1)$，其主元在第1列。正规形式为 $(2, 3, 5) - 2(1, 1, 1) = (0, 1, 3)$，且 $\dim \mathbb{R}^3/W = 3 - 1 = 2$。
2. 由@prop:quo-coset-equal可知，$v + W = 0 + W$成立当且仅当$v - 0 = v$位于$W$内，且$0 + W$是$V/W$的零点。
:::

::: answer chk:quo-first-isomorphism
1. $\ker T$是$(1, -1, 1)$的张成空间。陪集是与它平行的直线。同构把过$v$的直线映到$T(v)$，并且$T$满射到$\mathbb{R}^2$，因为$T(1, 0, 0) = (1, 0)$和$T(0, 0, 1) = (0, 1)$。所以$\mathbb{R}^3/\ker T \cong \mathbb{R}^2$。
2. 当$W$是$y$轴时，$T$在$W$上为零，因此通过$\mathbb{R}^2/W$分解。当$W$是$x$轴时则不能，因为$T(1, 0) = 1 \neq 0$。
:::

::: answer chk:quo-more-isomorphisms
1. $U \cap W$是$e_2$的张成空间，$U + W$是$e_1, e_2, e_3$的张成空间。两边维数都是$2 - 1 = 3 - 2 = 1$。
2. 由@thm:quo-correspondence可知，包含$W$的$\mathbb{R}^3$的子空间有：平面$W$本身，对应$\{0\}$，以及$\mathbb{R}^3$，对应整个直线$\mathbb{R}^3/W$。
:::

::: answer chk:quo-codimension
1. 映射$p \mapsto (p(0), p'(0))$到$\mathbb{R}^2$是线性的，并且是满射，$1 \mapsto (1, 0)$，$x \mapsto (0, 1)$。它的核是该子空间，所以余维数是2。
2. $x^4 + x + 1 = (x^2 + 1)(x^2 - 1) + x + 2$。余式为$x + 2$，所以陪集是$2 \cdot (1 + (x^2 + 1)) + 1 \cdot (x + (x^2 + 1))$。
:::

::: answer chk:quo-exact-sequences
1. 是的，第一个映射是一对一的，第二个映射是满射的，而$(x, y) \mapsto x - y$的核是直线$x = y$，这是第一个映射的像。
2. $s(t) = (t, 0)$和$s(t) = (0, -t)$都给出$g(s(t)) = t$。
:::

## 练习题

::: solution exr:quo-cosets-r3
1. 是的：$(1, 2, 3) - (3, 2, 1) = (-2, 0, 2) = -2(1, 0, -1)$。
2. 否：$(1, 0, 1)$不是$(1, 0, -1)$的倍数。
3. 它是过$(0, 1, 0)$且平行于$W$的直线$\{(t, 1, -t)\}$。它不是子空间，因为它不包含0。
:::

::: solution exr:quo-equal-cosets
1. 若$u + W = v + W$，则$u = u + 0$位于$v + W$。反之，若$u = v + w$，则$u - v = w$位于$W$，且@prop:quo-coset-equal得出$u + W = v + W$。
2. 若$x$同时属于两者，则由第1部分得$x + W = u + W$和$x + W = v + W$。
3. 子空间包含0。若$0 \in v + W$，则由第1部分得$v + W = 0 + W = W$，所以$v \in W$。反之，当$v + W = W$时，$v \in W$。
:::

::: solution exr:quo-basis-r3
1. 将第二行从第一行中减去得到$(1, 0, -1)$和$(0, 1, 1)$，第1列和第2列出现主元。
2. $(1, 2, 3) - 1 \cdot (1, 0, -1) = (0, 2, 4)$，则$(0, 2, 4) - 2 \cdot (0, 1, 1) = (0, 0, 2)$。
3. 第3列不是主元列，因此$e_3 + W$是基。$(1, 2, 3) + W$的坐标是其正规形的第三个分量，即2。检验：$(1, 2, 3) - (0, 0, 2) = (1, 1, 0) + (0, 1, 1)$位于$W$中。
:::

::: solution exr:quo-affine
1. $W$是平面$x + 2y + z = 0$，而$v = (4, 0, 0)$是一个解。由@thm:solution-structure可知，解为$v + W$。
2. 若$Ax_0 = b$，则$Ax = b$成立当且仅当$A(x - x_0) = 0$，所以解集是$x_0 + \ker A$。若$b$和$b'$确定同一陪集，则该陪集中任一$x$都满足$b = Ax = b'$。
:::

::: solution exr:quo-polynomials-mod-p
1. 模 $x^3 - 2$，$x^3$的陪集是 2 的陪集，$x^4$的陪集是 $2x$的陪集。因此，该陪集是 $3 + 2x$的陪集，坐标为 $(3, 2, 0)$。
2. $x^2 \equiv -2x - 3$，所以$x^3 \equiv -2x^2 - 3x \equiv -2(-2x - 3) - 3x = x + 6 = x + 1$。检验：$(x^2 + 2x + 3)(x - 2) = x^3 - x - 6 = x^3 - x - 1$在$\mathbb{F}_5$上成立。
3. 由@prop:quo-polys-mod-p可知，它有由2个陪集构成的基，所以它有$5^2 = 25$个元素。
:::

::: solution exr:quo-induced-maps
1. 映射$q \circ T \colon V \to V/W$是线性的，并且在$W$上为零，因为$T(w) \in W$。由@thm:quo-universal可知，它可分解为$\bar{T} \circ q$，这就是公式。
2. $T(t, 0, 0) = (t, 0, 0)$，所以 $T(W) \subseteq W$。接下来，$T(e_2) = (1, 1, 0) = e_2 + e_1$，所以 $\bar{T}(e_2 + W) = e_2 + W$，并且 $\bar{T}(e_3 + W) = 2e_3 + W$。矩阵是 $\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$。
3. 这里$e_1 + W = 0 + W$，但$T(e_1) + W = e_2 + W$和$T(0) + W = W$不同，因此该公式无法给出映射。
:::

::: solution exr:quo-hamming
1. $H$的第1、2、4列分别是$e_1$、$e_2$、$e_3$（从低位开始的二进制数字），所以$H$的秩为3。然后是$\dim C = 7 - 3 = 4$，$C$有$2^4 = 16$个码字。
2. $H \colon \mathbb{F}_2^7 \to \mathbb{F}_2^3$是满射，其核为$C$，因此$\bar{H}$是同构映射$\mathbb{F}_2^7 / C \cong \mathbb{F}_2^3$。值$Hx$表示陪集$x + C$，且两个向量属于同一个陪集当且仅当$Hx = Hy$。
3. 零向量的syndrome为0，而$e_j$的syndrome列是$j$的二进制数字，即$j$。这8个syndrome各不相同，共有8个共轭类，因此每个共轭类恰好包含一个这样的向量。
4. 若发送$c$并接收$c + e_j$，则校验码为$H(c + e_j) = He_j$，即二进制形式的$j$。因此，校验码表示错误的位置，加上$e_j$即可纠正之。
:::

::: solution exr:quo-second-iso-example
1. $U \cap W$是$e_3$和$U + W = \mathbb{R}^4$的张成。
2. $e_1 + U \cap W$和$e_2 + U \cap W$构成$U/(U \cap W)$的一个基，$e_1 + W$和$e_2 + W$构成$\mathbb{R}^4/W$的一个基。这个同构将$e_i + U \cap W$映射到$e_i + W$，对$i = 1, 2$成立。
:::

::: solution exr:quo-universal-unique
将$Q$的性质应用于在$W$上为零的$T = q$：存在唯一的$\psi \colon Q \to V/W$满足$\psi \circ p = q$。由@thm:quo-universal应用于$p$，存在唯一的$\varphi \colon V/W \to Q$满足$\varphi \circ q = p$。于是$\psi \circ \varphi \circ q = q$，也有$\mathrm{id} \circ q = q$，因此由@thm:quo-universal的唯一性可得$\psi \circ \varphi = \mathrm{id}$。同样方法，$\varphi \circ \psi \circ p = p = \mathrm{id} \circ p$，再由$Q$的性质可得$\varphi \circ \psi = \mathrm{id}$。所以$\varphi$是同构。它是唯一的，因为$\varphi \circ q = p$在每个陪集上都确定了它。
:::

::: solution exr:quo-alternating-proof
设 $K_i = \ker f_i$，其中 $f_n$是 $V_n$上的零映射，因此有 $K_n = V_n$，且 $K_1 = 0$。精确性给出 $\operatorname{im} f_i = K_{i+1}$。秩-零度定理给出 $\dim V_i = \dim K_i + \dim K_{i+1}$ 对于 $i < n$，以及 $\dim V_n = \dim K_n$。在交错和中，每个 $\dim K_j$与 $2 \leq j \leq n$均出现两次，分别来自 $V_{j-1}$和 $V_j$，符号相反。因此该和为 $\pm \dim K_1 = 0$。
:::

::: solution exr:quo-continuous-mod-zero
1. 映射$f \mapsto (f(0), f(1))$是线性的，核为$W_1$。它是满射的，因为$f(x) = a + (b - a)x$映到$(a, b)$。所以$\operatorname{codim} W_1 = 2$。
2. 将$R$限制在$[0, \tfrac12]$上，所得映射是线性的，核为$W_2$。它是满射：把$[0, \tfrac12]$上的连续函数$g$沿常数$g(\tfrac12)$延拓。由@thm:quo-first-isomorphism得$V/W_2 \cong C[0, \tfrac12]$。该空间包含线性无关的函数$1, x, x^2, \dots$，所以是无限维的。
:::

::: solution exr:quo-sequences-mod-finite
假设$\sum_{k=1}^m c_k a_{\ell_k}$属于$W$，其中$\ell_1, \dots, \ell_m$和$c_1 \neq 0$是互异的素数。第$n = \ell_1^j$项为$c_1$，对每一个$j \geq 1$都成立，因为$\ell_1^j$是$\ell_1$的倍数，且不被其他$\ell_k$整除。因此该序列有无穷多个非零项，产生矛盾。故所有$c_k = 0$均为零。存在无穷多个素数，所以$V/W$是无限维的。
:::

::: solution exr:quo-correspondence-count
由@thm:quo-correspondence可知，$W \mapsto W/U$是从子空间$W \supseteq U$到$\mathbb{F}_q^n / U$的子空间的双射。由@thm:quo-dimension、$\dim W/U = m - k$和$\mathbb{F}_q^n/U \cong \mathbb{F}_q^{n-k}$可知。对于$q = 2$、$n = 4$、$k = 1$、$m = 2$，我们计算$\mathbb{F}_2^3$的直线数量：$(2^3 - 1)/(2 - 1) = 7$个$\mathbb{F}_2^4$平面包含一条给定的直线。
:::

::: solution exr:quo-cardinal-dimension
1. 将$(w_j)_{j \in J}$的基$W$扩展为$V$的一个基，加入新向量$(v_k)_{k \in K}$（@thm:fld-basis-exists）。由@thm:quo-dimension知$v_k + W$是$V/W$的一个基，因此$\dim V = |J| + |K| = \dim W + \dim V/W$。
2. 若$\dim V/W$有限而$\dim V$无限，则$\dim W$无限。对无限基数$\kappa$和有限数$n$，有$\kappa + n = \kappa$，所以$\dim V = \dim W + n = \dim W$。
3. 偶多项式$W$由$1, x^2, x^4, \dots$张成。奇次幂$x + W, x^3 + W, \dots$构成$V/W$的一组基，且两者的维数都是可数的。
:::

::: solution exr:quo-modules
陪集、商空间和$q$的定义只用到加法和数乘，因此可以推广。@thm:quo-universal、@thm:quo-first-isomorphism以及第二、第三同构定理的证明只用到子模的核、像和封闭性，都不用标量的逆，所以对模也成立。@thm:quo-dimension不成立。子模$2\mathbb{Z}$有基$\{2\}$，但其中的向量不属于$\mathbb{Z}$的任何一个基；这是因为$\mathbb{Z}$的每个基都是$\{1\}$或$\{-1\}$。另外，$\mathbb{Z}/2\mathbb{Z}$有两个元素，却根本没有基；因为它对每个元素$x$都满足$2x = 0$。@prop:quo-split对$0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2\mathbb{Z} \to 0$不成立。若存在截面$s$，它会将1的类映到某个整数$n$，且满足$2n = s(0) = 0$，于是$n = 0$。然后$g(s(1)) = 0 \neq 1$。
:::

::: solution exr:quo-normal-form-compute
阶梯形具有$(1, 0, 1, 2)$和$(0, 1, 1, 1)$这两行，第1列和第2列有主元。一个标准形式是$(0, 0, a, b)$，共有25个这样的向量。因此有25个余类，每个余类包含25个向量，且$25 = 5^{4 - 2}$，正如@thm:quo-dimension所述。
:::

::: solution exr:quo-lean-first-iso
```lean
import Mathlib

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

example (f : V →ₗ[K] W) :
    Nonempty ((V ⧸ LinearMap.ker f) ≃ₗ[K] LinearMap.range f) :=
  ⟨f.quotKerEquivRange⟩

example (f : V →ₗ[K] W) (v : V) :
    f.quotKerEquivRange (Submodule.Quotient.mk v) = ⟨f v, LinearMap.mem_range_self f v⟩ :=
  rfl

example [FiniteDimensional K V] (U : Submodule K V) :
    Module.finrank K (V ⧸ U) + Module.finrank K U = Module.finrank K V :=
  Submodule.finrank_quotient_add_finrank U
```

第一个例子给出了同构本身。第二个结论由`rfl`得出：Mathlib 通过公式@thm:quo-first-isomorphism定义了`quotKerEquivRange`。第三个是@eq:quo-dimension，只是项的顺序不同。
:::
