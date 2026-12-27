---
title: 节与直接像
---

## 兰兰作为一个同构

这里的所有层都是阿贝尔群层。设$f\colon X \to Y$为一个连续映射。函子$\Gamma(X, -)$和$f_\ast$是左精确的，且在$X$上的层具有足够多的单射层（@thm:resl-sheaves）。因此存在导函子。
$$ \mathbf{R}\Gamma(X, -)\colon \mathsf{D}^+(\mathsf{Sh}(X)) \to \mathsf{D}^+(\mathsf{Ab}), \qquad \mathbf{R}f_\ast\colon \mathsf{D}^+(\mathsf{Sh}(X)) \to \mathsf{D}^+(\mathsf{Sh}(Y)) , $$ {#eq:tdrf-sheaf-functors}
在层 $\mathcal{F}$ 上的上同调 $H^i(X, \mathcal{F})$ 和 $R^if_\ast\mathcal{F}$。如果 $Y$ 是一个点，则这两个函子相同。

::: corollary cor:tdrf-leray (复合函数的直接像) {lean="none: the statement uses the derived direct image of sheaves, which Mathlib does not have"}
对于连续映射$f\colon X \to Y$和$g\colon Y \to Z$，存在一个自然同构$\mathbf{R}(gf)_\ast \cong \mathbf{R}g_\ast \circ \mathbf{R}f_\ast$。特别是
$$ \mathbf{R}\Gamma(Y, \mathbf{R}f_\ast\mathcal{F}) \cong \mathbf{R}\Gamma(X, \mathcal{F}) . $$ {#eq:tdrf-leray}
:::

::: proof
函子$f_\ast$有左伴随函子$f^{-1}$（@thm:shv-image-adjunction）。这个函子是精确的，因为它的 stalk 与给定层的 stalk 相同。所以$f_\ast$将注入层映射为注入层（@prop:resl-adjoint）。现在对注入层的有下界复流形应用@thm:tdrf-composite。
:::

以@thm:tdrf-spectral为依据，可得@thm:grss-leray的Leray谱序列：第$2$页及其极限相同。

::: proposition prop:tdrf-inverse-image (反象与导出直接像) {lean="none: the statement uses the derived direct image of sheaves, which Mathlib does not have"}
在$\mathcal{G}$中$\mathsf{D}(\mathsf{Sh}(Y))$以及$\mathcal{F}$中$\mathsf{D}^+(\mathsf{Sh}(X))$之间存在自然同构
$$ \operatorname{Hom}_{\mathsf{D}(\mathsf{Sh}(X))}(f^{-1}\mathcal{G}, \mathcal{F}) \cong \operatorname{Hom}_{\mathsf{D}(\mathsf{Sh}(Y))}(\mathcal{G}, \mathbf{R}f_\ast\mathcal{F}) . $$ {#eq:tdrf-inverse-image}
:::

::: proof
用由内射层构成、在下方有界的复形$\mathcal{I}$替换$\mathcal{F}$。各次的伴随关系给出$\operatorname{Hom}_{\mathsf{K}}(f^{-1}\mathcal{G}, \mathcal{I}) \cong \operatorname{Hom}_{\mathsf{K}}(\mathcal{G}, f_\ast\mathcal{I})$。$\mathcal{I}$和$f_\ast\mathcal{I}$都是由内射层构成、在下方有界的复形。因此由@thm:dcat-injectives，它们是导出范畴中的态射群。
:::

层没有足够的投射对象（@prop:resl-no-projectives），因此@prop:tdrf-adjoint-pair在这里不适用。其实并不需要：因为$f^{-1}$是正合的。

## 圆及其二重覆盖

::: example ex:tdrf-circle-point (点上的圆)
设$f$是从$S^1$到一点的映射。复形$\mathbf{R}f_\ast\mathbb{Z} = \mathbf{R}\Gamma(S^1, \mathbb{Z})$在次数$0$和$1$处有上同调$\mathbb{Z}$（@prop:drvf-circle）。由@thm:dcat-hereditary，
$$ \mathbf{R}f_\ast\mathbb{Z} \cong \mathbb{Z} \oplus \mathbb{Z}[-1] . $$
所以对这个空间，复形并不比它的上同调群包含更多信息。
:::

::: example ex:tdrf-double-cover (二重覆盖)
设$p\colon S^1 \to S^1$是$z \mapsto z^2$，作用在绝对值为$1$的复数上。一条短弧$V$的原像有两条弧，每条都同胚地映到$V$。因此$H^i(p^{-1}(V), \mathcal{F})$中的类在$i > 0$时，在更小的弧上变成$0$（@prop:drvf-locally-zero）。由@thm:grss-leray，$R^ip_\ast\mathcal{F} = 0$对$i > 0$，且
$$ \mathbf{R}p_\ast\mathcal{F} = p_\ast\mathcal{F}, \qquad H^i(S^1, p_\ast\mathcal{F}) \cong H^i(S^1, \mathcal{F}) . $$ {#eq:tdrf-double-cover}
层$p_\ast\mathbb{Z}$在每条短弧上是$\mathbb{Z}^2$，绕圆一圈会交换这两个分量。常值函数给出子层$\mathbb{Z}$。由$(a, b) \mapsto a - b$，商层$\mathbb{Z}_-$在短弧上是$\mathbb{Z}$，绕一圈会改变符号：
$$ 0 \to \mathbb{Z} \to p_\ast\mathbb{Z} \to \mathbb{Z}_- \to 0 . $$ {#eq:tdrf-cover-sequence}

用两条交于两点的闭弧覆盖圆。在这些弧上$\mathbb{Z}_-$是常值的，且没有高阶上同调。由@prop:drvf-mayer-vietoris-closed，它的上同调就是$\mathbb{Z}^2 \to \mathbb{Z}^2$的上同调：$(a, b) \mapsto (a - b, a + b)$，其中行列式为$2$。所以$H^0(S^1, \mathbb{Z}_-) = 0$和$H^1(S^1, \mathbb{Z}_-) = \mathbb{Z}/2$。@eq:tdrf-cover-sequence的长正合序列以
$$ 0 \to H^1(S^1, \mathbb{Z}) \xrightarrow{\ p^\ast\ } H^1(S^1, \mathbb{Z}) \to \mathbb{Z}/2 \to 0 . $$
所以$p^\ast$是乘以$2$或$-2$，因为该映射绕圆两周。
:::

::: check chk:tdrf-sheaves
1. 设$i\colon Z \to X$是闭子集的包含映射。求$\mathbf{R}i_\ast$，并查阅@eq:tdrf-leray。
2. @eq:tdrf-cover-sequence是否分裂？看$H^0$和$H^1$。
3. 在@eq:tdrf-inverse-image中取$\mathcal{G} = \mathbb{Z}[-n]$。你得到的是哪个同构？
:::
