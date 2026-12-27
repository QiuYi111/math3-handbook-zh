---
title: 补充阅读
---

## 历史

$\cos n\theta$与$\sin n\theta$的公式早于平面上的复数。1593年，荷兰数学家阿德里安·范·罗门提出了一个挑战：一个45次方程。弗朗索瓦·韦达发现，该方程来自用$\sin\theta$表示$\sin 45\theta$，于是他利用这一关系解出了该方程。他于1595年发表了这一解法[@oconnor2000a]。第@exr:moivre-viete题展示了这一思想在$\sin 5\theta$中的情形。

亚伯拉罕·德·莫弗尔是一位住在伦敦的法国数学家。他在1707年的一篇论文中给出了一个相关公式，而@thm:moivre-formula这一公式出现在1722年的一篇论文中[@oconnor2004m]。他当时还没有第八章的图示：复数的几何观点直到1797年才出现。

莱昂哈德·欧拉在他的1748年著作《无穷分析引论》中写道$e^{ix} = \cos x + i\sin x$[@nahin2010]。

## 它去了哪里

第十章求解了$z^n = w$。棣莫弗公式表明，其解是$n$个位于圆上的点，恰好构成正多边形的顶点。第十一章利用大圆上的幂$z^n$证明了每个多项式都有一个根。

@thm:moivre-cos-sum的和是傅里叶级数的第一个例子，它将周期信号表示为余弦和正弦的和。随着$e^{i\theta}$，这些级数变成几何级数。在微积分中，@ex:moivre-cos-cubed的公式有助于积分$\cos\theta$的幂，函数$e^{(a + bi)t}$带有$a < 0$描述了一个逐渐衰减的振动。

在 Mathlib 中，棣莫弗公式是 `Complex.cos_add_sin_mul_I_pow`。复指数的定义使用幂级数，且 `Complex.exp_mul_I` 是 @eq:moivre-euler。

## 其他书籍

Needham【@needham2023，第1章】从一开始就使用$e^{i\theta}$，并用@rem:moivre-derivative的速度来解释它。Andreescu 和 Andrica[@andreescu2005]有许多关于幂、倍角和余弦和的题目。Nahin[@nahin2010]讲述了棣莫弗公式和欧拉公式的历史，并给出了许多应用。Stillwell[@stillwell2010]把这些公式放在代数与三角学的历史背景中。
