---
title: 模层
---

## 结构层上的模

::: definition def:qcoh-module (模层)
设 $X$ 是环化空间。 $X$ 上的**模层**，即 $\mathcal{O}_X$-*模*，指一个阿贝尔群层 $\mathcal{F}$，并且对每个开集 $U$， $\mathcal{F}(U)$ 上有一个 $\mathcal{O}_X(U)$-模结构，使得
$$ (as)|_V = a|_V \, s|_V \qquad \text{for } V \subseteq U,\ a \in \mathcal{O}_X(U),\ s \in \mathcal{F}(U) . $$
$\mathcal{O}_X$-模的*态射*$\varphi : \mathcal{F} \to \mathcal{G}$是指层的态射，使得每个$\varphi_U$都是$\mathcal{O}_X(U)$线性的。$\mathcal{F}$的一个$\mathcal{O}_X$-*子模*是指子层$\mathcal{F}'$，使得每个$\mathcal{F}'(U)$都是$\mathcal{F}(U)$的子模。
:::

::: lean def:qcoh-module
:::

结构层$\mathcal{O}_X$是一个$\mathcal{O}_X$-模。茎$\mathcal{F}_x$是$\mathcal{O}_{X, x}$上的模，由$a_x s_x = (as)_x$给出。我们用$\mathcal{F}|_U$表示限制到开集$U$上的层，它是$\mathcal{O}_U = \mathcal{O}_X|_U$上的模。

哪些阿贝尔群层上的构造会给出$\mathcal{O}_X$-模？态射$\varphi$的核$U \mapsto \ker \varphi_U$是一个子模。对于余核和像，我们需要预层$\mathcal{P}$（它是$\mathcal{O}_X$-模的预层）的层化。层化后的层在$U$上的截面是一族芽$(p_x)_{x \in U}$，它们局部来自$\mathcal{P}$的截面（@thm:shv-sheafification）。如果$a \in \mathcal{O}_X(U)$，那么$(a_x p_x)_x$仍然是这样的族。因此层化是一个$\mathcal{O}_X$-模，并且从$\mathcal{P}$到任意$\mathcal{O}_X$-模的态射都通过它也由线性映射给出。

::: proposition prop:qcoh-abelian (核、余核、正合列)
设$X$为环层空间。层$\mathcal{O}_X$-模的态射的核、像和余核，如果按阿贝尔群层来取，都是$\mathcal{O}_X$-模。$\mathcal{O}_X$-模构成一个阿贝尔范畴。一个$\mathcal{O}_X$-模的序列正合，当且仅当它在所有点处的茎序列正合。
:::

::: proof
我们已经看到了第一个结论。核与余核的泛性质对线性映射成立，因为它们给出的映射是线性的。如果阿贝尔群层的态射是同构，则其逆也是线性的。因此，阿贝尔范畴的公理可由阿贝尔群层的公理推出，茎上的检验也一样（@thm:shv-abelian）。
:::

::: lean prop:qcoh-abelian
:::

*直和*$\bigoplus_i \mathcal{F}_i$是$U \mapsto \bigoplus_i \mathcal{F}_i(U)$的层化。对于有限个被加项，这个预层本身已经是层。它的茎是各茎的直和，并且从它出发的态射就是一族态射$\mathcal{F}_i \to \mathcal{G}$。

一个截面$s \in \Gamma(X, \mathcal{F})$等同于一个态射$\mathcal{O}_X \to \mathcal{F}$，依据$a \mapsto as$。因此，一个截面族$(s_i)_{i \in I}$等同于从$\mathcal{O}_X^{(I)}$出发的态射，即$\mathcal{O}_X$的多个副本的直和。若此态射是满射，即$s_i$的局部解析生成每个茎$\mathcal{F}_x$，则称这些截面生成$\mathcal{F}$。

## 张量积与内同态层

::: definition def:qcoh-tensor (张量积与内同态层) {lean="none: the definition is left to a later pass, with the results that use it"}
设$\mathcal{F}$和$\mathcal{G}$是$\mathcal{O}_X$-模。

1. **模层的张量积**$\mathcal{F} \otimes_{\mathcal{O}_X} \mathcal{G}$是预层$U \mapsto \mathcal{F}(U) \otimes_{\mathcal{O}_X(U)} \mathcal{G}(U)$的层化。
2. **内同态层**$\mathcal{H}om_{\mathcal{O}_X}(\mathcal{F}, \mathcal{G})$在$U$上的截面是$\mathcal{O}_U$-模的态射$\mathcal{F}|_U \to \mathcal{G}|_U$，并带有通常的限制映射。
:::

第二条规则本身已经是层，因为态射可以粘合（@lem:lrs-glue-maps）。它不等于$U \mapsto \operatorname{Hom}(\mathcal{F}(U), \mathcal{G}(U))$：因为一个线性映射$\mathcal{F}(U) \to \mathcal{G}(U)$对更小的开集没有任何信息，所以这条规则没有限制映射。

第一条规则需要层化。在@sec:qcoh-proj中，我们会遇到$\mathbb{P}^1$上的两个层，其中一个只有截面$0$，但张量积是$\mathcal{O}$（@ex:qcoh-minus-one）。它们的茎与预期一致：
$$ (\mathcal{F} \otimes_{\mathcal{O}_X} \mathcal{G})_x \cong \mathcal{F}_x \otimes_{\mathcal{O}_{X,x}} \mathcal{G}_x . $$ {#eq:qcoh-tensor-stalk}
事实上，层化不改变茎。$s_x \otimes t_x \mapsto (s \otimes t)_x$给出从右到左的映射，预层给出从左到右的映射。它们互为逆映射。泛性质就是模的泛性质：一个态射$\mathcal{F} \otimes \mathcal{G} \to \mathcal{H}$等同于一族与限制映射相容的双线性映射$\mathcal{F}(U) \times \mathcal{G}(U) \to \mathcal{H}(U)$。限制到开集与这两种构造都相容。

## 局部自由层

::: definition def:qcoh-locally-free (局部自由层) {lean="none: the definition is left to a later pass, with the results that use it"}
一个$\mathcal{O}_X$-模是*自由的*，如果它同构于$\mathcal{O}_X^{(I)}$，其中$I$是一个集合。它是一个**局部自由层**，如果$X$有一个由集合$U$构成的开覆盖，使得每个$\mathcal{F}|_U$都是自由的。它是一个*秩为$r$的局部自由层*，如果每个$\mathcal{F}|_U$在某个开覆盖的集合$U$下同构于$\mathcal{O}_U^r$。
:::

射影空间上的层$\mathcal{O}(d)$是秩为$1$的局部自由层（@sec:qcoh-proj）。关于A7的局部自由模，见@prop:qcoh-free-modules。

## 基变换

设$f : X \to Y$是环化空间之间的态射，其对应的环同态为$f^\flat : \mathcal{O}_Y \to f_\ast \mathcal{O}_X$。若$\mathcal{F}$是$\mathcal{O}_X$-模，则直像$f_\ast \mathcal{F}$是$\mathcal{O}_Y$-模：函数$b \in \mathcal{O}_Y(V)$通过$f^\flat(b)$作用于$\mathcal{F}(f^{-1}(V))$。

反方向地，一个$\mathcal{O}_Y$-模的逆像$f^{-1}\mathcal{G}$只是一个$f^{-1}\mathcal{O}_Y$上的模。属于$f^\flat$的同态$f^{-1}\mathcal{O}_Y \to \mathcal{O}_X$让我们可以扩张标量。

::: definition def:qcoh-pullback (拉回)
模层$\mathcal{G}$（位于$Y$上）在$f : X \to Y$下的**拉回**，是$\mathcal{O}_X$-模$f^\ast \mathcal{G} = \mathcal{O}_X \otimes_{f^{-1}\mathcal{O}_Y} f^{-1}\mathcal{G}$。
:::

::: lean def:qcoh-pullback
:::

由@eq:lrs-pullback-stalk和@eq:qcoh-tensor-stalk，它的茎为
$$ (f^\ast \mathcal{G})_x = \mathcal{O}_{X, x} \otimes_{\mathcal{O}_{Y, f(x)}} \mathcal{G}_{f(x)} . $$ {#eq:qcoh-pullback-stalk}
对于开集$U$的包含映射，拉回就是限制$\mathcal{G}|_U$。$\mathcal{G}$在$V$上的截面$t$给出$f^\ast \mathcal{G}$在$f^{-1}(V)$上的截面$f^\ast t = 1 \otimes t$。

::: proposition prop:qcoh-adjunction (拉回与直接像)
设$f : X \to Y$为环化空间之间的态射，$\mathcal{F}$为$\mathcal{O}_X$-模，$\mathcal{G}$为$\mathcal{O}_Y$-模。存在一个在$\mathcal{F}$和$\mathcal{G}$上自然的双射，
$$ \operatorname{Hom}_{\mathcal{O}_X}(f^\ast \mathcal{G}, \mathcal{F}) \cong \operatorname{Hom}_{\mathcal{O}_Y}(\mathcal{G}, f_\ast \mathcal{F}) . $$ {#eq:qcoh-adjunction}
它把$\varphi$映到态射$t \mapsto \varphi(f^\ast t)$。
:::

::: proof
对阿贝尔群层，@thm:shv-image-adjunction给出态射$\psi : \mathcal{G} \to f_\ast \mathcal{F}$与态射$\varphi_0 : f^{-1}\mathcal{G} \to \mathcal{F}$之间的自然双射。在芽上它是$x \in X$处的$\varphi_0(t_{f(x)}) = \psi(t)_x$。现在，$\psi$是$\mathcal{O}_Y$-线性的，当且仅当对所有截面$b, t$都有$\psi(bt) = f^\flat(b)\psi(t)$。$\mathcal{F}$的两个截面若芽相等则相等。所以这也就是说对所有$x$都有$\varphi_0(b_{f(x)} t_{f(x)}) = f^\flat(b)_x\, \varphi_0(t_{f(x)})$，即$\varphi_0$在$f^{-1}\mathcal{O}_Y$上是线性的。由张量积的泛性质，这样的$\varphi_0$与$\mathcal{O}_X$-线性映射$\varphi : f^\ast\mathcal{G} \to \mathcal{F}$是一回事，其中$\varphi(a \otimes t) = a\varphi_0(t)$。
:::

::: lean prop:qcoh-adjunction
:::

::: proposition prop:qcoh-pullback-rules (拉回的法则)
设$f : X \to Y$是环化空间之间的态射。

1. $f^\ast \mathcal{O}_Y = \mathcal{O}_X$。函子$f^\ast$保持余核与直和。
2. $f^\ast(\mathcal{G} \otimes \mathcal{G}') \cong f^\ast\mathcal{G} \otimes f^\ast\mathcal{G}'$，且对$g : Y \to Z$有$(g \circ f)^\ast \cong f^\ast g^\ast$。
3. 如果$\mathcal{G}$是秩为$r$的局部自由模，那么$f^\ast\mathcal{G}$也是。
:::

::: proof
1. 第一个结论是$\mathcal{O}_X \otimes_{f^{-1}\mathcal{O}_Y} f^{-1}\mathcal{O}_Y = \mathcal{O}_X$。由@eq:qcoh-adjunction，从$f^\ast \mathcal{G}$出发的态射就是从$\mathcal{G}$出发的态射，而余核和直和的泛性质考查的正是从它们出发的态射。
2. 双线性映射$(t, t') \mapsto f^\ast t \otimes f^\ast t'$给出一个态射$\mathcal{G} \otimes \mathcal{G}' \to f_\ast(f^\ast\mathcal{G} \otimes f^\ast\mathcal{G}')$，从而给出一个从$f^\ast(\mathcal{G} \otimes \mathcal{G}')$出发的态射。在茎上，它是同构$B \otimes_A (M \otimes_A M') \cong (B \otimes_A M) \otimes_B (B \otimes_A M')$。对于第二个结论，$(g \circ f)_\ast = g_\ast f_\ast$，而伴随函子在同构意义下唯一（@thm:adj-unique）。
3. 若$\mathcal{G}|_V \cong \mathcal{O}_V^r$，则由第1部分可知，拉回在$f^{-1}(V)$上是$\mathcal{O}^r$。
:::

::: lean prop:qcoh-pullback-rules
:::

拉回不保持核，因为模的张量积不保持核。直像保持核，但不保持余核（@prop:lrs-exact，@ex:lrs-not-exact）。

::: check chk:qcoh-modules
1. 设$s$是$\mathcal{O}_X$-模$\mathcal{F}$的截面。证明：当$X$为整环、$\mathcal{F} = \mathcal{O}_X$且$s \ne 0$时，态射$\mathcal{O}_X \to \mathcal{F}$，$a \mapsto as$，是单射。
2. 设$X$是只有一个点、环为$A$的空间。什么是$\mathcal{O}_X$-模？$\otimes$和$\mathcal{H}om$是什么？
3. 设$\mathcal{F}$是秩为$r$的局部自由模，$\mathcal{G}$是秩为$s$的局部自由模。证明$\mathcal{F} \otimes \mathcal{G}$和$\mathcal{H}om(\mathcal{F}, \mathcal{G})$是局部自由模，并求出它们的秩。
4. 设$i : \{\mathfrak{p}\} \to \operatorname{Spec}\mathbb{Z}$是点$(5)$的包含映射，视为从$\operatorname{Spec}\mathbb{F}_5$出发的态射。计算$\mathbb{Z}$-线性映射$5 : \mathcal{O} \to \mathcal{O}$的$i^\ast$。$i^\ast$是否正合？
:::
