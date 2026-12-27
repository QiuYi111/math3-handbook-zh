---
title: 答案与解法
---

## 自我检测

::: answer chk:grss-opening
1. 有限群在正度上以$\mathbb{Q}$为值时没有上同调。因此只剩下$p = q = 0$，对应群$\mathbb{Q}$。人们预期$H^n(G, \mathbb{Q}) = 0$适用于$n > 0$，且原因相同。
2. 这里 $Q = 1$。因此只有具有 $p = 0$ 的群可以非零，且它们是 $H^q(G, A)$。对于 $p + q = n$ 我们得到 $H^n(G, A)$。
3. 该陪集的两个元素是 $g$ 和 $gn$，具有 $n \in N$，以及 $gna = ga$。
:::

::: answer chk:grss-cartan-eilenberg
1. 对每个$C^p$和$d_I = 0$取一个单射解析扩张$I^{p,\bullet}$。然后$R^nF(C) \cong \bigoplus_p R^{n-p}F(C^p)$。
2. 第二个，因为所有$H^q(C)$都是$0$。
3. 只有第$q = 0$行存在，包含$R^0F(C^p) = F(C^p)$。因此$R^nF(C) \cong H^n(F(C))$。
:::

::: answer chk:grss-theorem
1. 该页包含行$0$和$1$。因此@prop:spsq-two-rows得到$\cdots \to (R^nG)(FA) \to R^n(GF)(A) \to (R^{n-1}G)(R^1F(A)) \to (R^{n+1}G)(FA) \to \cdots$。
2. 只有第$q = 0$行存在。
3. 每一个向量空间的精确序列都分裂，因此每一个加法函子$G$在$\mathcal{B}$上都是精确的。所有带有$p > 0$的地方都是$0$，我们仅了解到$R^n(GF)(A) \cong G(R^nF(A))$。
:::

::: answer chk:grss-lhs
1. $H^n(G, A) \cong H^n(Q, A^N)$，因为只有第$q = 0$行存在。
2. 第$0$行和第$1$行（@thm:grco-free）。
3. 设$\pi\colon G \to N$为投影。$\pi^\ast\colon H^n(N, A) \to H^n(G, A)$与限制的复合是恒等映射。因此限制是满射。它是边态射，所以所有$E_2^{0,n}$都保留，且所有从左边离开的微分都是$0$。特别地，所有传递都是$0$。
:::

::: answer chk:grss-tables
1. $\ell$和$2$互素，且$H^n(C_2, \mathbb{F}_\ell) = 0$对于$n > 0$成立。因此$H^n(D_\ell, \mathbb{F}_\ell)$是$H^n(C_\ell, \mathbb{F}_\ell)$的不变量群。它对$\mathbb{F}_\ell, 0, 0, \mathbb{F}_\ell, \mathbb{F}_\ell$而言是$n = 0, 1, 2, 3, 4$。
2. 一个分裂扩张的类 $c$ 是 $0$。
3. 对于$n \geq 1$，群$H^{n+2}(C_m, \mathbb{Z})$同构于$H^n(C_m, \mathbb{Z})$。因此，当$n$为奇数时，它是$0$。当$n \geq 2$为偶数时，它是$H^2(C_m, \mathbb{Z}) \cong \operatorname{Hom}(C_m, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/m$。
:::

::: answer chk:grss-hopf
1. $H_2(G, \mathbb{Z}) = 0$，如@thm:grco-free所示。
2. 群 $R/[F, R]$由 $r$的像生成，因为共轭作用在此处为恒等。$r$在无挠群 $F/[F, F]$中的像不是 $0$，所以不存在满足 $k \neq 0$的幂 $r^k$属于 $[F, F]$。因此 $(R \cap [F, F])/[F, R] = 0$。
3. $H_2(C_4 \times C_6, \mathbb{Z}) \cong \mathbb{Z}/2$对于$\mathbb{Z}^2$我们有$R = [F, F]$。如同在@ex:grss-hopf-product中，群$R/[F, R]$由$z$生成。矩阵$X$和$Y$在$\mathbb{Z}$上表明$z$具有无限阶。因此$H_2(\mathbb{Z}^2, \mathbb{Z}) \cong \mathbb{Z}$。
:::

::: answer chk:grss-leray
1. 只有列 $p = 0$存在。束 $R^qf_\ast\mathcal{F}$是群 $H^q(X, \mathcal{F})$，且命题为 $H^q(X, \mathcal{F}) \cong H^q(X, \mathcal{F})$。
2. 设 $x \in Z$。在 $x$处的茎是群 $H^q(V \cap Z, \mathcal{F})$的直接极限，每个类在 $x$的一个较小邻域内变为 $0$（@prop:drvf-locally-zero）。对于 $x \notin Z$，存在一个 $V$满足 $V \cap Z = \emptyset$。因此，茎是 $0$。然后 @eq:grss-leray给出 $H^n(X, i_\ast\mathcal{F}) \cong H^n(Z, \mathcal{F})$，它等于 @prop:drvf-closed。
3. Čech复形在度$\mathcal{F}(X)$处为$0$。谱序列仅有第$p = 0$列，且为$E_2^{0,q} = H^q(X, \mathcal{F})$。它没有提供新内容。
:::

::: answer chk:grss-fields
1. 所有相对布雷尔群都是 $0$，因此 @eq:grss-brauer 表明 $H^3(Q, L^\times) \to H^3(G, M^\times)$ 是单射。这两个群在此处都是 $0$，由周期 $2$ 和希尔伯特第九定理可知。
2. $N$与$Q$的阶互素，因此限制$H^2(G, M^\times) \to H^2(N, M^\times)^Q$是满射。所以其下一个映射$d_3$是$0$。
:::

## 练习题

::: solution exr:grss-four
1. $H^q(N, \mathbb{Z})$是$\mathbb{Z}, 0, \mathbb{F}_2, 0, \mathbb{F}_2$对于$q = 0, \dots, 4$，而$Q$充当单位元。所以$E_2^{p,0} = \mathbb{Z}, 0, \mathbb{F}_2, 0, \mathbb{F}_2$对于$p = 0, \dots, 4$。行$q = 1$和$q = 3$是$0$。在行$q = 2$中，位置$p = 0, 1, 2$有$\mathbb{F}_2$，且$E_2^{0,4} = \mathbb{F}_2$。
2. 阶的乘积是 $1, 4, 2, 8$ 对于 $n = 1, 2, 3, 4$。根据克尤恩定理，$H^2(G, \mathbb{Z})$ 是 $\mathbb{Z} \otimes \mathbb{F}_2$ 与 $\mathbb{F}_2 \otimes \mathbb{Z}$ 的和，其阶为 $4$。张量积对 $H^3$ 不产生贡献，扭积来自度数 $2 + 2 = 4 = 3 + 1$，为 $\operatorname{Tor}_1(\mathbb{F}_2, \mathbb{F}_2) = \mathbb{F}_2$。因此，阶为 $2$。
:::

::: solution exr:grss-inflation
设$f\colon Q \to A^N$是一个交叉同态，其上推是$g \mapsto ga - a$，对应某个$a \in A$。对于$g \in N$，上推是$0$，因此$a \in A^N$。所以$f$是主同态，且上推是单射的。

一个交叉共变$Q$，在$G$中表现为$0$在$N$上。因此，与限制的复合是$0$。反之，设$f\colon G \to A$是一个在$f(n) = na - a$上作用于$N$的交叉共变。减去$g \mapsto ga - a$。我们可以假设$f = 0$在$N$上成立。于是$f(gn) = f(g) + gf(n) = f(g)$，所以$f$是定义在$Q$上的函数。此外，对于$g = ng'$与$g'$在同一陪集的情况，有$f(g) = f(ng') = nf(g')$，因此$nf(g') = f(g')$且值属于$A^N$。所以$f$是扩张的。
:::

::: solution exr:grss-hopf-cyclic
设$F = \mathbb{Z}$和$R = n\mathbb{Z}$。则$[F, F] = 0$，所以$H_2(C_n, \mathbb{Z}) = 0$。

在第二种情形中，$F/[F, F] = \mathbb{Z}^2$，且$R/[F, R]$由$y$的像生成。这个像在$\mathbb{Z}^2$中具有无限阶，因此$R \cap [F, F] = [F, R]$和$H_2(\mathbb{Z}, \mathbb{Z}) = 0$。
:::

::: solution exr:grss-two-sets
这个复形是 $\mathcal{F}(U) \oplus \mathcal{F}(V) \to \mathcal{F}(U \cap V)$，带有 $(s, t) \mapsto t|_{U \cap V} - s|_{U \cap V}$。该页有两栏。这里 $E_2^{0,q}$ 和 $E_2^{1,q}$ 是 $H^q(U, \mathcal{F}) \oplus H^q(V, \mathcal{F}) \to H^q(U \cap V, \mathcal{F})$ 的核与上同调余核。由 @prop:spsq-two-columns 可得精确序列 $0 \to E_2^{1,n-1} \to H^n(X, \mathcal{F}) \to E_2^{0,n} \to 0$。若将它们连接起来，就得到 Mayer-Vietoris 序列。其中第二个映射符号相反，但这并不改变核与像。
:::

::: solution exr:grss-twenty
设$N \cong C_5$为平移群，且$Q = \mathbb{F}_5^\times \cong C_4$。两群的阶互素。映射$x \mapsto ax$把乘以$b$的平移共轭为乘以$ab$的平移。因此它在$H^2(N, \mathbb{Z}) \cong \operatorname{Hom}(N, \mathbb{Q}/\mathbb{Z})$上的作用是乘以$a^{-1}$，在$H^{2k}(N, \mathbb{Z}) = \mathbb{Z}/5$上的作用是乘以$a^{-k}$。当且仅当$4$整除$k$时，存在非零不变量。此外，当$n \geq 2$为偶数时$H^n(C_4, \mathbb{Z}) = \mathbb{Z}/4$，当$n$为奇数时$0$。由@prop:grss-coprime，当$n$为奇数时$H^n(G, \mathbb{Z})$为$0$，当$n = 2, 4, 6$时它为$\mathbb{Z}/4$，当$n = 8$时它为$\mathbb{Z}/4 \oplus \mathbb{Z}/5 \cong \mathbb{Z}/20$。其周期为$8$。
:::

::: solution exr:grss-coprime
设 $p, q \geq 1$。群 $H^q(N, A)$被 $\lvert N \rvert$（@cor:grco-annihilate）杀死，$E_2^{p,q}$也是如此。它也被 $\lvert Q \rvert$杀死。这两个数互素，所以 $E_2^{p,q} = 0$。只剩下两条边。它们之间的差是 $d_{q+1}\colon E_{q+1}^{0,q} \to E_{q+1}^{q+1,0}$。它的源被 $\lvert N \rvert$杀死，目标被 $\lvert Q \rvert$杀死，因此它是 $0$。所以 $E_\infty = E_2$，对角线 $n \geq 1$具有两个位置 $(n, 0)$和 $(0, n)$。这就是精确序列。

设 $a\lvert N \rvert + b\lvert Q \rvert = 1$，其中 $a$ 和 $b$ 为整数。在 $H^n(G, A)$ 上，乘以 $a\lvert N \rvert$ 在杀死 $\lvert N \rvert$ 的类上是 $0$，而在杀死 $\lvert Q \rvert$ 的类上是恒等映射。群 $H^n(G, A)$ 被 $\lvert N \rvert\lvert Q \rvert$ 杀死。因此，它等于被 $\lvert Q \rvert$ 杀死的部分（即上推的像）与被 $\lvert N \rvert$ 杀死的部分的直和，后者映射到 $H^n(N, A)^Q$。
:::

::: solution exr:grss-free-factor
1. 设 $N = \mathbb{Z}$ 和 $Q = H$。行 $q \geq 2$ 是 $0$。行 $0$ 和 $1$ 是 $H^p(H, A)$，因为 $N$ 是中心元，且在 $A$ 上作用为恒等。在 @eq:spsq-two-rows 中，当 $s = 1$ 时，映射 $H^n(H, A) \to H^n(G, A)$ 是扩张。其与限制到 $H \subseteq G$ 的复合是恒等映射。因此扩张是单射且有左逆，所有 $d_2$ 都是 $0$。
2. 由$r$归纳可知，该群是自由阿贝尔群，其秩$b(r, n)$满足$b(r, n) = b(r - 1, n) + b(r - 1, n - 1)$且$b(0, 0) = 1$。因此$H^n(\mathbb{Z}^r, \mathbb{Z}) \cong \mathbb{Z}^{\binom{r}{n}}$。
:::

::: solution exr:grss-leray-cover
1. $\check{C}^p(\mathcal{U}, \mathcal{H}^q(\mathcal{F}))$的群是$0$对于$q > 0$。所以只有@eq:grss-cech-spectral的第$q = 0$行存在。由于$\mathcal{H}^0(\mathcal{F}) = \mathcal{F}$，它是$\check{H}^p(\mathcal{U}, \mathcal{F})$。
2. 各行 $0 < q < m$ 是 $0$。当 $n < m$ 时，对角线 $p + q = n$ 只在位置 $(n, 0)$ 有值。到达 $(n, 0)$ 的微分 $d_r$ 来自行 $r - 1$ 和列 $n - r$。如果它不是 $0$，那么 $r - 1 \geq m$，且 $n \geq r \geq m + 1$。所以 $\check{H}^n(\mathcal{U}, \mathcal{F}) \to H^n(X, \mathcal{F})$ 是 $n < m$ 的同构，并且对 $n = m$ 是单射。
:::

::: solution exr:grss-rank-three
设 $F$ 关于 $x_1, x_2, x_3$ 和 $R = [F, F]$ 自由，因此 $H_2(\mathbb{Z}^3, \mathbb{Z}) \cong R/[F, R]$。作为正规子群，$R$ 由 $z_{ij} = [x_i, x_j]$（其中 $i < j$）生成，因为对这些元素的商群是阿贝尔群。在 $F/[F, R]$ 中，$R$ 的像是中心元。所以 $R/[F, R]$ 是一个阿贝尔群，生成元为 $z_{12}$、$z_{13}$、$z_{23}$。

现设 $U$ 为 $\mathbb{Z}$ 上的上三角 $3 \times 3$ 矩阵群，且对角线上都是 $1$。固定 $i < j$。把 $x_i$ 映到 $1 + e_{12}$，把 $x_j$ 映到 $1 + e_{23}$，把第三个生成元映到 $1$。$U$ 的换位子都是中心元，所以 $[F, R]$ 映到 $1$。元素 $z_{ij}$ 映到 $1 + e_{13}$，它有无限阶；另外两个元素都映到 $1$。所以，$R/[F, R]$ 中的关系 $\prod z_{ij}^{m_{ij}} = 1$ 满足：$m_{ij} = 0$ 对所有对都成立。这个群是自由阿贝尔群，基为 $z_{ij}$。对有 $r$ 个生成元的情形，同样的证明适用于 $r(r-1)/2$ 对。
:::

::: solution exr:grss-finite-fibers
设 $q > 0$，$y \in Y$，再设 $\alpha \in H^q(f^{-1}(V), \mathcal{F})$，其中 $V$ 是开集，且 $y \in V$。设 $x_1, \dots, x_m$ 是纤维在 $y$ 处的点。它们有互不相交的开邻域 $W_i \subseteq f^{-1}(V)$；由 @prop:drvf-locally-zero，可取这些邻域使 $\alpha|_{W_i} = 0$。令 $W = W_1 \cup \dots \cup W_m$。这些集合互不相交，所以 $H^q(W, \mathcal{F})$ 是 $H^q(W_i, \mathcal{F})$ 的乘积，且 $\alpha|_W = 0$。集合 $f(X \setminus W)$ 是闭集，且不含 $y$。令 $V' = V \setminus f(X \setminus W)$。则 $y \in V'$ 且 $f^{-1}(V') \subseteq W$。所以 $\alpha$ 在 $H^q(f^{-1}(V'), \mathcal{F})$ 中是 $0$。因此 $R^qf_\ast\mathcal{F}$ 在 $y$ 处的茎是 $0$。空纤维对应 $m = 0$。现在只剩下 @eq:grss-leray 的第 $q = 0$ 行。
:::

::: solution exr:grss-transgression
1. 模 $I$ 作为 $N$-模是内射的，所以 $H^1(N, I) = 0$。群 $N$ 在 $A$ 上平凡作用，所以 $\varphi$ 是交叉同态 $N \to A \subseteq I$。因此它在 $I$ 中是主交叉同态：$\varphi(n) = ni - i$。由于 $\varphi$ 是 $Q$-线性的，对 $n \in N$ 和 $g \in G$，
$$ n(gi) = g(g^{-1}ng)i = g(i + \varphi(g^{-1}ng)) = gi + \varphi(n) . $$
所以 $n(gi - i) = gi - i$。这在 $g = u(x)$ 的情形下尤其成立。
2. 取 $I$ 作为 $A$ 的一个内射分解的第一个对象。 $N$-不动点复形的余圈组 $Z^1$ 是 $(I/A)^N$，并且 $B^1 = I^N/A$。 $0 \to A \to I \to I/A \to 0$ 的连接态射 $(I/A)^N \to H^1(N, A)$ 把 $i$ 所属的类 $\bar i$ 送到 $n \mapsto ni - i$ 所属的类，而这个类是 $\varphi$。用分解的语言来说，它就是负的投影 $Z^1 \to Z^1/B^1$。所以 $-\bar i$ 是 $\varphi$ 在 $Z^1$ 中的一个原像。第一个连接态射把 $\varphi$ 送到 $x \mapsto x\bar i - \bar i$ 的类的负值，这个负值就是 $u(x)i - i$，但只模 $A$ 而言。
3. 元素 $b(x) = u(x)i - i \in I^N$ 是 $I^N$ 中的原像。所以第二个连接态射把 $x \mapsto u(x)i - i$ 模 $A$ 的类映到下列元素的类：
$$ (db)(x, y) = x\,b(y) - b(xy) + b(x) = u(x)u(y)i - u(xy)i = f(x, y)\,u(xy)i - u(xy)i = \varphi(f(x, y)) . $$
最后一步是第1部分对 $g = u(xy)$ 的公式。函数 $f$ 是这部分扩张关于截面 $u$ 的因子集，所以它的类是 $c$。配上第2部分的符号，得到 $-\varphi(f(x, y))$。由 @prop:grss-edges，$d_2\varphi = -\varphi_\ast c$。
:::

::: solution exr:grss-dihedral-eight
1. 我们有 $rsr^{-1} = sr^2$，因为 $rs = sr^{-1}$ 且 $r^{-2} = r^2$。所以用 $r$ 共轭交换 $s$ 和 $sr^2$，也交换 $a$ 和 $b$。在第 $q$ 行中，满足 $i \neq q - i$（其中 $a^ib^{q-i}$）的单项式两两成对，构成秩为 $1$ 的自由 $\mathbb{F}_2[Q]$-模。若 $q$ 是偶数，$(ab)^{q/2}$ 是一个具有平凡作用的额外直和项。所以对 $p > 0$，当 $q$ 为偶数时 $E_2^{p,q}$ 的维数是 $1$，当 $q$ 为奇数时是 $0$。对 $p = 0$，当 $q$ 为奇数时是 $(q + 1)/2$，当 $q$ 为偶数时是 $q/2 + 1$。对 $p + q = n$ 求和，得到 $\lfloor n/2 \rfloor + 1$ 加上满足 $0 \leq q < n$ 的偶数 $q$ 的个数，即为 $\lceil n/2 \rceil$。总和为 $n + 1$。
2. 设 $D_8$ 是 $r$ 上由阶为 $8$ 的元素 $\rho$ 和反射 $\sigma$ 生成的群，其中 $s$。记 $\operatorname{res}(e) = \alpha a^2 + \beta b^2 + \gamma ab$。限制到子群 $\langle s \rangle$：在此有 $a = 1$ 和 $b = 0$。元素 $\sigma$ 的阶为 $2$，所以扩张在此分裂，且 $\alpha = 0$。$sr^2$ 的提升 $\sigma\rho^2$ 也是反射，所以 $\beta = 0$。在 $\langle r^2 \rangle$ 上，$a$ 和 $b$ 都非零。$r^2$ 的提升是 $\rho^2$ 和 $\rho^6$，它们的阶都是 $4$。所以扩张在此不分裂，且 $\alpha + \beta + \gamma = 1$。所以 $\gamma = 1$。
3. 对于指数为 $2$ 的正规子群 $N$，@eq:grco-transfer 表明 $\operatorname{cor}(y)$ 限制到 $N$ 是 $y + ry$。当 $y = a^ib^j$ 时，它是 $a^ib^j + a^jb^i$。$e^k$ 的限制是 $(ab)^k$。这些元素张成不变量 $E_2^{0,q}$，所以边态射是满射，且左边上的每个微分都是 $0$。在第 $q = 0$ 行上它也是 $0$。对 $p > 0$ 和 $q = 2k$，位置 $E_2^{p,q}$ 由 $E_2^{p,0} = H^p(C_2, \mathbb{F}_2)$ 的生成元与 $(ab)^k \in E_2^{0,q}$ 的乘积张成。利用符号规则 @eq:spsq-leibniz 并对 $r$ 归纳，所有 $d_r$ 都是 $0$。所以 $\dim H^n(D_4, \mathbb{F}_2)$ 是第1部分中的和。
:::

::: solution exr:grss-brauer-maps
1. 设 $z = \sum y_\sigma u_\sigma$。对于 $x \in L$，我们有 $zx = \sum y_\sigma\sigma(x)u_\sigma$ 和 $xz = \sum xy_\sigma u_\sigma$。因此，$z$ 与 $L$ 交换当且仅当 $\sigma(x) = x$ 对所有 $x \in L$ 和所有 $\sigma$ 成立，其中 $y_\sigma \neq 0$。这意味着 $\sigma \in N$。元素 $u_\sigma$ 与 $\sigma \in N$ 的乘积仅使用了 $f$ 在 $N$ 上的值。
2. 在那个证明中取 $B = L$ 和 $E = \operatorname{End}_k(L) \cong M_m(k)$。用单位元共轭是同构 $C \otimes_k E \cong A_f \otimes_k L$。它把 $x \otimes 1$ 映到 $1 \otimes x$，对 $x \in L$，所以它是 $L$-代数同构。因此 $M_m(C) \cong A_f \otimes_k L$，且在 $\operatorname{Br}(L)$ 中 $[C] = [A_f \otimes_k L]$。所以限制对应于 $[B] \mapsto [B \otimes_k L]$。
3. 由 @eq:grss-brauer，它是 $\operatorname{Br}(M/L)^Q$ 商去代数 $B \otimes_k L$ 的类所得，其中 $[B] \in \operatorname{Br}(M/k)$。
:::

::: solution exr:grss-cech-h1
*细化。* 设 $\mathcal{V} = (V_j)$，并取 $\tau$ 使 $V_j \subseteq U_{\tau(j)}$。我们把余链延拓到所有指标序列上，作为交错函数。映射 $c \mapsto (c_{\tau(j)\tau(k)}|_{V_j \cap V_k})$ 把余循环映到余循环，把余边界映到余边界。若 $\tau'$ 是另一种选择，则由余循环条件可得 $c_{\tau'(j)\tau'(k)} - c_{\tau(j)\tau(k)} = b_k - b_j$，且在 $V_j$ 上 $b_j = c_{\tau(j)\tau'(j)}$。所以 $\check{H}^1$ 上的映射不依赖于 $\tau$。

*单射性。* 设 $c_{\tau(j)\tau(k)} = b_k - b_j$ 且 $b_j \in \mathcal{F}(V_j)$。在 $U_i \cap V_j$ 上令 $e_i = b_j + c_{\tau(j)i}$。在 $U_i \cap V_j \cap V_k$ 上有 $c_{\tau(j)i} - c_{\tau(k)i} = c_{\tau(j)\tau(k)} = b_k - b_j$，所以两种定义一致，且由粘合得 $e_i \in \mathcal{F}(U_i)$。于是对每个 $j$，在 $V_j$ 上 $e_{i'} - e_i = c_{\tau(j)i'} - c_{\tau(j)i} = c_{ii'}$。所以 $c$ 是余边界。

*并集。* 映射 $\tau$ 也给出双复形 $\check{C}(\mathcal{U}, \mathcal{I}^\bullet) \to \check{C}(\mathcal{V}, \mathcal{I}^\bullet)$ 之间的态射，它在 $\mathcal{I}(X)$ 上是恒等。因此 @eq:grss-cech-h1 的嵌入映射 $\check{H}^1(\mathcal{U}, \mathcal{F}) \to H^1(X, \mathcal{F})$ 与细化相容。两个覆盖有公共细化，所以这些子群构成有向系统。令 $\alpha \in H^1(X, \mathcal{F})$。由 @prop:drvf-locally-zero，存在开覆盖 $\mathcal{U}$，对所有 $i$ 有 $\alpha|_{U_i} = 0$。由 @eq:grss-cech-h1，$\alpha$ 在 $\check{H}^1(\mathcal{U}, \mathcal{F})$ 的像中。
:::

::: solution exr:grss-evens
1. 指标 $[G : P]$ 不被 $\ell$ 整除。所以 $\operatorname{cor} \circ \operatorname{res}$ 是同构，并嵌入 $H^\ast(G, \mathbb{F}_\ell)$ 到 $H^\ast(P, \mathbb{F}_\ell)$。它关于 $R$ 是线性的。环 $R$ 是交换的且有限生成，所以是诺特环；Nöther 环上有限生成模的子模也有限生成。所以 $H^\ast(G, \mathbb{F}_\ell)$ 是 $R$ 上的有限生成模，它也是有限生成环。
2. 放入$S = H^\ast(P/N, \mathbb{F}_\ell)[\zeta]$。群$N$是中心的，因此$E_2 = H^\ast(P/N, \mathbb{F}_\ell) \otimes H^\ast(N, \mathbb{F}_\ell)$。环$H^\ast(N, \mathbb{F}_\ell)$是$\mathbb{F}_\ell[t^m]$上的有限生成模。所以$E_2$是$S$上的有限生成模，其中$\zeta$作用为$t^m \in E_2^{0,2m}$。行$q = 0$和$t^m$由所有微分均为$0$的类构成。因此所有$d_r$在差一个符号的意义下是$S$-线性的，且所有页都是$E_2$的子模的商。环$S$是分次交换的有限生成环，因此是诺特环。所以上边界的链$B_r \subseteq E_2$最终保持不变，并从某个$r$开始有$d_r = 0$。页$E_\infty = E_r$是$S$上的有限生成模。在每一度上，$H^\ast(P, \mathbb{F}_\ell)$的滤过是有限的，因此$E_\infty$的生成元的原像在由膨胀类和$\zeta$生成的环上生成$H^\ast(P, \mathbb{F}_\ell)$。
3. 本部分是一个项目。一种方式是乘积的转移：从有限指数子群上的一个类出发，得到整个群上的一个类，其限制是共轭的乘积。将其应用于一个次数为$2$且在$N$上非零的类，可得$\zeta$。
:::

::: solution exr:grss-totaro
1. 包含映射$Q \subseteq G$是$G \to Q$的一个截面。由于$A^N = A$，膨胀与限制的复合$H^n(Q, A) \to H^n(G, A) \to H^n(Q, A)$是恒等映射。因此，膨胀是单射。它是行$q = 0$的边态射，其核由到达该处的微分的像组成。
2. 在行$0$、$1$与$2$之间有三种不同的微分。$d_2$从行$1$到行$0$，以及从行$2$到行$1$；而$d_3$从行$2$到行$0$。根据第1部分，只有第二个，即$d_2\colon E_2^{p,2} \to E_2^{p+2,1}$，可以非零。
3. 本部分是一个项目。对于圈积$Q$，它置换$N = H^m$的因子。@exr:grss-dihedral-eight的方法展示了其思想：不变类是转移以及共轭乘积的限制。
:::

::: solution exr:grss-compute-six
这个复形在度数$6^n$上有$n$个函数。从度数$4$到度数$5$的微分有一个具有$7776$行和$1296$列的矩阵。结果是$H^n(S_3, \mathbb{Z}) = \mathbb{Z}, 0, \mathbb{Z}/2, 0$对于$n \leq 3$而言。维度是$1, 1, 1, 1, 1$模$\mathbb{F}_2$，以及$1, 0, 0, 1, 1$模$\mathbb{F}_3$。$0 \to \mathbb{Z} \xrightarrow{\ell} \mathbb{Z} \to \mathbb{F}_\ell \to 0$和$H^3(S_3, \mathbb{Z}) = 0$的序列表明$H^3(S_3, \mathbb{F}_\ell)$是$H^4(S_3, \mathbb{Z})$中被$\ell$杀死的子群。它的阶为$\ell$，对应于$\ell = 2$和$\ell = 3$。数字$6$杀死了$H^4(S_3, \mathbb{Z})$，因此该群是$\mathbb{Z}/6$，如@ex:grss-opening所示。
:::

::: solution exr:grss-lean-restriction
引理`H1InfRes_exact`说明短复形是精确的。从零对象出发的态射是$0$，且第一个映射为$0$的精确短复形，其第二个映射是单射。

```lean
import Mathlib

open CategoryTheory Limits groupCohomology

universe u

example {k G : Type u} [CommRing k] [Group G] (A : Rep k G)
    (S : Subgroup G) [S.Normal]
    (h : IsZero (H1InfRes A S).X₁) : Mono (H1InfRes A S).g :=
  (H1InfRes_exact A S).mono_g (h.eq_of_src _ _)
```
:::
