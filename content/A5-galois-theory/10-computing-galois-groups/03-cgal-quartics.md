---
title: 四次方程
---

不可约四次多项式的群是$S_4$的传递子群。这样的子群比三次情形多，仅靠判别式无法区分它们。还需要另一个多项式，即三次预解式，来完成其余的判断。

## S4 的传递子群

给根编号 $1, 2, 3, 4$。本章中，$V_4$是克莱因四元群（@def:grp-klein-four），由双换位组成，即 $V_4 = \{e, (12)(34), (13)(24), (14)(23)\}$。它是 $S_4$的正规子群，因为共轭保持循环类型。8 阶二面体群 $D_4$（@def:grp-dihedral）作用在正方形的顶点上。沿正方形依次给顶点标号 $1, 3, 2, 4$。于是 $D_4 = \langle (1324), (12) \rangle$，而 $C_4 = \langle (1324) \rangle$ 是它的旋转子群。

::: proposition prop:cgal-transitive-s4 (S4 的传递子群) {lean="none: the statement is a classification of subgroups of S_4 up to conjugacy, a computation left to a later pass"}
$S_4$的传递子群与其中恰好一个共轭。
$$ S_4 \ (24), \quad A_4 \ (12), \quad D_4 \ (8), \quad C_4 \ (4), \quad V_4 \ (4) . $$
$S_4$、$V_4$和$A_4$都是$S_4$的正规子群。$D_4$和$C_4$各有三个共轭子群（共轭群）。
:::

::: proof
设$H$是传递的。1 的轨道有 4 个元素，所以由轨道-稳定化子定理，$4$整除$\lvert H\rvert$，并且$\lvert H\rvert \in \{4, 8, 12, 24\}$。

阶为 24 时得到$S_4$。阶为 12 的子群的指数为 2，所以它是正规子群，且包含每个元素的平方。3-轮换的平方仍是 3-轮换，而八个 3-轮换生成$A_4$，所以该子群是$A_4$。阶为 8 的子群是 Sylow 2-子群。这些子群彼此共轭，$D_4$是其中之一；它的三个共轭子群分别保持配对$\{12 \mid 34\}$、$\{13 \mid 24\}$和$\{14 \mid 23\}$。

阶为 4 时，得到循环群或克莱因四元群。阶为 4 的循环子群由一个 4-轮换生成。每个 4-轮换都是传递的，六个 4-轮换给出三个子群，即$C_4$的共轭子群。在克莱因四元群中，阶为 2 的元素两两可交换。两个对换可交换，当且仅当它们不相交；一个对换只与一个双对换可交换，就是包含它的那个双对换。所以克莱因四元群是$V_4$和三个群$\langle (ab), (cd) \rangle$。后三个群各有两个轨道$\{a, b\}$和$\{c, d\}$，所以只有$V_4$是传递的。
:::

## 预解三次式

三个根的配对产生分裂域中的三个元素。

::: definition def:cgal-resolvent-cubic (预解三次式)
设$f = x^4 + ax^3 + bx^2 + cx + d \in K[x]$的根为$\alpha_1, \dots, \alpha_4$。令
$$ \theta_1 = \alpha_1\alpha_2 + \alpha_3\alpha_4, \qquad \theta_2 = \alpha_1\alpha_3 + \alpha_2\alpha_4, \qquad \theta_3 = \alpha_1\alpha_4 + \alpha_2\alpha_3 . $$
$f$的**预解三次式**是$R = (x - \theta_1)(x - \theta_2)(x - \theta_3)$。
:::

::: lean def:cgal-resolvent-cubic
:::

根的排列会置换三个配对，因此也会置换$\theta_i$。所以$R$的系数关于根对称，由@cor:splf-symmetric-roots可知它们属于$K$。把这些系数用初等对称多项式展开，得
$$ R = x^3 - bx^2 + (ac - 4d)x - (a^2d - 4bd + c^2) . $$
对于$x^4 + px^2 + qx + r$，它是$x^3 - px^2 - 4rx + 4pr - q^2$。第 8 章的@exr:kumm-lagrange-quartic中遇到过同一个三次式，根也相同；在那里它写作$p - \theta_i$，其中$\theta_i$是@thm:kumm-quartic的根。

::: theorem thm:cgal-quartic (四次方程的群) {lean="none: the case analysis by the resolvent cubic needs the transitive subgroups of S_4, and the proof is left to a later pass"}
设$K$的特征为 0，设$f \in K[x]$是首一不可约四次多项式，判别式为$\Delta$，预解三次式为$R$，群为$G$。那么$R$的根互不相同，$\Delta(R) = \Delta$，并且：

1. 若$R$在$K$中无根，则当$\Delta$是$K$中的平方数时为$G = A_4$，否则为$G = S_4$。
2. 如果$R$在$K$上分解为一次因式，则$G = V_4$；
3. 若$R$在$K$中有且仅有一个根，则$G$是$D_4$或$C_4$。
:::

::: proof
把$\theta_i$两两相减，得
$$ \theta_1 - \theta_2 = (\alpha_1 - \alpha_4)(\alpha_2 - \alpha_3), \quad \theta_1 - \theta_3 = (\alpha_1 - \alpha_3)(\alpha_2 - \alpha_4), \quad \theta_2 - \theta_3 = (\alpha_1 - \alpha_2)(\alpha_3 - \alpha_4) . $$
右边的六个因式，不计符号，就是根的六个差。所以这些差平方的积是$\delta^2$，并且$\Delta(R) = \Delta(f) \neq 0$。特别地，各$\theta_i$互不相同。

每个$\sigma \in S_4$都置换三个配对，这给出一个同态$S_4 \to S_3$。它的核是$V_4$，即保持每个配对的元素。配对$\{12 \mid 34\}$的稳定子是$D_4$。由于各$\theta_i$互不相同，$\sigma \in G$固定$\theta_1$当且仅当$\sigma \in D_4$，固定全部三个配对当且仅当$\sigma \in V_4$。另外$G$是传递的（@prop:ftgt-transitive），所以它是@prop:cgal-transitive-s4中的群之一。

1. 如果在$K$中没有根，则三次式不可约，所以$G$传递地置换各$\theta_i$。于是 3 整除$\lvert G\rvert$，4 也整除它，所以$\lvert G\rvert$是 12 或 24。群是$A_4$或$S_4$，由@thm:cgal-discriminant-square判定。
2. 每个$\theta_i$都在$K$中，所以$G$固定全部三个，从而$G \subseteq V_4$。由传递性得$G = V_4$。
3. 将根编号使得 $\theta_1 \in K$。则 $G$ 固定 $\theta_1$，所以 $G \subseteq D_4$，且 $G \not\subseteq V_4$，因为 $\theta_2 \notin K$。群 $D_4$ 的阶为 4 的子群是 $C_4$、$V_4$ 和 $\langle (12), (34) \rangle$，其中最后一个不传递。因此 $G$ 是 $D_4$ 或 $C_4$。

一个在 $K[x]$ 中的三次方程，若有两个根在 $K$ 中，则其第三个根也在 $K$ 中，因为根的和位于 $K$。因此，这三种情况涵盖了所有的 $R$。
:::

情况 3 还需要一个判别。在$C_4$中，元素$(1324)^2 = (12)(34)$是偶置换，而阶为 4 的两个元素是奇置换。

::: proposition prop:cgal-c4-d4 (区分 C4 和 D4) {lean="none: the test rests on the case analysis of the group of a quartic, which is left to a later pass"}
在@thm:cgal-quartic的情况 3 中，设$t \in K$是$R$的根。那么$\Delta$在$K$中不是平方。如果$u = 0$，或者$u$在$K$中是平方，或者$u\Delta$在$K$中是平方，就称$u \in K$是好的。那么$G = C_4$当且仅当$t^2 - 4d$和$a^2 - 4(b - t)$都好。这恰好发生在$f$在$K(\sqrt\Delta)$上可分解时。
:::

::: proof
群$G$不在$A_4$中，因为$D_4$和$C_4$都含有 4-轮换。所以由@thm:cgal-discriminant-square，$\Delta$不是平方，并且$K(\sqrt\Delta)$的次数是 2，由@thm:cgal-discriminant-square得$\operatorname{Gal}(L/K(\sqrt\Delta)) = G \cap A_4$。给根编号，使得$t = \theta_1$。配对$\alpha_1\alpha_2, \alpha_3\alpha_4$和$\alpha_1 + \alpha_2, \alpha_3 + \alpha_4$是下面这个二次多项式的根：
$$ y^2 - ty + d \quad \text{and} \quad y^2 + ay + (b - t) , $$
因为$\alpha_1\alpha_2 + \alpha_3\alpha_4 = t$，所以四个根的积是$d$，它们的和是$-a$，并且$(\alpha_1 + \alpha_2)(\alpha_3 + \alpha_4) = b - t$。元素$u \in K$是$K(\sqrt\Delta)$中的平方，当且仅当它是好的：如果$(x + y\sqrt\Delta)^2 = u$，其中$x, y \in K$，那么$2xy = 0$，所以$u = x^2$或$u\Delta = (y\Delta)^2$。反过来，0 和平方都是平方；如果$u\Delta = s^2$，那么$u = (s/\sqrt\Delta)^2$。所以两个二次式在$K(\sqrt\Delta)$上分解，当且仅当两个判别式都是好的。

若$G = C_4$，则$G \cap A_4 = \langle (12)(34) \rangle$。这个群固定$\alpha_1\alpha_2$和$\alpha_1 + \alpha_2$，因此两者均位于$K(\sqrt\Delta)$中，且两个二次多项式在此处分解。另外$\alpha_1, \alpha_2$是$x^2 - (\alpha_1 + \alpha_2)x + \alpha_1\alpha_2$的根，所以$f$在$K(\sqrt\Delta)$上含有这个二次因式。

如果$G = D_4$，那么$G \cap A_4 = V_4$，它是传递的，所以由@prop:ftgt-transitive，$f$在$K(\sqrt\Delta)$上不可约。假设两个二次式在$K(\sqrt\Delta)$上都分解。那么$V_4$固定$\alpha_1\alpha_2$和$\alpha_1 + \alpha_2$。元素$(13)(24)$把它们分别送到$\alpha_3\alpha_4$和$\alpha_3 + \alpha_4$，所以这些元素等于它们本身。于是$\{\alpha_1, \alpha_2\}$和$\{\alpha_3, \alpha_4\}$都是同一个二次式的根，这与根互不相同矛盾。所以两个判别式不会都是好的。
:::

整个测试包含在@fig:cgal-quartic-table中，每片叶子对应一个例子。

::: figure fig:cgal-quartic-table {fig=a5-cgal-quartic-table width=0.95}
不可约四次式$f$的群，由它的预解三次式$R$和判别式$\Delta$确定。$R$在$K$中的根的个数选定一条分支。左分支由$\Delta$判定；中间分支由$G = V_4$判定。只有一个根时，如果$f$在$K(\sqrt\Delta)$上分解，则$G = C_4$（@prop:cgal-c4-d4）；否则$G = D_4$。
:::

::: algorithm alg:cgal-quartic (有理数域 Q 上不可约四次式的群)
1. 输入一个首一不可约$f = x^4 + ax^3 + bx^2 + cx + d \in \mathbb{Z}[x]$
2. 用@alg:cgal-discriminant计算$\Delta \gets \Delta(f)$，并令$R \gets$为预解三次式
3. 求$R$的有理根；它们都是 0 或整数因式，这些整数因式能整除最低的非零系数。
4. 如果没有有理根，当$\Delta$是平方时返回$A_4$，否则返回$S_4$
5. 如果有三个，返回 $V_4$
6. 设$t$是这个根；如果$t^2 - 4d$和$a^2 - 4(b - t)$都好，返回$C_4$
7. 否则返回 $D_4$
:::

函数 `Group` 执行算法。在此之前，它已计算出 $\Delta$，并为三次多项式返回 $A_3$ 或 $S_3$。

```go file=examples/A5/galoisgroup/galoisgroup.go region=quartic
roots := distinct(ResolventCubic(f))
switch len(roots) {
case 0: // the resolvent cubic is irreducible
    if square {
        return "A4", nil
    }
    return "S4", nil
case 3: // it splits
    return "V4", nil
}
// One rational root t = a1a2 + a3a4: G lies in D4, and G = C4 exactly
// when f factors over Q(sqrt(delta)), that is, when both
// y^2 - t y + d (roots a1a2, a3a4) and y^2 + a y + (b - t)
// (roots a1 + a2, a3 + a4) split over Q(sqrt(delta)).
t := roots[0]
a, b, d := new(big.Rat).SetInt(f.Coeff(3)), new(big.Rat).SetInt(f.Coeff(2)), new(big.Rat).SetInt(f.Coeff(0))
u1 := new(big.Rat).Mul(t, t)
u1.Sub(u1, new(big.Rat).Mul(big.NewRat(4, 1), d)) // t^2 - 4d
u2 := new(big.Rat).Sub(b, t)
u2.Mul(u2, big.NewRat(-4, 1)).Add(u2, new(big.Rat).Mul(a, a)) // a^2 - 4(b - t)
if inQSqrt(u1, delta) && inQSqrt(u2, delta) {
    return "C4", nil
}
return "D4", nil
```

::: example ex:cgal-quartic-groups (五个四次式，五个群)
五个多项式在$\mathbb{Q}$上都不可约。对于$x^4 - 2$和$x^4 - 4x^2 + 2$，这是施泰因判别法（素数 2）；$x^4 - x - 1$是@ex:rcc-quartic。对于$x^4 + 1$，这是@prop:irrt-x4-plus-1。四次式$x^4 + 8x + 12$没有有理根，模 5 时它是一个一次因式乘一个不可约三次因式，所以也没有二次因式。

| $f$ | $R$ | $\Delta$ | $G$ |
| --- | --- | --- | --- |
| $x^4 - x - 1$ | $x^3 + 4x - 1$，不可约 | $-283$ | $S_4$ |
| $x^4 + 8x + 12$ | $x^3 - 48x - 64$，不可约 | $331776 = 576^2$ | $A_4$ |
| $x^4 + 1$ | $x(x - 2)(x + 2)$ | $256 = 16^2$ | $V_4$ |
| $x^4 - 4x^2 + 2$ | $(x + 4)(x^2 - 8)$ | $2048 = 2 \cdot 32^2$ | $C_4$ |
| $x^4 - 2$ | $x(x^2 + 8)$ | $-2048$ | $D_4$ |

对于$x^4 - 4x^2 + 2$，根是$t = -4$，$t^2 - 4d = 8$，$a^2 - 4(b - t) = 0$。这里$8\Delta = 128^2$，所以两者都好，于是$G = C_4$。对于$x^4 - 2$，根是$t = 0$，$t^2 - 4d = 8$，而$8$和$8 \cdot (-2048)$都不是平方。所以$G = D_4$，正如@sec:ftgt-x4-minus-2手工得出的那样。
:::

$x^4 - 4x^2 + 2$的根是$\pm\sqrt{2 \pm \sqrt 2}$。由于$\sqrt{2 + \sqrt 2}\sqrt{2 - \sqrt 2} = \sqrt 2$，每个根都是另一个根的多项式。所以分裂域的次数是 4，正如$C_4$所要求的。

## 群为 S4 的四次式的所有域

对于$x^4 - x - 1$，该群是$S_4$，基本定理表明它有30个子群，每个子群对应一个域。共轭子群产生共轭域（@prop:ftgt-conjugate-fields），因此每类共轭只需一个域就能说明全部情况。@fig:cgal-s4-lattices将11类子群与11个对应的域并列绘制出来。

::: figure fig:cgal-s4-lattices {fig=a5-cgal-s4-lattices width=0.95}
左图：$S_4$ 的子群的共轭类，每类取一个代表元，高度与索引的对数成正比，因此 $\{1\}$ 位于最上方。右图：$f = x^4 - x - 1$ 的不变域，$\alpha_1, \dots, \alpha_4$ 是其根，$\theta_1, \theta_2, \theta_3$ 是 $R = x^3 + 4x - 1$ 的根。传递子群及其对应的域用斜体表示。当上一类的一个成员是下一类的一个极大子群时，用一条线连接这两类。
:::

有些域的名字来自本节。$D_4$的不动域是$\mathbb{Q}(\theta_1)$，次数为$[S_4 : D_4] = 3$。$V_4$的不动域是$\mathbb{Q}(\theta_1, \theta_2, \theta_3)$，它是$R$的分裂域，次数为6。$A_4$的不动域是$\mathbb{Q}(\sqrt{-283})$。$\alpha_1$在$S_3$下的稳定子固定$\mathbb{Q}(\alpha_1)$，次数为4。

这个群$S_4$的阶是24，不是2的幂。因此根据@thm:ftgt-constructible-2group，$x^4 - x - 1$没有可构造的根，尽管它的次数是4。这兑现了@sec:ftgt-consequences的承诺，也完成了@ex:rcc-quartic。对每一个群为$A_4$或$S_4$的四次方程，这个结论都成立；对群为$D_4$、$C_4$或$V_4$的四次方程，则不成立。

::: check chk:cgal-quartics
1. 求出预解三次方程和$x^4 + 4x^2 + 2$的群。
2. 证明当不可约时，$x^4 + bx^2 + d$的群包含于$D_4$。（求$R$的一个根。）
3. 哪些$S_4$的传递子群包含在$A_4$中？
:::
