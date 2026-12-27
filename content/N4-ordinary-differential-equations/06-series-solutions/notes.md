---
title: 补充阅读
---

## 历史

本章的函数早在力学和天文学中就已出现，远早于关于它们的理论。沃森在@watson1922第一章中追溯了这一历史。丹尼尔·伯努利于1738年研究悬挂于一端的重链的振动时，遇到了一类贝塞尔型级数。欧拉于1764年为研究圆形膜（即@sec:frob-bessel-zeros的鼓）的振动而得到了贝塞尔方程。傅里叶曾使用零阶函数来研究固体圆柱中的热传导。

弗里德里希·威廉·贝塞尔在1824年一篇关于行星摄动的论文中研究了积分$\cos(n\theta - x \sin\theta)$，此后函数$J_n$便以他的名字命名。在开普勒问题中，行星的偏近点角等于和$M + \sum_n \frac{2}{n} J_n(ne) \sin(nM)$，其级数为@exr:frob-watson-paper[@watson1922, 第17.2节]。

拉扎鲁斯·福克斯于1866年问：哪些线性方程的解在奇点附近乘以$t - t_0$[@fuchs1866]的幂后都变为有限？他发现，系数在该奇点处必须有界阶极点，对二阶方程而言，这正是@def:frob-regular-singular的条件。可能的幂是某个代数方程的根，即@def:frob-indicial的指标方程。

格奥尔格·弗罗贝尼乌斯于1873年给出了一个直接方法[@frobenius1873]。他构造了一个关于$t$的级数，带有变量指数$r$，它代入方程后只得到单项式$F(r) \, t^r$。他证明了该级数在$r$中一致收敛，并在重根处对$r$求导得到对数解，如@sec:frob-method末尾和@exr:frob-frobenius-paper中所述。

沃森1922年的专著汇集了贝塞尔函数的理论[@watson1922]。该书从生成函数@eq:frob-generating出发，证明了贝塞尔积分，并用约800页的篇幅论述了零点、渐近式和数表。

## 后续内容

第七章讨论了勒让德方程和贝塞尔方程在区间两端处的边界条件，第八章证明了用于@sec:frob-bessel-zeros的斯图姆比较定理。在那里，@thm:frob-legendre-orthogonal和@exr:frob-hermite-orthogonal的正交性成为斯图姆-刘维尔问题特征函数正交性的特例，而$J_\nu$的零点则成为特征值。

N5 用复变量处理相同的方程。在普通点处的解沿避开奇点的每条路径均可延拓，而@ex:frob-radius的半径是复平面上到最近奇点的距离。绕行一个正则奇点会使$t^r$乘以$e^{2\pi i r}$，并给$\ln t$加上$2\pi i$的倍数，这解释了本章中的指数与对数。

N9把拉普拉斯方程、热方程和波动方程在球坐标与柱坐标中分离变量，得到勒让德方程和贝塞尔方程，并把解展开为函数$P_n$和$J_n(j_{n,k} r)$的级数。N23证明了渐近式@eq:frob-airy-plus、@eq:frob-airy-minus和@eq:frob-bessel-asymptotic，并讨论了非正则奇点处的发散级数。

## 其他书籍

[@teschl2012, 第4章] 讨论复域中的方程，第4.2节介绍了二阶方程的弗罗贝尼乌斯方法，以及具有奇点的线性系统的弗罗贝尼乌斯方法。[@olver2026] 在第9章汇集了艾里函数的公式，在第10章汇集了贝塞尔函数的公式，在第18章汇集了经典正交多项式的公式。

在 Mathlib 中，埃尔米特多项式是 `Polynomial.hermite`，按权重$e^{-t^2/2}$归一化，其首项系数为$1$，即$2^{-n/2} H_n(t/\sqrt{2})$。勒让德多项式以`Polynomial.shiftedLegendre`的形式出现，定义在$[0, 1]$上，与$P_n$通过$t \mapsto 2t - 1$相联系。伽马函数是`Real.Gamma`，其中`Real.Gamma_add_one`给出$\Gamma(s + 1) = s \Gamma(s)$，`Real.Gamma_one_half_eq`给出$\Gamma(\frac12) = \sqrt{\pi}$[@mathlib2026]。Mathlib 中没有贝塞尔函数。
