---
title: 一个用有限图给出的判别准则
---

本节用一个有限的计算证明一个无限群具有性质 (T)：所用的图以生成元为顶点，考察它的特征值。

## 链环图

设$G$是一个群，$S$是有限对称生成集，且$1 \notin S$。*链环图*$L(S)$的顶点集为$S$；若$s^{-1}t \in S$，就在$s$与$t$之间连一条边。由于$S$对称，这一定义与$s$、$t$的顺序无关。有一条边意味着$1$、$s$、$t$是凯莱图中一个三角形的三个顶点。设$n(s)$为顶点$s$处的边数。平均算子是
$$ (Af)(s) = \frac{1}{n(s)} \sum_{t \,\text{next to}\, s} f(t) \qquad (f \colon S \to \mathbb{C}) . $$
使用加权内积$\langle f, h \rangle_n = \sum_s n(s) f(s)\overline{h(s)}$，我们有
$$ \langle (1 - A)f, f \rangle_n = \sum_s n(s)|f(s)|^2 - \sum_{(s,t)} f(t)\overline{f(s)} = \sum_{\{s, t\}} |f(s) - f(t)|^2 , $$ {#eq:kazh-link-energy}
其中$(s, t)$遍历有序的相邻点对，$\{s, t\}$遍历边。因此$1 - A$对此内积是自伴的，其特征值均$\geq 0$。若$L(S)$连通，则特征值$0$只对应常值函数。此时令$\lambda_1$为最小的正特征值。

::: theorem thm:kazh-zuk (一个谱判别准则)
设$S$是生成$G$的有限对称集，且$1 \notin S$。假设$L(S)$至少有一条边且连通，并且$\lambda_1 > \frac12$。则$G$具有性质 (T)，且$(S, \varepsilon)$是它的 Kazhdan 对。
$$ \varepsilon = \sqrt{2\Big( 2 - \frac{1}{\lambda_1} \Big)} . $$ {#eq:kazh-zuk-constant}
:::

这是**Żuk 准则**。该文@zuk2003中的常数是$\frac{2}{\sqrt3}(2 - \frac{1}{\lambda_1})$，这个数更小。形如@eq:kazh-zuk-constant的形式见@bekka2008中的定理 5.6.1。证明需要一个引理，第 8.8 节还会再用到它。

::: lemma lem:kazh-gap (从不等式到间隙)
设$T$是$\mathcal{H}$上的有界自伴算子，对所有$v$都有$\langle Tv, v \rangle \geq 0$，并设$c > 0$。若对所有$v$都有$\|Tv\|^2 \geq c\,\langle Tv, v \rangle$，则
$$ \langle Tv, v \rangle \geq c\,\|v\|^2 \qquad \text{for all } v \perp \ker T . $$
:::

::: proof
设$R$是$T$的正平方根（@prop:gelf-square-root）。则$\|Rv\|^2 = \langle Tv, v \rangle$，所以$\ker R = \ker T$。对向量$v = Ru$，有
$$ \langle Tv, v \rangle = \langle TRu, Ru \rangle = \langle Tu, R^2u \rangle = \|Tu\|^2 \geq c\,\langle Tu, u \rangle = c\,\|Ru\|^2 = c\,\|v\|^2 . $$
向量$Ru$在$\ker R$的补集中稠密（@prop:sptr-kernel-range），并且两边关于$v$都连续。
:::

::: proof
（@thm:kazh-zuk的证明）设$\pi$是$G$在$\mathcal{H}$上的酉表示。设$N = \sum_s n(s)$。

*第一步：取值于$\mathcal{H}$的函数。* 对$f \colon S \to \mathcal{H}$，设$m = \frac1N \sum_s n(s)f(s)$为加权平均。则
$$ \sum_{\{s,t\}} \|f(s) - f(t)\|^2 \geq \lambda_1 \sum_s n(s)\|f(s) - m\|^2 = \lambda_1 \Big( \sum_s n(s)\|f(s)\|^2 - N\|m\|^2 \Big) . $$ {#eq:kazh-poincare}
对取值于$\mathbb{C}$的函数，这由@eq:kazh-link-energy成立，因为$f - m$与常函数正交，并且有$1 - A \geq \lambda_1$。一般情形下，取$f$所取值张成的有限维空间的一组标准正交基，再对各坐标的不等式求和。

*第二步：一个向量的轨道。* 设$v \in \mathcal{H}$，令$f(s) = \pi(s)v$。平均是算子$M = \frac1N \sum_s n(s)\pi(s)$作用于 v 得到的$m = Mv$。对$u \in S$，我们数满足$s^{-1}t = u$的相邻有序对$(s, t)$。它们属于满足$su \in S$的$s \in S$。令$r = s^{-1}$。这些正是$r \in S$中满足$u^{-1}r \in S$的那些元素，即$u$的邻点。因此共有$n(u)$对。映射$r \mapsto u^{-1}r$把$u$的邻点映到$u^{-1}$的邻点，所以$n(u^{-1}) = n(u)$，并且$M$是自伴的。对每个这样的对，都有$\|\pi(s)v - \pi(t)v\| = \|v - \pi(u)v\|$。每条边对应两个有序对，因此
$$ \sum_{\{s,t\}} \|\pi(s)v - \pi(t)v\|^2 = \frac12 \sum_{u \in S} n(u)\|v - \pi(u)v\|^2 = N\big( \|v\|^2 - \langle Mv, v \rangle \big) . $$ {#eq:kazh-zuk-count}
算子$T = 1 - M$是自伴的，且由@eq:kazh-zuk-count有$\langle Tv, v \rangle \geq 0$。又有$\|v\|^2 - \|Mv\|^2 = 2\langle Tv, v \rangle - \|Tv\|^2$。把这些代入@eq:kazh-poincare，再除以$N$：
$$ \langle Tv, v \rangle \geq \lambda_1 \big( 2\langle Tv, v \rangle - \|Tv\|^2 \big) , \qquad \text{so} \qquad \|Tv\|^2 \geq c\,\langle Tv, v \rangle \quad \text{with } c = 2 - \frac{1}{\lambda_1} . $$

*第三步：这个对。* 这里$c > 0$，因为$\lambda_1 > \frac12$。由@eq:kazh-zuk-count，
$$ \langle Tv, v \rangle = \frac{1}{2N} \sum_{s \in S} n(s)\|\pi(s)v - v\|^2 \leq \frac12 \max_{s \in S} \|\pi(s)v - v\|^2 . $$
所有$n(s)$都为正，且$S$生成$G$，所以$\ker T$是不变向量的空间。若它是$0$，则可由@lem:kazh-gap得到对所有$v$都有$\langle Tv, v \rangle \geq c\|v\|^2$。因此，存在某个$s \in S$，它移动$v$至少$\sqrt{2c}\,\|v\|$。
:::

::: example ex:kazh-zuk-first (对常数的两种检验)
*有限群。* 设$G$有$m \geq 3$个元素，并设$S = G \setminus \{ 1 \}$。则$L(S)$是以$m - 1$个顶点构成的完全图，且$\lambda_1 = \frac{m - 1}{m - 2}$。我们得到$\varepsilon^2 = 2\big( 2 - \frac{m-2}{m-1} \big) = \frac{2m}{m - 1}$。这是@prop:kazh-finite的最佳可能值。因此在所有图上，不能给出只用$\lambda_1$表示的更好的公式。

*整数。* 设$G = \mathbb{Z}$且$S = \{ -2, -1, 1, 2 \}$。链环图是路径$-2, -1, 1, 2$，其$\lambda_1$恰好为$\frac12$。该群不具有性质 (T)。因此条件$\lambda_1 > \frac12$不能换成$\lambda_1 \geq \frac12$（@bekka2008，注 5.6.2）。
:::

## 长度为三的关系

从一个群的表示（生成元与关系）中，我们无法马上看出生成元的哪些乘积仍是生成元，也看不出两个生成元在群中是否相等。所以我们用形式字母，根据这些关系来定义一个图。

设$X$是有限集，$R$是字母表$X \sqcup X^{-1}$中长度为$3$的字$xyz$构成的有限列表。假设它们是循环约化的：在循环顺序$x, y, z, x$中，相邻的两个字母都不是互为逆元。设$L(X, R)$是以$X \sqcup X^{-1}$为$2|X|$个顶点的图，列表中每个字$xyz$对应三条边：
$$ \{ x^{-1}, y \} , \qquad \{ y^{-1}, z \} , \qquad \{ z^{-1}, x \} . $$
两个顶点之间可以有若干条边，对邻居的求和会将每条边计算一次。

::: corollary cor:kazh-triangular (长度为三的关系给出的群表示)
设$G = \langle X \mid R \rangle$，其中$X$和$R$同上。若$L(X, R)$连通，且其$\lambda_1$大于$\frac12$，则$(X, \varepsilon)$是$G$的 Kazhdan 对，其中常数$\varepsilon$由@eq:kazh-zuk-constant给出。
:::

::: proof
设$n(a)$为顶点$a$处的边数。关系某处出现的字母$a$，在$a$处产生一条边，连接到它前面那个字母的逆，并在$a^{-1}$处产生一条边，连接到它后面那个字母。因此$n(a)$和$n(a^{-1})$都统计了字母$a$和$a^{-1}$在列表中出现的次数。设$\pi$是$G$的酉表示。令$f(a) = \pi(a)v$，$M = \frac1N \sum_a n(a)\pi(a)$，其中$N = \sum_a n(a)$。关系$xyz$中$x^{-1}$与$y$之间的边给出
$$ \|\pi(x^{-1})v - \pi(y)v\| = \|v - \pi(xy)v\| = \|v - \pi(z^{-1})v\| = \|\pi(z)v - v\| . $$
同样，另外两条边分别给出字母$x$和$y$。因此所有边上的和等于$\|\pi(a)v - v\|^2$在字母所有出现位置上的和，而这正是$\frac12\sum_a n(a)\|\pi(a)v - v\|^2$，其中$a$取遍$X \sqcup X^{-1}$。这就是@eq:kazh-zuk-count。证明@thm:kazh-zuk的其他步骤不变。
:::

## 一个有七个生成元的群

::: example ex:kazh-seven (有七个点的平面)
设$G$的生成元为$x_0, \dots, x_6$，并有七个关系$x_ix_{i+1}x_{i+3} = 1$，索引模$7$。关系编号$i$给出边的信息。
$$ \{ x_i^{-1}, x_{i+1} \} , \qquad \{ x_{i+1}^{-1}, x_{i+3} \} , \qquad \{ x_{i+3}^{-1}, x_i \} . $$
所以$x_j^{-1}$分别连接到$x_{j+1}$、$x_{j+2}$和$x_{j+4}$，各一次（@fig:kazh-heawood）。把$x_0, \dots, x_6$称为点，把$x_j^{-1}$的三个邻点称为一条线。两个数$1, 2, 4$之差模$7$等于$1, \dots, 6$，每种情况各出现一次。因此，任意两条线都有且仅有一个公共点，任意两点共线：这是七个点的射影平面。

设$B$是$7 \times 7$矩阵：在一条线上的点处取值为$1$，其余位置为$0$。则$BB^{\mathsf T}$的对角线元素为$3$，其余元素为$1$。它的特征值为$9$（单重）和$2$（六重）。现在$A$是对角块为$B$和$B^{\mathsf T}$的矩阵的$\frac13$。它的特征值是$\frac19BB^{\mathsf T}$的特征值的平方根，取正负号：$\pm 1$和$\pm\frac{\sqrt2}{3}$。这个图是连通的，并且
$$ \lambda_1 = 1 - \frac{\sqrt2}{3} = 0.5286 > \frac12 , \qquad \varepsilon = \sqrt{2\Big( 2 - \frac{1}{\lambda_1} \Big)} = 0.4652 . $$
所以$G$具有性质(T)。根据第九章中的@ex:catz-seven，它是无限的。这是我们遇到的第一个具有该性质的无限群。

@cor:kazh-abelian指出，阿贝尔化是有限的。在$\mathbb{Z}^7$中，这些关系是循环矩阵的各行，该矩阵的行列式为$24$，并且$G/[G, G] \cong (\mathbb{Z}/2)^3 \times \mathbb{Z}/3$。
:::

::: figure fig:kazh-heawood {fig=g17-kazh-heawood width=0.8}
七个生成元的关联图：七个点$x_j$（实心），七条线$x_j^{-1}$（圆圈），每个顶点有三条边。三条粗边来自关系$x_0x_1x_3 = 1$。
:::

差距很小：$0.5286$对$0.5$，但已足够。数$0.4652$甚至是七个生成元能取到的最大$\varepsilon$[@bekka2008，例5.7.10]。Żuk论文中的公式给出$0.1249$。对于每个有限射影平面，若每条线有$q + 1$个点，则由其点与线构成的图满足$\lambda_1 = 1 - \frac{\sqrt q}{q + 1} > \frac12$（@exr:kazh-plane）。

::: algorithm alg:kazh-link (链图与常数)
输入：生成元的个数$k$和一个关系列表$xyz$，关系中的字母取自$\pm1, \dots, \pm k$。输出：$\lambda_1$；若$\lambda_1 > \frac12$，还输出$\varepsilon$。

1. 对每个关系，在$2k \times 2k$矩阵$W$的$(-x, y)$、$(-y, z)$、$(-z, x)$位置以及转置位置，各加上$1$。
2. 设$n(a)$为矩阵$W$中第$a$行的元素和。若图不连通，则停止。
3. 以$W_{ab}/\sqrt{n(a)n(b)}$为元素的对称矩阵与$A$有相同的特征值。用雅可比旋转计算这些特征值。设$\mu$为其中第二大的。
4. 返回$\lambda_1 = 1 - \mu$；若$\lambda_1 > \frac12$，还返回$\varepsilon = \sqrt{2(2 - 1/\lambda_1)}$。
:::

该程序求出七个生成元对应的$1 - \frac{\sqrt2}{3}$，精确到$10^{-10}$。这是第一步。

```go file=examples/G17/property_t/link.go region=link
// LinkGraph returns the matrix W of the link graph: W[a][b] is the number of
// the edges between a and b.
func LinkGraph(k int, relations []Relation) [][]float64 {
    w := newMatrix(2 * k)
    for _, r := range relations {
        for i := range r {
            a := vertex(-r[i], k)
            b := vertex(r[(i+1)%3], k)
            w[a][b]++
            w[b][a]++
        }
    }
    return w
}
```

该准则不适用于$SL(3, \mathbb{Z})$：若函数在该准则适用的更大一类空间上的每个作用中都成立，则也在更大类空间的每个作用中固定一点，而$SL(3, \mathbb{Z})$并非如此[@bekka2008，注5.6.2]。对这个群，我们改用它的子群。

::: check chk:kazh-zuk
1. 计算$G = \mathbb{Z}$和$S = \{ -1, 1 \}$的$L(S)$。@thm:kazh-zuk的哪条假设不成立？
2. 对于哪个$\lambda_1$，$\varepsilon = 1$成立（见@eq:kazh-zuk-constant）？
3. 找出关系$aab = 1$所给出的字母和边。这个关系对群说明了什么？
:::
