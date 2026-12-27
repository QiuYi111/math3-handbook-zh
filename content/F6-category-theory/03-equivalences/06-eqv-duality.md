---
title: 对偶性
---

有些最有用的等价会反转箭头。一个空间及其对偶空间，一个集合及其幂集，一个群及其特征标：在每种情形中，一个方向的映射都会给出另一个方向的映射。

## 对偶等价

::: definition def:eqv-dual (双等价)
$\mathcal{C}$与$\mathcal{D}$之间的一个**对偶等价**是范畴$\mathcal{C}^{\mathrm{op}} \simeq \mathcal{D}$的一个等价。此时称$\mathcal{C}$与$\mathcal{D}$**对偶等价**。
:::

::: lean def:eqv-dual
:::

展开来说，对偶等价是一对反变函子$F \colon \mathcal{C} \to \mathcal{D}$和$G \colon \mathcal{D} \to \mathcal{C}$，连同自然同构$1_{\mathcal{C}} \cong G \circ F$和$1_{\mathcal{D}} \cong F \circ G$。两个反变函子的复合是协变的，所以这两个复合都是通常意义上的函子。由判别准则，一个反变函子是某个对偶等价的一部分，当且仅当每个映射$\mathcal{C}(X, Y) \to \mathcal{D}(F(Y), F(X))$是双射，且$\mathcal{D}$中每个对象都同构于某个$F(X)$。

## 有限维空间

::: theorem thm:eqv-dual-vect (对偶空间给出对偶等价)
函子$V \mapsto V^{*}$、$T \mapsto T'$是$\mathsf{FinVect}_K$与其自身的对偶等价。所以$\mathsf{FinVect}_K^{\mathrm{op}} \simeq \mathsf{FinVect}_K$。
:::

::: proof
设$D \colon \mathsf{FinVect}_K^{\mathrm{op}} \to \mathsf{FinVect}_K$是对偶空间函子，取$D$自身、按相反方向读作反变函子，作为候选的逆函子。两个复合都分别把$V$送到$V^{**}$、把$T$送到$T''$。求值映射$E_V \colon V \to V^{**}$由@thm:fnt-double-dual是自然的，并且在有限维时是同构（A2，@thm:dual-double-dual）。所以$E$是$\mathsf{FinVect}_K$上函子的一个自然同构$1 \Rightarrow D \circ D^{\mathrm{op}}$。在反范畴中读取，逆映射$E_V^{-1}$给出$\mathsf{FinVect}_K^{\mathrm{op}}$上的自然同构$1 \Rightarrow D^{\mathrm{op}} \circ D$。@fig:eqv-dual-vect展示了$E$的自然性方块图。
:::

::: lean thm:eqv-dual-vect
:::

线性代数的两个方向在这里相遇。第 2 章表明，在$\mathbb{Q}$上，不存在自然的同构族$V \to V^{*}$（@thm:fnt-no-natural-dual）。这个定理说的是另一回事：该范畴等价于它的反范畴，而这个等价就是对偶。子空间$U \subseteq V$映到商空间$V^{*} \to U^{*}$，单射映到满射，$T$的核对应$T'$的余核。

::: figure fig:eqv-dual-vect {fig=f6-eqv-dual-vect width=0.8}
对偶空间反转箭头。上图：一个线性映射$T \colon V \to W$。中图：它的对偶$T' \colon W^{*} \to V^{*}$。下图：$T'' \colon V^{**} \to W^{**}$，其中的求值映射用强调色表示。该程序在二元域上运行，取$V = K^2$、$W = K^3$。它验证$T \mapsto T'$是$64$个线性映射$V \to W$与$64$个线性映射$W^{*} \to V^{*}$之间的双射，并且对每一个都满足$T'' \circ E_V = E_W \circ T$。
:::

## 有限集合与布尔代数

布尔代数是一个集合$B$，带有运算$\wedge$和$\vee$、补运算$b \mapsto b'$和元素$0$、$1$。运算$\wedge$和$\vee$满足结合律和交换律，并且彼此满足分配律，且满足$b \vee 0 = b \wedge 1 = b$、$b \vee b' = 1$和$b \wedge b' = 0$。幂集$\mathcal{P}(X)$带有$\cap$、$\cup$、补运算及$\varnothing$、$X$，是主要的例子。只用这些运算表述的关于集合的子集的定律，都能由公理推出。序关系$b \le c$表示$b \wedge c = b$。布尔代数的同态保持$\wedge$、$\vee$、补运算、$0$和$1$。设$\mathsf{FinBool}$为有限布尔代数及其同态构成的范畴。

一个映射$f \colon X \to Y$给出逆像$f^{-1} \colon \mathcal{P}(Y) \to \mathcal{P}(X)$，而$f^{-1}$保持交集、并集和补集。这是第2章的反变幂集函子，现在其值域为$\mathsf{FinBool}$。

::: theorem thm:eqv-boolean (有限集合与有限布尔代数) {lean="none: this library has the functor, but not the proof that it is an equivalence"}
反变函子$\mathcal{P} \colon \mathsf{FinSet} \to \mathsf{FinBool}$、$X \mapsto \mathcal{P}(X)$、$f \mapsto f^{-1}$给出一个对偶等价。所以$\mathsf{FinSet}^{\mathrm{op}} \simeq \mathsf{FinBool}$。
:::

::: proof
*满射且忠实的。* 设$X$和$Y$是有限集，$h \colon \mathcal{P}(X) \to \mathcal{P}(Y)$是一个同态。集合$h(\{x\})$、$x \in X$两两不相交，因为当$x \ne x_1$且$h(\varnothing) = \varnothing$时，有$\{x\} \cap \{x_1\} = \varnothing$。它们的并集是$h(X) = Y$，因为$X$是它所有点的有限并。所以每个$y \in Y$恰好属于一个集合$h(\{x\})$，我们令$f(y) = x$。那么$h(S)$是$h(\{x\})$（其中$x \in S$）的并，即$\{y : f(y) \in S\} = f^{-1}(S)$。所以$h = f^{-1}$。映射$f$由$h$固定，因为$f^{-1}(\{x\}) = h(\{x\})$。所以$f \mapsto f^{-1}$是从映射$Y \to X$到同态$\mathcal{P}(X) \to \mathcal{P}(Y)$的双射。

*每个有限布尔代数都是幂集。* 设$B$是有限集。原子是$B \setminus \{0\}$中的极小元。设$A$为原子的集合，并令$h(b) = \{a \in A : a \le b\}$。对原子$a$和任意$b$，$a \wedge b$是$0$或$a$，因为$a \wedge b \le a$。若$a \wedge b = 0$，则$a = a \wedge (b \vee b') = a \wedge b'$。所以$a$不在$b$下方，就在$b'$下方，且不会同时在两者下方，因为$b \wedge b' = 0$。因此$h(b') = A \setminus h(b)$。又$a \le b \wedge c$当且仅当$a \le b$且$a \le c$，所以$h(b \wedge c) = h(b) \cap h(c)$。由德摩根定律，$h$也保持$\vee$，且$h(0) = \varnothing$，$h(1) = A$。所以$h$是$B \to \mathcal{P}(A)$的同态。

每个元素$b \ne 0$下方都有一个原子，因为$B$是有限集。若$b \ne c$，则$b \wedge c' \ne 0$或$c \wedge b' \ne 0$，否则$b \le c \le b$。在$b \wedge c'$下方的原子属于$h(b)$而不属于$h(c)$，所以$h$是单射。对$S \subseteq A$，设$s$为$S$的并。每个原子$a \notin S$与每个$t \in S$的交为$0$，因为$a \wedge t$是$0$，或同时等于$a$和$t$。所以由分配律得$a \wedge s = 0$，且$h(s) = S$。因此$h$是$B \cong \mathcal{P}(A)$的同构，且$\mathcal{P}$在同构意义下取遍每个对象。
:::

有限布尔代数有$2^n$个元素，同态$\mathcal{P}(X) \to \mathcal{P}(Y)$恰好是某个映射$Y \to X$的逆像。这样的同态共有$|X|^{|Y|}$个。@fig:eqv-boolean展示了一个例子。

::: figure fig:eqv-boolean {fig=f6-eqv-boolean width=0.85}
映射$f \colon \{1, 2, 3\} \to \{a, b\}$的逆像，其中$f(1) = f(2) = a$且$f(3) = b$。左图：布尔代数$\mathcal{P}(\{a, b\})$画成正方形。右图：$\mathcal{P}(\{1, 2, 3\})$画成立方体。带斜线的箭头把$\{a\}$送到$\{1, 2\}$，把$\{b\}$送到$\{3\}$。程序检查$f^{-1}$是同态，并数出从$\mathcal{P}(\{a, b\})$到$\mathcal{P}(\{1, 2, 3\})$的所有同态：共有$2^3 = 8$个，每个对应一个映射$\{1, 2, 3\} \to \{a, b\}$。
:::

把子集写成位掩码时，逆像就是一个短循环。当$S$的掩码的第$f(i)$位为 1 时，$f^{-1}(S)$的掩码的第$i$位也为 1。

::: algorithm alg:eqv-boolean (位掩码上的逆像)
1. 对$\{0, \dots, n - 1\}$的每个子集$S$，将它表示为从$0$到$2^n - 1$的掩码
2. | 对每个从 $0$ 到 $m - 1$ 的 $i$
3. | | 若 $f(i) \in S$，将 $i$ 放入 $f^{-1}(S)$
:::

::: lean alg:eqv-boolean
:::

```go file=examples/F6/equiv/equiv.go region=boolean
out := make([]int, 1<<n)
for S := range out {
    for i, v := range f {
        if S&(1<<v) != 0 {
            out[S] |= 1 << i // i is in f^{-1}(S) when f(i) is in S
        }
    }
}
```

测试`TestInverseImageIsABooleanMap`把$f = (0, 0, 1)$从三个点映到两个点。它检查表格保持补集、并集和交集，并把$\varnothing$映到$\varnothing$，把全集映到全集。

## 有限阿贝尔群

对于有限阿贝尔群$A$，其特征群为$\widehat{A} = \operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$，如@exr:fnt-character-dual所示。

::: proposition prop:eqv-finite-abelian (有限阿贝尔群是它自身的对偶。) {lean="none: Mathlib gives the double dual bijection for one finite abelian group but has no category of finite abelian groups, no dual functor and no natural double dual isomorphism, and building these is long"}
反变函子$A \mapsto \widehat{A}$是有限阿贝尔群范畴到自身的对偶等价。
:::

::: proof
由@exr:fnt-character-dual可知，$A \mapsto \widehat{A}$是从有限阿贝尔群范畴到自身的反变函子，而映射$A \to \widehat{\widehat{A}}$构成从恒等函子到其复合的自然同构。这就是@thm:eqv-dual-vect的证明，只是用$\mathbb{Q}/\mathbb{Z}$代替了$K$。
:::

和空间一样，对每个有限阿贝尔群$A \cong \widehat{A}$都成立，这是通过它的不变因子得到的，但这种同构不是自然的（@exr:fnt-character-dual）。

## 三大著名对偶关系

本节的对偶性有更广泛的形式，每一形式都是其领域中的主要定理。它们在此被命名，但不予证明。

1. *斯通。* 每个布尔代数都同构于一个紧豪斯多夫空间上既开又闭的子集所成的代数，这个空间以这类集合为基。布尔代数与这些空间对偶等价 [@stone1936; @stone1937]。对有限布尔代数，这个空间是其原子构成的有限离散空间，也就是@thm:eqv-boolean。
2. *盖尔范德。* 带单位的交换$C^{*}$-代数与紧豪斯多夫空间对偶等价，见$X \mapsto C(X, \mathbb{C})$。
3. *庞特里亚金。* 局部紧阿贝尔群与自身对偶等价，对偶由取值在圆周上的特征给出。对有限群，这些就是@prop:eqv-finite-abelian的刻画，因为圆周$\mathbb{R}/\mathbb{Z}$中有限阶的元构成$\mathbb{Q}/\mathbb{Z}$，而有限群的特征取值就在其中。

每种情况中，一个空间由其上的函数代数描述，而一个空间之间的映射则对应于它所诱导的代数映射，方向相反。

::: check chk:eqv-duality
1. 在@thm:eqv-dual-vect的对偶性下，一个单射线性映射变为怎样的映射？零空间变为怎样的空间？
2. 从$\mathcal{P}(\{1, 2\})$到$\mathcal{P}(\{1, 2, 3\})$有多少个布尔代数同态？从$\mathcal{P}(\{1, 2, 3\})$到$\mathcal{P}(\{1, 2\})$有多少个布尔代数同态？
3. 哪个有限集合对应具有$2$个元素的布尔代数？哪个对应具有$1$个元素的布尔代数？
:::
