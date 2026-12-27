---
title: 答案与解法
---

## 自我检测

::: answer chk:resl-opening
1. 每一项都变为$\mathbb{Z}/2$，每个映射都变为$0$。因此，在每个次数$n \leq 0$上，上同调都是$\mathbb{Z}/2$。
2. $d_3(a, b) = (-(1 + g)a,\ 2a + (1 - g)b)$。$d_2d_3(a, b)$的第一个分量是$(1 - g)(1 + g)a = 0$。第二个分量是$-2(1 + g)a + (1 + g)(2a + (1 - g)b) = 0$。
3. $\mathbb{Z}^3 \to \mathbb{Z}/2$的核在$\mathbb{Z}^3$中指数为$2$，因此它是秩为$3$的自由模。秩分别为$3$和$3$。
:::

::: answer chk:resl-objects
1. 是的，从$0$到$0$的态射是$0$，它们总是可以提升并延拓。
2. 空间本身在$0$次，长度为$0$。
3. 满射$f$分裂，所以$P \cong \ker f \oplus M$，而投射对象的直和项仍是投射对象。
:::

::: answer chk:resl-comparison
1. 证明中，每次应用@lem:resl-lift时都用到$P_n$是投射的这一事实，对$\varphi_n$和$s_n$也是如此。$Q$所在行的正合性是引理的另一个假设：映到$0$的元素来自左边。
2. 取$s_n = 1$当$n$为偶数，取$s_n = 0$当$n$为奇数。则对所有$n \geq 0$，都有$ds_n + s_{n-1}d = 2(s_n + s_{n-1}) = 2$，其中$s_{-1} = 0$。
3. 取$\mathbb{Z} \to \mathbb{Z}^2$，$b \mapsto (0, b)$，并取$\varepsilon(a, b) = a$。则$\varepsilon$是同伦等价，其逆为$a \mapsto (a, 0)$，$s_0(a, b) = b$是同伦。
:::

::: answer chk:resl-horseshoe
1. 复形$P''$是$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$。取$\lambda(1) = 1$。则$\lambda d''(1) = 2 = i(1)$，所以$\mu(1) = 1$，$\theta_1 = -1$。结果是$\mathbb{Z} \to \mathbb{Z}^2$，$c \mapsto (-c, 2c)$带$\varepsilon(a, c) = 2a + c$。
2. 取 $\lambda c = (0, \varepsilon''c)$ 和 $\theta = 0$。
3. @cor:resl-unique: 两者是同伦等价的。
:::

::: answer chk:resl-enough-injectives
1. 单点上的层就是一个阿贝尔群，而这个定理说：每个阿贝尔群都能嵌入一个可除群。证明用到了这一事实。
2. 集合$W = \{0\}$是$0$的一个不含第二点的邻域，因此不存在$w$。断言$\pi_W = 0$不成立。
3. 把$(0 \to \mathbb{Z})$嵌入$1_\ast\mathbb{Q}$。商是$(\mathbb{Q} \to \mathbb{Q}/\mathbb{Z})$。用$S$上的$q \mapsto (q, q + \mathbb{Z})$把它嵌入$0_\ast\mathbb{Q} \times 1_\ast(\mathbb{Q}/\mathbb{Z})$。下一个商是$0_\ast(\mathbb{Q}/\mathbb{Z})$，由$(q, r) \mapsto q + \mathbb{Z} - r$给出。所以$1_\ast\mathbb{Q} \to 0_\ast\mathbb{Q} \times 1_\ast(\mathbb{Q}/\mathbb{Z}) \to 0_\ast(\mathbb{Q}/\mathbb{Z})$是一个内射分解。
:::

::: answer chk:resl-complexes
1. $I$也是无环的，因为$u$是准同构。由@lem:resl-acyclic-maps，$I$的恒等映射同伦于$0$，所以$I$是可缩的。
2. 归纳开始时：$s^i = 0$对所有小的$i$成立。
3. 对于$\eta\colon M \to I$和$\eta'\colon M \to I'$，有一个类$g$带有$g\eta = \eta'$在$\mathsf{K}(\mathcal{A})$中，还有一个类$g'$带有$g'\eta' = \eta$。然后$g'g\eta = \eta$，因此$g'g = 1$由唯一性得出，且$gg' = 1$同样成立。从态射$M \to I'$到$I'^{-1} = 0$的同伦，所以$g\eta = \eta'$是态射的等式。
:::

::: answer chk:resl-length
1. 在$\mathbb{Z}$上它是$1$：分解$\mathbb{Z} \xrightarrow{6} \mathbb{Z}$的长度是$1$，且$\mathbb{Z}/6$不是投射的。在$\mathbb{Z}/6$上该模是自由的，所以是$0$。
2. 它是$2$。$K$的一个分解再接上$P$，就是$M$的一个分解；而$K$的$\Omega_n$就是$M$的$\Omega_{n+1}$。所以当且仅当$\operatorname{pd} M \leq n + 1$时$\operatorname{pd} K \leq n$，其中$n \geq 0$。
3. 设$v$是$P_n$的一个基元素。则$sv \neq 0$，且$d_n(sv) = s\,d_n(v) \in s\mathfrak{m}P_{n-1} = 0$。若$1 \leq \operatorname{pd} M = n < \infty$，核$\Omega_n$有限生成且投射，因而是自由的（@prop:jrad-local-free）。所以$M$有一个长度为$n$的分解，由有限秩自由模组成，并由@prop:resl-minimal-free得$P_{n+1} = 0$。于是$d_n$是单射，所以$P_n = 0$。因此$\operatorname{pd} M \leq n - 1$，矛盾。
:::

::: answer chk:resl-hulls
1. $\mathbb{Z}/12 \cong \mathbb{Z}/4 \oplus \mathbb{Z}/3$，其包络是$\mathbb{Z}(2^\infty) \oplus \mathbb{Z}(3^\infty)$。它是可除的。每个非零元素都有一个倍数的阶是$2$或$3$，而这些阶的所有元素都在$\mathbb{Z}/12$中。
2. 是的。它可除，而且每个非零元素都有一个阶为素数$p$的倍数。$\mathbb{Q}/\mathbb{Z}$中阶为$p$的元素位于阶为$p$的子群中。
3. 不对。子群$\sqrt2\,\mathbb{Z}$不是$0$，它与$\mathbb{Z}$的交集是$0$。
:::

## 练习题

::: solution exr:resl-z6-z36
对所有次数取$\mathbb{Z}/36$，且所有映射都是乘以$6$。$6$在$\mathbb{Z}/36$上的核为$6\mathbb{Z}/36$，像也如此。第一个映射的余核为$\mathbb{Z}/6$。在$- \otimes \mathbb{Z}/6$之后，所有映射均为$0$，且所有项均为$\mathbb{Z}/6$。因此，在每个次数$-n$上，上同调都是⟫上，上同调都是$\mathbb{Z}/6 \neq 0$；并且由@prop:resl-invariant可知，不存在有限长的投射分解。
:::

::: solution exr:resl-zn-over-z
在$\mathbb{Q}/\mathbb{Z}$上$n$的核是$a/n$的类组成的集合，它就是$\mathbb{Z}/n$的像。映射$n$是满射，因为$\mathbb{Q}/\mathbb{Z}$可除。同态$\mathbb{Z}/m \to \mathbb{Q}/\mathbb{Z}$是一个元素$r$，满足$mr = 0$，所以$\operatorname{Hom}(\mathbb{Z}/m, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/m$。复形变成$\mathbb{Z}/m \xrightarrow{n} \mathbb{Z}/m$。它的像由$g = \gcd(m, n)$生成，所以有$m/g$个元素。核和余核都是循环群，各有$g$个元素。所以$H^0 \cong H^1 \cong \mathbb{Z}/\gcd(m, n)$。
:::

::: solution exr:resl-lift-three
提升是一对整数$(a, b)$，分别给出$P_0$和$P_1$的像，满足$a \equiv 3 \pmod 4$和$4b = a \cdot 4$。所以提升就是满足$a = 3 + 4t$的对$(a, a)$。对$a = 3 + 4t$和$a' = 3 + 4t'$，令$s_0 = t - t'$。则$ds_0 = 4(t - t') = a - a'$在$P_0$上成立，且$s_0d$在$P_1$上取同样的值。例如，$3$和$-1$相差同伦$1$。
:::

::: solution exr:resl-pd-sum
设$P$和$P'$分别是$M$和$N$的投射分解。则$P \oplus P'$是$M \oplus N$的投射分解，且$\Omega_n(P \oplus P') = \Omega_n(P) \oplus \Omega_n(P')$。两个对象的直和是投射的，当且仅当两者都是投射的。由@thm:resl-syzygy，当且仅当$\operatorname{pd} M \leq n$和$\operatorname{pd} N \leq n$时$\operatorname{pd}(M \oplus N) \leq n$。
:::

::: solution exr:resl-unique
由@thm:resl-comparison的第1部分，$M$的恒等映射可提升为$\varphi\colon P \to P'$和$\psi\colon P' \to P$，且$\varphi$在同伦意义下唯一。于是$\psi\varphi$和$1_P$都是$1_M$从$P$到$P$的提升，所以它们同伦。同样，$\varphi\psi$与$1_{P'}$同伦。因此$\varphi$是同伦等价。对单射分解，用第2部分。
:::

::: solution exr:resl-schanuel
设$f\colon P \to M$和$f'\colon P' \to M$是两个满射，设$W$是$(f, -f')\colon P \oplus P' \to M$的核。指向$W$的态射是一对$(x, y)$，满足$fx = f'y$。投影$W \to P'$是满射：对目标为$P'$的$y$，覆盖之后存在$x$满足$fx = f'y$，因为$f$是满射。于是$(x, y)$是$y$的提升。它的核由满足$(x, 0)$和$fx = 0$的对组成，所以是$K$。因为$P'$投射，$0 \to K \to W \to P' \to 0$分裂，且$W \cong K \oplus P'$。由对称性，$W \cong K' \oplus P$。
:::

::: solution exr:resl-finite-groups
设$P \neq 0$是投射的，设$p$是整除$\lvert P \rvert$的素数。则$P/pP \neq 0$，所以存在一个非零映射$f\colon P \to \mathbb{Z}/p$。令$m \geq 1$。满射$\mathbb{Z}/p^m \to \mathbb{Z}/p$给出$f$的一个提升$g\colon P \to \mathbb{Z}/p^m$。$g$的像不含于$p\mathbb{Z}/p^m$，因此包含一个生成元，且$g$是满射。所以对所有$m$有$\lvert P \rvert \geq p^m$。这对有限群是不可能的。
:::

::: solution exr:resl-product
设$p_j\colon I \to I_j$为投影。设所有$I_j$均为单射，$f\colon A \to B$是单态射且$x\colon A \to I$。选取$y_j\colon B \to I_j$满足$y_jf = p_jx$。$y_j$构成一个态射$y\colon B \to I$，且对所有$j$有$p_jyf = p_jx$，因此$yf = x$。

反过来，设$I$是单射。设$i_j\colon I_j \to I$在$1$处有分量$j$，其余位置为$0$，因此$p_ji_j = 1$。对于$x\colon A \to I_j$，将$i_jx$延拓到$y\colon B \to I$。则$p_jyf = p_ji_jx = x$。
:::

::: solution exr:resl-zn-injective
设$\mathbb{Z}/n$的每个理想都由$n$的一个因子$d$生成。设$f\colon d\mathbb{Z}/n \to \mathbb{Z}/n$是线性的，且$y = f(d)$。则$(n/d)y = f(n) = 0$，因此$n$整除$(n/d)y$，且$d$整除$y$。由$y = de$，对理想中的每个$a$都有$f(a) = ae$，且由@thm:injf-baer知$\mathbb{Z}/n$是单射。

在$\mathbb{Z}/4$上，模块$\mathbb{Z}/2$不是单射的，因为$\mathbb{Z}/2 \cong 2\mathbb{Z}/4 \subseteq \mathbb{Z}/4$不是循环群$\mathbb{Z}/4$的直和因子。在$\mathbb{Z}/6$上，它是单射的，因为它是$\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$（@exr:resl-product）的直和因子。
:::

::: solution exr:resl-finite-index
设$m$为指数。对满足$a \neq 0$的$a \in A$，有$ma \in B$，且由于$A$无挠，故有$ma \neq 0$。因此$A$是$B$的本质扩张（@lem:resl-essential）。$A$的包$E$是$A$的本质扩张，因此是$B$的一个，且是单射的。因此$E$是$B$的包。

对$A = \mathbb{Z}/2$和$B = 0$，$A$的包是$\mathbb{Z}(2^\infty)$，$B$的包是$0$。一个$B$为无限的例子是$A = \mathbb{Z} \oplus \mathbb{Z}/2$和$B = \mathbb{Z}$。
:::

::: solution exr:resl-minimal-summand
1. 设$\alpha = \psi\varphi$。设$L^0 \subseteq I^0$是$M$的像，$L^n \subseteq I^n$是$I^{n-1}$在$n \geq 1$时的像。因此$L^n$是$d^n$的核，$I^n$是$L^n$的一个包。我们用归纳法证明$\alpha^n$在$L^n$和$I^n$上是双射。在$L^0$上它是恒等映射。对$n \geq 1$，有$L^n \cong I^{n-1}/L^{n-1}$通过$d$，且$\alpha^{n-1}$在$I^{n-1}$和$L^{n-1}$上是双射。因此$\alpha^n$在$L^n$上是双射。在两种情形下，$\alpha^n$在$I^n$上是一一的，因为$I^n$是$L^n$的本质扩张。它的像是单射的，所以$I^n = \alpha^n(I^n) \oplus X$。该像包含$L^n$，所以$X \cap L^n = 0$且$X = 0$。
2. 态射$\varphi\alpha^{-1}\colon I \to J$是$\psi$的一个截面。因此$J = \varphi(I) \oplus T$，且$T = \ker \psi$，而$\varphi$是一一的。$T$的各项都是$J^n$的直和项，所以它们是单射的。$J$的上同调是$I$与$T$的上同调之和，而$\varphi$是拟同构，所以$T$是无环的。由@lem:resl-acyclic-maps，$T$的恒等映射与$0$同伦。
3. 设$J$是极小的。$M$在$J^0$中的像包含于$\varphi(I^0)$，所以它与$T^0$交于$0$，且$T^0 = 0$由于$J^0$是它的本质扩张。若$T^{n-1} = 0$，则$J^{n-1}$在$J^n$中的像包含于$\varphi(I^n)$，且$T^n = 0$，理由相同。所以$J \cong I$。至于长度，设$J$具有长度$\operatorname{id} M$。它的直和项$I$不会更长。
:::

::: solution exr:resl-pid
设$M \subseteq I$，且$I$是单射的。在$R$上，单射意味着可除（@thm:injf-pid-divisible），且可除模的商也是可除的。因此$I/M$是单射的，且$0 \to M \to I \to I/M \to 0$是一个长度至多为$1$的单射分解。

若$R$是域，则每个模都是单射的。若$R$不是域，则只有$M = 0$是有限生成且单射的。确实，一个有限生成的$M \neq 0$是若干个$R$的直和与模$R/(q)$的直和，其中$q$既不是$0$也不是单位。可除模的直和项是可除的。但$q \cdot R/(q) = 0$，且对素数$p$有$pR \neq R$。
:::

::: solution exr:resl-truncated-hull
$R$的理想是满足$0 \leq i \leq n$的$x^iR$。设$f\colon x^iR \to R$是线性的，且$y = f(x^i)$。则$x^{n-i}y = 0$，所以对某个$e$有$y = x^ie$，且$f(a) = ae$。由@thm:injf-baer，$R$是单射的。一个非零元素是$x^iu$，其中$u$是单位且$i < n$，而它的$x^{n-1-i}$倍是$x^{n-1}R$的一个非零元素。因此$R$是$x^{n-1}R \cong k$的本质扩张，且它是$k$的一个包。

对$n = 1$，该分解是$k$本身。对$n \geq 2$，乘以$x$的核是$x^{n-1}R$，所以$R/x^{n-1}R \cong xR \subseteq R$。由于$xR$包含$x^{n-1}R$，$R$也是$xR$的一个包。接下来$R/xR = k$再次嵌入为$x^{n-1}R$。所以极小分解是
$$ 0 \to k \to R \xrightarrow{x} R \xrightarrow{x^{n-1}} R \xrightarrow{x} R \xrightarrow{x^{n-1}} \cdots , $$
，且对$n \geq 2$有$\operatorname{id} k = \infty$。
:::

::: solution exr:resl-finite-space
集合$U_x$是包含$x$的有限多个开集的交，所以它是开的，且$\mathcal{F}_x = \mathcal{F}(U_x)$。令$U = U_x$。$\mathbb{Z}_U$在$W$上的截面$s$是$W$上的局部常值函数，它在$U$外等于$0$。集合$W_m = \{s = m\}$是开的且互不相交，且对$m \neq 0$有$W_m \subseteq U$。对$t \in \mathcal{F}(U)$，令$h(s)$是$W$上的截面，它在$W_m$上对$m \neq 0$取$mt$，在$W_0$上取$0$。这是一个态射$h\colon \mathbb{Z}_U \to \mathcal{F}$，且$h(1) = t$，对应$U$上的截面$1$。任何满足$h(1) = t$的态射都由这个公式给出。因此$\operatorname{Hom}(\mathbb{Z}_U, \mathcal{F}) \cong \mathcal{F}(U)$。

函子$\mathcal{F} \mapsto \mathcal{F}(U_x) = \mathcal{F}_x$是正合的，所以$\mathbb{Z}_{U_x}$是投射的。对层$\mathcal{F}$，对每个$x \in X$和每个$t \in \mathcal{F}_x$取一个$\mathbb{Z}_{U_x}$的直和。它是投射的。由元素$t$给出的到$\mathcal{F}$的态射在每个茎上都是满的，所以它是满态射。
:::

::: solution exr:resl-finitistic
1. 设$M$有$\operatorname{pd} M < \infty$且由一个有限集生成，并取一个由有限秩自由模构成的分解$P$。某个满足$n \geq 1$的合冲$\Omega_n$是投射的，且它是有限生成的，所以它是自由的（@prop:jrad-local-free）。由@exr:resl-truncated-hull，有限秩自由模是单射的。所以$0 \to \Omega_n \to P_{n-1} \to \Omega_{n-1} \to 0$分裂，且$\Omega_{n-1}$是投射的。由递降归纳，$M = \Omega_0$是投射的。
2. $R$的列是维数为$1$的投射模$P_1 = Re_{11}$和维数为$2$的投射模$P_2 = Re_{22}$。则$P_1$是单模，$\operatorname{rad} P_2 \cong P_1$，且$S = P_2/\operatorname{rad} P_2$是第二个单模。设$M$是有限生成的。则$M/\operatorname{rad} M$是若干个$P_1$与$S$的直和。把它提升到$f\colon P \to M$，其中$P$是若干个$P_1$与$P_2$的直和。由中山引理（@thm:jrad-nakayama），它是满的，且其核包含于$\operatorname{rad} P$。核是单模$P_1$的若干个的直和，所以核也是，且它是投射的。因此$\operatorname{pd} M \leq 1$。模$S$不是投射的：否则$P_2 \cong S \oplus P_1$，且$\operatorname{rad} P_2 = 0$。所以$\operatorname{pd} S = 1$。
3. 第1部分的证明适用于每个在自身上是单射的$R$，第2部分的证明适用于每个对所有$\operatorname{pd} M$有共同上界的$R$。预计还能找到交换代数、满足$(\operatorname{rad} R)^3 = 0$的代数以及单项式代数。Cummings列出了这些类，并说这个问题在一般情形下是开放的[@cummings2024]。OpenAI的一份日期为2026年9月23日的预印本声称存在一个$\mathbb{C}$上的代数，其答案为否[@openai2026v]。撰写本文时它未经同行评审，且本文不使用它。
:::

::: solution exr:resl-perfect
1. 设$f\colon P \to \mathbb{Z}/2$是满的，且$P$是投射的。则$P$是自由阿贝尔群的子群。现在$f(3P) = 3f(P) = \mathbb{Z}/2$。若$3P = P$，则$P$的每个元素在自由阿贝尔群中都能被$3$的任意次幂整除，所以它是$0$。但$P \neq 0$。所以$3P \neq P$，且$f$不是投射覆盖。
2. 设$M$是一个$R$-模。若$N \subseteq M$且$N + xM = M$，则$M = N + x(N + xM) = N$，因为$x^2 = 0$。选取$M$中映射到$M/xM$的$k$上的一组基的元素，并令$f\colon F \to M$是从这些元素生成的自由模出发的映射。由第一条注记，$f$是满的。映射$F/xF \to M/xM$是同构，所以$\ker f \subseteq xF$。若$f(X) = M$，则$X + \ker f = F$，所以$X + xF = F$且$X = F$。
3. 一个值得寻找的特征是通过根基刻画的：$R/J(R)$是半单的，并且对$J(R)$中元素的无穷积有一个条件成立。第2部分就是下述情形：$J(R)$的某次幂等于$0$。你的证明可以沿用同样的步骤。
:::

::: solution exr:resl-ranks
秩为$1, 2, 3, 4, 5, 6, 7, 8, 9, 10$，所以次数为$-n$的那一项的秩为$n + 1$。

证明如下：设$k = \mathbb{F}_2$，设$X$为$k$关于$k[x]/(x^2)$的解析，所有项的秩为$1$，所有映射为$x$。设$Y$为$y$的相同解析。在域$k$上的张量积是精确的。因此$X \otimes_k Y \to k \otimes_k Y$是准同构（@cor:chcx-rows-qis），$k \otimes_k Y \to k$也是。复形$X \otimes_k Y$在$k[x]/(x^2) \otimes_k k[y]/(y^2) = R$上具有自由项，其度数为$-n$的项是$X_i \otimes_k Y_j$与$i + j = n$的和，秩为$n + 1$。其映射的分量为$x$、$y$和$0$，符号可忽略，故为极小解析。由@prop:resl-minimal-free知，所有极小解析的秩均相同。
:::

::: solution exr:resl-lean
@cor:resl-unique的等价性在 Mathlib 中表现为`ProjectiveResolution.homotopyEquiv`。

```lean
import Mathlib

open CategoryTheory

example {C : Type*} [Category C] [Abelian C] {X : C}
    (P Q : ProjectiveResolution X) :
    Nonempty (HomotopyEquiv P.complex Q.complex) :=
  ⟨ProjectiveResolution.homotopyEquiv P Q⟩
```
:::
