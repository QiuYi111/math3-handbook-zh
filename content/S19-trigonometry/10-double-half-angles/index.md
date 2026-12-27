---
title: 倍角与半角
---

我们知道 $\sin 30^\circ = \frac12$。$\sin 60^\circ$是两倍吗？两倍$\frac12$等于1，但$\sin 60^\circ = \frac{\sqrt3}{2} \approx 0.866$。因此，角度加倍，并不会使正弦值加倍。第@fig:afm-opening章展示了两个不同角度之和的情况也是如此。@fig:dha-opening展示了一个三角形，该三角形给出了角度加倍的正确规则。

::: figure fig:dha-opening {fig=s19-dha-opening width=0.7}
三角形$OAB$有两条边长为1，夹角为$2a$。从$OM$引向$AB$中点的线平分了该角，因此$OM = \cos a$和$AM = \sin a$相等。$B$到$OA$的高为$\sin 2a$。
:::

三角形$OAB$的面积等于底边$OA = 1$乘以高$\sin 2a$的一半。直线$OM$也将三角形分成两个直角三角形，每个直角三角形的两条直角边分别是$\cos a$和$\sin a$。因此面积也等于$2 \cdot \frac12 \sin a \cos a$。这两个面积相等，所以$\sin 2a = 2\sin a \cos a$。因子$\cos a$小于1，这就是为什么$\sin 2a$小于$2\sin a$。

本章从第九章的角度加法公式出发，得到这一法则及其相关公式，适用于所有角度。然后我们将这些公式反过来，求出半角的正弦与余弦。第二章曾通过巧妙的三角形得到精确值，如$\cos 15^\circ$和$\cos 36^\circ$。在这里，同样的数值由公式得出，无需借助图形，我们还能找到所有三边为整数的直角三角形。

::: note {for=teachers}
第 1 节把$b = a$代入和角公式。第 2 节反过来读$\cos 2a$的公式：先作为降幂公式，再作为半角公式，并讨论符号问题。第 3 节给出三倍角公式，并用它们求$\cos 36^\circ$；第 2 章曾用黄金三角形求出它；请与全班比较这两种证明。第 4 节把正弦和余弦写成$t = \tan\frac{x}{2}$的分式，并找出单位圆上所有坐标是有理数的点。学生常写$\sin 2x = 2\sin x$，并在半角公式中忘记符号；用一个测试角就能看出这两个错误。
:::

## 目标

学完本章后，你可以：

1. 将$\sin 2a$、$\cos 2a$和$\tan 2a$用$a$的函数表示，并使用$\cos 2a$的三种形式；
2. 将$\sin^2 x$和$\cos^2 x$用$\cos 2x$中的表达式代替，并求出半角的正弦、余弦和正切值，符号应正确；
3. 使用三倍角公式，并用它们再次证明$\cos 36^\circ = \frac{1 + \sqrt5}{4}$；
4. 将$\sin x$和$\cos x$用$t = \tan\frac{x}{2}$表示，并利用此方法求出勾股数。

## 你需要什么

从第 9 章需要和角公式@thm:afm-addition、以@thm:afm-tangent表示的$\tan(a + b)$的公式，以及同名形式@thm:afm-harmonic。从第 2 章需要$30^\circ$、$45^\circ$和$60^\circ$的精确值（@prop:spa-values），并且知道那里求出的$15^\circ$和$36^\circ$的值也有帮助。从第 5 章需要角$\theta$对应的点$(\cos\theta, \sin\theta)$（@def:uci-sin-cos）、对称规则（@thm:uci-symmetry）以及正弦和余弦在圆的四个象限中的符号。从第 6 章需要弧度。从第 8 章需要$\sin^2\theta + \cos^2\theta = 1$。从 S12 需要勾股数（@def:pyth-triple），从 S16 需要等腰三角形和相似三角形。
