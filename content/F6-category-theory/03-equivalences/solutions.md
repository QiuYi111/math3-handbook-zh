---
title: 答案与解法
---

## 自测

::: answer chk:eqv-opening
1. 从$2$到$3$的态射是一个$3 \times 2$矩阵，它的$6$个元素都在$K$中，所以共有$q^6$个。线性映射$K^2 \to K^3$由两个标准向量的像决定，每个向量有$q^3$种选择，所以也有$q^6$个。这就是@prop:fnt-mat-vect中的双射。
2. 例如：$\mathbb{R}^3$，次数小于$3$的多项式，以及从一个有$3$个元素的集合到$\mathbb{R}$的函数。
3. 对象 $3$ 和 $-3$。
:::

::: answer chk:eqv-isomorphism
1. 是的：恒等函子是它的自身逆。是的：如果$G$是$F$的逆，且$G'$是$F'$的逆，那么$G \circ G'$是$F' \circ F$的逆。
2. 是的。映射$x \mapsto 1 - x$是双射，当且仅当$x \le y$在$P$中成立等价于$1 - x \le 1 - y$在$Q$中成立，因此它是序同构。
3. 它不是对象上的双射。没有阿贝尔群等于$S_3$，所以$S_3$不在像中，且@prop:eqv-iso-bijective不成立。
:::

::: answer chk:eqv-equivalence
1. 这些类是$\{0\}$和$\{n, -n\}$对于$n \ge 1$，所以$P/{\sim}$是链$0 < 1 < 2 < \dots$，是$(\mathbb{N}, \le)$的一个副本。在$5$的类中，$G$是$5$或$-5$。
2. 导数将$1$映射为$0$，并将$t$映射为$1$。因此，矩阵$G(T)$的列是$(0, 0)$和$(1, 0)$，而$G(T)$是行由$(0, 1)$和$(0, 0)$构成的矩阵。
3. 设$(F, G, \eta, \varepsilon)$是从$\mathcal{C}$到群胚$\mathcal{D}$的等价，$f \colon X \to X'$是$\mathcal{C}$的态射。那么$F(f)$是同构，因此由@prop:fnt-preserves-iso可知$G(F(f))$也是同构。由自然性，$f = \eta_{X'}^{-1} \circ G(F(f)) \circ \eta_X$是同构的复合。
:::

::: answer chk:eqv-criterion
1. 不：群不是空集，所以空集不与任何群的底层集合同构。群的情形也一样不行。空集上的自由群是平凡群，而由非空集合生成的自由群可以满射到$\mathbb{Z}$上：把每个生成元都送到$1$。所以它是无限的。因此$\mathbb{Z}/2$不同构于任何自由群。两个函子都不能在允许同构的意义下到达每个对象，所以都不是等价。
2. 不能。包含函子是忠实满的，但$\mathbb{Z}$不同构于任何有限群，所以并非每个阿贝尔群都同构于这个子范畴中的对象。
3. $\mathcal{D}'$的同态集就是$\mathcal{D}$的同态集，所以$F$作为到$\mathcal{D}'$的函子仍然是忠实满的。按$\mathcal{D}'$的定义，$\mathcal{D}'$的每个对象都同构于某个$F(X)$；由于子范畴是满的，这个同构属于$\mathcal{D}'$。现在应用@thm:eqv-criterion。
:::

::: answer chk:eqv-skeleton
1. 阶不超过$4$的群，在同构意义下只有平凡群、$\mathbb{Z}/2$、$\mathbb{Z}/3$、$\mathbb{Z}/4$和$\mathbb{Z}/2 \times \mathbb{Z}/2$。骨架就是以这$5$个群为对象的满子范畴。
2. 是的，它只有一个对象，因此其任意两个对象都相等。
3. 对象$a$和$b$是同构的，因为态射$a \to b$和$b \to a$复合得到唯一的态射$a \to a$和$b \to b$，即恒等态射。因此，以单个对象$a$为顶点的满子范畴是一个骨架。它是范畴$\mathsf{1}$。
:::

::: answer chk:eqv-duality
1. 一个单射线性映射的对偶是满射，零空间的对偶是零空间。用@prop:eqv-preserves的语言来说，对偶等价交换了单射与满射。
2. 同态$\mathcal{P}(\{1, 2\}) \to \mathcal{P}(\{1, 2, 3\})$是映射$\{1, 2, 3\} \to \{1, 2\}$的逆像，因此共有$2^3 = 8$个。在另一个方向上有$3^2 = 9$个。
3. 具有$2$个元素的布尔代数是具有一个元素的集合的$\mathcal{P}$。具有$1$个元素的布尔代数，其中$0 = 1$，是$\mathcal{P}(\varnothing)$。
:::

::: answer chk:eqv-invariance
1. 是的：从$\varnothing$到任何集合，唯一的映射是空映射。在骨架中，它是对象$0$，即空集$\{0, \dots, -1\}$。在$\mathsf{FinBool}$中，它是$\mathcal{P}(\varnothing)$，即只有一个元素的代数。对偶等价会把箭头方向反过来，所以这个代数是终对象：每个布尔代数恰好有一个到它的同态。
2. 是的。它的骨架对每个自然数有一个对象，每个同态集都是一个集合，所以这个骨架是小范畴。由@thm:eqv-skeleton可知，$\mathsf{FinSet}$与它等价。
3. 看对象的个数，以及是否为骨架范畴。范畴$\mathsf{1}$与有两个对象、任意两个对象之间恰有一个态射的范畴等价，但这两点在两者之间都不同。
:::

## 习题

::: solution exr:eqv-exponent-two
$\mathbb{F}_2$上的向量空间需要$0 \cdot a = 0$和$1 \cdot a = a$，所以标量乘法由群结构决定。这个乘法满足各条公理：只需验证$(1 + 1) a = a + a = 0 = 0 \cdot a$，它成立是因为$a + a = 0$。所以，从这些群到$\mathbb{F}_2$上的向量空间的对应是对象上的双射，遗忘映射是它的逆。同态$f$满足$f(0 \cdot a) = 0$和$f(1 \cdot a) = f(a)$，所以是线性的；线性映射也是同态。两边的同态集相等，@prop:eqv-iso-bijective给出同构。
:::

::: solution exr:eqv-two-one
函子$\mathsf{1} \to \mathsf{2}$只送到一个对象，即$0$或$1$。另一个对象与它不同构，因为$\mathsf{2}$中没有态射$1 \to 0$。所以该函子不满足@thm:eqv-criterion的第二个条件。函子$\mathsf{2} \to \mathsf{1}$把空同态集$\mathsf{2}(1, 0)$送到同态集$\mathsf{1}$，后者有一个元素。所以它不是满的。由@thm:eqv-criterion可知，这两个函子都不是等价。另一个证明：两个范畴都是骨架范畴，所以由@exr:eqv-skeletons-iso可知，等价就是范畴同构；而它们的对象个数不同。
:::

::: solution exr:eqv-preorder-skeleton
每个$a$整除$a$；并且如果$a$整除$b$、且$b$整除$c$，那么$a$整除$c$。所以整除关系是预序。两个整数相互整除，当且仅当$b = \pm a$；所以等价类是$\{0\}$，以及$\{n, -n\}$（$n \ge 1$）。以$0, 1, 2, \dots$为对象的满子范畴是一个骨架：自然数按整除关系排序。每个整数都整除$0$，所以$0$是最大元，而$1$是最小元。
:::

::: solution exr:eqv-initial
在$\mathrm{Mat}_K$中，对象$0$恰好有一个态射$0 \to m$，即空的$m \times 0$矩阵，也恰好有一个态射$m \to 0$，即空的$0 \times m$矩阵。所以$0$既是始对象又是终对象；由于$\mathrm{Mat}_K$是骨架范畴，它是唯一这样的对象。在$\mathsf{FinVect}_K$中，零空间既是始对象又是终对象：从零空间出发的线性映射把$0$送到$0$，而到零空间的映射只有零映射。空间$V \ne 0$两者都不是：它到自身的映射至少有两个，如$V \to V$；到标量域的映射也至少有两个，如$K \to V$。函子$M$把$0$送到$K^0$，即零空间。
:::

::: solution exr:eqv-group-categories
同构$\varphi \colon G \to H$给出一个函子$\mathsf{B}G \to \mathsf{B}H$，它是范畴同构，所以这两个范畴等价。反过来，两个范畴都只有一个对象，所以都是骨架范畴；由@exr:eqv-skeletons-iso可知，它们之间的等价就是范畴同构。同构$\mathsf{B}G \to \mathsf{B}H$是双射$G \to H$，并保持乘法和单位元，也就是群的同构。
:::

::: solution exr:eqv-opposite-equivalence
1. 设$(F, G, \eta, \varepsilon)$为一个等价。函子$F^{\mathrm{op}}$和$G^{\mathrm{op}}$在对象和态射上的作用与$F$和$G$相同。$\mathcal{C}$的分量$\eta_X^{-1} \colon G(F(X)) \to X$是$\mathcal{C}^{\mathrm{op}}$中的态射$X \to G(F(X))$，它们的自然方块图是将$\eta$的方块图反向后得到的。因此$\eta^{-1}$给出自然同构$1 \Rightarrow G^{\mathrm{op}} \circ F^{\mathrm{op}}$，同样地，$\varepsilon^{-1}$给出另一个。
2. 映射 $n \mapsto -n$ 与 $m \le n$ 之间是双射当且仅当 $-n \le -m$，因此它是同构 $(\mathbb{Z}, \le) \to (\mathbb{Z}, \le)^{\mathrm{op}}$。
3. 在$(\mathbb{N}, \le)$中，对象$0$是初始对象，因为对任意$n$都有$0 \le n$。在相反的偏序集中，初始对象将是$\mathbb{N}$中的最大元，而这样的最大元不存在。由@prop:eqv-preserves可知，等价保持初始对象，因此这两个偏序集不等价。
:::

::: solution exr:eqv-polynomials
1. 空间$P_n$有基$1, t, \dots, t^{n-1}$，因此维数为$n$。所以空间$P_n$两两不同构，且每个有限维空间$n$都与$P_n$同构。全子范畴是一个骨架。
2. 将$n$送到$P_n$，并将一个$m \times n$矩阵$A$送到线性映射$P_n \to P_m$，该映射在选定基下的矩阵为$A$。这是一个函子，因为复合映射的矩阵是矩阵的乘积。它在对象上是双射，且是满忠实函子，因此根据@prop:eqv-iso-bijective，它是范畴的同构，从而是等价。
3. 导数将$1, t, t^2$映射到$0, 1, 2t$。其矩阵的列是$(0, 0, 0)$、$(1, 0, 0)$和$(0, 2, 0)$，因此其行是$(0, 1, 0)$、$(0, 0, 2)$和$(0, 0, 0)$。
:::

::: solution exr:eqv-bijections-skeleton
$\mathcal{B}$中由集合$[n] = \{1, \dots, n\}$（$n \ge 0$）构成的全子范畴是一个骨架，因为两个有限集合在$\mathcal{B}$中同构当且仅当它们元素个数相同。当$m \ne n$时，不存在双射$[m] \to [n]$，而双射$[n] \to [n]$构成$S_n$。因此这个骨架是$\mathcal{S}$，其对象为$n$，对应$[n]$，且@thm:eqv-skeleton给出$\mathcal{B} \simeq \mathcal{S}$。@ex:eqv-bijections是关于具有$n$个元素的集合的部分：其中$\mathcal{B}_n \simeq \mathsf{B}S_n$。
:::

::: solution exr:eqv-pointed
1. $X$的恒等态射处处有定义。对于可组合的$g$、$h$和$k$，$k \circ (h \circ g)$和$(k \circ h) \circ g$在$x$处都有定义，当且仅当$g(x)$、$h(g(x))$和$k(h(g(x)))$都有定义，且此时二者相等。因此$\mathsf{Par}$是一个范畴。
2. 把限制记为$P(f)$。如果$f(x) \ne y_0$且$f'(f(x)) \ne z_0$，则$P(f')(P(f)(x)) = f'(f(x))$。如果$f(x) = y_0$，则$f'(f(x)) = z_0$，因此$P(f' \circ f)$和$P(f') \circ P(f)$在$x$处都无定义。如果$f(x) \ne y_0$且$f'(f(x)) = z_0$，二者都无定义。恒等态射映射到恒等态射。所以$P$是一个函子。
3. 忠实：在$P(f)$无定义处取$f(x) = y_0$时，$f$被$P(f)$固定。满：部分函数$g \colon X \setminus \{x_0\} \rightharpoonup Y \setminus \{y_0\}$是映射$f$的$P(f)$，该映射在$g$有定义处取$g$，在其他处取$y_0$。每个对象都被取到：集合$Z$是带点集$Z \cup \{Z\}$（其点为$Z$）的$P$，因为$Z \notin Z$。所以$P$是等价。它不是范畴的同构：带点集$(\{0, 1\}, 0)$和$(\{1, 2\}, 2)$不同，但都映到$\{1\}$。
:::

::: solution exr:eqv-character-compute
1. $A$的特征$\chi$由满足$2\chi(1, 0) = 0$的$\chi(1, 0)$以及满足$4\chi(0, 1) = 0$的$\chi(0, 1)$确定。所以$\chi(1, 0) \in \{0, \tfrac12\}$且$\chi(0, 1) \in \{0, \tfrac14, \tfrac12, \tfrac34\}$模$\mathbb{Z}$，每个这样的对都给出一个特征。特征共有$8$个：$k \in \{0, 1\}$且$l \in \{0, 1, 2, 3\}$时，$\chi(1, 0) = k/2$和$\chi(0, 1) = l/4$模$\mathbb{Z}$。映射$\chi \mapsto (k \bmod 2, l \bmod 4)$是加法群同态且是双射，所以它是同构$\widehat{A} \to \mathbb{Z}/2 \times \mathbb{Z}/4$。
2. $\mathbb{Z}/4$中满足$\chi(1) = \tfrac{k}{4}$的字符$\chi$映到$\chi \circ i$，且$(\chi \circ i)(1) = \chi(2) = \tfrac{k}{2}$。因此$\widehat{i}$把满足$\chi(1) = \tfrac14$的字符映到$\mathbb{Z}/2$中在$1$处取值为$\tfrac12$的字符，且$\widehat{i}$是满射。映射$i$是单射，因为$2x = 0$在$\mathbb{Z}/4$中成立仅当$x = 0$在$\mathbb{Z}/2$中成立。
:::

::: solution exr:eqv-skeletons-iso
1. 这是@thm:eqv-skeleton证明的最后一段。设$F \colon \mathcal{S} \to \mathcal{S}'$是骨架范畴之间的等价。每个$\mathcal{S}'$中的对象都同构于某个$F(X)$，因而等于它。若$F(X) = F(X')$，则由@lem:eqv-reflect得$X \cong X'$，所以$X = X'$。因此$F$在对象上是双射，且是满忠实函子，于是@prop:eqv-iso-bijective适用。
2. 由@thm:eqv-skeleton可得$\mathcal{S} \simeq \mathcal{C}$和$\mathcal{T} \simeq \mathcal{D}$。若$\mathcal{C} \simeq \mathcal{D}$，则由@prop:eqv-inverse和@prop:eqv-compose得$\mathcal{S} \simeq \mathcal{T}$，而第一部分说明这是一个同构。反之，同构$\mathcal{S} \cong \mathcal{T}$是等价，复合得$\mathcal{C} \simeq \mathcal{S} \simeq \mathcal{T} \simeq \mathcal{D}$。
:::

::: solution exr:eqv-unique-inverse
对于$\mathcal{D}$中的$Y$，令
$$ \theta_Y = \eta^{-1}_{G'(Y)} \circ G(\varepsilon'_Y)^{-1} \colon G(Y) \to G(F(G'(Y))) \to G'(Y) . $$
每个因子都是同构，第二个由@prop:fnt-preserves-iso得出。对于$g \colon Y \to Y'$，$\varepsilon'$的自然性给出$G(\varepsilon'_{Y'})^{-1} \circ G(g) = G(F(G'(g))) \circ G(\varepsilon'_Y)^{-1}$，$\eta$在$G'(g)$处的自然性给出$\eta^{-1}_{G'(Y')} \circ G(F(G'(g))) = G'(g) \circ \eta^{-1}_{G'(Y)}$。综合可得$\theta_{Y'} \circ G(g) = G'(g) \circ \theta_Y$。所以$\theta \colon G \Rightarrow G'$是自然同构。@thm:eqv-criterion证明中的函子$G$是$F$的互逆等价，所以其中任意两个都自然同构。
:::

::: solution exr:eqv-boolean-atoms
1. 对每个$x_i \in \{0, 1\}$把$b = 2^{x_1} 3^{x_2} 5^{x_3}$写出来，并把$b$映到由素数$p$（满足$p \mid b$）组成的集合。这是从$B$到$\mathcal{P}(\{2, 3, 5\})$的双射。它把$\gcd$映到$\cap$，把$\operatorname{lcm}$映到$\cup$，把$30/b$映到补集，把$1$映到$\varnothing$，把$30$映到$\{2, 3, 5\}$。因此$B$满足公理，因为$\mathcal{P}(\{2, 3, 5\})$满足。原子是$2$、$3$和$5$，以及$X = \{2, 3, 5\}$。
2. 由@thm:eqv-boolean可知，有限布尔代数$B$同构于其原子集合$A$的幂集$\mathcal{P}(A)$，该集合有$2^{|A|}$个元素。$12$的约数有$6$个，而$6$不是$2$的幂。
3. $6$的约数中，原子是$2$和$3$；$30$的约数中，原子是$2$、$3$和$5$。同态$h$把原子$2$映到$2$，其下是原子$2$；又把原子$3$映到$15$，其下有原子$3$和$5$。因此，$h = f^{-1}$对应$f \colon \{2, 3, 5\} \to \{2, 3\}$中的映射，其中$f(2) = 2$、$f(3) = f(5) = 3$。
:::

::: solution exr:eqv-groupoid-connected
1. 由所选对象$X_c$张成的满子范畴$\mathcal{S}$是$\mathcal{G}$的骨架。不同的所选对象不同构，而群胚中每个态射都是同构，所以它们之间没有态射。态射$X_c \to X_c$就是$G_c$的元素。所以$\mathcal{S}$就是习题中的范畴，@thm:eqv-skeleton给出$\mathcal{G} \simeq \mathcal{S}$。
2. 由@exr:eqv-skeletons-iso可知，两个群胚等价当且仅当它们的骨架同构。骨架的同构是类之间的双射$c \mapsto c'$，并为每个$c$给出一个同构$G_c \to G'_{c'}$，如@exr:eqv-group-categories中那样。
:::

::: solution exr:eqv-stone
1. $x + x = (x + x)^2 = x + x + x + x$，所以 $x + x = 0$。然后 $x + y = (x + y)^2 = x + xy + yx + y$，所以 $xy + yx = 0$，且 $xy = -yx = yx$。
2. 运算$\wedge$是结合的且交换的，运算$\vee$也如此，这可由计算验证。分配律：$x(y + z + yz) = xy + xz + xyz = xy + xz + (xy)(xz)$，利用$x^2 = x$。同理，$\vee$对$\wedge$可分配。此外，$x \vee 0 = x$、$x \wedge 1 = x$、$x \wedge x' = x + x^2 = 0$和$x \vee x' = x + 1 + x + x + x^2 = 1$。
3. 加法是幂集中的对称差，所以环律在每个$\mathcal{P}(X)$中都成立，因而由@thm:eqv-boolean在每个有限布尔代数中也成立。对于无限代数，每条定律只涉及有限多个元素，这些元素生成一个有限布尔代数：其元素是生成元及其补元的交的并。该定律在其中成立。此外有$x^2 = x \wedge x = x$，而$1$是乘法的单位元。
4. 从一个环出发，$(x \wedge y') \vee (x' \wedge y)$等于$x(1 + y) + (1 + x)y + x(1 + y)(1 + x)y = x + y$，因为$x(1 + x) = 0$。从一个代数出发，用新加法计算$x + y + xy$，得到$x \vee y$，这可在幂集中验证。所以这两个过程互逆。保持$\wedge$、$\vee$、补集、$0$和$1$的映射也保持由它们构成的环运算；反过来也一样。因此，两个范畴有相同的对象和相同的态射（在对应意义下），由@prop:eqv-iso-bijective可知它们同构。在$\mathcal{P}(X)$中，加法是对称差$(S \setminus T) \cup (T \setminus S)$。
:::

::: solution exr:eqv-morita
1. 对于列向量$u \in M^n$和$a \in S$，$(a u)_i = \sum_j a_{ij} u_j$。模律由$M$的定律和矩阵乘法的规则推出。线性映射$\varphi \colon M \to M'$逐分量作用，并与这个乘积可交换。因此$M \mapsto M^n$是一个函子。
2. 矩阵$r e_{11}$相乘为$r e_{11} \cdot s e_{11} = rs\,e_{11}$，因此$r \mapsto r e_{11}$是将环$R \to e_{11} S e_{11}$映射到目标环的同态，且保持目标环的单位元$e_{11}$。该环作用于$e_{11} N$。线性映射$\psi \colon N \to N'$将$e_{11} N$映射至$e_{11} N'$，从而定义了此函子。
3. 一列$u \in M^n$具有$e_{11} u = (u_1, 0, \dots, 0)$，因此由第一个分量得出$e_{11}(M^n) \cong M$。对于$N$，映射$u \mapsto (e_{11} u, e_{12} u, \dots, e_{1n} u)$落在$(e_{11} N)^n$中，因为$e_{11} e_{1j} = e_{1j}$。其逆映射是$(v_1, \dots, v_n) \mapsto \sum_j e_{j1} v_j$：确实有$e_{1k} \sum_j e_{j1} v_j = e_{11} v_k = v_k$且$\sum_j e_{j1} e_{1j} u = \sum_j e_{jj} u = u$。它在$S$上是线性的，因为$e_{1i} a = \sum_j a_{ij} e_{1j}$。两个映射都是自然的，因为它们由固定矩阵的作用构造而成，而每一个线性映射都与这些矩阵可交换。因此，这两个函子是互逆等价的。
4. 环$M_2(K)$不交换：$e_{12} e_{21} = e_{11}$和$e_{21} e_{12} = e_{22}$。因此它不同构于域$K$。
:::

::: solution exr:eqv-finset-count
1. 从一个有$m$个元素的集合到另一个有$n$个元素的集合的映射有$n^m$个，其中$0^0 = 1$。对$0 \le m, n \le 4$求和得$1 + 5 + 31 + 121 + 341 = 499$，由目标$n = 0, 1, 2, 3, 4$可得。
2. 同构是集合到自身的双射：$0! + 1! + 2! + 3! + 4! = 1 + 1 + 2 + 6 + 24 = 34$。
3. `Classes`找出$5$个类，每类对应一个对象，并且`Skeleton`保留每个对象和每个态射。两个不同的集合$\{0, \dots, n - 1\}$大小不同，不同构，因此`FinSets(4)`是瘦范畴，并且它自身就是它的骨架。
:::

::: solution exr:eqv-lean-faithful
在`F ⋙ G`下像相同的两个态射，在`F`下也有相同的像，因为`G`是忠实的；然后它们相等，因为`F`是忠实的：

```lean
import Mathlib.CategoryTheory.Equivalence
open CategoryTheory

example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    [F.Faithful] [G.Faithful] : (F ⋙ G).Faithful where
  map_injective := fun h => F.map_injective (G.map_injective h)
```
:::
