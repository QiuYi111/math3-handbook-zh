---
title: Mayer-Vietoris 和极限
---

## 拉回方形的序列

设$f\colon B \to D$和$g\colon C \to D$是两个复形态射，考察由$p\colon P \to B$和$q\colon P \to C$给出的$P$的拉回（@def:lim-pullback）。它在每个次数上逐次计算，即为下列映射的核：
$$ (f, -g)\colon B \oplus C \to D, \qquad (b, c) \mapsto fb - gc . $$ {#eq:lexh-difference}

::: proposition prop:lexh-mayer-vietoris (Mayer–Vietoris（迈耶–维托里斯）序列) {lean="none: the proof is long and is left to a later pass"}
设由$p\colon P \to B$、$q\colon P \to C$、$f\colon B \to D$和$g\colon C \to D$构成的正方形是阿贝尔范畴中复形的拉回正方形，且@eq:lexh-difference是满射。

1. 有一个长正合序列
$$ \cdots \to H^i(P) \xrightarrow{(p,\, q)} H^i(B) \oplus H^i(C) \xrightarrow{(f,\, -g)} H^i(D) \xrightarrow{\ \delta\ } H^{i+1}(P) \to \cdots . $$ {#eq:lexh-mayer-vietoris}
如果$fb - gc$是$D$中的上循环，则$\delta$把它的类映射到满足$pw = db$和$qw = dc$的$w$的类。
2. 如果$f$是满射且是准同构，则$q\colon P \to C$也是。
:::

::: proof
第一部分中，$0 \to P \to B \oplus C \to D \to 0$是复形的短正合序列，且$H^i$是可加的。公式为@prop:lexh-delta-formula，其中提升为$(b, c)$。

第二部分中，设$c\colon X \to C^i$。由于$f$是满射，经过一个覆盖后$gc = fb$，且$(b, c)$通过$P$分解。因此$q$是满射。满足$qw = 0$的态射$w$→$P$，与满足$fb = 0$的态射$b$→$B$相同，所以$\ker q \cong \ker f$。由$f$的长正合序列，复形$\ker f$是无环的。由$q$的长正合序列，$q$是拟同构。
:::

当$f$或$g$是满射时，该假设成立。对于复形$K$的两个子复形$A'$和$A''$，且$D = A' + A''$和$P = A' \cap A''$时，该假设也成立。正是这种情况使该序列得名。@fig:lexh-square展示了该正方形及其长正合序列。

::: figure fig:lexh-square {fig=a10-lexh-square width=0.95}
左：复形的拉回正方形。右：其长正合序列。到$H^i(D)$的态射是正方形中两个态射之差，彩色的$\delta$导向$P$的下一个次数。
:::

::: example ex:lexh-circle (由两个弧组成的圆)
设$K$为去掉面的三角形的链复形。它有顶点$v_0, v_1, v_2$、边$e_{01}, e_{12}, e_{02}$，以及$d(e_{jk}) = v_k - v_j$。设$A'$为由$e_{01}$、$e_{12}$和所有顶点构成的子复形，设$A''$为由$e_{02}$、$v_0$和$v_2$构成的子复形。每个都是一条路径，其同调在次数$0$处为$\mathbb{Z}$。我们有$A' + A'' = K$，且$A' \cap A''$由$v_0$和$v_2$组成。因此序列为
$$ 0 \to H_1(K) \xrightarrow{\ \delta\ } \mathbb{Z}^2 \to \mathbb{Z} \oplus \mathbb{Z} \to H_0(K) \to 0, \qquad (x, y) \mapsto (x + y,\ x + y) . $$
中间映射的核由$v_2 - v_0$生成，所以$H_1(K) \cong \mathbb{Z}$，且$H_0(K) \cong \mathbb{Z}$。循环$z = e_{01} + e_{12} - e_{02}$等于$b - c$，其中$b = e_{01} + e_{12}$在$A'$中，$c = e_{02}$在$A''$中。于是$db = dc = v_2 - v_0$，所以$\delta[z] = [v_2 - v_0]$。
:::

## 合成的辫子

复形的两个单态射$A \to B \to C$有三个商。因此我们有四个短正合序列和四个长正合序列。六族群中的每一族都出现在其中两个序列中。

::: proposition prop:lexh-triple (三重复形的序列) {lean="none: the proof is long and is left to a later pass"}
设$A \to B \to C$是阿贝尔范畴中复形的单态射。

1. 序列$0 \to B/A \to C/A \to C/B \to 0$是正合的。其连接态射$H^i(C/B) \to H^{i+1}(B/A)$是连接态射$H^i(C/B) \to H^{i+1}(B)$与态射$H^{i+1}(B) \to H^{i+1}(B/A)$的复合。
2. $A \to B$、$A \to C$、$B \to C$和$B/A \to C/A$的长正合序列构成@fig:lexh-braid的辫子，其中每个三角形和每个正方形都可交换。
:::

证明是@exr:lexh-triple。每一个可交换项都使用了@prop:lexh-natural，因此没有符号。

::: figure fig:lexh-braid {fig=a10-lexh-braid width=0.95}
两个单态射的辫子$A \to B \to C$。四种线型各对应一个长正合序列。每个群都出现在其中两个上。
:::

辫子在第11章再次出现，作为八面体公理，其中商群变为锥体。

## 滤过余极限

设$J$是小滤过范畴（@def:lim-filtered），并设$j \mapsto C_j$是从$J$到环$R$上模的复形范畴的函子。余极限在每个次数上取。

::: proposition prop:lexh-filtered (上同调与滤过余极限) {lean="none: the proof is long and is left to a later pass"}
设$J$是小滤过范畴，$R$是一个环。

1. 若对每个$j$，$A_j \to B_j \to C_j$都是关于$j$自然的$R$-模正合序列，则$\operatorname{colim} A_j \to \operatorname{colim} B_j \to \operatorname{colim} C_j$正合。
2. 对于函子$j \mapsto C_j$→$\mathsf{Ch}(\mathsf{Mod}_R)$，典范同态$\operatorname{colim} H^i(C_j) \to H^i(\operatorname{colim} C_j)$是同构。
3. 对于从$J$到复形短正合序列的函子，长正合序列的余极限是余极限的长正合序列。
:::

证明是 @exr:lexh-filtered。

::: example ex:lexh-telescope (循环群的余极限)
设$C_j$在次数$0$和$1$上等于$\mathbb{Z} \xrightarrow{2^j} \mathbb{Z}$，其中$j \geq 0$，态射$C_j \to C_{j+1}$在次数$0$上为$1$，在次数$1$上为$2$。群$H^1(C_j) = \mathbb{Z}/2^j$通过乘$2$映射到$\mathbb{Z}/2^{j+1}$。在次数$1$上，$\mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{2} \cdots$的余极限是$\mathbb{Z}[1/2]$，其中第$j$个群中的$x$变为$x/2^j$。因此$\operatorname{colim} C_j$是包含映射$\mathbb{Z} \to \mathbb{Z}[1/2]$。它在次数$1$上的上同调是$\mathbb{Z}[1/2]/\mathbb{Z}$，这是$\mathbb{Z}/2^j$的余极限。
:::

极限的表现不同：极限的上同调多出一项，第4章会计算它。

::: check chk:lexh-mayer-vietoris
1. 在@prop:lexh-mayer-vietoris中令$C = 0$。我们得到哪一个长正合序列？
2. 在@ex:lexh-circle中，让$A'$和$A''$互换位置。现在$\delta[z]$是什么？
3. 在@prop:lexh-triple中，令$H^i(B/A) = 0$对所有$i$成立。辫子中哪些群同构？
:::
