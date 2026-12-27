---
title: 答案与解法
---

## 自我检查

::: answer chk:igal-closure-fp
1. $\mathbb{F}_{p^4}$和$\mathbb{F}_{p^6}$位于$\mathbb{F}_{p^{12}}$中，因为4和6整除12。$\mathbb{F}_{p^9}$不在其中，因为$9 \nmid 12$。包含$\mathbb{F}_{p^4}$和$\mathbb{F}_{p^6}$的最小域是$\mathbb{F}_{p^{12}}$，因为$\operatorname{lcm}(4, 6) = 12$。
2. $20 = 4 \cdot 5$，以及$e_{20} = 16$，因为$16 \equiv 0 \pmod 4$和$16 \equiv 1 \pmod 5$。$24 = 8 \cdot 3$，以及$e_{24} = 16$，因为$16 \equiv 0 \pmod 8$和$16 \equiv 1 \pmod 3$。两者都归结为$16 \bmod 4 = 0 = e_4$。
3. $\operatorname{Fr}^{-1}$具有整数$-1$组成的函数族，即$a_n = n - 1$。对于$n = 1, \dots, 6$，它是$0, 1, 2, 3, 4, 5$。
:::

::: answer chk:igal-limits
1. $-1 = (2, 8, 26)$，因为 $-1 \equiv 3^k - 1 \pmod{3^k}$。
2. $5 \cdot 1 \equiv 1$ 模 2 和 4，$5 \cdot 5 = 25 \equiv 1 \pmod 8$，以及 $5 \cdot 13 = 65 \equiv 1 \pmod{16}$。所以是 $1/5 = (1, 1, 5, 13, \dots)$。
3. 每个分量中的整数6：$(6, 6, 6, \dots)$。在$\mathbb{Z}_2$中它是序列$(0, 2, 6, 6, \dots)$，在$\mathbb{Z}_3$中它是$(0, 6, 6, \dots)$，在$\mathbb{Z}_5$中它是$(1, 6, 6, \dots)$。
:::

::: answer chk:igal-krull
1. 满足$a_6 = 1$的元素$a$，也就是在$\mathbb{F}_{p^6}$上与$\operatorname{Fr}$一致的自同构。然后由相容性得$a_2 = 1$和$a_3 = 1$，因此在第2、3、6层，该族是$1, 1, 1$。
2. 它不是开子群：由@prop:igal-closed-open，开子群的指数有限，而$\widehat{\mathbb{Z}}$是无限的。它是闭子群：其闭包中的元素在每一层$n$上都为0，所以它就是0。
3. $\operatorname{Fr}$的像生成了$\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p)$，这是一个阶为$n$的群，因此限制映射是满射。对核作商得到这个阶为$n$的群。
:::

::: answer chk:igal-fundamental
1. $6\widehat{\mathbb{Z}}$，即满足$a_6 = 0$的函数族。由第3部分可知，其指数为$[\mathbb{F}_{p^6} : \mathbb{F}_p] = 6$。
2. 是的，两者都成立。群 $\widehat{\mathbb{Z}}$是阿贝尔群，因此每个子群都是正规子群，故第4部分适用。在 $\mathbb{F}_p$上，该群是 $\mathbb{Z}_2$，在 $\mathbb{F}_{p^2}$上是 $2\mathbb{Z}_2$，再次同构于 $\mathbb{Z}_2$。
3. 第一部分：群$H$的不动域是$\overline{H}$。$\langle\operatorname{Fr}\rangle$的闭包是$\widehat{\mathbb{Z}}$，因此两者都固定$\widehat{\mathbb{Z}}$的不动域，即$\mathbb{F}_p$。
:::

::: answer chk:igal-cyclotomic
1. 复共轭把$\zeta$映为$\zeta^{-1}$，所以它是$-1 \in \mathbb{Z}_5^\times$。在第$5^3$层，它是$(4, 24, 124)$。
2. 模 9 时，2 的幂是 $2, 4, 8, 7, 5, 1$，所以阶为 6。模 27 时，阶为 $18 = 2 \cdot 3^2$，如 @sec:igal-cyclotomic所示。
3. $\varphi(81)/2 = 54/2 = 27$.
:::

::: answer chk:igal-square-roots
1. 该序列改变$\sqrt 2$和$\sqrt 3$。它固定$\sqrt 6$，因为$(-1)(-1) = 1$，并固定$\sqrt{30}$，因为$(-1)(-1)(+1) = 1$。它改变$\sqrt{10}$和$\sqrt{15}$。
2. 根据@prop:igal-square-roots的第3部分，二次子域是$\mathbb{Q}(\sqrt d)$中的$1 < d \mid 2 \cdot 3 \cdot 5 \cdot 7$。共有$2^4 - 1 = 15$个。
3. $W$是稠密的，所以它的闭包是$G$。但$W$是可数的，而$G$不是，所以$W \neq G$。
:::

::: answer chk:igal-absolute
1. $G_{\mathbb{F}_9} \cong \widehat{\mathbb{Z}}$由$x \mapsto x^9$拓扑生成。
2. $E = \mathbb{Q}(\sqrt 2, \sqrt 3)$是$\overline{\mathbb{Q}}$中的有限伽罗瓦扩张。由@thm:igal-fundamental的第4部分，$G_{\mathbb{Q}}$对开正规子群$\operatorname{Gal}(\overline{\mathbb{Q}}/E)$的商是$\operatorname{Gal}(E/\mathbb{Q})$。
3. $G_{\mathbb{R}}$是有限的，因此每个子群都是开集。子群$\{1\}$固定$\mathbb{C}$，且$G_{\mathbb{R}}$固定$\mathbb{R}$。
:::

## 练习题

::: solution exr:igal-family-values
$14 = 2 \cdot 7$，以及$e_{14} = 8$，因为$8 \equiv 0 \pmod 2$和$8 \equiv 1 \pmod 7$。$18 = 2 \cdot 9$，以及$e_{18} = 10$。$36 = 4 \cdot 9$，以及$e_{36} = 28$，因为$28 = 4 \cdot 7$和$28 = 3 \cdot 9 + 1$。然后$28 \bmod 18 = 10 = e_{18}$，$28 \bmod 12 = 4 = e_{12}$和$28 \bmod 9 = 1 = e_9$。
:::

::: solution exr:igal-three-adic
$-1 = (2, 8, 26, 80)$。对于$1/2$：$2 \cdot 2 = 4$，$2 \cdot 5 = 10$，$2 \cdot 14 = 28$和$2 \cdot 41 = 82$模3、9、27、81都等于1。因此$1/2 = (2, 5, 14, 41)$，且各层相容：$41 \equiv 14 \pmod{27}$，$14 \equiv 5 \pmod 9$和$5 \equiv 2 \pmod 3$。若3有逆元$x$，则会满足$3x_1 \equiv 1 \pmod 3$，但该方程无解。
:::

::: solution exr:igal-fixed-fields
$\operatorname{Fr}^6$固定$x$当且仅当$x^{p^6} = x$，所以它的不动域是$\mathbb{F}_{p^6}$。由于$\operatorname{Fr}^2 = \operatorname{Fr}^6\operatorname{Fr}^{-4}$且$2$整除4和6，第二个子群是$\langle\operatorname{Fr}^2\rangle$，不动域为$\mathbb{F}_{p^2}$。由@thm:igal-fundamental的第1部分，它们的闭包分别是这些域对应的群，$6\widehat{\mathbb{Z}}$和$2\widehat{\mathbb{Z}}$。
:::

::: solution exr:igal-count-3
由$\sum_{d \mid n} d\,N_d = 3^n$：$N_1 = 3$，$2N_2 = 9 - 3$，所以$N_2 = 3$，而$3N_3 = 27 - 3$，所以$N_3 = 8$。最后，$4N_4 = 81 - 3 - 6 = 72$，所以$N_4 = 18$。对$n = 4$的检验是$3 + 2 \cdot 3 + 4 \cdot 18 = 81$。
:::

::: solution exr:igal-sign-vector
$\varepsilon$把$\sqrt d$映为$\chi_d(\varepsilon)\sqrt d$。所以$\sqrt 6 \mapsto -\sqrt 6$，$\sqrt{10} \mapsto \sqrt{10}$，$\sqrt{15} \mapsto -\sqrt{15}$和$\sqrt{30} \mapsto \sqrt{30}$。所以$\varepsilon$属于$H_{10}$和$H_{30}$，不属于$H_6$和$H_{15}$。
:::

::: solution exr:igal-compute
`Compatible(Odd, 1000)`返回真。对于$n = 1, \dots, 15$，`Match`在各层$1, \dots, n$上给出
$$ k = 0, 0, 4, 4, 16, 16, 316, 736, 1576, 1576, 24256, 24256, 135136, 135136, 135136 , $$
在模各层最小公倍数下唯一，其中最小公倍数最终达到360360。最小的$k$只在最小公倍数变化时才改变，即（$n = 2, 3, 4, 5, 7, 8, 9, 11, 13$）。它在这些点中的每一个处改变，除了$n = 2$和$n = 4$，那里原来的$k$已经够用。

`CountIrreducible(2, n)`对$n = 1, \dots, 12$给出$2, 1, 2, 3, 6, 9, 18, 30, 56, 99, 186, 335$，且`BruteIrreducible`在$n \leq 8$时结果一致。对于$n = 12$：$2 + 2 \cdot 1 + 3 \cdot 2 + 4 \cdot 3 + 6 \cdot 9 + 12 \cdot 335 = 4096 = 2^{12}$。

`FrobOrder`对$x^4 + x + 1$给出4，它是4次不可约多项式。对$m = x^5 + x^4 + 1$它给出6。由中国剩余定理，$\mathbb{F}_2[x]/(m) \cong \mathbb{F}_4 \times \mathbb{F}_8$。弗罗贝尼乌斯在第一个因子上阶为2，在第二个因子上阶为3，所以在乘积上的阶为$\operatorname{lcm}(2, 3) = 6$。
:::

::: solution exr:igal-lean
把$L$改写为其群的不动域，把该群换成$M$的群，再改写回去。

```lean
import Mathlib.FieldTheory.Galois.Infinite

example {k K : Type*} [Field k] [Field K] [Algebra k K] [IsGalois k K]
    (L M : IntermediateField k K) (h : L.fixingSubgroup = M.fixingSubgroup) : L = M := by
  rw [← InfiniteGalois.fixedField_fixingSubgroup L, h,
    InfiniteGalois.fixedField_fixingSubgroup M]
```

该引理不需要有限性，因为Mathlib对所有代数扩张证明了@prop:igal-extend。
:::

::: solution exr:igal-finite-closed
设$\sigma \notin H$。对每个$h \in H$，有$h^{-1}\sigma \neq 1$，因此它移动某个$\alpha_h \in L$。由@prop:igal-finite-pieces的第1和第2部分，存在某个$E \in \mathcal{E}$包含这有限多个$\alpha_h$。若某个$h \in H$落在$\sigma N_E$中，则$h$和$\sigma$在$E$上一致，并且$h^{-1}\sigma$固定$\alpha_h$。所以$\sigma N_E$遗漏$H$，从而$\sigma \notin \overline{H}$。

平凡群是有限的，因此是闭集。对于集合$\{\sigma\}$，设$\tau \neq \sigma$。那么$\sigma^{-1}\tau$会移动某个$\alpha$，而当$E \ni \alpha$时，集合$\tau N_E$不包含$\sigma$。所以$\overline{\{\sigma\}} = \{\sigma\}$。
:::

::: solution exr:igal-orders-two
这些阶依次是$2, 6, 18, 54$，等于$\varphi(3^k)$。因此 2 生成$(\mathbb{Z}/3^k)^\times$对于$k \leq 4$。对每个$k$，把$2 = (-1)(-2)$写成$-2 = 1 - 3$。由@exr:igal-units-3的归纳，用$1 - 3$代替$1 + 3$，得到阶为$3^{k-1}$的$-2$。这两个因子的阶互素，且二者可交换，所以 2 的阶是$2 \cdot 3^{k-1} = \varphi(3^k)$。设$\tau \in \operatorname{Gal}(\mathbb{Q}(\zeta_{3^\infty})/\mathbb{Q})$和$E \in \mathcal{E}$。则对某个$k$，有$E \subseteq \mathbb{Q}(\zeta_{3^k})$；且存在幂$\sigma_2^m$，使它在$\mathbb{Q}(\zeta_{3^k})$上与$\tau$一致。所以$\sigma_2^m \in \tau N_E$，且$\langle\sigma_2\rangle$是稠密的。但它不是整个群。它是可数的，而$\mathbb{Z}_3^\times$是不可数的，因为它包含$1 + 3\mathbb{Z}_3 \cong \mathbb{Z}_3$（@exr:igal-units-3）。
:::

::: solution exr:igal-sign-subgroup
$H$是满足$\varepsilon_1\varepsilon_2 = 1$和$\varepsilon_1\varepsilon_3 = 1$的集合，所以$H = H_6 \cap H_{10}$。它包含$\operatorname{Gal}(L/L_3)$，即满足$\varepsilon_1 = \varepsilon_2 = \varepsilon_3 = 1$的序列，所以是开集。它在$\operatorname{Gal}(L_3/\mathbb{Q}) \cong (\mathbb{Z}/2)^3$中的像是$\{(+,+,+), (-,-,-)\}$，指数为 4，所以$H$的指数也为 4。它的元素固定$\sqrt 6$和$\sqrt{10}$。域$\mathbb{Q}(\sqrt 6, \sqrt{10})$的次数是 4，因为由@prop:igal-square-roots的第 3 部分有$\mathbb{Q}(\sqrt 6) \neq \mathbb{Q}(\sqrt{10})$。由@thm:igal-fundamental的第 3 部分，固定域的次数是 4，所以它就是$\mathbb{Q}(\sqrt 6, \sqrt{10})$。它还包含$\sqrt{15} = \sqrt 6\sqrt{10}/2$。
:::

::: solution exr:igal-three-part
把$n = 3^j m$写成$3 \nmid m$。于是$f_n \equiv 1 \pmod{3^j}$和$f_n \equiv 0 \pmod m$。对于$n = 1, \dots, 9$，这给出$0, 0, 1, 0, 0, 4, 0, 0, 1$。在$\mathbb{F}_{p^n}$上，映射$\sigma_f$是$\operatorname{Fr}^{f_n}$，它固定$\mathbb{F}_{p^d}$，且$d = \gcd(f_n, n) = m$。所以固定域是满足$3 \nmid m$的$\mathbb{F}_{p^m}$的并集。由@thm:igal-fundamental的第 1 部分，$\langle\sigma_f\rangle$的闭包正是该域的群。在$\prod_\ell \mathbb{Z}_\ell$中，它在因子$\ell = 3$中为$\mathbb{Z}_3$，在其余所有因子中为 0。
:::

::: solution exr:igal-factorial-limit
对于$k \geq n$，$n$整除$k!$，所以$\operatorname{Fr}^{k!}$是$\mathbb{F}_{p^n}$上的恒等映射。包含恒等元的开集$U$包含某个$N_{\mathbb{F}_{p^n}}$。于是对所有$k \geq n$都有$\operatorname{Fr}^{k!} \in U$。在$\widehat{\mathbb{Z}}$中，这表示只要$k \geq n$，就有$k! \in n\widehat{\mathbb{Z}}$：在每一层上，$k!$最终为 0。同样地，对$k \geq n$有$k! - 1 \equiv -1 \pmod n$，所以$\operatorname{Fr}^{k! - 1}$趋于$\operatorname{Fr}^{-1}$。
:::

::: solution exr:igal-chain
把$L$列为$\alpha_1, \alpha_2, \dots$，并令$E_n$为由$m_{\alpha_1}\cdots m_{\alpha_n}$的根在$K$上生成的域，如同@prop:igal-extend的证明中那样。这些根都在$L$中，因为$L/K$是正规的，且每个$E_n$都是可分多项式的分裂域。所以$E_n$是有限伽罗瓦扩张，而并集是$L$。

每个$E \in \mathcal{E}$都由有限多个元素生成，所以它包含在某个$E_n$中。给定链上的相容族$(\sigma_n)$，对任意满足$E \subseteq E_n$的$n$，令$\sigma_E = \sigma_n|_E$。由相容性，这不依赖于$n$。因此从$\mathcal{E}$到链的限制是相容族之间的双射，@thm:igal-galois-limit给出同构。对于$\overline{\mathbb{F}}_p$，由@sec:igal-closure-fp构成的链$K_n = \mathbb{F}_{p^{n!}}$可行。对于$\mathbb{Q}^{\mathrm{ab}}$，取$E_n = \mathbb{Q}(\zeta_{n!})$。
:::

::: solution exr:igal-finite-index
若$a = nb$，则在$\mathbb{Z}/n$中有$a_n = n b_n = 0$。反之，设$a_n = 0$。对每个$m$，有$a_{mn} \equiv a_n = 0 \pmod n$，所以$a_{mn} = nc$，其中$c$模$m$固定。令$b_m = c$。若$m' \mid m$，则$nb_m \equiv nb_{m'} \pmod{m'n}$，所以$b_m \equiv b_{m'} \pmod{m'}$。又$a_m \equiv a_{mn} = nb_m \pmod m$。所以$b$相容，且$a = nb$。

设$H$的指数为$n$。商群$\widehat{\mathbb{Z}}/H$的阶为$n$，所以对每个$x$都有$nx \in H$，且$n\widehat{\mathbb{Z}} \subseteq H$。由于$n\widehat{\mathbb{Z}} = N_{\mathbb{F}_{p^n}}$是开集，由@prop:igal-closed-open知$H$是开集。在$(\mathbb{Z}/2)^{\mathbb{N}}$中每个元素都满足$2x = 0$，所以这个论证什么也得不出，而@prop:igal-index-two找到了非开的指数 2 子群。
:::

::: solution exr:igal-units-2
我们证明$5^{2^{k-3}} \equiv 1 + 2^{k-1} \pmod{2^k}$对$k \geq 3$成立。当$k = 3$时，它就是$5 \equiv 5 \pmod 8$。若$5^{2^{k-3}} = 1 + 2^{k-1} + t2^k$，平方得$1 + 2^k$加上$2^{k+1}$的倍数，因为$2(k - 1) \geq k + 1$。所以 5 模$2^k$的阶整除$2^{k-2}$，但不整除$2^{k-3}$。阶为$2^{k-2}$。

5 的幂模 4 是$1 \bmod 4$，而$-1$不是。因此$\{\pm 1\} \cap \langle 5\rangle = \{1\}$，乘积$\{\pm 1\} \times \langle 5\rangle$有$2^{k-1} = \lvert(\mathbb{Z}/2^k)^\times\rvert$个元素。另外，$\langle 5\rangle$是模 4 余$1 \bmod 4$的$2^{k-2}$个类组成的集合。映射$\mathbb{Z}/2^{k-2} \to (1 + 4\mathbb{Z})/2^k$、$a \mapsto 5^a$是同构，且与约化相容。取极限，它们给出$\mathbb{Z}_2 \cong 1 + 4\mathbb{Z}_2$。$\mathbb{Z}_2$中每个单位都可写成$\pm 1$乘$1 + 4\mathbb{Z}_2$中唯一的一个元素，所以$\mathbb{Z}_2^\times \cong \{\pm 1\} \times \mathbb{Z}_2$。
:::

::: solution exr:igal-units-3
我们证明$4^{3^{k-1}} = 1 + 3^k u$，其中$u \equiv 1 \pmod 3$。对于$k = 1$，有$4 = 1 + 3$。把$1 + 3^k u$取三次方得到$1 + 3^{k+1}u + 3^{2k+1}u^2 + 3^{3k}u^3$，后两项是$3^{k+2}$的倍数。所以 4 模$3^k$的阶是$3^{k-1}$。模 3 余$1 \bmod 3$的类共有$3^{k-1}$个，所以它们就是 4 的幂。映射$\mathbb{Z}/3^{k-1} \to (1 + 3\mathbb{Z})/3^k$、$a \mapsto 4^a$是相容的同构，其极限是$\mathbb{Z}_3 \cong 1 + 3\mathbb{Z}_3$。

子群$3^k\mathbb{Z}_3$是$\mathbb{Z}_3 \to \mathbb{Z}/3^k$的核，所以是开集，也是闭集。由@exr:igal-finite-closed，子群$\{0\}$是闭的。设$H \neq \{0\}$是闭的。选取$x \in H$，使其中最小的$v$满足$x \in 3^v\mathbb{Z}_3$和$x \notin 3^{v+1}\mathbb{Z}_3$。则$x = 3^v u$，其中$u$是单位。对$y \in \mathbb{Z}_3$和每一层$k$，整数$m \equiv y \pmod{3^k}$给出$mx \equiv yx \pmod{3^k}$。所以$yx \in \overline{H} = H$，且$H \supseteq x\mathbb{Z}_3 = 3^v\mathbb{Z}_3$。由$v$的取法，$H \subseteq 3^v\mathbb{Z}_3$。
:::

::: solution exr:igal-two-power-field
$F$的子域$F'$是它所包含的域$\mathbb{F}_{p^{2^j}}$的并集，因为每个$x \in F'$都生成某个$\mathbb{F}_{p^{2^j}}$。这些$j$构成$0, 1, 2, \dots$的一个初始段。如果包含全部，则$F' = F$。否则它止于某个$J$，且$F' = \mathbb{F}_{p^{2^J}}$。

次数为 3 的元素会生成$\mathbb{F}_{p^3}$，它属于某个$\mathbb{F}_{p^{2^j}}$仅当$3 \mid 2^j$。当$p \equiv 1 \pmod 3$时，循环群$\mathbb{F}_p^\times$的阶能被 3 整除，所以其中的立方映射不是满射。取不是立方数的$a$。则$x^3 - a$在$\mathbb{F}_p$中没有根，所以不可约。它的根的次数为 3，且都不在$F$中。
:::

::: solution exr:igal-krull1928
克鲁尔意义下单位元的邻域是各群$\operatorname{Gal}(L/E)$，其中$E/K$有限。它们给出的拓扑与我们满足$E \in \mathcal{E}$的$N_E$给出的拓扑相同，因为每个有限$E$都包含在某个有限伽罗瓦扩张中，并且当$E \subseteq E'$时，$\operatorname{Gal}(L/E)$包含$N_{E'}$。克鲁尔证明，中间域对应于闭子群，如同@thm:igal-fundamental中那样。

我们的证明仅将$L$的元素列出一次，放在@prop:igal-extend中，以将有限块的自同构扩展到整个$L$。其他每一步都同时处理有限多个有限块。对于不可数的$L$，扩展需要采用超限论证：对$L$进行良序化，如同Steinitz构造代数闭包[@steinitz1910]，或使用Zorn引理（@thm:fld-zorn），如同在@thm:aclo-uniqueness的证明中所示。
:::

::: solution exr:igal-steinitz
对于子域$F$，令$S$为满足$\mathbb{F}_{p^n} \subseteq F$的$n$组成的集合。因为$\mathbb{F}_{p^m}\mathbb{F}_{p^n} = \mathbb{F}_{p^{\operatorname{lcm}(m,n)}}$，它对除数和最小公倍数都封闭。令$k_\ell$是满足$\ell^k \in S$的最大$k$，若不存在则取$\infty$。则$n \in S$当且仅当每一个恰好整除$n$的素数幂都在$S$中，所以$S$就是$\ell$-指数不超过$k_\ell$的$n$组成的集合。由于$F$是它所包含的$\mathbb{F}_{p^n}$的并集，$F$由它的施泰尼茨数$\prod_\ell \ell^{k_\ell}$确定。反之，对任意施泰尼茨数，满足这些$n$的$\mathbb{F}_{p^n}$的并集是一个域，因为这类$n$的集合对最小公倍数封闭。域的包含关系就是指数上的序。

对于$2^\infty \cdot 3$，该群是$\{0\} \times 3\mathbb{Z}_3 \times \prod_{\ell \geq 5}\mathbb{Z}_\ell$：一个元素固定该域，当且仅当它模每个$2^j$以及模 3 都为 0。满足$k_\ell \in \{0, \infty\}$的施泰尼茨数与素数集合一一对应，由@thm:cantor-power-set可知这样的数不可数。
:::
