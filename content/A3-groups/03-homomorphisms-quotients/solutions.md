---
title: 答案与解法
---

## 自我检测

::: answer chk:hom-homomorphisms
1. 是的，因为$2(a + b) = 2a + 2b$。核是$\{0\}$，像是$2\mathbb{Z}$。
2. 不是。$(AB)^{\mathsf T} = B^{\mathsf T}A^{\mathsf T}$，而这通常与$A^{\mathsf T}B^{\mathsf T}$不同。取$A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$和$B = A^{\mathsf T}$，有$(AB)^{\mathsf T} = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$，但$A^{\mathsf T}B^{\mathsf T} = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$。
3. 核是 $\{0, 6, 12\}$，像就是整个 $\mathbb{Z}/6$。然后 $18 = 3 \cdot 6$。
4. 由@eq:hom-count可知，像的阶整除6。一个满射映射的像的阶为4，而4不能整除6。
:::

::: answer chk:hom-automorphisms
1. $U(6) = \{1, 5\}$，所以$\operatorname{Aut}(\mathbb{Z}/6) = \{\mu_1, \mu_5\}$：恒等映射和$a \mapsto -a$。
2. 对$\sigma = (1\ 2\ 3\ 4)$，把$(1\ 3)$中的每个$i$替换为$\sigma(i)$：结果是$(2\ 4)$。
3. 由@prop:hom-basic的第3部分可知，$\varphi(g)$的阶整除$g$的阶，对$\varphi^{-1}$应用此结论，可得$g$的阶整除$\varphi(g)$的阶。
4. 对所有的$g$和$x$都有$gxg^{-1} = x$，所以每个$c_g$都是恒等映射，并且$\operatorname{Inn}(G) = \{\mathrm{id}\}$。
:::

::: answer chk:hom-normal
1. $\langle r^2 \rangle$是中心，所以它是正规子群。$\langle s \rangle$不是正规子群：$rsr^{-1} = r^2 s$。
2. 它在$Q_8$中指数为2，因此由@prop:hom-index-two可知它是正规子群。
3. $gNg^{-1}$是$N$在自同构$c_g$下的像，因此是一个含有$|N|$个元素的子群。它必为$N$。
:::

::: answer chk:hom-quotients
1. 记 $N = \{0, 4, 8\}$。陪集 $N$、$1 + N$、$2 + N$ 和 $3 + N$ 的加法与 $\mathbb{Z}/4$ 中的 $0, 1, 2, 3$ 相同：例如 $(3 + N) + (2 + N) = 5 + N = 1 + N$。
2. $k \cdot 0.75$第一次取到整数值是在$k = 4$时，因此阶为4。对于无理数$x$，当$k \neq 0$时，$kx$永远不是整数，所以$x + \mathbb{Z}$的阶为无穷。
3. 取$N = \{1, -1\}$，则$(iN)(jN) = ijN = kN$，且每个陪集的平方都是$N$，因为$i^2 = j^2 = k^2 = -1$。所以$Q_8/N$是克莱因四元群。
:::

::: answer chk:hom-first-isomorphism
1. 映射$z \mapsto \lvert z \rvert$是从$\mathbb{C}^{\times}$到正实数的同态，因为$\lvert zw \rvert = \lvert z \rvert \lvert w \rvert$和$\lvert r \rvert = r$对$r > 0$成立。它的核是圆$\{z : \lvert z \rvert = 1\}$。
2. 不对。阿贝尔群的像仍是阿贝尔群，因为$\varphi(a)\varphi(b) = \varphi(ab) = \varphi(ba) = \varphi(b)\varphi(a)$，而$S_3$不是阿贝尔群。
3. 核是 $\{(a, -a)\} = \langle (1, -1) \rangle$，且映射是满射。所以 $(\mathbb{Z} \times \mathbb{Z})/\langle (1, -1) \rangle \cong \mathbb{Z}$。
:::

::: answer chk:hom-correspondence
1. 子群 $d\mathbb{Z}$ 有 $d \mid 12$：$\mathbb{Z}$、$2\mathbb{Z}$、$3\mathbb{Z}$、$4\mathbb{Z}$、$6\mathbb{Z}$ 和 $12\mathbb{Z}$。它们对应于 $\langle d \rangle$ 的 $\mathbb{Z}/12$ 的子群。
2. $H + N = 6\mathbb{Z} + 4\mathbb{Z} = 2\mathbb{Z}$和$H \cap N = 12\mathbb{Z}$。该定理给出$2\mathbb{Z}/4\mathbb{Z} \cong 6\mathbb{Z}/12\mathbb{Z}$，两个阶为2的群。
3. $G/N$的阶为素数5，所以它只有平凡子群和它自身这两个子群（@thm:cos-lagrange）。因此，包含$N$的子群有两个：$N$和$G$。
:::

::: answer chk:hom-abelianization
1. $[a, b] = aba^{-1}b^{-1} = aa^{-1}bb^{-1} = e$.
2. $(1\ 2\ 3)$是换位子$[(1\ 2), (1\ 3)]$，而到阿贝尔群的同态把每个换位子都映射为单位元。
3. $Q_8/Q_8'$是克莱因四元群$\{N, iN, jN, kN\}$。由@prop:hom-abelianization的第3部分，从$Q_8 \to \mathbb{Z}/2$出发的同态与从$V_4$出发的同态一一对应。从$V_4$到$\mathbb{Z}/2$的同态由$iN$和$jN$的像决定，这两个像可以任取，所以共有4个。非平凡同态的核分别是$\langle i \rangle$、$\langle j \rangle$和$\langle k \rangle$。
:::

::: answer chk:hom-linear
1. 核是平面 $x + y + z = 0$，其陪集是平行平面 $x + y + z = c$。根据第一个同态基本定理，$\mathbb{R}^3/\ker T \cong \mathbb{R}$，平面 $x + y + z = c$ 映射到 $c$。
2. 有$8/2 = 4$个元素。它是$\mathbb{Z}/2$上的向量空间，维数为2。
:::

## 习题

::: solution exr:hom-test-maps
1. 是的：$3(a + b) = 3a + 3b$。
2. 是的：$\lvert xy \rvert = \lvert x \rvert \lvert y \rvert$。
3. 否：$(1 + 1)^2 = 4$，但$1^2 + 1^2 = 2$。
4. 否：$(AB)^{-1} = B^{-1}A^{-1}$，当$A$和$B$不交换时，它与$A^{-1}B^{-1}$不同。例如，@chk:hom-homomorphisms中的矩阵就是这种情况。
5. 是的：3 整除 6，因此 $a \bmod 3$仅依赖于 $a \bmod 6$，且约简保持加法性质。
6. 否：它把$e$映到$(1\ 2)$，这违反了@prop:hom-basic。
:::

::: solution exr:hom-kernels-images
1. $4x \equiv 0 \pmod 6$当且仅当$3 \mid x$，所以核是$3\mathbb{Z}$。像是$\{0, 2, 4\}$。
2. 核是圆$\lvert z \rvert = 1$，像为正实数。
3. 这个映射是商映射$D_4 \to D_4/\langle r \rangle$，其中两个陪集分别命名为$1$和$-1$，因此它是一个同态。核是$\langle r \rangle$，像为$\{1, -1\}$。
4. $3x \equiv 0 \pmod{12}$当且仅当$4 \mid x$，所以核是$\{0, 4, 8\}$。像是$\{0, 3, 6, 9\}$，并且$12 = 3 \cdot 4$。
:::

::: solution exr:hom-normal-d4
正规的有：$\{e\}$和$D_4$；中心$\{e, r^2\}$；以及三个指数为2的4阶子群$\langle r \rangle$、$\{e, r^2, s, r^2 s\}$和$\{e, r^2, rs, r^3 s\}$。这样一共六个。四个2阶子群$\langle r^k s \rangle$不是正规子群，因为$r(r^k s)r^{-1} = r^{k+2}s$是另一个反射。
:::

::: solution exr:hom-aut-z8
$U(8) = \{1, 3, 5, 7\}$，所以自同构是$\mu_1, \mu_3, \mu_5, \mu_7$，并且$\mu_a \mu_b = \mu_{ab}$。因为$3^2 = 9$、$5^2 = 25$和$7^2 = 49$模8都等于$1$，所以每个$\mu_k$都是自身的逆。集合$\{\mu_3, \mu_5, \mu_7\}$中两个不同元素的乘积是第三个元素：$3 \cdot 5 = 15 \equiv 7$，$3 \cdot 7 = 21 \equiv 5$，$5 \cdot 7 = 35 \equiv 3$。这是$V_4$的乘法表。$\mathbb{Z}/4$有一个4阶元，而这个群没有，所以它们不同构。
:::

::: solution exr:hom-center-dn
一个元素是中心元素，当且仅当它与生成元$r$和$s$可交换。一个旋转$r^k$与$r$和$sr^k = r^{-k}s$可交换，因此$r^k$与$s$可交换当且仅当$r^{2k} = e$，即当且仅当$n \mid 2k$。当$n$为奇数时，这意味着$r^k = e$。当$n$为偶数时，这意味着$k \equiv 0$或$k \equiv n/2 \pmod n$。一个反射$r^k s$不与$r$可交换，因为$r(r^k s)r^{-1} = r^{k+2}s \neq r^k s$对$n \geq 3$成立。
:::

::: solution exr:hom-z2-mod-diagonal
映射$(a, b) \mapsto a - b$是从$\mathbb{Z} \times \mathbb{Z}$到$\mathbb{Z}$的满同态，其核为$\{(a, a)\} = \langle (1, 1) \rangle$。第一个同构定理得出该结论。对于第二部分，$(a, b) \mapsto (a \bmod 2, b)$是到$\mathbb{Z}/2 \times \mathbb{Z}$的满同态，其核为$\langle (2, 0) \rangle$，因此商群为$\mathbb{Z}/2 \times \mathbb{Z}$。
:::

::: solution exr:hom-center-cyclic-quotient
设$Z = Z(G)$，并设$gZ$生成$G/Z$。$G$的每个元素都在某个陪集$g^k Z$中，所以它的形式是$g^k z$，其中$z$在$Z$中。这样的两个元素可交换：$g^k z \, g^l w = g^{k+l} zw = g^l w \, g^k z$，因为$z$和$w$与所有元素可交换。如果$|G| = 8$且$|Z| = 4$，那么$G/Z$的阶为2，从而是循环群，所以$G$是阿贝尔群，且$Z = G$的阶为8，矛盾。
:::

::: solution exr:hom-commutator-dn
由@ex:hom-commutators，$D_n'$包含$r^2$，所以它包含$\langle r^2 \rangle$。反之，$\langle r^2 \rangle$是正规子群：它是循环群$\langle r \rangle$的子群，且$s r^{2} s^{-1} = r^{-2}$。在商群中，$r$和$s$的陪集可交换，因为$rs = sr^{-1} = sr \cdot r^{-2}$。它们生成商群，所以商群是阿贝尔群，由@prop:hom-abelianization得$D_n' \subseteq \langle r^2 \rangle$。当$n$为奇数时，$r^2$生成$\langle r \rangle$，所以$D_n/D_n'$的阶为2。当$n$为偶数时，$\langle r^2 \rangle$的阶为$n/2$，且$D_n/D_n'$的阶为4。
:::

::: solution exr:hom-homs-z6-z4
1. 同态$\varphi$由$x = \varphi(1)$决定，并且$6x = \varphi(6 \cdot 1) = 0$在$\mathbb{Z}/4$中成立。因此$x$是$0$或$2$。由第2部分，两者都成立。
2. 同态由$x = \varphi(1)$决定，$x$必须满足$mx \equiv 0 \pmod n$。反之，这样的$x$给出良定义的映射$a \mapsto ax$，因为$a \equiv a' \pmod m$推出$ax \equiv a'x \pmod n$。设$d = \gcd(m, n)$。那么$n \mid mx$当且仅当$n/d$整除$(m/d)x$，即当且仅当$n/d$整除$x$，因为$m/d$和$n/d$互素。在$\mathbb{Z}/n$中，$n/d$的倍数共有$d$个。
:::

::: solution exr:hom-quotient-table
1. 建立表格时用`cayley.Closure`，子群用`subgroups.Generated`，然后调用`quotient.Table`。它返回6个陪集，每个陪集有4个元素。表格不对称，所以$S_4/V$不是阿贝尔群；该软件的测试检查了这一点。
2. 由@ex:hom-s4-mod-v，每个陪集恰好含有一个固定4的置换，且$\sigma$的陪集具有$\sigma$在$S_3$中的阶。所以阶是$1, 2, 2, 2, 3, 3$。一个具有这些阶的6阶非阿贝尔群是$S_3$，@ex:hom-s4-mod-v证明了这一点。
3. $\langle r \rangle$的指数为2，所以商群有两个陪集，即旋转和反射，其乘法表是$\mathbb{Z}/2$的乘法表。
:::

::: solution exr:hom-correspondence-proof
设$H \supseteq N$是一个子群。那么，$\pi(H)$是一个子群，因为它是某个同态限制在$H$（@prop:hom-kernel-image）上的像。设$\bar H \le G/N$。如果$\pi(a)$和$\pi(b)$都在$\bar H$中，那么$\pi(ab^{-1}) = \pi(a)\pi(b)^{-1}$也在其中。因此，$\pi^{-1}(\bar H)$是一个子群，并且它包含$N = \pi^{-1}(\{N\})$。

这两个映射互逆。因为$\pi$是满射，所以$\pi(\pi^{-1}(\bar H)) = \bar H$。反过来，$\pi^{-1}(\pi(H))$是所有满足$aN = hN$的$a$组成的集合，其中$h$在$H$中取某个值；这个集合就是$HN = H$，因为$N \subseteq H$。由定义，两个映射都保持包含关系。

关于指数：把陪集$aH$映到$H/N$在$G/N$中的陪集$\pi(a)\pi(H)$。现在$aH = bH$当且仅当$a^{-1}b \in H$，当且仅当$\pi(a^{-1}b) \in \pi(H)$，因为$H = \pi^{-1}(\pi(H))$。所以这个映射是良定义的单射；又因为$\pi$是满射，它也是满射。

关于正规性：如果$H$是正规子群，那么$\pi(g)\pi(h)\pi(g)^{-1} = \pi(ghg^{-1}) \in \pi(H)$。反之，如果$\pi(H)$是正规子群，那么$\pi(ghg^{-1}) \in \pi(H)$，所以$ghg^{-1} \in \pi^{-1}(\pi(H)) = H$。
:::

::: solution exr:hom-second-proof
$HN$是一个子群：它包含$e$；一个乘积是$hn \cdot h'n' = hh' \cdot (h'^{-1}nh')n'$，位于$HN$中，因为$N$是正规子群；一个逆元是$(hn)^{-1} = h^{-1} \cdot (hn^{-1}h^{-1})$，位于$HN$中。$N$在$HN$中是正规的，因为它在$G$中是正规的。设$\psi : H \to HN/N$，$\psi(h) = hN$。这是一个同态，是商映射限制在$H$上的部分。它是满射，因为$hnN = hN$。它的核是$\{h \in H : h \in N\} = H \cap N$，因此在$H$中是正规的。第一个同构定理给出$H/(H \cap N) \cong HN/N$。
:::

::: solution exr:hom-inner-center
映射$g \mapsto c_g$是从$G$到$\operatorname{Inn}(G)$的满同态，由@sec:hom-automorphisms可知它的核是$Z(G)$。第一个同构定理给出$G/Z(G) \cong \operatorname{Inn}(G)$。由@ex:hom-quotients得$\operatorname{Inn}(D_4) \cong D_4/\{e, r^2\}$，即克莱因四元群，并且$\operatorname{Inn}(S_3) \cong S_3/\{e\} \cong S_3$。
:::

::: solution exr:hom-aut-cyclic-proof
每个$\mu_k$都是同态，因为$k(a + b) = ka + kb$。如果$k$可逆，逆元为$l$，那么$\mu_l$是$\mu_k$的逆，所以$\mu_k$是自同构。又因为$\mu_k \mu_l = \mu_{kl}$，所以$k \mapsto \mu_k$是从$U(n)$到$\operatorname{Aut}(\mathbb{Z}/n)$的同态。它是单射，因为$\mu_k(1) = k$。它是满射：设$\varphi$是自同构，且$k = \varphi(1)$。由@prop:hom-basic得$\varphi(a) = \varphi(a \cdot 1) = ak$，所以$\varphi = \mu_k$。因为$\varphi$是满射，$k$生成$\mathbb{Z}/n$，由@cor:cos-generators得$\gcd(k, n) = 1$，所以$k$可逆。
:::

::: solution exr:hom-no-onto-q8-z4
假设$\varphi : Q_8 \to \mathbb{Z}/4$是满射。由@eq:hom-count可知核的阶为2。在$Q_8$中，唯一阶为2的元素是$-1$，所以核是$\{1, -1\}$。由第一同构定理得$\mathbb{Z}/4 \cong Q_8/\{1, -1\}$。但$Q_8/\{1, -1\}$中的每个元素平方后都等于单位元（@chk:hom-quotients），而$1$在$\mathbb{Z}/4$中不满足这一点。矛盾。
:::

::: solution exr:hom-squares
一个平方的共轭仍是平方：$gx^2g^{-1} = (gxg^{-1})^2$。所以用$g$作共轭，会把$G^2$的生成元映到$G^2$中，于是$G^2$是正规子群，正如@prop:hom-abelianization的证明中那样。在$G/G^2$中，$(aG^2)^2 = a^2G^2 = G^2$，所以每个元素都是自己的逆元。每个元素都是自身逆元的群是阿贝尔群：$ab = (ab)^{-1} = b^{-1}a^{-1} = ba$。所以$G/G^2$是阿贝尔群，并且由@prop:hom-abelianization可得$G' \subseteq G^2$。
:::

::: solution exr:hom-noether-operators
1. 如果 $x + N = x' + N$，那么 $x - x' \in N$，因此 $\omega x - \omega x' = \omega(x - x') \in \omega N \subseteq N$。
2. 若$\varphi(x) = 0$，则$\varphi(\omega x) = \omega\varphi(x) = \omega 0 = 0$。若$y = \varphi(x)$，则$\omega y = \varphi(\omega x)$在像中。同构$\bar\varphi$满足$\bar\varphi(\omega(x + K)) = \bar\varphi(\omega x + K) = \varphi(\omega x) = \omega\varphi(x)$，其中$K = \ker \varphi$。
3. 对$\Omega$-子群$H$和$N$，它们的和$H + N$与交$H \cap N$都是$\Omega$-子群，而@exr:hom-second-proof的映射$H \to (H + N)/N$是$\Omega$-映射。对$K \subseteq N$，@thm:hom-third-isomorphism的映射$M/K \to M/N$是$\Omega$-映射。在每种情况下，第2部分都说明这个同构是$\Omega$-映射。
4. 当$\Omega$为空时，考虑所有子群。对于域$F$作用于$V$，考虑子空间，这些定理就成为 A2 第2章中的定理。对于$\Omega = \{T\}$，考虑满足$T(W) \subseteq W$的子空间$W$，即 A2 第4章中的不变子空间。
:::
