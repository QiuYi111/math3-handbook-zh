---
title: 同态
---

## 同态的模

设$M$和$N$是$R$-模。记$\operatorname{Hom}_R(M, N)$为同态$M \to N$的集合。对于向量空间之间的线性映射，A1把两个映射相加、把映射乘以标量，得到向量空间。在交换环上也是如此。

::: proposition prop:modh-hom-module (同态构成一个模)
对于$\varphi, \psi \in \operatorname{Hom}_R(M, N)$和$r \in R$，定义$(\varphi + \psi)(m) = \varphi(m) + \psi(m)$和$(r\varphi)(m) = r\varphi(m)$。在这些运算下，$\operatorname{Hom}_R(M, N)$是$R$-模。
:::

::: proof
和$\varphi + \psi$是同态，验证很简单。对于$r\varphi$，验证用到了$R$的交换性：
$$ (r\varphi)(sm) = r\varphi(sm) = r(s\varphi(m)) = (rs)\varphi(m) = (sr)\varphi(m) = s\big((r\varphi)(m)\big) . $$
模的公理在$\operatorname{Hom}_R(M, N)$中成立，因为它们在每个点$m$处对$N$成立。
:::

::: lean prop:modh-hom-module
:::

::: pitfall pit:modh-noncommutative (标量必须可交换)
在非交换环上，$m \mapsto r\varphi(m)$不必是同态。对于作用在$M = \mathbb{R}^2$上的矩阵环$R = M_2(\mathbb{R})$，恒等映射是同态，但$m \mapsto rm$不是同态，除非$r$与每个矩阵都可交换。所以在这样的环上，$\operatorname{Hom}_R(M, N)$只是阿贝尔群。本书一直假定$R$是交换的。
:::

从$R$出发的同态由一个值决定。如果$\varphi: R \to M$是同态，那么$\varphi(r) = \varphi(r \cdot 1) = r\varphi(1)$。反过来，对每个$m \in M$，映射$r \mapsto rm$是同态。这就证明了下一条命题。

::: proposition prop:modh-hom-from-r (从环出发的映射)
映射$\operatorname{Hom}_R(R, M) \to M$，$\varphi \mapsto \varphi(1)$，是$R$-模的同构。
:::

::: lean prop:modh-hom-from-r
:::

## 核、像与余核

同态$\varphi: M \to N$的核和像都是子模（@prop:modh-kernel-image）。核衡量$\varphi$离单射有多远。*余核*$\operatorname{coker}\varphi = N / \operatorname{im}\varphi$衡量它离满射有多远：$\varphi$是满射，当且仅当$\operatorname{coker}\varphi = 0$。

::: example ex:modh-kernels (整数上的核与余核)
1. 在$\mathbb{Z}$上乘以$n \geq 1$，核为$0$，像为$n\mathbb{Z}$，余核为$\mathbb{Z}/n$。它是单射，但当$n \geq 2$时不是满射。
2. 在$\mathbb{Z}/12$上乘以$4$，核为$\{0, 3, 6, 9\}$，像为$\{0, 4, 8\}$。余核为$(\mathbb{Z}/12)/\{0, 4, 8\} \cong \mathbb{Z}/4$。第一同构定理与阶数相符：$12 / 4 = 3$。
3. 由矩阵$\begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$给出的映射$\varphi: \mathbb{Z}^2 \to \mathbb{Z}^2$是单射，因为行列式$6$不为零。它的像是@fig:modh-z-module的子模$N$，其余核为$\mathbb{Z}^2/N \cong \mathbb{Z}/6$（@ex:modh-quotient）。
:::

## 循环群之间的同态

在$\mathbb{Z}$上，模$\operatorname{Hom}_{\mathbb{Z}}(M, N)$可能比线性代数中小得多。例如，不存在非零同态$\mathbb{Z}/n \to \mathbb{Z}$：若元素$a$在$\mathbb{Z}$中满足$na = 0$，则$0$。

::: proposition prop:modh-hom-cyclic (循环群之间的映射)
设$m, n \geq 1$和$d = \gcd(m, n)$。则$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/m, \mathbb{Z}/n) \cong \mathbb{Z}/d$。$d$个同态是$\varphi_k(x) = k \tfrac{n}{d} x$，其中$k = 0, 1, \dots, d - 1$。
:::

::: proof
同态$\varphi: \mathbb{Z}/m \to \mathbb{Z}/n$由$a = \varphi(1)$决定，因为$\varphi(x) = x\varphi(1)$。值$a$必须满足$ma = \varphi(m \cdot 1) = \varphi(0) = 0$（在$\mathbb{Z}/n$中）。反过来，如果$ma = 0$在$\mathbb{Z}/n$中，那么$x \mapsto xa$在$\mathbb{Z}/m$上是良定义的：如果$x \equiv x'$模$m$，那么$x - x'$是$m$的倍数，所以$xa = x'a$。因此，$\varphi \mapsto \varphi(1)$是从$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/m, \mathbb{Z}/n)$到子模$\{a \in \mathbb{Z}/n : ma = 0\}$的同构。

记$m = dm'$和$n = dn'$，其中$\gcd(m', n') = 1$。则$n \mid ma$当且仅当$n' \mid m'a$，也就是当且仅当$n' \mid a$，由欧几里得引理可得。所以该子模是$\{0, n', 2n', \dots, (d - 1)n'\}$，即由$n'$生成的循环子群。它有$d$个元素，所以同构于$\mathbb{Z}/d$。
:::

::: example ex:modh-hom-z4-z6 (从模 4 的整数到模 6 的整数)
这里$d = \gcd(4, 6) = 2$且$n' = 3$。存在两个同态$\mathbb{Z}/4 \to \mathbb{Z}/6$：零映射，以及$\varphi(x) = 3x$，它将$0, 1, 2, 3$映射到$0, 3, 0, 3$。映射$x \mapsto x$不是单射：它会将$4 = 0$映射到$4 \neq 0$。@fig:modh-hom-zm-zn画出了这两个映射。
:::

::: figure fig:modh-hom-zm-zn {fig=a4-modh-hom-zm-zn width=0.8}
从$\mathbb{Z}/4$到$\mathbb{Z}/6$的两个同态，每组元素都排在圆周上。左图：零映射将每个元素映射到$0$。右图：映射$x \mapsto 3x$将$0$和$2$映射到$0$，将$1$和$3$映射到$3$。
:::

证明还给出了更多结论。设$I$是$R$的理想，$M$是$R$-模。同态$R/I \to M$由$1 + I$的像$a$决定，而$a$可以是任意元素，只要对所有$r \in I$都有$ra = 0$。@exr:modh-hom-zm-zn计算了其中几个这样的模。

::: check chk:modh-homomorphisms
1. 从$\mathbb{Z}/12$到$\mathbb{Z}/18$有多少个同态？列出它们在$1$处的取值。
2. 求$\mathbb{Z}/9$上乘以$6$的核、像和余核。
3. 映射$\mathbb{Z}/3 \to \mathbb{Z}/6$（$x \mapsto 2x$）是同态吗？$x \mapsto x$呢？
:::
