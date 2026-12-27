---
title: 答案与解法
---

## 自查

::: answer chk:lexh-opening
1. $H_0(C) = \mathbb{Z}/3$，$H_1(C) = 0$。模$2$时，映射$3$是同构，所以$C/2C$的同调是$0$。模$3$时，该映射是$0$，所以$C/3C$在两个次数上的同调都是$\mathbb{Z}/3$。
2. 秩给出$1 - 0 + 0 = 1$，维数给出$1 - 1 + 1 = 1$。由@prop:chcx-euler，两者都是各项秩的交错和：$C_i$的秩等于$C_i/2C_i$的维数。
:::

::: answer chk:lexh-sequence
1. 它是$0$。取$a = 0$。这是$H^i(C)$处正合性的一部分。
2. $\delta\colon H^i(C) \to H^{i+1}(A)$对每一个$i$都是同构的，因为它的邻居是$0$。
3. 三个复形都无环，所以$\delta$是态射$0 \to 0$。
:::

::: answer chk:lexh-bockstein
1. 由@eq:lexh-bockstein、$H^3(C/4C) \cong (\mathbb{Z}/6)/4(\mathbb{Z}/6)$和$H^2(C/4C) \cong {}_4(\mathbb{Z}/6) = \{0, 3\}$可知。两者阶均为$\gcd(4, 6) = 2$。其余群为$0$。
2. 否则 $n\colon C \to C$ 不是单射。对于 $C = \mathbb{Z}/2$ 和 $n = 2$ 我们有 $C/2C = C$，所以 $H^{-1}(C/2C) = 0$。但 ${}_2H^0(C) = \mathbb{Z}/2$。
3. $dc = 4 \cdot 1$，所以 $\delta[c] = 1$，且 $\delta\colon \mathbb{Z}/4 \to \mathbb{Z}/4$是同构。约化 $\mathbb{Z}/4 \to H^1(C/4C) = \mathbb{Z}/4$也是同构。因此 $\beta$是同构。
:::

::: answer chk:lexh-cone
1. 它们是$A[1]$和$A$。
2. $\operatorname{cone}(f)$在次数$-2, -1, 0$上是$\mathbb{Z} \xrightarrow{-2} \mathbb{Z} \to \mathbb{Z}/2$。它无环。它不是可缩的，因为$f$不是同伦等价。也可以直接看出：到$\mathbb{Z}/2$的满射没有截面。
3. 于是$d^2(a, b) = (0,\ fda + dfa) = (0,\ 2fda)$，而这通常不等于$0$。
:::

::: answer chk:lexh-ses-cone
1. 它是$0$。商$B/f(A)$拟同构于$\operatorname{cone}(f)$，而后者无环。
2. $\theta = rds = rsd = 0$，所以在阿贝尔情形下$\delta = 0$。
3. 当$A = 0$时，柱是$B$。当$B = 0$时，它是$\operatorname{cone}(1_A)$，只差各项的顺序和一个符号：各项是$A^i \oplus A^{i+1}$和$d(a, a') = (da - a',\ -da')$。它是可缩的，因为它同伦等价于$B = 0$。
:::

::: answer chk:lexh-rotation
1. 这里$f\colon 0 \to B$、$\operatorname{cone}(f) = B$和$\iota = 1_B$。定理说$\operatorname{cone}(1_B)$同伦等价于$0$。
2. $[\mathbb{Z}, C[i]] = H^i(C)$。所以它是$0 \to H^{-1}(\operatorname{cone}(f)) \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to H^0(\operatorname{cone}(f)) \to 0$。
3. 取$X = A$和$n = 0$。复合$[A, A] \to [A, B] \to [A, \operatorname{cone}(f)]$是$0$，它把$1_A$映到$\iota f$。同伦是$s(a) = (a, 0)$：$ds(a) + sd(a) = (-da, fa) + (da, 0) = (0, fa)$。
:::

::: answer chk:lexh-mayer-vietoris
1. 于是$P = \ker f$与$f$是满射。我们得到$0 \to \ker f \to B \to D \to 0$的长正合序列。
2. 现在将$z = b - c$与$b = -e_{02}$和$c = -(e_{01} + e_{12})$相乘。所以有$db = v_0 - v_2$和$\delta[z] = [v_0 - v_2]$。这个类的符号改变了。
3. 由长正合序列可知，对所有$i$，有$H^i(A) \cong H^i(B)$和$H^i(C/A) \cong H^i(C/B)$。
:::

## 习题

::: solution exr:lexh-mod-three
商$H^0(C)/3H^0(C)$是$\mathbb{Z}/3 \oplus \mathbb{Z}/3$，且${}_3H^0(C) = \{0, 3, 6\} \cong \mathbb{Z}/3$。由@eq:lexh-bockstein，$H^0(C/3C) \cong (\mathbb{Z}/3)^2$，因为${}_3H^1(C) = 0$，以及$H^{-1}(C/3C) \cong \mathbb{Z}/3$。其余各群都是$0$。
:::

::: solution exr:lexh-zero-map
对于$f = 0$，微分是$d(a, b) = (-da, db)$。这是$A[1] \oplus B$的微分。在@eq:lexh-cone-long中，态射$H(f)$是$0$，所以该序列分解为短正合序列$0 \to H^i(B) \to H^i(A[1]) \oplus H^i(B) \to H^{i+1}(A) \to 0$，带有包含映射和投影。
:::

::: solution exr:lexh-cone-iso
设$h(a, b) = (f^{-1}b, 0)$。则$dh(a, b) = (-df^{-1}b,\ b)$，且$hd(a, b) = (f^{-1}(fa + db),\ 0) = (a + df^{-1}b,\ 0)$。和为$(a, b)$。
:::

::: solution exr:lexh-acyclic-term
所有$H^i(A)$都为零。因此，对每个$i$，$H^i(B) \to H^i(C)$都是同构，而$B \to C$是拟同构。若仅$H^0(A)$可能非零，则对$i \neq -1, 0$，有$H^i(B) \cong H^i(C)$，并且存在正合序列$0 \to H^{-1}(B) \to H^{-1}(C) \to H^0(A) \to H^0(B) \to H^0(C) \to 0$。
:::

::: solution exr:lexh-natural
设$c\colon X \to C^i$是上循环，并按@eq:lexh-chase选取$p$、$b$和$a$。记$f'$和$g'$为第二个序列的态射。则$\gamma c$是$C'$的上循环，$g'\beta b = \gamma gb = \gamma cp$，且$f'\alpha a = \beta fa = \beta db = d\beta b$。由第二个序列的@prop:lexh-delta-formula，得$\delta'[\gamma c]p = [\alpha a] = H(\alpha)[a] = H(\alpha)\delta[c]p$。由于$p$是满射，故$\delta' H(\gamma)[c] = H(\alpha)\delta[c]$。将$Z^i(C)$包含到$c$中，其类是满射，于是结论得证。其他方块都是交换的，因为$H^i$是函子。
:::

::: solution exr:lexh-homotopic-cones
1. 我们计算$du(a, b) = (-d\alpha a,\ f'\alpha a + d\beta b + dta)$和$ud(a, b) = (-\alpha da,\ \beta fa + \beta db - tda)$。第一个分量相同。第二个分量的差为$(\beta f - f'\alpha - dt - td)a = 0$。另外有$u(0, b) = (0, \beta b)$，且$u(a, b)$的第一个分量是$\alpha a$。
2. 设$f - f' = dt + td$。取$\alpha = 1$和$\beta = 1$。则$u(a, b) = (a,\ b + ta)$是态射$\operatorname{cone}(f) \to \operatorname{cone}(f')$，而$(a, b) \mapsto (a,\ b - ta)$是它在每一度上的逆。
:::

::: solution exr:lexh-composite
含$\alpha = e$和$\beta = 1_B$的方块是交换的，因为$1_B \circ (fe) = f \circ e$。所以由@exr:lexh-homotopic-cones与$t = 0$，$u(a', b) = (ea', b)$是态射$\operatorname{cone}(fe) \to \operatorname{cone}(f)$。对每个$X$，它给出$fe$与$f$的长正合序列@eq:lexh-hom-out之间的态射。它在含有$A'$和$A$的项上为$[X, e[n]]$，在含有$B$的项上为恒等映射，并且这些都是双射。由五项引理，对每个$X$，$[X, \operatorname{cone}(fe)] \to [X, \operatorname{cone}(f)]$都是双射。由米田引理，$u$是$\mathsf{K}(\mathcal{A})$中的同构。对于$gf$，使用$\alpha = 1_A$和$\beta = g$，同理得$u(a, b) = (a, gb)$。
:::

::: solution exr:lexh-euler
1. 在长正合序列中，每个群都位于另外两个复形的两个群之间。因此$\dim H^i(B) \leq \dim H^i(A) + \dim H^i(C)$，对其余两个复形也有类似的界限。这就给出了有限性。于是长正合序列是有限维空间的有界正合复形。将$H^i(A)$、$H^i(B)$和$H^i(C)$分别置于次数$3i$、$3i + 1$和$3i + 2$。由@prop:chcx-euler，维数的交错和是$0$。由于$(-1)^{3i} = (-1)^i$，这意味着$\chi(A) - \chi(B) + \chi(C) = 0$。
2. 将第1部分应用于@eq:lexh-cone-ses。我们得到$\chi(A[1]) = \sum_i (-1)^i \dim H^{i+1}(A) = -\chi(A)$。
:::

::: solution exr:lexh-filtered
1. 记$u_j\colon A_j \to B_j$和$v_j\colon B_j \to C_j$，并记$u$、$v$为余极限。模的余极限的底层集合就是集合的余极限，因此@prop:lim-filtered-set适用。有$vu = 0$，因为$\operatorname{colim} A_j$的每个元素都来自某个$A_j$。设$y \in \operatorname{colim} B_j$满足$v(y) = 0$。它来自某个$y_j \in B_j$，而在某个态射$j \to k$下，$v_j(y_j)$在某个$C_k$中变为$0$。设$y_k$是$y_j$在$B_k$中的像。则$v_k(y_k) = 0$，所以$y_k = u_k(x_k)$，且对$x_k$的类$x$有$y = u(x)$。
2. 函子$J \to \mathsf{Mod}_R$构成一个阿贝尔范畴，其中正合性在每个$j$（@prop:abc-functor-category）处检验。由第1部分，从该范畴到$\mathsf{Mod}_R$的函子$\operatorname{colim}$是正合的。函子$j \mapsto C_j$是函子范畴中的复形，其上同调为$j \mapsto H^i(C_j)$。因此@prop:chcx-exact-functors给出该同构。
3. 短正合序列的余极限是短正合序列，由第1部分可知，第2部分确定了各群。对于$\delta$，对从指标为$j$的序列到余极限的态射使用@prop:lexh-natural。因此余极限的$\delta$在每个来自某个$H^i(C_j)$的类上都与$\delta_j$的余极限一致，而这些就是全部类。
:::

::: solution exr:lexh-two-of-three
由@prop:lexh-natural，该态射给出两个长正合序列的交换图。设$\alpha$和$\gamma$是拟同构。五项$H^{i-1}(C)$、$H^i(A)$、$H^i(B)$、$H^i(C)$、$H^{i+1}(A)$在除中间一项外的所有位置都有同构，因此@thm:chcx-five给出中间一项的同构。另外两种情形则用$H^i(C)$周围与$H^i(A)$周围的五个相邻项。

以$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$在度$0$、三个群都乘以$2$为例。它在$\mathbb{Z}/2$上为$0$，并把$1$送到$\mathbb{Z}/4$中的$2$。
:::

::: solution exr:lexh-not-split
1. 设$s'$和$r'$是另一种选择。则$g(s' - s) = 0$，所以$s' - s = fr(s' - s) = fu$，其中$u = rs'$。由$fr' = 1 - s'g = fr - fug$得$r' = r - ug$。反之，这些公式满足@eq:lexh-split：例如$r's' = rs + rfu - ugs - ugfu = u - u = 0$。由@eq:lexh-ds，$f\theta' = ds' - s'd = f\theta + f(du - ud)$，所以$\theta' = \theta + du - ud$。
2. 由@eq:lexh-ds，$s'$与$d$交换当且仅当$\theta' = 0$，即当且仅当$\theta = -(du - ud) = d_{A[1]}u + ud$。这说明$u$看作一族$C^i \to A[1]^{i-1}$，是从$0$到$\theta$的同伦。
3. 该序列为@eq:lexh-cone-ses，其中$f = 1_{\mathbb{Z}}$，因此在每一度都分裂。若它作为复形序列分裂，则$\operatorname{cone}(1_{\mathbb{Z}}) \cong \mathbb{Z} \oplus \mathbb{Z}[1]$会有非零上同调。但它是可缩的。
:::

::: solution exr:lexh-hexagon
1. @thm:lexh-long-exact的证明对模$2$的$i$同样适用：@eq:chcx-four-term和蛇引理只用到相邻次数中的$d^2 = 0$。我们得到正合六边形$H^0(A) \to H^0(B) \to H^0(C) \to H^1(A) \to H^1(B) \to H^1(C) \to H^0(A)$。
2. 在有限群的正合六边形$G_1, \dots, G_6$中，设$k_j$是$G_{j-1} \to G_j$的像的阶。则$|G_j| = k_j k_{j+1}$，其中$k_7 = k_1$。所以$|G_1||G_3||G_5| = k_1 \cdots k_6 = |G_2||G_4||G_6|$。也就是$|H^0(A)|\,|H^0(C)|\,|H^1(B)| = |H^0(B)|\,|H^1(A)|\,|H^1(C)|$，这就是结论。
3. 设$z_i$和$b_i$分别是$C^i$中核与像的阶。则$|C^0| = z_0 b_1$和$|C^1| = z_1 b_0$。所以$h(C) = (z_0/b_0)/(z_1/b_1) = z_0 b_1/(z_1 b_0) = |C^0|/|C^1|$。
:::

::: solution exr:lexh-triple
第1部分。正合性就是第1部分的@lem:chcx-three-by-three，用在列$0 \to A \to A \to 0 \to 0$、$0 \to B \to C \to C/B \to 0$和$0 \to B/A \to C/A \to C/B \to 0$上。

第2部分。对每个$i$，交换的部分如下。每一部分都来自括号中所标出的短正合序列的态射，该态射由显然的态射构成。

1. $H^i(A) \to H^i(B) \to H^i(C)$是$H^i(A) \to H^i(C)$，而$H^i(B) \to H^i(B/A) \to H^i(C/A)$是$H^i(B) \to H^i(C) \to H^i(C/A)$（从$A, B, B/A$到$A, C, C/A$）。
2. $H^i(B/A) \to H^i(C/A) \xrightarrow{\delta} H^{i+1}(A)$是$\delta\colon H^i(B/A) \to H^{i+1}(A)$（相同的态射）。
3. $H^i(C) \to H^i(C/A) \to H^i(C/B)$是$H^i(C) \to H^i(C/B)$，而$H^i(C/A) \to H^i(C/B) \xrightarrow{\delta} H^{i+1}(B)$是$H^i(C/A) \xrightarrow{\delta} H^{i+1}(A) \to H^{i+1}(B)$（从$A, C, C/A$到$B, C, C/B$）。
4. $H^i(C/B) \xrightarrow{\delta} H^{i+1}(B) \to H^{i+1}(B/A)$是$\delta\colon H^i(C/B) \to H^{i+1}(B/A)$（从$B, C, C/B$到$B/A, C/A, C/B$）。这就是第1部分中关于$\delta$的断言。

关于$\delta$的陈述就是@prop:lexh-natural，其中三个态射有一个是恒等态射。其余的都成立，因为$H^i$是函子。
:::

::: solution exr:lexh-negative
1. 设$(u, v, w)$同构于$(f, \iota, -\pi)$。则由同样的三个同构，$(v, w, -u[1])$同构于$(\iota, -\pi, -f[1])$。$\iota$的负序列由$\rho$在@thm:lexh-rotation中同构于$(\iota, \pi, f[1])$。在第三个对象$A[1]$上取同构$-1$，在另外两个对象上取恒等映射，便从$(\iota, \pi, f[1])$得到$(\iota, -\pi, -f[1])$。所以最后的序列是负的。
2. 第三个态射变为$-H(\pi)H(\varphi)^{-1}$，由@eq:lexh-sign知它等于$\delta$。
3. 复形$\operatorname{cone}(f)$在$-1$和$0$次上为$\mathbb{Z} \xrightarrow{3} \mathbb{Z}$。一个自同态是整数对$(x, y)$，满足$3x = 3y$，因此$x = y$。一个同伦是一个整数$s$，它给出$(3s, 3s)$。所以该群是$\mathbb{Z}/3$，由$1$生成。同样，$[\mathbb{Z}, \operatorname{cone}(f)] = \mathbb{Z}/3$由$\iota$生成，$[\operatorname{cone}(f), \mathbb{Z}[1]] = \mathbb{Z}/3$由$\pi$生成。

    设$(\alpha, \beta, \gamma)$是从$(f, \iota, \pi)$到序列$(g, \iota', -\pi')$的同构。由@exr:lexh-homotopic-cones，存在$u\colon \operatorname{cone}(f) \to \operatorname{cone}(g)$，满足$u\iota = \iota'\beta$且$\pi'u = \alpha[1]\pi$，并且$u$是$\mathsf{K}(\mathsf{Ab})$中的同构，如@exr:lexh-composite所示。令$\gamma' = u^{-1}\gamma$。则$\gamma'\iota = u^{-1}\iota'\beta = \iota$且$-\pi\gamma' = -\alpha[1]^{-1}\pi'\gamma = \pi$。将$\gamma' = k \cdot 1$写成$k \in \mathbb{Z}/3$。第一式给出$k = 1$，第二式给出$k = -1$。矛盾。
:::

::: solution exr:lexh-couple
1. 取 $p$ 于 $D'$，$\rho'(px) = [\rho(x)]$ 和 $\delta'[e] = \delta(e)$。若 $px = 0$，则 $x = \delta(e)$ 和 $\rho(x) = \beta(e)$，因此 $\rho'$ 是良定义的。若 $\beta(e) = 0$，则 $\delta(e) \in \ker \rho = pD$，且 $\delta$ 在 $\operatorname{im} \beta$ 上是 $0$。关于精确性：$\rho'(px) = 0$ 表示 $\rho(x) = \rho\delta(e)$，即 $x \in \delta(e) + pD$，即 $px \in p^2D$。接下来，$\delta'[e] = 0$ 表示 $e = \rho(x)$。最后，$y \in pD$ 与 $py = 0$ 是 $\delta(e)$ 与 $\rho\delta(e) = 0$。
2. 由Smith标准形，$C$是$\mathbb{Z}$与$\mathbb{Z} \xrightarrow{m} \mathbb{Z}$这两个复形的直和。因此令$C$为$\mathbb{Z} \xrightarrow{p^k} \mathbb{Z}$。设$e$和$x$是生成元。第$r$步的复合把$e$映到$\rho(y)$的类，其中$\delta(e) = p^{r-1}y$。这里$\delta(e) = p^{k-1}x$。当$r < k$时，取$y = p^{k-r}x$，则$\rho(y) = 0$。所以这两个类都存活。当$r = k$时，取$y = x$，则$\rho(x) \neq 0$。
3. 第$k$步的复合的秩等于$\mathbb{Z}/p^k$型直和项的个数，经过所有步骤后存活的类来自$\mathbb{Z}$型直和项。所以这些步骤在同构意义下确定了$H(C)$的模扭部分，挠部分的阶与$p$互素。
:::

::: solution exr:lexh-realize
1. 设$A$和$C$为给定空间对应的复形，且$d = 0$，并设$\delta\colon C \to A[1]$为给定的态射。令$B^i = A^i \oplus C^i$，其中$d(a, c) = (\delta c, 0)$。序列$0 \to A \to B \to C \to 0$满足$\theta = \delta$，所以它的连接态射为$\delta$。它的$H^i(B)$是$\operatorname{coker} \delta \oplus \ker \delta$。这里的给定空间有子空间$\operatorname{coker} \delta$，商为$\ker \delta$；一个补空间给出一个保持这两个态射的同构。
2. 假设它来自$0 \to A \xrightarrow{f} B \to C \to 0$。设$a \in A^1$和$y \in B^1$是余循环，它们的类分别生成$H^1(A)$和$H^1(B)$。则$fa = 2y + db_0$。在$\mathbb{Z}/4$上，有$4y = 0$，所以$2fa = 2db_0$。因此$z = (2a, -2b_0)$是$\operatorname{cone}(f)$的余循环，且$2z = 0$。它在$H^1(A) = \mathbb{Z}/4$中的像$[2a]$不为$0$。但$H^0(\operatorname{cone}(f)) \cong H^0(C) = \mathbb{Z}/4$在$2$下映到$H^1(A)$，所以每个阶至多为$2$的元素都映到$0$。矛盾。
3. 设 $A$ 在 $0$ 和 $1$ 次的度上等于 $\mathbb{Z} \xrightarrow{4} \mathbb{Z}$，且设 $B$ 为 $\mathbb{Z}/2$ 在 $0$ 次的度上的和与 $A$ 的一个副本之和。设 $f(a) = (a \bmod 2,\ 2a)$ 在 $0$ 次的度上，$f(a) = 2a$ 在 $1$ 次的度上。$\operatorname{cone}(f)$ 在 $0$ 次的余循环是 $(-2b, e, b)$ 与 $b \in \mathbb{Z}$ 和 $e \in \mathbb{Z}/2$，余边是 $(-4, 1, 2)$ 的倍数。因此 $H^0$ 等于 $\mathbb{Z}/4$，由 $(-2, 0, 1)$ 生成，此生成元的两倍是 $H^0(B)$ 的像。它映射到 $-2 = 2$ 在 $H^1(A)$ 中。在 $1$ 次的度上我们找到 $\mathbb{Z}/(2, 4) = \mathbb{Z}/2$。序列 $0 \to A \to \operatorname{cyl}(f) \to \operatorname{cone}(f) \to 0$ 证明了该命题。

    该序列给出$\operatorname{Ext}^3(\mathbb{Z}/2, \mathbb{Z}/2)$中的一个元素，这个元素就是障碍。在$\mathbb{Z}$上，所有$\operatorname{Ext}^3$都为$0$。在$\mathbb{Z}/4$上，这个群的阶是$2$，且给定的序列是它的生成元。
:::

::: solution exr:lexh-compute-bockstein
设$D_i$是$d\colon C^i \to C^{i+1}$的整数矩阵。用模$p$的行化简求$H^i(C/pC)$的一个基，并把每个基余循环提升为整数向量$c$。$D_i c$的所有元素都能被$p$整除。把$a = D_i c / p$模$p$化简，在$H^{i+1}(C/pC)$的基下、模$D_i$的列，写出它的坐标。这就是$\beta$的列。函数`Bockstein`在`examples/A10/lexh`中做这件事，它的测试比较秩与Smith标准形。
:::

::: solution exr:lexh-lean-cone
在同伦范畴中，准同构是锥为零调的态射；Mathlib 对三角给出了这一陈述。

```lean
import Mathlib

open CategoryTheory

example {V : Type*} [Category V] [Abelian V] {A B : CochainComplex V ℤ}
    (f : A ⟶ B) (h : (CochainComplex.mappingCone f).Acyclic) : QuasiIso f := by
  rw [← HomologicalComplex.mem_quasiIso_iff,
    ← HomotopyCategory.quotient_map_mem_quasiIso_iff,
    HomotopyCategory.quasiIso_eq_trW_subcategoryAcyclic]
  exact ObjectProperty.trW.mk _
    (HomotopyCategory.mappingCone_triangleh_distinguished f)
    ((HomotopyCategory.quotient_obj_mem_subcategoryAcyclic_iff_acyclic _).2 h)
```
:::
