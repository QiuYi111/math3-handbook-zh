---
title: 答案与解法
---

## 自我检测（自测）

::: answer chk:chcx-opening
1. $n = 0$在$\mathbb{F}_2$中表示$n$是偶数。因此$H^0$以$1, x^2, x^4, \dots$为基，$H^1$以$x\,dx, x^3\,dx, x^5\,dx, \dots$为基。
2. 核是$\{0, 2, 4, 6\}$，像（值域）是$\{0, 4\}$。商是$\mathbb{Z}/2$。
:::

::: answer chk:chcx-complexes
1. $C_2$的度数是$-2$，$C_1$的度数是$-1$，$C_0$的度数是$0$。
2. 由@prop:chcx-euler，$2 - 5 + 2 = -\dim H^1$。所以$\dim H^1 = 1$。
3. 第一个是定义，其中用了第二条序列@eq:chcx-two-sequences。第二个是@eq:chcx-four-term的左端。
:::

::: answer chk:chcx-covers
1. 对每个模$Y$，都存在一个从自由模到它的满射$F \to Y$；例如，为$Y$中的每个元素取一个基元素。将$p$和$y$与它复合。复合映射$F \to Y \to X$仍是满射。
2. $f'$在两个地方是单射的：$w$是唯一的，而$f'wu = f'av$给出$wu = av$。在$B$处的精确性经由$gyu = 0$的覆盖后得到$yu = fv$。
3. 设$A_2 = A_3 = B_3 = \mathbb{Z}$，$B_1 = C_1 = C_2 = \mathbb{Z}$，$B_2 = \mathbb{Z}^2$，$A_1 = C_3 = 0$。设$\alpha_2(a) = (a, 0)$，$\gamma_2(a, c) = c$，$v_1(c) = (0, c)$，$v_2(a, c) = a + c$，并让$\mathbb{Z}$的各副本之间其余所有映射都是恒等映射。该图交换，且$v_2v_1 = 1$。
:::

::: answer chk:chcx-homotopy
1. 在$v_1$：$(1 - g)(v_1) = v_1 - v_0 = d(e_{01}) = ds(v_1)$，和$sd(v_1) = 0$。在$f$：$(1 - g)(f) = f$，$s(f) = 0$，和$sd(f) = s(e_{12} - e_{02} + e_{01}) = f$。
2. 对$n = 1$，态射是一对$(a, a)$，而$s = a$是到$0$的同伦。因此该群是$0$，且$C$可缩。对$n = 0$，态射是任意一对$(a, b)$，且对每个$s$都有$ds + sd = 0$成立。因此该群是$\mathbb{Z}^2$。
3. 是的。由@prop:chcx-homotopy-cohomology可知，$H^i(C)$的恒等式为$0$，所以$H^i(C) = 0$。
:::

::: answer chk:chcx-quasi-isomorphisms
1. $H^i(g)$和$H^i(g)H^i(f) = H^i(gf)$是同构。因此$H^i(f) = H^i(g)^{-1}H^i(gf)$也是。
2. 是的。由$s = 1$可知，这个复形可缩。
3. 不是。$\operatorname{Hom}(\mathbb{Z}/2, P)$是$0$，因为$\mathbb{Z}$中没有阶为$2$的元素。但$\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$。
:::

::: answer chk:chcx-shift
1. 链次数$n$对应次数$-n$，且$C[1]^{-n} = C^{-n+1} = C_{n-1}$。
2. $Z^0 = 0$，所以$\tau^{\le 0}$是$0$。$B^0 = 0$，所以$\tau^{\ge 0}$是整个复形。
3. 它是$\cdots \to \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \{0, 2\} \to 0 \to \cdots$。最后一个映射是满射，因此次数$n$处的上同调是$0$，与整个复形相同。
:::

::: answer chk:chcx-hom-tensor
1. 当$df = 0$时，$f$是态射。当对某个次数为$-1$的$g$有$f = dg$时，它与$0$同伦，此时$g$就是该同伦。
2. 在$C^1 \otimes C^0$上是$a \otimes b \mapsto -a \otimes 2b$，也就是乘以$-2$。在$C^0 \otimes C^1$上是$a \otimes b \mapsto 2a \otimes b$，也就是乘以$2$。
3. 写出$1$在度$-1$处的生成元。然后$d(1 \otimes c) = (-1)^{-1}\, 1 \otimes dc = -(1 \otimes dc)$。微分作用于一个奇数度的元素上。
:::

::: answer chk:chcx-double
1. 是从$C^{1,0}$出发的垂直映射，因为那里$p = 1$。它变成$-3$。
2. 对$q < 0$以及小的$p$，$C$是$0$，所以可应用@thm:chcx-acyclic-rows。这些项是$\operatorname{Tot}(C)^n = C^{n,0} \oplus C^{n-1,1}$。
3. 包含映射$H \to C$是双复形的态射。在每一行上它都是拟同构，因为$C$的行只在$p = 0$处有上同调，且在该处它是$H^{0,q}$。所以由@cor:chcx-rows-qis，$\operatorname{Tot}(H) \to \operatorname{Tot}(C)$是拟同构。$\operatorname{Tot}(H)$是复形$H^{0,\bullet}$。
:::

## 练习题

::: solution exr:chcx-small
$d(d(n)) = d(2n, 0) = 3 \cdot 0 = 0$。$d^0$是单射，因此$H^0 = 0$。又有$Z^1 = \{(u, 0)\}$和$B^1 = \{(2n, 0)\}$，所以$H^1 \cong \mathbb{Z}/2$。$d^1$的像是$3\mathbb{Z}$，所以$H^2 = \mathbb{Z}/3$。
:::

::: solution exr:chcx-euler
由@prop:chcx-euler，$1 - \dim H^1 = 2 - 5 + 4 - 1 = 0$，可知$\dim H^1 = 1$。$d^0$的秩为$2 - 1 = 1$。$H^3 = 0$指出$d^2$是满射，因此其秩为$1$。$H^2 = 0$给出了$d^1$的秩$4 - 1 = 3$。验证：$5 - 3 - 1 = 1$。
:::

::: solution exr:chcx-shift-write
三项的所有项按此顺序都是$C^0, C^1, C^2$。在$C[1]$中，它们的次数为$-1, 0, 1$，映射是$-d^0, -d^1$。在$C[-1]$中，它们的次数为$1, 2, 3$，映射是$-d^0, -d^1$。在$C[2]$中，它们的次数为$-2, -1, 0$，映射是$d^0, d^1$。
:::

::: solution exr:chcx-vector-square
$\operatorname{Tot}(C)$是次数为$0, 1, 2$的$k \to k^2 \to k$，其中$1 \mapsto (\alpha, \beta)$和$(u, v) \mapsto -\beta u + \alpha v$，且$u$属于$C^{1,0}$。若$(\alpha, \beta) \neq (0, 0)$，则第一个映射的秩为$1$，第二个映射是满射。第二个映射的核的维数为$1$，所以它就是第一个映射的像，复形正合。若$\alpha = \beta = 0$，则所有映射都是$0$，上同调为$k$、$k^2$、$k$，复形不正合。
:::

::: solution exr:chcx-homotopy-cohomology
设$\iota\colon Z^i(A) \to A^i$为包含映射。则$d\iota = 0$，所以$(f - g)\iota = ds\iota + sd\iota = d^{i-1}_B(s\iota)$。这个态射经过$B^i(B)$分解。所以$f - g$诱导的态射$Z^i(A) \to Z^i(B) \to H^i(B)$是$0$。由于它在满射$Z^i(A) \to H^i(A)$之后是$H^i(f) - H^i(g)$，因此$H^i(f) = H^i(g)$。
:::

::: solution exr:chcx-homotopy-equivalences
1. 同伦等价是$\mathsf{K}(\mathcal{A})$的同构。在任意范畴中，若$f$、$g$和$gf$中的两个是同构，则第三个也是同构。例如$f = g^{-1}(gf)$。
2. 设$A = C = 0$，并设$B$在次数$0$处为$\mathbb{Z}$。则$gf = 1_0$，但$B$在$\mathsf{K}(\mathsf{Ab})$中不同构于$0$，因为$H^0(B) \neq 0$。
:::

::: solution exr:chcx-vector-spaces
取提示中的分解。则$d$在$B^i \oplus W^i$上是$0$，并把$L^i$同构地映到$B^{i+1}$。设$W$是以$W^i$为项、$0$为微分的复形。包含$j\colon W \to C$和投影$q\colon C \to W$都是复形态射，且$qj = 1$。设$s$在$B^{i+1}$上是$d\colon L^i \to B^{i+1}$的逆，且$0$在$W$和$L$上。在$L^i$上有$sd = 1$和$ds = 0$，在$B^i$上有$ds = 1$和$sd = 0$，在$W^i$上两者都是$0$。所以$1 - jq = ds + sd$。并且$W^i \cong Z^i/B^i = H^i(C)$。

设$f\colon C \to C'$是拟同构。在同伦范畴中，它同构于一个所有微分都为$0$的复形之间的态射。在这样的复形上，$H^i$就是次数为$i$的项，所以该态射在每个次数上都是同构。因此$f$在同伦范畴中是同构。
:::

::: solution exr:chcx-bounded-projective
对$i > n$，有$Z^{i}(C) = 0$，且$0$是投射的。假设$Z^{i+1}(C)$是投射的。由于$C$正合，$B^{i+1}(C) = Z^{i+1}(C)$，且序列$0 \to Z^i(C) \to C^i \to Z^{i+1}(C) \to 0$正合。它分裂，因为末项是投射的（@thm:proj-equivalent）。所以$Z^i(C)$是投射模$C^i$的直和项，因此是投射的（@prop:proj-direct-sum）。这些分裂给出对每个$i$的收缩$C^i \to Z^i(C)$，所以由@exr:chcx-split，$C$可缩。
:::

::: solution exr:chcx-signs
对次数为$n$的$f$，元素$df$的次数为$n + 1$，所以
$$ d(df) = d_B(d_B f - (-1)^n f d_A) + (-1)^n (d_B f - (-1)^n f d_A) d_A = -(-1)^n d_B f d_A + (-1)^n d_B f d_A = 0 . $$
对于$a \in A^i$，元素$da$的度为$i + 1$，所以
$$ d(d(a \otimes b)) = (-1)^{i+1} da \otimes db + (-1)^i da \otimes db = 0 . $$
:::

::: solution exr:chcx-swap
写出$\sigma$这个映射。它在每一维都是同构。对于$a \in A^i$和$b \in B^j$，
$$ d\sigma(a \otimes b) = (-1)^{ij}\bigl(db \otimes a + (-1)^j b \otimes da\bigr), $$
$$ \sigma d(a \otimes b) = (-1)^{(i+1)j}\, b \otimes da + (-1)^{i + i(j+1)}\, db \otimes a . $$
两项一致，因为$(i + 1)j = ij + j$和$i + i(j + 1) = ij + 2i$。没有符号时，该映射一般不是态射。设$R = \mathbb{Z}$，并设$A = B$是$\mathbb{Z} \xrightarrow{1} \mathbb{Z}$在次数$0$和$1$处的部分。对$A^1$的生成元$a$和$B^0$的生成元$b$，有$d(b \otimes a) = db \otimes a$，但$d(a \otimes b) = -a \otimes db$的像是$-db \otimes a$。
:::

::: solution exr:chcx-split
设$\iota^i\colon Z^i(C) \to C^i$为包含映射。假设$1 = ds + sd$。则$C$正合，如同@chk:chcx-homotopy的情形。由于$d(ds) = 0$，存在$r^i\colon C^i \to Z^i(C)$使得$d^{i-1}s^i = \iota^i r^i$。于是$\iota^i r^i \iota^i = ds\iota^i = \iota^i$，所以$r^i\iota^i = 1$。

反之，设$C$正合且有收缩$r^i$。记$d^i = \iota^{i+1}e^i$。则$e^i\colon C^i \to Z^{i+1}(C)$是满射，核为$Z^i(C)$。态射$1 - \iota^i r^i$在$Z^i(C)$上是$0$，所以对某个$t^{i+1}\colon Z^{i+1}(C) \to C^i$它是$t^{i+1}e^i$。有$e^i t^{i+1} e^i = e^i - e^i\iota^i r^i = e^i$，所以$e^i t^{i+1} = 1$。令$s^{i+1} = t^{i+1}r^{i+1}\colon C^{i+1} \to C^i$。则
$$ s^{i+1}d^i + d^{i-1}s^i = t^{i+1}r^{i+1}\iota^{i+1}e^i + \iota^i e^{i-1} t^i r^i = t^{i+1}e^i + \iota^i r^i = 1 . $$
:::

::: solution exr:chcx-dual-snake
@eq:chcx-snake-rule的对偶形式为：若$m\colon \operatorname{coker} a \to T$是单态的，且$y'\colon B' \to T$与$w'\colon C \to T$满足$y'f' = m\pi$和$w'g = y'b$，则$m\delta' = w'\kappa$。由@prop:chcx-covers的对偶性可知，存在这样的$m$、$y'$和$w'$。设$p$、$y$和$w$如$\delta$的构造所示，且满足$gy = \kappa p$和$f'w = by$。则
$$ m\delta p = m\pi w = y'f'w = y'by = w'gy = w'\kappa p = m\delta' p . $$
因为$m$是单射，$p$是满射，所以$\delta = \delta'$。
:::

::: solution exr:chcx-two-totals
1. 非零项构成阶梯，从$C^{0,1}$向左上方延伸：$C^{-1,1}$、$C^{-1,2}$、$C^{-2,2}$等。对$q \geq 1$，第$q$行是$C^{-q,q} \to C^{-q+1,q}$，映射是$k$的恒等映射。因此所有行都正合。
2. 总复形仅有度数 $0$ 和 $1$。在 $C^{-i,i}$ 中的分量写为 $x_i$，在 $C^{-i,i+1}$ 中的分量写为 $y_i$。则 $D$ 等于 $y_0 = x_1$ 和 $y_i = x_{i+1} + (-1)^i x_i$ 对应 $i \geq 1$。对每一个序列 $y$，这些方程依次确定 $x_1, x_2, \dots$。因此，$D$ 在积上是双射的。
3. 关于和$D$是单射的，它是第2部分映射的限制。若$y_i = 0$对所有$i > N$成立，则$x_{i+1} = -(-1)^i x_i$对$i > N$成立。因此存在符号$\varepsilon_i$，它们与$y$无关，使得$\varepsilon_i x_i$对所有足够大的$i$都是同一个元素$\lambda(y)$。映射$\lambda$是线性的，且它不是$0$，因为$y = (1, 0, 0, \dots)$给出$x_i = \pm 1$对所有$i$成立。解$x$是有限的当且仅当$\lambda(y) = 0$。因此，$D$的像为$\ker \lambda$，$D$的上同调群为$k$。在证明@thm:chcx-acyclic-rows中，从$C^{0,1}$开始的阶梯永远不会终止，因为不存在$p_0$。
:::

::: solution exr:chcx-keeps-qis
设$0 \to M' \to M \to M'' \to 0$是精确的，并将其视为一个复流形$C$。它为上同调零，因此$0 \to C$是准同构。由于$F(0) = 0$，映射$0 \to F(C)$是准同构。所以$F(C)$是上同调零，即$0 \to F(M') \to F(M) \to F(M'') \to 0$是精确的。
:::

::: solution exr:chcx-total-rank
1. 张量积的秩是各秩的乘积，所以它是 $2^d$。设 $K_{(j)} = K_1 \otimes_R \cdots \otimes_R K_j$ 和 $R_j = R/(x_1, \dots, x_j)$。我们通过归纳法证明商映射 $K_{(j)} \to R_j[-j]$ 是准同构。对于 $j = 0$，这是 $R = R$。$K_{j+1}$ 的项是 $R$，因此映射 $K_{(j)} \otimes_R K_{j+1} \to R_j[-j] \otimes_R K_{j+1}$ 在行上是准同构。由 @cor:chcx-rows-qis 可知它是准同构。目标在度数 $R_j \xrightarrow{\pm x_{j+1}} R_j$ 处是 $j$ 和 $j + 1$。该映射是一一对应的，因为 $R_j$ 是在 $x_{j+1}, \dots, x_d$ 上的多项式环，其余核是 $R_{j+1}$。对于 $j = d$，上同调在度数 $d$ 处是 $R_d = k$。
2. 在有限维空间$H^i(C)$上，乘以$x_1$满足一个多项式方程，因此$R$中的非零元素会“杀死”$H^i(C)$。设$Q$为分式域。局部化是精确的（@prop:injf-localization-exact），所以$H^i(C \otimes_R Q) = H^i(C) \otimes_R Q = 0$（@prop:chcx-exact-functors）。由@prop:chcx-euler可知，$C^i$的交错秩和为$0$，因此它们的和是偶数。它不是$0$，因为$H(C) \neq 0$。
3. 该项目没有唯一答案。取一个局部环上的非零有限长度且有限投射维数的模，其维度为$d$。@walker2017的摘要指出，在许多情况下，其贝蒂数之和至少为$2^d$。@iyengarwalker2018的摘要指出，存在有限自由复形，其总秩或同调的总长度小于若干猜想所预测的值。你的报告必须给出这些环、特征以及$d$在两种情况下的数值。
:::

::: solution exr:chcx-complexity
这是一幅预期内容的草图。

1. 上同调在度$\mathbb{Z}$处为$0$，在度$-k$处为秩为$\binom{n}{k+1}$的自由群，对于$1 \leq k < n$。比较输出结果与以下内容。矩阵有$\binom{n+1}{j}$行，每列仅有$j + 1$个非零项。
2. 模 $p$的秩至多等于在 $\mathbb{Q}$上的秩，当且仅当 $p$不整除 smith 正则形中任何非零对角项时，两者相等。因此，你找到的最大秩是真实秩的一个下界。在 $\mathbb{Q}$上的秩减去模 $p$的秩，等于被 $p$整除的非零对角项的个数。它并不说明这些项被 $p$的哪一幂次整除。它对未尝试的素数没有任何信息。
3. 比较稀疏矩阵的处理方法，以及论文发现可能出现的素数的方式。
:::

::: solution exr:chcx-compute-derivative
该矩阵在 $x^{n-1}\,dx$ 与 $x^n$ 的位置上的元素为 $n$，这里 $1 \leq n \leq N$；其余位置的元素为 $0$。它模 $p$ 的秩等于不被 $p$ 整除的 $n \leq N$ 的个数，即 $N - \lfloor N/p \rfloor$。所以 $\dim H^0 = N + 1 - (N - \lfloor N/p \rfloor) = \lfloor N/p \rfloor + 1$ 且 $\dim H^1 = \lfloor N/p \rfloor$。程序包中的函数 `Derivative` 构造这个矩阵，`RankMod` 求出它的秩。测试 `TestDerivative` 在 $p = 2, 3, 5, 7$ 且 $N \leq 20$ 时对二者进行比较。
:::

::: solution exr:chcx-lean-homotopy
Mathlib 中将此命题作为引理记录在 `Homotopy`。

```lean
import Mathlib

open CategoryTheory

example {V : Type*} [Category V] [Abelian V] {A B : CochainComplex V ℤ}
    (f g : A ⟶ B) (h : Homotopy f g) (i : ℤ) :
    HomologicalComplex.homologyMap f i = HomologicalComplex.homologyMap g i :=
  h.homologyMap_eq i
```
:::
