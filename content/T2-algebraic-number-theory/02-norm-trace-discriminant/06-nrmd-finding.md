---
title: 求整数基
---

由@cor:nrmd-squarefree可知，只有平方整除判别式的素数才能整除指数。对每个这样的素数有一个有限检验。本节给出该检验、一个常使它无需检验的引理，以及两族域的整数基。

## 素数处的检验

::: proposition prop:nrmd-test (素数处的检验) {lean="none: the test needs the ring of integers modulo the lattice as a finite abelian group, which Mathlib does not package"}
设$w_1, \dots, w_n$为$K$的基，由$K$中的整数构成，令$\Lambda$为它们张成的子群，令$p$为素数。则$p$整除$[\mathcal{O}_K : \Lambda]$当且仅当下列数之一是
$$ z = \frac{c_1w_1 + \dots + c_nw_n}{p} , \qquad 0 \le c_i < p , \quad c_i \in \mathbb{Z} \text{ not all } 0 , $$ {#eq:nrmd-test}
$K$中的整数。
:::

::: proof
假设$p$整除有限阿贝尔群$\mathcal{O}_K/\Lambda$的阶。则该群有一个阶为$p$的元素。它是某个$x \in \mathcal{O}_K$的类，其中$x \notin \Lambda$且$px \in \Lambda$。写$px = \sum_i a_iw_i$，其中$a_i \in \mathbb{Z}$，令$c_i$为$a_i$模$p$的余数。则$z = \frac1p\sum_i c_iw_i$与$x$相差$\Lambda$中的一个元素。因此$z$在$\mathcal{O}_K$中，且不在$\Lambda$中。特别地，$c_i$不全为$0$。

反之，设$z$如@eq:nrmd-test在$\mathcal{O}_K$中。其坐标$c_i/p$不全在$\mathbb{Z}$中，所以$z \notin \Lambda$。但$pz \in \Lambda$，所以$z$的类的阶为$p$，且$p$整除$\mathcal{O}_K/\Lambda$的阶。
:::

若检验找到$z$，我们可以扩大格。设$k$是满足$c_k \neq 0$的最后一个位置。取$u$，使$uc_k \equiv 1 \pmod p$。将$z$乘以$u$，并把系数模$p$化简，因此可设$c_k = 1$。于是
$$ w_k = pz - c_1w_1 - \dots - c_{k-1}w_{k-1} . $$
于是格$\Lambda + \mathbb{Z}z$有一个基，其中$z$替换$w_k$。该变换矩阵的行列式为$1/p$，所以判别式除以$p^2$。这也减少了工作量：只需检验最后一个非零系数为$1$的数$z$，共有$1 + p + \dots + p^{n-1}$个。

::: algorithm alg:nrmd-basis (整数基) {lean="none: the algorithm rests on the test at a prime, which needs the ring of integers modulo a lattice as a finite abelian group that Mathlib does not package"}
输入：$K$中整数$a$的幂$1, a, \dots, a^{n-1}$（其中$K = \mathbb{Q}(a)$），列表为`w`，其判别式为`d`，以及满足$p^2 \mid d$的素数$p$。输出：$K$的整数基和$d_K$。函数`missing`返回一个数$z$，其满足上述$c_k = 1$，以及位置$k$；若不存在则返回空。

```go file=examples/T2/disc/disc.go region=basis
for _, p := range primes {
    p2 := big.NewInt(p * p)
    for new(big.Int).Rem(d, p2).Sign() == 0 {
        z, k := K.missing(w, p) // z = (... + 1 w[k])/p
        if z == nil {
            break // p does not divide the index
        }
        w[k] = z
        d.Quo(d, p2)
    }
}
return w, d
```
:::

程序会停止，因为每次替换后整数$\lvert d\rvert$都变小。循环离开素数$p$时，由@prop:nrmd-test可知该素数不整除指数。之后的每个指数都整除它。所以最后列表中没有一个素数整除指数。列表外的素数也不整除指数，因为它不整除最初的指数。所以指数为$1$。素数的顺序不影响格，因为结果总是$\mathcal{O}_K$。要检验$z$是否为整数，程序由$z, z^2, \dots, z^n$的迹计算$z$的特征多项式，并查看其系数。

::: example ex:nrmd-dedekind (戴德金的三次域)
设$a$为$f(x) = x^3 - x^2 - 2x - 8$的根。$8$的因子都不是根，所以$f(x)$不可约。三次方程公式给出
$$ \operatorname{disc} f = 4 + 32 - 32 - 1728 - 288 = -2012 = -2^2 \cdot 503 , $$
且$503$是素数。所以指数是$1$或$2$。在$2$处的检验有七个候选，其中之一是$c = (a^2 + a)/2$。利用$a^3 = a^2 + 2a + 8$可得
$$ c \cdot 1 = \tfrac12 a + \tfrac12 a^2 , \qquad c \cdot a = 4 + a + a^2 , \qquad c \cdot a^2 = 8 + 6a + 2a^2 . $$
该矩阵的特征多项式是$x^3 - 3x^2 - 10x - 8$。所以$c$是整数，$a$的指数是$2$，且$d_K = -2012/4 = -503$。一个整数基是$1, a, c$。

$c$的指数也是$2$。第4章证明，在这个域中每个指数都是偶数，所以没有环$\mathbb{Z}[b]$等于$\mathcal{O}_K$。
:::

## Eisenstein多项式

对于大素数，检验很长，但下一个引理无需计算就能判定许多情形。

::: lemma lem:nrmd-eisenstein (Eisenstein 与索引)
设$a$是monic多项式$f(x)$的一个根，该多项式在素数$p$处为Eisenstein多项式，且设$K = \mathbb{Q}(a)$。则$p$不能整除$[\mathcal{O}_K : \mathbb{Z}[a]]$。
:::

::: proof
设$n$为$f(x)$的次数。它不可约（A4，@thm:irrt-eisenstein），所以$n = [K : \mathbb{Q}]$。假设$p$整除指数。由@prop:nrmd-test存在一个整数
$$ z = \frac{c_0 + c_1a + \dots + c_{n-1}a^{n-1}}{p} $$
取$K$中的元，系数满足$0 \le c_i < p$，不全为$0$。设$j$是最小的满足$c_j \neq 0$的指标，将$z$乘以$a^{n-1-j}$：
$$ z a^{n-1-j} = \frac{c_ja^{n-1}}{p} + \frac{a^n}{p}\bigl(c_{j+1} + c_{j+2}a + \dots + c_{n-1}a^{n-2-j}\bigr) . $$
由于$p$整除$f(x)$除首项外的所有系数，等式$f(a) = 0$给出$a^n/p \in \mathbb{Z}[a]$。所以$y = c_ja^{n-1}/p$在$\mathcal{O}_K$中，其范数是整数。但$\operatorname{N}(a)$等于$f(0)$差一个符号，且$p$恰好整除$f(0)$一次。所以
$$ \operatorname{N}(y) = \frac{c_j^n \operatorname{N}(a)^{n-1}}{p^n} $$
分子含$p^{n-1}$，分母含$p^n$，且$p$不整除$c_j$。这不是整数，矛盾。
:::

::: lean lem:nrmd-eisenstein
:::

这个引理常在平移后使用。对每个整数$c$，有$\mathbb{Z}[a] = \mathbb{Z}[a - c]$，且$a - c$是$f(x + c)$的根。

::: example ex:nrmd-cube-root-10 (10 的立方根的域，已完成)
设 $\theta = \sqrt[3]{10}$。多项式 $x^3 - 10$在 $2$ 和 $5$ 处满足艾森斯坦准则，因此 $2$ 和 $5$ 不整除 $\theta$ 的索引。判别式为 $-2700 = -2^2 \cdot 3^3 \cdot 5^2$，故索引为 $1$ 或 $3$。整数 $b = (1 + \theta + \theta^2)/3$ 表明其为 $3$。因此 $d_K = -2700/9 = -300$，且 $1, \theta, b$ 是整数基，因为 $b$ 替代了 $\theta^2$。

对于$\theta = \sqrt[3]{2}$，判别式是$-108 = -2^2 \cdot 3^3$。多项式$x^3 - 2$在$2$处是艾森斯坦的。移位$(x + 2)^3 - 2 = x^3 + 6x^2 + 12x + 6$在$3$处是艾森斯坦的。因此$\mathcal{O}_K = \mathbb{Z}[\sqrt[3]{2}]$和$d_K = -108$。这就是搜索@sec:nrmd-opening未果的原因。
:::

::: example ex:nrmd-cyclotomic (单位根的p次域)
设$p$为奇素数，$\zeta = \zeta_p$和$K = \mathbb{Q}(\zeta)$为次数为$p - 1$的多项式。$\zeta$的最小多项式是$\Phi_p(x) = x^{p-1} + \dots + x + 1$，且$\Phi_p(x + 1)$在$p$处是艾森斯坦的（A4，@prop:irrt-cyclotomic-prime，由其证明）。因此$p$不整除$\zeta$的索引。

我们通过@prop:nrmd-power-basis计算判别式。函数$(x - 1)\Phi_p(x) = x^p - 1$在$\zeta$处的导数是$(\zeta - 1)\Phi_p'(\zeta) = p\zeta^{p-1}$。由@eq:nrmd-norm-linear、$\operatorname{N}(1 - \zeta) = \Phi_p(1) = p$和$\operatorname{N}(\zeta) = \Phi_p(0) = 1$可知。次数$p - 1$为偶数，因此也$\operatorname{N}(\zeta - 1) = p$。故得$\operatorname{N}(\Phi_p'(\zeta)) = p^{p-1}/p = p^{p-2}$。符号为$(-1)^{(p-1)(p-2)/2} = (-1)^{(p-1)/2}$，因为$p - 2$是奇数。所以
$$ \operatorname{disc}\mathbb{Z}[\zeta_p] = (-1)^{(p-1)/2}\, p^{p-2} . $$ {#eq:nrmd-cyclotomic}
没有其他素数整除这个数。因此，指数是$1$，*域$\mathbb{Q}(\zeta_p)$的整数环是$\mathbb{Z}[\zeta_p]$*，@eq:nrmd-cyclotomic是该数域的判别式。对于$p = 3$、$5$和$7$，分别是$-3$、$125$和$-7^5 = -16807$。第九章证明了对所有$\mathbb{Q}(\zeta_n)$都成立。
:::

## 立方纯域

**纯立方域**是形如 $\mathbb{Q}(\sqrt[3]{m})$ 的域，其中 $m$ 是不为立方数的整数。改变 $m$ 的立方因子或其符号不会改变该域，因此设 $m > 1$ 为无立方因子数。于是可写 $m = hk^2$，其中互素的无平方因子正整数 $h$ 和 $k$：$k$ 中的素数都是对 $m$ 除以两次的那些素数。设 $\theta = \sqrt[3]{m}$ 和 $\theta' = \theta^2/k$。则 $\theta'^3 = h^2k$，所以 $\theta'$ 也是该域中的整数。

::: proposition prop:nrmd-pure-cubic (纯立方域的整数基) {lean="none: the integral bases of pure cubic fields need case work modulo 9 and the discriminant of x cubed minus m, which Mathlib does not have"}
设$m = hk^2 > 1$如上为无立方因子数，且$K = \mathbb{Q}(\theta)$满足$\theta = \sqrt[3]{m}$。

1. 若$m \not\equiv 1, 8 \pmod 9$，则$1, \theta, \theta^2/k$是整数基，且$d_K = -27h^2k^2$。
2. 若$m \equiv \varepsilon \pmod 9$与$\varepsilon = 1$或$\varepsilon = -1$，则$1, \theta, (k + \varepsilon k\theta + \theta^2/k)/3$是整数基，且$d_K = -3h^2k^2$。
:::

@exr:nrmd-pure-cubic要求证明。整除 $hk$ 的素数由该引理决定，而 $3$ 由一次平移决定。对于 $m = 10$，我们有 $h = 10$、$k = 1$ 和 $\varepsilon = 1$，这再次给出基 $1, \theta, b$ 和 $d_K = -300$。对于 $m = 28 = 7 \cdot 2^2$，$\theta$ 的指数是 $6$：基是 $1, \theta, (4 + 4\theta + \theta^2)/6$，且 $d_K = -3 \cdot 14^2 = -588$。

在@fig:nrmd-pure-cubic中，每种情况都有其各自的直线。平方自由数$m$对应的点位于其情况的直线上，而$k > 1$对应的点则在其下方。$m = hk^2$与$m = h^2k$的区域相同，因为$\theta'$生成了$K$。例如，$\mathbb{Q}(\sqrt[3]{12}) = \mathbb{Q}(\sqrt[3]{18})$。

::: figure fig:nrmd-pure-cubic {fig=t2-nrmd-pure-cubic width=0.88}
次数不超过50的无立方因子整数 $m \le 50$ 对应的域 $\mathbb{Q}(\sqrt[3]{m})$ 的判别式。高度为 $\sqrt{\lvert d_K\rvert/3}$，在情况1中为 $3hk$，在情况2中为 $hk$。两条直线分别为 $y = 3m$ 和 $y = m$。
:::

判别式不能确定数域。域 $\mathbb{Q}(\sqrt[3]{6})$ 和 $\mathbb{Q}(\sqrt[3]{12})$ 都有 $hk = 6$，且判别式为 $-972$，但它们不同构。对于 $\theta = \sqrt[3]{6}$，立方为 $12$ 的元素 $r + s\theta + t\theta^2$ 的迹为 $0$，所以 $r = 0$。$s\theta + t\theta^2$ 的立方是 $6s^3 + 36t^3 + 18st(s\theta + t\theta^2)$。因此 $st = 0$，进而 $12 = 6s^3$ 或 $12 = 36t^3$。这两个方程在 $\mathbb{Q}$ 中都无解。

::: check chk:nrmd-finding
1. 对于次数为4的域，当最后一个非零系数为 $1$ 时，在 $p = 3$ 处需要测试多少个数？
2. 用一次平移证明：对于方程$x^3 - 3x + 1$的根$a$，其判别式为$81$，有$\mathbb{Z}[a] = \mathcal{O}_K$。
3. 给出 $\mathbb{Q}(\sqrt[3]{17})$ 的整数基和判别式。
4. 对于哪个无立方因子的$m > 1$，$\sqrt[3]{m}$的指数等于$1$？
:::
