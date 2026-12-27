---
title: 互余的角，以及比值如何变化
---

再看第2节的表格。把正弦那一行从右向左读，就是余弦那一行：$\cos 20^\circ = \sin 70^\circ$，$\cos 40^\circ = \sin 50^\circ$。另外，正弦值从左到右递增，余弦值从左到右递减。本节将证明这两点。第二点说明，锐角由它的正弦值唯一确定，这正是第4节求角所需要的。

## 互余的角

直角三角形中，两个锐角的和是$90^\circ$，因为三个角的和是$180^\circ$（@thm:pll-angle-sum）。所以它们是互余的角。

::: proposition prop:rtt-complement (互余角的比值)
对于每一个锐角 $A$，
$$ \sin(90^\circ - A) = \cos A, \qquad \cos(90^\circ - A) = \sin A, \qquad \tan(90^\circ - A) = \frac{1}{\tan A} . $$
:::

::: proof
取三角形$ABC$，直角在顶点$C$，角$A$在顶点$A$。顶点$B$处的角是$90^\circ - A$。由@eq:rtt-abc，
$$ \sin B = \frac{b}{c} = \cos A, \qquad \cos B = \frac{a}{c} = \sin A, \qquad \tan B = \frac{b}{a} = \frac{1}{a/b} = \frac{1}{\tan A} . $$
$B$所对的边就是$A$所邻的边，这就是全部证明。
:::

“余弦”这个名字就来自这个事实：$A$的余弦等于$A$的余角的正弦。本章末尾的注释介绍了它的历史。

::: example ex:rtt-forty-five ($45^\circ$的正弦值)
$45^\circ$的余角是$45^\circ$，所以由@prop:rtt-complement得$\sin 45^\circ = \cos 45^\circ$。设$s = \sin 45^\circ$。由@prop:rtt-basic，$s^2 + s^2 = 1$，所以$s^2 = \frac12$。因为$s > 0$，
$$ \sin 45^\circ = \cos 45^\circ = \frac{1}{\sqrt 2} = \frac{\sqrt 2}{2} \approx 0.7071, \qquad \tan 45^\circ = 1 . $$
我们找到了一个无需计算器也无需作图的精确值。第二章将找出更多这样的值。
:::

## 比值随角度增大而增大或减小

::: proposition prop:rtt-increasing (角度越大，正弦值越大。)
设$A$和$B$是锐角，且$A < B$。那么
$$ \tan A < \tan B, \qquad \sin A < \sin B, \qquad \cos A > \cos B . $$
:::

::: proof
画一条长度为1的线段$OX$，再过$X$作垂直于$OX$的直线$\ell$。在$OX$的一侧，从$O$出发，分别以与$OX$成$A$和$B$的角作射线。它们分别与$\ell$交于点$P$和$Q$，如@fig:rtt-growth(a)所示。三角形$OXP$和$OXQ$的直角都在$X$，邻边都是1，所以$XP = \tan A$和$XQ = \tan B$。

假设$XQ \le XP$。那么$Q$在线段$XP$上，所以射线$OQ$在角$XOP$内部或在它的边$OP$上。于是$\angle XOQ \le \angle XOP$，即$B \le A$。这与已知矛盾，所以$XQ > XP$，$\tan A < \tan B$。

对于余弦，把@prop:rtt-basic中的等式$\sin^2 A + \cos^2 A = 1$两边除以$\cos^2 A$。由同一命题的(b)，得到
$$ \tan^2 A + 1 = \frac{1}{\cos^2 A} , $$
对$B$也同样成立。现在由$0 < \tan A < \tan B$得$\tan^2 A + 1 < \tan^2 B + 1$，所以$\frac{1}{\cos^2 A} < \frac{1}{\cos^2 B}$，$\cos^2 A > \cos^2 B$。两个余弦都为正，所以$\cos A > \cos B$。最后，$\sin^2 A = 1 - \cos^2 A < 1 - \cos^2 B = \sin^2 B$，而两个正弦都为正，所以$\sin A < \sin B$。
:::

::: figure fig:rtt-growth {fig=s19-rtt-growth width=1}
(a) 以角度 $A < B$ 所画的射线与直线 $\ell$ 分别交于 $P$ 和 $Q$，且 $XP = \tan A < XQ = \tan B$。(b) 当角度从 $0^\circ$ 增到 $90^\circ$ 时，正弦（实线）增大，余弦（虚线）减小。两条曲线在 $45^\circ$ 处相交，高度为 $\frac{\sqrt2}{2} \approx 0.71$。
:::

::: corollary cor:rtt-one-angle (一个比值确定一个角)
正弦相同的两个锐角相等。余弦相同、或正切相同的两个锐角也相等。
:::

::: proof
设$\sin A = \sin B$。若$A < B$，则由@prop:rtt-increasing得$\sin A < \sin B$；若$B < A$，则$\sin B < \sin A$。两者都矛盾，所以$A = B$。余弦和正切的证明与此相同。
:::

所以，对于满足$0 < s < 1$的数$s$，正弦为$s$的锐角至多有一个。至少也有一个：画一个斜边为1、一条直角边为$s$的直角三角形，看这条直角边所对的角。第4节会介绍如何用计算器求出这个角。

::: pitfall pit:rtt-not-proportional (正弦与角度不成正比。)
正弦随角度增大而增大，但增速不是固定的。角度加倍，正弦并不加倍：$\sin 30^\circ = 0.5$，而$\sin 60^\circ \approx 0.866$，不是1。在@fig:rtt-growth(b)中，正弦曲线是弯曲的，它不是一条过原点的直线。
:::

::: example ex:rtt-compare (不使用计算器进行比较)
$\sin 35^\circ$和$\cos 35^\circ$哪个更大？由@prop:rtt-complement，$\cos 35^\circ = \sin 55^\circ$。因为$35^\circ < 55^\circ$，由@prop:rtt-increasing得$\sin 35^\circ < \sin 55^\circ = \cos 35^\circ$。同理，对任意锐角$A < 45^\circ$，有$\sin A < \cos A$；对任意锐角$A > 45^\circ$，有$\sin A > \cos A$。
:::

::: check chk:rtt-complement
1. 把$\cos 72^\circ$写成一个角的正弦，把$\tan 25^\circ$写成另一个角的正切。
2. 不用计算器，把$\sin 20^\circ$、$\cos 20^\circ$、$\sin 50^\circ$按从小到大的顺序排列。
3. 对每个锐角$A$，计算$\tan A \cdot \tan(90^\circ - A)$。
:::
