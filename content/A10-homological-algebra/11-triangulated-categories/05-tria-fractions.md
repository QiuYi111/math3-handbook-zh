---
title: 态射的逆转
---

## 范畴的局部化

环$R$有分母取自集合$S$的分数。范畴也有这样的分数，分母是一个态射类。

::: definition def:tria-localization (范畴的局部化)
设$S$是范畴$\mathcal{C}$中的一个态射类。范畴$\mathcal{C}$在$S$处的**局部化**是一个函子$Q\colon \mathcal{C} \to \mathcal{C}[S^{-1}]$，它把每个$s \in S$映为同构，并且具有普遍性。这意味着，每一个在$\mathcal{C}$上具有此性质的函子$F$都恰好对应一个唯一的函子$\bar{F}$，使得$\bar{F}Q$成立。
:::

::: lean def:tria-localization
:::

$\mathcal{C}[S^{-1}]$的态射是一系列态射及其逆，例如$f_1 s_1^{-1} f_2 s_2^{-1}$。通常很难判断两条链是否相等。三个条件使得一个分母就足够了。

::: definition def:tria-calculus (分数的运算)
若以下三个条件满足，则称类$S$容许**分式计算**。

- **F1.** $S$包含恒等式，并且对复合运算封闭。
- **F2.** 对$S$中的$f\colon X \to Y$和$s\colon Y' \to Y$，存在$S$中的$t\colon X' \to X$和$f'\colon X' \to Y'$，满足$sf' = ft$。
- **F3.** 若$sf = sg$，其中$s \in S$，则存在某个$t \in S$，使得$ft = gt$。
:::

::: lean def:tria-calculus
:::

F2 把$s^{-1}f$变为$f't^{-1}$（@fig:tria-ore）。从$X$到$Y$的*屋顶*是一对
$$ X \xleftarrow{\ s\ } X' \xrightarrow{\ f\ } Y, \qquad s \in S , $$
写作$(s, f)$，它表示$fs^{-1}$。从$X$到$Y$的两个屋顶$(s, f)$和$(t, g)$*等价*，若存在$a$和$b$，满足$sa = tb \in S$且$fa = gb$（@fig:tria-roof）。态射$a$和$b$不必属于$S$。特别地，当$sa \in S$时，$(s, f)$与$(sa, fa)$等价。我们假设从$X$到$Y$的屋顶的等价类构成一个集合。

::: figure fig:tria-ore {fig=a10-tria-ore width=0.8}
条件 F2。左：给定$f$和$s$，该条件给出虚线箭头$t$和$f'$。$S$中的箭头已着色。右：整数作为态射。对$f = 4$和$s = 6$，可以取$t = 3$和$f' = 2$，因为$4 \cdot 3 = 6 \cdot 2$。
:::

::: figure fig:tria-roof {fig=a10-tria-roof width=0.85}
从$X$到$Y$的两个等价屋顶。箭头$a$和$b$来自同一个对象。路径$sa = tb$到$X$属于$S$，且通往$Y$的两条路径一致。
:::

::: theorem thm:tria-fractions (态射是屋顶)
设$S$在$\mathcal{C}$中具有分式演算。

1. 屋顶的等价类是范畴$\mathcal{C}[S^{-1}]$中的态射，其对象是$\mathcal{C}$中的对象。函子$Q(f) = (1, f)$是范畴$\mathcal{C}$对$S$的局部化，并且$(s, f) = Q(f)Q(s)^{-1}$。
2. $Q(f) = Q(g)$ 当且仅当 $ft = gt$ 对某个 $t \in S$ 成立。
3. 如果$\mathcal{C}$是可加的，那么$\mathcal{C}[S^{-1}]$和$Q$也是可加的。
:::

::: proof
等价性。设$sa = tb \in S$、$fa = gb$、以及$tb' = rc \in S$、$gb' = hc$，对应三个屋顶$(s, f)$、$(t, g)$、$(r, h)$。F2 对于$tb$和$tb'$给出$p \in S$和$q$，且满足$tbp = tb'q$。由F3可知存在一个$m \in S$，满足$bpm = b'qm$。则$s(apm) = tbpm = tb'qm = r(cqm)$在$S$中，因为$sa$、$p$和$m$都在其中。也满足$fapm = gbpm = gb'qm = hcqm$。

*合成。* 设$(s, f)$是从$X$到$Y$的屋顶，源为$A$；设$(t, g)$是从$Y$到$Z$的屋顶，源为$B$。一个*完成*是满足$sx \in S$和$fx = tf'$的一对$x\colon D \to A$，$f'\colon D \to B$。由 F2，存在满足$x \in S$的完成。合成就是屋顶$(sx, gf')$所在的类。

两个完成$(x, f')$和$(y, f'')$给出同一个类。如前，由 F2 和 F3，存在$p, m \in S$和$q$满足$xpm = yqm$。于是$tf'pm = fxpm = fyqm = tf''qm$。由 F3，存在$n \in S$满足$f'pmn = f''qmn$。因此$pmn$和$qmn$表明$(sx, gf')$与$(sy, gf'')$等价。

合成的类不依赖于屋顶的选取。只需把$(s, f)$换成$(sa, fa)$，或把$(t, g)$换成$(tb, gb)$。对$(sa, fa)$的一个完成$(x, f')$给出对$(s, f)$的完成$(ax, f')$，合成相同。对$(tb, gb)$的一个完成$(x, f')$给出对$(t, g)$的完成$(x, bf')$，合成相同。

对源分别为$A$，$B$和$C$的三个屋顶，取前两个的完成$D \to A$，$D \to B$和后两个的完成$E \to B$，$E \to C$，其中$D \to A$和$E \to B$属于$S$。把$D \to B \leftarrow E$完成为$D \leftarrow H \to E$，使$H \to D$属于$S$。两个合成的结果都是源为$H$的屋顶所在的类。所以合成满足结合律，而$(1, 1)$是恒等态射。

*泛性质。* $Q$是函子。对$s \in S$，屋顶$(s, 1)$是$Q(s)$的逆：一个合成是$(s, s) \sim (1, 1)$，另一个是$(1, 1)$。$(s, 1)$与$(1, f)$的合成是$(s, f)$。设$F$把$S$映为同构。我们必须令$\bar{F}(s, f) = F(f)F(s)^{-1}$。若$sa \in S$，则$F(a)$可逆，故$\bar{F}(sa, fa) = \bar{F}(s, f)$。对一个完成，$F(x)$可逆，且$F(t)F(f') = F(f)F(x)$。所以
$$ \bar{F}(t, g)\bar{F}(s, f) = F(g)F(t)^{-1}F(f)F(s)^{-1} = F(gf')F(sx)^{-1} , $$
且$\bar{F}$是一个函子。

*第 2 部分。* $(1, f)$与$(1, g)$之间的等价是一对$a = b \in S$，满足$fa = gb$。

*第 3 部分。* 由 F2，从$X$到$Y$的两个屋顶等价于分母相同的屋顶$(r, f)$和$(r, g)$。它们的和是$(r, f + g)$。设$(r', f')$和$(r', g')$是另一种选择，满足$rc = r'c' \in S$。则$Q(fc) = Q(f'c')$和$Q(gc) = Q(g'c')$。由第 2 部分，存在$m \in S$满足$fcm = f'c'm$和$gcm = g'c'm$，并且$(r, f + g) \sim (r', f' + g')$。合成是双线性的：所相加的屋顶有公分母，而$f \mapsto fc$和$f \mapsto gf$对$\mathcal{C}$是可加的。所以$Q$是可加的。它保持零对象以及双积的等式。
:::

::: lean thm:tria-fractions
:::

这里的条件对应右侧分母，如$fs^{-1}$所示。所有箭头反向的条件给出分式$s^{-1}f$；若两组条件都成立，则两个范畴是同一个局部化。

::: check chk:tria-fractions
1. 设$\mathcal{C}$只有一个对象，其自同态环为$\mathbb{Z}$，并设$S = \mathbb{Z} \setminus \{0\}$。$\mathcal{C}[S^{-1}]$是什么？
2. 设$0 \in S$，其中$0\colon X \to X$。$Q(X)$是什么？
3. 合成第一部分的屋顶$(2, 3)$和$(6, 5)$。
:::
