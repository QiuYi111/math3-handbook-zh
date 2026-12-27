---
title: 答案与解法
---

## 自我检测

::: answer chk:ffld-order
1. 没有域有15个元素，因为15不是素数的幂。具有$25 = 5^2$和$27 = 3^3$个元素的域存在，如@sec:ffld-exist所示。
2. 参照表格@ex:ffld-f8，$(\alpha^2 + \alpha)(\alpha^2 + \alpha + 1) = \alpha^4\alpha^5 = \alpha^9 = \alpha^2$。接着，$\alpha^2 + 1 = \alpha^6$，因此其逆是$\alpha^{-6} = \alpha$。确实$\alpha(\alpha^2 + 1) = \alpha^3 + \alpha = 1$。
3. 在$\mathbb{F}_5$上，$2^2 = 4 = -1$，因此$x^2 + 1 = (x - 2)(x - 3)$。商环有零因子：$x - 2$和$x - 3$的类是非零的，但它们的乘积为0。
:::

::: answer chk:ffld-exist
1. 由$\alpha^2 = \alpha + 1$得$(x + \alpha)(x + \alpha + 1) = x^2 + x + \alpha^2 + \alpha = x^2 + x + 1$。于是$x(x + 1)(x^2 + x + 1) = x(x^3 + 1) = x^4 + x$，并且在特征2中$x^4 + x = x^4 - x$。
2. $x^q - x$的导数是$qx^{q-1} - 1 = -1$，它没有根，所以没有重根。但$x^q - 1 = (x - 1)^q$由弗罗贝尼乌斯映射得到，所以1是重数为$q$的根。
3. 有4个元素的子域中的元素满足$a^4 = a$，大域中的元素满足$a^8 = a$。于是$a^8 = (a^4)^2 = a^2$，所以$a^2 = a$和$a \in \{0, 1\}$。这样只剩2个元素，而不是4个。（塔律也给出同样结论：$[\mathbb{F}_8 : \mathbb{F}_2] = 3$不是2的倍数。）
:::

::: answer chk:ffld-cyclic
1. 共有$\varphi(8) = 4$个生成元。取$g = 1 + i$时，它们是$g, g^3, g^5, g^7$，即$1 + i$、$1 + 2i$、$2 + 2i$、$2 + i$。
2. 表格给出了$\alpha^3 + \alpha^2 + 1 = \alpha^{13}$，因此指数为13。接下来$\alpha^3 + 1 = \alpha^{14}$，所以它的逆是$\alpha^{-14} = \alpha$。验证：$\alpha(\alpha^3 + 1) = \alpha^4 + \alpha = 1$。
3. 不能。$\alpha^6$的阶是$15/\gcd(6, 15) = 5$。
:::

::: answer chk:ffld-subfields
1. 6的因数是1、2、3、6，所以子域是$\mathbb{F}_3$、$\mathbb{F}_9$、$\mathbb{F}_{27}$和$\mathbb{F}_{729}$。格是一个菱形：$\mathbb{F}_9$和$\mathbb{F}_{27}$位于最底层与最顶层之间，且互不包含。
2. $\mathbb{F}_8 \subset \mathbb{F}_{64}$，因为3整除6，所以交集是$\mathbb{F}_8$。$\mathbb{F}_4$与$\mathbb{F}_8$的复合域有$2^c$个元素，并满足$2 \mid c$和$3 \mid c$；又因为$\mathbb{F}_{64}$同时包含二者，所以复合域是$\mathbb{F}_{64}$。
3. 从表中可得$\alpha^{10} = \alpha^2 + \alpha + 1$和$\alpha^5 = \alpha^2 + \alpha$。所以$\alpha^5 + \alpha^{10} = 1$和$\alpha^5\alpha^{10} = \alpha^{15} = 1$。这两个数正是$x^2 + x + 1$的两根之和与积，并且$\alpha^5$是其中一个根。
:::

::: answer chk:ffld-frobenius
1. 这些轨道是$\{0\}$、$\{1\}$、$\{\alpha, \alpha^2, \alpha^4\}$和$\{\alpha^3, \alpha^6, \alpha^5\}$，因为$\alpha^{12} = \alpha^5$。对应的最小多项式是$x$、$x + 1$、$x^3 + x + 1$和$x^3 + x^2 + 1$。它们的乘积是$x^8 - x$。
2. $\operatorname{Fr}$的不动点恰好是$x^3 - x$的根，也就是$0, 1, 2$。由于$\operatorname{Fr}(1 + i) = 1 + i^3 = 1 - i$，最小多项式是$(x - 1 - i)(x - 1 + i) = x^2 - 2x + 2 = x^2 + x + 2$。
3. $\operatorname{Fr}$在$\mathbb{F}_{81}$上的阶为4。$\operatorname{Fr}^2$的不动点是$x^9 - x$的根，即子域$\mathbb{F}_9$。
:::

::: answer chk:ffld-irreducible
1. $N_2(6) = (2^6 - 2^3 - 2^2 + 2)/6 = 54/6 = 9$ 和 $N_3(4) = (3^4 - 3^2)/4 = 72/4 = 18$。
2. 三次因式为$x^3 + x + 1$和$x^3 + x^2 + 1$。按次数1、2、3、6，因式的个数分别为2、1、2、9，以及$2 \cdot 1 + 1 \cdot 2 + 2 \cdot 3 + 9 \cdot 6 = 64$。
3. $n$的每个真因数$m$都整除$n/\ell$，其中$\ell$是整除$n$的某个素数。因此次数为$m$的因式也整除$x^{p^{n/\ell}} - x$，所以与$x^{p^{n/\ell}} - x$求最大公因式就能发现它。
:::

::: answer chk:ffld-lfsr
1. 这些状态是$1000, 0100, 0010, 0001, 1100, 0110$。最后一个是$x + x^2$，它模$x^4 + x + 1$等于$x^5$。
2. $x^3 + x + 1$不可约，且$x$生成$\mathbb{F}_8^\times$，所以周期为7。接下来看$x^3 + x^2 + x + 1 = (x + 1)^3$，而$x^4 + 1 = (x + 1)^4$是第一个被它整除的$x^k + 1$，所以周期为4。
3. $\texttt{80} = x^7$，以及$x \cdot x^7 = x^8 = x^4 + x^3 + x + 1$，即字节$\texttt{1B}$。接下来$\texttt{03} \cdot \texttt{03} = (x + 1)^2 = x^2 + 1$，即字节$\texttt{05}$。
:::

## 练习题

::: solution exr:ffld-f8-inverse
$\alpha^2 + \alpha + 1 = \alpha^5$，所以它的逆是$\alpha^2$。由于$100 = 14 \cdot 7 + 2$，$\alpha^{100} = \alpha^2$。求平方根时，$b = \alpha^k$需要满足$2k \equiv 1 \pmod 7$，所以$k = 4$，且$b = \alpha^4 = \alpha^2 + \alpha$。验证：$(\alpha^2 + \alpha)^2 = \alpha^4 + \alpha^2 = \alpha$。只有一个平方根，因为平方就是弗罗贝尼乌斯映射，而它是一一映射。
:::

::: solution exr:ffld-f13-generator
这里$q - 1 = 12 = 2^2 \cdot 3$。由@prop:ffld-generators，检验$2^6 = 64 = 12 \neq 1$和$2^4 = 16 = 3 \neq 1$，所以2是生成元。但$3^3 = 27 = 1$，所以3的阶为3。生成元是$2^k$中满足$\gcd(k, 12) = 1$的：即$2^1 = 2$、$2^5 = 6$、$2^7 = 11$和$2^{11} = 7$。
:::

::: solution exr:ffld-f64-subfields
$\mathbb{F}_{64}$的子域是$\mathbb{F}_2, \mathbb{F}_4, \mathbb{F}_8, \mathbb{F}_{64}$，即@fig:ffld-lattices中的菱形格$\mathbb{F}_2, \mathbb{F}_4, \mathbb{F}_8, \mathbb{F}_{64}$。$\mathbb{F}_{4096}$的子域是$\mathbb{F}_{2^m}$（$m = 1, 2, 3, 4, 6, 12$），包含关系为$1 \to 2 \to 4 \to 12$、$1 \to 3 \to 6 \to 12$和$2 \to 6$。阶为$d$的元素位于$\mathbb{F}_{2^m}$中，当且仅当$d$整除$2^m - 1$。由于$7 \mid 2^m - 1$当且仅当$3 \mid m$，阶为7的元素位于$\mathbb{F}_8$和$\mathbb{F}_{64}$中。由于2模9的阶为6，阶为9的元素只位于$\mathbb{F}_{64}$中。
:::

::: solution exr:ffld-frobenius-f27
在$0, 1, 2$处的值是$-1, -1, 5 = 2$，所以没有根，而没有根的三次多项式不可约。于是$\operatorname{Fr}(\beta) = \beta^3 = \beta + 1$，且$\operatorname{Fr}^2(\beta) = (\beta + 1)^3 = \beta^3 + 1 = \beta + 2$。它们的和是$3\beta + 3 = 0$。这不是巧合：由@prop:ffld-conjugates，这三个数是$x^3 - x - 1$的根，它们的和是$x^2$的系数的相反数。
:::

::: solution exr:ffld-f32-generators
群$\mathbb{F}_{32}^\times$的阶是素数31。任何元素的阶都整除31，所以除1以外，每个元素的阶都是31，这给出30个生成元。由于5是素数，唯一的真子域是$\mathbb{F}_2$。因此$\mathbb{F}_2$外的每个元素在$\mathbb{F}_2$上的次数为5，由@prop:ffld-conjugates，它在$\operatorname{Fr}$下的轨道有5个元素。这30个元素分成6个轨道，每个不可约五次多项式对应一个轨道，这与$N_2(5) = (32 - 2)/5 = 6$一致。对其中任何一个，$x$在$\mathbb{F}_2[x]/(f) \cong \mathbb{F}_{32}$中的类不是0或1，所以它是生成元，且$f$是本原的。检验`TestExercises`统计出30个生成元。
:::

::: solution exr:ffld-discrete-log
对数是$\operatorname{ind}_\alpha(\alpha^3 + \alpha + 1) = 7$、$\operatorname{ind}_\alpha(\alpha^3 + \alpha^2 + \alpha) = 11$和$\operatorname{ind}_\alpha(\alpha^2 + 1) = 8$。所以商是$\alpha^{7 + 11 - 8} = \alpha^{10} = \alpha^2 + \alpha + 1$。接着$\alpha^3 + \alpha = \alpha^9$，而$b = \alpha^k$需要$2k \equiv 9 \pmod{15}$，所以$k = 12$，且$b = \alpha^3 + \alpha^2 + \alpha + 1$。最后，$(\alpha^7)^j = \alpha^9$需要$7j \equiv 9 \pmod{15}$。由于$7 \cdot 13 = 91 \equiv 1$，$j = 9 \cdot 13 = 117 \equiv 12$。验证：$7 \cdot 12 = 84 \equiv 9 \pmod{15}$。
:::

::: solution exr:ffld-count-degree-six
由莫比乌斯公式，取$\mu(1) = 1$、$\mu(2) = \mu(3) = -1$、$\mu(6) = 1$和$\mu(4) = \mu(12) = 0$，
$$ N_3(6) = \frac{3^6 - 3^3 - 3^2 + 3}{6} = \frac{696}{6} = 116 , \qquad N_2(12) = \frac{2^{12} - 2^6 - 2^4 + 2^2}{12} = \frac{4020}{12} = 335 . $$
第二个和式中$d = 4$和$d = 12$的项消失了，因为$\mu(4) = \mu(12) = 0$。它们原本会带上$2^3$和$2^1$。
:::

::: solution exr:ffld-sum-two-squares
若$q$为偶数，则弗罗贝尼乌斯映射$a \mapsto a^2$是满射，所以对某个$b$有$c = b^2 + 0^2$。若$q$为奇数，则$a^2 = b^2$当且仅当$b = \pm a$，且对$a \neq 0$有$a \neq -a$。所以平方数$S$包括0在内共有$1 + (q - 1)/2 = (q + 1)/2$个。集合$c - S = \{c - b^2\}$也有$(q + 1)/2$个元素。两者合起来有$q + 1 > q$个元素，所以它们有公共元素：对某个$a, b$有$a^2 = c - b^2$。检验`TestExercises`检查$\mathbb{F}_9$的每个元素。
:::

::: solution exr:ffld-x4-plus-1
当$p = 2$时，$x^4 + 1 = (x + 1)^4$。设$p$为奇数。则$p^2 - 1 = (p - 1)(p + 1)$是两个连续偶数的乘积，其中一个是4的倍数，所以$8 \mid p^2 - 1$。于是循环群$\mathbb{F}_{p^2}^\times$有一个8阶元素$\zeta$。它的幂$\zeta^4$阶为2，而$-1$是唯一的2阶元素，所以$\zeta^4 = -1$。因此$\zeta$是$x^4 + 1$的一个根，位于$\mathbb{F}_{p^2}$中，它在$\mathbb{F}_p$上的最小多项式次数为1或2。它是$x^4 + 1$的真因式。对$p \leq 23$，检验`TestExercises`证实了这一点。
:::

::: solution exr:ffld-lfsr-cycles
这一步是$(s_0, s_1, s_2, s_3) \mapsto (s_3, s_0 + s_3, s_1 + s_3, s_2 + s_3)$。从$1000$出发，状态是$1000, 0100, 0010, 0001, 1111$，然后又是$1000$。所以周期为5，正如$x^5 - 1 = (x - 1)(x^4 + x^3 + x^2 + x + 1)$。该多项式不可约，所以由@prop:ffld-lfsr-period，每个非零状态的周期都是5。十五个状态分成三个循环。$1100$所在的循环是$1100, 0110, 0011, 1110, 0111$，第三个循环是$1010, 0101, 1101, 1001, 1011$。
:::

::: solution exr:ffld-primitive-table
检验`TestPrimitiveTable`找到的是：在$n = 1, \dots, 8$的2、1、2、3、6、9、18、30个不可约多项式中，本原多项式有1、1、2、2、6、6、18、16个。这些数等于$\varphi(2^n - 1)/n$；例如$\varphi(255)/8 = 128/8 = 16$和$\varphi(63)/6 = 36/6 = 6$。原因是：$\mathbb{F}_{2^n}^\times$的生成元不在任何真子域中，所以它的最小多项式次数为$n$，并且是本原的。它的$n$个共轭元素阶相同，所以每个本原多项式对应$\varphi(2^n - 1)$个生成元中的$n$个。
:::

::: solution exr:ffld-lean-generator
```lean
example : (3 : ZMod 7) ^ 6 = 1 ∧ (3 : ZMod 7) ^ 2 ≠ 1 ∧ (3 : ZMod 7) ^ 3 ≠ 1 := by
  decide
```
在`ZMod 7`中，幂是$3^2 = 2$、$3^3 = 6$和$3^6 = 1$，而`decide`计算它们。这里$6 = 2 \cdot 3$，所以$6/3 = 2$和$6/2 = 3$是@prop:ffld-generators第3部分要求的两个指数。
:::

::: solution exr:ffld-wilson
设$g$是生成元。非零元素的乘积是$g^{0 + 1 + \dots + (q-2)} = g^{(q-1)(q-2)/2}$。若$q$为奇数，则$h = g^{(q-1)/2}$有$h^2 = 1$和$h \neq 1$，所以$h = -1$，乘积为$h^{q-2} = -1$，因为$q - 2$是奇数。若$q$为偶数，乘积为$(g^{q-1})^{(q-2)/2} = 1 = -1$。关于和，$0^k = 0$，其余各项是幂$(g^k)^j$，其中$0 \leq j \leq q - 2$。由于$g^k \neq 1$，几何级数的和是$\bigl((g^k)^{q-1} - 1\bigr)/(g^k - 1) = 0$。
:::

::: solution exr:ffld-euler-criterion
设$g$是生成元，$a = g^j$。若$j$为偶数，则$a = (g^{j/2})^2$。若$a = (g^i)^2$，则$j \equiv 2i \pmod{q - 1}$，且$q - 1$为偶数，所以$j$为偶数。所以$a$是平方数当且仅当$j$为偶数，这在$0 \leq j < q - 1$中的$(q - 1)/2$个指数上成立。接着，$a^{(q-1)/2} = g^{j(q-1)/2}$等于1当且仅当$q - 1$整除$j(q-1)/2$，也就是$j$为偶数。最后，如@exr:ffld-wilson，$-1 = g^{(q-1)/2}$，所以$-1$是平方数当且仅当$(q - 1)/2$为偶数，也就是当$q \equiv 1 \pmod 4$时。
:::

::: solution exr:ffld-intersection
设$d = \gcd(m, n)$。交集$E$是$\mathbb{F}_{p^m}$和$\mathbb{F}_{p^n}$的子域。由@thm:ffld-subfields，它有$p^k$个元素，其中$k \mid m$且$k \mid n$，所以$k \mid d$。反之，若$a^{p^d} = a$，则这样作用$m/d$次得到$a^{p^m} = a$，同样也得到$a^{p^n} = a$。所以$\mathbb{F}_{p^d} = \{a : a^{p^d} = a\}$同时位于两者中，且$E = \mathbb{F}_{p^d}$。对复合域$C$，设它有$p^c$个元素。它把$\mathbb{F}_{p^m}$和$\mathbb{F}_{p^n}$作为子域包含，所以$m \mid c$且$n \mid c$，于是$e = \operatorname{lcm}(m, n)$整除$c$。由于$e \mid N$，子域$\mathbb{F}_{p^e}$存在并包含两者，这由上面的论证可知。所以$C = \mathbb{F}_{p^e}$。
:::

::: solution exr:ffld-trace
每个映射$a \mapsto a^{q^i}$都是$\operatorname{Fr}$的幂，因此是可加的。对$c \in \mathbb{F}_q$，$(ca)^{q^i} = c^{q^i}a^{q^i} = ca^{q^i}$。所以$\operatorname{Tr}$是$\mathbb{F}_q$-线性的。接下来，
$$ \operatorname{Tr}(a)^q = a^q + a^{q^2} + \dots + a^{q^n} = \operatorname{Tr}(a) , $$
由于 $a^{q^n} = a$，所以 $\operatorname{Tr}(a)$ 是 $x^q - x$ 的根，且位于 $\mathbb{F}_q$ 中。最后，$\operatorname{Tr}(a)$ 是 $a$ 的次数为 $q^{n-1}$ 的多项式，因此它最多有 $q^{n-1} < q^n$ 个根。其像是一个非零的 $\mathbb{F}_q$-子空间，且等于 $\mathbb{F}_q$，即整个 $\mathbb{F}_q$。
:::

::: solution exr:ffld-closure
如果$K$是有限的，$g = 1 + \prod_{a \in K}(x - a)$的次数为$\lvert K\rvert \geq 2$且$g(a) = 1$对每一个$a \in K$成立。所以$K$不是代数闭域。

设$f$是定义在$\Omega$上的非常数多项式。它的系数属于某个$\mathbb{F}_{Q}$，且$Q = p^{n!}$成立。设$g$是$f$在$\mathbb{F}_Q$上的不可约因式，次数为$d$。在含$Q^d$个元素的域$\mathbb{F}_Q[x]/(g)$中，$x$的类是$x^{Q^d} - x$的根，由@prop:ffld-roots-xq可知。因此$g$整除$x^{Q^d} - x$。令$m = n + d$。乘积$(n + 1)(n + 2)\cdots(n + d)$包含$d$的倍数，所以$n!\,d$整除$m!$。由@thm:ffld-subfields知，$\mathbb{F}_{p^{m!}}$包含$Q^d = p^{n!d}$个$x^{Q^d} - x$的根，因此该多项式在此处分解。其因式$g$在$\mathbb{F}_{p^{m!}} \subset \Omega$中有一个根，$f$也有一个根。
:::

::: solution exr:ffld-galois-imaginaries
因为 $F$ 不可约，$\mathbb{F}_p[x]/(F)$ 是一个域。题目中的表达式恰好把域中每个元素各写了一次。它的单位群有 $N = p^\nu - 1$ 个元素，所以由拉格朗日定理，对 $a \neq 0$ 有 $a^N = 1$。对每个 $d \mid N$，用 $\psi(d)$ 表示阶为 $d$ 的元素个数。若 $\psi(d) > 0$，取一个阶为 $d$ 的元素 $a$。它的各次幂给出了 $x^d - 1$ 的 $d$ 个不同的根，而这个多项式至多有 $d$ 个根。因此，所有阶为 $d$ 的元素都是 $a$ 的幂，且 $\psi(d) = \varphi(d)$。于是，对每个 $d$ 都有 $\psi(d) \leq \varphi(d)$。考察阶为 $N$ 的循环群可知 $\sum_{d \mid N}\varphi(d) = N$。另一方面，$\sum_{d \mid N}\psi(d) = N$ 也成立。所以，对每个 $d$ 都有 $\psi(d) = \varphi(d)$，进而得到 $\psi(N) = \varphi(N) \geq 1$。
:::

::: solution exr:ffld-moore
域$K$包含$\mathbb{F}_p$，且每个非零元素都是$g$的幂，所以$K = \mathbb{F}_p(g)$。在$g$处求值，得$\mathbb{F}_p[x]/(m) \cong \mathbb{F}_p(g) = K$，且$\deg m = n$。因为$g^{p^n} = g$，所以多项式$m$整除$x^{p^n} - x$。在$K'$中，@prop:ffld-roots-xq给出$x^{p^n} - x = \prod_{b \in K'}(x - b)$。由$K'[x]$中的唯一分解，首一因式$m$是若干$x - b$的乘积，因此它有根$b \in K'$。于是$x \mapsto b$定义了一个环同态$\mathbb{F}_p[x]/(m) \to K'$。因为其定义域是域，所以它是单射，且两边都有$p^n$个元素，因此$K \cong \mathbb{F}_p[x]/(m) \cong K'$。
:::
