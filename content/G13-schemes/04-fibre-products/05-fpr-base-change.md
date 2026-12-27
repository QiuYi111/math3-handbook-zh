---
title: 基变换
---

## 新的底

在乘积$X \times_S Y$中，两个因子地位相同。通常我们把它们赋予不同的角色。我们把$X$作为关注的对象，用另一个因子来改变基。

::: definition def:fpr-base-change (基变换)
设$X$是一个$S$-方案，$S' \to S$是一个态射。**方案$X$到$S'$的基变换**是$S'$-方案$X_{S'} = X \times_S S'$，以第二个投影为结构态射。当$S' = \operatorname{Spec} A$时，记作$X_A$。一个$S$-态射$u : X \to Y$给出$S'$-态射$u_{S'} = u \times \mathrm{id}_{S'} : X_{S'} \to Y_{S'}$。
:::

::: lean def:fpr-base-change
:::

设$T$为一个$S'$-方案。一个$S'$-态射$T \to X_{S'}$是由一个$S$-态射$T \to X$和结构态射$T \to S'$构成的。所以
$$ \operatorname{Hom}_{S'}(T, X_{S'}) = \operatorname{Hom}_S(T, X) . $$ {#eq:fpr-base-change}
基变换与$X$在$S'$-概形中取值的点相同。对由方程给出的$S$-概形，$X_{S'}$由同样的方程给出。事实上，对$X = \operatorname{Spec} R[x_1, \dots, x_n]/(F_1, \dots, F_r)$和$R \to R'$，由@thm:tnsm-right-exact可得$X_{R'} = \operatorname{Spec} R'[x_1, \dots, x_n]/(F_1, \dots, F_r)$。

::: example ex:fpr-three-changes (基变换的三种用途)
1. *模$p$约化。* 对$\mathbb{Z}$上的方案$X$，基变换$X_{\mathbb{F}_p}$是$p$处的纤维。复合$m$对应的环$\mathbb{Z}/m$也给出一个基变换$X_{\mathbb{Z}/m}$，但它不是纤维。对圆$C$，方案$C_{\mathbb{Z}/6}$是$C_{\mathbb{F}_2}$与$C_{\mathbb{F}_3}$的不交并。方案$C_{\mathbb{Z}/4}$与$C_{\mathbb{F}_2}$有相同的点，但函数更多。
2. *域的扩张。* 对域$k$上的方案$X$，以及$k$上的扩张域$K$，我们得到$X_K$。对$k$的有限伽罗瓦扩张$K$，伽罗瓦群通过第二个因子作用在$X_K$上。投影$X_K \to X$不区分一个点属于哪个共轭。对$k = \mathbb{R}$，$\mathbb{A}^1_{\mathbb{R}}$中剩余域为$\mathbb{C}$的点上方有两个点：$z$和$\bar z$。
3. *两个纤维。* 设$R$是离散赋值环，极大理想为$(\pi)$，剩余域为$\kappa$，分式域为$K$。方案$\operatorname{Spec} R$有两个点。因此，一个$R$-方案$X$有两个纤维：*一般纤维*$X_K$，它是开子方案；以及*特殊纤维*$X_\kappa$。
:::

特殊纤维可能取决于方程，而不只取决于一般纤维。

::: example ex:fpr-two-models (两个族，同一个一般纤维)
设$R = \mathbb{Z}_{(5)}$、$X = \operatorname{Spec} R[x, y]/(xy - 1)$和$X' = \operatorname{Spec} R[x, y]/(xy - 5)$。在$\mathbb{Q}$上，代换$y \mapsto 5y$给出一般纤维的同构。$X$的特殊纤维是$\mathbb{F}_5$上的直线去掉一个点。$X'$的特殊纤维是曲线$xy = 0$，即两条直线。所以，$\mathbb{Q}$上的一条曲线没有“那个”模$5$约化。必须先选择方程，也就是选择一个以它为一般纤维的$\mathbb{Z}_{(5)}$上的方案。
:::

## 在基变换下保持的性质

如果对每个具有该性质的$X \to S$和每个$S' \to S$，态射$X_{S'} \to S'$都具有该性质，我们就说这个态射性质*在基变换下保持*。这样的性质从$X \to S$传递到所有纤维。如果一个万有对象具有该性质，那么由它产生的所有对象都具有该性质。下表汇总了本卷的结论。

| $X \to S$的性质 | 是否保持 | 位置 |
| --- | --- | --- |
| 满射 | 是 | @exr:fpr-surjective |
| 单射 | 否 | @exr:fpr-universally-injective |
| 开浸入 | 是 | @ex:fpr-open-intersection |
| 闭浸入 | 是 | @prop:fpr-immersions |
| 拟紧、仿射、有限型、有限 | 是 | 第五章 |
| 分离、恰当 | 是 | 第六章 |
| 光滑 | 是 | 第十章 |
| 平坦 | 是 | 第十一章 |
| 所有纤维约化 | 否 | @ex:fpr-fields |
| 所有纤维不可约或连通 | 否 | @sec:fpr-geometric |

最后两行并不是基变换概念的缺陷。它们说明，“约化”和“不可约”不是族的正确条件。@sec:fpr-geometric给出了正确的条件。

链$S'' \to S' \to S$给出$(X_{S'})_{S''} = X_{S''}$，因为两者同为$X$在$S''$-方案中取值的点。这是拉回方块的粘合（@prop:lim-pasting）。特别地，$X_{S'}$在$s' \in S'$上的纤维仅取决于$X$在$s'$的像$s$上的纤维，以及扩张$\kappa(s) \to \kappa(s')$（@exr:fpr-pasting）。

::: check chk:fpr-base-change
1. 设$X = \operatorname{Spec}\mathbb{Z}[x]/(x^2 - 5)$。求$X_{\mathbb{F}_5}$、$X_{\mathbb{Z}/25}$和$X_{\mathbb{Q}}$。其中哪些是约化的？
2. 设$U \subseteq S$为开集，$S' \to S$是像落在$U$中的态射。比较$X_{S'}$与$(X_U)_{S'}$。
3. 再给出一个$\mathbb{Z}_{(5)}$上的方案，使其一般纤维同构于@ex:fpr-two-models中的纤维，且其特殊纤维不约化。
:::
