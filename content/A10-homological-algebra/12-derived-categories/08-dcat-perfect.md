---
title: 完美复形
---

## 大范畴中的小对象

$\mathsf{D}(R)$的对象可以很大。其中哪些是“有限的”？有两种回答：一种用模表述，一种只用态射表述。

::: definition def:dcat-perfect (完美复形) {lean="none: Mathlib has no perfect complexes"}
**完美复形**是$\mathsf{D}(R)$中的一个对象，它同构于有界复形，该复形由有限生成的投射$R$-模组成。
:::

只用态射的回答是@def:tria-compact的紧对象。它不提到模，所以每个等价$\mathsf{D}(R) \to \mathsf{D}(S)$都保持它。我们将看到两种回答一致（@thm:dcat-perfect）。两个引理为较难的一半做准备。

::: lemma lem:dcat-cells (胞腔) {lean="none: the statement uses perfect complexes, which Mathlib does not have"}
$\mathsf{D}(R)$中的每个$X$都同构于自由模构成的复形$P$，它有一列子复形$0 = F_0 \subseteq F_1 \subseteq F_2 \subseteq \cdots$，其并为$P$，且每个$F_n/F_{n-1}$都是微分全为零的自由模复形。
:::

::: proof
我们构造$F_n$，其映射$f_n\colon F_n \to X$是复形的态射，且$f_{n+1}$延拓了$f_n$。设$C$为$f_n$的锥。对每个$i$，为每个余闭链$e_c$取一个基元$c = (z, x) \in Z^{i-1}(C) \subseteq F_n^i \oplus X^{i-1}$，即满足$dz = 0$和$f_n(z) + dx = 0$。把$e_c$放在$F_{n+1}$的次数$i - 1$中，满足$de_c = -z$和$f_{n+1}(e_c) = x$。当$n = 0$时，$X$的所有余闭链$x$都出现，因此$f_1$在上同调上是满射，所有后来的$f_n$也是满射。若$z \in Z^i(F_n)$的类在$H^i(X)$中映到$0$，则对某个$x$有$f_n(z) = -dx$，且$z = -de_c$在$F_{n+1}$中是余边界。因此并$P \to X$在上同调上单射，且它是个拟同构。
:::

基元$e_c$是$P$的*胞*。由于$de$是较低层的有限多个胞的组合，对层作归纳可知，每个胞都位于一个由有限多个胞张成的子复形中。我们称这样的子复形为有限复形。它是一个有界复形，由有限生成自由模构成。

::: lemma lem:dcat-summand (直和因子) {lean="none: the statement uses perfect complexes, which Mathlib does not have"}
在$\mathsf{D}(R)$中，完美复形的直和项是完美的。
:::

::: proof
设$X \oplus Y \cong P$，其中$P$是定义在次数$a, \dots, m$中的有限生成投射模复形。我们对$m - a$作归纳。若$m = a$，则$X \cong H^m(X)[-m]$，且$H^m(X)$是$P^m$的直和因子。因此$X$是完美的。

设$m > a$。模$H^m(P) = H^m(X) \oplus H^m(Y)$是$P^m$的商模。因此存在满射$R^s \to H^m(X)$和$R^t \to H^m(Y)$。它们是态射$R^s[-m] \to X$和$R^t[-m] \to Y$，第三对象分别为$X_1$和$Y_1$。和$X_1 \oplus Y_1$是复形态射$R^{s+t}[-m] \to P$的锥。这个锥是
$$ P^a \to \cdots \to P^{m-2} \to P^{m-1} \oplus R^{s+t} \to P^m , $$
它的最后一个映射是满射。因此这个映射可分裂，其核$K$有限生成且投射。该锥拟同构于$P^a \to \cdots \to P^{m-2} \to K$，后者终止于次数$m - 1$。由归纳法，$X_1$是完美的。现在$X$是完美复形之间的态射$X_1[-1] \to R^s[-m]$的第三对象。由@prop:dcat-hom，这是投射模复形之间的态射，其锥是完美的。
:::

::: theorem thm:dcat-perfect (完美意味着紧致) {lean="none: the statement uses perfect complexes, which Mathlib does not have"}
复形$X$是完美的，当且仅当它是$\mathsf{D}(R)$中的紧对象。
:::

::: proof
*完美复形是紧的。*我们有$\operatorname{Hom}_{\mathsf{D}(R)}(R, X) = H^0(X)$，且上同调与直和交换。因此$R$是紧的，它的移位、这些的有限和以及它们的直和因子也是紧的。由五项引理，在区分三角中，若另两个对象是紧的，则第三个对象也是紧的。有限生成投射模的有界复形可由其各项用有限多个这样的三角构造而成。

*紧复形是完美的。*设$X$是紧的，且$F_n$和$P \cong X$如@lem:dcat-cells中所述。如@eq:dcat-telescope中的序列$0 \to \bigoplus F_n \to \bigoplus F_n \to P \to 0$表明，$P$是$F_n$的同伦余极限。由@prop:tria-hocolim，同构$X \to P$经某个$F_n$分解。我们断言：*每个态射$g\colon X \to F_n$都经$F_n$的某个有限子复形分解*。这对每个具有$n$层胞的复形成立，我们对$n$作归纳。当$n = 0$时，这一点是显然的。

复合映射$X \to F_n \to F_n/F_{n-1}$映入$R$的移位的直和。由于$X$是紧的，有限多个直和项就够了。设$E \subseteq F_n$是包含这些直和项的胞的有限子复形，并令$E' = E \cap F_{n-1}$。复合映射$X \to F_n/E \to F_n/(E + F_{n-1})$为$0$。因此$X \to F_n/E$经$(E + F_{n-1})/E \cong F_{n-1}/E'$分解。这是一个具有$n - 1$层胞的复形。由归纳法，到它的态射经$E''/E'$分解，其中$E''$是$F_{n-1}$的有限子复形，且包含$E'$。因此复合映射$X \to F_n \to F_n/(E + E'')$为$0$，且$g$经有限子复形$E + E''$分解。

所以同构$X \to P$经$P$的有限子复形$E$分解，且$1_X$分解为$X \to E \to X$。由@prop:tria-mono-splits和@exr:tria-split，$X$是$E$的直和因子，且由@lem:dcat-summand它是完美的。
:::

@fig:dcat-perfect展示了完美复形在所有阿贝尔群复形中的位置。

::: figure fig:dcat-perfect {fig=a10-dcat-perfect width=0.95}
三个大小的阿贝尔群复形，附例子。完美复形是指那些上同调群中只有有限多个不为$0$，且所有这些上同调群都有限生成的复形。下一个区域允许在有限个次数上有大的群，最后一个区域则包含所有复形。
:::

::: example ex:dcat-perfect (两个环上的二阶群)
在$\mathbb{Z}$上，模$\mathbb{Z}/2$是完美的，因为它同构于$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$。在$\mathbb{Z}/4$上则不是。若$P$是投射模的有界复形，则对所有充分大的$n$有$\operatorname{Hom}(P, \mathbb{Z}/2[n]) = 0$。但对所有$n \geq 0$有$\operatorname{Ext}_{\mathbb{Z}/4}^n(\mathbb{Z}/2, \mathbb{Z}/2) \neq 0$。复形$\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$（见@ex:dcat-z4-complex）是完美的，而它的两个上同调模却不完美。
:::

在一个左诺特环上，这样的例子需要无限全局维数。

::: proposition prop:dcat-perfect-finite (有限全局维数的环) {lean="none: the statement uses perfect complexes, which Mathlib does not have"}
设$R$是左诺特环且有有限全局维数。复形$X$是完美的，当且仅当$\bigoplus_i H^i(X)$有限生成。
:::

::: proof
完美复形的上同调有界且有限生成，因为$R$是诺特环。反之，设$P \to X$是@prop:dcat-finitely-generated的分解，其中对$i < n$有$H^i(P) = 0$。复形$\cdots \to P^{n-1} \to P^n$是$M = P^n/B^n(P)$的分解。设$g$为全局维数。由@thm:resl-syzygy，模$L = P^{n-g}/B^{n-g}(P)$是投射的。因此$P \to (L \to P^{n-g+1} \to \cdots)$是到有限生成投射模有界复形的拟同构。
:::

这适用于$\mathbb{Z}$，并由第五章的合冲定理适用于$k[x_1, \dots, x_n]$。对$\mathbb{Z}/4$则不成立，且$\mathsf{D}^b(\mathsf{mod}_{\mathbb{Z}/4})$对完美复形的韦迪耶商不是$0$。

::: check chk:dcat-perfect
1. $\bigoplus_{n \geq 0} \mathbb{Z}[n]$是阿贝尔群的完美复形吗？
2. 设$R$是一个域。哪些复形是完美的？
3. 设$X$是完备的，设$Y$是一个模。为何对所有但有限多个$n$，有$\operatorname{Hom}_{\mathsf{D}(R)}(X, Y[n]) = 0$？
:::
