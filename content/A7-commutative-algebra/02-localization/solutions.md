---
title: 答案与解法
---

## 自我检测

::: answer chk:lclz-opening
1. 一个元素$a$属于核，当$3a = 0$或$9a = 0$，即当$4 \mid a$。所以核是$(4) = \{0, 4, 8\}$，且$S^{-1}(\mathbb{Z}/12) \cong \mathbb{Z}/4$。
2. 是的，环 $\mathbb{Z}$ 是一个整环且 $0 \notin S$，因此 $sa = 0$ 与 $s \in S$ 蕴含 $a = 0$。
3. 我们需要某个$u \in S$使$u(1 \cdot 1 - 2 \cdot 2) = -3u = 0$成立。取$u = 2$可行，因为$6 = 0$。
:::

::: answer chk:lclz-examples
1. $\mathbb{Z}_6 = \{a/6^n : a \in \mathbb{Z}, n \ge 0\} \subseteq \mathbb{Q}$，分母中不包含除$2$和$3$以外任何质数的分数。
2. 这里 $S = \{1, 4\}$，因为 $4^2 = 4$。核是所有满足 $4a = 0$的 $a$，即为 $(3)$。映射 $\mathbb{Z}/12 \to \mathbb{Z}/3$将 $4$映射到单位 $1$，因此 @thm:lclz-universal给出一个满射 $(\mathbb{Z}/12)_4 \to \mathbb{Z}/3$。分数 $a/4^n$仅在 $a \in (3)$时映射到 $0$，然后 $a/4^n = 0$，所以 $(\mathbb{Z}/12)_4 \cong \mathbb{Z}/3$。
3. 一个多项式$f$是$k[x, y]_{(x, y)}$的单位当且仅当$f \notin (x, y)$，即当且仅当$f(0, 0) \neq 0$。
:::

::: answer chk:lclz-ideals
1. 环$\mathbb{Z}_{(3)}$有素理想$(0)$和$3\mathbb{Z}_{(3)}$。环$\mathbb{Z}_6$有$(0)$以及对应素理想$p \ge 5$的$p\mathbb{Z}_6$，因为这些$\mathbb{Z}$的素理想都不含$6$的幂。
2. $(x)$内的素理想保留下来。非零素理想$\mathfrak{p} \subseteq (x)$包含某个$x^n g$，其中$x \nmid g$。于是$g \notin \mathfrak{p}$，所以$x \in \mathfrak{p}$且$\mathfrak{p} = (x)$。因此素理想是$(0)$和$(x)$，维数为$1$。
3. 由于$3$是$\mathbb{Z}[\tfrac13]$的单位，根据@lem:lclz-ideals，其扩张是整个环。
:::

::: answer chk:lclz-modules
1. $(\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$，由@prop:lclz-z12得出。而$\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{Z}/12$是$\mathbb{Z} \setminus \{0\}$的局部化，即$0$，因为$12$消去了每一个元素。
2. 这里 $x^2 - x = x(x - 1)$，而 $x - 1$是 $k[x]_{(x)}$的单位。因此理想变为 $(x)$，商为 $k[x]_{(x)}/(x) \cong k$。
3. $N \cap P = (12)$，以及$(12)\mathbb{Z}_{(2)} = 4\mathbb{Z}_{(2)}$。另一边，$N_{(2)} = 4\mathbb{Z}_{(2)}$和$P_{(2)} = 2\mathbb{Z}_{(2)}$，在$4\mathbb{Z}_{(2)}$相交。
:::

::: answer chk:lclz-local
1. 映射$f_{(p)}$是$\mathbb{Z}_{(p)}$上的乘法运算，由$10$实现。它为满射当且仅当$10$是该处的单位元，即当且仅当$p \nmid 10$。因此，在$2$和$5$处失效。
2. 不成立，因为$2^2 = 0$。唯一的素理想是$(2)$，且$(\mathbb{Z}/4)_{(2)} = \mathbb{Z}/4$，因为奇数类已经是单位。
3. 素理想是$(2)$和$(3)$，由@exr:lclz-z12得局部环为$\mathbb{F}_2$和$\mathbb{F}_3$。两者都是域，所以由@prop:lclz-reduced-local得$\mathbb{Z}/6$是约化的。
:::

::: answer chk:lclz-support
1. $\operatorname{Supp}\mathbb{Z}/60 = V(60) = \{(2), (3), (5)\}$。$\mathbb{Z} \oplus \mathbb{Z}/2$的支撑集是$\operatorname{Spec}\mathbb{Z} \cup \{(2)\} = \operatorname{Spec}\mathbb{Z}$。
2. $\operatorname{Ann} = (4) \cap (6) = (12)$，其支撑是$V(12) = \{(2), (3)\}$。
3. $V(x) \cup V(y - 1)$ 是 $y$ 轴与直线 $y = 1$ 的并集。
:::

::: answer chk:lclz-fibres
1. 映射$k[x, y] \to k[x]$、$y \mapsto x^2$，给出$A/\mathfrak{p} \cong k[x]$。所以$k(\mathfrak{p}) \cong k(x)$。
2. 纤维环是 $\mathbb{F}_3[x]/(x^2 + 5) = \mathbb{F}_3[x]/((x - 1)(x + 1)) \cong \mathbb{F}_3 \times \mathbb{F}_3$。纤维有两个点，$(3, \sqrt{-5} - 1)$ 和 $(3, \sqrt{-5} + 1)$。
3. 在$(x - 1)$上，纤维环是$k[y]/(y^2 - 1) \cong k \times k$，有两个点$y = \pm 1$，因为$1 \neq -1$。在$(x)$上，它是$k[y]/(y^2)$，有一个点，带幂零元$y$。
:::

::: answer chk:lclz-nakayama
1. $M_{(2)} = \mathbb{Z}/4 \oplus \mathbb{Z}/2$需要$2$个生成元，因为$M_{(2)}/2M_{(2)} \cong \mathbb{F}_2^2$。$M_{(3)} = \mathbb{Z}/3$需要$1$个生成元，而$M_{(5)} = 0$不需要生成元。
2. 对角矩阵（元素为$4$和$6$）给出$M$的表示。所以$\operatorname{Fitt}_0 = (24)$且$\operatorname{Fitt}_1 = (4, 6) = (2)$。在$2$处，两者都属于$(2)$，而$\operatorname{Fitt}_2 = \mathbb{Z}$不属于，故需$2$个生成元。在$3$处，只有$\operatorname{Fitt}_0$属于，故需$1$个。在$5$处，两者都不属于，故需$0$个。
3. 由@prop:lclz-generators，该数为$\dim_k \mathfrak{m}/\mathfrak{m}^2 = 2$，以$x$和$y$的类为基。
:::

## 练习题

::: solution exr:lclz-z6
这里$2 \cdot 4 = 2$和$4^2 = 4$在$\mathbb{Z}/6$中，所以$S$对乘积封闭。模$3$时，$2 \equiv -1$和$4 \equiv 1$是单位，因此@thm:lclz-universal推出$\psi(a/s) = a s^{-1} \bmod 3$。它是满射，因为$\psi(a/1) = a \bmod 3$。若$a s^{-1} \equiv 0 \pmod 3$，则$3 \mid a$，所以$2a = 0$在$\mathbb{Z}/6$中，且$a/s = 0$因为$2 \in S$。因此$\psi$是同构。它将$1/2$映射到$2^{-1} = 2$，并将$5/4$映射到$5 \cdot 1 = 2$。
:::

::: solution exr:lclz-odd
奇整数是素理想$(2)$的补集，所以由@def:lclz-at-prime得$S^{-1}\mathbb{Z} = \mathbb{Z}_{(2)}$。$\mathbb{Z}$中不含$S$的素理想是$(2)$内的素理想，即$(0)$和$(2)$。所以$\mathbb{Z}_{(2)}$的素理想是$(0)$和$2\mathbb{Z}_{(2)}$。
:::

::: solution exr:lclz-nilpotent
$A_f = 0$ 当且仅当 $1/1 = 0/1$。根据 @eq:lclz-equivalence，这意味着存在某个 $u = f^n$，使得 $u \cdot 1 = 0$，即存在某个 $n$，使得 $f^n = 0$。
:::

::: solution exr:lclz-residue
由@sec:lclz-fibres可知，$k(\mathfrak{p})$是$\mathbb{Z}[x]/\mathfrak{p}$的分式域。商为$\mathbb{Z}[x]$、$\mathbb{F}_3[x]$、$\mathbb{Z}$和$\mathbb{F}_3$。因此剩余域为$\mathbb{Q}(x)$、$\mathbb{F}_3(x)$、$\mathbb{Q}$和$\mathbb{F}_3$。
:::

::: solution exr:lclz-away-quotient
设 $B = A[x]/(fx - 1)$ 和 $\varphi : A \to B$。$f$ 的类是 $B$ 的单位，其逆为 $x$，因此 @thm:lclz-universal 给出 $\psi : A_f \to B$ 且具有 $\psi(a/f^n) = a x^n$。映射 $A[x] \to A_f$ 在 $A$ 上满足 $\iota$，并将 $x$ 映射到 $1/f$，消去 $fx - 1$，因此得到 $\chi : B \to A_f$。然后 $\chi\psi\iota = \chi\varphi = \iota$，所以 $\chi\psi$ 由 @thm:lclz-universal 中的唯一性为恒等变换。且 $\psi\chi$ 保持 $A$ 的类以及类 $x$ 不变，而这些类生成 $B$，因此 $\psi\chi$ 也是恒等变换。
:::

::: solution exr:lclz-z12
记 $n = p^e m$，其中 $p \nmid m$，并令 $S$ 为与 $p$ 互素的类。每个 $s \in S$ 在模 $p^e$ 下都是单位，因此 @thm:lclz-universal 给出 $\psi(a/s) = a s^{-1} \bmod p^e$，且它是满射。若 $p^e \mid a$，则在 $\mathbb{Z}/n$ 中 $ma = 0$，又 $m \in S$，故 $a/s = 0$。所以 $\psi$ 是单射。当 $\mathbb{Z}/12$ 时，素理想是 $(2)$ 和 $(3)$，对应的局部环是 $\mathbb{Z}/4$ 和 $\mathbb{Z}/3$。
:::

::: solution exr:lclz-radical
若$a^n \in I$，则$(a/s)^n = a^n/s^n \in S^{-1}I$。反之，设$(a/s)^n = b/t$满足$b \in I$。那么对某个$u \in S$，有$u(ta^n - s^n b) = 0$，所以$uta^n = us^n b \in I$。因此$(uta)^n = (ut)^{n - 1} \cdot uta^n \in I$，故$uta \in \operatorname{rad}(I)$。且$a/s = uta/(uts)$属于$S^{-1}\operatorname{rad}(I)$。
:::

::: solution exr:lclz-support-qz
在$(0)$处，局部化是$\mathbb{Q} \otimes \mathbb{Q}/\mathbb{Z} = 0$，因为$b$消去了$a/b + \mathbb{Z}$。在素理想$p$处，若$s \notin (p)$消去$1/p + \mathbb{Z}$，则$s/p \in \mathbb{Z}$且$p \mid s$，这是不对的。所以$1/p + \mathbb{Z}$在$(\mathbb{Q}/\mathbb{Z})_{(p)}$中非零，其支撑集是所有非零素理想的集合。$\operatorname{Spec}\mathbb{Z}$的闭集是$V(0)$、整个空间，以及有限集$V(n)$（其中$n \neq 0$）。因此，无限的真子集不是闭集。由于$n$没有消去$1/(2n) + \mathbb{Z}$，所以$\operatorname{Ann}(\mathbb{Q}/\mathbb{Z}) = 0$且$V(0) \neq \operatorname{Supp}$。
:::

::: solution exr:lclz-ann-local
若$a \in \operatorname{Ann}(M)$，则$(a/s)(m/t) = am/(st) = 0$。反之，设$m_1, \dots, m_n$生成$M$，且设$a/s$消去$S^{-1}M$。则$am_i/s = 0$，所以对某个$u_i \in S$，有$u_i a m_i = 0$。取$u = u_1 \cdots u_n$，则$ua \in \operatorname{Ann}(M)$且$a/s = ua/(us) \in S^{-1}\operatorname{Ann}(M)$。对于$M = \mathbb{Q}/\mathbb{Z}$和$S = \mathbb{Z} \setminus \{0\}$，由@exr:lclz-support-qz得$S^{-1}M = 0$。所以$\operatorname{Ann}(S^{-1}M) = \mathbb{Q}$，而$S^{-1}\operatorname{Ann}(M) = S^{-1}0 = 0$。
:::

::: solution exr:lclz-domain-not-local
由@eq:prsp-spec-product可知，素数是$\mathfrak{p}_1 = k \times 0$和$\mathfrak{p}_2 = 0 \times k$。$\mathfrak{p}_1$的补集是$(a, b)$中具有$b \neq 0$的集合。它包含$(0, 1)$，从而消去$(a, 0)$。投影$(a, b) \mapsto b$将该集合映射到$k$的单位，因此@thm:lclz-universal得到$\psi((a, b)/(c, d)) = b/d$，且该映射是满射。若$b = 0$，则$(0, 1)$消去$(a, b)$，所以$\psi$是单射，局部化为$k$。素数$\mathfrak{p}_2$情形类似。但$(1, 0)(0, 1) = 0$，故$k \times k$不是整环。
:::

::: solution exr:lclz-prime-correspondence
设$\mathfrak{p}$为素理想，且$\mathfrak{p} \cap S = \emptyset$。若$a/s = b/t$满足$b \in \mathfrak{p}$，则对某个$u \in S$，有$u(at - bs) = 0$。因此$uta = usb \in \mathfrak{p}$且$ut \notin \mathfrak{p}$，故$a \in \mathfrak{p}$。所以$\iota^{-1}(S^{-1}\mathfrak{p}) = \mathfrak{p}$，且$1 \notin S^{-1}\mathfrak{p}$。若$(a/s)(b/t) \in S^{-1}\mathfrak{p}$，则由同样的步骤得$ab \in \mathfrak{p}$，因此$a$或$b$属于$\mathfrak{p}$。所以$S^{-1}\mathfrak{p}$是素理想。

反之，对于$S^{-1}A$的素理想$\mathfrak{q}$，理想$\iota^{-1}(\mathfrak{q})$是素理想，因为它是素理想的原像。它不包含$S$，因为每个$\iota(s)$都是单位，而$\mathfrak{q}$是真理想。又由@lem:lclz-ideals得$S^{-1}\iota^{-1}(\mathfrak{q}) = \mathfrak{q}$。所以这两个映射互为逆双射。两者都保持包含关系，因为扩张和原像都保持包含关系。
:::

::: solution exr:lclz-fitting-generators
设 $m_1, \dots, m_n$ 生成 $M$，设 $K \subseteq A^n$ 是它们的关系模。局部化是正合的（A6，@prop:injf-localization-exact），所以$m_i$在$M_{\mathfrak{p}}$中的像之间的关系构成$K_{\mathfrak{p}}$。$K_{\mathfrak{p}}$中的每一列都是$K$中某一列乘以一个单位 $1/s$ 的像。因此，列在$K_{\mathfrak{p}}$中的矩阵的所有余子式，与列在$K$中的矩阵的余子式的像，生成相同的理想。由 A6，@def:talg-fitting-ideal，且当$j < n$时$\operatorname{Fitt}_j(M_{\mathfrak{p}}) = \operatorname{Fitt}_j(M)A_{\mathfrak{p}}$，而当$j \ge n$时二者都是整个环。由@lem:lclz-ideals，$\operatorname{Fitt}_j(M)A_{\mathfrak{p}} = A_{\mathfrak{p}}$恰好当$\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$。

所以，只需证明：对于极大理想为$\mathfrak{m}$的局部环$R$，令$d = \dim M/\mathfrak{m}M$，则$\operatorname{Fitt}_j(M) = R$恰好当$j \ge d$。由 A6，@prop:jrad-minimal-generators，所以$M$有一个生成集$m_1, \dots, m_d$，其像构成$M/\mathfrak{m}M$的基。关系$\sum r_i m_i = 0$化为该基上的一个关系，所以每个$r_i \in \mathfrak{m}$。于是，关系矩阵的每个余子式都属于$\mathfrak{m}$，且当$j < d$时$\operatorname{Fitt}_j(M) \subseteq \mathfrak{m}$。当$j \ge d$时，由@def:talg-fitting-ideal得$\operatorname{Fitt}_j(M) = R$。这些理想与生成元的选取无关（A6，@thm:talg-fitting-invariant）。最后，由 A6、@prop:jrad-minimal-generators，$M$恰好由$j$个元素生成当且仅当$j \ge d$。
:::

::: solution exr:lclz-product-fields
1. 每个坐标是$0$或$1$，且$0^2 = 0$、$1^2 = 1$，所以$a^2 = a$。设$I_n$为在第$n$位之后就变为零的序列构成的理想。则$I_1 \subsetneq I_2 \subsetneq \cdots$，所以$A$不是诺特环。
2. 设$\mathfrak{p}$为素理想。对每个$a$，$a(1 - a) = 0 \in \mathfrak{p}$，所以$a \in \mathfrak{p}$或$1 - a \in \mathfrak{p}$。因此，每个$A/\mathfrak{p}$中的类都是$0$或$1$，且$A/\mathfrak{p} \cong \mathbb{F}_2$是域。因此$\mathfrak{p}$是极大理想。对于$a \in \mathfrak{p}$，元素$1 - a$不在$\mathfrak{p}$中，且使$a$为零，所以$a/1 = 0$在$A_{\mathfrak{p}}$中为 0。映射$A \to A/\mathfrak{p}$把$A \setminus \mathfrak{p}$映为$1$，所以@thm:lclz-universal给出满射$A_{\mathfrak{p}} \to \mathbb{F}_2$。它的核是所有满足$a \in \mathfrak{p}$的$a/s$，即$0$。所以$A_{\mathfrak{p}} \cong \mathbb{F}_2$。
:::

::: solution exr:lclz-sqrt-5
由@thm:lclz-fibre可知，在$p$上的纤维环是$\mathbb{F}_p[x]/(x^2 + 5)$。

1. 在$2$处，$x^2 + 5 \equiv (x + 1)^2$。纤维是一个点，即$(x + 1)$的原像$(2, 1 + \sqrt{-5})$，且$x + 1$是幂零的。
2. 在$3$处，$x^2 + 5 \equiv (x - 1)(x + 1)$，所以纤维环是$\mathbb{F}_3 \times \mathbb{F}_3$，其中有两个点$(3, \sqrt{-5} \mp 1)$。
3. 在$5$处，$x^2 + 5 \equiv x^2$。纤维是单点$(5, \sqrt{-5}) = (\sqrt{-5})$，因为$5 = -(\sqrt{-5})^2$，且$x$是幂零的。

所以$2$和$5$上的纤维都含非零幂零元。@alg:lclz-fibre-quadratic中的检验证实了这三种情况。
:::

::: solution exr:lclz-krull
1. 每个素理想链都终止于某个素理想$\mathfrak{p}$，所以其长度至多为$\operatorname{ht}\mathfrak{p}$。素理想$\mathfrak{p}$包含于某个极大理想$\mathfrak{m}$，而以$\mathfrak{p}$结尾的链，当$\mathfrak{p} \neq \mathfrak{m}$时可延长$\mathfrak{m}$。因此$\operatorname{ht}\mathfrak{p} \le \operatorname{ht}\mathfrak{m}$，且由@prop:lclz-height得$\dim A = \sup_{\mathfrak{m}} \operatorname{ht}\mathfrak{m} = \sup_{\mathfrak{m}} \dim A_{\mathfrak{m}}$。
2. $A_{\mathfrak{m}}$的元素是$g/h$中的$h(a) \neq 0$。每一个都是定义在开集$D(h)$上的函数，该开集包含$a$。因此，$A_{\mathfrak{m}}$仅保留点$a$（即“Stelle”）附近发生的情况。根据第1部分，$A$的维数可以通过这些环逐点读出。这就是克鲁尔论文的观点。
:::

::: solution exr:lclz-chevalley
1. 理想$\mathfrak{m}$由满足$g(P) = 0$的$g \in A$组成。因此$h \notin \mathfrak{m}$恰好当$h(P) \neq 0$。由于$A$是整环，$A_{\mathfrak{m}}$是由满足$h \notin \mathfrak{m}$的$g/h \in K$构成的子环，也就是在$P$处有定义的函数构成的环。
2. 每个$A_{\mathfrak{m}}$都包含$A$。设$f$属于每个$A_{\mathfrak{m}}$，并设$J$为由满足$af \in A$的$a \in A$构成的理想。对每个$\mathfrak{m}$，把$f = g/h$写成$h \notin \mathfrak{m}$。则$hf = g \in A$，所以$h \in J$且$J \not\subseteq \mathfrak{m}$。因此$J$不属于任何极大理想，故$J = A$且$f = 1 \cdot f \in A$。由零点定理（第 6 章），$A$的极大理想正是各点对应的极大理想，因此$A$是在每一点都有定义的函数环。
:::

::: solution exr:lclz-compute-360
由于$360 = 2^3 \cdot 3^2 \cdot 5$，程序`Locals(360)`的@alg:lclz-zn-local返回$\mathbb{Z}/8$、$\mathbb{Z}/9$和$\mathbb{Z}/5$。程序`AtPrime`的@alg:lclz-fraction分别在$2$、$3$和$5$处构造分式环，它们分别有$8$、$9$和$5$个元素。函数`Image`把$a$映为$(a \bmod 8, a \bmod 9, a \bmod 5)$，测试`TestLocals`检查它在$\mathbb{Z}/360$上是单射。两边都是$360$个元素，所以该映射是双射，正如中国剩余定理所说。$100$的像是$(4, 1, 0)$。
:::

::: solution exr:lclz-lean
```lean
import Mathlib

example (R : Type*) [CommRing R] (P : Ideal R) [P.IsPrime] :
    IsLocalRing (Localization.AtPrime P) := by
  infer_instance
```

`infer_instance`找到的实例是`Localization.AtPrime.isLocalRing`，它对应 Mathlib 中的@prop:lclz-local。
:::
