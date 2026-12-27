---
title: 第一个群与补子群
---

## 半直积中的补子群

设$A$是$G$-模。半直积$E = A \rtimes G$是集合$A \times G$，乘法为
$$ (a, g)(b, h) = (a + gb, \, gh) . $$ {#eq:grco-semidirect}
它包含$A$作为$(a, 1)$的正规子群，元素$(0, g)$构成$A$的一个补子群。还有多少个其他的补子群？

::: theorem thm:grco-complements (补子群与第一上同调群) {lean="none: the proof is long and is left to a later pass"}
设 $E = A \rtimes G$。映射
$$ f \mapsto H_f = \{ (f(g), g) : g \in G \} $$
这是从交叉同态$G \to A$到$E$中$A$的补子群的双射。两个补子群$H_f$和$H_{f'}$在$E$中共轭，当且仅当$f$和$f'$属于同一类。因此，$H^1(G, A)$与补子群的共轭类一一对应。
:::

::: proof
补子群$H$与$A$只交于单位元，且$AH = E$。因此投影$E \to G$把$H$双射到$G$，且对每个$g$，$H$中恰有一个元素$(f(g), g)$。由@eq:grco-semidirect知，这些元素组成的集合在乘法下封闭，当且仅当$f(gh) = f(g) + gf(h)$。带有交叉结构$f$的集合$H_f$是子群：它是同态$g \mapsto (f(g), g)$的像。

对于$a \in A$我们计算
$$ (a, 1)(f(g), g)(-a, 1) = (f(g) - (ga - a), \, g) . $$ {#eq:grco-conjugate}
所以用$(a, 1)$作共轭，会把$f$改变$a$的主交叉同态，差一个符号。$E$的每个元素都能写成$(a, 1)x$，其中$a \in A$且$x \in H_f$，而$x$不改变$H_f$。因此，$H_f$在$E$中的共轭是那些使$f' - f$成为主交叉同态的$H_{f'}$。
:::

::: example ex:grco-complements (反射)
设 $D_n = \mathbb{Z}/n \rtimes C_2$ 是阶为 $2n$ 的二面体群，带有 $n \geq 3$，其中 $s$ 通过 $-1$ 作用。旋转的一个补子群是 $\{1, t\}$，对应于反射 $t$，因此共有 $n$ 个补子群。由 @thm:grco-cyclic、$N = 1 + s = 0$ 在 $\mathbb{Z}/n$ 上，以及 $H^1(C_2, \mathbb{Z}/n) = (\mathbb{Z}/n)/2(\mathbb{Z}/n)$。

对于奇数$n$，该群是$0$。所以所有反射都共轭，每条轴都经过多边形的一个顶点。对于偶数$n$，它有两个元素。反射有两类：轴经过两个顶点，或轴经过两条边的中点。@fig:grco-complements展示了$D_3$。
:::

::: figure fig:grco-complements {fig=a10-grco-complements width=0.95}
$D_3$中旋转的两个补子群。左图：关于竖直轴的反射，对应的交叉同态为$f(s) = 0$。右图：关于另一条轴的反射，对应$f(s) = 2$。旋转$r$转$120$度，把第一条轴送到第二条轴，并把一个补子群共轭到另一个。
:::

## 另外两处解读

*自同构。* 设$E$是任意群，$A$是它的阿贝尔正规子群，且$E/A = G$。设$\pi\colon E \to G$是投影。若$f$是交叉同态，则$x \mapsto f(\pi(x))x$是$E$的自同构，它在$A$和$G$上都是恒等。每个具有这两个性质的$E$的自同构都具有这种形式，而主$f$给出由$A$中元素诱导的共轭。因此，$H^1(G, A)$是这些自同构模去由$A$作共轭所得的群（@exr:grco-automorphisms）。

*不动点。* 交叉同态$f$通过仿射映射定义了$G$在集合$A$上的作用
$$ g \ast x = gx + f(g) , $$ {#eq:grco-affine}
因为$g \ast (h \ast x) = ghx + gf(h) + f(g) = gh \ast x$。点$x$被固定，当且仅当对所有$g$都有$f(g) = x - gx$，也就是$f$是$-x$的主交叉同态。因此，$f$在$H^1(G, A)$中的类是$0$，当且仅当此仿射作用有不动点。

现在设$G$有限，且$A$是$\mathbb{Q}$上的向量空间。质心
$$ x = \frac{1}{\lvert G \rvert} \sum_{h \in G} h \ast 0 = \frac{1}{\lvert G \rvert} \sum_{h \in G} f(h) $$
圆周轨道$0$的质心不动，因为仿射映射保持质心。所以$H^1(G, A) = 0$。这个群上的平均值在每个正次数都适用，而且只需$\lvert G \rvert$在$A$上可逆（@lem:grco-average）。

::: check chk:grco-h1
1. 当$G$在$A$上的作用为平凡作用时，$A$在$A \times G$中有多少个补？其中两个补何时共轭？
2. 群$C_2$交换$A = (\mathbb{Z}/3)^2$的两个坐标。那么$A$在$A \rtimes C_2$中有多少个补，又有多少个共轭类？
3. 群$\mathbb{Z}$通过$n \ast x = x + n$作用于$\mathbb{R}$。这是$H^1(\mathbb{Z}, \mathbb{R})$中的哪一个类？为什么它不是$0$？
:::
