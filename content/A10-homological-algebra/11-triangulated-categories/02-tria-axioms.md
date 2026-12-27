---
title: 公理
---

## 三角形

设$\mathcal{T}$是带有加法自同构$X \mapsto X[1]$的加法范畴，该自同构称为*移位*。对于$n \in \mathbb{Z}$，其幂为$X \mapsto X[n]$。一个*三角形*$(u, v, w)$是如下序列
$$ X \xrightarrow{\ u\ } Y \xrightarrow{\ v\ } Z \xrightarrow{\ w\ } X[1] . $$ {#eq:tria-triangle}
我们称$Z$为它的*第三对象*。到第二个三角形$(u', v', w')$的态射是由$X \to X'$、$Y \to Y'$和$Z \to Z'$组成的三元组$(a, b, c)$，满足$bu = u'a$、$cv = v'b$和$a[1]w = w'c$。

::: definition def:tria-triangulated (三角范畴)
一个**三角范畴**是带有移位和一类三角形（称为**特殊三角形**）的加法范畴$\mathcal{T}$，且满足四条公理。

- **TR1.** 与特殊三角形同构的三角形是特殊的。三角形$X \xrightarrow{1} X \to 0 \to X[1]$是特殊的。每个态射$u\colon X \to Y$都是某个特殊三角形的第一个态射。
- **TR2.** 三角形$(u, v, w)$是特殊的，当且仅当$(v, w, -u[1])$是特殊的。
- **TR3.** 设$(u, v, w)$和$(u', v', w')$是特殊的，且$a$和$b$满足$bu = u'a$。那么存在$c$，使得$(a, b, c)$是三角形间的态射。
- **TR4.** 设$u\colon X \to Y$和$v\colon Y \to Z$分别属于特殊三角形
$$ X \xrightarrow{u} Y \xrightarrow{i} P \xrightarrow{p} X[1], \qquad Y \xrightarrow{v} Z \xrightarrow{j} Q \xrightarrow{q} Y[1], \qquad X \xrightarrow{vu} Z \xrightarrow{k} R \xrightarrow{r} X[1] . $$ {#eq:tria-three}
那么存在$f\colon P \to R$和$g\colon R \to Q$，使得
$$ fi = kv, \qquad rf = p, \qquad gk = j, \qquad qg = u[1]\,r , $$ {#eq:tria-octahedron}
使得三角形$P \xrightarrow{f} R \xrightarrow{g} Q \xrightarrow{i[1]q} P[1]$是特殊的。
:::

::: lean def:tria-triangulated
:::

TR4 是 **八面体公理**。@fig:tria-triangle展示了一个由 TR2 旋转得到的三角形，@fig:tria-fill展示了 TR3。

::: figure fig:tria-triangle {fig=a10-tria-triangle width=0.95}
一个特殊三角形及其旋转。左图：三角形，其中标出的箭头$w$指向$X[1]$。右图：同一组对象在螺旋上。三步绕一圈，移位增加$1$。三个相邻箭头构成一个特殊三角形，连同 TR2 中的符号。
:::

::: figure fig:tria-fill {fig=a10-tria-fill width=0.85}
公理 TR3：左方格可交换，该公理给出一个箭头$c$，使得另外两个方格可交换。它没有说$c$是唯一的。
:::

TR4 说明什么？若$X \subseteq Y \subseteq Z$是向量空间，则$P = Y/X$、$Q = Z/Y$和$R = Z/X$。第四个三角形说明$(Z/X)/(Y/X) \cong Z/Y$，即第三同构定理（@fig:tria-quotients）。在$\mathcal{T}$中，三角形的第三个对象替换了商。六个对象是正八面体的顶点（@fig:tria-octahedron）。

::: figure fig:tria-octahedron {fig=a10-tria-octahedron width=0.9}
$u$与$v$的正八面体。标出的箭头指向移位$1$。八个面中有四个是区分三角形，已被着色。其余四个面可交换：$u$与$v$的面，$rf = p$与$gk = j$的面，以及定义$Q \to P[1]$的面。另外两个等式比较从$Y$到$R$的两条路径，以及从$R$到$Y[1]$的两条路径。
:::

::: figure fig:tria-quotients {fig=a10-tria-quotients width=0.85}
三个嵌套的子空间，维数分别为$2$、$3$和$5$。每行标出一个子商空间。$R = Z/X$的基是$P = Y/X$的基接$Q = Z/Y$的基。
:::

## 初步推论

::: proposition prop:tria-composites (复合为零)
在区分三角形中，$vu = 0$、$wv = 0$和$u[1]w = 0$。
:::

::: lean prop:tria-composites
:::

证明见@exr:tria-composites。

::: proposition prop:tria-long-exact (长正合序列)
设$(u, v, w)$为区分三角形，设$W$是$\mathcal{T}$中的一个对象。阿贝尔群序列
$$ \cdots \to \operatorname{Hom}(W, X[n]) \to \operatorname{Hom}(W, Y[n]) \to \operatorname{Hom}(W, Z[n]) \to \operatorname{Hom}(W, X[n+1]) \to \cdots $$ {#eq:tria-hom-out}
$$ \cdots \to \operatorname{Hom}(X[n+1], W) \to \operatorname{Hom}(Z[n], W) \to \operatorname{Hom}(Y[n], W) \to \operatorname{Hom}(X[n], W) \to \cdots $$ {#eq:tria-hom-into}
正合。
:::

::: proof
由 TR2，序列的每一处都是另一个区分三角形的中间位置。符号既不改变核也不改变像。所以我们只需在$\operatorname{Hom}(W, Y)$和$\operatorname{Hom}(Y, W)$处验证正合性。复合为零由$0$经@prop:tria-composites得到。

设$b\colon W \to Y$满足$vb = 0$。由 TR1 和 TR2，三角形$W \to 0 \to W[1] \xrightarrow{-1} W[1]$是区分的，$(v, w, -u[1])$也是区分的。由于$vb = 0$，TR3 给出从第一个到第二个的态射，始于$b$和$0\colon 0 \to Z$。它的第三部分$c\colon W[1] \to X[1]$满足$-u[1]c = -b[1]$。所以$b = u\,c[-1]$。

设$b\colon Y \to W$满足$bu = 0$。由 TR1 和 TR2，三角形$0 \to W \xrightarrow{1} W \to 0$是区分的。TR3 结合$X \to 0$和$b$给出一个$c\colon Z \to W$，满足$cv = b$。
:::

::: lean prop:tria-long-exact
:::

::: proposition prop:tria-five (第三个对象)
1. 设$(a, b, c)$为区分三角形的态射。若$a$和$b$是同构，则$c$也是同构。
2. 区分三角形$u$的第三个对象在同构意义下唯一。
3. 在区分三角形中，$u$是同构当且仅当$Z = 0$。
:::

::: proof
1. 应用$\operatorname{Hom}(W, -)$。由@prop:tria-long-exact和五引理（@thm:chcx-five），对每个$W$，$\operatorname{Hom}(W, c)$是双射。所以由@thm:yon-embedding，$c$是同构。
2. TR3 结合$a = 1$和$b = 1$给出两个这样的三角形之间的态射，且第 1 部分适用。
3. 若$Z = 0$，则对每个$W$，由@eq:tria-hom-out知$\operatorname{Hom}(W, u)$是双射。若$u$是同构，则$(1, u)$可扩展为从$1_X$的三角形到$(u, v, w)$的态射，并由第 1 部分得到$0 \cong Z$。
:::

::: lean prop:tria-five
:::

第 2 部分中的同构不唯一，因为 TR3 中的$c$不唯一。@sec:tria-limits表明这是真正的损失。

::: proposition prop:tria-mono-splits (每个单态都分裂) {lean="none: this library has not stated the retraction and the section yet"}
对于区分三角形$(u, v, w)$，以下条件等价：$u$是单态；$w = 0$；存在$r\colon Y \to X$满足$ru = 1$；存在$s\colon Z \to Y$满足$vs = 1$。
:::

证明见@exr:tria-mono-splits。再由@exr:tria-split得$Y \cong X \oplus Z$。所以既是阿贝尔又是三角范畴的范畴是半单的（@exr:tria-semisimple）。

::: check chk:tria-axioms
1. 将$X \to 0 \to X[1] \xrightarrow{1} X[1]$向后转一步，会得到什么三角形？
2. 在 TR4 中，设$v$是同构。那么$Q$、$f$和$g$是什么？
3. 设$\operatorname{Hom}(W, X[n]) = 0$对所有$n$成立。@prop:tria-long-exact对$Y$和$Z$说明了什么？
:::
