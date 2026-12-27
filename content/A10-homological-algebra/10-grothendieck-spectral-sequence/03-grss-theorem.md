---
title: 复合函子的导函子
---

## 定理

::: theorem thm:grss-grothendieck (格罗滕迪克谱序列) {lean="none: Mathlib has no the Grothendieck spectral sequence"}
设$F\colon \mathcal{A} \to \mathcal{B}$和$G\colon \mathcal{B} \to \mathcal{C}$是阿贝尔范畴之间的左正合函子，且$\mathcal{A}$和$\mathcal{B}$都有足够多的单射对象。假设$F$将单射对象映为$G$-无环对象。对$\mathcal{A}$中的每个对象$A$，存在一个第一象限谱序列，
$$ E_2^{p,q} = (R^pG)(R^qF(A)) \Rightarrow R^{p+q}(GF)(A) , $$ {#eq:grss-grothendieck}
从第$2$页起，它对$A$是自然的。
:::

::: proof
设$A \to I$为单射分解。我们将@thm:grss-hyperderived应用于函子$G$和复形$C = F(I)$（位于$\mathcal{B}$中，且对$p < 0$有$C^p = 0$）。

*第一个谱序列。* 这里${}^{I}E_2^{p,q} = H^p(R^qG(F(I)))$。每个$F(I^p)$都是$G$-无环的，所以当$q > 0$时它是$0$。当$q = 0$时它是$H^p(GF(I)) = R^p(GF)(A)$。只剩一行，所以$R^nG(F(I)) \cong R^n(GF)(A)$。

*第二个谱序列。* 这里${}^{II}E_2^{p,q} = (R^pG)(H^q(F(I))) = (R^pG)(R^qF(A))$。它的极限是$R^{p+q}G(F(I))$，由第一步可知它就是$R^{p+q}(GF)(A)$。

态射$A \to A'$提升为态射$I \to I'$，且该提升在同伦意义下是唯一的。因此$F(I) \to F(I')$在同伦意义下也是唯一的，自然性则由@thm:grss-hyperderived中的自然性得出。
:::

这就是**格罗滕迪克谱序列**[@grothendieck1957]。证明见@fig:grss-two-pages。已知其中一页很小，另一页就是我们想要的那一页。两者有相同的极限。

::: figure fig:grss-two-pages {fig=a10-grss-two-pages width=0.95}
复形$F(I)$的两个第二页。左：函子$G$在$F(I^p)$上没有高阶导函子，所以只有行$q = 0$，而且它就是极限。右：对象$(R^pG)(R^qF(A))$填满象限。
:::

如何检验这个假设？如果$F$有正合的左伴随，那么由@prop:resl-adjoint，$F$将单射对象映为单射对象。在所有应用中，我们都以此作为理由。

若$F$正合，则只有行$q = 0$，且$R^n(GF)(A) \cong (R^nG)(F(A))$。若$G$正合，则只有列$p = 0$，且$R^n(GF)(A) \cong G(R^nF(A))$。这又是@prop:drvf-exact-composite。例如，$\operatorname{Coind}_H^G$正合，它的左伴随，即到$H$的限制，也正合。由于$(\operatorname{Coind}_H^GB)^G = B^H$，我们得到 Shapiro 引理。

## 边缘与五项

::: proposition prop:grss-edges (左下角) {lean="none: the statement uses the Grothendieck spectral sequence, which Mathlib does not have"}
在@thm:grss-grothendieck的情形下，设$F$将单射对象映为单射对象。

1. 边态射$R^n(GF)(A) \to G(R^nF(A))$是映射$H^n(GF(I)) \to G(H^n(F(I)))$，它把上循环$z \in G(Z^n(F(I)))$的类映为它在$Z^n(F(I)) \to H^n(F(I))$下的像。
2. 设$F(A) \to J$为单射分解，设$\varphi\colon J \to F(I)$是复形态射，它在$F(A)$上延拓恒等映射。边态射$(R^nG)(FA) \to R^n(GF)(A)$是$H^n(G(\varphi))$。
3. 序列
$$ 0 \to (R^1G)(FA) \to R^1(GF)(A) \to G(R^1F(A)) \xrightarrow{\ d_2\ } (R^2G)(FA) \to R^2(GF)(A) $$ {#eq:grss-five-term}
是精确的。这里$d_2$是精确序列$0 \to B^1 \to Z^1 \to R^1F(A) \to 0$和$0 \to FA \to F(I^0) \to B^1 \to 0$中两个连接态射的复合，其中$B^1$和$Z^1$是$F(I)$的边界和上同调循环。
:::

::: proof
设$K$是$F(I)$的 Cartan-Eilenberg 分解，其部分为$J_B$、$J_Z$和$J_H$。我们把$\mathcal{C}$的对象写成元素形式。$G(K^{p',q'})$的元素属于第二滤过的层$q'$。

*第一部分.* 兰兰在$G(K^{n,0})$中的$\eta(z)$代表$z$在$H^n(\operatorname{Tot}(G(K)))$中的类。它位于第$0$层。它在${}^{II}E_2^{0,n}$中的类就是它在$G(J_H^{n,0})$中的像。根据$\eta$的定义，这是$z$在$G(H^n(F(I)))$中的像。

*第二部分.* 因为$B^0(F(I)) = 0$，复形$J = J_H^{0,\bullet}$是$F(A)$在列$K^{0,\bullet}$中的单射分解。在它上面$d_I = 0$，所以包含映射$J \to \operatorname{Tot}(K)$是复形态射。函子$G$由此得到边态射。$\varphi$与$\eta\colon F(I) \to \operatorname{Tot}(K)$的复合是另一个态射$J \to \operatorname{Tot}(K)$。两者在$F(A)$上一致，所以由@prop:resl-qis-hom，它们同伦。

*第三部分.* 这个序列是@eq:spsq-five-term。令$x \in G(R^1F(A))$，把它看作$G(J_H^{1,0})$中满足$d_{II}x = 0$的元素。在$x$上取$z \in G(J_Z^{1,0})$。于是$d_{II}z \in G(J_B^{1,1})$，它表示在$x$处的第一个连接态射。取$w \in G(K^{0,1})$，满足$d_Iw = d_{II}z$。于是$d_{II}w \in G(J_Z^{0,2})$，它表示第二个连接态射。在总复形中，
$$ D(z + w) = d_Iz - d_{II}z + d_Iw + d_{II}w = d_{II}w . $$
元素$z + w$位于层$0$中，其类为$x$，它的微分位于层$2$。因此$d_2x$是$d_{II}w$的类。
:::

第1部分和第3部分的证明只用到一点：$F$把单射对象映为$G$-零调对象。第2部分需要更强的假设，以保证$\varphi$存在。

## 左导出函子

对于右正合函子，我们转到对偶范畴。设$F$和$G$右正合，设$\mathcal{A}$和$\mathcal{B}$有足够的投射对象，且$F$把投射对象映为$G$-零调对象。则
$$ E^2_{p,q} = (L_pG)(L_qF(A)) \Rightarrow L_{p+q}(GF)(A) , \qquad d^r\colon E^r_{p,q} \to E^r_{p-r,\,q+r-1} , $$ {#eq:grss-left}
低次数的五项构成正合列
$$ L_2(GF)(A) \to (L_2G)(FA) \xrightarrow{\ d^2\ } G(L_1F(A)) \to L_1(GF)(A) \to (L_1G)(FA) \to 0 . $$ {#eq:grss-left-five}

::: check chk:grss-theorem
1. 设$R^qF(A) = 0$对$q \geq 2$成立。你能得到哪个长正合列？
2. 设$A$是$F$-零调的。证明$R^n(GF)(A) \cong (R^nG)(FA)$。
3. 设$\mathcal{B}$为域上的向量空间范畴。为何函子$G$在$\mathcal{B}$上用不了谱序列？
:::
