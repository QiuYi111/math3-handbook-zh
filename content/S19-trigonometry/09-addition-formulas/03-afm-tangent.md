---
title: 和的正切与两直线的夹角
---

第2章通过作图得到了$\tan 15^\circ = 2 - \sqrt3$。我们能通过计算得到这个数吗？我们需要一个正切差角公式。它来自正弦和余弦的公式，因为$\tan x = \frac{\sin x}{\cos x}$。

## 公式

::: theorem thm:afm-tangent (和与差的正切)
设$a$和$b$是使$\tan a$、$\tan b$和$\tan(a + b)$存在的角。则$1 - \tan a \tan b \ne 0$，且
$$ \tan(a + b) = \frac{\tan a + \tan b}{1 - \tan a \tan b} . $$ {#eq:afm-tan-sum}
如果$\tan a$、$\tan b$和$\tan(a - b)$存在，则$1 + \tan a \tan b \ne 0$和
$$ \tan(a - b) = \frac{\tan a - \tan b}{1 + \tan a \tan b} . $$ {#eq:afm-tan-difference}
:::

::: proof
正切存在，所以$\cos a \ne 0$，$\cos b \ne 0$，$\cos(a + b) \ne 0$。由@thm:afm-addition，
$$ \tan(a + b) = \frac{\sin a \cos b + \cos a \sin b}{\cos a \cos b - \sin a \sin b} . $$
分子、分母同除以$\cos a \cos b$，它不为 0：
$$ \tan(a + b) = \frac{\frac{\sin a}{\cos a} + \frac{\sin b}{\cos b}}{1 - \frac{\sin a}{\cos a} \cdot \frac{\sin b}{\cos b}} = \frac{\tan a + \tan b}{1 - \tan a \tan b} . $$
新的分母是$\frac{\cos(a + b)}{\cos a \cos b}$，它不等于 0。第二个公式就是把第一个公式中的$b$换成$-b$，因为$\tan(-b) = \frac{\sin(-b)}{\cos(-b)} = -\tan b$。
:::

::: example ex:afm-tan-15 (再求$15^\circ$的正切)
用$\tan 45^\circ = 1$和$\tan 30^\circ = \frac{1}{\sqrt3}$，@eq:afm-tan-difference给出
$$ \tan 15^\circ = \frac{1 - \frac{1}{\sqrt3}}{1 + \frac{1}{\sqrt3}} = \frac{\sqrt3 - 1}{\sqrt3 + 1} = \frac{(\sqrt3 - 1)^2}{3 - 1} = \frac{4 - 2\sqrt3}{2} = 2 - \sqrt3 . $$
这就是第二章的那个值。
:::

当$\tan a \tan b = 1$时，公式的分母为 0。这时$\cos(a + b) = 0$，所以$\tan(a + b)$不存在。例如，$\tan 30^\circ \tan 60^\circ = \frac{1}{\sqrt3} \cdot \sqrt3 = 1$，而$30^\circ + 60^\circ = 90^\circ$。

## 两条直线间的角

由第5章，与$x$轴正方向成角$\theta$的直线，斜率是$m = \tan\theta$。我们取$\theta$在$-90^\circ$与$90^\circ$之间；竖直的直线没有斜率。两条不平行的直线相交，形成两对角。这两个角之和为$180^\circ$，所以其中有一个不超过$90^\circ$。我们把这个角叫作**两条直线间的角**。@fig:afm-lines给出了一个例子。

::: figure fig:afm-lines {fig=s19-afm-lines width=0.75}
直线$y = 3x$与$x$轴成$\theta_1$角，直线$y = \frac12 x$成$\theta_2$角。两直线间的夹角为$\theta_1 - \theta_2 = 45^\circ$。
:::

::: proposition prop:afm-angle-lines (两条直线之间的夹角)
设两条直线的斜率分别为$m_1$和$m_2$，且$m_1 m_2 \ne -1$、$m_1 \ne m_2$。则它们之间的夹角$\varphi$满足
$$ \tan\varphi = \left| \frac{m_1 - m_2}{1 + m_1 m_2} \right| . $$ {#eq:afm-angle-lines}
:::

::: proof
设直线与$x$轴的夹角分别为$\theta_1$和$\theta_2$，因此有$m_1 = \tan\theta_1$和$m_2 = \tan\theta_2$。平移不会改变角度，因此可将两条直线都平移到原点，如@fig:afm-lines所示。第二条直线到第一条直线的夹角为$\theta_1 - \theta_2$，由@eq:afm-tan-difference得之。
$$ \tan(\theta_1 - \theta_2) = \frac{m_1 - m_2}{1 + m_1 m_2} . $$
角$\theta_1 - \theta_2$位于$-180^\circ$与$180^\circ$之间。两条直线之间的夹角为$|\theta_1 - \theta_2|$和$180^\circ - |\theta_1 - \theta_2|$。它们的正切值为$\pm\tan(\theta_1 - \theta_2)$，因为$\tan(-x) = -\tan x$和$\tan(180^\circ - x) = -\tan x$。夹角$\varphi$至多为$90^\circ$，其正切值至少为0。所以$\tan\varphi$是绝对值。
:::

::: example ex:afm-two-lines (两条直线成$45^\circ$角)
@fig:afm-lines中兰兰和本的直线$y = 3x$和$y = \frac12 x$满足$\tan\varphi = \left| \frac{3 - \frac12}{1 + \frac32} \right| = 1$。所以它们之间的夹角是$45^\circ$。
:::

当$m_1 m_2 = -1$时会发生什么？此时公式分母为0，$\tan\varphi$不存在。所以$\varphi = 90^\circ$：两条直线互相垂直。这就是S14（@thm:ppl-perp）的规则，这里给出它的一个新证明。

::: pitfall pit:afm-tan-sum (和的正切值)
规则$\tan(a + b) = \tan a + \tan b$是错误的。对于$a = b = 30^\circ$，左边是$\tan 60^\circ = \sqrt3 \approx 1.73$，右边是$\frac{2}{\sqrt3} \approx 1.15$。分母$1 - \tan a \tan b$是人们常常忽略的部分。
:::

::: check chk:afm-tangent
1. 由$75^\circ = 45^\circ + 30^\circ$精确求出$\tan 75^\circ$。
2. 设$\tan a = 2$且$\tan b = 3$。求$\tan(a + b)$。若$a$和$b$为锐角，$a + b$是多少？
3. 求直线$y = 2x + 1$与直线$y = -3x + 4$之间的夹角。
:::
