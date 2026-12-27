---
title: 伴随等价
---

一个范畴等价（@def:eqv-equivalence）有两个自然同构 $\eta \colon 1 \Rightarrow G \circ F$ 和 $\varepsilon \colon F \circ G \Rightarrow 1$，二者之间没有连接条件。它们具有伴随对单位和余单位的形态。本节说明，我们总可以修改 $\varepsilon$ 使得三角恒等式成立，并且每一个伴随都包含一个等价。

::: definition def:adj-adjoint-equivalence (伴随等价)
$\mathcal{C}$与$\mathcal{D}$之间的**伴随等价**是一个伴随$F \dashv G$，其中$F \colon \mathcal{C} \to \mathcal{D}$，且其单位$\eta$和余单位$\varepsilon$都是自然同构。
:::

::: lean def:adj-adjoint-equivalence
:::

伴随等价是满足三角恒等式的范畴等价。把三角恒等式取逆，得到$F(\eta_X)^{-1} \circ \varepsilon_{F(X)}^{-1} = 1$和$\eta_{G(Y)}^{-1} \circ G(\varepsilon_Y)^{-1} = 1$。它们是单位$\varepsilon^{-1} \colon 1 \Rightarrow F \circ G$和余单位$\eta^{-1} \colon G \circ F \Rightarrow 1$的三角恒等式，所以在伴随等价中$G \dashv F$也成立。

::: theorem thm:adj-adjoint-equivalence (每一个等价都是伴随等价。)
设$F \colon \mathcal{C} \to \mathcal{D}$和$G \colon \mathcal{D} \to \mathcal{C}$是范畴之间的等价，其自然同构为$\eta \colon 1 \Rightarrow G \circ F$和$\varepsilon \colon F \circ G \Rightarrow 1$。那么恰好存在一个自然变换$\varepsilon' \colon F \circ G \Rightarrow 1$，使得$\eta$和$\varepsilon'$是伴随$F \dashv G$的单位和余单位。这个$\varepsilon'$是自然同构，所以$F \dashv G$是伴随等价，$G \dashv F$也是。
:::

::: proof
函子$G$是一个等价的组成部分，其逆等价为$F$，自然同构为$\varepsilon^{-1}$和$\eta^{-1}$。因此由@thm:eqv-criterion，$G$是全忠实函子。

设$X$是$\mathcal{C}$中的一个对象。我们证明$(F(X), \eta_X)$是从$X$到$G$的普遍箭头。设$f \colon X \to G(Y)$。态射$h \colon F(X) \to Y$满足$G(h) \circ \eta_X = f$当且仅当$G(h) = f \circ \eta_X^{-1}$。由于$G$是全忠实函子，恰好有一个$h$具有这个性质。

由@thm:adj-universal-arrows，普遍箭头$\eta_X$给出$G$的左伴随，其单位为$\eta$；这个伴随的函子是唯一使$\eta$自然的函子。给定的$F$使$\eta$自然，所以左伴随是$F$。设$\varepsilon'$是这个伴随的余单位。由@thm:adj-unit-counit，余单位由双射$\varphi(h) = G(h) \circ \eta_X$确定，所以它是唯一的。因为$G$是全忠实函子，由@thm:adj-reflective，$\varepsilon'$是自然同构。由定理前的说明，$G \dashv F$。
:::

::: lean thm:adj-adjoint-equivalence
:::

特别地，$F$的逆等价既是$F$的左伴随，也是右伴随。由@thm:adj-unique可知，它在自然同构意义下是唯一的。以下是三个实例。

1. *矩阵。* 在@thm:eqv-mat-vect、$G(V) = \dim V$和$\varepsilon_V \colon K^n \to V$中，把标准基映到$V$的选定基。这里$G \circ M = 1$，并且在$\eta = 1$下三角恒等式成立。$K^n$的选定基就是标准基，所以$\varepsilon_{K^n} = 1$，这就是第一个恒等式。对于第二个恒等式，$G(\varepsilon_V)$是$\varepsilon_V$在标准基与选定基下的矩阵，它就是单位矩阵。所以这个等价本身已经是伴随等价。
2. *前序。* 在@ex:eqv-preorder中，范畴是前序，每个图都可交换，而且三角恒等式对任意选择都成立。所以前序之间的每个等价都是伴随等价，就像@sec:adj-galois中的伽罗瓦连接一样。
3. *有限集。* 设$\mathsf{FinOrd}$是$\mathsf{FinSet}$中对象为集合$\{1, \dots, n\}$的满子范畴。包含函子$I$是等价。对每个有$n$个元素的有限集$X$，选取双射$\beta_X \colon X \to \{1, \dots, n\}$，其中对$\mathsf{FinOrd}$中的$X$有$\beta_X = 1$。于是$R(X) = \{1, \dots, n\}$，其中$R(f) = \beta_Y \circ f \circ \beta_X^{-1}$，是逆等价；并且$\beta$是以恒等映射为余单位的伴随等价$R \dashv I$的单位。

## 每一个伴随都包含一个等价。

一个单位和余单位不是同构的伴随仍然包含一个等价关系。单位和余单位是同构的对象构成两个等价的范畴。

::: proposition prop:adj-fixed (伴随的固定对象) {lean="none: this library has only one step of the proof, not the equivalence of the two full subcategories"}
设$F \dashv G$是伴随，其中$F \colon \mathcal{C} \to \mathcal{D}$，单位为$\eta$，余单位为$\varepsilon$。设$\mathcal{C}_1$是$\mathcal{C}$的满子范畴，其对象$X$满足$\eta_X$是同构；设$\mathcal{D}_1$是$\mathcal{D}$的满子范畴，其对象$Y$满足$\varepsilon_Y$是同构。那么$F$把$\mathcal{C}_1$映入$\mathcal{D}_1$，$G$把$\mathcal{D}_1$映入$\mathcal{C}_1$，并且$F$和$G$的限制构成伴随等价$\mathcal{C}_1 \simeq \mathcal{D}_1$。
:::

::: proof
设 $X$属于$\mathcal{C}_1$。第一个三角恒等式表示$\varepsilon_{F(X)} \circ F(\eta_X) = 1_{F(X)}$。由于$F(\eta_X)$是同构，因此$\varepsilon_{F(X)} = F(\eta_X)^{-1}$也是同构，所以$F(X)$属于$\mathcal{D}_1$。同样地，第二个三角恒等式给出$\eta_{G(Y)} = G(\varepsilon_Y)^{-1}$对于$Y$在$\mathcal{D}_1$中的情况，因此$G(Y)$属于$\mathcal{C}_1$。$\eta$和$\varepsilon$的限制是限制函子之间的自然同构，且它们满足三角恒等式，因为这些恒等式在$\mathcal{C}$和$\mathcal{D}$中成立。因此，它们构成一个伴随等价。
:::

对于一个伽罗瓦连接，@prop:adj-galois-closure说明得更多：每个元素$f(x)$都在$\mathcal{D}_1$中，每个$g(y)$都在$\mathcal{C}_1$中。对于映射的像，$\mathcal{C}_1$是由纤维的并构成的集合，$\mathcal{D}_1$是由像的子集构成的集合，如@fig:adj-galois所示。对于代数闭域上多项式的零点集与消失理想，$\mathcal{C}_1$由多项式集合的零点集构成。希尔伯特零点定理说，$\mathcal{D}_1$由根理想构成。对于反射子范畴，$\varepsilon$处处是同构，$\mathcal{C}_1$是与$\mathcal{A}$中的对象同构的对象构成的全子范畴。对于阿贝尔化，$\mathcal{C}_1$中的对象是阿贝尔群。

## 标量的扩张与限制 {#sec:adj-link-a6 link=A6}

本节把本章与A6联系起来，本书其余部分不依赖它。设$\varphi \colon R \to S$是交换环的同态。一个$S$-模$N$通过$r n = \varphi(r) n$成为$R$-模，记作它的限制标量$\varphi^\ast N$；并且一个$S$-线性映射也是$R$-线性的。因此$\varphi^\ast$是从$S$-模到$R$-模的函子。它的左伴随是A6中的标量扩张$M \mapsto S \otimes_R M$，即@def:tnsm-extension-of-scalars。

对于一个$R$-模$M$和一个$S$-模$N$，这个双射是
$$ \operatorname{Hom}_S(S \otimes_R M, N) \to \operatorname{Hom}_R(M, \varphi^\ast N) , \qquad h \mapsto (m \mapsto h(1 \otimes m)) . $$
它的逆把$R$-线性的映射$g$送到映射$s \otimes m \mapsto s g(m)$。由@thm:tnsm-universal，这个映射存在，因为$(s, m) \mapsto s g(m)$是$R$-双线性的，并且它是$S$-线性的。这两个映射互为逆，因为纯张量$s \otimes m = s (1 \otimes m)$生成$S \otimes_R M$（@sec:tnsm-construction）。单位是$m \mapsto 1 \otimes m$，余单位$S \otimes_R N \to N$是$s \otimes n \mapsto s n$。当$R = S$且$\varphi = 1$时，余单位是@prop:tnsm-unit的同构$R \otimes_R N \cong N$。

对于$\varphi \colon \mathbb{Z} \to \mathbb{Q}$，单位$M \to \mathbb{Q} \otimes_{\mathbb{Z}} M$消去$M$的挠。一个$\mathbb{Q}$-向量空间没有挠，所以这与先反射到@sec:adj-reflective的无挠群、再作第二步（使每个非零$n \ne 0$的乘法都成为同构）是一致的。对每个$\mathbb{Q}$-向量空间$N$，余单位$\mathbb{Q} \otimes_{\mathbb{Z}} N \to N$都是同构，所以由@thm:adj-reflective，沿$\mathbb{Z} \to \mathbb{Q}$的限制标量是忠实满的。$\mathbb{Q}$-向量空间构成$\mathsf{Ab}$的反射子范畴。基变换是左伴随，所以由@thm:adj-preserves-limits，它保持余极限，如直和与余核。这给出了基变换保持余核的第二个证明（A6，@thm:tnsm-right-exact）。

::: check chk:adj-equivalence
1. 设$F \dashv G$为$f_\ast \dashv f^\ast$关于$f \colon \{1, 2, 3\} \to \{a, b, c\}$的伴随，如@fig:adj-galois所示。列出@prop:adj-fixed中$\mathcal{C}_1$和$\mathcal{D}_1$的对象。
2. 对于集合与空间之间的伴随关系$D \dashv U$，$\mathcal{C}_1$和$\mathcal{D}_1$是什么？
3. 设$X$是一个含有$2$个元素且不属于$\mathsf{FinOrd}$的集合。在上面的实例3中，有多少种$\beta_X$的选择，每种选择是否都构成伴随等价？
:::
