---
title: 模p约化
---

预解式能处理三次和四次的情形，但到了五次及以上就增长得很快。更省事的信息来源是$f$模素数后的因式分解。在$\mathbb{F}_p$上，伽罗瓦群是循环群，由弗罗贝尼乌斯映射$a \mapsto a^p$（@thm:ffld-galois-cyclic）生成。戴德金发现，这个映射在$\mathbb{Q}$上的群中留下了痕迹。

取$f = x^3 - 2$。模31时它有三个根4、7和20，因为$4^3 = 64 \equiv 2$。模5时它是$(x - 3)(x^2 + 3x + 4)$；模7时它不可约，因为模7的立方是$0$和$\pm 1$。在每种情形下，弗罗贝尼乌斯映射都在$\mathbb{F}_p$上的分裂域中置换$\bar f$的根。由@prop:ffld-conjugates可知，一个次数为$d$的不可约因式的根构成一个长度为$d$的循环。因此三种情形分别给出恒等置换、一个对换和一个3-循环（@fig:cgal-frobenius）。这三种循环类型都出现在$S_3$中，即$x^3 - 2$的群中。

::: figure fig:cgal-frobenius {fig=a5-cgal-frobenius width=0.95}
三次多项式$x^3 - 2$模31、5和7的情形，以及$a \mapsto a^p$对$\bar f$的三个根的作用。三个一次因式给出恒等置换。一个一次因式乘上一个不可约二次因式给出一个对换。一个不可约三次因式给出一个3-循环。
:::

## 戴德金定理

一个置换的循环类型，就是它各个循环长度的列表（@def:alt-cycle-type）。把$\bar f$各因式的次数按从小到大的顺序列出。这个列表就是$f$模$p$的*模式*。上面的计算说明：它就是$\bar f$的根的弗罗贝尼乌斯置换的循环类型，按从小到大排列。**戴德金模p约化定理**说，这种循环类型出现在$f$的群中。

::: theorem thm:cgal-dedekind (Dedekind关于模p约化的定理) {lean="none: Dedekind's theorem on reduction modulo p is not in Mathlib, and its proof needs algebraic number theory beyond this volume"}
设$f \in \mathbb{Z}[x]$是首一的$n$次可分多项式，它在$\mathbb{Q}$上的群为$G \leq S_n$，并设$p$是不整除$\Delta(f)$的素数。那么$G$中含有一个置换，它的循环类型就是$f$模$p$的模式。
:::

::: proof
设$\alpha_1, \dots, \alpha_n$为$f$在它的分裂域$L$中的根，按@sec:cgal-discriminant中的顺序编号。设$\beta_1, \dots, \beta_n$为$\bar f$在$\mathbb{F}_p$上的分裂域$F$中的根。$\bar f$的判别式为$\Delta(f) \bmod p \neq 0$，因为$\Delta$是系数的多项式且具有整数系数。所以$\beta_i$互不相同，且对循环类型为上述模式的置换$\pi$，有$\beta_i^p = \beta_{\pi(i)}$。

*两个多项式。* 设$u_1, \dots, u_n$是新的变量，并令
$$ \Theta = \prod_{\tau \in S_n} \Big(x - \sum_i u_i\alpha_{\tau(i)}\Big), \qquad \Psi = \prod_{\tau \in G} \Big(x - \sum_i u_i\alpha_{\tau(i)}\Big) . $$
$\Theta$作为$x$和$u_i$的多项式，其系数是$\alpha_i$的对称多项式，并且系数是整数。由环$\mathbb{Z}$上的@thm:splf-symmetric-fundamental，它们是$\alpha_i$的初等对称多项式的整系数多项式。这些就是$f$的系数（相差符号），所以$\Theta \in \mathbb{Z}[u][x]$。作用在$\Psi$的系数上的元素$\rho \in G$，把$\tau$的因子变为$\rho\tau$的因子，因此它固定$\Psi$。所以由@thm:ftgt-galois-equiv得$\Psi \in \mathbb{Q}[u][x]$。现在$\Psi$是首一多项式$\Theta$的首一因式，而$\mathbb{Z}[u]$是UFD（@cor:pring-z-ufd）。由高斯引理（@thm:pring-gauss-lemma），内容相乘；并且$\mathbb{Z}[u][x]$中首一多项式的$\mathbb{Q}(u)[x]$中的首一因式落在$\mathbb{Z}[u][x]$中。所以$\Psi \in \mathbb{Z}[u][x]$。

*约化。* 把系数模$p$约化。关于$\bar f$的系数的同样这些整系数多项式给出
$$ \bar\Theta = \prod_{\tau \in S_n} \Big(x - \sum_i u_i\beta_{\tau(i)}\Big) , $$
一个由$n!$个互异的一次因式构成的乘积，在$F[u][x]$中，因为$\beta_i$互不相同。首一$\bar\Psi$整除$\bar\Theta$，因此在$F(u)[x]$中根据唯一分解定理，存在一组$T \subseteq S_n$，满足$\lvert T\rvert = \lvert G\rvert$且
$$ \bar\Psi = \prod_{\tau \in T} \Big(x - \sum_i u_i\beta_{\tau(i)}\Big) . $$

*$T$是$G$的一个陪集。* 对$\sigma \in G$，把每个$u_i$换成$u_{\sigma(i)}$。$\Psi$中$\tau$的因子变成$x - \sum_j u_j\alpha_{\tau\sigma^{-1}(j)}$，即$\tau\sigma^{-1}$的因子。所以$\Psi$不变，$\bar\Psi$也不变。在$\bar\Psi$中，同样的代换把$\tau$的因子变为$\tau\sigma^{-1}$的因子，所以$T\sigma^{-1} = T$。于是对任意$\tau_0 \in T$，$T$都包含$\tau_0 G$，而两个集合大小相同，所以$T = \tau_0 G$。

*弗罗贝尼乌斯。* 把$F$中的系数变为$p$次幂，是$F[u][x]$的一个环自同构，它固定$\mathbb{F}_p[u][x]$。它固定$\bar\Psi$，并把$\tau$的因子变为$x - \sum_i u_i\beta_{\tau(i)}^p$，即$\pi\tau$的因子。所以$\pi T = T$，且对某个$\sigma \in G$有$\pi\tau_0 = \tau_0\sigma$。于是$\sigma = \tau_0^{-1}\pi\tau_0$与$\pi$共轭，所以它有相同的循环类型（@thm:alt-conjugacy）。
:::

排列$\sigma$依赖于$\tau_0$的选择，但在$G$中的共轭类不变。它是$p$的*弗罗贝尼乌斯类*。该定理是一个单侧检验。一个模式可证明$G$包含一个循环类型，但无论多少个素数都无法证明$G$缺乏该循环类型。@sec:cgal-chebotarev中的切博塔廖夫定理将这一情况转化为一种统计检验。

对分圆多项式$\Phi_n$和素数$q \nmid n$，@thm:cycl-mod-q求出了模式$e, e, \dots, e$，其中$e$是$q$模$n$的阶。这是自同构$\zeta \mapsto \zeta^q$在$\Phi_n$的根上的循环类型，模$q$约化后它成为弗罗贝尼乌斯映射。

第一个推论兑现了A4的承诺。多项式$x^4 + 1$在$\mathbb{Q}$上不可约，而@prop:irrt-x4-plus-1用手算证明了它模每个素数都可约。

::: proposition prop:cgal-x4-plus-1 (为什么x⁴ + 1模每个素数都可约) {lean="none: the statement rests on Dedekind's theorem on reduction modulo p, which is not in Mathlib"}
$x^4 + 1$在$\mathbb{Q}$上的群是$V_4$，它没有4循环。因此$x^4 + 1$对每一个奇素数$p$都是可约的。模2时它是$(x + 1)^4$。
:::

::: proof
由@ex:cgal-quartic-groups，这个群是$V_4$，且$\Delta = 256 = 2^8$。对奇素数$p$，如果$\bar f$不可约，就会得到模式$4$，再由@thm:cgal-dedekind得到$V_4$中的一个4-循环。但不存在这样的4-循环。模2时，由弗罗贝尼乌斯映射得$(x + 1)^4 = x^4 + 1$。
:::

同样的论证适用于任何次数为$n$、群中没有$n$-循环的不可约多项式$f$。这样的$f$在$\mathbb{Q}$上不可约，但模不整除$\Delta(f)$的每个素数都可约。在@ex:cgal-quartic-groups的四次多项式中，群为$V_4$和$A_4$的情形都如此。

## 计算模式

模式来自最大公因式。由@thm:ffld-factor-xq，$x^{p^d} - x$是$\mathbb{F}_p$上次数整除$d$的首一不可约多项式的乘积。所以$\gcd(\bar f, x^{p^d} - x)$收集了$\bar f$中次数整除$d$的因式。如果先把次数小于$d$的因式除掉，它收集的就是次数恰好为$d$的因式。

::: algorithm alg:cgal-patterns (f 对 p 取模的模式)
1. 输入首一多项式$f \in \mathbb{Z}[x]$和素数$p \nmid \Delta(f)$
2. $g \gets \bar f$，$h \gets x$，和$d \gets 1$
3. 而$2d \leq \deg g$：
4. $\quad h \gets h^p \bmod g$，使得$h = x^{p^d} \bmod g$
5. $\quad c \gets \gcd(g, h - x)$，并记录$\deg c / d$个$d$
6. $\quad g \gets g/c$，$h \gets h \bmod g$，和$d \gets d + 1$
7. 如果$\deg g > 0$，记录$\deg g$
:::

最后一步是正确的，因为一个没有次数不超过$\deg g / 2$的因式的$g$是不可约的。函数`FactorDegrees`执行循环，`Pattern`把结果写成`1+2`。

```go file=examples/A5/galoisgroup/galoisgroup.go region=patterns
g := f.Reduce(p)
x := fpoly.X(p)
h := x // h = x^(p^d) mod g
var out []int
for d := 1; 2*d <= g.Deg(); d++ {
    h = fpoly.PowMod(h, p, g)
    c := fpoly.GCD(g, h.Sub(x)) // the product of the factors of degree d
    for k := 0; k < c.Deg()/d; k++ {
        out = append(out, d)
    }
    if c.Deg() > 0 {
        g, _ = g.DivMod(c)
        h = h.Mod(g)
    }
}
if g.Deg() > 0 {
    out = append(out, g.Deg()) // no factor of degree <= deg g / 2 is left
}
```

::: example ex:cgal-quintic-s5 (群为S5的五次多项式)
设$f = x^5 - 4x + 2$。由2处的艾森斯坦判别法，它不可约；并且$\Delta(f) = -212144 = -2^4 \cdot 13259$，其中13259是素数。模3时，$f$是$x^5 - x - 1$，它不可约，所以$G$含有一个5-循环。模7时，
$$ f \equiv (x^2 - 3x - 1)(x^3 + 3x^2 + 3x - 2) , $$
两者均不可约，因此$G$是一个对换与一个不相交的 3-循环的乘积$\sigma$。于是$\sigma^3$是一个对换$(a\ b)$。

一个 5-循环和一个对换生成$S_5$。5-循环的某个幂是将$a$送到$b$的 5-循环。把根重新编号，使该幂为$(1\ 2\ 3\ 4\ 5)$、对换为$(1\ 2)$。用$(1\ 2\ 3\ 4\ 5)$的幂共轭$(1\ 2)$，得到$(2\ 3)$、$(3\ 4)$和$(4\ 5)$，而相邻对换生成$S_5$（@prop:alt-transpositions-generate）。所以$G = S_5$。
:::

对$f$，首次出现$S_5$中每种循环类型的素数分别是：

| 模式 | $1^5$ | $1^3\,2$ | $1\,2^2$ | $1^2\,3$ | $2\,3$ | $1\,4$ | $5$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 首个$p$ | 769 | 257 | 5 | 13 | 7 | 11 | 3 |

这里$1^3\,2$表示三个一次因式和一个二次因式。单位元和对换很少出现，而且出现得较晚。@sec:cgal-chebotarev衡量它们有多稀有。

::: check chk:cgal-reduction
1. 将 $x^3 - 2$ 模 11 和模 13 分解因式，并写出相应的 Frobenius 置换。
2. 四次方程 $x^4 - 10x^2 + 1$ 有 $\Delta = 2^{14} \cdot 3^2$ 和群 $V_4$。证明它对每一个素数 $p \geq 5$ 都可约。
3. 四次方程 $x^4 + 5x + 5$具有 $\Delta = 5^3 \cdot 11^2$ 和群 $C_4$。它模一个素数 $p \neq 5, 11$ 可以有哪些模式？哪些四次模式永远不会出现？
:::
