---
title: 同态
---

把数$0, 1, \dots, 11$对4取模。两个数模12相加后，再模4，等于先把这两个数分别模4再相加，因为4整除12。因此，约化把$\mathbb{Z}/12$的加法映到$\mathbb{Z}/4$的加法。它不是一一对应的：每个类对应三个数，@fig:hom-fibres显示了这四个各含三个数的组。把群之间的乘积映到乘积的映射称为同态，被它映到单位元的元素告诉我们它忘记了哪些信息。

::: figure fig:hom-fibres {fig=a3-hom-fibres width=0.75}
约化$\mathbb{Z}/12 \to \mathbb{Z}/4$，即$a \mapsto a \bmod 4$。十二个元素排成四列，每列三个，每列对应$\mathbb{Z}/4$中的一个元素。$0$上方的那一列是核$\{0, 4, 8\}$，其余各列是它的陪集。
:::

## 保持乘积的映射

::: definition def:hom-homomorphism (同态)
设$G$和$H$为群。从$G$到$H$的**同态**是映射$\varphi : G \to H$，使得
$$ \varphi(ab) = \varphi(a)\,\varphi(b) \quad \text{for all } a, b \in G . $$
左边的乘积$ab$是$G$中的乘积，右边的乘积是$H$中的乘积。
:::

群同构（@def:grp-isomorphism）是作为双射的同态。同态不必是一一的，也不必是满的。在用$+$表示的群中，规则写为$\varphi(a + b) = \varphi(a) + \varphi(b)$，它也可以混合使用两种记法，例如$\varphi(a + b) = \varphi(a)\varphi(b)$。

::: example ex:hom-examples (同态)
1. 行列式$\det : \mathrm{GL}_n(\mathbb{R}) \to \mathbb{R}^{\times}$是把矩阵映到乘法下非零实数的同态，因为$\det(AB) = \det A \det B$（@thm:det-product）。
2. 符号$\operatorname{sgn} : S_n \to \{1, -1\}$是一个同态。在@sec:grp-permutations中我们看到置换矩阵满足$M_\sigma M_\tau = M_{\sigma\tau}$，A1中得到了$\det M_\sigma = \operatorname{sgn} \sigma$（@thm:det-formula）。所以$\operatorname{sgn}(\sigma\tau) = \det(M_\sigma M_\tau) = \operatorname{sgn} \sigma \operatorname{sgn} \tau$。
3. 指数函数$x \mapsto e^x$是从$(\mathbb{R}, +)$到乘法下正实数的同态，因为$e^{x + y} = e^x e^y$。
4. 约化 $a \mapsto a \bmod n$ 是从 $\mathbb{Z}$ 到 $\mathbb{Z}/n$ 的同态。如果 $m$ 整除 $n$，则模 $m$ 的约化是从 $\mathbb{Z}/n$ 到 $\mathbb{Z}/m$ 的同态，如同上文 $\mathbb{Z}/12 \to \mathbb{Z}/4$ 所述。
5. 对于群$G$中的元素$g$，映射$k \mapsto g^k$是从$(\mathbb{Z}, +)$到$G$的同态，因为$g^{k + l} = g^k g^l$（@prop:grp-exponent-laws）。
6. 将$G$中的每一个元素映射到$H$的单位元的映射是平凡同态。如果$K$是$G$的子群，则包含映射$K \to G$是同态。
:::

大多数映射不是同态。映射$x \mapsto x + 1$在$\mathbb{Z}$上不是同态，因为$(a + b) + 1 \neq (a + 1) + (b + 1)$。映射$x \mapsto x^2$在$S_3$上也不是同态：取$a = (1\ 2)$和$b = (1\ 3)$，我们得到$(ab)^2 = (1\ 3\ 2)^2 = (1\ 2\ 3)$，但$a^2 b^2 = e$。

::: proposition prop:hom-basic (基本性质)
设$\varphi : G \to H$是一个同态。则：

1. $\varphi(e) = e$;
2. $\varphi(g^{-1}) = \varphi(g)^{-1}$，以及对每一个整数$k$的$\varphi(g^k) = \varphi(g)^k$；
3. 如果$g$的阶有限，为$m$，则$\varphi(g)$的阶整除$m$；
4. 如果$\psi : H \to K$是另一个同态，那么$\psi \circ \varphi$是同态。
:::

::: proof
1. $\varphi(e) = \varphi(ee) = \varphi(e)\varphi(e)$，消去$\varphi(e)$得$e = \varphi(e)$。
2. $\varphi(g)\varphi(g^{-1}) = \varphi(gg^{-1}) = \varphi(e) = e$，所以$\varphi(g^{-1})$是$\varphi(g)$的逆。对于$k \geq 0$，规则$\varphi(g^k) = \varphi(g)^k$可通过关于$k$的归纳法得出，而对于$k < 0$，它由情况$-k$及逆的规则推出。
3. $\varphi(g)^m = \varphi(g^m) = \varphi(e) = e$，所以$\varphi(g)$的阶整除$m$（@prop:grp-order-divides）。
4. $\psi(\varphi(ab)) = \psi(\varphi(a)\varphi(b)) = \psi(\varphi(a))\,\psi(\varphi(b))$.
:::

第三部分一次性排除了许多映射。从$\mathbb{Z}/3$到$\mathbb{Z}/4$的同态将$1$映射为一个阶同时整除3和4的元素。因此它将$1$映射为$0$，这是一个平凡同态。

## 核与像

::: definition def:hom-kernel (核与像)
设$\varphi : G \to H$是一个同态。$\varphi$的**核**是集合
$$ \ker \varphi = \{ g \in G : \varphi(g) = e \} , $$
且$\varphi$的像为集合$\operatorname{im} \varphi = \{ \varphi(g) : g \in G \}$。
:::

这些是A1中的线性映射的核与像，以$e$中的$H$代替零向量。

::: proposition prop:hom-kernel-image (核与像都是子群)
同态$\varphi : G \to H$的核是$G$的子群，它的像是$H$的子群。
:::

::: proof
我们使用@prop:cos-subgroup-test的检验法。由@prop:hom-basic可知，两个集合都包含$e$。如果$a$和$b$在核中，则$\varphi(ab^{-1}) = \varphi(a)\varphi(b)^{-1} = e$，因此$ab^{-1}$在核中。如果$\varphi(a)$和$\varphi(b)$在像中，则$\varphi(a)\varphi(b)^{-1} = \varphi(ab^{-1})$在像中。
:::

::: proposition prop:hom-injective-kernel (单射当且仅当核是平凡的。)
设$\varphi : G \to H$是一个同态，且设$a, b \in G$。则$\varphi(a) = \varphi(b)$当且仅当$a^{-1}b \in \ker \varphi$。因此，$\varphi$在$\varphi(a)$处的纤维是左陪集$a \ker \varphi$，且$\varphi$是单射当且仅当$\ker \varphi = \{e\}$。
:::

::: proof
$\varphi(a) = \varphi(b)$成立当且仅当$e = \varphi(a)^{-1}\varphi(b) = \varphi(a^{-1}b)$。由@prop:cos-cosets-partition可知，满足$a^{-1}b$在$K = \ker \varphi$中的元素$b$正是$aK$的元素。若$K = \{e\}$，则每个纤维$aK = \{a\}$恰有一个元素，因此$\varphi$是单射。若$\varphi$是单射，则只有$e$映射到$e$，所以$K = \{e\}$。
:::

所以，同态把其核的每个陪集中的元素粘合在一起，其他元素不粘合。对于有限群$G$，每个纤维有$|\ker \varphi|$个元素（@prop:cos-coset-size），并且像的每个元素对应一个纤维。所以
$$ |G| = |\ker \varphi| \cdot |\operatorname{im} \varphi| . $$ {#eq:hom-count}
在@fig:hom-fibres，$12 = 3 \cdot 4$。

::: example ex:hom-kernels (核)
1. $\det$在$\mathrm{GL}_n(\mathbb{R})$上的核是$\mathrm{SL}_n(\mathbb{R})$，即行列式为1的矩阵。像集是整个$\mathbb{R}^{\times}$，因为$\det \operatorname{diag}(c, 1, \dots, 1) = c$。
2. $\operatorname{sgn}$的核是偶排列的集合，记作$A_n$。第六章研究它。对于$n \geq 2$，像集是$\{1, -1\}$，因此由@eq:hom-count得$|A_n| = n!/2$。
3. $\exp$的核是$\{0\}$，所以$\exp$是一对一的；它是映射到正实数上的同构。
4. 约化映射$\mathbb{Z} \to \mathbb{Z}/n$的核是$n\mathbb{Z}$。
5. 如果$g$的阶为$m$，则$k \mapsto g^k$的核是$m\mathbb{Z}$；如果$g$的阶为无穷，则核是$\{0\}$。它的像是$\langle g \rangle$。
:::

::: check chk:hom-homomorphisms
1. $x \mapsto 2x$是不是从$\mathbb{Z}$到$\mathbb{Z}$的同态？它的核和像分别是什么？
2. $A \mapsto A^{\mathsf T}$是不是从$\mathrm{GL}_2(\mathbb{R})$到自身的同态？
3. 求约化$\mathbb{Z}/18 \to \mathbb{Z}/6$的核，并验证@eq:hom-count。
4. 为何不存在从$\mathbb{Z}/6$到$\mathbb{Z}/4$的满同态？
:::
