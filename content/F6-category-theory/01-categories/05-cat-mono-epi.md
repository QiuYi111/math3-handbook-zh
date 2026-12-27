---
title: 单态射与满态射
---

一个函数是单射的，当且仅当它把不同的点映射到不同的点。这个定义用到了“点”，但范畴中的对象未必有“点”。本节用消去律来代替“单射”和“满射”，消去律只用到箭头。在$\mathsf{Set}$中，新概念与旧概念一致；在其他范畴中，两者可能不同，这些差异反映了每个范畴各自关注什么。

## 消去律

::: definition def:cat-mono-epi (单态射与满态射)
设$\mathcal{C}$是一个范畴。

1. 若对每个对象$W$及所有$g, h \colon W \to X$，$m \circ g = m \circ h$都蕴含$g = h$，则称态射$m \colon X \to Y$是一个**单态射**。
2. 若对每个对象$Z$及所有$g, h \colon Y \to Z$，$g \circ e = h \circ e$都蕴含$g = h$，则称态射$e \colon X \to Y$是一个**满态射**。
:::

::: lean def:cat-mono-epi
:::

我们也说$m$是单的（monic），$e$是满的（epic）。单态射可以在左边消去，满态射可以在右边消去（@fig:cat-mono-epi）。

::: figure fig:cat-mono-epi {fig=f6-cat-mono-epi width=0.9}
两个消去律。左：当$m \circ g = m \circ h$推出$g = h$时，$m$是单态射。右：当$g \circ e = h \circ e$推出$g = h$时，$e$是满态射。程序检查了所有两元素集合与三元素集合之间的映射，并表明不是单射的映射无法在左边消去。
:::

每个同构都同时是单态射和满态射：如果$m \circ g = m \circ h$，就在左边复合$m^{-1}$。本章末尾的Lean习题在Mathlib中证明了这一点。单态射的复合仍是单态射，因为$(m' \circ m) \circ g = (m' \circ m) \circ h$推出$m \circ g = m \circ h$，再推出$g = h$。如果$m' \circ m$是单态射，那么$m$也是。

在有限范畴中，这个定义可以通过有限次检验来验证，`fincat`就执行这一检验。

::: algorithm alg:cat-mono-epi (一个态射是单态射吗？)
1. 对每一对态射$g \neq h$，它们具有相同的源，且目标为$m$的源
2. | 若$m \circ g = m \circ h$，返回“不是单态射”
3. 返回“是单态射”
:::

::: lean alg:cat-mono-epi
:::

```go file=examples/F6/fincat/fincat.go region=mono
for g := range c.Src {
    for h := range c.Src {
        if g != h && c.Tgt[g] == c.Src[m] && c.Tgt[h] == c.Src[m] && c.Src[g] == c.Src[h] &&
            c.Comp[m][g] == c.Comp[m][h] {
            return false
        }
    }
}
```

判断满态射的检验方法与上述相同，只是复合在另一侧。在薄范畴中，每个态射既是单态射又是满态射，因为给定起点和终点的态射至多只有一个$g$。在平行对@ex:cat-finite中，态射$u$既是单态射又是满态射，但没有逆。在幺半群$\{1, a, 0\}$中，有$a^2 = 0$，元素$a$既不是单态射也不是满态射，因为$a \circ a = a \circ 0$和$a \circ a = 0 \circ a$。检验`TestMonoEpiInAMonoid`证实了这一点。

## 具有结构的集合范畴

集合$X$的一个点，是从一个单点集到$X$的映射。在其他范畴中，某个对象扮演着同样的角色，这时单态射就是单射。

::: theorem thm:cat-mono-concrete (单态射是单射映射)
在$\mathsf{Set}$、$\mathsf{Grp}$、$\mathsf{Ab}$、$\mathsf{Ring}$、$\mathsf{Vect}_K$、$\mathsf{Mod}_R$和$\mathsf{Top}$中，一个态射是单态射，当且仅当它是单射。
:::

::: proof
设$m \colon X \to Y$是单射，并设$m \circ g = m \circ h$。则对每个$w$都有$m(g(w)) = m(h(w))$，因此$g(w) = h(w)$，且作为映射有$g = h$。在这些范畴中，一个态射由它所确定的映射唯一决定，所以作为态射有$g = h$。

反向地，设$m$是一个单态射，且$x \neq x'$在$X$中。选取一个测试对象$T$，以及态射$g, h \colon T \to X$分别选出$x$和$x'$：

1. 在$\mathsf{Set}$和$\mathsf{Top}$中，$T$是一个单点集或单点空间，$g$、$h$是取值分别为$x$、$x'$的常值映射；
2. 在$\mathsf{Grp}$和$\mathsf{Ab}$中，取$T = \mathbb{Z}$，并取$g(n) = x^n$和$h(n) = x'^n$，用加法记号分别写成$nx$和$nx'$；
3. 在$\mathsf{Ring}$中，取$T = \mathbb{Z}[t]$，令$g$和$h$分别为在$x$处和在$x'$处的取值映射（A4，@prop:pring-universal；即使目标非交换，证明也成立，因为$\mathbb{Z}$的像与每个元素都可交换）；
4. 在$\mathsf{Vect}_K$和$\mathsf{Mod}_R$中，$T$取为$K$或$R$，并取$g(\lambda) = \lambda x$和$h(\lambda) = \lambda x'$。

于是$g \neq h$，所以$m \circ g \neq m \circ h$。这两个映射把$T$的生成元分别映到$m(x)$和$m(x')$，并且由这个值唯一确定。所以$m(x) \neq m(x')$。
:::

::: lean thm:cat-mono-concrete
:::

对于满态射，没有这样统一的证明，答案也各不相同。在$\mathsf{Set}$中，满态射就是满射：如果$e \colon X \to Y$遗漏了$y$，那么令映射$g \colon Y \to \{0, 1\}$在$y$处取$1$，在其他地方取$0$，再令$h = 0$为常值映射，就得到满足$g \circ e = h \circ e$但不满足$g \neq h$。同样的方法适用于$\mathsf{Vect}_K$（用商映射$Y \to Y / e(X)$和零映射），也适用于$\mathsf{Ab}$（用$Y \to Y/e(X)$）。在$\mathsf{Top}$中，给目标$\{0, 1\}$赋予平凡拓扑后该方法也适用，因为映入平凡空间的每个映射都是连续的。在$\mathsf{Ring}$中该方法不成立。

::: theorem thm:cat-epi-ring (整数集到有理数集的包含映射是一个满态射)
在$\mathsf{Ring}$中，包含映射$i \colon \mathbb{Z} \to \mathbb{Q}$既是单态射又是满态射，但它不是同构。
:::

::: proof
它是单射，因此由@thm:cat-mono-concrete知它是单态射。它不是满射，所以没有逆函数，也不是同构。

设$f, g \colon \mathbb{Q} \to R$是环同态，且$f \circ i = g \circ i$，因此$f$与$g$在$\mathbb{Z}$上一致。设$n \neq 0$为整数。则$f(n) f(1/n) = f(n \cdot 1/n) = f(1) = 1$，同理$f(1/n) f(n) = 1$也成立，因为$n$与$1/n$在$\mathbb{Q}$中可交换。所以$f(n)$在$R$中可逆，其逆元为$f(1/n)$，即使$R$是非交换的也是如此。同样的结论也适用于$g$和$f(n) = g(n)$。元素的逆元唯一，故$f(1/n) = g(1/n)$。然后
$$ f(m/n) = f(m) f(n)^{-1} = g(m) g(n)^{-1} = g(m/n) $$
对所有 $m$ 和 $n \neq 0$ 成立。因此 $f = g$。@fig:cat-z-to-q 展示了这一论证的两个部分。
:::

::: lean thm:cat-epi-ring
:::

::: figure fig:cat-z-to-q {fig=f6-cat-z-to-q width=0.9}
为什么$\mathbb{Z} \to \mathbb{Q}$是环的满态射。左：$f$和$g$是从$\mathbb{Q}$出发的映射，复合上包含映射$i$后一致。右：$3/4$处的值由$3$和$4$处的值确定，如$f(3/4) = f(3) f(4)^{-1}$所示。程序对映入$\mathbb{Q} \times \mathbb{Q}$的同态$q \mapsto (q, q)$在小分数上验证了这个公式。
:::

同样的证明表明，整环$R$的每个分式环$S^{-1}R$都能从$R$得到一个满态射（A4，@def:idom-ring-of-fractions）。在拓扑学中，稠密子集扮演着$\mathbb{Q}$中$\mathbb{Z}$的角色。记$\mathsf{Haus}$为豪斯多夫空间和连续映射构成的范畴。

::: proposition prop:cat-epi-hausdorff (稠密像构成满态射)
在$\mathsf{Haus}$中，像在$Y$中稠密的连续映射$e \colon X \to Y$是满态射。所以包含映射$\mathbb{Q} \to \mathbb{R}$是$\mathsf{Haus}$中的满态射，但它不是满射。
:::

::: proof
设$g, h \colon Y \to Z$，其中$Z$是豪斯多夫空间，且$g \circ e = h \circ e$。令$E = \{y : g(y) = h(y)\}$。若$y \notin E$，则$g(y) \neq h(y)$有不相交的开邻域$U$和$V$。集合$W = g^{-1}(U) \cap h^{-1}(V)$是开集，包含$y$，且不含$E$。所以$E$是闭集。它包含稠密的$e(X)$，所以$E = Y$且$g = h$。
:::

::: lean prop:cat-epi-hausdorff
:::

在$\mathsf{Top}$中，同样的包含映射$\mathbb{Q} \to \mathbb{R}$不是满态射，这可由上面的平凡空间$\{0, 1\}$说明。一个态射是否为满态射取决于所在的范畴。范畴越小，可用的检验箭头$g$和$h$越少，因此消去更容易。

对于群而言，答案仍然是“满射”，但证明需要一个新的思路，因为子群不必是正规子群，且$H/K$也不必是群。

::: theorem thm:cat-epi-grp (群的满同态是满射。)
在$\mathsf{Grp}$中，一个态射是满态射，当且仅当它是满射。
:::

::: proof
满射同态可以在右边消去，如$\mathsf{Set}$所示。反过来，设$f \colon G \to H$是一个同态，其像$K = f(G)$不是整个$H$。我们构造两个同态$g_1, g_2$（从$H$出发），它们在$K$上一致，但彼此不同@linderholm1970。

令$X$为$K$在$H$中的左陪集$yK$的集合，再加上一个新点$\infty$。令$\operatorname{Sym}(X)$为$X$的双射构成的群。定义$g_1 \colon H \to \operatorname{Sym}(X)$如下：$g_1(h)(yK) = hyK$，且$g_1(h)(\infty) = \infty$。这是$H$在其陪集上的作用，所以$g_1$是同态。令$\sigma \in \operatorname{Sym}(X)$交换陪集$K$和点$\infty$，并固定其他点。令$g_2(h) = \sigma \, g_1(h) \, \sigma^{-1}$。同态的共轭仍是同态。

对于$k \in K$，双射$g_1(k)$固定$K$和$\infty$，并将其他的陪集相互映射。因此它与$\sigma$和$g_2(k) = g_1(k)$可交换。故得$g_1 \circ f = g_2 \circ f$。

取$h \in H$，其中$h \notin K$。于是$hK \neq K$，所以$\sigma$固定了$hK$，并且
$$ g_2(h)(\infty) = \sigma(g_1(h)(K)) = \sigma(hK) = hK \neq \infty = g_1(h)(\infty) . $$
所以 $g_1 \neq g_2$，而 $f$不是满射。
:::

::: lean thm:cat-epi-grp
:::

## 分裂单射与分裂满射

有左逆的函数是单射，有右逆的函数是满射。这些事实的箭头形式比单同态和满同态更强。

::: definition def:cat-split (分裂单射与分裂满射)
若存在$r \colon Y \to X$使得$r \circ m = 1_X$，则态射$m \colon X \to Y$是**分裂单射**。这时$r$是$m$的*收缩*。若存在$s \colon Y \to X$使得$e \circ s = 1_Y$，则态射$e \colon X \to Y$是**分裂满射**。这时$s$是$e$的*截面*。
:::

::: lean def:cat-split
:::

分裂单射是单同态：由$m \circ g = m \circ h$，与$r$复合得到$g = h$。同样，分裂满射是满同态。在定义中，$r$是以$m$为截面的分裂满射。`fincat`中的函数`Retraction`和`Section`在 hom 集中反向寻找$r$或$s$。

::: example ex:cat-split (可分裂与不可分裂)
1. 在$\mathsf{Vect}_K$中，每个单同态和每个满同态都可分裂。单射线性映射$m \colon V \to W$有收缩：把$m(V)$的一组基扩充为$W$的一组基，并将新基向量映到$0$。
2. 在$\mathsf{Ab}$中，映射$\mathbb{Z} \to \mathbb{Z}$，$n \mapsto 2n$，是单同态，但不可分裂。若存在收缩$r$，就会得到$1 = r(2) = 2r(1)$，而$1$甚至不是偶数。
3. 在$\mathsf{Ab}$中，商映射$\mathbb{Z} \to \mathbb{Z}/2$是一个不拆分的满同态。一个截面是一个同态$\mathbb{Z}/2 \to \mathbb{Z}$，且唯一的截面是$0$。
4. 在$\mathsf{Top}$中，圆周$S^1$到闭圆盘$D^2$的包含映射是单同态，但不可分裂：不存在收缩$D^2 \to S^1$。这是布劳威尔不动点定理背后的定理，其证明需要代数拓扑。
:::

在$\mathsf{Set}$中，分裂是关于选择的一件事。

::: proposition prop:cat-split-choice (集合中的分裂)
在$\mathsf{Set}$中，每一个定义域非空的单射函数都是分裂单射。陈述“每一个满射函数都是分裂满射”等价于选择公理。
:::

::: proof
设$m \colon X \to Y$为单射，固定$x_0 \in X$。定义$r(y)$为当$y$在像集内时，满足$m(x) = y$的唯一$x$，否则为$x_0$。则$r \circ m = 1_X$。

假定选择公理（F3，@def:zfc-choice），且$e \colon X \to Y$是满射。纤维$e^{-1}(y)$构成一个非空集合族。一个选择函数选取$s(y) \in e^{-1}(y)$，然后选取$e \circ s = 1_Y$。反之，设$\mathcal{F}$是一个非空集合族。令$X = \{(A, a) : A \in \mathcal{F}, a \in A\}$，并令$e(A, a) = A$。则$e \colon X \to \mathcal{F}$是满射。一个截面$s$具有$s(A) = (A, a)$与$a \in A$，且$A \mapsto a$是一个选择函数。
:::

::: lean prop:cat-split-choice
:::

空集是单射的例外：映射 $\varnothing \to \{0\}$ 是单射的，但不存在映射 $\{0\} \to \varnothing$。

## 单同态与分裂满射合在一起

@thm:cat-epi-ring显示单射和满射并不足以构成同构。一个分裂就足够了。

::: theorem thm:cat-split-iso (既是分裂满射又是单同态的态射是同构。)
设$f \colon X \to Y$既是单同态又是分裂满射，则$f$是同构。同样，既是满同态又是分裂单同态的态射也是同构。
:::

::: proof
设$s$是一个截面，即$f \circ s = 1_Y$。于是
$$ f \circ (s \circ f) = (f \circ s) \circ f = f = f \circ 1_X . $$
由于$f$是单同态，故$s \circ f = 1_X$。所以$s$是$f$的逆。第二个命题的证明相同，只是把每个复合式的顺序反过来。
:::

::: lean thm:cat-split-iso
:::

证明的最后一句是对偶性的第一个例子，对偶性是@sec:cat-constructions的主题。

::: pitfall pit:cat-epi-not-surjective (满同态不意味着满射)
“满同态”与“满射”在$\mathsf{Set}$、$\mathsf{Grp}$、$\mathsf{Ab}$、$\mathsf{Vect}_K$和$\mathsf{Top}$中一致，在$\mathsf{Ring}$和$\mathsf{Haus}$中不一致。不要以为满同态就是满射，也不要以为既是单同态又是满同态的态射就有逆。要检查具体的范畴。
:::

::: check chk:cat-mono-epi
1. 在$12$的除子范畴中，态射$2 \to 4$是单同态吗？是满同态吗？可分裂吗？
2. 包含映射$\mathbb{Z} \to \mathbb{Z}[\tfrac12]$是$\mathsf{Ring}$的满同态吗？
3. 在$\mathsf{Set}$中，给出一个不是分裂的单射。
:::
