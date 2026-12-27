---
title: 练习
---

::: exercise exr:hsam-plane {level=1}
证明$k[x, y]$的希尔伯特函数为$n + 1$，并求其希尔伯特多项式和希尔伯特级数。对$k[x, y]$的理想$(x, y)$作为分次模，也做同样的处理。
:::

::: exercise exr:hsam-two-lines {level=1}
证明$k[x, y]/(xy)$的希尔伯特级数为$(1 + t)/(1 - t)$。希尔伯特函数在哪个$n$处与希尔伯特多项式不同？
:::

::: exercise exr:hsam-extra-point {level=1}
证明$k[x, y]/(x^2, xy)$的希尔伯特函数为$1, 2, 1, 1$，然后每一阶都为$1$。找出$k[x, y]$的一个齐次理想，使其商环的希尔伯特函数为$1, 2, 2, 1, 1, \dots$。
:::

::: exercise exr:hsam-cone {level=2}
用除@eq:hsam-cone-basis外的两种方法证明$k[x, y, z]/(xz - y^2)$的希尔伯特函数为$2n + 1$：一是通过乘以$xz - y^2$的精确序列，二是通过$(y^2)$的递推关系@eq:hsam-numerator。对于第二种方法，说明由$(xz - y^2)$和由$(y^2)$得到的商环具有相同的希尔伯特函数。
:::

::: exercise exr:hsam-node-cusp {level=2}
设$A$为节点或尖点在原点处的局部环。

1. 不使用@lem:hsam-lowest-form证明$\mathfrak{m}^n = (x^n, x^{n - 1}y)$对$n \ge 1$成立。
2. 证明$\ell(\mathfrak{m}^n/\mathfrak{m}^{n + 1}) = 2$对$n \ge 1$成立，并推出$\ell(A/\mathfrak{m}^n) = 2n - 1$对$n \ge 1$成立。
:::

::: exercise exr:hsam-independent {level=2}
证明@prop:hsam-independent，再回答另外两个问题。

1. 设多项式$F, G \in \mathbb{Q}[n]$的首项系数为正，且当$n$很大时$F(n) \le G(n)$，证明$\deg F \le \deg G$。用它证明该命题。
2. 在$k[x, y]_{(x, y)}$中令$\mathfrak{q} = (x^2, y^2)$。求满足$\mathfrak{m}^N \subseteq \mathfrak{q}$的最小$N$。
3. 对这个$\mathfrak{q}$计算$\ell(A/\mathfrak{q}^n)$。$\chi_{\mathfrak{q}, A}$和$\chi_{\mathfrak{m}, A}$的首项系数相同吗？
:::

::: exercise exr:hsam-d-le-delta {level=2}
不使用希尔伯特定理，直接证明@prop:hsam-d-le-delta。设$r$个元素生成定义理想$\mathfrak{q}$。将$\ell(\mathfrak{q}^i/\mathfrak{q}^{i + 1})$用$\ell(A/\mathfrak{q})$乘以次数为$i$的单项式的个数来估计上界，然后求和。
:::

::: exercise exr:hsam-cone-parameters {level=2}
设$A$为锥$xz = y^2$在原点处的局部环。

1. 证明$(x, z)$是一组参数，而$(x, y)$不是。
2. 证明$\mathfrak{q} = (x, z)$对$n \ge 1$满足$\mathfrak{m}^{n + 1} = \mathfrak{q}\mathfrak{m}^n$，并推出$e(\mathfrak{q}, A) = e(A)$。
:::

::: exercise exr:hsam-powers {level=2}
设$\mathfrak{q}$是$A$的一个定义理想，设$d = \dim A$，$a \ge 1$。证明$e(\mathfrak{q}^a, M) = a^d e(\mathfrak{q}, M)$。若$\mathfrak{m}^N \subseteq \mathfrak{q}$，推出$e(\mathfrak{q}, A) \le N^d e(A)$。
:::

::: exercise exr:hsam-hilbert {level=3}
用第二种方法证明@thm:hsam-hilbert，不用级数。利用@eq:hsam-difference，对生成元的个数$r$归纳，证明当$n$很大时$H_M$是次数至多为$r - 1$的多项式。证明中哪里用到了生成元的次数为$1$？对于$k[x, y]$，当$x$在次数$1$、$y$在次数$2$时，成立什么？
:::

::: exercise exr:hsam-dim-le-d {level=3}
对满足$d(A) = 1$的整环$A$证明@prop:hsam-dim-le-d，逐步写出推导，使其中只有素理想$0$和$\mathfrak{m}$。再给出对一般$A$的归纳步骤。为什么必须先转到$A/\mathfrak{p}_0$再除以$x$？
:::

::: exercise exr:hsam-dimension {level=3}
由@prop:hsam-d-le-delta、@prop:hsam-dim-le-d和@thm:kpit-converse证明@thm:hsam-dimension。然后说明该定理可推出@thm:kpit-height：如果诺特环$B$中的素理想$\mathfrak{p}$是某个$n$个元素生成的理想的极小素理想，则$\operatorname{ht}(\mathfrak{p}) \le n$。
:::

::: exercise exr:hsam-order {level=3}
设$f \in k[x, y]$非零且阶为$s \ge 1$，设$R = k[x, y]_{(x, y)}$，$A = R/(f)$。不用相伴分次环证明$e(A) = s$。证明当$n \ge s$时，乘以$f$给出正合列
$$ 0 \longrightarrow R/\mathfrak{M}^{n - s} \longrightarrow R/\mathfrak{M}^n \longrightarrow A/\mathfrak{m}^n \longrightarrow 0 , $$
并计算长度。
:::

::: exercise exr:hsam-associativity {level=3}
设$A$的维数为$d$，$\mathfrak{q}$是定义理想，$M$是有限生成$A$-模。证明
$$ e(\mathfrak{q}, M) = \sum_{\mathfrak{p}} \ell_{A_{\mathfrak{p}}}(M_{\mathfrak{p}})\, e(\mathfrak{q}, A/\mathfrak{p}) , $$
其中$\mathfrak{p}$取遍满足$\dim A/\mathfrak{p} = d$的有限多个素理想。使用@prop:pdec-ass-finite中的链。在原点处对$k[x, y]/(x^2 y)$验证这个公式。
:::

::: exercise exr:hsam-samuel-theory {level=4 source=samuel1951}
萨缪尔以数$e(\mathfrak{q}, A)$为基础建立了交理论。阅读他如何比较定义理想与由参数系生成的理想。设$k$为无限域。先用你自己的例子，再一般地对平面曲线的局部环，证明存在某个参数$u$满足$e((u), A) = e(A)$。
:::

::: exercise exr:hsam-serre {level=4 source=serre1965}
供熟悉A10中科斯祖尔复形的读者阅读。设$x_1, \dots, x_d$是一组参数，$\mathfrak{q}$是其生成的理想，$H_i$是$x_1, \dots, x_d$在$M$上的科斯祖尔复形的同调。塞尔证明$e(\mathfrak{q}, M) = \sum_i (-1)^i \ell(H_i)$。证明$d = 1$的情形。然后阅读一般情形下的证明，并找出阿廷-雷斯引理在何处用到。
:::

::: exercise exr:hsam-compute {level=2 compute=true}
计算$k[x, y, z, w]$模子式$xz - y^2$、$xw - yz$、$yw - z^2$直到次数$6$的希尔伯特函数，并与$3n + 1$核对。先用线性代数做一次：在次数$n$时，求这些子式与次数为$n - 2$的单项式之积的秩。再用@alg:hsam-monomial对$(y^2, yz, z^2)$做一次。
:::

::: exercise exr:hsam-lean {level=2 lean=true}
级数$p(t)/(1 - t)^d$的系数在$n$很大时与某个多项式一致。用Lean和Mathlib证明这一点，其中`invOneSubPow F d`表示$1/(1 - t)^d$。

```lean
import Mathlib

example (F : Type*) [Field F] [CharZero F] (p : Polynomial F) (d : ℕ) :
    ∃! h : Polynomial F, ∃ N : ℕ, ∀ n > N,
      PowerSeries.coeff n (p * PowerSeries.invOneSubPow F d : PowerSeries F)
        = h.eval (n : F) := by
  sorry
```
:::
