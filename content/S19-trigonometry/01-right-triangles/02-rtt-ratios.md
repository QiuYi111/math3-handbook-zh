---
title: 正弦、余弦和正切
---

直角三角形的两条直角边分别为3和4，斜边为5。观察其较小的锐角$A$，该角对边为直角边3。这个三角形的三个比值为@thm:rtt-ratios，分别是$\frac{3}{5}$、$\frac{4}{5}$和$\frac{3}{4}$，且每一个具有角度$A$的直角三角形都具有相同的三个比值。这些比值属于该角的性质，因此值得赋予名称。

## 三个比值

::: definition def:rtt-trig (一个锐角的正弦、余弦和正切)
设$A$是直角三角形的一个锐角。那么
$$ \sin A = \frac{\text{opposite side}}{\text{hypotenuse}}, \qquad \cos A = \frac{\text{adjacent side}}{\text{hypotenuse}}, \qquad \tan A = \frac{\text{opposite side}}{\text{adjacent side}} . $$
我们读$\sin A$为“$A$的正弦”，读$\cos A$为“$A$的余弦”，读$\tan A$为“$A$的正切”。
:::

**正弦**、**余弦**和**正切**在$A$中的取值不依赖于所选的三角形，由@thm:rtt-ratios可知。任何一个含锐角$A$的直角三角形，都给出同样的三个数。这就是这个定义可行的原因：它为每个锐角给出一个确定的值。

在三角形$ABC$中，直角顶点是$C$，各边仍用字母$a$、$b$和$c$表示，
$$ \sin A = \frac{a}{c}, \quad \cos A = \frac{b}{c}, \quad \tan A = \frac{a}{b}, \qquad \sin B = \frac{b}{c}, \quad \cos B = \frac{a}{c}, \quad \tan B = \frac{b}{a} . $$ {#eq:rtt-abc}

::: example ex:rtt-345 (三角形 3, 4, 5)
直角三角形的两条直角边分别为$a = 3$和$b = 4$，斜边为$c = 5$。由@eq:rtt-abc得$\sin A = \frac35$，$\cos A = \frac45$和$\tan A = \frac34$。对另一个锐角，有$\sin B = \frac45$，$\cos B = \frac35$和$\tan B = \frac43$。一个角的正弦等于另一个角的余弦。第3节解释原因。
:::

## 计算器的数值

计算器可以给出任意锐角的三个比值。先把计算器设为角度制。大多数计算器在角度制下屏幕会显示 DEG。下表列出了一些角度的值，四舍五入到四位数字。

| $A$ | $10^\circ$ | $20^\circ$ | $30^\circ$ | $40^\circ$ | $50^\circ$ | $60^\circ$ | $70^\circ$ | $80^\circ$ |
|---|---|---|---|---|---|---|---|---|
| $\sin A$ | 0.1736 | 0.3420 | 0.5000 | 0.6428 | 0.7660 | 0.8660 | 0.9397 | 0.9848 |
| $\cos A$ | 0.9848 | 0.9397 | 0.8660 | 0.7660 | 0.6428 | 0.5000 | 0.3420 | 0.1736 |
| $\tan A$ | 0.1763 | 0.3640 | 0.5774 | 0.8391 | 1.1918 | 1.7321 | 2.7475 | 5.6713 |

计算器不是去测量图形。它是用公式算出这些数值的，这些公式你以后会在书中学到。目前，计算器给出的数值可以用仔细作图来验证，如@ex:rtt-measure所示：表中给出$\tan 35^\circ \approx 0.7002$，而作图得到0.70。

::: pitfall pit:rtt-sin-times (正弦不是乘积)
$\sin A$是一个数，即角$A$的正弦。它不是“sin”乘以$A$，没有角的“sin”没有意义。所以不能约去：$\frac{\sin A}{A}$不是“sin”，$\sin 2A$也不是$2 \sin A$。例如，$\sin 60^\circ \approx 0.866$，但$2 \sin 30^\circ = 1$。
:::

## 斜边为1的三角形

当斜边为1时，定义变得很简单：对边是$\sin A$，邻边是$\cos A$。如果斜边是$c$，三角形就放大为$c$倍，所以两条直角边是$c \sin A$和$c \cos A$。@fig:rtt-unit画出了这两个三角形。全书都会用到这些长度。

::: figure fig:rtt-unit {fig=s19-rtt-unit width=1}
(a) 斜边为1、锐角为$A$的直角三角形，两直角边为$\sin A$和$\cos A$。(b) 斜边为$c$、锐角为$A$的直角三角形，两直角边为$c \sin A$和$c \cos A$。
:::

规则$\text{opposite} = c \sin A$、$\text{adjacent} = c \cos A$和$\text{opposite} = \text{adjacent} \cdot \tan A$就是三个定义两边同乘后得到的式子。

## 关于这三个比值的三个事实

我们把$\sin^2 A$写作$(\sin A)^2$，把$\cos^2 A$写作$(\cos A)^2$。这是所有三角学书籍中的约定。

::: proposition prop:rtt-basic (三个事实)
对每个锐角$A$：

（a）$0 < \sin A < 1$和$0 < \cos A < 1$，以及$\tan A > 0$；

(b) $\tan A = \dfrac{\sin A}{\cos A}$;

(c) $\sin^2 A + \cos^2 A = 1$.
:::

::: proof
取一个角为$A$的直角三角形，两直角边为$a$和$b$，斜边为$c$。三条边长都是正数，所以三个比值都是正数。由勾股定理（@thm:pyt-similar），$c^2 = a^2 + b^2 > a^2$，所以$c > a$和$\sin A = \frac{a}{c} < 1$。同理，$c > b$和$\cos A < 1$。这就证明了(a)。

对于(b)，$\dfrac{\sin A}{\cos A} = \dfrac{a/c}{b/c} = \dfrac{a}{b} = \tan A$。

对于(c)，$\sin^2 A + \cos^2 A = \dfrac{a^2}{c^2} + \dfrac{b^2}{c^2} = \dfrac{a^2 + b^2}{c^2} = 1$，这也是由勾股定理得到的。
:::

正切值没有上界：$\tan 80^\circ \approx 5.67$，而角越接近$90^\circ$，它的正切值越大。方程(c)就是@fig:rtt-unit中斜边为1的那个三角形的勾股定理。第八章将对所有角证明这个定理。

## 一个比值确定另外两个比值

由@prop:rtt-basic可知，三个比值中只要知道一个，就能确定另外两个。

::: example ex:rtt-from-sine (从正弦到余弦和正切)
锐角$A$满足$\sin A = \frac{5}{13}$。求$\cos A$和$\tan A$。

由(c)，$\cos^2 A = 1 - \frac{25}{169} = \frac{144}{169}$。余弦为正，所以$\cos A = \frac{12}{13}$。由(b)，$\tan A = \frac{5/13}{12/13} = \frac{5}{12}$。

另一种方法：画一个直角三角形，使对边为5、斜边为13。由勾股定理得邻边$\sqrt{169 - 25} = 12$，再由定义得到同样的答案。
:::

::: check chk:rtt-ratios
1. 直角三角形的两条直角边分别是8和15。求长为8的直角边所对的角的正弦、余弦和正切。
2. 一个锐角有 $\cos A = 0.6$。求 $\sin A$ 和 $\tan A$。
3. 一个锐角能否有$\tan A = 3$？能否有$\sin A = 1.2$？说明理由。
:::
