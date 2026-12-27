---
title: 机器生成的图像，以及Zariski主定理
---

## 消元法的一步

域$k$上有限型的仿射概形态射是投影。设$X = \operatorname{Spec} k[x_1, \dots, x_n]/I_0$，设$f : X \to \mathbb{A}^m_k$由多项式$f_1, \dots, f_m$给出。设$I \subseteq k[x, y] = k[x_1, \dots, x_n, y_1, \dots, y_m]$由$I_0$和所有$y_i - f_i$生成。那么$k[x, y]/I \cong k[x]/I_0$，而$f$成为投影$\pi : V(I) \to \operatorname{Spec} k[y]$。因此，对$k[x, y]$的理想$I$，我们想求$\pi(V(I))$。

消元法求出像的闭包，但无法判断闭包中哪些点确实被取到。Gröbner基的首项系数能提供更多信息。对于含某些$x_i$的多项式$g \in k[x, y]$，设$c_g \in k[y]$为$x$中最高次单项式的系数。

::: proposition prop:mph-image-step (首项系数与函数的像) {lean="none: the proof is long and is left to a later pass"}
设$I \ne (1)$是$k[x, y]$的理想，设$G$是它在字典序$x_1 > \dots > x_n > y_1 > \dots > y_m$下的约化Gröbner基。设$G' = G \cap k[y]$，设$J = (G') \subseteq k[y]$，设$h$为所有$c_g$（其中$g \in G \setminus G'$）的乘积。则
$$ V(J) \cap D(h) \subseteq \pi(V(I)) \subseteq V(J) . $$ {#eq:mph-image-step}
没有$c_g$属于$I$。
:::

::: proof
由@thm:grob-elimination、$J = I \cap k[y]$，以及$G'$是$J$的格罗布纳基。这给出了第二个包含关系。设$A = k[y]/J$和$B = k[x, y]/I$。设$M$为$x$中不被任何$g \in G \setminus G'$的最大的$x$-单项式整除的单项式的集合。这些单项式均不包含$1$，因此$1 \in M$。我们证明$B_h$是自由的$A_h$-模，其基为$M$。对每个点$P \in V(J) \cap D(h)$，都有$B \otimes_{k[y]} \kappa(P) \ne 0$，这就是第一个包含关系。

*$M$生成。* 在$B_h$中，每个$c_g$都是单位。于是$g = 0$把它的最大$x$-单项式写成若干更小单项式的组合。字典序是良序，所以这一过程会终止。

*$M$线性无关。* 在$A_h$上的一个关系中乘以$h$的幂，得到$F = \sum_\alpha c_\alpha x^\alpha \in I$，其中$c_\alpha \in k[y]$且$x^\alpha \in M$。把每个$c_\alpha$替换为它除以$G'$的余式，这使$F$改变$I$中的一个元素。若$F \ne 0$，则其首项为$y^\beta x^\alpha$，其中$y^\beta$是$c_\alpha$的首项，且该首项能被某个$g \in G$的首项整除。对$g \in G'$，这与$c_\alpha$是余式矛盾。对$g \notin G'$，这与$x^\alpha \in M$矛盾。所以$F = 0$，所有$c_\alpha$都属于$J$。

*最后一个论断。* 基是约化的，所以$g$的每一项都不被其他元素的首项整除。因此$c_g$除以$G'$的余式就是它本身。它不为$0$，所以$c_g \notin J$。
:::

在$D(h)$上答案已知。在其补集上，某个$c_g$不为零，就把它加入理想。这就是对显式集合作@thm:mph-chevalley式的归纳。

::: algorithm alg:mph-image (仿射映射的像)
*输入：* $k[x, y]$的理想$I$的一组生成元。*输出：* 局部闭集，其并集为$\pi(V(I))$。

1. 计算$I$的约化格罗布纳基$G$。若$G = \{1\}$，则返回空值。
2. 按@prop:mph-image-step求出$G'$和$c_g$。输出$G'$不为零且所有$c_g$都不为零的点集。
3. 对每个非常数的$c_g$，对$I + (c_g)$应用该算法，并输出它返回的结果。
:::

*为什么正确。* 设$P \in \pi(V(I))$。若没有$c_g$在$P$处为零，则$P$属于第2步中的集合。否则，它属于某个$g$对应的集合$V(I + (c_g))$。算法会终止：若不终止，取一个使算法不终止的理想为极大者。第3步得到的理想都严格更大，所以对它们算法会终止，矛盾。

```go file=examples/G13/images/images.go region=image
// Image returns pieces with the union f(V(fs)), where f is the projection to the coordinates after the first n.
func Image(n int, fs []groebner.Poly) []Piece {
    g := groebner.Order(groebner.Lex).Reduced(fs)
    var p Piece
    for _, f := range g {
        c := leading(n, f)
        switch {
        case constant(f[0].E): // the ideal is (1)
            return nil
        case constant(f[0].E[:n]): // f has no x
            p.Closed = append(p.Closed, f)
        case !constant(c[0].E):
            p.Open = append(p.Open, c)
        }
    }
    out := []Piece{p}
    for _, c := range p.Open {
        out = append(out, Image(n, append(slices.Clone(g), c))...)
    }
    return out
}
```

对于$(x, y) \mapsto (x, xy)$，理想为$(u - x, v - xy)$。其Gröbner基为$\{x - u,\ yu - v\}$，首项系数分别为$1$和$u$。所以第一步得到$D(u)$。第二次调用用的基是$\{x, u, v\}$，得到$V(u, v)$。这就是@eq:mph-opening-image。

该程序计算超过 $\mathbb{Q}$，对于 $\mathbb{F}_p$，我们将各部分模 $p$化简。这在所有但有限多个 $p$上成立，因为有限多个格罗布纳基在几乎所有的 $p$上化简为格罗布纳基。对于 @sec:mph-opening和 @exr:mph-count-images中的素数，配对数量的统计也证实了这一点。

## 机器计数

闭点个数$N_d$可由有限域上取值的点数推出。

::: algorithm alg:mph-closed-points (每种次数的闭点)
*输入：* 数$|X(\mathbb{F}_{q^i})|$（其中$i = 1, \dots, n$）。*输出：* $N_1, \dots, N_n$。

1. 对$i = 1, \dots, n$，从$|X(\mathbb{F}_{q^i})|$中减去所有满足$d \mid i$且$d < i$的$d\,N_d$，再除以$i$。结果为$N_i$。
:::

这是@eq:mph-count，解出$N_i$。对$\mathbb{F}_2$上的直线，程序把结果与所有不可约多项式的列表比较，两者都给出$2, 1, 2, 3, 6$。对$\mathbb{F}_7$上的圆，程序遍历元素个数分别为$7$、$49$和$343$的域上的所有点对。它找到的解数分别为$8$、$48$和$344$，于是$N_1, N_2, N_3 = 8, 20, 112$。

## 拟有限态射在有限态射中是开集

双曲线在直线上是准有限的，但不是有限的。然而，它是直线上的一个有限态射的一个开部分，即恒等映射。是否每个准有限态射都是这样？答案是扎里斯基定理的一个一般形式。该定理要求$f$是*分离的*。第六章会定义这个词。它排除了诸如有两个原点的直线这样的方案。

::: theorem thm:mph-zariski (扎里斯基主定理) {lean="none: Mathlib has Zariski's main theorem in a local form, but not the factorization into an open immersion and a finite morphism"}
设$Y$为诺特方案，$f : X \to Y$为分离的准有限态射。则存在一个开嵌入$j : X \to \overline{X}$和一个有限态射$g : \overline{X} \to Y$，使得$f = g \circ j$成立。
:::

本章不证明**扎里斯基主定理**。它见于[@grothendieck1966, 定理8.12.6]。所以，一个分离的准有限态射离有限态射的距离，就像开集离整个空间的距离一样近。@exr:mph-bijective以及上一节的正规化是有限的例子。

::: check chk:mph-computing
1. 对双曲线$I = (xu - 1)$到$k[x, u]$的包含，手动应用@alg:mph-image。
2. @alg:mph-image为$(x, y) \mapsto (x, x^2y)$找出的第一个集合是什么？
3. 设$X$是去掉点$1$的直线，带有到@ex:mph-cusp-node中节点的态射，其中$2 \ne 0$在$k$中。证明它是双射。求$\overline{X}$中的@thm:mph-zariski。
4. 用@alg:mph-closed-points求$\mathbb{F}_2$上平面的$N_4$。
:::
