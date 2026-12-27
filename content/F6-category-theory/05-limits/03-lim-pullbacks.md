---
title: 拉回与推出
---

$X$与$Y$的乘积包含所有点对。我们常常只想要在某处相等的点对：即满足$f(x) = g(y)$的点$x$和$y$，其中$f \colon X \to Z$和$g \colon Y \to Z$是两个映射。这就是拉回。它的对偶是沿第三个对象粘合两个对象，并给出 G1 中的楔和与附接空间。

## 拉回

::: definition def:lim-pullback (拉回与推出)
设$f \colon X \to Z$和$g \colon Y \to Z$是某个范畴中的态射。$f$和$g$的**拉回方块**是一个对象$P$，带有态射$p_1 \colon P \to X$和$p_2 \colon P \to Y$，使得$f \circ p_1 = g \circ p_2$成立，并且满足以下条件：对每个$T$及态射$a \colon T \to X$和$b \colon T \to Y$，若$f \circ a = g \circ b$成立，则存在唯一的$u \colon T \to P$，使得$p_1 \circ u = a$和$p_2 \circ u = b$成立。

对偶地，设$f \colon A \to B$和$g \colon A \to C$。 $f$和$g$的**推出方块**是一个对象$S$，带有态射$j_1 \colon B \to S$和$j_2 \colon C \to S$，使得$j_1 \circ f = j_2 \circ g$成立。此外，每一对$b \colon B \to T$和$c \colon C \to T$，若满足$b \circ f = c \circ g$，就必须对唯一的$v \colon S \to T$分解为$b = v \circ j_1$和$c = v \circ j_2$。
:::

::: lean def:lim-pullback
:::

我们用$X \times_Z Y$表示对象$P$，并称它为$f$和$g$的纤维积。我们用$B \sqcup_A C$表示对象$S$。在图中，$P$处的小角标记表示这个方块是拉回方块。@fig:lim-pullback画出了这个方块以及有限集合的纤维积。

::: figure fig:lim-pullback {fig=f6-lim-pullback width=0.9}
左：$f \colon X \to Z$和$g \colon Y \to Z$的拉回方块，角落标记在$X \times_Z Y$处。一对$a \colon T \to X$和$b \colon T \to Y$若满足$f a = g b$，则经由它因式分解，且映射唯一（虚线）。右：$X = \{0, 1, 2, 3\}$、$Y = \{0, 1, 2\}$和$Z = \{0, 1\}$，其中$f$和$g$是模$2$的余数。纤维积是满足$f(x) = g(y)$的数对$(x, y)$的集合，即网格$X \times Y$中的六个打勾的点。该程序计算出它，并对其性质与所有从元素个数至多为 2 的集合$T$出发的映射对进行逐对验证。
:::

::: example ex:lim-pullbacks (集合的拉回)
1. *纤维积。* 在$\mathsf{Set}$中，集合$X \times_Z Y = \{(x, y) \in X \times Y : f(x) = g(y)\}$连同两个投影构成一个拉回。其证明与@ex:lim-equalizers的相同：它是$f \circ p_1$和$g \circ p_2$在$X \times Y$上的等化子。在$\mathsf{Grp}$中，它是直积的子群；在$\mathsf{Top}$中，它是乘积空间的子空间。
2. *纤维。* 设$Y = \{z\}$是$Z$中的一个点，$g$是它的包含映射。则$X \times_Z Y$是满足$f(x) = z$的数对$(x, z)$组成的集合，它是纤维$f^{-1}(z)$的一个副本。这正是这一名称的由来。
3. *原像与交集。* 设$g$是子集$Y \subseteq Z$的包含映射。则$X \times_Z Y$是原像$f^{-1}(Y)$的一个副本，$p_1$是它的包含映射。若$f$也是包含映射$X \subseteq Z$，则纤维积为$X \cap Y$。
4. *乘积。* 若$Z$是终对象，则对所有的$a$和$b$，$f \circ a = g \circ b$都成立，此时拉回就是乘积$X \times Y$。
:::

对于@fig:lim-pullback的奇偶映射，满足$x \equiv y \pmod 2$的数对$(x, y)$是$(0, 0)$、$(0, 2)$、$(2, 0)$、$(2, 2)$、$(1, 1)$和$(3, 1)$。一般地，$|X \times_Z Y| = \sum_{z \in Z} |f^{-1}(z)| \, |g^{-1}(z)|$；在这里，$2 \cdot 2 + 2 \cdot 1 = 6$。

## 粘贴引理

拉回方块可以很好地拼接。考虑如@fig:lim-pasting所示并排放置的两个方块：
$$ \begin{array}{ccccc} A & \xrightarrow{\ a\ } & B & \xrightarrow{\ b\ } & C \\ \downarrow x & & \downarrow y & & \downarrow z \\ D & \xrightarrow{\ d\ } & E & \xrightarrow{\ e\ } & F \end{array} $$
假设两个方块都可交换，即$y \circ a = d \circ x$和$z \circ b = e \circ y$。那么外层矩形也可交换，其上边为$b \circ a$，下边为$e \circ d$。

::: proposition prop:lim-pasting (粘贴引理)
在上面的图中，假设右边方块是拉回方块。那么左边方块是拉回方块，当且仅当外层矩形是拉回方块。
:::

::: proof
首先让左方格是拉回。设$s \colon T \to D$和$t \colon T \to C$满足$e \circ d \circ s = z \circ t$。二元组（$d \circ s$，$t$）在$F$上可交换，且右方格也是拉回。因此存在唯一的$m \colon T \to B$使得$y \circ m = d \circ s$和$b \circ m = t$成立。二元组（$s$，$m$）在$E$上可交换，因此存在唯一的$n \colon T \to A$使得$x \circ n = s$和$a \circ n = m$成立。于是$x \circ n = s$和$b \circ a \circ n = t$，所以$n$是一个分解。若$n'$是另一个分解，则$a \circ n'$满足$m$的两个方程，因此$a \circ n' = m$，进而由左方格得$n' = n$。

现在让外矩形是拉回。设$s \colon T \to D$和$m \colon T \to B$满足$d \circ s = y \circ m$。则$e \circ d \circ s = e \circ y \circ m = z \circ b \circ m$成立。因此，存在唯一的$n \colon T \to A$，使得$x \circ n = s$和$b \circ a \circ n = b \circ m$成立。我们需要$a \circ n = m$。$a \circ n$和$m$都是从$T \to B$出发的态射，它们与$b$的复合相同，且与$y$的复合也相同，因为$y \circ a \circ n = d \circ x \circ n = d \circ s = y \circ m$。右方格是拉回，所以二元组$(d \circ s, b \circ m)$通过$B$的分解是唯一的，且$a \circ n = m$成立。若另一个$n'$也满足$x \circ n' = s$和$a \circ n' = m$，则它也满足矩形的方程，因此$n' = n$。
:::

::: lean prop:lim-pasting
:::

::: figure fig:lim-pasting {fig=f6-lim-pasting width=0.85}
粘贴引理。左图：两个正方形并排放置，每个都是拉回，角落标记位于$A$和$B$。右图：外层矩形，它也是拉回。程序随机选取$300$个集合的映射$d \colon D \to E$、$e \colon E \to F$和$z \colon C \to F$，这些集合最多包含四个元素。它构造$B = E \times_F C$和$A = D \times_E B$为有序对的集合，并验证$(p, (q, r)) \mapsto (p, r)$是从$A$到$D \times_F C$的双射。在相同数据上，它还验证另一半情形：当矩形和右侧正方形是拉回时，左侧正方形也是拉回。
:::

这个引理需要右方形是一个拉回。设$C = E = F$为一个点，设$B$为两个点，其中$b$和$y$是仅有的两个映射。设$A = D$为一个点，其中$x$是恒等映射，而$a$可以是到$B$的任一映射。外层矩形是拉回，因为$D \times_F C$是一个点。左边的方形不是，因为$D \times_E B$有两个点。

拉回的第一个应用：单态射的拉回仍是单态射。

::: proposition prop:lim-mono-pullback (拉回保持单射。)
设$g \colon Y \to Z$是一个单态射，设$f \colon X \to Z$是任意态射，设$(P, p_1, p_2)$是$f$与$g$的拉回。则$p_1 \colon P \to X$是一个单态射。
:::

::: proof
设$u, u' \colon T \to P$满足$p_1 \circ u = p_1 \circ u'$。则
$$ g \circ p_2 \circ u = f \circ p_1 \circ u = f \circ p_1 \circ u' = g \circ p_2 \circ u' . $$
由于$g$是单射，$p_2 \circ u = p_2 \circ u'$。因此$u$和$u'$是配对$(p_1 \circ u, p_2 \circ u)$通过$P$的两个分解，且它们相等。
:::

::: lean prop:lim-mono-pullback
:::

在$\mathsf{Set}$中指出，子集的逆像仍是子集，如@ex:lim-pullbacks所示。其对偶命题说明，射的余推出仍是射。

## 合并

推出把$B$和$C$沿$A$的像粘合起来。@sec:lim-equalizers中的构造给出了它：它是从$A$到余积$B \sqcup C$的两个态射$\iota_1 \circ f$和$\iota_2 \circ g$的余等化子。

::: example ex:lim-pushouts (集合、空间和群的推出)
1. *集合。* 在$\mathsf{Set}$中，$B \sqcup_A C$是$B \sqcup C$对如下等价关系取商：该等价关系由$a \in A$时的$f(a) \sim g(a)$生成。若$f$和$g$是同一个子集$A$的包含映射，它就是$B$和$C$的并集，其中$A$只算一次。
2. *楔积*。设$X$和$Y$为空间，其上有点$x_0$和$y_0$，且存在映射$A = \{\ast\}$将$x_0$映射到$y_0$。在$\mathsf{Top}$中的余推出是将$X \sqcup Y$作商，使$x_0$与$y_0$粘合而成。这称为楔积$X \vee Y$（G1，@def:spq-wedge）。对两个圆而言，它是@fig:lim-pushout的八字形。
3. *附着空间。* 设$A \subseteq X$是闭子集，设$f \colon A \to Y$是连续映射。包含映射$A \to X$与映射$f$的推出是$X \sqcup Y$对关系$a \sim f(a)$的商空间。这就是附着空间$X \cup_f Y$（G1，@def:spq-adjunction）。沿边界圆周把一个圆盘粘到一个空间上，就是这种类型的推出。
4. *群。* 设$f \colon H \to G$和$g \colon H \to K$是同态。在$\mathsf{Grp}$中的推出是自由积$G \ast K$对元素$f(h) g(h)^{-1}$的正规闭包取商。它是$G$与$K$沿$H$的融合自由积，记作$G \ast_H K$。若$H$是平凡群，它就是$G \ast K$。
:::

群的推出是粘合的代数。G5中的范坎彭定理指出，当两个路径连通的开集的交集路径连通且包含基点时，它们的并集的基本群就是这种类型的推出。对八字形而言，这给出两个生成元上的自由群，$\mathbb{Z} \ast \mathbb{Z}$。

`finlim` 包中的函数`Pushout`把$B$的元素编号为$0, \dots, |B| - 1$，再把$C$的元素编号在其后。它对每个$a \in A$把$f(a)$和$|B| + g(a)$所在的类合并。测试`TestPushout`把两个两点集在一点处粘合，得到三个点，即两个有限集的楔和。它还把$\{0, 1, 2\}$中的点$0$和$2$粘合到一个单点集，得到两个类，并验证@sec:lim-general的一般余极限在这个跨度上给出相同的数目。

::: check chk:lim-pullbacks
1. 设$f, g \colon \mathbb{Z} \to \mathbb{Z}/3$都是模$3$的约化映射。把$\mathbb{Z} \times_{\mathbb{Z}/3} \mathbb{Z}$描述为$\mathbb{Z}^2$的子集。
2. 计算$|X \times_Z Y|$，其中$X = \{0, \dots, 5\}$、$Y = \{0, \dots, 3\}$、$Z = \{0, 1, 2\}$，而$f$、$g$是模$3$的余数映射。
3. 求$\mathsf{Set}$中$\{1\}$分别到$\{1, 2\}$和$\{1, 3\}$的两个包含映射的推出。
:::
