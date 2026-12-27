---
title: 循环与关系
---

群的关系就是其凯莱图的环。一个表示选取其中一些环，并说明它们给出其余所有环。我们在每个被选取的环上粘上一个圆盘，并证明所得图形没有洞。

## 结束的词

设$\langle S \mid R \rangle$是$G$的一个表示（@def:pres-presentation），所以$R$是由$F(S)$中字母构成的一批约化词，$G \cong F(S)/\langle\langle R \rangle\rangle$。我们把空词从$R$中排除。从现在起，$S$是一个字母集合，并有一个到$G$的映射。两个字母可以表示同一个元素，一个字母也可以表示$1$。

从$g$出发读出词$w$的路径终点是$gw$。它闭合当且仅当$w = 1$在$G$中，即当$w \in \langle\langle R \rangle\rangle$成立。这与$g$无关。所以每个关系式$r \in R$在每个顶点$g$处给出一个环。

我们称@thm:svk-every-group的空间为*表示复形*$K$。它有一个顶点$x_0$，每个字母$s \in S$对应一个圆，每个$r \in R$对应一个圆盘，这些圆盘沿读出$r$的环$\varphi_r$粘上。它的基本群是$F(S)/\langle\langle R \rangle\rangle \cong G$。

::: definition def:wmet-cayley-complex (凯莱复形)
表示$\langle S \mid R \rangle$的**凯莱复形**$X$由$G$关于$S$的凯莱图得到：对每一对$(g, r)$（其中$g \in G$且$r \in R$），粘上一个圆盘$D_{g,r}$。圆盘$D_{g,r}$的边界圆被分成$\ell(r)$段等长的弧，它沿着从$g$出发读出$r$的路径，每段弧对应一个字母。
:::

::: example ex:wmet-plane-complex (平面作为一个凯莱复形)
群$\mathbb{Z}^2$有表示$\langle x, y \mid [x, y] \rangle$（@prop:pres-z2）。它的凯莱图是平面上的方形网格。从$g$出发读出$xyx^{-1}y^{-1}$的路径绕以$g$为左下角的正方形走一圈。因此$D_{g,r}$填充这个正方形，凯莱复形就是平面（@fig:wmet-complex）。表示复形是环面，而平面是它的万有覆盖。
:::

::: figure fig:wmet-complex {fig=g17-wmet-complex width=0.9}
(a) $\langle x, y \mid xyx^{-1}y^{-1} \rangle$的表示复形：一个顶点、两个圆和一个圆盘，画成一个对边粘合的方形。(b) 凯莱复形的一部分，边从$g$到$gx$指向右，从$g$到$gy$指向上。在$g$处读出$xyx^{-1}y^{-1}$的环围出阴影圆盘$D_{g,r}$。每个顶点恰好是$g$个正方形的一个角。
:::

每个*对*$(g, r)$对应一个圆盘，不同的对可以有相同的边界圆，只是起点不同。当$r$是真正的幂时，就会发生这种情况。

::: example ex:wmet-cyclic-complex (有限循环群)
取$\mathbb{Z}/2 = \langle a \mid a^2 \rangle$。凯莱图有顶点$1$和$a$，以及边$e_{1,a}$和$e_{a,a}$，它们构成一个圆。两个圆盘$D_{1,a^2}$和$D_{a,a^2}$都填充这个圆，所以$X$是一个球面。表示复形是射影平面，而$X$是它的二重复叠。对于$\mathbb{Z}/3 = \langle a \mid a^3 \rangle$，三个圆盘填充一个三角形。如果只有一个，$\mathbb{Z}/3$会固定其中心。
:::

## 万有覆盖

::: theorem thm:wmet-cayley-complex (凯莱复形是万有覆盖)
设$K$是表示复形，$X$是群$G$的一个表示$\langle S \mid R \rangle$的凯莱复形。

1. $X$是单连通的。
2. 设$p \colon X \to K$把每条边$e_{g,s}$映到圆$s$，把每个圆盘$D_{g,r}$恒等地映到圆盘$r$。那么$p$是覆盖映射。所以$X$是$K$的万有覆盖。
3. $G$通过$k \cdot e_{g,s} = e_{kg,s}$和$k \cdot D_{g,r} = D_{kg,r}$作用在$X$上。这是一个覆盖空间作用，其轨道是$p$的纤维。
:::

::: proof
映射$p$保持粘合，因为$D_{g,r}$的边界读出$r$。所以它连续。我们证明它是覆盖映射。圆盘$r$内部的点被开圆盘$D_{g,r}$均匀覆盖。对其余的点，设$W$是图$K$中关于$x_0$、半径为$\frac12$的开球，或者是一个开边。设$U \subseteq K$是$W$连同所有满足$\rho e^{i\theta}$的点组成的开集，其中$\rho > \frac12$位于边界点$e^{i\theta}$映到$W$的那些圆盘中。

如果$W$是关于$x_0$的球，那么它在图$X$中的原像是关于顶点$h$、半径为$\frac12$的开球$W_h$的不交并。每个$W_h$对每个$s$都包含$e_{h,s}$的前一半和$e_{hs^{-1},s}$的后一半，所以$p$把它双射地映到$W$。令$r = r_ir_i'$，其中$r_i$由$r$的前$i$个字母组成。$D_{g,r}$在$i$个字母之后的角位于$gr_i$。所以对每个$r$和每个$i < \ell(r)$，恰好有一个圆盘$D_{g,r}$使其角编号$i$位于$h$，即满足$g = hr_i^{-1}$的那个。令$U_h$为$W_h$连同这些角处的圆盘部分。那么$p^{-1}(U)$是$U_h$的不交并，且$p$把每个$U_h$双射地映到$U$。$U_h$或$U$中的集合是开的，当且仅当它在边和圆盘中的原像是开的，所以这些双射是同胚。如果$W$是一条开边，同样的论证对每条边$e_{h,s}$的一个集合也成立。

对第1部分，设$\gamma$是$X$中以顶点$1$为基点的环。由@thm:svk-attach-cell，可对所有圆盘同时进行，$\pi_1$的图映到$\pi_1(X, 1)$上。所以可以假设$\gamma$是边路径（@thm:svk-graph-free）。它闭合，因此它读出的词$w$在$G$中是$1$。于是$w \in \langle\langle R \rangle\rangle$，而读出$w$的环$p \circ \gamma$在$K$中零伦。由于$p$是覆盖映射，$p_*$是单射（@prop:covr-injective），所以$\gamma$在$X$中零伦。

在第3部分，元素$k$把$U_h$映到$U_{kh}$，并以同样的方式置换其余各片。对$k \ne 1$，没有一片映到自身，所以这是一个覆盖空间作用（@def:covr-action）。$e_{g,s}$的轨道包含所有标号为$s$的边，顶点和圆盘也一样，所以轨道就是$p$的纤维。
:::

没有关系式时，$X$是自由群的凯莱图，定理说明这个图是一棵树。一般地，它说明关系式的圆盘填充凯莱图中的*每个*环。@sec:wmet-dehn数出需要多少个圆盘。

## 有限表示群

::: definition def:wmet-finitely-presented (有限表示群)
一个群是**有限表示群**，如果它有一个表示$\langle S \mid R \rangle$，其中$S$和$R$都有限。
:::

有限群、有限秩的自由群以及$\mathbb{Z}^2$都是有限表示的。下一个命题说明，没有哪个有限生成元集合是坏的选择。

::: proposition prop:wmet-fp-generators (有限个关系式就足够了)
设$G$有限表示，设$\langle T \mid Q' \rangle$是$G$的一个表示，其中$T$有限。那么存在有限子集$Q'' \subseteq Q'$，使$G = \langle T \mid Q'' \rangle$。特别地，$G$的每个有限生成元集合都是某个有限表示的一部分。
:::

::: proof
设$\langle S \mid R \rangle$是$G$的一个有限表示。对每个字母$s \in S$，选取一个词$\alpha(s) \in F(T)$，它在$G$中表示同一个元素。对每个$t \in T$，同样选取一个词$\beta(t) \in F(S)$。这些选择延拓为同态$\alpha \colon F(S) \to F(T)$和$\beta \colon F(T) \to F(S)$（@thm:pres-universal），二者都保持$G$中命名的元素。令
$$ Q = \{ \alpha(r) : r \in R \} \cup \{ t^{-1}\alpha(\beta(t)) : t \in T \} , $$ {#eq:wmet-new-relators}
且令$N$为$Q$在$F(T)$中的正规闭包。令$M$为$F(T) \to G$的核。$Q$中的每个元素都对应$1$，所以$N \subseteq M$。

对于另一个包含关系，令$w \in M$。模 $N$，每个字母 $t$ 都等于 $\alpha(\beta(t))$，所以 $w$ 等于 $\alpha(\beta(w))$。词 $\beta(w)$ 在$G$中等于$1$，所以它是形如$r^{\pm 1}$的元素（其中$r \in R$）的共轭的乘积。于是$\alpha(\beta(w))$也是形如$\alpha(r)^{\pm 1}$的元素的共轭的乘积，而这些元素属于$N$。所以$w \in N$，从而$M = N$。

$Q'$的正规闭包也是$M$。所以这有限多个$q \in Q$中的每一个，都是$Q'$中元素的共轭及其逆元的有限乘积。设$Q''$为这些乘积中出现的$Q'$中的元素构成的有限集。则$Q$属于$Q''$的正规闭包，而这个正规闭包包含于$M$。所以它是$M$。对于最后一句话，取$Q' = M \setminus \{ 1 \}$。
:::

有限生成群未必是有限呈现的。@sec:wmet-gallery介绍了灯工群，它有两个生成元，第 6 章证明了它没有有限呈现。

::: check chk:wmet-loops
1. 在$\langle x, y \mid [x, y] \rangle$的凯莱复形中，一条给定的边属于多少个圆盘的边界？
2. 这个表示$\langle a \mid a^5 \rangle$的凯莱复形有多少个顶点、多少条边和多少个圆盘？
3. 从$g$出发、读取关系式 $r$ 的前$i$个字母 $r_i$ 的路径终止于何处？从那里出发，$r$的剩余部分又通向何处？
4. 利用@eq:wmet-new-relators中的关系式，从$\mathbb{Z} = \langle a \mid \varnothing \rangle$过渡到生成元$T = \{ u, v \}$，其中$u = a^2$，$v = a^3$，$a = u^{-1}v$。
:::
