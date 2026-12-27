---
title: 等腰三角形的底角
---

等腰三角形有两条相等的边。设$ABC$是三角形，且$AB = AC$。第三条边$BC$叫做底边，$A$叫做顶角。底边两端的角$\angle B$和$\angle C$叫做**底角**。图看起来这两个角相等。S12通过沿一条经过$A$的直线折叠三角形，发现了这一点。下面是由公理给出的证明。

::: theorem thm:cgr-base-angles (底角)
在三角形$ABC$中，若$AB = AC$，则底角相等：$\angle B = \angle C$。
:::

这个证明把三角形和它自身作比较。像@fig:cgr-base-angles那样，把三角形先读作$ABC$，再读作$ACB$。对应关系是$A \to A$、$B \to C$和$C \to B$。

::: figure fig:cgr-base-angles {fig=s16-cgr-base-angles width=0.68}
(a) 一个满足$AB = AC$的三角形。(b) 同一个三角形，翻转过来并读作$ACB$。对应关系$A \to A$、$B \to C$、$C \to B$是一种全等，所以两个底角相等。
:::

::: proof
| 命题 | 原因 |
| --- | --- |
| 1. $AB = AC$ | 给定 |
| 2. $\angle BAC = \angle CAB$ | 相同的角，按相反顺序读出 |
| 3. $AC = AB$ | 已知 |
| 4. $\triangle ABC \cong \triangle ACB$ | SAS，@def:cgr-axiom-sas，用1、2和3 |
| 5. $\angle ABC = \angle ACB$ | 4的对应部分：$B \to C$ |
:::

这个证明看起来像耍花招。SAS说的是两个三角形，而这里只有一个三角形。但全等（@def:cgr-congruent）的定义讲的是角的对应关系，并没有要求是两个不同的三角形。三角形与自身的对应$A \to A$、$B \to C$、$C \to B$是合理的对应，SAS适用于它。这个证明出自亚历山大城的帕普斯，距今已超过1500年。欧几里得自己的证明更长；本章的注释里有介绍。

由此立刻得出两个事实。等边三角形的三条边相等，所以它以三种方式都是等腰三角形。这句话不对。

::: corollary cor:cgr-equilateral (等边三角形)
等边三角形的三个角相等。
:::

::: proof
设$AB = BC = CA$。由$AB = AC$和定理@thm:cgr-base-angles，得$\angle B = \angle C$。由$BA = BC$，以$B$为顶角的同一定理给出$\angle A = \angle C$。所以三个角都相等。
:::

反过来呢？@thm:cgr-base-angles的逆命题是：如果$\angle B = \angle C$，那么$AB = AC$。这也成立。它的证明需要下一节的ASA判定法，第四章会给出证明。

下一个例子会用到这个定理，还会用到量角器公理中关于邻补角的部分@def:prf-axiom-protractor：两个角拼成一条直线，它们的和是$180^\circ$。

::: example ex:cgr-extended
设$ABC$是三角形，且$AB = AC$。把$AB$经过$B$延长到点$D$，把$AC$经过$C$延长到点$E$，使得$BD = CE$。我们证明$\angle DBC = \angle ECB$和$DC = EB$。先画图，再往下读。

| 命题 | 原因 |
| --- | --- |
| 1. $\angle ABC = \angle ACB$ | 底角，@thm:cgr-base-angles |
| 2. $\angle DBC = 180^\circ - \angle ABC$ | $A$、$B$、$D$共线：一个邻补角对，@def:prf-axiom-protractor |
| 3. $\angle ECB = 180^\circ - \angle ACB$ | $A$、$C$、$E$共线：一个邻补角对 |
| 4. $\angle DBC = \angle ECB$ | 1、2 和 3 |
| 5. $BD = CE$ | 已知 |
| 6. $BC = CB$ | 同一条线段 |
| 7. $\triangle DBC \cong \triangle ECB$ | SAS，用5、4和6 |
| 8. $DC = EB$ | 7的对应部分 |

第7行的对应关系是$D \to E$、$B \to C$、$C \to B$。$B$处的角位于$DB$与$BC$之间，$C$处的角位于$EC$与$CB$之间，符合SAS的要求。
:::

底边下方的角$\angle DBC$和$\angle ECB$相等。欧几里得在《几何原本》第一卷第5命题中，把这个结论和底角定理一起证明了[@heath1908]。

::: check chk:cgr-base-angles
1. 在三角形$PQR$中，我们知道$PQ = PR$。哪两个角相等？哪条边是底边？
2. 在一个三角形中，边长为$ABC$厘米，$AB = AC = 7$厘米和$BC = 4$厘米，$\angle B = 73^\circ$是多少？$\angle C$是什么？
3. 在@thm:cgr-base-angles的证明中，为什么不能在第4行写$\triangle ABC \cong \triangle ABC$，也一样能得到结果？
:::
