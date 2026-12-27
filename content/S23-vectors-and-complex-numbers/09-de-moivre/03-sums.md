---
title: 余弦与正弦的和
---

$\cos\theta + \cos 2\theta + \dots + \cos 10\theta$是多少？仅使用实数时，这个和很难计算。使用复数时，它是几何级数的实部，而我们知道如何求和几何级数。

## 几何级数

设$z = \cos\theta + i\sin\theta$，其中$z \ne 1$。对正整数$n$，
$$ 1 + z + z^2 + \dots + z^{n - 1} = \frac{z^n - 1}{z - 1}. $$ {#eq:moivre-geometric}
为了验证这一点，将等式两边同乘以$z - 1$。由@thm:moivre-formula，左边等于
$$ \sum_{k = 0}^{n - 1} \cos k\theta + i \sum_{k = 0}^{n - 1} \sin k\theta. $$
我们想要的两个和分别是@eq:moivre-geometric右边表达式的实部和虚部。为了求出这些部分，我们将分子和分母写成极坐标形式。下一个引理完成这一工作。

::: lemma lem:moivre-half-angle (半角公式)
对每一个实数 $\varphi$，
$$ 1 - (\cos\varphi + i\sin\varphi) = -2i\sin\frac{\varphi}{2}\left(\cos\frac{\varphi}{2} + i\sin\frac{\varphi}{2}\right). $$
:::

::: proof
设$u = \cos\frac{\varphi}{2} + i\sin\frac{\varphi}{2}$。由@thm:moivre-formula，得$u^2 = \cos\varphi + i\sin\varphi$；又由@prop:moivre-z-plus-inverse，得$u^{-1} - u = -2i\sin\frac{\varphi}{2}$。所以
$$ 1 - u^2 = u(u^{-1} - u) = -2i\sin\frac{\varphi}{2} \cdot u. $$
:::

::: lean lem:moivre-half-angle
:::

## 和角公式

::: theorem thm:moivre-cos-sum (余弦与正弦的和)
设$\theta$为一个不是$2\pi$倍数的实数，设$n$为一个正整数。则
$$ \sum_{k = 0}^{n - 1} \cos k\theta = \frac{\sin(n\theta/2)}{\sin(\theta/2)} \cos\frac{(n - 1)\theta}{2}, \qquad \sum_{k = 0}^{n - 1} \sin k\theta = \frac{\sin(n\theta/2)}{\sin(\theta/2)} \sin\frac{(n - 1)\theta}{2}. $$ {#eq:moivre-cos-sum}
:::

::: proof
设$z = \cos\theta + i\sin\theta$。由于$\theta$不是$2\pi$的倍数，所以$z \ne 1$且$\sin(\theta/2) \ne 0$。在这个证明中，把$\operatorname{cis}\varphi$写成$\cos\varphi + i\sin\varphi$。由@thm:moivre-formula，得$z^n = \operatorname{cis} n\theta$。在@lem:moivre-half-angle中分别取$\varphi = n\theta$和$\varphi = \theta$，得
$$ \frac{z^n - 1}{z - 1} = \frac{1 - z^n}{1 - z} = \frac{-2i\sin(n\theta/2)\operatorname{cis}(n\theta/2)}{-2i\sin(\theta/2)\operatorname{cis}(\theta/2)} = \frac{\sin(n\theta/2)}{\sin(\theta/2)} \operatorname{cis}\frac{(n - 1)\theta}{2}. $$
最后一步用到了@prop:polar-quotient。这个数的实部和虚部分别是@eq:moivre-cos-sum的两个右边。由@eq:moivre-geometric，它们等于所求的两个和。
:::

::: lean thm:moivre-cos-sum
:::

::: example ex:moivre-sum-30
设$n = 6$和$\theta = \pi/6$。则$n\theta/2 = \pi/2$和$(n - 1)\theta/2 = 5\pi/12$。所以
$$ \sum_{k = 0}^{5} \cos\frac{k\pi}{6} = \frac{\cos(5\pi/12)}{\sin(\pi/12)} = 1, \qquad \sum_{k = 0}^{5} \sin\frac{k\pi}{6} = \frac{\sin(5\pi/12)}{\sin(\pi/12)} = 2 + \sqrt{3}. $$
第一个值是$1$，因为$\cos 75^\circ = \sin 15^\circ$。第二个值是$\sin 75^\circ/\sin 15^\circ = \cot 15^\circ = 2 + \sqrt{3}$。直接验证第一个和：$1 + \frac{\sqrt{3}}{2} + \frac{1}{2} + 0 - \frac{1}{2} - \frac{\sqrt{3}}{2} = 1$。
:::

@fig:moivre-sum-arc展示了这一几何意义。箭头$1, z, \dots, z^{n - 1}$的长度都是$1$，每个箭头都比前一个多旋转$\theta$。首尾相接后，它们构成正多边形。部分和$\frac{1 - z^k}{1 - z} = \frac{1}{1 - z} - \frac{z^k}{1 - z}$到点$\frac{1}{1 - z}$的距离都是$\frac{1}{|1 - z|}$。总和是从$0$到最后一个端点的弦。

::: figure fig:moivre-sum-arc {fig=s23-moivre-sum-arc width=0.95}
求和$1 + z + \dots + z^5$，其中$z = \cos 30^\circ + i\sin 30^\circ$。(a) 六个单位箭头首尾相接，每个都比前一个多旋转$30^\circ$。(b) 它们的终点都在以$\frac{1}{1 - z}$为圆心的圆上。(c) 总和是从$0$到最后一个端点的弦，长度为$1/\sin 15^\circ$。
:::

## 转一整圈

::: corollary cor:moivre-full-turn (一圈)
设 $n \ge 2$ 和 $\theta = 2\pi/n$。则
$$ \sum_{k = 0}^{n - 1} \cos\frac{2\pi k}{n} = 0 \quad\text{and}\quad \sum_{k = 0}^{n - 1} \sin\frac{2\pi k}{n} = 0. $$
:::

::: proof
这里$\theta$不是$2\pi$的倍数，且$\sin(n\theta/2) = \sin\pi = 0$。所以@eq:moivre-cos-sum中的两个和都是$0$。
:::

::: lean cor:moivre-full-turn
:::

在图中，$n$个箭头总共转了一圈，因此闭合成一个具有$n$条边的正多边形，并回到$0$（@fig:moivre-closed-polygon）。这同样是对力的一个陈述：作用于正多边形各边方向上的$n$个大小相等的力处于平衡状态。

::: figure fig:moivre-closed-polygon {fig=s23-moivre-closed-polygon width=0.8}
对于$\theta = 2\pi/n$，箭头$1, z, \dots, z^{n - 1}$首尾相接构成一个正多边形，因此它们的和为$0$。（a）$n = 5$。（b）$n = 8$。
:::

::: check chk:moivre-sums
1. 计算 $1 + i + i^2 + \dots + i^7$。
2. 使用@cor:moivre-full-turn与$n = 5$证明$\cos 72^\circ + \cos 144^\circ = -\frac{1}{2}$。
3. 为什么@thm:moivre-cos-sum排除了$\theta = 2\pi$？$\theta = 2\pi$的两个和是什么？
:::
