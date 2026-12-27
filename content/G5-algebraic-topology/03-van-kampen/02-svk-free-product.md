---
title: 自由积
---

自由群$F(S)$由$S$中每个字母对应一个$\mathbb{Z}$的副本构成，各副本之间无任何关系。自由积则对任意群取代这些$\mathbb{Z}$的副本实现相同构造。本节通过约化词来构建它，如同A3构建$F(S)$一样，证明其泛性质，然后添加关系得到拼合积。

## 约化词

设$(G_\alpha)_{\alpha \in A}$为一组群。一个“词”是有限序列$(g_1, \dots, g_m)$,$m \ge 0$，其中每个字母$g_i$属于其中一个群，比如$g_i \in G_{\alpha_i}$。空词，即$m = 0$，记作$()$。一个“基本约简”对一个词进行以下两种操作之一：删除某个字母，若该字母为其所在群的单位元；或把两个相邻的同群字母$g_i, g_{i+1}$替换为一个字母$g_i g_{i+1}$。当无法再进行基本约简时，称该词为“约简词”。因此，$(g_1, \dots, g_m)$是约简词，当且仅当没有$g_i$是单位元，且相邻字母属于不同的群。

::: definition def:svk-free-product (自由积)
设$(G_\alpha)_{\alpha \in A}$为一族群，其中$G_\alpha$两两不相交。**自由积**$\mathop{\ast}_{\alpha} G_\alpha$是所有约化词组成的集合，乘法定义为$u \cdot v = \operatorname{red}(u v)$，即把两个词接起来$u v$后再约化。两个群的自由积记作$G \ast H$。
:::

这个定义需要两个事实：每个词的约化形式唯一，因此$\operatorname{red}$有定义；乘法满足群的公理。证明与A3对$F(S)$（@thm:pres-reduced-unique）给出的证明相同，只是把字母$s^{\pm 1}$换成了$g \in G_\alpha$。

::: proposition prop:svk-reduced-words (自由积是一个群)
每个词的约化形式唯一。自由积$\mathop{\ast}_{\alpha} G_\alpha$是一个群，单位元是$()$，逆元为$(g_1, \dots, g_m)^{-1} = (g_m^{-1}, \dots, g_1^{-1})$。对每个$\alpha$，映射$\iota_\alpha \colon G_\alpha \to \mathop{\ast}_{\beta} G_\beta$由$\iota_\alpha(g) = (g)$（当$g \neq 1$）和$\iota_\alpha(1) = ()$（其余情形）给出，是一个单射同态。
:::

::: proof
设$W$为所有约化词组成的集合。取定$\alpha$。每个$w \in W$可写成$(x, w')$：若$w$的首字母属于$G_\alpha$，则取$x$为该首字母，否则取$x = 1 \in G_\alpha$；$w'$是$w$的其余部分。于是$w'$不以$G_\alpha$中的字母开头。对$g \in G_\alpha$，定义$L_g \colon W \to W$为$L_g(x, w') = (g x, w')$，其中当$g x = 1$时把$g x$删去。结果是约化词，因为$w'$是约化词，且不以$G_\alpha$中的字母开头。对$g, h \in G_\alpha$，
$$ L_g L_h (x, w') = L_g (h x, w') = (g h x, w') = L_{g h}(x, w') , $$
并且$L_1 = \mathrm{id}$。因此每个$L_g$都是双射，其逆为$L_{g^{-1}}$。

对于一个词 $w = (g_1, \dots, g_m)$，置入 $L_w = L_{g_1} \circ \dots \circ L_{g_m}$。$w$的一个初等约化不会改变 $L_w$，因为 $L_1 = \mathrm{id}$ 和 $L_g L_h = L_{g h}$。所以 $L_w = L_r$ 对于每个约化形式 $r$ 的 $w$ 成立。对于一个约化词 $r = (g_1, \dots, g_m)$，有 $L_r(()) = r$。确实，$L_{g_m}(()) = (g_m)$，若 $L_{g_{k+1}} \circ \dots \circ L_{g_m}(()) = (g_{k+1}, \dots, g_m)$，则该词属于除 $g_k$ 外的某个群，因此 $L_{g_k}$ 将 $g_k$ 置于前面。故每个约化形式 $r$ 的 $w$ 等于 $L_w(())$，且只有一个。

对约化词$u, v, w$，$(u \cdot v) \cdot w$和$u \cdot (v \cdot w)$都是词$u v w$的约化形式，因此相等。空词是单位元。（从中间向两边约化可知）词$(g_1, \dots, g_m, g_m^{-1}, \dots, g_1^{-1})$约化为$()$。最后，$\iota_\alpha(g) \cdot \iota_\alpha(h) = \operatorname{red}((g, h)) = \iota_\alpha(g h)$，并且仅当$g = 1$时$\iota_\alpha(g) = ()$。
:::

我们将$G_\alpha$与其在$\iota_\alpha$作用下的像进行识别。那么简化字词$(g_1, \dots, g_m)$就是乘积$g_1 g_2 \cdots g_m$。因此，自由积由$G_\alpha$的并集生成。除$1$外，每个元素都以唯一方式表示为乘积$g_1 \cdots g_m$，其中每个$g_i \neq 1$来自不同群的相邻因子。这就是该元素的*标准形式*。

对循环群的自由积，只需从头到尾扫一遍词就能得到标准形，做法与A3中求自由群的约化词相同（@alg:pres-reduce）。设$s_j$生成一个阶为$n_j$的循环群，若该群无限则$n_j = 0$。一个*音节*是幂$s_j^e$，满足$s_j^e \neq 1$；当$n_j > 0$时，要求$0 < e < n_j$。

::: algorithm alg:svk-reduce (循环群的自由积中的标准形)
1. 输入：由字母$s_j$和$s_j^{-1}$组成的词，以及阶数$n_j$
2. 从一个空的音节栈开始
3. 对每个字母$s_j^{\pm 1}$：若栈顶音节是幂$s_j^e$，就把指数$e$换成$e \pm 1$，当$n_j > 0$时对$n_j$取模；若新指数模$n_j$为$0$，就删去该音节
4. 否则把音节$s_j^{\pm 1}$压入栈，当$n_j > 0$时把它写成$0 < e < n_j$，若$n_j = 1$则跳过该字母
5. 返回栈，从栈底读到栈顶
:::

每一步都保持“栈后接未读字母”所表示的元素不变，且栈始终是约化词。结束时栈是输入元素的约化词，由@prop:svk-reduced-words它是标准形。当所有$n_j$都等于$0$时，它就是自由群的约化词。`examples/G5/freegroup/freegroup.go`中的函数`NormalForm`实现该算法，`Reduce`是自由群的情形。测试检查@chk:svk-free-product的第1部分以及$\mathbb{Z}/2 \ast \mathbb{Z}/2$中的关系$(s t s)^2 = 1$。

::: theorem thm:svk-free-product-universal (泛性质)
设$H$是一个群，对每个$\alpha$，设$\varphi_\alpha \colon G_\alpha \to H$是一个同态。对每个$\alpha$，存在唯一的同态$\varphi \colon \mathop{\ast}_{\alpha} G_\alpha \to H$，满足$\varphi \circ \iota_\alpha = \varphi_\alpha$。
:::

该同态必为$\varphi(g_1 \cdots g_m) = \varphi_{\alpha_1}(g_1) \cdots \varphi_{\alpha_m}(g_m)$，因为$G_\alpha$生成自由积。证明这个公式给出同态，见@exr:svk-universal-proof。所以自由积是群范畴中$G_\alpha$的上积，这与F6通过表示得到的结果一致。

自由积的表示可由各因子的表示得到。设$G_\alpha = \langle S_\alpha \mid R_\alpha \rangle$，其中各$S_\alpha$两两不相交。则
$$ \mathop{\ast}_{\alpha} G_\alpha \cong \Bigl\langle \bigsqcup_\alpha S_\alpha \Bigm| \bigsqcup_\alpha R_\alpha \Bigr\rangle . $$
这两个群具有相同的泛性质。由von Dyck定理（@thm:pres-dyck），从右边到$H$的同态就是一组映射$S_\alpha \to H$，其延拓把$R_\alpha$消去，也就是一组同态$G_\alpha \to H$。这两个性质给出的两个群之间的同态都固定生成元，因此它们的复合是恒等映射。

## 例

::: example ex:svk-free-group (作为自由积的自由群)
由上面的表示得$\mathbb{Z} \ast \mathbb{Z} = \langle a \mid \varnothing \rangle \ast \langle b \mid \varnothing \rangle \cong \langle a, b \mid \varnothing \rangle = F_2$。同样，以集合$J$为指标集的$\mathbb{Z}$的副本的自由积是自由群$F(J)$。在$F_2$的标准形中，每个因子$g_i$是幂$a^k$或$b^k$，其中$k \neq 0$，各因子交替出现。所以$a^2 b^{-1} a^5$是含三个因子的标准形。
:::

::: example ex:svk-infinite-dihedral (两个2阶群)
设$G = \mathbb{Z}/2 \ast \mathbb{Z}/2 = \langle s, t \mid s^2, t^2 \rangle$。约化词中$s$和$t$交替出现：$1, s, t, s t, t s, s t s, t s t, \dots$，所以$G$是无限群，尽管它由两个2阶元（阶为$2$）生成。令$c = t s$。则$c^{-1} = s t$，$s = c^{-1} t$，所以每个元素都是$c^k$或$c^k t$，其中$k \in \mathbb{Z}$。

设$\sigma$和$\tau$是直线$\mathbb{R}$上的反射，分别为$\sigma(x) = -x$和$\tau(x) = 1 - x$。两者阶都是$2$，所以由泛性质得到从$G$到$\mathbb{R}$的等距变换群的同态$\varphi$，满足$\varphi(s) = \sigma$和$\varphi(t) = \tau$。则$\varphi(c) = \tau \sigma$是平移$x \mapsto x + 1$。因此$\varphi(c^k)$是$x \mapsto x + k$，$\varphi(c^k t)$是$x \mapsto k + 1 - x$。这些映射两两不同，所以$\varphi$是单射。它的像是所有映射$x \mapsto \pm x + k$（其中$k \in \mathbb{Z}$）组成的群，即直线上整数点的对称群。这就是*无限二面体群*$D_\infty$。@exr:svk-dihedral-index-two在其中找到一个指数为$2$的子群。
:::

::: example ex:svk-modular (模群：定义)
设$\mathrm{PSL}(2, \mathbb{Z})$为所有行列式为$1$的整数$2 \times 2$矩阵所成的群，其中每个矩阵$M$与$-M$视为同一个元素。下面这些矩阵的类
$$ S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad U = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix} $$
有阶为$2$和$3$的生成元，因为$S^2 = -I$和$U^3 = -I$。我们不加证明地陈述：把生成元分别映到$S$和$U$的类的同态$\mathbb{Z}/2 \ast \mathbb{Z}/3 \to \mathrm{PSL}(2, \mathbb{Z})$是同构[@serre1980，第一章，第4节]。
:::

## 融合积

自由积在因子之间不添加任何关系。当两个群$G_1$和$G_2$都同态于同一个群$H$时，我们可以要求$H$中每个元素的两个像相等。

::: definition def:svk-amalgam (融合积)
设$i_1 \colon H \to G_1$和$i_2 \colon H \to G_2$是同态。设$N$是$G_1 \ast G_2$中元素$i_1(h)\, i_2(h)^{-1}$（其中$h \in H$）的正规闭包。$G_1$与$G_2$在$H$上的**融合自由积**为
$$ G_1 \ast_H G_2 = (G_1 \ast G_2) / N . $$
:::

记号隐藏了映射$i_1$和$i_2$，但群依赖于它们。当$H = 1$时，群$N$是平凡的，且$G_1 \ast_H G_2 = G_1 \ast G_2$。这个群有自己的万有性质。设$\varphi_1 \colon G_1 \to G$和$\varphi_2 \colon G_2 \to G$是同态，满足$\varphi_1 i_1 = \varphi_2 i_2$。由@thm:svk-free-product-universal可知，它们给出一个同态$G_1 \ast G_2 \to G$，它消去了每个$i_1(h) i_2(h)^{-1}$，因此也消去了$N$。由@prop:hom-universal可知，它以唯一的方式过渡到商群。所以$G_1 \ast_H G_2$是$i_1$和$i_2$在群范畴中的推出（pushout），其含义见 F6。

::: proposition prop:svk-amalgam-presentation (一个融合积的表示) {lean="none: this library has not stated it yet"}
设$G_1 = \langle S_1 \mid R_1 \rangle$和$G_2 = \langle S_2 \mid R_2 \rangle$，其中$S_1 \cap S_2 = \varnothing$，并设$H$由集合$T$生成。对每个$t \in T$，设$u_t$是$S_1$中的词，表示$i_1(t)$，而$v_t$是$S_2$中的词，表示$i_2(t)$。则
$$ G_1 \ast_H G_2 \cong \langle S_1 \sqcup S_2 \mid R_1 \sqcup R_2 \sqcup \{ u_t v_t^{-1} : t \in T \} \rangle . $$
:::

::: proof
记$d(h) = i_1(h)\, i_2(h)^{-1}$。对$h, k \in H$，
$$ d(h k) = i_1(h)\, d(k)\, i_1(h)^{-1} \cdot d(h), \qquad d(h^{-1}) = i_1(h)^{-1}\, d(h)^{-1}\, i_1(h) . $$
所以每个包含$d(t)$（对$t \in T$）的正规子群都包含$d(h)$（对每个$h \in H$），而$N$是元素$d(t)$、$t \in T$的正规闭包。在上面$G_1 \ast G_2$的表示中，$d(t)$是词$u_t v_t^{-1}$的类。把$\langle S \mid R \rangle$对集合$Q$中词的类的正规闭包取商，得到$\langle S \mid R \cup Q \rangle$；这是对$F(S)$应用第三同构定理的结果。
:::

::: example ex:svk-amalgam-23 (群$\langle x, y \mid x^2 = y^3 \rangle$：)
设$H = G_1 = G_2 = \mathbb{Z}$，其中$i_1(n) = 2n$和$i_2(n) = 3n$。记$G_1 = \langle x \mid \varnothing \rangle$和$G_2 = \langle y \mid \varnothing \rangle$。则@prop:svk-amalgam-presentation给出
$$ \mathbb{Z} \ast_{\mathbb{Z}} \mathbb{Z} \cong \langle x, y \mid x^2 y^{-3} \rangle . $$
在这个群中，$x^2 = y^3$与$x$可交换，也与$y$可交换，所以它位于中心。加入关系式$x^2$。商群是$\langle x, y \mid x^2 y^{-3}, x^2 \rangle = \langle x, y \mid x^2, y^3 \rangle = \mathbb{Z}/2 \ast \mathbb{Z}/3$。因此这个群满射到$\mathbb{Z}/2 \ast \mathbb{Z}/3$，再通过$x \mapsto (1\,2)$和$y \mapsto (1\,2\,3)$满射到对称群$S_3$。特别地，它不是阿贝尔群。第3.6节把它作为三叶结的群来讨论。
:::

同样地，有$\mathrm{SL}(2, \mathbb{Z}) \cong \mathbb{Z}/4 \ast_{\mathbb{Z}/2} \mathbb{Z}/6$，其中$\mathbb{Z}/2$映到循环群的子群$\{ \pm I \}$；这些循环群分别由$S$和$U$生成，阶数分别为$4$和$6$，都在$\mathrm{SL}(2, \mathbb{Z})$中。我们不加证明地陈述这一点[@serre1980，第一章，第4节]。

::: check chk:svk-free-product
1. 写出乘积$(x y)(y x)(x y^2)$在$\mathbb{Z}/2 \ast \mathbb{Z}/3 = \langle x \rangle \ast \langle y \rangle$中的标准形。
2. 在@ex:svk-infinite-dihedral的$D_\infty$中，求等距映射$\varphi(s t s)$，并验证$(s t s)^2 = 1$。
3. 设$i_1 \colon H \to G_1$是同构。证明$G_1 \ast_H G_2 \cong G_2$。
:::
