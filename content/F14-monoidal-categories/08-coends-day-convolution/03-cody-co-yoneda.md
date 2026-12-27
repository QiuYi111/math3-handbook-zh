---
title: 余Yoneda引理
---

哪些函子容易粘合？正如你在@sec:cody-opening中所见，每个类$X \times_G G$都包含一对$(x, 1)$。同态函子在每个范畴上都具有这一性质。

## 一个箭头

设$\mathcal{C}$是有两个对象$0$和$1$、除恒等态射外还有一个态射$f \colon 0 \to 1$的范畴。函子$F \colon \mathcal{C} \to \mathsf{Set}$是集合之间的映射。取$F(0) = \{p, q, r\}$和$F(1) = \{s, t\}$，满足$f p = f q = s$和$f r = t$。我们把预层$W = \mathcal{C}(-, 1)$与$F$粘合。它有集合$W(0) = \{f\}$和$W(1) = \{1\}$，所以有五个对：$(f, p)$、$(f, q)$、$(f, r)$、$(1, s)$和$(1, t)$。由于$f = 1 f$，规则@eq:cody-functor-gluing给出$(f, x) = (1 f, x) \sim (1, f x)$。所以$(f, p) \sim (1, s)$、$(f, q) \sim (1, s)$、$(f, r) \sim (1, t)$。剩下两个类，每个类恰含一个带恒等态射的对（@fig:cody-co-yoneda）。商是集合$F(1)$。

::: figure fig:cody-co-yoneda {fig=f14-cody-co-yoneda width=0.85}
有单个箭头$f$的范畴的$\mathcal{C}(x, 1) \times F(x)$的余端。上行是$0$处的对，下行是$1$处的对。每个箭头把$f$作用于第二项。带阴影的类恰含一个带恒等态射的对。
:::

## 引理

对于集合$S$和$\mathcal{E}$中的对象$E$，设$S \cdot E$是$E$的若干个副本的余积，每个$s \in S$对应一个副本（若存在）。态射$S \cdot E \to Z$是一族态射$v_s \colon E \to Z$，所以
$$ \mathcal{E}(S \cdot E, Z) \cong \mathsf{Set}(S, \mathcal{E}(E, Z)) . $$ {#eq:cody-copower}
对于$\mathcal{E} = \mathsf{Set}$，$S \cdot E$是$S \times E$。

::: theorem thm:cody-co-yoneda (余Yoneda引理)
设$\mathcal{C}$是一个局部小范畴，$a$是$\mathcal{C}$中的一个对象。

1. 设$F \colon \mathcal{C} \to \mathsf{Set}$是函子。映射$\mathcal{C}(x, a) \times F(x) \to F(a)$、$(h, s) \mapsto h s$构成一个万有余楔。所以
$$ F(a) \cong \int^x \mathcal{C}(x, a) \times F(x) . $$ {#eq:cody-co-yoneda}
2. 更一般地，设$F \colon \mathcal{C} \to \mathcal{E}$是函子，且余积$\mathcal{C}(x, a) \cdot F(y)$都存在。那么$F(a) \cong \int^x \mathcal{C}(x, a) \cdot F(x)$，其中$h \colon x \to a$的分量是$F(h) \colon F(x) \to F(a)$。
3. 对于$F \colon \mathcal{C} \to \mathsf{Set}$，映射$F(a) \to \mathsf{Set}(\mathcal{C}(a, x), F(x))$、$s \mapsto (h \mapsto h s)$构成一个万有楔。所以
$$ F(a) \cong \int_x \mathsf{Set}(\mathcal{C}(a, x), F(x)) . $$ {#eq:cody-yoneda-end}

所有这些同构在$a$和$F$中都是自然的。
:::

第一部分是**余Yoneda引理**。第三部分是写成端的Yoneda引理。

::: proof
*第二部分.* 从$\mathcal{C}(-, a) \cdot F$到$Z$的余楔是一组态射$v_{x, h} \colon F(x) \to Z$，对每一个$h \colon x \to a$对应一个。$g \colon x \to x'$和$h \colon x' \to a$的余楔条件是
$$ v_{x, h \circ g} = v_{x', h} \circ F(g) . $$ {#eq:cody-co-yoneda-cowedge}
族$v_{x, h} = F(h)$满足它。现在设$v$是任意余楔。我们需要恰好一个$u \colon F(a) \to Z$，使对所有$h$都有$u \circ F(h) = v_{x, h}$。对于$h = 1_a$，这表示$u = v_{a, 1}$，所以至多有一个$u$。而$u = v_{a, 1}$成立：在@eq:cody-co-yoneda-cowedge中把$x' = a$代入$h$，对每个$g \colon x \to a$都得到$v_{x, g} = v_{a, 1} \circ F(g)$。

*第一部分*是$\mathcal{E} = \mathsf{Set}$的第二部分。

*第三部分.* 集合$\mathsf{Set}(\mathcal{C}(a, x), F(x))$是函子$\mathcal{C}(a, -)$和$F$的@prop:kan-end-nat中的同态集。那里给出的证明只要自然变换构成集合就有效。由Yoneda引理（@thm:yon-lemma），它们构成集合，而$s \mapsto (h \mapsto h s)$是从$F(a)$到这些自然变换的双射。

自然性由$k (h s) = (k h) s$对$k \colon a \to a'$得出，且由$\theta(h s) = h \, \theta(s)$对$\theta \colon F \Rightarrow F'$得出。
:::

在群中，$\mathcal{C} = \mathsf{B}G$，第一部分说$G \times_G Y \cong Y$。对于预层$W$，关于$\mathcal{C}^{\mathrm{op}}$的引理读作
$$ W(a) \cong \int^x W(x) \times \mathcal{C}(a, x) . $$ {#eq:cody-co-yoneda-presheaf}
所以每个预层都由可表预层粘合而成，正如@thm:kan-density所示。

## 演算的规则

假设所有端和余端都存在。

1. *Hom.* $\mathcal{E}(X, \int_c T) \cong \int_c \mathcal{E}(X, T)$ 与 $\mathcal{E}(\int^c T, X) \cong \int_c \mathcal{E}(T, X)$（@prop:cody-hom）。
2. 顺序。两个端点可以互换，两个余端点也可以互换（@thm:cody-fubini）。
3. *余极限。* 保持余极限的函子也保持余端（@prop:cody-existence）。因此$S \times -$和$S \cdot -$都满足。第二个是恒等函子的余积，且余极限可交换（@cor:lim-commute）。
4. *Yoneda。* 积分号下的 hom 函子可以去掉（@thm:cody-co-yoneda）。
5. *自然性。* 如果$T \cong T'$作为函子成立，则它们在该同构意义下具有相同的楔，因而也有同构的端和余端。
6. *测试对象。* 如果$\mathcal{E}(A, Z) \cong \mathcal{E}(B, Z)$关于$Z$自然成立，则$A \cong B$（@cor:yon-iso对$\mathcal{E}^{\mathrm{op}}$成立）。

::: proposition prop:cody-kan (左 Kan 扩张作为余端)
设$K \colon \mathcal{C} \to \mathcal{D}$和$F \colon \mathcal{C} \to \mathcal{E}$是函子，其中$\mathcal{C}$是小范畴，$\mathcal{D}$是局部小范畴，$\mathcal{E}$是局部小且余完备的范畴。则$L(d) = \int^c \mathcal{D}(K(c), d) \cdot F(c)$是$F$沿$K$的左 Kan 扩张。
:::

::: proof
@thm:cody-fubini的第 1 部分的对偶使$L$成为一个函子。设$S \colon \mathcal{D} \to \mathcal{E}$是一个函子。由@prop:kan-end-nat、规则 1 和@eq:cody-copower，
$$ \begin{aligned} \operatorname{Nat}(L, S) &= \int_d \mathcal{E}\Bigl( \int^c \mathcal{D}(K(c), d) \cdot F(c), \, S(d) \Bigr) \cong \int_d \int_c \mathsf{Set}\bigl( \mathcal{D}(K(c), d), \mathcal{E}(F(c), S(d)) \bigr) \\ &\cong \int_c \int_d \mathsf{Set}\bigl( \mathcal{D}(K(c), d), \mathcal{E}(F(c), S(d)) \bigr) \cong \int_c \mathcal{E}(F(c), S(K(c))) = \operatorname{Nat}(F, S \circ K) . \end{aligned} $$
第二行使用了@eq:cody-interchange，然后对函子$d \mapsto \mathcal{E}(F(c), S(d))$和对象$K(c)$应用了@eq:cody-yoneda-end。

如果$\mathcal{D}$很大，我们必须证明这些端存在。对所有$c'$和$c$，端$\int_d \mathsf{Set}(\mathcal{D}(K(c), d), \mathcal{E}(F(c'), S(d)))$由@eq:cody-yoneda-end存在，且它是$\mathcal{E}(F(c'), S(K(c)))$。在$c$上的端存在，因为$\mathcal{C}$很小。因此，@thm:cody-fubini的第 3 部分适用：第二行开头的双重端存在，因而第一行结尾的端也存在。其元素是自然变换$L \Rightarrow S$，如同@prop:kan-end-nat的证明所示，因此这些构成一个集合。

该双射关于$S$自然。对于$S = L$，令$\eta \colon F \Rightarrow L \circ K$为$1_L$的像。由自然性，$\beta \colon L \Rightarrow S$映到$\beta K \circ \eta$。所以每个$\alpha \colon F \Rightarrow S \circ K$恰好对唯一一个$\beta$是$\beta K \circ \eta$，即@def:kan-left。
:::

对于集合，这就是@prop:kan-coend-formula。

::: check chk:cody-co-yoneda
1. 在只有一个箭头的例子中，通过列出数对来计算$\int^x \mathcal{C}(x, 0) \times F(x)$。
2. 哪一对包含恒等式，且属于@eq:cody-co-yoneda中的$(h, s)$的类？
3. 设$S$为一个集合，$\mathcal{C}$为一个小范畴。用这些规则证明$\mathsf{Set}(\int^x \mathcal{C}(x, a), S) \cong S$。$\int^x \mathcal{C}(x, a)$是什么？即一个不依赖于协变变量的函子的余端。
:::
