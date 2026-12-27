---
title: 练习
---

::: exercise exr:fnt-forget-faithful {level=1}
证明遗忘函子$U \colon \mathsf{Grp} \to \mathsf{Set}$是忠实的但不是满的。它在对象上是否是单射的？也就是说，能否有两个不同的群具有相同的底层集合？
:::

::: exercise exr:fnt-monotone {level=1}
设$P$和$Q$是偏序集，看作范畴。证明函子$P \to Q$与单调映射$P \to Q$是同一回事。哪些单调映射是满函子？
:::

::: exercise exr:fnt-mod-two {level=1}
对阿贝尔群$A$，设$2A = \{2a : a \in A\}$。证明$A \mapsto A/2A$是一个函子$\mathsf{Ab} \to \mathsf{Ab}$：说明它如何作用在同态上，并验证函子法则。它分别把$\mathbb{Z}$、$\mathbb{Z}/6$和$\mathbb{Z}/2 \times \mathbb{Z}/4$送到什么？
:::

::: exercise exr:fnt-identity-constant {level=1}
设$\mathcal{C}$和$\mathcal{D}$是范畴，$D$是$\mathcal{D}$的对象。验证恒等函子$1_{\mathcal{C}}$和常值函子（取值$D$）的函子法则。常值函子何时是忠实的？
:::

::: exercise exr:fnt-split-mono {level=2}
设$F \colon \mathcal{C} \to \mathcal{D}$是函子，$m$是$\mathcal{C}$（@def:cat-split）的分裂单射。证明$F(m)$是分裂单射。再证明满且忠实的函子反映同构：若$F(f)$是同构，则$f$也是同构。
:::

::: exercise exr:fnt-pi0 {level=2}
详细证明$\pi_0 \colon \mathsf{Top} \to \mathsf{Set}$是函子：验证$\pi_0(f)$定义良好，并验证函子的两条法则。然后利用$\pi_0$证明：对直线$L$，$\mathbb{R}^2$和$\mathbb{R}^2 \setminus L$不同胚。
:::

::: exercise exr:fnt-discrete {level=2}
设$\mathcal{I}$为一个离散范畴，$F, G \colon \mathcal{I} \to \mathcal{D}$为两个函子。证明任意一族态射$\alpha_i \colon F(i) \to G(i)$都是自然变换。然后设$\mathcal{I}$有两个对象，$\mathcal{D} = \mathsf{Set}$，当$F$取值于$\{0, 1\}$，$\{0\}$，以及$G$取值于$\{0, 1, 2\}$、$\{0, 1\}$时，计算从$F$到$G$的自然变换个数。
:::

::: exercise exr:fnt-singleton {level=2}
证明单点映射$\eta_X \colon X \to \mathcal{P}(X)$是从$1_{\mathsf{Set}}$到协变幂集函子的自然变换。再证明不存在从$\mathcal{P}$到$1_{\mathsf{Set}}$的反方向自然变换。（考虑空集。）
:::

::: exercise exr:fnt-ab-full {level=2}
证明包含函子$\mathsf{Ab} \to \mathsf{Grp}$是满且忠实的。遗忘函子$\mathsf{CRing} \to \mathsf{Ring}$是满的吗？遗忘函子$\mathsf{Ring} \to \mathsf{Ab}$是满的吗？
:::

::: exercise exr:fnt-count-nats {level=2 compute=true}
设$F \colon \mathsf{2} \to \mathsf{FinSet}$把$0$送到$\{0, 1, 2\}$，把$1$送到$\{0, 1\}$，把箭头$0 \to 1$送到映射$u$，其中$u(0) = u(1) = 0$，$u(2) = 1$。设$G$把$0$和$1$都送到$\{0, 1\}$，并把该箭头送到恒等映射。

1. 列出从$F$到$G$的自然变换。自然变换是一对映射$a_0$、$a_1$，满足$G(u) \circ a_0 = a_1 \circ u$。
2. 手动计算从$F$到$F$的自然变换，按$a_1$分类整理。
3. 用`functors`包中的函数`SetNats`检验两个答案。
:::

::: exercise exr:fnt-lean-iso {level=2 lean=true}
在 Mathlib 中，函子 `F : C ⥤ D`作用于态射 `f`的方式为 `F.map f`，其法则为 `F.map_id`和`F.map_comp`。证明@prop:fnt-preserves-iso的一半：

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D) {X Y : C} (f : X ⟶ Y) [IsIso f] :
    F.map f ≫ F.map (inv f) = 𝟙 (F.obj X) := by
  sorry
```

然后陈述并证明另一半，使用`F.map (inv f) ≫ F.map f`。Mathlib 中已将整个命题表述为`Functor.map_isIso`。
:::

::: lean exr:fnt-lean-iso
:::

::: exercise exr:fnt-no-dual-fields {level=3}
设$K$是一个含有超过$3$个元素的域。证明@thm:fnt-no-natural-dual在$K$上成立，而非$\mathbb{Q}$：展示存在$c \in K$，使得$c \neq 0$且$c^2 \neq 1$，并使用$K$上的映射$x \mapsto cx$。证明中何处用了$K$的大小？
:::

::: exercise exr:fnt-mono-components {level=3}
设$\alpha \colon F \Rightarrow G$是$[\mathcal{C}, \mathcal{D}]$的一个态射，使得每个分量$\alpha_X$都是$\mathcal{D}$中的单态射。证明$\alpha$是$[\mathcal{C}, \mathcal{D}]$中的单态射。然后陈述并证明关于满态射的对偶命题。
:::

::: exercise exr:fnt-whiskering {level=3}
令$\alpha \colon F \Rightarrow G$与$F, G \colon \mathcal{C} \to \mathcal{D}$，并令$\beta \colon H \Rightarrow K$与$H, K \colon \mathcal{D} \to \mathcal{E}$。

1. 证明 $\beta \ast \alpha = K\alpha \circ \beta F = \beta G \circ H\alpha$。
2. 证明$\beta \ast \alpha$是自然的。
3. 由第1部分及$\delta$的自然性，通过使用括号表示法将两边写出，推导出@thm:fnt-interchange。
:::

::: exercise exr:fnt-transpose-inverse {level=3}
设$n \ge 1$，考虑函子$\mathrm{GL}_n \colon \mathsf{CRing} \to \mathsf{Grp}$。

1. 用元素计算证明@prop:fnt-determinant对$n = 2$成立。
2. 证明映射$A \mapsto (A^{\mathsf T})^{-1}$是从$\mathrm{GL}_n$到自身的自然同构。
3. 证明当$n \ge 2$且$R \neq 0$时，映射$A \mapsto A^{\mathsf T}$不是群同态，因此它们不是从$\mathrm{GL}_n$到自身的自然变换的分量。
:::

::: exercise exr:fnt-identity-nats {level=3}
1. 设$n \in \mathbb{Z}$。证明映射$a \mapsto na$是从$\mathsf{Ab}$的恒等函子到自身的自然变换。
2. 证明：从$\mathsf{Ab}$的恒等函子到自身的每个自然变换$\alpha$都具有这种形式，其中$n = \alpha_{\mathbb{Z}}(1)$。（使用将$1$映射到$a$的同态$\mathbb{Z} \to A$。）
3. 证明在$\mathsf{Grp}$中，相同的论证仅留下映射$g \mapsto g^n$。证明$g \mapsto g^n$是每个群的同态，仅当为$n = 0$和$n = 1$。（比较自由群在$a$和$b$中的$(ab)^n$与$a^n b^n$。）对于哪些$n$，它是$S_3$的同态？
:::

::: exercise exr:fnt-character-dual {level=4 source=eilenbergmaclane1945}
Eilenberg 和 Mac Lane 最早的自然同构例子中，有群的例子，以特征群代替对偶空间@eilenbergmaclane1945。对于有限阿贝尔群$A$，令$\widehat{A} = \operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$，它在逐点相加下构成阿贝尔群。

1. 证明$A \mapsto \widehat{A}$是从有限阿贝尔群到自身的反变函子。
2. 证明映射$A \to \widehat{\widehat{A}}$、$a \mapsto (\chi \mapsto \chi(a))$构成从恒等函子出发的自然变换。通过计算一个循环群的$\widehat{A}$，并利用 A3 第 8 章，证明每个映射都是同构。
3. 如@thm:fnt-no-natural-dual所示，不存在对有限阿贝尔群的同构都自然的同构族$A \to \widehat{A}$。（使用$\mathbb{Z}/5$和$x \mapsto 2x$。）
:::

::: exercise exr:fnt-center-category {level=4 source=maclane1998}
范畴$\mathcal{C}$的中心是从$1_{\mathcal{C}}$到$1_{\mathcal{C}}$的自然变换构成的类 [@maclane1998]。

1. 证明中心在垂直合成下构成一个单体，并且是可交换的。（使用@thm:fnt-interchange，使其四个函子均等于$1_{\mathcal{C}}$。）
2. 证明$\mathsf{B}G$的中心是群$G$的中心。
3. 设$R$是交换环。证明$\mathsf{Mod}_R$的中心与$R$之间存在双射，由在$R$中乘以一个元素给出，如@exr:fnt-identity-nats所示。
:::

## 谈谈它

- Eilenberg 和 Mac Lane 说过，他们定义范畴是为了定义函子，定义函子是为了定义自然变换。和朋友讨论：@thm:fnt-double-dual中的双重对偶例子是否足以成为建立整个理论的理由。
- A2 说同构$V \to V^{*}$“依赖于基”。@thm:fnt-no-natural-dual说它不是自然的。这两个说法是同一个意思吗？找一个依赖选择但仍然自然的映射的例子。
- 给一个知道路径连通分量、但不懂范畴的人讲函子$\pi_0$。先让他们证明圆和直线不同胚。然后说明如何用@prop:fnt-preserves-iso作用于两个空间各去掉一个点后的$\pi_0$，完成同样的论证。
- 群作用是函子$\mathsf{B}G \to \mathsf{Set}$。讨论 A3 第 4 章中的哪些概念，如轨道、稳定子和不动点，可以只用函子和自然变换来表述。
- 小项目：用包`functors`构建阶不超过$8$的群。对每个群$G$，数一数$\mathsf{B}G$的恒等函子到自身的自然变换有多少个，并与群的中心的阶比较。
