---
title: 精确 couples
---

## 用一个三角代替许多序列

设$C$是一个模范畴中的复形，带有一列子复形$F^pC \supseteq F^{p+1}C$，其中$p \in \mathbb{Z}$。对每个$p$，都有关于$0 \to F^{p+1}C \to F^pC \to F^pC/F^{p+1}C \to 0$的长正合序列。每个子复形的群在这类序列中各出现两次。令
$$ D^{p,q} = H^{p+q}(F^pC) , \qquad E^{p,q} = H^{p+q}(F^pC/F^{p+1}C) . $$ {#eq:spsq-filtered-couple}
于是所有序列都装进一个双分次模的三角中。

::: definition def:spsq-exact-couple (正合对) {lean="none: Mathlib has no exact couples"}
一个**正合对**由两个模$D$和$E$以及三个同态组成，
$$ D \xrightarrow{\ i\ } D \xrightarrow{\ j\ } E \xrightarrow{\ k\ } D \xrightarrow{\ i\ } D $$ {#eq:spsq-couple}
使得$\operatorname{im} i = \ker j$、$\operatorname{im} j = \ker k$和$\operatorname{im} k = \ker i$。它的微分是$d = jk\colon E \to E$。
:::

因为$kj = 0$，所以$dd = j(kj)k = 0$。对于@eq:spsq-filtered-couple，$i$由包含映射诱导，$j$由投影诱导，$k$是连接同态。一个同态的*双次数*就是它改变$(p, q)$的那个数对。这里，$(-1, 1)$的双次数是$i$，$(0, 0)$的双次数是$j$，$(1, 0)$的双次数是$k$。所以$d$的双次数是$(1, 0)$，这正是$d_1$应有的。

::: theorem thm:spsq-derived-couple (导出的力偶) {lean="none: the statement uses exact couples, which Mathlib does not have"}
设$(D, E, i, j, k)$是一个正合对。令$D' = iD$，并设$E' = \ker d/\operatorname{im} d$。那么
$$ i'(y) = i(y), \qquad j'(ix) = [jx], \qquad k'[e] = ke $$ {#eq:spsq-derived}
都是良定义的同态，并且$(D', E', i', j', k')$仍是一个正合对。
:::

::: proof
*映射$j'$。* 因为$d(jx) = jkjx = 0$，元素$jx$有类。如果$ix = ix'$，那么$x - x' \in \ker i = \operatorname{im} k$。所以$jx - jx' \in jkE = \operatorname{im} d$，两个类相等。

*映射$k'$。* 如果$de = 0$，那么$ke \in \ker j = iD = D'$。如果$e = de'$，那么$ke = kjke' = 0$。

*在第一个$D'$处正合。* $\ker i'$的元素是$iD \cap \ker i = \ker j \cap \operatorname{im} k$的元素。所以它可以写成$ke$与$jke = 0$之和，而这些正是元素$k'[e]$。

*在第二个$D'$处正合。* $j'(ix) = 0$当且仅当存在某个$e \in E$使$jx = jke$成立。这意味着$x \in \operatorname{im} k + \ker j = \ker i + iD$。这与$ix \in i(iD) = i'D'$相同。

*在$E'$处正合。* 有$k'j'(ix) = kjx = 0$。如果$k'[e] = ke = 0$，那么对某个$x$有$e = jx$，并且$[e] = j'(ix)$。
:::

*导出正合对*在$E'$上有微分$d' = j'k'$，我们可以再导出它。因此，一个正合对$(D, E)$给出对所有$r \geq 1$的正合对序列$(D_r, E_r)$，其中$D_1 = D$且$E_1 = E$，而$(E_r, d_r)$的上同调是$E_{r+1}$。这就是一个从$a = 1$开始的谱序列。@fig:spsq-couple展示了这一步。

::: figure fig:spsq-couple {fig=a10-spsq-couple width=0.95}
一个正合对及其导出正合对。新的$D$是$i$的像，新的$E$是$d = jk$的上同调。$j'$先沿$i$返回，再沿$j$前进。
:::

用双次数时，$j'$从$ix$的位置回到$x$的位置。因此，$j'$的双次数为$j$加上$(1, -1)$，而$i'$和$k'$的双次数分别为$i$和$k$。经过$r - 1$步后，$j_r$的双次数变为$(r - 1, 1 - r)$，且$d_r = j_rk_r$的双次数为$(r, 1 - r)$。这就是规则@eq:spsq-bidegree。本节中的所有内容在阿贝尔范畴中成立，其中第一章的覆盖物代替了元素。

## 一步中的各页

::: proposition prop:spsq-explicit (显式写出各页) {lean="none: the statement uses exact couples, which Mathlib does not have"}
设$i^{r-1}$为$(r-1)$重复合的$i$。第$r$对是$D_r = i^{r-1}D$和
$$ E_r = k^{-1}(i^{r-1}D) \,/\, j(\ker i^{r-1}) . $$ {#eq:spsq-explicit}
微分$d_r[e]$这样求得：写出$ke = i^{r-1}x$，再取$[jx]$。
:::

习题@exr:spsq-one-step要求给出证明。规则解释@eq:spsq-corrected中的修正。对一个滤过复形，设$e$是满足$c \in F^pC$的元素$dc \in F^{p+1}C$的类。那么$ke$是$dc$在$H(F^{p+1}C)$中的类。它属于$i^{r-1}$的像，当且仅当存在$b \in F^{p+1}C$满足$d(c - b) \in F^{p+r}C$。这时$d_r[e]$是$d(c - b)$的类。所以，一个元素能活到第$r$页，是因为来自更后面层的修正使它的微分能下降$r$层。

::: example ex:spsq-bockstein (一个四阶群的博克斯坦正合对)
设$C$是一个无挠阿贝尔群组成的复形，$\ell$是一个素数。对@eq:lexh-n在$n = \ell$时给出一个正合对，其中取值$D = \bigoplus_n H^n(C)$和$E = \bigoplus_n H^n(C/\ell C)$。这里$i$是乘以$\ell$的映射，$j$是约化映射，$k$是连接同态。这里只有一个分次，且每个$d_r$都把它升高$1$。微分$d_1$是@prop:lexh-bockstein的博克斯坦同态。

取$\ell = 2$，并像@ex:lexh-four中那样，设$C$在$0$次和$1$次两个次数处为$\mathbb{Z} \xrightarrow{4} \mathbb{Z}$。那么$D = \mathbb{Z}/4$在次数$1$处，$E$在次数$0$处有一个生成元$e$，在次数$1$处有一个生成元$f$。有$j(1) = f$和$kf = 0$。因为$4 = 2 \cdot 2$，也有$ke = 2$。

*第 1 页。* $d_1e = j(2) = 2f = 0$。所以$E_2 = E$，并且$D_2 = 2D = \{0, 2\}$。

*第 2 页。* $ke = 2 = i(1)$，所以$d_2e = [j(1)] = f$。微分$d_2$是同构，并且$E_3 = 0$。

所以博克斯坦同态看不到群$\mathbb{Z}/4$，但第二页能看到。如果所有$H^n(C)$都是有限生成的，那么这些页能找出所有阶为$\ell$的幂的挠元（@exr:spsq-bockstein-torsion）。
:::

## 域上的复形

在域上可以多说一些。设$C$是一个总维数有限的向量空间复形，带有子复形$C = F^sC \supseteq F^{s+1}C \supseteq \cdots \supseteq F^tC = 0$。非零元素$c \neq 0$的*层*是使$c \in F^pC$成立的最大$p$。如果取$C$的一组基，使每个$F^pC$都由落在其中的基元素张成，并且每个基元素都落在某个$C^n$中，就称这组基为*适配的*。

::: proposition prop:spsq-adapted (域上的滤过复形) {lean="none: the statement uses the spectral sequence of a filtered complex in an abelian category, which Mathlib does not have"}
复形$C$有一组适配基，使得$d$把基中每个元素送到$0$或送到基中另一个元素，并且把不同的、不送到$0$的元素送到不同的元素。对$r \geq 1$，$E_r^{p,q}$的维数等于层$p$中次数$p + q$处的基元素个数，但要除去作为某个配对$x \mapsto y$中后一项的基元素，这些配对中两项所在的层之差小于$r$。
:::

::: proof
选择一个适配的基底$v_1, \dots, v_m$，使各层不增加。一个元素的*末项*是它里面出现的、指标$t$最大的那个$v_t$。按此顺序遍历基底。对$v_i$，从$x_i = v_i$开始。只要对某个$h < i$有$dx_i \neq 0$与$dx_h$的末项相同，就从$x_i$中减去$x_h$的适当倍数，使该项抵消。每次操作后，$dx_i$的末项都移到更小的指标，所以过程会结束。此时$x_i$等于$v_i$加上若干前面元素的组合，而这些元素位于同一层或更后面的层。所以$x_1, \dots, x_m$是适配的。

设$S$为满足$dx_i \neq 0$的那些$i$构成的集合，并设$v_{\lambda(i)}$为$dx_i$的末项。对$i \in S$而言，各数$\lambda(i)$互不相同。所以对所有$i \in S$，我们可以把$x_{\lambda(i)}$换成$dx_i$，且基仍保持适配。$d$的像以所有满足$i \in S$的$dx_i$为基。它也由那些未被替换的、对应$h \in S$的$dx_h$张成，因为$d(dx_i) = 0$。所以$S$中没有任何东西被替换，新基具有第一个性质。

由此，$C$是一个过滤复形的直和，每个直和因子的基含一个或两个基元，而耦合及其导出耦合保持直和。一个元素$x$满足$dx = 0$，则有$k = 0$，因此它在所有页上一直保留。对于一对$dx = y$，其两层为$p$和$p + r$，群$H(F^sC)$由对$p < s \leq p + r$中的$y$的类张成，而对其他$s$，它是$0$。若$r = 0$，则$E_1 = 0$。若$r \geq 1$，则$k[x] = [y] = i^{r-1}[y]$，其中最后一个$[y]$位于$H(F^{p+r}C)$中。由@prop:spsq-explicit知，$d_1, \dots, d_{r-1}$是$0$，且$d_r$把$x$的类映到$y$的类。
:::

::: algorithm alg:spsq-pages (有限域上的滤过复形的页)
输入：一个定义在$\mathbb{F}_\ell$上的复形，配有适配的基底$v_1, \dots, v_m$，使各层不增加，以及每个$dv_i$的系数。输出：证明中出现的数对$(i, t)$，从而得到所有页的维数。

1. 对于$i = 1, \dots, m$设$w = dv_i$。
2. 只要$w \neq 0$存在，并且有一个末项相同的存储向量，就从$w$中减去它的倍数，使该末项抵消。
3. 若$w \neq 0$，把$w$按其末项的指标$t$存储，并记下数对$(i, t)$。该数对由$d_r$消去，其中$r$是$v_t$的层减去$v_i$的层。
:::

```go file=examples/A10/spsq/pages.go region=reduce
for i, w := range c.D {
    w = slices.Clone(w)
    t := last(w)
    for t >= 0 && stored[t] != nil {
        subtract(w, stored[t], w[t], c.P)
        t = last(w)
    }
    if t >= 0 {
        stored[t] = normalize(w, c.P)
        pairs = append(pairs, Pair{i, t})
    }
}
```

消去是普通的消去，行与列有固定顺序。所以一次消去就包含所有页。这是域的特殊之处。对于有限阿贝尔群，文件`couple.go`逐步导出一个精确对，如@thm:spsq-derived-couple所示。测试在$500$个随机过滤复形上运行这两个程序，结果所有页的所有列的维数都一致。

::: check chk:spsq-couples
1. 求一个满足$E = 0$的对的导出对。此时$i$是什么？
2. 在@ex:spsq-bockstein中，把$4$换成$8$。哪个微分不等于$0$？
3. 用@alg:spsq-pages手算复形@eq:spsq-opening。你用的是基的什么顺序？你找到哪些数对？
:::
