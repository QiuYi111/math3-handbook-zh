---
title: 扩张
---

## 扩张的类

$A$被$B$扩张，就是一个短正合序列
$$ \xi\colon \quad 0 \to B \xrightarrow{\ i\ } E \xrightarrow{\ p\ } A \to 0 . $$ {#eq:exto-extension}
若存在同态$\varphi\colon E \to E'$满足$\varphi i = i'$和$p'\varphi = p$（@def:exsq-module-extension），则称这两个扩张*等价*。由短五项引理，这样的$\varphi$是同构。这就是**模扩张的等价**。A6 通过手工计算求出了$\mathbb{Z}/p$按$\mathbb{Z}/p$的$p$个类，并预言它们构成一个群。

序列$\xi$在@eq:exto-ext-long中（取$M = A$）给出连接同态$\delta\colon \operatorname{Hom}(A, A) \to \operatorname{Ext}^1(A, B)$。

::: definition def:exto-class (扩张的类)
扩张 $\xi$ 的类是 $c(\xi) = \delta(1_A) \in \operatorname{Ext}^1(A, B)$。
:::

::: lean def:exto-class
:::

当且仅当$1_A$来自$\operatorname{Hom}(A, E)$，即$\xi$分裂时，类为$0$。因此$c(\xi)$是分裂的障碍。下面的引理计算它。

::: lemma lem:exto-class (由分解求类) {lean="none: the proof is long and is left to a later pass"}
设$\varepsilon\colon P \to A$为投射分解。设$\lambda\colon P_0 \to E$满足$p\lambda = \varepsilon$，并设$h\colon P_1 \to B$是满足$ih = \lambda d_1$的同态。则$hd_2 = 0$，且$c(\xi) = -[h]$。
:::

::: proof
我们有$p\lambda d_1 = \varepsilon d_1 = 0$，所以$h$存在，且$ihd_2 = \lambda d_1d_2 = 0$。在$\operatorname{Hom}^\bullet(P, A)$中，$1_A$的上循环是$\varepsilon$。它提升为$\lambda \in \operatorname{Hom}(P_0, E)$。由@eq:exto-ext-sign得$d(\lambda) = -\lambda d_1 = -ih$。因此由@prop:lexh-delta-formula得$\delta[\varepsilon] = -[h]$。
:::

若去掉@eq:exto-ext-sign中的符号，类就是$+[h]$。这是@eq:exto-epsilon的因子$\varepsilon_1 = -1$。

::: theorem thm:exto-extensions (Ext 和扩张) {lean="none: Mathlib has Ext with the class of a short exact sequence, but not the bijection of the first Ext group with the classes of extensions"}
映射$\xi \mapsto c(\xi)$是从$A$被$B$扩张的等价类到$\operatorname{Ext}^1(A, B)$的双射。分裂扩张对应$0$。
:::

::: proof
等价扩张有相同的类，因为$\delta$是自然的。固定投射分解$P \to A$，并设$K = \operatorname{im} d_1 = \ker \varepsilon$。满足$h\colon P_1 \to B$和$hd_2 = 0$的同态形如$h = \bar hd_1$，其中$\bar h\colon K \to B$，因为$K \cong P_1/\operatorname{im} d_2$。

*满射*。设 $h$ 是这样的同态。定义
$$ E_h = (B \oplus P_0)/\{(\bar hk, -k) : k \in K\}, \qquad i(b) = [b, 0], \qquad p[b, x] = \varepsilon x . $$ {#eq:exto-pushout}
若$[b, 0] = 0$，则$k = 0$且$b = 0$，所以$i$是单射。映射$p$是满射。若$\varepsilon x = 0$，则$x \in K$且$[b, x] = [b + \bar hx, 0]$。因此这是扩张$\xi_h$。提升$\lambda x = [0, x]$满足$\lambda d_1y = [0, d_1y] = [hy, 0]$，所以由@lem:exto-class得$c(\xi_h) = -[h]$。$\operatorname{Ext}^1(A, B)$的每个元素都可写成$-[h]$，其中$h$取某个值。

*单射。* 设$\xi$和$\xi'$有相同的类，其中的$\lambda, h$和$\lambda', h'$如引理所述。则对某个$g\colon P_0 \to B$有$h' - h = gd_1$。将$\lambda$替换为$\lambda + ig$。这仍是$\varepsilon$的提升，并把$h$换成$h + gd_1 = h'$。所以不妨设$h = h'$。$E$的每个元素形如$ib + \lambda x$，其中$b \in B$且$x \in P_0$。置
$$ \varphi(ib + \lambda x) = i'b + \lambda'x . $$
这是明确定义的：如果$ib + \lambda x = 0$，则$\varepsilon x = 0$，所以$x \in K$和$\lambda x = i\bar hx$。因此$b = -\bar hx$和$i'b + \lambda'x = 0$。我们有$\varphi i = i'$和$p'\varphi = p$，所以$\xi$和$\xi'$等价。
:::

::: example ex:exto-cyclic (循环群的扩张)
设$m, n \geq 1$，$A = \mathbb{Z}/m$，$B = \mathbb{Z}/n$。取$P_1 = P_0 = \mathbb{Z}$，$d_1 = m$，同态$h\colon \mathbb{Z} \to \mathbb{Z}/n$由$k = h(1)$给出。由@eq:exto-pushout
$$ E_k = \langle u, e \mid nu = 0,\ me = ku \rangle, \qquad i(1) = u, \qquad p(u) = 0,\ p(e) = 1 . $$ {#eq:exto-ek}
这些类就是$\operatorname{Ext}^1(\mathbb{Z}/m, \mathbb{Z}/n) = (\mathbb{Z}/n)/m(\mathbb{Z}/n) \cong \mathbb{Z}/\gcd(m, n)$的元素。$E_k$的关系矩阵的行列式（至多相差符号）为$mn$，其元素的最大公约数为$g = \gcd(m, n, k)$。所以$E_k \cong \mathbb{Z}/g \oplus \mathbb{Z}/(mn/g)$。

当$m = n = p$时，有$p$个类，如同@fig:exto-classes中对$p = 3$的情形。类$k = 0$对应$\mathbb{Z}/p \oplus \mathbb{Z}/p$。其余$p - 1$个类都对应群$\mathbb{Z}/p^2$，它们由映射$i$和$p$区分。这就是@prop:exsq-zp-extensions。
:::

::: figure fig:exto-classes {fig=a10-exto-classes width=0.95}
$\mathbb{Z}/3$被$\mathbb{Z}/3$扩张的三个类。每一列是$B$的一个陪集，箭头表示加上$1$的提升$e$。走三步后回到$B$中的$3e = ku$处。类$k = 1$和类$k = 2$对应相同的群$\mathbb{Z}/9$。
:::

## 推出和拉回

同态 $b\colon B \to B'$ 将 $\xi$ 映射为以 $E'' = (B' \oplus E)/\{(bx, -ix) : x \in B\}$ 为连接的推出对象 $b_\ast\xi$。同态 $a\colon A' \to A$ 将其映射为以 $E' = \{(e, y) \in E \oplus A' : pe = ay\}$ 为连接的拉回对象 $a^\ast\xi$。两者都是 $A$ 对 $B'$ 的扩张，也是 $A'$ 对 $B$ 的扩张。它们分别带有映射 $\xi \to b_\ast\xi$ 和 $a^\ast\xi \to \xi$，如 @fig:exto-extension 所示。

::: figure fig:exto-extension {fig=a10-exto-extension width=0.95}
中间行：扩张 $\xi$。上行：沿 $a$ 的拉回。下行：沿 $b$ 的推出。彩色的方块是拉回方块和推出方块。
:::

::: proposition prop:exto-morphism (扩张的态射)
设$(b, e, a)$是从扩张$\xi$（$A$被$B$扩张）到扩张$\xi'$（$A'$被$B'$扩张）的态射。则$b_\ast c(\xi) = a^\ast c(\xi')$属于$\operatorname{Ext}^1(A, B')$。特别地，$c(b_\ast\xi) = b_\ast c(\xi)$，且对$a\colon A' \to A$有$c(a^\ast\xi) = a^\ast c(\xi)$。
:::

::: proof
扩张的态射给出$\operatorname{Hom}(A, -)$的长正合序列之间的态射。因此对$\delta'\colon \operatorname{Hom}(A, A') \to \operatorname{Ext}^1(A, B')$有$b_\ast\delta(1_A) = \delta'(a)$。与$a$的复合是自然变换$\operatorname{Hom}(A', -) \to \operatorname{Hom}(A, -)$，连接态射与其可交换。所以$\delta'(a) = \delta'(a^\ast 1_{A'}) = a^\ast c(\xi')$。最后两条结论分别是$a = 1$和$b = 1$的情形。
:::

::: lean prop:exto-morphism
:::

在@sec:exto-opening中，扩展$E$是沿$g$对$0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$的拉回。

## 两个扩张的和

$\operatorname{Ext}^1(A, B)$是一个群，因此我们可以把扩张相加。巴尔在 Ext 函子出现之前就已经这样做了。

::: definition def:exto-baer-sum (巴尔和) {lean="none: Mathlib has no the Baer sum of extensions"}
设$\xi$和$\xi'$是$A$被$B$扩张的扩张，中间项分别为$E$和$E'$。**巴尔和**$\xi + \xi'$是这样一个扩张，其中间项为
$$ E'' = \{(e, e') \in E \oplus E' : pe = p'e'\} \,/\, \{(ix, -i'x) : x \in B\} , $$ {#eq:exto-baer}
其中连接映射为$B \to E''$（$x \mapsto [ix, 0]$）、$E'' \to A$（$[e, e'] \mapsto pe$）。
:::

::: theorem thm:exto-baer-sum (巴尔和) {lean="none: the statement uses the Baer sum of extensions, which Mathlib does not have"}
$\xi + \xi'$是$A$被$B$扩张的扩张，且$c(\xi + \xi') = c(\xi) + c(\xi')$。因此扩张类构成一个阿贝尔群，它与$\operatorname{Ext}^1(A, B)$同构。分裂扩张是这个群的零元，$(E, i, p)$的逆元是$(E, -i, p)$。
:::

::: proof
设$i''$和$p''$是@eq:exto-baer的两个映射。若$[ix, 0] = 0$，则$(ix, 0) = (iy, -i'y)$，因此$y = 0$和$x = 0$。映射$p''$是满射，因为$p$和$p'$都是满射。若$pe = 0 = p'e'$，则$e = ix$和$e' = i'x'$，且$[ix, i'x'] = [i(x + x'), 0]$。所以$\xi + \xi'$是一个扩张。

取$\varepsilon$的提升$\lambda$、$\lambda'$，其中$h$和$h'$如@lem:exto-class所示。则$\lambda''x = [\lambda x, \lambda'x]$是$\varepsilon$到$E''$的提升，且
$$ \lambda''d_1y = [ihy,\ i'h'y] = i''(hy + h'y) . $$
所以 $h'' = h + h'$，各类相加。$(E, -i, p)$类是 $-c(\xi)$，因为 $-h$代替了 $h$。其余部分由 @thm:exto-extensions得出。
:::

@fig:exto-baer展示了一个和。一般地，在@eq:exto-ek中，$E_k$与$E_{k'}$的巴尔和是$E_{k + k'}$：我们有$m(e, e') = (ku, k'u') \sim ((k + k')u, 0)$。

::: figure fig:exto-baer {fig=a10-exto-baer width=0.95}
兰兰与本分别构造了由$\mathbb{Z}/3$对$\mathbb{Z}/3$的两个类为$k = 1$的扩张。在相同$A$元素上的$(e, e')$对形成三个块。商将同色直线上的配对关联起来。经过三次$(e, e')$步骤得到$(u, u) \sim (2u, 0)$，因此该和的类为$k = 2$。
:::

::: algorithm alg:exto-baer (有限循环群的扩张的巴尔和)
输入：$m, n \geq 1$，以及两个$\mathbb{Z}/m$被$\mathbb{Z}/n$扩张的扩张，每个扩张由其$k$在@eq:exto-ek中给出。输出：巴尔和的$k$，它由群$E''$求得。

1. 把$E_k$的元素写成$ye + xu$，其中$0 \leq y < m$且$0 \leq x < n$。在求和时，若$y \geq m$，则从$y$中减去$m$，并把$k$加到$x$上。
2. 列出具有相同$y$的$(e_1, e_2)$组合，并在每个@eq:exto-baer类中选择含有$x_2 = 0$的组合。
3. 将配对$(e, e)$自身相加$m$次，并在$B$的像中读出结果。
:::

```go file=examples/A10/exto/baer.go region=baer
// Add returns the sum of two elements of E, with the carry M e = K u.
func (e Extension) Add(a, b [2]int) [2]int {
    y, x := a[0]+b[0], a[1]+b[1]
    if y >= e.M {
        y, x = y-e.M, x+e.K
    }
    return [2]int{y, x % e.N}
}

// BaerSum returns the K of the Baer sum of e and f, which have the same M
// and the same N. A pair (a, b) with a[0] = b[0] is an element of the sum.
func BaerSum(e, f Extension) int {
    var a, b [2]int
    for range e.M {
        a, b = e.Add(a, [2]int{1, 0}), f.Add(b, [2]int{1, 0})
        a, b[1] = e.Add(a, [2]int{0, b[1]}), 0 // (a, b + x u) ~ (a + x u, b)
    }
    return a[1]
}
```

::: check chk:exto-extensions
1. $\mathbb{Z}/6$被$\mathbb{Z}/4$扩张的扩张有多少类，哪些群会出现？
2. $\operatorname{Ext}^1(\mathbb{Z}/4, \mathbb{Z}) = \mathbb{Z}/4$中哪个类属于$E$被@sec:exto-opening扩张的扩张，至多差一个符号？
3. 设$B$是一个可除群。@thm:exto-extensions对$E$说了什么？
:::
