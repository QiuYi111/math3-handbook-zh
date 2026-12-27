---
title: 等化子和余等化子
---

积把对象并列放在一起。下一个构造从两个平行态射$f, g \colon X \to Y$出发，以最好的方式使它们相等。在$X$的左侧，它给出了使$f$和$g$一致的子对象。在$Y$的右侧，它给出一个商对象，迫使$f$和$g$一致。

## 等化子

::: definition def:lim-equalizer (等化子和余等化子)
设$f, g \colon X \to Y$是范畴$\mathcal{C}$中的态射。$f$和$g$的**等化子**是一个态射$e \colon E \to X$，满足$f \circ e = g \circ e$，并具有以下性质：对每个满足$f \circ h = g \circ h$的态射$h \colon T \to X$，恰好存在一个态射$u \colon T \to E$满足$e \circ u = h$。

$f$和$g$的**余等化子**是一个态射$q \colon Y \to Q$，满足$q \circ f = q \circ g$，并具有以下性质：对每个满足$k \circ f = k \circ g$的$k \colon Y \to Z$，恰好存在一个$v \colon Q \to Z$满足$v \circ q = k$。
:::

::: lean def:lim-equalizer
:::

$\mathcal{C}$中的余等化子就是$\mathcal{C}^{\mathrm{op}}$中的等化子。@fig:lim-equalizer为有限集上的一对映射同时画出了这两个性质。

::: figure fig:lim-equalizer {fig=f6-lim-equalizer width=0.95}
左：$e \colon E \to X$是$f, g \colon X \to Y$的等化子。映射$h \colon T \to X$满足$f h = g h$，它可以经过$E$分解，且分解映射（虚线）唯一。右：$q \colon Y \to Q$是同一对映射的余等化子。映射$k \colon Y \to Z$满足$k f = k g$，它可以经过$Q$分解。程序取$f, g \colon \{0, \dots, 5\} \to \{0, \dots, 3\}$，其中$f(x) = x \bmod 4$和$g(x) = 3x \bmod 4$。它求出$E = \{0, 2, 4\}$，并得到$Q$的三个类$\{0\}$、$\{1, 3\}$、$\{2\}$。程序对所有元素个数不超过二的集合$T$和所有元素个数不超过三的集合$Z$检查这两个性质。
:::

等化子总是单态射（@def:cat-mono-epi）。设$e \circ u = e \circ u'$对$u, u' \colon T \to E$成立。$u$和$u'$都是把态射$h = e \circ u$经过$e$的分解，而这样的分解只有一个。所以$u = u'$。同样，余等化子是满态射。

::: example ex:lim-equalizers (三个范畴中的等化子)
1. *集合。* 设 $E = \{x \in X : f(x) = g(x)\}$，设 $e$为包含映射。则 $f \circ e = g \circ e$。若 $f \circ h = g \circ h$，则每个 $h(t)$都在 $E$中。所以 $u(t) = h(t)$是映射 $T \to E$，满足 $e \circ u = h$，且它是唯一的，因为 $e$是单射。
2. *群。* 对同态$f, g \colon G \to H$，同一个集合$E$是子群：对$x, y \in E$，$f(xy^{-1}) = f(x) f(y)^{-1} = g(x) g(y)^{-1} = g(x y^{-1})$成立。集合映射$u$于是是同态，因为$h$是同态。所以子群$E$是$\mathsf{Grp}$中的等化子。对$\mathsf{Ab}$、$\mathsf{Ring}$和$\mathsf{Vect}_K$也同样成立。
3. *空间。* 对连续映射$f, g \colon X \to Y$，给$E$赋予子空间拓扑。映射进$E$是连续的，当且仅当它与包含映射的复合是连续的（G1，@thm:spq-subspace-universal）。所以$u$是连续的，且$E$是$\mathsf{Top}$中的等化子。
:::

对于@fig:lim-equalizer中的映射，$f(x) = g(x)$表示$x \equiv 3x \pmod 4$，即$2x \equiv 0 \pmod 4$。所以$E$是偶元素的集合，$\{0, 2, 4\}$。

同态的核是一种特殊的等化子。在$\mathsf{Grp}$中，用$1 \colon G \to H$表示平凡同态，它把每个元素都映到$1$。

::: proposition prop:lim-kernel-equalizer (核是等化子)
设$f \colon G \to H$是群同态。包含映射$\ker f \to G$是$f$与平凡同态$1 \colon G \to H$的等化子。对于阿贝尔群的同态$f, g \colon A \to B$，包含映射$\ker(f - g)$是$f$与$g$的等化子。
:::

::: proof
由@ex:lim-equalizers可知，$f$与$1$的等化子是子群$\{x \in G : f(x) = 1\}$，它是$f$的核。对于阿贝尔群，$f(x) = g(x)$当且仅当$(f - g)(x) = 0$，因此$f$与$g$的等化子是$\ker(f - g)$，它也是$f - g$与$0$的等化子。
:::

::: lean prop:lim-kernel-equalizer
:::

所以，在$\mathsf{Ab}$中，每一个等化子都是核。第九章将核与余核作为阿贝尔范畴的基础。

## 余等化子

余等化子是商。在我们的每个范畴中，它都是商，所模的关系是满足以下条件的最小关系：对所有$x$，它都把$f(x)$与$g(x)$等同。

::: example ex:lim-coequalizers (三个范畴中的余等化子)
1. *集合。* 设$\sim$是$Y$上的等价关系，由$x \in X$满足$f(x) \sim g(x)$生成。也就是说，$\sim$是所有包含这些对偶的等价关系的交。令$q \colon Y \to Y/{\sim}$把$y$映到它的等价类，就像任何商集一样。于是$q \circ f = q \circ g$。设$k \colon Y \to Z$满足$k \circ f = k \circ g$。关系$k(y) = k(y')$是等价关系，它包含对偶$(f(x), g(x))$，所以它包含$\sim$。因此$v([y]) = k(y)$有定义，并且是唯一满足$v \circ q = k$的映射，因为$q$是满射。
2. *群。* 对于群同态$f, g \colon G \to H$，令$N$是$H$中元素$f(x) g(x)^{-1}$（A3，@def:pres-normal-closure）的正规闭包，令$q \colon H \to H/N$为商映射。若$k \circ f = k \circ g$，则$k$的核是包含每个$f(x) g(x)^{-1}$的正规子群，所以它包含$N$。由 A3，@prop:hom-universal，$k$以唯一方式通过$H/N$分解。
3. *空间。* 对连续映射$f, g \colon X \to Y$，给$Y/{\sim}$赋予商拓扑。从商空间出发的映射是连续的，当且仅当它与$q$的复合是连续的（G1，@thm:spq-quotient-universal）。因此，这个集合的余等化子配上该拓扑，就是$\mathsf{Top}$中的余等化子。
:::

在@fig:lim-equalizer中，生成对是对$x = 0, \dots, 5$而言的$f(x) \sim g(x)$：这些是$0 \sim 0$、$1 \sim 3$、$2 \sim 2$、$3 \sim 1$、$0 \sim 0$和$1 \sim 3$。所以等价类是$\{0\}$、$\{1, 3\}$和$\{2\}$，而$Q$有三个元素。

这里还有更多余等化子。在$\mathsf{Ab}$中，$f, g \colon A \to B$的余等化子是商映射$B \to B / \operatorname{im}(f - g)$，因为阿贝尔群的每个子群都是正规的。例如，映射$n \mapsto m n$与零映射$\mathbb{Z} \to \mathbb{Z}$的余等化子是商映射$\mathbb{Z} \to \mathbb{Z}/m$。在$\mathsf{Top}$中，让$f, g \colon \{\ast\} \to [0, 1]$取点$0$和$1$。它们的余等化子把区间的两端粘在一起，得到圆。偏序集范畴中的两个平行态射总是相等。所以一对$f = g \colon x \to y$的余等化子是$1_y$，等化子是$1_x$。偏序集中的余等化子没有告诉我们新东西。

## 用并查集求余等化子

对于有限集合，由对偶$(f(x), g(x))$生成的等价关系是一个计算问题。包`finlim`用并查结构存储集合$\{0, \dots, m - 1\}$，采用的是塔扬的划分结构。每个等价类有一个根；`Find`返回某元素所在类的根，`Union`合并两个类。

::: algorithm alg:lim-coeq (两个有限集映射的余等化子)
1. 先将$\{0, \dots, m - 1\}$划分成若干单元素类
2. 对源集中的每个$x$
3. | 合并$f(x)$和$g(x)$所在的类
4. 按各类最小元素的顺序给这些类编号，并返回每个元素所在的类
:::

::: lean alg:lim-coeq
:::

```go file=examples/F6/finlim/finlim.go region=coequalizer
u := NewUnionFind(m)
for a := range f {
    u.Union(f[a], g[a]) // f(a) and g(a) must have the same image
}
return u.Classes()
```

最后的划分就是这些对偶生成的等价关系。每次合并都把一个生成对偶放入同一类，所以最终关系包含这些对偶。每次合并的两个类，生成关系也必然要合并，所以最终关系是最小的。测试`TestCoequalizer`使用两个映射$\{0, 1\} \to \{0, 1, 2\}$：一个由$0 \mapsto 0$、$1 \mapsto 1$给出，另一个由$0 \mapsto 1$、$1 \mapsto 2$给出。它得到一个类：生成对偶$0 \sim 1$和$1 \sim 2$把三个元素依次连在一起。同一个测试还检查了这两个映射的等化子为空，因为$x \ne x + 1$。

映射@sec:lim-general的函数`Colimit`在所有构成一个图表的集合的不交并上运行同一个循环；映射@sec:lim-pullbacks的函数`Pushout`则在某个不交并上运行同一个循环。

::: check chk:lim-equalizers
1. 求$f(x) = x^2$和$g(x) = x$作为映射$\mathbb{R} \to \mathbb{R}$在$\mathsf{Set}$中的等化子。
2. 在$\mathsf{Ab}$中，求从$\mathbb{Z}$到$\mathbb{Z}$的映射$n \mapsto 2n$和$n \mapsto 5n$的共等化子。
3. 设$f, g \colon \{0, 1, 2\} \to \{0, \dots, 5\}$为$f(x) = x$和$g(x) = x + 3$。共等化子有多少个等价类？
:::
