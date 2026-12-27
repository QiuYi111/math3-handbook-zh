---
title: 模 p 约化
---

纳格尔-卢茨检验用一个有限列表从上方限制扭点。在有限域上数点给出第二种上界，两种上界常常一致。

## 简化曲线与简化点

::: definition def:tors-reduction (模 p 约化)
设$E$由具有$a_i \in \mathbb{Z}$的韦伊方程$[a_1, a_2, a_3, a_4, a_6]$给出，并设$p$为素数。由$[\tilde{a}_1, \tilde{a}_2, \tilde{a}_3, \tilde{a}_4, \tilde{a}_6]$中系数的剩余类给出的$\mathbb{F}_p$上的曲线$\tilde{E}$称为**约化曲线**，即$E$模$p$的约化。对$P \in E(\mathbb{Q})$，写成$P = [X : Y : Z]$，其中整数$X$、$Y$、$Z$的最大公约数为 1。$P$的约化是$\tilde{P} = [\tilde{X} : \tilde{Y} : \tilde{Z}]$。
:::

三元组$(X, Y, Z)$在差一个符号的意义下唯一，且其剩余类不全为 0，所以$\tilde{P}$是$\mathbb{F}_p$上射影平面的一个点。$E$的射影方程有整数系数，且在$(X, Y, Z)$处成立，所以模$p$也成立，从而$\tilde{P}$在$\tilde{E}$上。约化曲线的判别式是$\tilde{\Delta}$，即$\Delta$的剩余类，因为$\Delta$是关于$a_i$的整系数多项式（@def:glaw-discriminant）。

对于短形式$y^2 = x^3 + ax + b$，把一个仿射点写成最简形式$P = (m/e^2, n/e^3)$，如@lem:tors-denominators中那样。那么
$$ P = [me : n : e^3] , $$
且$me$、$n$、$e^3$的最大公约数为 1，因为$n$与$e$互素。若$p \nmid e$，则$\tilde{P}$是仿射点$(m/e^2, n/e^3)$模$p$。若$p \mid e$，则$\tilde{P} = [0 : \tilde{n} : 0] = \tilde{O}$。所以
$$ \tilde{P} = \tilde{O} \iff P \in E(p) . $$ {#eq:tors-kernel}

::: definition def:tors-good-reduction (良好约化与不良约化)
具有整数系数的韦伊方程在$p$处有良好约化当且仅当$p \nmid \Delta$，即当$\tilde{E}$是定义在$\mathbb{F}_p$（@thm:glaw-nonsingular-delta）上的椭圆曲线。一条定义在$\mathbb{Q}$上的椭圆曲线$E$在$p$处有**良好约化**，当且仅当存在一个关于$E$、具有整数系数的方程，并且该方程满足$p \nmid \Delta$。否则，$E$在$p$处有**不良约化**。
:::

短形式$y^2 = x^3 + ax + b$有$\Delta = -16(4a^3 + 27b^2)$。所以它在$p$处有良好约化，当且仅当$p$为奇数且$p \nmid 4a^3 + 27b^2$。它在 2 处永远没有良好约化，尽管理论上它定义的曲线可能有。

## 最简方程

一条曲线有许多方程，一个方程的不良素数未必是曲线的不良素数。方程$y^2 = x^3 + 64$有$\Delta = -1769472 = -2^{16} \cdot 3^3$。变换$x = 4x'$、$y = 8y'$，在@eq:glaw-change中是$[2, 0, 0, 0]$，把它变成$y'^2 = x'^3 + 1$，其判别式为$\Delta' = -432 = -2^4 \cdot 3^3$。因子是$2^{12}$，正如@prop:glaw-delta-scale所预测。

若方程$E$满足对所有$i$都有$v_p(a_i) \geq 0$，且$v_p(\Delta)$是所有这类$E$的方程中最小的，则称它在$p$处是**极小 Weierstrass 方程**。若$v_p(\Delta) < 12$，则该方程在$p$处极小。确实，变换$[u, r, s, t]$给出$\Delta' = u^{-12}\Delta$，所以要降低$v_p(\Delta)$需要$v_p(u) \geq 1$，进而$v_p(\Delta') \leq v_p(\Delta) - 12 < 0$。这样的方程不可能有$p$-整系数。每条$\mathbb{Q}$上的椭圆曲线都有一个整系数方程，它在每个$p$处同时极小 [@silverman2009，Section VIII.8]。该曲线在$p$处有好约化，当且仅当这个方程有$p \nmid \Delta$。

曲线 37a，即@ex:glaw-37a-multiples中的$y^2 + y = x^3 - x$，有$\Delta = 37$。所以它唯一的不良素数是 37。它的短形式$Y^2 = X^3 - 16X + 16$$X = 4x$、$Y = 8y + 4$有判别式$\Delta = 2^{12} \cdot 37$。这个方程在 2 处不良，而曲线在 2 处良好。检验`TestReduction`检查短形式在$p = 3, 5, 7$处的点数 7、8、9。

## 扭点单射

::: theorem thm:tors-reduction-injective (约化在扭点上是单射)
设$E : y^2 = x^3 + ax + b$，其中$a, b \in \mathbb{Z}$，并设素数$p$满足$p \nmid 2(4a^3 + 27b^2)$。则$\tilde{E}$是$\mathbb{F}_p$上的椭圆曲线，$P \mapsto \tilde{P}$是同态$E(\mathbb{Q}) \to \tilde{E}(\mathbb{F}_p)$，其核为$E(p)$。它在$E(\mathbb{Q})_{\mathrm{tors}}$上是单射。因此$E(\mathbb{Q})_{\mathrm{tors}}$的阶整除$\#\tilde{E}(\mathbb{F}_p)$。
:::

::: proof
素数$p$是奇数，且不整除$\Delta = -16(4a^3 + 27b^2)$。所以由@prop:cubc-weierstrass-smooth知$\tilde{E}$非奇异，这需要$2 \neq 0$在$\mathbb{F}_p$中成立。

负点与零点。点$O = [0 : 1 : 0]$约化为$\tilde{O}$。若$P = [X : Y : Z]$，则$-P = [X : -Y : Z]$，所以$\widetilde{-P} = -\tilde{P}$。

直线。设$P_1$、$P_2$、$P_3 \in E(\mathbb{Q})$在$L$上共线，按重数计算。我们来证明$\tilde{P}_1$、$\tilde{P}_2$、$\tilde{P}_3$在$\mathbb{F}_p$上的平面中也共线，按重数计算。把$L$写成$\alpha X + \beta Y + \gamma Z = 0$，其中整数$\alpha$、$\beta$、$\gamma$的最大公约数为 1。$L$上的整数向量构成映射$\mathbb{Z}^3 \to \mathbb{Z}$、$w \mapsto \alpha w_1 + \beta w_2 + \gamma w_3$的核$\Lambda$。这个映射是满射，所以$\Lambda$有基$u$、$v$。若$c u + d v \equiv 0 \pmod p$，则$(cu + dv)/p$属于$\Lambda$，所以$p$整除$c$和$d$。因此$\tilde{u}$和$\tilde{v}$在$\mathbb{F}_p$上线性无关，它们张成一条直线$\tilde{L}$。

设$F = Y^2Z - X^3 - aXZ^2 - bZ^3$，$G(s, t) = F(su + tv)$是整系数三次齐次式。$P_i$的本原向量是$s_iu + t_iv$，其中整数$s_i$、$t_i$互素。由@def:cubc-multiplicity和@lem:cubc-no-line，
$$ G(s, t) = c \prod_{i=1}^{3} (t_is - s_it) $$
$c \in \mathbb{Q}$不为0。每个因子都是本原的，因此由高斯引理（@thm:pring-gauss-lemma，应用于$G(s, 1)$，其系数相同），它们的乘积也是本原的。由于$G$具有整数系数，故$c$是整数。对$p$取模：得$\tilde{G} = \tilde{c} \prod (\tilde{t}_is - \tilde{s}_it)$，以及$\tilde{G}(s, t) = \tilde{F}(s\tilde{u} + t\tilde{v})$。若$\tilde{c} = 0$，则$\tilde{F}$在$\tilde{L}$处消失，于是$\tilde{E}$包含一条直线，与@lem:cubc-no-line矛盾。所以$\tilde{c} \neq 0$，且$\tilde{L}$与$\tilde{E}$在点$[\tilde{s}_i\tilde{u} + \tilde{t}_i\tilde{v}] = \tilde{P}_i$相交，这些点的重数即为各因子的重数。

同态。由@exr:glaw-collinear-sum，对共线点有$P_1 + P_2 = -P_3$，然后得到$\tilde{P}_1 + \tilde{P}_2 + \tilde{P}_3 = \tilde{O}$。因此有$\widetilde{P_1 + P_2} = -\tilde{P}_3 = \tilde{P}_1 + \tilde{P}_2$。每一对$P_1$、$P_2$都有一个这样的第三点$P_3$，所以约化是一个同态。它的核是$E(p)$，由@eq:tors-kernel得出。

挠点。若$P$的阶有限且$\tilde{P} = \tilde{O}$，则$P \in E(p)$，于是由@thm:tors-filtration的第 3 部分得$P = O$。因此该核与$E(\mathbb{Q})_{\mathrm{tors}}$的交集只有$O$。$E(\mathbb{Q})_{\mathrm{tors}}$的像是$\tilde{E}(\mathbb{F}_p)$的子群，且阶相同；由 Lagrange 定理，这个阶整除$\#\tilde{E}(\mathbb{F}_p)$。
:::

该定理针对简式陈述，因此遗漏了每条曲线的$p = 2$，以及每当$3 \mid a$时的$p = 3$。对于具有整数系数且在$p$处具有良好约化的方程$[a_1, \dots, a_6]$，约化仍是同态[@silverman2009, 第七章命题 VII.2.1]。它在阶与$p$互素的 torsion 点上是单射的[@silverman2009, 第七章命题 VII.3.1]。我们不证明这些内容。

## 两个例子

::: example ex:tors-x3-plus-1-reduction (用计数法求 y^2 = x^3 + 1 的挠点)
这里$4a^3 + 27b^2 = 27$，所以允许取$p = 5$和$p = 7$。在$\mathbb{F}_5$上，平方数是 0、1、4。当$x = 0, \dots, 4$时，$x^3 + 1$的值依次为 1、2、4、3、0，因此$x = 0$和$x = 2$各给出两个点，$x = 4$给出一个点。再加上$\tilde{O}$，共 6 个点。在$\mathbb{F}_7$上，同样计数得到 12 个点。所以挠点群的阶整除$\gcd(6, 12) = 6$。@prop:glaw-e1-z6的六个点都是有限阶的，所以$E(\mathbb{Q})_{\mathrm{tors}} \cong \mathbb{Z}/6\mathbb{Z}$，且模 5 约化是到$\tilde{E}(\mathbb{F}_5)$的双射（@fig:tors-reduction）。
:::

::: figure fig:tors-reduction {fig=t4-tors-reduction width=0.9}
$\mathbb{F}_5$上曲线$y^2 = x^3 + 1$的点（左，6 个点，含$\tilde{O}$）和$\mathbb{F}_7$上的点（右，12 个点）。$E(\mathbb{Q})$的五个仿射挠点约化为实心点。模 5 时，它们填满整个群；模 7 时，它们构成指数为 2 的子群。
:::

不用纳格尔-卢茨的候选点搜索，仅凭约化就证明了挠点至多有六个。这是确定挠点的常规方法：两三个约化良好的素数给出上界，搜索高度较小的点给出下界。

::: example ex:tors-x3-plus-17 (y^2 = x^3 + 17 的挠点)
这里$4a^3 + 27b^2 = 7803 = 3^3 \cdot 17^2$，所以允许取$p = 5$和$p = 7$。计数得$\#\tilde{E}(\mathbb{F}_5) = 6$和$\#\tilde{E}(\mathbb{F}_7) = 13$。由于$\gcd(6, 13) = 1$，挠点群是平凡的。除$O$外的每个有理点，如$(-2, 3)$或$(2, 5)$，都是无穷阶的。
:::

::: algorithm alg:tors-reduce (用约化估计挠点的上界)
输入：整数$a$、$b$，满足$D = 4a^3 + 27b^2 \neq 0$，以及一个上界$N$。

1. 令$g = 0$。
2. 对每个满足$p \nmid D$的奇素数$p \leq N$，计算$n_p = \#\tilde{E}(\mathbb{F}_p)$：一个点$\tilde{O}$，再加上对每个$x \in \mathbb{F}_p$，满足$y^2 = x^3 + ax + b$的$y$的个数。
3. 将$g$替换为$\gcd(g, n_p)$。
4. 返回 $g$，它是 $E(\mathbb{Q})_{\mathrm{tors}}$的阶的倍数。
:::

如果事先把模$p$的平方数列成表，第二步对每个素数需要$p$步。下面的 Go 函数使用了同一包中的`Count`。

```go file=examples/T4/torsion/reduce.go region=reduce
// ReductionBound returns the primes p <= maxP of good reduction for
// y^2 = x^3 + ax + b, that is p odd and p not dividing 4a^3 + 27b^2, the
// counts #E(F_p) at these primes, and their gcd. The torsion subgroup of
// E(Q) injects into each E(F_p), so its order divides the gcd.
func ReductionBound(a, b, maxP int64) (primes []int64, counts []int, g int) {
    D := Disc(a, b)
    for p := int64(3); p <= maxP; p += 2 {
        if !big.NewInt(p).ProbablyPrime(0) {
            continue
        }
        if new(big.Int).Rem(D, big.NewInt(p)).Sign() == 0 {
            continue // bad reduction at p
        }
        n := Count(a, b, p)
        primes, counts = append(primes, p), append(counts, n)
        g = gcd(g, n)
    }
    return primes, counts, g
}
```

所得上界不必是精确的。对于$y^2 = x^3 - 4x$，挠点群是$\{O, (0, 0), (2, 0), (-2, 0)\}$，阶为 4，最大公约数是 4。对于$y^2 = x^3 + 4x$，挠点群是 4 阶循环群，最大公约数仍是 4。最大公约数只看阶，看不到结构。

::: check chk:tors-reduction
1. 对于哪些素数，$y^2 = x^3 + 8$如所写具有良好的约化？
2. $y^2 = x^3 + 64$在 2 处是最小的吗？在 3 处呢？
3. 已知$\#\tilde{E}(\mathbb{F}_5) = 6$和$\#\tilde{E}(\mathbb{F}_7) = 3$，@thm:tors-reduction-injective对$y^2 = x^3 + 4$说了什么？
:::
