---
title: 全等是一种匹配
---

在S12中，两个图形全等是指平面中的一个移动——平移、翻转或旋转——能将其中一个图形映射到另一个上。我们的公理并未涉及移动，它们只涉及点、直线、长度和角度。因此，我们需要一个仅使用长度和角度来定义全等三角形的定义。

当一个变换将三角形$ABC$映射到三角形$DEF$时，它会将每个顶点映射到另一个顶点。如果它将$A$映射到$D$，将$B$映射到$E$，并将$C$映射到$F$，那么它就把边$AB$映射到边$DE$，把顶点$A$处的角映射到顶点$D$处的角。因此，这个变换将一个三角形的六个部分与另一个三角形的六个部分一一对应，且每部分的大小与其对应部分相同。我们以此作为定义。

本章$AB = DE$指出线段$AB$和$DE$长度相等，$\angle ABC = \angle DEF$指出两个角的度数相同。当没有其他角共享同一个顶点时，我们写作$\angle A$表示三角形在$A$处的角。

::: definition def:cgr-congruent (全等三角形)
设$ABC$和$DEF$为三角形。当对应部分$A \to D$、$B \to E$、$C \to F$使六个对应部分均相等时，记作$\triangle ABC \cong \triangle DEF$：
$$ AB = DE, \quad BC = EF, \quad CA = FD, \qquad \angle A = \angle D, \quad \angle B = \angle E, \quad \angle C = \angle F. $$
那么这两个三角形全等，两个对应的部分称为对应部分。
:::

符号$\cong$读作“全等”。陈述$\triangle ABC \cong \triangle DEF$比“两个三角形全等”更进一步。字母的顺序表示对应关系：第一个字母对应第一个字母，第二个字母对应第二个字母，第三个字母对应第三个字母。

::: example ex:cgr-read-parts
假设 $\triangle PQR \cong \triangle KLM$。匹配是 $P \to K$、$Q \to L$、$R \to M$。从相同位置的字母对中读出边：$PQ = KL$、$QR = LM$和$PR = KM$。从单个字母中读出角：$\angle P = \angle K$、$\angle Q = \angle L$和$\angle R = \angle M$。不需要图示。名称中包含了全部六个事实。
:::

在图中，相等的边带有相同数量的小刻度，相等的角带有相同数量的弧线。@fig:cgr-matching展示了以这种方式标记的两个三角形。第二个三角形被翻转了，因此对应关系不容易看出。

::: figure fig:cgr-matching {fig=s16-cgr-matching width=0.83}
两个全等三角形。相同数量的刻度表示边相等，相同数量的弧线表示角相等。位于$C$和$P$的角没有标记；它们也相等。
:::

::: example ex:cgr-find-order
匹配@fig:cgr-matching。$A$处的角有一个弧，$Q$处的角也有一个弧，因此$A \to Q$。$B$处的角有两个弧，如同$R$处的角，因此$B \to R$。最后的角对应匹配：$C \to P$。所以我们写出$\triangle ABC \cong \triangle QRP$。检查一条边：$AB$有一个刻度，$QR$也有一个刻度。陈述$\triangle ABC \cong \triangle PQR$会声称$AB = PQ$，而图中这是错误的。
:::

::: pitfall pit:cgr-letter-order (乱序字母)
$\triangle ABC \cong \triangle QRP$和$\triangle ABC \cong \triangle PQR$表达的是不同内容。对于@fig:cgr-matching而言，其中仅有一个为真。用字母顺序错误写成的全等式，在后续每一步都会导致错误的相等部分。先根据标记或理由找出对应关系，然后将字母按正确顺序写出。
:::

你也可以以另一种顺序列出两个三角形的顶点，只要保持对应顶点成对即可。匹配的$A \to Q$、$B \to R$、$C \to P$也可以写作$\triangle BCA \cong \triangle RPQ$或$\triangle QRP \cong \triangle ABC$。下一条说明汇总了这些事实。

::: remark rem:cgr-rules
有三条规则来自定义，因为相等的数满足这些规则。

1. 每一个三角形都与自身全等：$\triangle ABC \cong \triangle ABC$。
2. 如果 $\triangle ABC \cong \triangle DEF$，那么 $\triangle DEF \cong \triangle ABC$。
3. 如果$\triangle ABC \cong \triangle DEF$和$\triangle DEF \cong \triangle GHI$，那么$\triangle ABC \cong \triangle GHI$。

对于规则3，$AB = DE$和$DE = GH$得到$AB = GH$，其他五部分也是如此。
:::

要根据定义证明两个三角形全等，必须检查六组相等关系。这工作量很大。本章其余部分说明，只要检查三组相等关系，且是正确的三组，就足够了。这些就是SAS、ASA和SSS检验法。

::: check chk:cgr-matching
1. 假设 $\triangle XYZ \cong \triangle UVW$。哪一边等于 $YZ$？哪个角等于 $\angle W$？
2. $\triangle ABC \cong \triangle QRP$是否与$\triangle BAC \cong \triangle RQP$相同？
3. $\triangle ABC \cong \triangle QRP$是否与$\triangle CAB \cong \triangle QRP$相同？
:::
