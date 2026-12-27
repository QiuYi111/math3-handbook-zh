---
title: 利用全等三角形
---

我们现在有三种判定方法：SAS、ASA 和 SSS。接下来章节中的大多数证明都以相同方式使用它们。要证明两条线段或两个角相等，先找出包含它们的两个三角形，证明这两个三角形全等，然后直接得出相应部分相等。

::: remark rem:cgr-method (用全等三角形证明的方法)
1. 找出两个包含你想证明相等的两部分的三角形。在图上标出它们。
2. 写出顶点的对应关系。你需要匹配的两部分必须是对应部分。
3. 找出三对相等的部分，使它们满足 SAS、ASA 或 SSS。为每一对给出理由：已知条件、公共边、对顶角，或前面已证明的事实。
4. 写出全等关系，顶点按对应顺序排列，并说明所用的判定方法。
5. 读出你需要的部分。
:::

两个三角形共有的边与它自身相等。这个简单的事实常为许多证明提供三对条件中的一对，如 @cor:cgr-isosceles-half 中所示。接下来两个例子使用 @fig:cgr-examples 中的图。

::: figure fig:cgr-examples {fig=s16-cgr-examples width=0.83}
(a) 风筝形 $ABCD$，其中 $AB = AD$ 和 $CB = CD$，以及它的对角线 $AC$。(b) 三角形 $ABC$，其中 $AB = AC$，点 $D$ 在 $AB$ 上、点 $E$ 在 $AC$ 上，且 $AD = AE$，以及线段 $BE$ 和 $CD$。
:::

::: example ex:cgr-kite
在 @fig:cgr-examples (a) 中，$AB = AD$ 且 $CB = CD$。证明 $\angle ABC = \angle ADC$，并证明对角线 $AC$ 平分角 $\angle BAD$。

角 $\angle ABC$ 和 $\angle ADC$ 位于三角形 $ABC$ 和 $ADC$ 中。对应关系为 $A \to A$、$B \to D$、$C \to C$，因此 $B$ 和 $D$ 对应。

| 命题 | 理由 |
| --- | --- |
| 1. $AB = AD$ | 已知 |
| 2. $BC = DC$ | 已知 |
| 3. $CA = CA$ | 同一条线段 |
| 4. $\triangle ABC \cong \triangle ADC$ | 由 SSS，@thm:cgr-sss，依据 1、2 和 3 |
| 5. $\angle ABC = \angle ADC$ | 第 4 步的对应部分 |
| 6. $\angle BAC = \angle DAC$ | 第 4 步的对应部分 |

第 6 行说明 $AC$ 平分 $\angle BAD$。同样，$\angle BCA = \angle DCA$，所以 $AC$ 也平分 $\angle BCD$。
:::

证明也可以用句子来书写。它必须给出相同的原因，但可以合并步骤，并省略编号。下一个例子采用这种形式。图中的三角形相互重叠，这使得它们更难看清。

::: example ex:cgr-overlap
在 @fig:cgr-examples (b) 中，$AB = AC$ 且 $AD = AE$。证明 $BE = CD$。

线段$BE$是三角形$ABE$的一条边，而$CD$是三角形$ACD$的一条边。这两个三角形重叠，且在$A$处有共同的角。对应关系为$A \to A$、$B \to C$、$E \to D$，因此$BE$对应于$CD$。

证明。在三角形 $ABE$ 和 $ACD$ 中，由已知可得 $AB = AC$ 和 $AE = AD$。角 $\angle BAE$ 就是角 $\angle CAD$，因为 $E$ 在射线 $AC$ 上，$D$ 在射线 $AB$ 上。这个角是这两对边的夹角。所以由 SAS 得 $\triangle ABE \cong \triangle ACD$，对应边 $BE$ 和 $CD$ 相等。
:::

## 两种不能用的判定

还有另外两种由三个部分组成的组合：两边和一个不在它们之间的角（SSA），以及三个角（AAA）。这两种都不能作为判定方法。

::: pitfall pit:cgr-ssa (SSA 不能作为判定方法)
两边和一个不在它们之间的角不能确定一个三角形。在 @fig:cgr-ssa 中，三角形 $ABC$ 和 $ABC'$ 有公共边 $AB$，在 $A$ 处有公共的角，且 $BC = BC'$。但它们不全等：边 $AC$ 比边 $AC'$ 长。以 $B$ 为圆心、半径为 $BC$ 的圆，与从 $A$ 出发的射线交于两点，每一个点都给出一个三角形。所以证明中不能使用“SSA”。使用 SAS 之前，要检查这个角是否夹在两边之间。
:::

::: figure fig:cgr-ssa {fig=s16-cgr-ssa width=0.57}
三角形$ABC$和$ABC'$有两边及一个不夹在它们之间的角相等，但它们不全等。
:::

三个角也不行。把一个三角形按比例系数 2 放大，见 S12 第 6 章。角保持不变，边扩大为原来的两倍，所以这两个三角形角度相等但不全等。角度相等只能得到相同的形状，第 6 章证明这样的形状相似。第 3 章证明 AAS 判定：两个角和一个不在它们之间的边。第 4 章证明直角三角形的 RHS 判定：斜边和另一条边。RHS 是 SSA 中确实成立的一种情形，因为已知的角是直角。

## 一个依赖于图形的证明

这些判定是正确的，下面证明的每一步也都使用了正确的判定。然而，它却证明了一个错误的命题。在读到这个陷阱的结尾之前，请找出错误。

::: pitfall pit:cgr-all-isosceles (每个三角形都是等腰三角形)
这里是一个“证明”：每一个三角形$ABC$都有$AB = AC$。看图@fig:cgr-all-isosceles(a)。设角$\angle A$的平分线与边$BC$的垂直平分线相交于点$P$。这里$D$是$BC$的中点，$E$和$F$分别是点$P$向直线$AB$和$AC$所作的垂足。

1. 三角形 $AEP$ 和 $AFP$ 有 $\angle EAP = \angle FAP$，在 $E$ 和 $F$ 处是直角，且有公共边 $AP$。由 AAS（第 3 章）可知它们全等，所以 $AE = AF$ 和 $PE = PF$。
2. 三角形$PDB$和$PDC$有$DB = DC$，在$D$处为直角，且边$PD$相同。根据SAS准则，它们全等，所以$PB = PC$。
3. 三角形 $PEB$ 和 $PFC$ 在 $E$ 和 $F$ 处是直角，$PB = PC$ 且 $PE = PF$。由 RHS（第 4 章）可知它们全等，所以 $EB = FC$。
4. 所以 $AB = AE + EB = AF + FC = AC$。

错误出在图上。如果图形画得准确，如@fig:cgr-all-isosceles(b)所示，那么点$P$就会落在三角形外面。一个垂足落在三角形的一条边上，另一个垂足落在这条边的延长线上。这里，点$F$在$A$与$C$之间，但点$E$在$B$之外。因此，$AC = AF + FC$，而$AB = AE - EB$。第1步到第3步正确，第4步错误。如果$AB \ne AC$，那么这种情况总会发生。原因要用到圆：点$P$在过$A$、$B$和$C$的圆上，第八章给出了相关方法。证明中不能直接从图形判断哪个点在另两个点之间。每个“在……之间”的断言，都必须依据公理给出理由。
:::

::: figure fig:cgr-all-isosceles {fig=s16-cgr-all-isosceles width=0.9}
错误证明：所有三角形都是等腰三角形。（a）通常画出的图形，点$P$在三角形内。（b）同样的构造，如果画得准确：$P$在三角形外，位于$BC$下方；$F$在边$AC$上；$E$在直线$AB$上，位于$B$之外。
:::

::: check chk:cgr-using
1. 在@fig:cgr-examples(a)中，哪个测试表明$\triangle ABC \cong \triangle ADC$？哪一对边是公共边？
2. 两个三角形有$PQ = XY$、$QR = YZ$和$\angle P = \angle X$。你能得出它们全等吗？
3. 在@pit:cgr-all-isosceles的错误证明中，哪一步失败了，为什么？
:::
