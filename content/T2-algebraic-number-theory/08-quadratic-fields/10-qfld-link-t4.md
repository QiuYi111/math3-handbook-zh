---
title: 链接：复乘法
---

本节是T4卷（椭圆曲线卷）读者的内容。后续章节不依赖于此节。其第10章再次遇到@sec:qfld-forms的约化形式，作为上半平面中的点。

## 理想类作为椭圆曲线 {#sec:qfld-link-curves link=T4}

设$d < 0$是基本判别式。理想$\mathfrak{a}$是$\mathbb{C}$中的格，商$\mathbb{C}/\mathfrak{a}$是一个环面。它是某条椭圆曲线的复点群。两个格给出同构的曲线，当且仅当一个是另一个的复倍数。假设$\mathfrak{b} = \lambda\mathfrak{a}$，其中$\lambda \in \mathbb{C}$。则$\lambda$是$K$中两个元素的商，所以$\lambda \in K^\times$。因此曲线$\mathbb{C}/\mathfrak{a}$的同构类是这$h(d)$个理想类。

这些曲线到自身的映射比其他曲线多。对于$\alpha \in \mathcal{O}_K$，有$\alpha\mathfrak{a} \subseteq \mathfrak{a}$，所以乘以$\alpha$作用于$\mathbb{C}/\mathfrak{a}$。这称为复乘。环面$\mathbb{C}/(\mathbb{Z} + \mathbb{Z}\tau)$只有整数倍的乘法，除非$\tau$是整系数二次方程的根。

在上半平面的坐标$\tau$中，类$[a, b, c]$对应点$\tau = (-b + \sqrt d)/(2a)$。$-\theta'$是@eq:qfld-root的根$\theta$对应的值。因此格$\mathbb{Z} + \mathbb{Z}\tau$属于一个共轭理想，其类是$[a, b, c]$的类的逆。每个类仍恰好出现一次。约化形式是区域@fig:qfld-shapes中的一个点。该区域是$\mathrm{SL}_2(\mathbb{Z})$在 T4 中的基本域。

## 类数为1时为何得到有理数值

T4 研究函数$j(\tau)$，它在$\tau$和$\tau_1$处取相同值，当且仅当格$\mathbb{Z} + \mathbb{Z}\tau$和$\mathbb{Z} + \mathbb{Z}\tau_1$互为倍数。因此判别式$d$给出$h(d)$个不同的数$j(\tau)$。理论表明，它们是同一个多项式的根；该多项式的次数为$h(d)$，系数为整数，首项系数为$1$[@cox2013，第3章]。若$h(d) = 1$，则该多项式的次数为$1$，且$j(\tau)$是整数。当$d = -163$时，它为$-640320^3$。由此可得
$$ e^{\pi\sqrt{163}} = 262537412640768743.99999999999925\dots $$
它非常接近整数$640320^3 + 744$。这个域解释了欧拉的那四十个素数。

当$h(d) > 1$时，数$j(\tau)$生成$K$的一个$h(d)$次扩张。当$d = -56$时，这个扩张与@eq:qfld-fourteen的多项式有关。这样，T4 和类域论继续讨论@sec:qfld-opening中的问题：同余关系在哪里终止。
