---
title: SAS 与 SSS 判定法
---

对于全等三角形，我们有SAS、ASA、SSS和AAS这几种判定方法。对于相似三角形，ASA和AAS变为AA，因为边只需成比例，而AA就能得出所有比例关系。另外两种判定方法也有将相等边替换为成比例边的版本。

::: theorem thm:smr-sas (相似三角形的 SAS 判定法)
若$\angle A = \angle D$，且
$$ \frac{DE}{AB} = \frac{DF}{AC} , $$
然后 $\triangle ABC \sim \triangle DEF$。
:::

::: proof
设$k = DE / AB = DF / AC$。若$k = 1$，则由 SAS 可知两三角形全等（@def:cgr-axiom-sas）。否则，像@thm:smr-aa的证明中那样，我们可以给这两个三角形另取名字，使$k < 1$。设$B'$是边$AB$上的一点，使$AB' = DE$；$C'$是边$AC$上的一点，使$AC' = DF$。由尺规公理，这两点都存在，因为$DE < AB$且$DF < AC$。于是
$$ \frac{AB'}{AB} = \frac{DE}{AB} = k = \frac{DF}{AC} = \frac{AC'}{AC} , $$
所以由截线定理的逆定理（@thm:smr-intercept-converse），$B'C'$平行于$BC$。由@lem:smr-parallel-similar，$\triangle AB'C' \sim \triangle ABC$。

三角形$AB'C'$和$DEF$有$AB' = DE$和$AC' = DF$，且这两边所夹的$A$处和$D$处的角相等，所以由 SAS，$\triangle AB'C' \cong \triangle DEF$。三角形$DEF$与$AB'C'$的角和边都相同，且$AB'C'$与$ABC$相似，所以$\triangle ABC \sim \triangle DEF$。
:::

最后一步用了一个小事实：如果一个三角形与第二个三角形全等，而第二个三角形与第三个三角形相似，那么第一个三角形与第三个三角形相似。全等三角形的对应角相等，对应边也相等，所以定义中的角和比值可以直接传递过去。@exr:smr-equivalence要求列出所有这类事实。

::: theorem thm:smr-sss (相似三角形的 SSS 判定法)
如果
$$ \frac{DE}{AB} = \frac{EF}{BC} = \frac{FD}{CA} , $$
则$\triangle ABC \sim \triangle DEF$。
:::

::: proof
设$k$为相似比。若$k = 1$，则由 SSS 可知两三角形全等（@thm:cgr-sss）。否则，我们可以给它们另取名字，使$k < 1$。像@thm:smr-sas的证明中那样，在$AB$上取点$B'$，在$AC$上取点$C'$，使$AB' = DE$和$AC' = DF$。同样，$AB'/AB = k = AC'/AC$，所以$B'C'$平行于$BC$，且$\triangle AB'C' \sim \triangle ABC$，相似比为$k$。特别地，$B'C' = k \cdot BC = EF$。现在三角形$AB'C'$和$DEF$有三对对应边相等，所以由 SSS 可知它们全等。和前面一样，$\triangle ABC \sim \triangle DEF$。
:::

在两个证明中，都先由平行截线证明复制出的三角形$AB'C'$与$ABC$相似，再用第二章的一种判定法证明它与$DEF$全等。这就是本章的全部方法。

::: example ex:smr-sss-test
边长为 4、6、8 和 6、9、12 的两个三角形相似吗？把边长按从小到大排列，比值是$6/4 = 9/6 = 12/8 = 1.5$，所以由@thm:smr-sss可知它们相似，最短边对应最短边。边长为 4、6、8 和 6、9、13 的两个三角形不相似。如果它们相似，最长边应对应最长边，因为最长边对着最大角（@thm:iso-larger-side）。但是$13/8 \ne 1.5$。
:::

::: example ex:smr-sas-crossed
在三角形$ABC$中，$AB = 12$，$AC = 9$。点$D$在$AC$上，且$AD = 3$；点$E$在$AB$上，且$AE = 4$。三角形$ADE$和$ABC$共用$A$处的角。按对应关系$D \to B$、$E \to C$，$A$处的两边之比是$AD / AB = 3/12$和$AE / AC = 4/9$，它们不相等。按对应关系$D \to C$、$E \to B$，这两个比是$AD / AC = 3/9 = 1/3$和$AE / AB = 4/12 = 1/3$。$A$处的角是公共角，所以由@thm:smr-sas，$\triangle ADE \sim \triangle ACB$，相似比为$\tfrac{1}{3}$。因此$DE = \tfrac{1}{3} BC$，尽管$DE$不平行于$BC$。
:::

## 不成立的判定法

并非每组条件都构成一个判定。对于全等三角形，两条边和不在它们之间的一个角无法确定三角形（@pit:cgr-ssa）。同一个例子也说明按比例形式的版本不成立。

::: pitfall pit:smr-ssa (SSA 不能作为判断相似三角形的依据。)
设$D$为$AB$在@fig:smr-converse-fail上的点。三角形$ADE$和$ADE'$有公共边$AD$，有公共角$A$，且$DE = DE'$。所以两边$AD$、$DE$及不在它们之间的角$A$对应相等，这些边的比值为1。但$AE \ne AE'$，所以这两个三角形不全等。它们也不按对应$A \to A$、$D \to D$、$E \to E'$相似，因为这种对应的比值是$AD / AD = 1$，而比值为1的相似三角形全等。
:::

对于三角形，角度决定边长的比例（@thm:smr-aa），而边长的比例也决定角度（@thm:smr-sss）。对于边数更多的多边形，这都不成立。

::: pitfall pit:smr-polygons (相等的角并不能使多边形相似。)
两个多边形相似，当它们的顶点对应，使得对应角相等，且对应边成同一比例时成立。在@fig:smr-not-similar(a)中，正方形和矩形的角相等，但正方形的边是$1, 1, 1, 1$，矩形的边是$2, 1, 2, 1$，因此比例不相等。在(b)中，正方形和菱形的边相等，但菱形的角是$60^\circ$和$120^\circ$。三角形是刚性的：三根杆件在端点连接会形成一个无法改变形状的框架。四根杆件可以被推压使正方形变为菱形。这就是为什么门和屋顶要设置对角杆。
:::

::: figure fig:smr-not-similar {fig=s16-smr-not-similar width=0.75}
（a）正方形和一个不是正方形的矩形角相同，都是直角。（b）正方形和菱形的四条边成同一比例，但它们的角不同。
:::

::: check chk:smr-sas-sss
1. 一个三角形的三边是5、7、10。它与三边是15、21、30的三角形相似吗？与三边是10、14、21的三角形呢？
2. 在三角形$ABC$和$DEF$中，$\angle B = \angle E$、$AB = 4$、$BC = 6$、$DE = 6$，$EF = 9$。它们相似吗？适用哪种判定？
3. 两个矩形分别是3×5和6×10。它们相似吗？3×5和5×7的呢？
4. @thm:smr-sss的证明用了第2章的哪个判定？
:::
