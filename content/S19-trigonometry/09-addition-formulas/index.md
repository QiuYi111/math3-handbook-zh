---
title: 加法公式
---

从第2章我们知道$30^\circ$、$45^\circ$和$60^\circ$的正弦和余弦的精确值。角$75^\circ$是$45^\circ + 30^\circ$。能否从$45^\circ$和$30^\circ$的值求出$\sin 75^\circ$？第一个猜测是$\sin 45^\circ + \sin 30^\circ = \frac{\sqrt2}{2} + \frac12 \approx 1.21$。这个猜测是错的，因为正弦值从不大于1。@fig:afm-opening显示了单位圆上$75^\circ$对应的点。

::: figure fig:afm-opening {fig=s19-afm-opening width=0.75}
单位圆上$30^\circ$、$45^\circ$和$75^\circ$对应的点。$75^\circ$对应的点的高度是$\sin 75^\circ \approx 0.966$。它小于1，也远小于$\sin 45^\circ + \sin 30^\circ \approx 1.21$。
:::

一个和的正弦不等于正弦的和。但和的余弦也有类似的规则。和的正弦与余弦都有规则。这些规则就是和角公式。三角学中的大多数恒等式都源于它们：第10章的倍角与半角公式、第12章的许多步骤，以及后面S23中复数的规则，全都来自这些公式。本章从一个事实出发证明这些公式：绕圆心旋转不会改变弦的长度。

::: note {for=teachers}
第1节用距离公式和旋转，一次对所有角证明$\cos(a - b)$的公式，不用按象限分类讨论。第2节由它和$0$、$\frac{\pi}{2}$处的值推导出另外三个公式，并用锐角的图检验$\sin(a + b)$的公式。第3节给出$\tan(a + b)$的公式和两条直线间的夹角。第4节把$a\sin x + b\cos x$写成单个波$R\sin(x + \varphi)$。错误$\sin(a + b) = \sin a + \sin b$很常见；请叫学生用两个已知函数值的角来检验每个新公式。
:::

## 目标

学完本章后，你可以：

1. 证明$\cos(a - b)$的公式，并由此推导出$\cos(a + b)$、$\sin(a + b)$和$\sin(a - b)$的公式；
2. 求出诸如 $\sin 75^\circ$ 和 $\cos 15^\circ$ 这样的精确值；
3. 使用公式$\tan(a + b)$，根据两条直线的斜率求它们之间的夹角。
4. 将$a\sin x + b\cos x$写成$R\sin(x + \varphi)$，并求其最大值和最小值。

## 你需要什么

从第2章你需要知道$30^\circ$、$45^\circ$和$60^\circ$的正弦和余弦的精确值。从第5章你需要知道角在单位圆上的对应点：角$\theta$对应点$(\cos\theta, \sin\theta)$。绕原点旋转角$\varphi$，把$\theta$对应的点变到$\theta + \varphi$对应的点。第5章还给出：过原点、方向角为$\theta$的直线，斜率为$\tan\theta$。从第6章你需要知道弧度，从第8章你需要知道$\sin^2\theta + \cos^2\theta = 1$。从S16你需要距离公式@eq:pyt-distance，从S12你需要知道：旋转是刚体运动，所以保持所有距离（@def:mov-rigid）。
