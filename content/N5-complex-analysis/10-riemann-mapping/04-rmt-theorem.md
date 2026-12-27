---
title: 黎曼映射定理
---

兰兰于1851年的博士论文中提出了这个定理，并用一个后来被发现存在漏洞的论证进行了证明。本节陈述该定理，证明其唯一性部分，并推导出相应结论。存在性的证明留到下一节。

## 该陈述

::: theorem thm:rmt-riemann-mapping (黎曼映射定理) {lean="none: rests on prop:rmt-extremal and prop:rmt-onto"}
设$U \ne \mathbb{C}$为单连通区域，且$a \in U$。则存在唯一的共形映射$f$，将$U$共形地映射到$\mathbb{D}$，且满足$f(a) = 0$和$f'(a) > 0$。
:::

我们称@thm:rmt-riemann-mapping为**黎曼映射定理**，称$f$为$U$以$a$为基点的*黎曼映射*。条件$f(a) = 0$和$f'(a) > 0$对映射进行了归一化。没有这些条件，就会存在更多的映射：若$f$是一个映射，则对每个圆盘的自同构$T$，$T \circ f$也是映射。数值$f'(a)$表示从$a$观察到$U$的大小。其倒数$1/f'(a)$称为$U$在$a$处的*共形半径*：对于圆盘$D(a, R)$，该映射为$(z - a)/R$，共形半径为$R$。

需要假设$U \ne \mathbb{C}$。一个共形映射$f \colon \mathbb{C} \to \mathbb{D}$将是有界的整函数，因此根据利奥维尔定理（@thm:cif-liouville）为常数，而常数函数不是单射的。

## 唯一性

::: theorem thm:rmt-uniqueness (归一化映射的唯一性)
设$f_1$和$f_2$是将区域$U$共形映射到$\mathbb{D}$的映射，具有$f_1(a) = f_2(a) = 0$和$f_1'(a) > 0$，$f_2'(a) > 0$。则$f_1 = f_2$。
:::

::: proof
映射$T = f_2 \circ f_1^{-1}$是将$\mathbb{D}$共形地映射到$\mathbb{D}$上的映射，具有$T(0) = 0$。由@thm:conf-disc-automorphisms可知，它是旋转，$T(w) = e^{i\theta} w$。由链式法则和@prop:conf-inverse，
$$ e^{i\theta} = T'(0) = \frac{f_2'(a)}{f_1'(a)} > 0 , $$
所以 $e^{i\theta} = 1$ 和 $f_2 = T \circ f_1 = f_1$。
:::

::: lean thm:rmt-uniqueness
:::

## 后果

该定理对单连通区域进行分类。共形等价是一种等价关系（@def:conf-equivalent，@prop:conf-inverse），且该定理将除$\mathbb{C}$外的所有单连通区域归入$\mathbb{D}$类。

::: corollary cor:rmt-two-classes (两个班级) {lean="none: rests on thm:rmt-riemann-mapping"}
任意两个除$\mathbb{C}$外的单连通区域是共形等价的。在共形等价意义下，恰好有两个单连通区域：$\mathbb{C}$和$\mathbb{D}$。
:::

::: proof
若$U$和$V$是单连通且非$\mathbb{C}$，设$f$和$g$分别为它们到$\mathbb{D}$的共形映射。则$g^{-1} \circ f$是$U$到$V$的共形映射。区域$\mathbb{C}$根据上述利奥维尔定理，并不等价于$\mathbb{D}$。
:::

拓扑不区分这两个类别：映射$z \mapsto \frac{z}{1 + |z|}$是$\mathbb{C}$到$\mathbb{D}$的同胚。区别在于解析性。单连通区域$U \ne \mathbb{C}$的自同构是映射$f^{-1} \circ T \circ f$，其中$T$是单位圆盘的自同构，因此所有此类区域的自同构构成形状相同的群（@exr:rmt-automorphisms）。

在许多区域中，可以写出映射关系。第九章给出了上半平面的凯莱变换、带状区域的指数映射以及扇形区域的幂函数映射。这些映射与映射$\varphi_a(z) = \frac{z - a}{1 - \bar a z}$（@prop:conf-phi）结合，可得到标准化映射。

::: example ex:rmt-slit-disc (狭缝盘)
设$U = \mathbb{D} \setminus (-1, 0]$，如@fig:rmt-opening所示。主平方根将$U$映射到右半圆盘，而$u = i \sqrt z$将其变为上半圆盘$\{ |u| < 1 , \ \operatorname{Im} u > 0 \}$。莫比乌斯变换$u \mapsto \frac{1 + u}{1 - u}$将线段$(-1, 1)$映射到正实轴，将上半圆弧映射到正虚轴，因此它将上半圆盘映射到第一象限。平方运算将象限映射到上半平面$\mathbb{H}$，而克莱因变换将$\mathbb{H}$映射到$\mathbb{D}$。复合
$$ g(z) = \frac{v - i}{v + i} , \qquad v = \Big( \frac{1 + i\sqrt z}{1 - i\sqrt z} \Big)^2 , $$ {#eq:rmt-slit-disc}
兰兰是将$U$共形映射到$\mathbb{D}$的映射。为在$a = 1/2$处归一化，设$f = e^{i\theta} \varphi_{g(a)} \circ g$，其中选择$\theta$使得$f'(a) > 0$成立。
:::

该定理适用于尚无已知公式的区域，例如边数众多的多边形内部，或在密集点处具有角点的曲线内部。对于这些情况，必须进行映射计算，@sec:rmt-computing展示了一种方法。

::: check chk:rmt-theorem
求上半平面$\mathbb{H}$以$i$为基点的黎曼映射及其在$i$处的共形半径。
:::

