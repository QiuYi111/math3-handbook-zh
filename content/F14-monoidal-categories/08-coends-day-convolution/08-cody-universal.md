---
title: Day卷积的泛性质
---

线性映射由基的像决定。保持余极限的预层函子，由它在可表预层上的值决定。这对幺半函子也成立吗？

## 预层

设$\mathcal{A}$是小幺半范畴。把@thm:cody-day用于幺半范畴$\mathcal{A}^{\mathrm{op}}$，得到预层上的乘积，
$$ (V * W)(c) = \int^{a, b} \mathcal{A}(c, a \otimes b) \times V(a) \times W(b) , $$ {#eq:cody-day-presheaf}
且米田嵌入$\mathsf{y} \colon \mathcal{A} \to [\mathcal{A}^{\mathrm{op}}, \mathsf{Set}]$是幺半函子，满足$\mathsf{y}(a) * \mathsf{y}(b) \cong \mathsf{y}(a \otimes b)$、$u * v \mapsto u \otimes v$。对$x \in V(a)$和$y \in W(b)$，元素$x * y$属于$(V * W)(a \otimes b)$，态射从右作用。该定理的公式变为
$$ \alpha((x * y) * z) = (x * (y * z)) \, \alpha_{a, b, c} , \qquad \lambda(1_I * x) = x \lambda_a , \qquad \rho(x * 1_I) = x \rho_a . $$ {#eq:cody-presheaf-structure}

例如，设$\mathcal{A} = \mathbb{N}$，令$X$为带有余积的幺半范畴$\mathcal{E}$的对象，且$\otimes$保持这些余积。函子$n \mapsto X^{\otimes n}$是幺半的：其结构映射是形式态射，因此相应图示交换（@cor:mlch-diagrams）。它按如下方式延拓到集合序列：
$$ \widehat{F}(W) = \coprod_{n} W_n \cdot X^{\otimes n} , $$ {#eq:cody-power-series}
即系数为集合、变量为$X$的幂级数。由@eq:cody-cauchy-product，$\widehat{F}(V) \otimes \widehat{F}(W) \cong \widehat{F}(V * W)$。

## 定理

::: theorem thm:cody-day-universal (Day卷积的泛性质)
设$\mathcal{A}$是小幺半范畴。设$\mathcal{E}$是局部小且余完备的幺半范畴，其中$\otimes$在每个变量中保持余极限。

1. 设$(F, \varphi, \varphi_0) \colon \mathcal{A} \to \mathcal{E}$是幺半函子。则$\widehat{F} = - \otimes_{\mathcal{A}} F$是保持余极限的幺半函子$[\mathcal{A}^{\mathrm{op}}, \mathsf{Set}] \to \mathcal{E}$，且存在幺半同构$F \cong \widehat{F} \circ \mathsf{y}$。
2. 沿$\mathsf{y}$的限制，是从保持余极限的幺半函子范畴$[\mathcal{A}^{\mathrm{op}}, \mathsf{Set}] \to \mathcal{E}$到幺半函子范畴$\mathcal{A} \to \mathcal{E}$的等价。两个范畴中的态射都是幺半变换。
:::

::: proof
*记号。* 对$x \in V(a)$，令$j_x \colon F(a) \to \widehat{F}(V) = \int^a V(a) \cdot F(a)$为余端的结构映射。余楔条件是说，对$f \colon a' \to a$，$j_{x f} = j_x F(f)$成立。对$t \colon V \to V'$，有$\widehat{F}(t) j_x = j_{t(x)}$。从$\widehat{F}(V)$出发的映射在$j_x$上检验。由@prop:cody-tensor-hom，函子$\widehat{F}$保持余极限。

*结构映射。* 由于$\otimes$在每个变量中保持余极限，$\widehat{F}(V) \otimes \widehat{F}(W)$是$(V(a) \times W(b)) \cdot (F(a) \otimes F(b))$的余端，结构映射为$j_x \otimes j_y$。另一方面，由@thm:cody-fubini和@thm:cody-co-yoneda，
$$ \begin{aligned} \widehat{F}(V * W) &= \int^c \Bigl( \int^{a, b} \mathcal{A}(c, a \otimes b) \times V(a) \times W(b) \Bigr) \cdot F(c) \\ &\cong \int^{a, b} (V(a) \times W(b)) \cdot \int^c \mathcal{A}(c, a \otimes b) \cdot F(c) \\ &\cong \int^{a, b} (V(a) \times W(b)) \cdot F(a \otimes b) . \end{aligned} $$
第二行用到$S \cdot -$和$- \cdot F(c)$保持余端。对第一个函子，这是@sec:cody-co-yoneda中的规则3；由@eq:cody-copower，第二个函子是$\mathcal{E}(F(c), -)$的左伴随。该余端的结构映射是$j_{x * y} \colon F(a \otimes b) \to \widehat{F}(V * W)$。因此同构$\varphi_{a, b}$给出同构$\widehat\varphi \colon \widehat{F}(V) \otimes \widehat{F}(W) \to \widehat{F}(V * W)$，满足
$$ \widehat\varphi \, (j_x \otimes j_y) = j_{x * y} \, \varphi_{a, b} . $$ {#eq:cody-hat-phi}
在$V$和$W$中是自然的。令$\widehat\varphi_0 = j_{1_I} \varphi_0 \colon I \to F(I) \to \widehat{F}(\mathsf{y}(I))$。由@ex:cody-tensors可知，映射$j_{1_a} \colon F(a) \to \widehat{F}(\mathsf{y}(a))$对每个$a$都是同构。

*公理。* 将@eq:mnct-lax-assoc的两边与$(j_x \otimes j_y) \otimes j_z$复合。由@eq:cody-hat-phi和@eq:cody-presheaf-structure可知，
$$ \begin{aligned} \widehat{F}(\alpha) \, \widehat\varphi \, (\widehat\varphi \otimes 1) ((j_x \otimes j_y) \otimes j_z) &= \widehat{F}(\alpha) \, j_{(x * y) * z} \, \varphi (\varphi \otimes 1) = j_{x * (y * z)} \, F(\alpha) \varphi (\varphi \otimes 1) , \\ \widehat\varphi \, (1 \otimes \widehat\varphi) \, \alpha \, ((j_x \otimes j_y) \otimes j_z) &= \widehat\varphi \, (j_x \otimes j_{y * z}) (1 \otimes \varphi) \, \alpha = j_{x * (y * z)} \, \varphi (1 \otimes \varphi) \alpha . \end{aligned} $$
两者相等，因为$F$是幺半范畴。对于左单位，
$$ \widehat{F}(\lambda) \, \widehat\varphi \, (\widehat\varphi_0 \otimes j_x) = \widehat{F}(\lambda) \, j_{1_I * x} \, \varphi (\varphi_0 \otimes 1) = j_x \, F(\lambda_a) \varphi (\varphi_0 \otimes 1) = j_x \lambda_{F(a)} = \lambda \, (1 \otimes j_x) . $$
右单位的情况类似。所以$\widehat{F}$是幺半函子。

*同构。* 令$\kappa_a = j_{1_a} \colon F(a) \to \widehat{F}(\mathsf{y}(a))$。这是自然的，因为对$f \colon a \to b$有$\widehat{F}(\mathsf{y}(f)) j_{1_a} = j_f = j_{1_b} F(f)$。映射$\mathsf{y}(a) * \mathsf{y}(b) \to \mathsf{y}(a \otimes b)$把$1_a * 1_b$映到$1_{a \otimes b}$。因此，对$x = 1_a$和$y = 1_b$的@eq:cody-hat-phi说明$\kappa$与结构映射相容，而单位条件正是$\widehat\varphi_0$的定义。这就证明了第1部分。它还表明第2部分中的函子是本质满的。

*完全忠实。* 设$L$和$M$是$[\mathcal{A}^{\mathrm{op}}, \mathsf{Set}]$上的幺半函子，都保持余极限，$\tau \colon L \mathsf{y} \to M \mathsf{y}$是幺半变换。对$x \in V(a)$，令$\hat x \colon \mathsf{y}(a) \to V$是满足$\hat x(1_a) = x$的映射。由@thm:kan-density可知，$V$是以$x$中元素为指标的预层$\mathsf{y}(a)$的余极限，结构映射为$\hat x$。函子$L$保持这个余极限。所以存在唯一的映射$\bar\tau_V \colon L(V) \to M(V)$，使得对所有$x$有$\bar\tau_V L(\hat x) = M(\hat x) \tau_a$。映射$\bar\tau_V$对$V$自然，把$\tau$延拓，并且是唯一的选择。

我们证明$\bar\tau$是幺半的。考虑@eq:mnct-transformation中的两个映射$L(V) \otimes L(W) \to M(V * W)$。映射$L(\hat x) \otimes L(\hat y)$是余极限的结构映射，因为$\otimes$和$L$保持余极限。所以只需在这些映射之后比较。由自然性，可归到情形$V = \mathsf{y}(a)$、$W = \mathsf{y}(b)$。在该情形下$\mathsf{y}(a) * \mathsf{y}(b) \cong \mathsf{y}(a \otimes b)$，且$\tau$是幺半的。单位是$\mathsf{y}(I)$，所以$\bar\tau$的单位条件就是$\tau$的单位条件。
:::

Brian Day 于1970年发现了卷积[@day1970]。其泛性质归功于 Im 和 Kelly [@imkelly1986]。

::: example ex:cody-free-monoid (自由幺半群)
在@eq:cody-power-series中，令$W = E$为序列$(1, 1, 1, \ldots)$。它对$*$构成一个幺半群：每个乘积$E_i \times E_j \to E_{i + j}$都是到单元素集合的唯一映射。幺半函子把幺半群映成幺半群，所以$\widehat{F}(E) = \coprod_n X^{\otimes n}$是$\mathcal{E}$中的幺半群。乘积把$X^{\otimes i} \otimes X^{\otimes j}$与$X^{\otimes (i + j)}$连接起来。对于$\mathcal{E} = \mathsf{Set}$，它是字母表$X$上的词的幺半群；对于$\mathcal{E} = \mathsf{Vect}_K$，它是$X$的张量代数。
:::

::: check chk:cody-universal
1. 设 $\mathcal{E} = \mathsf{Set}$，且$X$有$3$个元素。$\widehat{F}(E)$中次数为 $4$的部分有多少个元素？
2. 证明中哪里用到了$\otimes$保持每个变量中的余极限？
3. 设$L$是预层上的松弛幺半函子，且保持余极限，设$L \circ \mathsf{y}$是强幺半的。证明$L$是强幺半的。
:::
