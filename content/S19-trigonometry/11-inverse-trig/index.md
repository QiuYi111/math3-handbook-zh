---
title: 反三角函数
---

一根长5米的梯子靠在墙上，顶端离地面4米。它与地面所成的角度是多少？该角的正弦值是$\frac45 = 0.8$，所以我们需要找一个正弦值为$0.8$的角。计算器上有这个功能的按钮，通常标记为$\sin^{-1}$。它给出的结果是$53.13^\circ$。

但$\sin 126.87^\circ$也等于$0.8$，且每一个角度$53.13^\circ + 360^\circ k$和$126.87^\circ + 360^\circ k$的正弦值也都相等。@fig:atr-opening展示了对值$\frac12$的相同情况。直线$y = \frac12$与正弦曲线无限次相交。因此问题“哪个角度的正弦值是$0.8$？”有无穷多个答案，计算器仅选择其中一个。

::: figure fig:atr-opening {fig=s19-atr-opening width=1}
$y = \sin x$的图像与直线$y = \frac12$。这条直线与曲线相交无穷多次，其中只有一个点落在彩色部分上，即在从$-\frac{\pi}{2}$到$\frac{\pi}{2}$的区间内：这个点满足$x = \frac{\pi}{6}$。
:::

本章我们看到计算器选择哪个答案，以及原因。如同S17一样，我们通过缩小定义域使函数成为一对一的，然后进行反函数运算。这得到三个新函数：反正弦、反余弦和反正切。它们能将正弦、余弦或正切的值还原为角度。

::: note {for=teachers}
第1节在限制条件S17下定义反正弦，并引入主值。第2节对余弦和正切做同样的处理。第3节证明$\arcsin x + \arccos x = \frac{\pi}{2}$，并利用直角三角形找出诸如$\cos(\arcsin x)$这样的组合公式。第4节加入反正切，使用第九章的公式，并以马钦公式计算$\pi$。书中写出$\arcsin x$，仅将$\sin^{-1}$作为计算器按钮上的标签提及；详见前言中的注释。规则$\arcsin(\sin x) = x$在$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$之外失效，学生应使用$x = \frac{5\pi}{6}$进行验证。
:::

## 目标

学完本章后，你能够：

1. 定义 $\arcsin$、$\arccos$ 和 $\arctan$，并给出它们的定义域、值域和图像；
2. 求出像$\arcsin\left(-\frac12\right)$和$\arccos\left(-\frac{\sqrt3}{2}\right)$这样的精确值，其他则使用计算器；
3. 小心使用抵消规则，并用直角三角形求$\cos\left(\arcsin\frac35\right)$这类值。
4. 用关于$\tan(a + b)$的公式把两个反正切相加，并证明$\arctan\frac12 + \arctan\frac13 = \frac{\pi}{4}$。

## 你需要什么

从S17你需要反函数（@def:finv-inverse），消去法则（@prop:finv-cancel），函数在更小定义域上的限制（@def:finv-restriction），以及关于直线$y = x$的对称（@thm:finv-mirror）。从第二章你需要$30^\circ$、$45^\circ$和$60^\circ$的精确值。从第五和第六章你需要点$(\cos\theta, \sin\theta)$以及弧度制。从第七章你需要正弦、余弦和正切的图像。正弦在$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$上递增（@prop:wav-increasing），并取遍从$-1$到1之间的所有值（@prop:wav-range）。余弦在$[0, \pi]$上递减（@exr:wav-cos-decreasing）。正切在$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$上递增，并取遍该区间内的所有实数值（@thm:wav-tangent）。从第八章你需要规则$\sin^2\theta + \cos^2\theta = 1$。从第九章你需要$\tan(a + b)$的公式（@thm:afm-tangent），从第十章你需要倍角公式（@thm:dha-double）。一个例子使用第四章的余弦定理。
