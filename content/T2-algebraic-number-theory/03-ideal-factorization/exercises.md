---
title: 练习
---

::: exercise exr:idfn-norm-three {level=1}
在 $\mathbb{Z}[\sqrt{-5}]$ 中，设 $\mathfrak{p}_3 = (3, 1 + \sqrt{-5})$。证明它的范数为 $3$。求 $\mathfrak{p}_3^2$ 的赫尔米特标准形，以及这个理想的生成元。
:::

::: exercise exr:idfn-minus-six {level=1}
在 $\mathbb{Z}[\sqrt{-6}]$ 中，设 $\mathfrak{a} = (2, \sqrt{-6})$ 和 $\mathfrak{b} = (3, \sqrt{-6})$。

1. 证明 $\mathfrak{a}^2 = (2)$，并说明 $\mathfrak{a}$ 不是主理想。
2. 使用$\mathfrak{a}$和$\mathfrak{b}$来说明两个因式分解$6 = 2 \cdot 3 = -(\sqrt{-6})^2$。
:::

::: exercise exr:idfn-prime-norm {level=1}
证明：$\mathcal{O}_K$ 中范数为素数的理想是一个素理想。$K$ 中每个素理想的范数都是素数吗？
:::

::: exercise exr:idfn-gauss-four {level=1}
找出 $\mathbb{Z}[i]$ 中范数为 $4$ 的所有理想，以及所有范数为 $5$ 的理想。
:::

::: exercise exr:idfn-primes {level=2}
证明 @prop:idfn-primes。可使用 @exr:nfld-infinitely-many-primes。
:::

::: exercise exr:idfn-norm-inside {level=2}
证明对 $\mathcal{O}_K$ 的每个非零理想 $\mathfrak{a}$，都有 $\operatorname{N}\mathfrak{a} \in \mathfrak{a}$。在 $\mathfrak{a}$ 中，$\operatorname{N}\mathfrak{a}$ 总是最小的正整数吗？
:::

::: exercise exr:idfn-finite {level=2}
用@exr:idfn-norm-inside证明@prop:idfn-finite。
:::

::: exercise exr:idfn-pid-gcd {level=2}
设$R$为主理想整环，且$(a, b) = (g)$中含$a, b \in R$。

1. 证明：$g$ 是 $a$ 和 $b$ 的一个最大公因数，并且 $g = ra + sb$，其中 $r, s \in R$。
2. 证明 $2$ 和 $1 + \sqrt{-5}$ 在 $\mathbb{Z}[\sqrt{-5}]$ 中的最大公因数是 $1$，但 $1$ 不能写成 $2r + (1 + \sqrt{-5})s$ 的形式。
:::

::: exercise exr:idfn-prime-to-six {level=2}
在 $\mathbb{Z}[\sqrt{-5}]$ 中，找出与 $\mathfrak{p}_2 = (2, 1 + \sqrt{-5})$ 同属一个类、且范数与 $6$ 互素的理想。哪一个 $\lambda \in \mathbb{Q}(\sqrt{-5})$ 把 $\mathfrak{p}_2$ 映到这个理想？
:::

::: exercise exr:idfn-minus-13 {level=2}
证明方程 $y^2 + 13 = x^3$ 的整数解只有 $(17, 70)$ 和 $(17, -70)$。利用 $\operatorname{Cl}(\mathbb{Q}(\sqrt{-13}))$ 的阶为 $2$（@prop:idfn-class-26）。
:::

::: exercise exr:idfn-units-modulo {level=3}
设$\mathfrak{a}$是$\mathcal{O}_K$的一个非零理想。

1. 证明 $\mathcal{O}_K/\mathfrak{a}$ 有 $\operatorname{N}\mathfrak{a}\prod_{\mathfrak{p} \mid \mathfrak{a}}\bigl(1 - \frac{1}{\operatorname{N}\mathfrak{p}}\bigr)$ 个单位。
2. 写出欧拉定理 $a^{\varphi(m)} \equiv 1 \pmod m$ 在理想情形的类比。
3. $\mathbb{Z}[\sqrt{-5}]/(6)$有多少个单位？
:::

::: exercise exr:idfn-class-prime-to {level=3}
设 $\mathfrak{b}$ 是 $\mathcal{O}_K$ 的一个非零理想。证明 $\operatorname{Cl}(K)$ 的每个类都包含一个 $\mathcal{O}_K$ 中的理想，且它与 $\mathfrak{b}$ 互素。
:::

::: exercise exr:idfn-minus-14 {level=3}
在 $\mathbb{Z}[\sqrt{-14}]$ 中计算，其中 $81 = 3^4 = (5 + 2\sqrt{-14})(5 - 2\sqrt{-14})$。

1. 证明 $3$ 和 $5 \pm 2\sqrt{-14}$ 都是不可约的。所以 $81$ 有长度分别为 $4$ 和 $2$ 的因式分解。
2. 设 $\mathfrak{p} = (3, 1 + \sqrt{-14})$。证明 $\mathfrak{p}^4 = (5 + 2\sqrt{-14})$，并求 $[\mathfrak{p}]$的阶。
:::

::: exercise exr:idfn-extension {level=3}
证明 @lem:idfn-extension。提示：对于 $x \in \mathfrak{a}\mathcal{O}_L \cap K$，参考 $x\mathfrak{a}^{-1}$。
:::

::: exercise exr:idfn-gcd {level=3}
设 $a, b \in \mathcal{O}_K$，且二者不都为 $0$，并假设理想 $(a, b)$ 的某个幂是主理想。当 $\operatorname{Cl}(K)$ 有限时，这对所有 $a, b$ 都成立。

1. 证明存在数域 $L \supseteq K$ 以及 $g, r, s \in \mathcal{O}_L$，使得 $g$ 在 $\mathcal{O}_L$ 中整除 $a$ 和 $b$，并且 $g = ra + sb$。
2. 证明：在$\mathcal{O}_L$中，$a$与$b$的任意公因数都整除$g$。
3. 对 $a = 2$、$b = 1 + \sqrt{-5}$ 和 $g = \sqrt 2$，求 $r$ 和 $s$。
:::

::: exercise exr:idfn-carlitz-converse {level=4 source=carlitz1960}
假设 $\operatorname{Cl}(K)$ 的每个类都包含一个 $K$ 的素理想。

1. 设 $c \in \operatorname{Cl}(K)$ 的阶有限，为 $m \geq 3$。利用 $c$ 中的一个素理想和 $c^{-1}$ 中的一个素理想，找出一个整数，它有长度分别为 $2$ 和 $m$ 的因式分解。
2. 设 $\operatorname{Cl}(K)$ 的元素多于两个，且所有元素都满足 $c^2 = 1$。找出一个整数，它有长度分别为 $2$ 和 $3$ 的因式分解。
3. 由此得出：对有限的 $\operatorname{Cl}(K)$，若 $\mathcal{O}_K$ 是半因式分解域，则 $\operatorname{Cl}(K)$ 至多有两个元素。
4. 在 $\mathbb{Z}[\sqrt{-26}]$ 中找出一个有理整数，它有长度分别为 $2$ 和 $6$ 的因式分解。
:::

::: exercise exr:idfn-compute {level=2 compute=true}
为虚二次域的理想编写程序。在 $\mathbb{Q}(\sqrt{-23})$ 的整数环中找出所有范数不超过 $50$ 的理想，并按类分类。共有多少类？每类有多少个理想？哪些数 $m \leq 50$ 是理想的范数，但不是元素的范数？
:::

::: exercise exr:idfn-lean {level=2 lean=true}
证明：对 $a = x + yi$，理想 $(a)$ 在 $\mathbb{Z}[i]$ 中的范数为 $x^2 + y^2$。库中有用于主理想范数的 `Ideal.absNorm_span_singleton`，以及用于范数作为基下矩阵行列式的 `Algebra.norm_eq_matrix_det`。基 $1, i$ 已给出。

```lean
import Mathlib.RingTheory.Ideal.Norm.AbsNorm
import Mathlib.NumberTheory.Zsqrtd.GaussianInt
import Mathlib.RingTheory.DedekindDomain.PID

/-- The basis `1, i` of the Gaussian integers. -/
noncomputable def basisOneI : Module.Basis (Fin 2) ℤ GaussianInt :=
  .ofEquivFun
    { toFun := fun z => ![z.re, z.im]
      invFun := fun v => ⟨v 0, v 1⟩
      map_add' := fun x y => by ext i; fin_cases i <;> simp
      map_smul' := fun c x => by ext i; fin_cases i <;> simp
      left_inv := fun x => by simp
      right_inv := fun v => by ext i; fin_cases i <;> simp }

example (a : GaussianInt) :
    Ideal.absNorm (Ideal.span {a}) = (a.re ^ 2 + a.im ^ 2).natAbs := by
  sorry
```
:::
