---
title: 逆定理与分割线段
---

第1章承诺对每个主要定理都说明它的逆定理是否成立。截距定理的逆定理说：两条边上的比相等，就得到平行线。这个逆定理成立，它的证明还要用到线段上比值的一个事实。

## 每个比值一个点

::: lemma lem:smr-one-point (每个比值一个点)
设$r$是满足$0 < r < 1$的数。在线段$AC$上，恰好有一个点$E$使$AE / AC = r$。
:::

::: proof
条件就是$AE = r \cdot AC$，这是介于0与$AC$之间的一个长度。由尺规公理（@def:prf-axiom-ruler），在射线$AC$上，到$A$的距离为任意给定值的点恰好有一个；而距离为$r \cdot AC$的点在$A$与$C$之间，因为$r \cdot AC < AC$。
:::

## 逆命题

::: theorem thm:smr-intercept-converse (截距定理的逆定理)
设$ABC$是三角形，$D$是边$AB$上的点，$E$是边$AC$上的点，且都不是顶点。如果
$$ \frac{AD}{AB} = \frac{AE}{AC} , $$
则$DE$平行于$BC$。
:::

::: proof
设$r = AD / AB$，所以$0 < r < 1$。过$D$有一条平行于$BC$的直线（@cor:pll-parallel-exists）。这条直线不经过$B$或$C$，因为它平行于$BC$；也不经过$A$，因为过$A$和$D$的直线只有$AB$，而它与$BC$相交。它与边$AB$相交于$D$，于是由帕施公理（@exr:prf-pasch），它还与边$AC$或边$BC$相交。它不可能与$BC$相交，因为它平行于$BC$，所以它与边$AC$相交于一点$E'$。现在$DE'$平行于$BC$，由@thm:smr-intercept得$AE' / AC = AD / AB = r$。由假设又有$AE / AC = r$。由@lem:smr-one-point，$AC$上这样的点只有一个，所以$E' = E$，从而$DE = DE'$平行于$BC$。
:::

这个证明有一个模式，会在第4节中再次出现。我们并不直接证明平行线的存在。我们画出已知存在的平行线，证明它终止于一个具有$E$性质的点，然后证明只有这一点具有该性质。

逆定理也以$AD / DB = AE / EC$的形式成立，因为这两种形式可以用@thm:smr-intercept证明末尾的代数变形互相推出。

::: example ex:smr-converse-test
在三角形$ABC$中，$AB = 12$，$AC = 9$，$AD = 8$在$AB$上，$AE = 6$在$AC$上。于是$AD / AB = 8/12 = 2/3$，$AE / AC = 6/9 = 2/3$，所以由@thm:smr-intercept-converse得$DE$平行于$BC$。如果改设$AE = 5$，那么$5/9 \ne 2/3$，$DE$不平行于$BC$：若平行，由@thm:smr-intercept会得$AE / AC = 2/3$。
:::

::: pitfall pit:smr-converse-sides (一个包含第三边的比值并不足够。)
假设$AD / AB = DE / BC$。$DE$是否平行于$BC$？不一定。在@fig:smr-converse-fail中，以$D$为圆心、过$E$的圆与$AC$还交于另一点$E'$，且$DE' = DE$。所以$AD / AB = DE' / BC$也成立，但$DE'$不平行于$BC$。逆定理需要的是直线截得的两条边上的比，而不是直线本身的比。
:::

::: figure fig:smr-converse-fail {fig=s16-smr-converse-fail width=0.53}
线段$DE$平行于$BC$，且$DE' = DE$。两者都给出$AD / AB = DE / BC$，其中仅一个平行于$BC$。
:::

## 按给定比例分割一条线段

截距定理给出一个只用直尺和圆规的作图，直尺上不需要刻度。我们把线段$AB$在点$X$处分割，使$AX : XB = 2 : 3$（@fig:smr-divide）。

1. 从$A$画出一条射线，该射线不在直线$AB$上。
2. 用圆规，在$A$处量出5个等距的刻度，得到点$P_1, P_2, \dots, P_5$。
3. 画出线段 $P_5 B$。
4. 过$P_2$作一条平行于$P_5 B$的直线，与$AB$相交于$X$。

::: figure fig:smr-divide {fig=s16-smr-divide width=0.64}
从$A$出发在射线上取五个相等的步长，作平行于$P_5 B$的直线，将$AB$分成五个相等的部分。点$X$把$AB$按比例$2 : 3$分割。
:::

为什么$X$是所求的点？在三角形$A P_5 B$中，直线$P_2 X$平行于边$P_5 B$，所以由@thm:smr-intercept得$AX / XB = A P_2 / P_2 P_5 = 2 / 3$。过一点作平行线，可用直尺和圆规复制一个角来完成，方法见S12第3章；第11章会更多地介绍这类作图。

相同的步骤，用$m + n$等步将线段按任意整数比$m : n$分割。画出所有平行线，线段$AB$被分成$m + n$等份。

::: example ex:smr-divide-numbers
一块长1.2米的木板必须按比例$3 : 5$切割。得到的两段分别为$\tfrac{3}{8} \cdot 1.2 = 0.45$米和$\tfrac{5}{8} \cdot 1.2 = 0.75$米。根据上述作图方法，你可标记出8个等距刻度，并画出通过第三个刻度的平行线，这样就无需进行计算。当长度不是尺子上的整数刻度时，这一点尤为重要。
:::

::: check chk:smr-converse
1. 在一个三角形中，$ABC$，$AB = 10$，$AD = 4$，$AC = 15$，$AE = 6$。$DE$是否平行于$BC$？
2. 在同一个三角形中，当$AD = 3$时，长度$AE$使$DE$平行于$BC$。
3. 要把线段按比例$4 : 3$分割，需要标记多少个等份？平行线通过第几个等份画出？
4. 证明@thm:smr-intercept-converse的过程中，哪一步使用了@lem:smr-one-point？
:::
