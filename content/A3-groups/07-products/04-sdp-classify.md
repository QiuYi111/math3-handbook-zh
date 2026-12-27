---
title: 哪些变换给出同一个群
---

一个半直积$N \rtimes_\varphi H$依赖于作用$\varphi$，不同的作用可能得到相同的群。以$N = \mathbb{Z}/7$和$H = \mathbb{Z}/3$为例。一个作用由$\varphi_1 = \mu_a$固定，即单位$a$的乘法决定，并且必须满足$\mu_a^3 = \mu_{a^3} = \mu_1$。因此有$a^3 \equiv 1 \pmod 7$，从而得到$a = 1$，$2$或$4$。单位$a = 1$对应直接积$\mathbb{Z}/7 \times \mathbb{Z}/3 \cong \mathbb{Z}/21$。单位2和4分别给出两个阶为21的非交换群。本节说明这两个群是同构的，并对阶为$pq$的群进行分类。

## 改变变换

::: proposition prop:sdp-isomorphic-twists (同构的变换)
设$\varphi, \psi \colon H \to \operatorname{Aut}(N)$是同态。假设存在$H$的自同构$\alpha$和$N$的自同构$\beta$，满足
$$ \psi_{\alpha(h)} = \beta \circ \varphi_h \circ \beta^{-1} \quad \text{for all } h \in H . $$ {#eq:sdp-twist}
则$F(n, h) = (\beta(n), \alpha(h))$是从$N \rtimes_\varphi H$到$N \rtimes_\psi H$的同构。
:::

::: proof
映射$F$是双射，因为$\alpha$和$\beta$都是双射。对于两个元素，
$$ F\big((n_1, h_1)(n_2, h_2)\big) = F(n_1 \varphi_{h_1}(n_2), h_1 h_2) = (\beta(n_1) \, \beta(\varphi_{h_1}(n_2)), \ \alpha(h_1) \alpha(h_2)) . $$
在$N \rtimes_\psi H$中，
$$ F(n_1, h_1) F(n_2, h_2) = (\beta(n_1) \, \psi_{\alpha(h_1)}(\beta(n_2)), \ \alpha(h_1) \alpha(h_2)) . $$
由@eq:sdp-twist得$\psi_{\alpha(h_1)}(\beta(n_2)) = \beta(\varphi_{h_1}(n_2))$，所以两者一致。
:::

最常用的是两种情形。当$\beta$是恒等映射时，$\psi = \varphi \circ \alpha^{-1}$：我们重新命名$H$的元素。当$\alpha$是恒等映射时，每个$\psi_h$都是$\varphi_h$在$\operatorname{Aut}(N)$中经$\beta$共轭得到的：我们重新命名$N$的元素。

设$H = \mathbb{Z}/m$。同态$\varphi \colon \mathbb{Z}/m \to \operatorname{Aut}(N)$由自同构$a = \varphi_1$决定，它必须满足$a^m = \mathrm{id}$，于是$\varphi_h = a^h$。设$\psi_1 = a^k$，其中$\gcd(k, m) = 1$，并设$l$是$k$模$m$的逆。由$\mathbb{Z}/m$的自同构$\alpha(h) = lh$得到$\psi_{\alpha(1)} = a^{kl} = a = \varphi_1$。所以@eq:sdp-twist在$\beta = \mathrm{id}$时成立。换句话说：$\operatorname{Aut}(N)$的同一循环子群的生成元$a$和$a^k$给出同构的半直积。对于$\mathbb{Z}/7 \rtimes \mathbb{Z}/3$，有$4 = 2^2$和$\gcd(2, 3) = 1$，所以单位2和4给出同一个群。

## 阶为 pq 的群

第五章证明了：阶为$pq$、且素数满足$p < q$为$p \nmid q - 1$的群是循环群（@prop:syl-order-pq-cyclic）。半直积解决了另一种情况。

::: proposition prop:sdp-order-pq (pq阶群)
设$p < q$为素数，且$p \mid q - 1$。在同构意义下，阶为$pq$的群恰好有两个：循环群$\mathbb{Z}/pq$，以及一个非交换群$\mathbb{Z}/q \rtimes_\varphi \mathbb{Z}/p$，其中对$U(q)$的任意$p$阶元素$b$，有$\varphi_1 = \mu_b$。
:::

::: proof
设$|G| = pq$。由第五章的 Sylow 定理，Sylow $q$-子群的个数$n_q$整除$p$，且模$q$余$1$。由于$p < q$，得$n_q = 1$，所以 Sylow $q$-子群$Q$是正规的。设$P$为一个 Sylow $p$-子群。由拉格朗日定理，$P \cap Q = \{e\}$，且$|P| \cdot |Q| = pq$，所以$P$是$Q$的补。两者都是素数阶的循环群（@cor:cos-prime-order）。由@thm:sdp-internal-semidirect得$G \cong \mathbb{Z}/q \rtimes_\varphi \mathbb{Z}/p$，其中$\varphi$为某个元素。

由@prop:hom-aut-cyclic得$\operatorname{Aut}(\mathbb{Z}/q) = \{\mu_a : a \in U(q)\} \cong U(q)$。所以$\varphi_1 = \mu_a$，且$a^p = 1$属于$U(q)$。若$a = 1$，则由@thm:sdp-crt得$G \cong \mathbb{Z}/q \times \mathbb{Z}/p \cong \mathbb{Z}/pq$。

设$a \neq 1$。满足$x^p = 1$的$U(q)$的元素$x$正是多项式$x^p - 1$在域$\mathbb{Z}/q$上的根。由因式定理，就如在$\mathbb{R}$上一样，域上一个次数为$p$的多项式至多有$p$个根。因为$p$整除$|U(q)| = q - 1$，Cauchy 定理（@thm:act-cauchy）给出$U(q)$中一个阶为$p$的元素$b$。它的$p$次幂都是根，所以根恰好是$\langle b \rangle$的元素。因此$a = b^k$，其中$0 < k < p$，并且$\gcd(k, p) = 1$。由@prop:sdp-isomorphic-twists之后的讨论，$a$与$b$给出同构的乘积。所以$G$与$b$对应的乘积同构。

这个乘积不是阿贝尔群：$(0, 1)(1, 0) = (b, 1)$，而$(1, 0)(0, 1) = (1, 1)$，且$b \neq 1$。因此这两个群不相等同，且都存在。
:::

::: example ex:sdp-order-pq (小阶情形)
1. 顺序为6，包含$p = 2$和$q = 3$：群是$\mathbb{Z}/6$和$\mathbb{Z}/3 \rtimes \mathbb{Z}/2 \cong S_3$。
2. 阶为$2q$（$q$为奇素数）：$U(q)$中阶为 2 的元素是$-1$，所以由@prop:sdp-dihedral，这些群分别是$\mathbb{Z}/2q$和二面体群$D_q$。
3. 第21题：群是$\mathbb{Z}/21$和$\mathbb{Z}/7 \rtimes \mathbb{Z}/3$，具有$\varphi_1 = \mu_2$。第二个群有一个阶为1的元素，六个阶为7的元素，十四个阶为3的元素。它是$\mathbb{Z}/7$的仿射群中满足$x \mapsto ax + b$的映射的子群，且满足$a \in \{1, 2, 4\}$。
4. 阶为$39 = 3 \cdot 13$：这里$3 \mid 12$，所以阶为 39 的群有两个。阶为$35 = 5 \cdot 7$：这里$5 \nmid 6$，所以阶为 35 的群都是循环群。
:::

## 十六个元素

该命题并未说明不同的扭总是产生不同的群，也未说明相等的群必须由通过@eq:sdp-twist关联的扭得到。对于小规模情形，可用计算机比较这些群。设$N = \mathbb{Z}/8$和$H = \mathbb{Z}/2$。其中$\operatorname{Aut}(\mathbb{Z}/8) \cong U(8) = \{1, 3, 5, 7\}$，且$U(8)$中的每一个元素平方等于1。因此每个$a \in U(8)$都给出一个作用$\varphi_1 = \mu_a$，从而存在四个半直积$G_a = \mathbb{Z}/8 \rtimes \mathbb{Z}/2$。群$U(8)$是阿贝尔群，所以$\operatorname{Aut}(N)$中的共轭操作不会改变结果，且$\operatorname{Aut}(\mathbb{Z}/2)$是平凡的。因此@prop:sdp-isomorphic-twists并不关联其中任何两个。

`products`包构建了四个组并进行计数：

| $a$ | 中心 | 阶为 2 的元素 | 阶为 8 的元素 | 这个群 |
| --- | --- | --- | --- | --- |
| 1 | 16 | 3 | 8 | $\mathbb{Z}/8 \times \mathbb{Z}/2$ |
| 3 | 2 | 5 | 4 | 非交换 |
| 5 | 4 | 3 | 8 | 非交换 |
| 7 | 2 | 9 | 4 | $D_8$ |

两个元素个数不同的群不互为同构，因为同构保持中心和阶。所以这四个群两两不互为同构（@exr:sdp-eight-by-two）。最后一行是正八边形的二面体群，依据@prop:sdp-dihedral。这四个乘积对应十四阶群中的四个。

::: check chk:sdp-classify
1. 列出 $a \in U(13)$ 与 $a^3 = 1$，并说明哪些给出同构的乘积 $\mathbb{Z}/13 \rtimes \mathbb{Z}/3$。
2. 有多少个阶为15的群？阶为57的群呢？
3. 在$G_7 = \mathbb{Z}/8 \rtimes \mathbb{Z}/2$中，计算$(1, 1)^2$和$(0, 1)(1, 0)(0, 1)^{-1}$。
:::
