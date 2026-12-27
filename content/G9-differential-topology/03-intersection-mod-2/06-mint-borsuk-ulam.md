---
title: 奇映射
---

球面之间的映射$f$若满足$f(-\mathbf{x}) = -f(\mathbf{x})$，就称为奇映射。奇映射$S^n \to S^n$能否形变成常值映射？它的度总是奇数，所以答案是否定的。这就是博苏克-乌拉姆定理（@borsuk1933），它一下子把$n$组集合对半分。

## 奇映射的度

::: lemma lem:mint-odd-smooth (奇映射可以化为光滑的) {lean="none: a step of the proof of the degree theorem for odd maps"}
每一个连续的奇映射$f \colon S^m \to S^k$都同伦于一个光滑的奇映射。
:::

::: proof
由@lem:trnv-euclidean，存在光滑的$g_0 \colon S^m \to \mathbb{R}^{k+1}$，满足$|g_0 - f| < 1$。令$g_1(\mathbf{x}) = \frac12 (g_0(\mathbf{x}) - g_0(-\mathbf{x}))$。这个映射光滑且为奇映射。由于$f$是奇映射，故$|g_1 - f| < 1$，所以从$f(\mathbf{x})$到$g_1(\mathbf{x})$的线段不经过$\mathbf{0}$。把线段上的点除以各自的长度。这就是从$f$到$g_1/|g_1|$的同伦。
:::

::: theorem thm:mint-odd-map (奇映射的度为 1) {lean="none: Mathlib has no degree of a smooth map"}
设$n \geq 1$，并设$f \colon S^n \to S^n$连续且为奇映射。那么$\deg_2 f = 1$。
:::

证明只在半球上计数，并与它的边界（少一维的球面）比较。

::: proof
由@lem:mint-odd-smooth，可设$f$是光滑的。设$H = \{\mathbf{x} \in S^n : x_0 \geq 0\}$，其边界为$E = \{x_0 = 0\} \cong S^{n-1}$。像$f(E)$的测度为零。所以由萨德定理，存在$f$的正则值$\mathbf{a}$，满足$\mathbf{a} \notin f(E)$。由于$f$是奇映射，$-\mathbf{a}$也是正则值，且$-\mathbf{a} \notin f(E)$。

若$f(\mathbf{x}) = \mathbf{a}$与$\mathbf{x} \notin H$，则$-\mathbf{x} \in H$和$f(-\mathbf{x}) = -\mathbf{a}$。因此
$$ \# f^{-1}(\mathbf{a}) = \# \{\mathbf{x} \in H : f(\mathbf{x}) = \mathbf{a} \text{ or } f(\mathbf{x}) = -\mathbf{a}\} . $$ {#eq:mint-half-count}
设$\varphi \colon H \to \mathbf{a}^\perp \cong \mathbb{R}^n$为映射$\varphi(\mathbf{x}) = f(\mathbf{x}) - (f(\mathbf{x}) \cdot \mathbf{a})\mathbf{a}$。它的零点就是@eq:mint-half-count中的点，且都不在$E$上。$S^n$在点$\pm\mathbf{a}$处的切空间是$\mathbf{a}^\perp$，所以在那里$d\varphi$与$df$相等，$\mathbf{0}$是$\varphi$的正则值。我们对$n$用归纳法证明零点的个数为奇数。

*$n = 1$。* 半圆$H$是一个区间，$\varphi$是它上面的实函数。在两端，它的函数值互为相反数且不为$0$，因为$\varphi$在$E$上是奇映射。在每个零点处，它改变符号，因为导数不为$0$。所以零点的个数是奇数。

*$n \geq 2$。* 由@prop:mint-winding的第3部分，零点的个数模2同余于$W_2(\varphi|_E, \mathbf{0})$（原文如此）。这是$\varphi/|\varphi| \colon E \to S^{n-1}$的度，它是$n - 1$维球面之间的奇映射。由归纳假设，它等于$1$。
:::

::: example ex:mint-odd-cube (圆上的立方)
设$f(z) = z^3$在$S^1$上且$\mathbf{a} = i$，并设$H$是上半部分（即$\{x_0 \geq 0\}$），其中$x_0$是实部。在$H$上，值$\pm i$出现在角度$30^\circ$、$90^\circ$、$150^\circ$处，其中$f = i, -i, i$。位于$270^\circ$的点对应$90^\circ$处的其相反点。所以$f^{-1}(i)$由$30^\circ$、$150^\circ$、$270^\circ$处的点组成。@fig:mint-odd-map画出了这一点，函数$\varphi$是$z^3$的实部，即$\cos 3\theta$。它从$1$走到$-1$，中间有三个零点。
:::

::: figure fig:mint-odd-map {fig=g9-mint-odd-map width=0.9}
(a) 上半圆上满足$z^3 = \pm i$的三个点。空心点是$90^\circ$处那个点的对径点，并且在那里$z^3 = i$。(b) 半圆上的函数$\varphi(\theta) = \cos 3\theta$。它两端的值互为相反数，因此它的简单零点个数是奇数。
:::

## 公共零点

::: corollary cor:mint-common-zero (博苏克-乌拉姆定理) {lean="none: Mathlib has no theorem of Borsuk and Ulam"}
设 $n \geq 1$。

1. 不存在连续的奇映射 $S^n \to S^{n-1}$。
2. $n$个连续奇函数$S^n \to \mathbb{R}$有公共零点。
3. 对每个连续映射$f \colon S^n \to \mathbb{R}^n$，存在$\mathbf{x}$，使得$f(\mathbf{x}) = f(-\mathbf{x})$。
:::

::: proof
1. 把这样的映射与$S^{n-1}$作为$S^n$赤道的包含映射复合。所得是满射的奇映射$S^n \to S^n$，所以它的度为$0$，与@thm:mint-odd-map矛盾。
2. 若$f = (f_1, \dots, f_n)$没有零点，则$f/|f|$将是第1部分中那样的映射。
3. 对$f(\mathbf{x}) - f(-\mathbf{x})$的各个分量使用第2部分。
:::

G5用$\mathbb{R}P^n$的上同调环（@thm:cup-borsuk-ulam）证明第3部分。这里只需两个关于奇偶性的定理。

::: corollary cor:mint-ham-sandwich (一个超平面把$n$组集合对半分) {lean="none: Mathlib has no theorem of Borsuk and Ulam"}
设$A_1, \dots, A_n \subset \mathbb{R}^n$是有界可测集，且$n \geq 1$。存在一个超平面，使得对每个$i$，它的两侧都含有$A_i$体积的一半。
:::

::: proof
对满足$\mathbf{x}' \in \mathbb{R}^n$的$\mathbf{x} = (x_0, \mathbf{x}') \in S^n$，令$D_{\mathbf{x}} = \{\mathbf{y} \in \mathbb{R}^n : \mathbf{x}' \cdot \mathbf{y} + x_0 > 0\}$，并令
$$ f_i(\mathbf{x}) = \operatorname{vol}(A_i \cap D_{\mathbf{x}}) - \operatorname{vol}(A_i \cap D_{-\mathbf{x}}) . $$
每个$f_i$都是奇函数。由控制收敛定理，它在满足$\mathbf{x}' \neq \mathbf{0}$的点处连续，因为超平面$\mathbf{x}' \cdot \mathbf{y} + x_0 = 0$的体积为$0$。在两个满足$\mathbf{x}' = \mathbf{0}$的点附近，它是常数，因为这些集合有界且位于同一侧。由@cor:mint-common-zero，存在公共零点$\mathbf{x}$。若$\mathbf{x}' \neq \mathbf{0}$，则$\mathbf{x}$的超平面把所有集合对半分。若$\mathbf{x}' = \mathbf{0}$，则对所有的$i$有$f_i(\mathbf{x}) = \pm \operatorname{vol}(A_i) = 0$，于是每个超平面都能做到。
:::

对于$n = 2$，推论指出一条直线可将平面内的两个有界集合各分为两部分；对于$n = 3$，一个平面可将三个立体各分为两部分。对于平面上的三个集合，该结论不成立：三个圆盘的圆心不在同一直线上时，不存在一条公共平分线。

::: check chk:mint-borsuk-ulam
1. 是否存在度为$0$的奇映射$S^2 \to S^2$（模2意义下）？是否存在奇映射$S^1 \to S^2$？
2. 此刻，地球上存在两个对径点，温度相同、气压相同。这里假设了什么？
3. 在$n = 1$的情形下证明@thm:mint-odd-map时，我们在哪里用到$\mathbf{a}$是正则值？
:::
