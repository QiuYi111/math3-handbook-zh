---
title: 射影空间与最高阶上同调
---

$S^2$的面积形式$\sigma$张成$H^2(S^2)$。射影平面$\mathbb{R}P^2$是把$S^2$上每一点与它的对径点粘合得到的；$\mathbb{R}P^2$上的形式，就是$S^2$上在对径映射下保持不变的形式。对径映射$a$把$\sigma$变成$-\sigma$。所以$\sigma$不是从$\mathbb{R}P^2$拉回来的类，而且我们会看到$H^2(\mathbb{R}P^2) = 0$。最高阶上同调能检测可定向性。

## 对径映射商的上的形式

设$\pi \colon S^n \to \mathbb{R}P^n$是商映射。它是二对一的局部微分同胚，且对每个$a(p) = -p$，$\pi \circ a = \pi$。若$S^n$上的$k$形式$\eta$满足$a^*\eta = \eta$，就称它是不变的。由于$\pi \circ a = \pi$，每个拉回$\pi^*\omega$都是不变的。反过来，每个不变形式$\eta$都是$\pi^*\omega$，其中$\omega$是$\mathbb{R}P^n$上的形式。在$[p]$附近，$\pi$经过$p$有一个局部逆映射，经过$-p$也有一个；而$\eta$经过这两个逆映射得到同一个形式，因为$a^*\eta = \eta$。

::: lemma lem:drc-invariant (不变类) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
映射$\pi^* \colon H^k(\mathbb{R}P^n) \to H^k(S^n)$是一一的，其像是满足$a^*c = c$的类$c$所组成的空间。
:::

::: proof
设$\pi^*\omega = d\eta$，其中$\eta$是$S^n$上的形式。那么$\pi^*\omega = a^*\pi^*\omega = d(a^*\eta)$也成立，所以$\pi^*\omega = d\bar{\eta}$，其中$\bar{\eta} = \frac{1}{2}(\eta + a^*\eta)$。$\bar{\eta}$是不变形式，所以$\bar{\eta} = \pi^*\lambda$。于是$\pi^*(\omega - d\lambda) = 0$，而$\omega = d\lambda$，因为$\pi$是局部微分同胚。所以$\pi^*$是一一的。每个类$\pi^*[\omega]$都是不变的。若$a^*[\eta] = [\eta]$，则$\bar{\eta} = \frac{1}{2}(\eta + a^*\eta)$是闭形式且不变，并且$[\bar{\eta}] = [\eta]$。所以$[\eta] = \pi^*[\omega]$，其中形式$\omega$满足$\pi^*\omega = \bar{\eta}$。
:::

::: proposition prop:drc-projective (射影空间) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
设$n \ge 1$。那么$H^0(\mathbb{R}P^n) \cong \mathbb{R}$，并且对$0 < k < n$，$H^k(\mathbb{R}P^n) = 0$。最高阶上同调群$H^n(\mathbb{R}P^n)$：$n$为奇数时是$\mathbb{R}$，$n$为偶数时是$0$。
:::

::: proof
由@lem:drc-invariant和@thm:drc-spheres可知，只有$0$次和$n$次可能非零。在$0$次，常数是不变的。在$n$次，设$\mu$是$S^n$的体积形式。对径映射在$S^n$上，当$n$为奇数时保持定向，当$n$为偶数时反转定向（@prop:stk-projective）。所以$\int_{S^n} a^*\mu = (-1)^{n+1} \int_{S^n} \mu$。由于积分在$H^n(S^n)$上是同构，$a^*[\mu] = (-1)^{n+1}[\mu]$。这个类是不变的，当且仅当$n$为偶数。
:::

所以$b_0 = 1$，$b_1 = b_2 = 0$在$\mathbb{R}P^2$上成立，而$\chi(\mathbb{R}P^2) = 1$，是$\chi(S^2) = 2$的一半。旋转群$SO(3)$同胚于$\mathbb{R}P^3$（@prop:smf-so3-ball），所以由@thm:drc-de-rham可知，它的贝蒂数是$1, 0, 0, 1$。@exr:drc-klein用同样的方法把克莱因瓶看作环面的商来处理。

## 最高阶

射影空间显示出一种规律：$\mathbb{R}P^n$可定向当且仅当$n$为奇数，而这恰好是$H^n(\mathbb{R}P^n) \ne 0$的时候。积分在一个方向上说明了原因。

::: theorem thm:drc-top-cohomology (最高阶上同调) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
设$M$为一个无边界的、维数为$n \ge 1$的紧致连通流形。
1. 如果$M$有定向，积分给出同构$H^n(M) \to \mathbb{R}$，$[\omega] \mapsto \int_M \omega$。
2. 如果$M$不可定向，那么$H^n(M) = 0$。
:::

::: proof
1. 恰当$n$形式的积分是$0$（@prop:stk-exact-zero），所以这个映射是良定义的。它也是线性的。正体积形式（@thm:stk-volume-form-orientable）的积分为正，所以映射是满射。它是一一的，即积分为$0$的$n$形式是恰当的；这一点我们不证明。证明用有限多个坐标卡覆盖$M$，把形式的积分搬到其中一个坐标卡上，再对$\mathbb{R}^n$中有紧支集的形式使用庞加莱引理（见@lee2013，第17章）。
2. 设$\pi \colon \widetilde{M} \to M$为定向双覆叠（@def:stk-orientation-cover），且$\tau$是交换每根纤维上两个点的映射。则$\widetilde{M}$是紧致且定向的，而$\tau$使其定向反转。它连通：一个分支$C$映射到$M$，因为$\pi(C)$是开且紧致的。若$C \ne \widetilde{M}$，则$C$与每根纤维相交一次，构成$M$的一个连续定向，但这样的定向不存在。设$\omega$是定义在$M$上的$n$形式。由于$\pi \circ \tau = \pi$，故$\int_{\widetilde{M}} \pi^*\omega = \int_{\widetilde{M}} \tau^*\pi^*\omega = -\int_{\widetilde{M}} \pi^*\omega$。因此积分值为$0$，由第1部分可知$\pi^*\omega$是恰当形式。对$\tau$平均，如同@lem:drc-invariant所示，可得$\omega$是恰当形式。
:::

在第2部分中，我们对$\widetilde{M}$使用了第1部分，所以第2部分依赖于我们没有证明的那一步。对$\mathbb{R}P^n$，那一步不需要，因为已知$H^n(S^n)$。对环面，@prop:drc-torus直接证明了第1部分。

## 平面上开集与空间中开集上的形式

开集的分群用来统计它的洞。在N2中，@exr:df-annulus说明了：一个闭的$1$形式，围绕围成一个圆环的两个圆的积分相同。用本章的语言说，这个圆环的环群是$H^1 \cong \mathbb{R}$，依据是@eq:drc-punctured，而绕一个圆的积分就是这个同构。对于去掉$m$个点的平面，Mayer-Vietoris 序列给出$H^1 \cong \mathbb{R}^m$，每个点对应一个绕该点的积分（@exr:drc-points-removed）。在N2中，@exr:df-sphere-not-exact说明了$\mathbb{R}^3 \setminus \{0\}$上的通量形式$\omega = (x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy)/|x|^3$不是恰当的。现在$H^2(\mathbb{R}^3 \setminus \{0\}) \cong H^2(S^2) \cong \mathbb{R}$，而穿过单位球面的通量就是该同构。在$\mathbb{R}^3 \setminus \{0\}$上，若一个闭的$2$形式穿过单位球面的通量为$0$，则它是恰当的。

::: check chk:drc-projective
1. 形式$x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$在$S^2$上是否在反点映射下不变？
2. 求$\mathbb{R}P^4$和$\mathbb{R}P^5$的贝蒂数及其欧拉示性数。
3. 利用@thm:drc-top-cohomology求$H^3(S^1 \times \mathbb{R}P^2)$。
:::
