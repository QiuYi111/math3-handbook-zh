---
title: Yoneda嵌入
---

同态函子$\operatorname{Hom}(-, X)$每个对象对应一个，它们是同一个函子的取值。本节说明这个函子不丢失任何信息：小范畴作为满子范畴位于它的预层范畴之中，这里说的是差一个等价。对群而言，这就是凯莱定理；对偏序集而言，这就是下集嵌入。

## 嵌入

态射$h \colon X \to X'$给出自然变换$\operatorname{Hom}(-, h) \colon \operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, X')$，$g \mapsto h \circ g$。由于$\operatorname{Hom}(-, h' \circ h) = \operatorname{Hom}(-, h') \circ \operatorname{Hom}(-, h)$，且$\operatorname{Hom}(-, 1_X)$是恒等映射，这是一个函子。

::: definition def:yon-embedding (Yoneda嵌入)
设$\mathcal{C}$是小范畴。**Yoneda嵌入**是函子$\mathsf{y} \colon \mathcal{C} \to [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$，其中$\mathsf{y}(X) = \operatorname{Hom}(-, X)$，$\mathsf{y}(h) = \operatorname{Hom}(-, h)$。
:::

::: lean def:yon-embedding
:::

::: theorem thm:yon-embedding (Yoneda嵌入是全忠实的)
设$\mathcal{C}$是小范畴。函子$\mathsf{y}$是满忠实的：对所有对象$X$和$X'$，映射$h \mapsto \operatorname{Hom}(-, h)$是从$\operatorname{Hom}(X, X')$到$\operatorname{Nat}(\operatorname{Hom}(-, X), \operatorname{Hom}(-, X'))$的双射。
:::

::: proof
由@cor:yon-hom，每个自然变换$\operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, X')$都恰好是某个$h \colon X \to X'$的$\operatorname{Hom}(-, h)$。这说明该映射是满射且是单射。
:::

::: lean thm:yon-embedding
:::

所以$\mathcal{C}$等价于$[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$中由同构于某个$\operatorname{Hom}(-, X)$的预层组成的满子范畴，这些预层就是可表示预层。这由@thm:eqv-criterion得出，因为$\mathsf{y}$是满忠实的，并且每个这样的预层都同构于它的像中的某个对象。一个小范畴在等价意义下，可以看作是指向$\mathsf{Set}$的函子范畴的一个满子范畴，正如一个群可以看作是一个置换群。

@fig:yon-embedding画出了范畴$\mathsf{2}$上的$\mathsf{y}$，它只有一个态射$a \colon 0 \to 1$。$\mathsf{2}$上的预层是一个映射$F(a) \colon F(1) \to F(0)$。预层$\mathsf{y}(0)$是从$\operatorname{Hom}(1, 0) = \varnothing$到$\operatorname{Hom}(0, 0) = \{1_0\}$的映射，$\mathsf{y}(1)$是从$\{1_1\}$到$\{a\}$的映射。从$\mathsf{y}(0)$到$\mathsf{y}(1)$有一个自然变换，反过来没有，因为没有从$\{1_1\}$到$\varnothing$的映射。这些数目就是$\mathsf{2}$的各 hom 集合的大小，正如@thm:yon-embedding所说。

::: figure fig:yon-embedding {fig=f6-yon-embedding width=0.85}
范畴$\mathsf{2}$的 Yoneda 嵌入。左图：范畴$\mathsf{2}$，含$a \colon 0 \to 1$。右图：它的像。每个预层画成两个集合，上方是$F(1)$，下方是$F(0)$，映射$F(a)$向下。斜向的箭头是$\mathsf{y}(a)$，它在对象$0$处的分量是$1_0 \mapsto a$。程序列出了$\mathsf{y}(0)$与$\mathsf{y}(1)$之间双向的自然变换，以及各自到自身的自然变换，并算出$1$、$0$、$1$和$1$，即$\mathsf{2}$的各 hom 集合的大小。
:::

## 同构对象

满忠实函子会反映同构（@lem:eqv-reflect）。对于 Yoneda 嵌入，这个证明不需要任何大小条件。

::: corollary cor:yon-iso (具有同构同态函子的对象)
设$\mathcal{C}$是局部小范畴，$X$和$X'$是对象。那么$X \cong X'$当且仅当$\operatorname{Hom}(-, X) \cong \operatorname{Hom}(-, X')$。更确切地说，每个自然同构$\operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, X')$都恰好是某个同构$h \colon X \to X'$的$\operatorname{Hom}(-, h)$。
:::

::: proof
如果$h$是同构，$\operatorname{Hom}(-, h^{-1})$就是$\operatorname{Hom}(-, h)$的逆。反之，设$\alpha$是自然同构，逆为$\beta$。由@cor:yon-hom，$\alpha = \operatorname{Hom}(-, h)$且$\beta = \operatorname{Hom}(-, k)$，其中$h \colon X \to X'$和$k \colon X' \to X$。那么$\operatorname{Hom}(-, k \circ h) = \beta \circ \alpha$是恒等，即$\operatorname{Hom}(-, 1_X)$。由@cor:yon-hom中的唯一性，$k \circ h = 1_X$。同理，$h \circ k = 1_{X'}$。
:::

::: lean cor:yon-iso
:::

所以，一个对象由指向它的态射及其复合唯一确定到同构。同样，通过类似地应用@cor:yon-covariant，从它出发的态射也是如此。这就是本章开头那句话的精确形式。

## 群、偏序集和图

对于@sec:yon-cayley中的两个范畴，该定理分别给出那两个嵌入。

::: example ex:yon-embedding (群、偏序集和图的嵌入)
1. *群。* 设 $\mathcal{C} = \mathsf{B}G$。则 $\mathsf{y}(\ast)$是 $G$，其中 $G$通过乘法在右侧作用，自然变换 $\mathsf{y}(\ast) \Rightarrow \mathsf{y}(\ast)$是映射 $\sigma \colon G \to G$，满足 $\sigma(h g) = \sigma(h) g$。由 @thm:yon-embedding可知，它们是映射 $\mathsf{y}(g) = \lambda_g$，每个对应一个 $g$，且 $\mathsf{y}$保持复合，因此 $g \mapsto \lambda_g$是到这些映射的同构。这就是 @thm:yon-cayley。每个 $\lambda_g$是 $G$的一个双射，所以 $G$同构于 $S_G$的一个子群，这就是凯莱定理。
2. *偏序集。* 设 $\mathcal{C}$ 为偏序集 $P$ 的范畴。则 $\mathsf{y}(x)(y)$ 在 $y \le x$ 成立时只有一个元素，否则没有元素。因此 $\mathsf{y}(x)$ 是下闭集 $\mathord{\downarrow} x$，以预层的形式写作 @ex:yon-lemma。在两个这样的预层之间至多存在一个自然变换，且存在当且仅当第一个下闭集包含于第二个。所以 @thm:yon-embedding 表明 $x \le x'$ 当且仅当 $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$。这是 @prop:yon-down-sets。
3. *图。* 在平行对中，$\mathsf{y}(0)$是一个顶点，$\mathsf{y}(1)$是一条有两个不同端点的边。从$\mathsf{y}(0)$到$\mathsf{y}(1)$存在两个图的态射，它们将顶点映射到边的源点或目标点。它们是$\mathsf{y}(u)$和$\mathsf{y}(v)$。
:::

测验`TestEmbeddingIsFullyFaithful`计算三个有限范畴中所有对象的自然变换$\mathsf{y}(x) \Rightarrow \mathsf{y}(x')$的数量：平行对、$12$的因数以及$\mathsf{B}S_3$。每个数量等于$\operatorname{Hom}(x, x')$的大小。测验`TestCayley`检验第一部分在$S_3$中的情况：共有六个变换，$g$的变换是左乘以$g$，而$g \mapsto \lambda_g$是注入同态$S_3 \to S_6$。

## 大范畴

函子范畴$[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$要求$\mathcal{C}$是小范畴（@def:fnt-functor-category）。对于像$\mathsf{Set}$或$\mathsf{Grp}$这样的大范畴，两个预层之间的自然变换可能构成一个真类，所以预层不构成局部小范畴。Yoneda 引理不需要这个条件。它一次一对地比较$\operatorname{Nat}(\operatorname{Hom}(-, X), F)$和集合$F(X)$。所以@thm:yon-lemma的第 1 部分、@cor:yon-hom和@cor:yon-iso对每个局部小范畴都成立，下一节就是这样使用它们的。

::: check chk:yon-embedding
1. 设$\mathcal{C}$是序$0 < 1 < 2$对应的范畴$\mathsf{3}$。把预层$\mathsf{y}(1)$写成三个集合和两个映射。
2. 设 $G = \mathbb{Z}/3$。将 $\mathsf{y}(1)$表示为从 $G$到自身的映射，并验证它与每一次右乘运算相容。
3. 设$M$是幺半群。对$\mathsf{B}M$使用@thm:yon-embedding，证明$M$同构于映射$M \to M$构成的幺半群，乘法为复合。这些映射必须是双射吗？
:::
