---
title: 循环塔
---

第七章为每个$n$找到了$\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n)^\times$。将这些层次合并后，得到关于$\mathbb{Q}$的首个无穷大伽罗瓦群。它们是@sec:igal-limits环的单位群。

## p 次单位根塔

固定一个素数 $p$，令 $\zeta_{p^k} = e^{2\pi i/p^k}$。则 $\zeta_{p^{k+1}}^p = \zeta_{p^k}$，因此域 $\mathbb{Q}(\zeta_p) \subseteq \mathbb{Q}(\zeta_{p^2}) \subseteq \cdots$构成一条链。它们的并集 $\mathbb{Q}(\zeta_{p^\infty})$由所有阶为 $p$次方的单位根生成。

同样地，设$\mathbb{Q}^{\mathrm{ab}}$是$\mathbb{Q}$上由所有单位根生成的域，即所有$\mathbb{Q}(\zeta_n)$的并。这两个域都在$\mathbb{Q}$上是 Galois 的：每个元素都属于某个$\mathbb{Q}(\zeta_n)$，而该域是 Galois 的。两者都是可数的，因此@thm:igal-fundamental适用。

::: theorem thm:igal-cyclotomic (分圆塔的伽罗瓦群) {lean="none: Mathlib has no maximal abelian extension of Q and no Galois groups of infinite cyclotomic towers"}
1. 对于$\sigma \in \operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q})$，设$a_n \in (\mathbb{Z}/n)^\times$是具有$\sigma(\zeta_n) = \zeta_n^{a_n}$的类。则$\sigma \mapsto (a_n)_n$是同构。
$$ \operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q}) \to \widehat{\mathbb{Z}}^\times = \varprojlim (\mathbb{Z}/n)^\times . $$
2. 同样地，$\operatorname{Gal}(\mathbb{Q}(\zeta_{p^\infty})/\mathbb{Q}) \to \mathbb{Z}_p^\times$是下式给出的同构：$\sigma \mapsto (a_{p^k})_k$。
:::

::: proof
1. 每个有限子扩张$\mathbb{Q}^{\mathrm{ab}}$都由有限多个元素生成，因此它包含在某个$\mathbb{Q}(\zeta_n)$中。一个在各域$\mathbb{Q}(\zeta_n)$上相容的族，因此也在整个$\mathcal{E}$上相容。所以根据@thm:igal-galois-limit，只需描述满足$\sigma_n \in \operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q})$的族$(\sigma_n)$。

由@thm:cycl-galois-group可知，对一个$a_n \in (\mathbb{Z}/n)^\times$成立的是$\sigma_n(\zeta_n) = \zeta_n^{a_n}$。设$m \mid n$。则$\zeta_m = \zeta_n^{n/m}$，因此$\sigma_n(\zeta_m) = \zeta_n^{a_n n/m} = \zeta_m^{a_n}$。所以，$\sigma_n$恰好限制为$\sigma_m$当且仅当$a_n \equiv a_m \pmod m$。相容的单位族就是$\widehat{\mathbb{Z}}$的单位，因为逆元也构成一个相容族。

2. 同样的论证也适用于链$\mathbb{Q}(\zeta_{p^k})$。
:::

把$\sigma \mapsto (a_n)$称为分圆特征。复共轭把每个$\zeta_n$都变为$\zeta_n^{-1}$，所以它是元素$-1$。

$\mathbb{Q}^{\mathrm{ab}}$这个名字来自克罗内克-韦伯定理（@thm:cycl-kronecker-weber）。$\mathbb{Q}$在$\mathbb{C}$中的每个有限阿贝尔扩张都包含在某个$\mathbb{Q}(\zeta_n)$中。因此，$\mathbb{Q}^{\mathrm{ab}}$是$\mathbb{Q}$的**最大阿贝尔扩张**：即$\mathbb{Q}$在$\mathbb{C}$中所有有限阿贝尔扩张的并集。它的伽罗瓦群$\widehat{\mathbb{Z}}^\times \cong \prod_\ell \mathbb{Z}_\ell^\times$是阿贝尔群，这也正该如此。

## p 进整数的单位群

$(\mathbb{Z}/p^k)^\times$的结构由A3（@prop:fab-units-structure）给出。对于奇素数$p$，它是阶为$(p - 1)p^{k-1}$的循环群。对于$p = 3$，数2在每一层都生成它：2模$3^k$的阶是$2 \cdot 3^{k-1}$，这可以用到$k = 8$的检验来验证。因此，$\sigma_2$的幂（其中$\sigma_2(\zeta_{3^k}) = \zeta_{3^k}^2$）在$\operatorname{Gal}(\mathbb{Q}(\zeta_{3^\infty})/\mathbb{Q})$中稠密。

单位$x \equiv 1 \pmod 3$构成一个指数为2的闭合子群$1 + 3\mathbb{Z}_3$，是约化到$(\mathbb{Z}/3)^\times$的核。模$3^k$时，它由$4 = 1 + 3$生成，阶为$3^{k-1}$。因此$\mathbb{Z}_3^\times = \{\pm 1\} \times (1 + 3\mathbb{Z}_3)$。在剩余类上的映射$a \mapsto 4^a$可推广为同构$\mathbb{Z}_3 \to 1 + 3\mathbb{Z}_3$（@exr:igal-units-3）。

对于$p = 2$，当$k \geq 3$时，群$(\mathbb{Z}/2^k)^\times$是$\{\pm 1\} \times \langle 5\rangle$，其中5的阶为$2^{k-2}$。所以$\mathbb{Z}_2^\times \cong \{\pm 1\} \times \mathbb{Z}_2$（@exr:igal-units-2）。

## 分圆的 Z_3 扩张

由@thm:igal-fundamental，$\mathbb{Z}_3^\times$的闭子群对应$\mathbb{Q}(\zeta_{3^\infty})$的子域。设$L = \mathbb{Q}(\zeta_{3^\infty})$。由复共轭生成的子群$\{\pm 1\}$是有限的，从而是闭的（@exr:igal-finite-closed）。它的不动域是实子域$F = L \cap \mathbb{R}$。该域是各域$\mathbb{Q}(\cos(2\pi/3^k))$的并集，每个域在$\mathbb{Q}$上的次数为$\varphi(3^k)/2 = 3^{k-1}$。它的群是
$$ \operatorname{Gal}(F/\mathbb{Q}) \cong \mathbb{Z}_3^\times/\{\pm 1\} \cong 1 + 3\mathbb{Z}_3 \cong \mathbb{Z}_3 . $$
给$\mathbb{Z}_3$赋予来自$\operatorname{Gal}(F/\mathbb{Q})$的拓扑，由$a \mapsto 4^a$决定。它的基本开集是$a + 3^k\mathbb{Z}_3$。$\mathbb{Z}_3$的闭子群是$\{0\}$以及$3^k\mathbb{Z}_3$（@exr:igal-units-3）。所以$F$的子域是$F$，以及每一个$k$对应的一个次数为$3^k$的域，构成一条链（@fig:igal-zeta3-tower）。域$F$是$\mathbb{Q}$上的cyclotomic$\mathbb{Z}_3$扩张。

::: figure fig:igal-zeta3-tower {fig=a5-igal-zeta3-tower width=0.95}
塔 $\mathbb{Q}(\zeta_{3^\infty})$。右列：$\mathbb{Q}(\zeta_3) \subset \mathbb{Q}(\zeta_9) \subset \mathbb{Q}(\zeta_{27}) \subset \cdots$，$2, 6, 18$次扩张在$\mathbb{Q}$上。左列：实子域 $\mathbb{Q} \subset \mathbb{Q}(\cos\frac{2\pi}{9}) \subset \mathbb{Q}(\cos\frac{2\pi}{27}) \subset \cdots$，次数为$1, 3, 9$。它们的并集$F$和$\mathbb{Q}(\zeta_{3^\infty})$位于顶端。竖直的一步次数为3，水平的一步次数为2。左列是$\{\pm 1\}$的不动域，其群为$\mathbb{Z}_3$。
:::

::: check chk:igal-cyclotomic
1. $\mathbb{Z}_5^\times$中哪个元素在$\mathbb{Q}(\zeta_{5^\infty})$上是复共轭？给出它到$5^3$这一层。
2. 求 2 模 9 的阶，以及模 27 的阶。
3. $\mathbb{Q}(\cos(2\pi/81))$对$\mathbb{Q}$的次数是多少？
:::
