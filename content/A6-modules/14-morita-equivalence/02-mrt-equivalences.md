---
title: 模范畴的等价
---

@thm:mrt-matrix给出两个转换$M \mapsto M^n$和$N \mapsto E_{11}N$，它们在自然同构意义下互逆。

## Morita 等价

用$R\text{-Mod}$表示左$R$-模的范畴。若对所有$f, g \colon M \to M'$都有$F(f + g) = F(f) + F(g)$，则函子$F \colon R\text{-Mod} \to S\text{-Mod}$称为加性函子。

::: definition def:mrt-equivalence (Morita 等价)
环 $R$ 和 $S$ 是 **莫瑞等价** 的，当存在加法函子 $F \colon R\text{-Mod} \to S\text{-Mod}$ 和 $G \colon S\text{-Mod} \to R\text{-Mod}$，以及自然同构 $\eta \colon 1 \to GF$ 和 $\varepsilon \colon FG \to 1$ 时。则 $F$ 和 $G$ 是等价变换。对于一个交换环 $k$ 上的代数，当 $F$ 和 $G$ 可以在每组映射上选择为 $k$-线性时，这些环在 $k$ 上是莫瑞等价的。我们记作 $R \sim S$。
:::

::: lean def:mrt-equivalence
:::

同构的环是 Morita 等价的；由@thm:mrt-matrix，$R$与$M_n(R)$也是 Morita 等价的。这一关系具有自反性、对称性和传递性，因为自然同构可以复合。

固定一个等价$F$，连同$G$、$\eta$、$\varepsilon$。对任意$f \colon M \to M'$，$\eta$的自然性说明$GF(f) = \eta_{M'} f \eta_M^{-1}$。所以$F(f) = 0$推出$f = 0$，且$F$在每组映射上是单射。对$h \colon FM \to FM'$，令$f = \eta_{M'}^{-1}G(h)\eta_M$。则$GF(f) = G(h)$；由与$\varepsilon$相同的理由，$G$在映射上是单射，所以$F(f) = h$。因此$F$是满忠实函子：它给出双射$\operatorname{Hom}_R(M, M') \to \operatorname{Hom}_S(FM, FM')$，且这些双射是加性的。每个$S$-模$N$都同构于$F(GN)$，由$\varepsilon_N$给出。

## 等价保持什么

若每个等价$F$都把具有某性质的模映为具有该性质的模，则称该模的性质是 Morita 不变量。

::: theorem thm:mrt-keeps (等价保持模论性质) {lean="none: this library has stated only part 1, on injective and surjective maps"}
设$F \colon R\text{-Mod} \to S\text{-Mod}$是等价，并有如上所述的$G$、$\eta$、$\varepsilon$，且设$f \colon M \to M'$是$R$-线性的。

1. $f$是单射当且仅当$F(f)$是单射；$f$是满射当且仅当$F(f)$是满射。
2. $F$给出了一个保持包含关系的双射，将$M$的子模映射到$FM$的子模。
3. $M$是单模、半单模、诺特模或阿廷模，当且仅当$FM$也是，并且$M$与$FM$长度相同。
4. $M$是有限生成、投射或单射的，当且仅当$FM$是。
5. $F(M_1 \oplus M_2) \cong FM_1 \oplus FM_2$，并且$M$不可分解当且仅当$FM$不可分解。
:::

::: proof
只需对每个等价证明其“仅当”部分。将其应用于$G$，配合$M \cong GFM$，就得到“如果”部分。

1. 映射$f$是单射当且仅当$fa = 0$对所有映射$a \colon U \to M$都推出$a = 0$；“如果”部分取$U = \ker f$。每个$b \colon V \to FM$都可写成$F(a)\varepsilon_V^{-1}$与$a \colon GV \to M$的复合，因为$F$是满的且$\varepsilon_V$是同构。于是$F(f)b = 0$推出$F(fa) = 0$，所以$fa = 0$、$a = 0$、$b = 0$。因此$F(f)$是单射。关于满射，对映射$a \colon M' \to U$用$af = 0 \Rightarrow a = 0$，并取$U = \operatorname{coker} f$，做法相同。

2. 把子模$L \subseteq M$送到$F(\iota_L)$的像，其中$\iota_L$是包含映射；由1，$F(\iota_L)$是单射。若$L \subseteq L'$，则$\iota_L$经由$\iota_{L'}$分解，所以像保持包含关系。反之，设$F(\iota_L)$的像包含在$F(\iota_{L'})$的像中。则$F(\iota_L) = F(\iota_{L'})h$，且因$F$是满的，$h = F(c)$。所以因$F$是忠实的，$\iota_L = \iota_{L'}c$，且$L \subseteq L'$。因此该映射保持并反映包含关系，且是单射。现在设$\iota_U \colon U \to FM$是某个子模的包含映射。由1，对$G$而言映射$a = \eta_M^{-1}G(\iota_U) \colon GU \to M$是单射；设$L$为其像。$\varepsilon$的自然性给出$FG(\iota_U) = \varepsilon_{FM}^{-1}\iota_U\varepsilon_U$，所以$F(a) = \theta\iota_U\varepsilon_U$，其中$\theta = (\varepsilon_{FM}F(\eta_M))^{-1}$，于是$F(\iota_L)$的像是$\theta(U)$。自同构$\theta$等于$F(c)$，其中$c$是$M$的自同构，因为$F$是满忠实的。于是$c^{-1}(L)$是子模，且$F(\iota_{c^{-1}(L)})$的像是$\theta^{-1}\theta(U) = U$。

3. 单、诺特、阿廷和长度都是子模格的性质，所以2保证了这些性质。模是半单的，当且仅当每个子模都是直和项（@thm:ssm-equivalent）。子模$L$、$L'$满足$L \cap L' = 0$和$L + L' = M$，当且仅当$0$和$M$是它们在格中的交与并，所以2也保持这一性质。

4. $M$是有限生成的，当且仅当每个并集为$M$的有向子模族都包含$M$。“如果”部分取由有限生成子模构成的族。在有向族中，并就是上确界，所以这是格的性质，由2得到。$M$是投射的，当且仅当每个从$M$出发的映射都能沿每个满射提升。设$g \colon N \to N'$是满的$S$-线性映射，$h \colon FM \to N'$。由1（对$G$），$G(g)$是满射，所以$G(h)\eta_M$可提升为$u \colon M \to GN$。由$\varepsilon$的自然性，$l = \varepsilon_N F(u)F(\eta_M)^{-1}\varepsilon_{FM}^{-1}$满足$gl = h$。单射是对偶的陈述。

5. $M = M_1 \oplus M_2$当且仅当存在映射$\iota_i \colon M_i \to M$和$\pi_i \colon M \to M_i$，满足$\pi_i\iota_i = 1$、$\pi_2\iota_1 = 0$、$\pi_1\iota_2 = 0$、$\iota_1\pi_1 + \iota_2\pi_2 = 1$。加性函子保持这些等式。非零模不可分解，当且仅当$0$和$1$是它仅有的幂等自同态，并且$F$给出环同构$\operatorname{End}_R(M) \to \operatorname{End}_S(FM)$。又，$M = 0$当且仅当$\operatorname{End}_R(M) = 0$，所以$M \neq 0$当且仅当$FM \neq 0$。
:::

## 一个不被保持的性质

::: proposition prop:mrt-free-not-kept (自由性不是 Morita 不变量) {lean="none: the proof needs the image of the field as a module over the matrix ring and a dimension argument that it is not free, a long argument that is not in Lean yet"}
设$k$是域，$F(M) = M^2$是@thm:mrt-matrix中从$k\text{-Mod}$到$M_2(k)\text{-Mod}$的等价。则$F(k)$不是自由模，而秩为$1$的自由模$M_2(k)$是$F(k^2)$。
:::

::: proof
$F(k)$是列模$k^2$，维数为$2$，在$k$上。一个自由$M_2(k)$-模在$k$上维数为$4r$，其中$r$为某数，因此$k^2$不是自由模；这是@prop:proj-columns。同构$M_2(k) \cong (k^2)^2$出现在@ex:mrt-lattices中。
:::

秩也不被保持（@fig:mrt-not-free）：$k^2$的秩为$2$，其像的秩为$1$。

::: figure fig:mrt-not-free {fig=a6-mrt-not-free width=0.85}
从$k$上的向量空间到$M_2(k)$上的模的等价$M \mapsto M^2$，体现在维数上。$k$的自由模各有维数$r$；$M_2(k)$的自由模的维数为$4r$。$k^r$的像的维数为$2r$，因此它仅在$r$为偶数时是自由模。
:::

::: check chk:mrt-equivalences
1. 为何莫瑞等价对每组映射都是单射？
2. 下列性质中哪些是莫瑞不变的：单模、自由模、有限生成模、维度为$2$的$k$上模？
3. 哪个模$M_3(k)$对应于$k^3$？
:::
