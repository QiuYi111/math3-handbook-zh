---
title: 练习
---

::: exercise exr:solv-derived-small {level=1}
求$S_3$、$D_4$和$Q_8$的导出列。对每个群，给出各项的阶和导出长度。
:::

::: exercise exr:solv-which-solvable {level=1}
下列群中哪些是可解的？对每一个给出理由。

1. $\mathbb{Z}/7 \times S_4$.
2. $S_3 \times A_5$.
3. $D_{10}$.
4. $\mathrm{GL}_2(\mathbb{F}_2)$.
5. $A_6$.
:::

::: exercise exr:solv-central-d4 {level=1}
求$D_4$的下中心列和上中心列。验证两者用到相同的子群，并求$D_4$的幂零类。
:::

::: exercise exr:solv-abelian-class {level=1}
证明：一个群是阿贝尔群当且仅当它的幂零类至多为1。哪些群的幂零类为0？
:::

::: exercise exr:solv-dihedral {level=2}
证明对任意$n \geq 3$都有$D_n' = \langle r^2 \rangle$。分别求$n$为奇数和$n$为偶数时$D_n'$的阶，并证明$D_n$的导出长度为2。
:::

::: exercise exr:solv-p2q {level=2}
1. 利用@cor:solv-pq证明：阶为12、18、20或45的群都是可解的。
2. 对$\mathbb{Z}/12$、$D_6$和$A_4$中的每一个，说明哪些西罗子群是正规的。
:::

::: exercise exr:solv-s4-series {level=2}
手算求$S_4$的导出列。

1. 证明$[(1\ 2), (1\ 3)]$是一个3-循环，并由此得出$S_4' \supseteq A_4$。为什么$S_4' \subseteq A_4$？
2. 证明$[(1\ 2\ 3), (1\ 2\ 4)] \in V$，并由此得出$A_4' = V$。
:::

::: exercise exr:solv-heisenberg-class {level=2}
设$H_p$是模$p$的海森堡群，其乘法为@eq:solv-heisenberg。

1. 证明对$n \geq 1$有$(a, b, c)^n = (na, \; nb + \tbinom{n}{2} ac, \; nc)$。
2. 设$p$是奇数，证明除$e$外的每个元素的阶都是$p$。
3. 证明$H_2$有一个4阶元。阶为8的群中，哪一个是$H_2$？
:::

::: exercise exr:solv-upper-d8 {level=2}
设$D_8$是正八边形的对称群，其中$r$是8阶旋转，$s$是一个反射。

1. 证明$Z(D_8) = \{e, r^4\}$。
2. 求$Z_2$和$Z_3$，并验证$Z_3 = D_8$。
3. 与@ex:solv-dihedral的下中心列比较。
:::

::: exercise exr:solv-generate-s5 {level=2}
设$\sigma$是一个5-循环，$\tau$是$S_5$中的一个对换。

1. 证明$\sigma$的某个幂是一个5-循环，它把一个$\tau$中的点映到另一个点。重新标号，使这个幂为$(1\ 2\ 3\ 4\ 5)$，且$\tau = (1\ 2)$。
2. 利用@exr:alt-two-generators得出：$\sigma$和$\tau$生成$S_5$。
3. 证明$(1\ 2\ 3\ 4)$和$(1\ 3)$不能生成$S_4$。论证中哪一部分不成立？
:::

::: exercise exr:solv-compute {level=2 compute=true}
使用`solvable`包中的@alg:solv-derived-series。

1. 求由$(1\ 2\ 3\ 4\ 5)$和$(1\ 2\ 4\ 3)$生成的群的导出列和下中心列。它可解吗？它是幂零群吗？
2. 对由$(1\ 2\ 3\ 4\ 5\ 6\ 7)$和$(1\ 2\ 4)(3\ 6\ 5)$生成的群做同样的事。
3. 用程序证明：3-循环$(1\ 2\ 3)$、$(2\ 3\ 4)$和$(3\ 4\ 5)$生成的群等于它自己的换位子群。这是哪个群？
:::

::: exercise exr:solv-series-proof {level=3}
本题证明@thm:solv-closure的第1和第2部分，把导出列换成任意列。设$G = G_0 \supseteq \dots \supseteq G_n = \{e\}$是一个因子为阿贝尔群的次正规列。

1. 设$H$是$G$的一个子群。证明$H \cap G_{i+1}$在$H \cap G_i$中是正规子群，且$(H \cap G_i)/(H \cap G_{i+1})$与$G_i/G_{i+1}$的一个子群同构。使用第一个同态基本定理（@thm:hom-first-isomorphism）。
2. 设$N$是$G$的一个正规子群。证明像$G_i N / N$构成$G/N$的一个次正规列，其因子是$G_i/G_{i+1}$的商群。
:::

::: exercise exr:solv-order-p-cubed {level=3}
设$G$是一个阶为$p^3$的非阿贝尔群，其中$p$为素数。

1. 证明$|Z(G)| = p$。利用@prop:act-p-group-center和@exr:hom-center-cyclic-quotient。
2. 证明$G' = Z(G)$，并由此得出$G$的幂零类为2。
3. 检查$D_4$、$Q_8$以及海森堡群$H_p$。
:::

::: exercise exr:solv-maximal-normal {level=3}
设$G$为一个有限的幂零群，设$M$为一个极大子群：$M \neq G$，且没有子群严格位于$M$与$G$之间。

1. 使用@prop:solv-normalizers-grow证明$M$是$G$的正规子群。
2. 证明$G/M$的阶为素数。
3. 找出一个不是正规的$S_3$的最大子群。
:::

::: exercise exr:solv-every-order {level=3}
设$G$是一个有限幂零群，且$d$整除$|G|$。证明$G$有一个阶为$d$的子群。利用@thm:solv-finite-nilpotent和@prop:jh-p-group-series。举一个例子说明：可解群$A_4$没有某个阶整除12的子群。
:::

::: exercise exr:solv-below-sixty {level=3}
假定伯恩赛德定理成立（@thm:solv-burnside）。

1. 列出满足$n < 60$且至少有三个不同素因子的阶。
2. 设$|G| = 30$。通过计数元素，证明$n_3 = 1$或$n_5 = 1$。由此得出$G$可解。
3. 设$|G| = 42$。证明$n_7 = 1$，并由此得出$G$可解。
4. 推出：阶小于60的每一个群都是可解群。
:::

::: exercise exr:solv-burnside-proof {level=4 source=burnside1904}
伯恩赛德的证明分为两部分。第一部分需要用到特征标，内容如下引理：若有限群$G$有一个含$p^k$个元素的共轭类，其中$p$是素数且$k \geq 1$，则$G$不是单群。假设该引理成立，设$|G| = p^a q^b$，其中$p \neq q$是素数且$a, b \geq 1$。

1. 设$Q$为一个Sylow$q$子群，$z \neq e$是$Z(Q)$中的一个元素。证明$z$的共轭类的大小能整除$p^a$。
2. 如果$z$所在的共轭类只有一个元素，证明$Z(G) \neq \{e\}$。在两种情况下都得出$G$不是单群。
3. 对$|G|$用数学归纳法证明@thm:solv-burnside，利用@thm:solv-closure。
:::

::: exercise exr:solv-hall {level=4 source=hall1928}
霍尔证明了：阶为$mn$的有限可解群，若满足$\gcd(m, n) = 1$，则有一个阶为$m$的子群。

1. 验证$G = A_4 \times \mathbb{Z}/5$（阶为60的情形）：找出阶为12、15和20的子群。
2. 证明$A_5$没有阶为20的子群。设$H$是一个阶为20的子群，令$A_5$作用于$H$的三个左陪集上。证明此作用的核是一个非$\{e\}$和非$A_5$的正规子群。
3. 同样地，证明$A_5$没有阶为15的子群。为什么这不违背霍尔定理？
:::

::: exercise exr:solv-twice-odd {level=4 source=feitthompson1963}
设$G$是一个阶为$2m$且$m$为奇数的群。

1. 设$G$通过左乘作用于自身，得到同态$G \to S_{2m}$（凯莱定理）。证明2阶元$t$表现为$m$个不相交对换的乘积。
2. 由此得出：表现为偶置换的元素构成一个阶为$m$的正规子群。
3. 使用@thm:solv-feit-thompson和@thm:solv-closure证明$G$是可解的。
:::
