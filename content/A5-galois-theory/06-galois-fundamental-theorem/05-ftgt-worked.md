---
title: 两个实例讲解
---

基本定理把寻找域的问题转化为子群的列举。本节列举了$\mathbb{Q}(\sqrt 2, \sqrt 3)$和$\mathbb{Q}(\sqrt[3]{2}, \omega)$的所有子群，并为每个域找出一个生成元。最后是$\mathbb{Q}(\zeta_7)$，这是一个循环情形，第七章将把它推广。

## 每个固定域的一个生成元

要写出一个域$L^H$，我们需要一个能生成它的元素。轨道和就可以给出这样的候选元素。

设$L/K$是伽罗瓦扩张，其群为$G$，设$H$是子群，并设$\gamma \in L$。在$H$的作用下，$\gamma$的轨道和是
$$ \beta = \sum_{\gamma'} \gamma' , $$
其中$\gamma'$遍历不同的元素$h(\gamma)$，即$h \in H$。每个$h \in H$置换这一轨道，所以$h(\beta) = \beta$，$\beta \in L^H$。于是$K(\beta) \subseteq L^H$，再由@thm:ftgt-fundamental得$[L^H : K] = [G : H]$。由@prop:ftgt-orbit-minpoly，$[K(\beta) : K]$是$g(\beta)$取不同值时的个数，其中$g \in G$。所以$K(\beta) = L^H$恰好当$\beta$在$G$作用下有$[G : H]$个不同像，此时这些像所对应的各因子$x - g(\beta)$之积就是它的极小多项式。

::: algorithm alg:ftgt-fixed-generator (一个固定域的生成元)
1. 对每个候选元$\gamma$，由简单到复杂依次尝试：
2. | $\beta \gets$ distinct $h(\gamma)$与$h \in H$的和
3. | $C \gets$不同的值 $g(\beta)$，$g \in G$
4. | 若$\lvert C\rvert = [G : H]$: 返回$\beta$以及$m_\beta = \prod_{c \in C}(x - c)$
:::

包`examples/A5/galois`与$K = \mathbb{Q}$配合使用，也能处理多项式的根，这些根以复数的形式处理。它把每个候选的$\gamma$写成关于根的多项式，例如$r_1$、$r_1r_2$或$r_1 + 2r_2$。$G$中的元素通过置换根来作用于$\gamma$。$m_\beta$的系数先以浮点数算出，再四舍五入为整数。对于$\mathbb{Z}[x]$中的首一多项式，这样做是精确的，因为这时$\beta$是代数整数乘积之和。

```go file=examples/A5/galois/galois.go region=orbitsum
beta := OrbitSum(H, roots, theta)      // fixed by H
conj := Conjugates(G, H, roots, theta) // the values g(beta)
if len(conj) == index {                // [Q(beta) : Q] = [G : H]
    m, err := MinPoly(conj)
    return beta, m, i, err
}
```

轨道和可能失败：它落在比$L^H$更小的域里，也就是被多于$H$的元素固定。极端情形是 0：$x^3 - 2$的三个根之和为 0，因此$\theta$在$\langle\rho\rangle$作用下的轨道和为空。这时算法就换下一个候选。总有候选是可行的。由原始元素定理（@thm:sepn-primitive-element），存在某个$\gamma$生成$L$；而对这样的$\gamma$，乘积$\prod_{h \in H}(x - h(\gamma))$的系数生成$L^H$（@exr:ftgt-artin1944）。实际上，试前几个候选就够了。

## √2 和 √3 的域

::: proposition prop:ftgt-v4 (Q(√2, √3) 的域) {lean="none: the statement lists the intermediate fields of a concrete extension of Q, a computation Mathlib does not carry out"}
设$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$，其群为$V_4 = \{1, \sigma, \tau, \sigma\tau\}$，其中$\sigma$把$\sqrt 2$变号，$\tau$把$\sqrt 3$变号。它的中间域恰好是以下五个域：
$$ L = \mathbb{Q}(\sqrt 2 + \sqrt 3), \quad \mathbb{Q}(\sqrt 3) = L^{\langle\sigma\rangle}, \quad \mathbb{Q}(\sqrt 2) = L^{\langle\tau\rangle}, \quad \mathbb{Q}(\sqrt 6) = L^{\langle\sigma\tau\rangle}, \quad \mathbb{Q} . $$
这五个域都是$\mathbb{Q}$上的伽罗瓦扩张。
:::

::: proof
由拉格朗日定理，阶为 4 的群的子群阶只能是 1、2 或 4。阶为 2 的子群由阶为 2 的元素生成，而$V_4$中有三个这样的元素。所以$V_4$有五个子群；由@thm:ftgt-fundamental可知，$L$有五个中间域。三个阶为 2 的子群的不动域已在@ex:ftgt-fixed-sqrt中求出。$\sqrt 2 + \sqrt 3$在$V_4$作用下的轨道有四个元素，所以它生成$L$，其最小多项式为$x^4 - 10x^2 + 1$。这个群是阿贝尔群，所以每个子群都是正规子群；由第 3 部分可知，每个域都是$\mathbb{Q}$上的伽罗瓦扩张。
:::

@fig:ftgt-sqrt2-sqrt3-lattices同时画出了这两个格。

::: figure fig:ftgt-sqrt2-sqrt3-lattices {fig=a5-ftgt-sqrt2-sqrt3-lattices width=0.95}
$V_4$的子群格（左）与$\mathbb{Q}(\sqrt 2, \sqrt 3)$的中间域格（右），画成每个子群与它的不动域处于同一高度。每个域下方标出该域生成元的最小多项式。域格就是把子群格上下翻转得到的。
:::

这个命题证明了第一章的@fig:fext-sqrt2-sqrt3-lattice只能示意的一点：$L$内部不存在第四个二次域。若$L$中存在像$\mathbb{Q}(\sqrt 5)$或$\mathbb{Q}(\sqrt{10})$这样的二次域，就需要第四个阶为 2 的子群。

## 2 的立方根的域

::: proposition prop:ftgt-s3 (Q(∛2, ω) 的域) {lean="none: the statement lists the intermediate fields of a concrete extension of Q, a computation Mathlib does not carry out"}
设$\theta = \sqrt[3]{2}$和$L = \mathbb{Q}(\theta, \omega)$，其群为$S_3 = \langle\rho, \kappa\rangle$，如@ex:ftgt-four-groups所示。六个子群及其不动域如下：
$$ \{1\} \leftrightarrow L, \quad \langle\kappa\rangle \leftrightarrow \mathbb{Q}(\theta), \quad \langle\rho\kappa\rangle \leftrightarrow \mathbb{Q}(\omega^2\theta), \quad \langle\rho^2\kappa\rangle \leftrightarrow \mathbb{Q}(\omega\theta), \quad \langle\rho\rangle \leftrightarrow \mathbb{Q}(\omega), \quad S_3 \leftrightarrow \mathbb{Q} . $$
域$\mathbb{Q}$、$\mathbb{Q}(\omega)$和$L$是$\mathbb{Q}$上的伽罗瓦域，而三个三次域则不是。
:::

::: proof
$S_3$有平凡子群，三个由三个对换生成的阶为2的子群，阶为3的子群$A_3 = \langle\rho\rangle$，以及自身。根据拉格朗日定理，且阶为2或3的子群是循环群，不存在其他子群。

关于根$\theta, \omega\theta, \omega^2\theta$，交换$\kappa$保持$\theta$不变。接下来，$\rho\kappa(\omega^2\theta) = \rho(\omega\theta) = \omega^2\theta$，因此$\rho\kappa$保持$\omega^2\theta$不变，同样地，$\rho^2\kappa$保持$\omega\theta$不变。每个根的次数为3，每个阶为2的子群的指数为3。因此由@ex:ftgt-fixed-kappa可知，保持一个根$r$不变的交换的不动域是$\mathbb{Q}(r)$。变换$\rho$保持$\omega$不变，其次数为2，且$A_3$的指数为2。所以$L^{A_3} = \mathbb{Q}(\omega)$。

$S_3$的正规子群是$\{1\}$、$A_3$和$S_3$，而阶为 2 的子群不是正规子群。@thm:ftgt-fundamental的第 3 部分给出了最后这个结论。
:::

@fig:ftgt-cbrt2-lattices把六个子群画在六个域的旁边。

::: figure fig:ftgt-cbrt2-lattices {fig=a5-ftgt-cbrt2-lattices width=0.95}
$S_3$的六个子群（左）与$\mathbb{Q}(\sqrt[3]{2}, \omega)$的六个域（右）。每条边上标有下方那个子群在其中的指数，以及下方那个域之上的扩张次数。配对$A_3 \leftrightarrow \mathbb{Q}(\omega)$是除$\{1\}$和$S_3$之外唯一的正规子群，也是$\mathbb{Q}$与$L$之间唯一一个在$\mathbb{Q}$上为伽罗瓦扩张的域，图中用强调色画出。
:::

@alg:ftgt-fixed-generator的轨道和能找出同样的生成元，并带来几处意外。在交换$\theta$与$\omega\theta$的$\langle\rho\kappa\rangle$作用下，$\theta$的轨道和为
$$ \theta + \omega\theta = (1 + \omega)\theta = -\omega^2\theta , $$
它生成$\mathbb{Q}(\omega^2\theta)$，最小多项式为$x^3 + 2$。该程序先尝试被$H$固定的候选元，所以对于$\langle\rho\kappa\rangle$，它返回$\omega^2\theta$，它是$x^3 - 2$的一个根。在$A_3$作用下，$\theta$的轨道和为$\theta + \omega\theta + \omega^2\theta = 0$，什么都生成不了。接下来的候选元表现更好：$\theta^2 \cdot \omega\theta = 2\omega$被$\rho$固定，最小多项式为$x^2 + 2x + 4$。对整个域，该程序找出$\theta + 2\omega\theta = (1 + 2\omega)\theta = \sqrt{-3}\,\theta$，其最小多项式为$x^6 + 108$。所以$L = \mathbb{Q}(\sqrt{-3}\,\sqrt[3]{2})$。

## 一个循环示例

对于$L = \mathbb{Q}(\zeta)$，其中$\zeta = e^{2\pi i/7}$，群$G \cong (\mathbb{Z}/7)^\times$是阶为 6 的循环群。循环群对其阶的每个因子都有一个子群：这里为$\{1\}$、$\{1, 6\}$、$\{1, 2, 4\}$和$G$，其中$a$表示$\sigma_a$。在这些子群作用下的$\zeta$的轨道和分别为
$$ \zeta, \qquad \zeta + \zeta^6 = 2\cos\frac{2\pi}{7}, \qquad \zeta + \zeta^2 + \zeta^4 = \frac{-1 + \sqrt{-7}}{2}, \qquad \zeta + \zeta^2 + \dots + \zeta^6 = -1 . $$
前三个轨道和各自的共轭个数，等于相应子群的指数。所以$L$中严格位于$\mathbb{Q}$与$L$之间的域恰好有两个：实三次域$\mathbb{Q}(\cos(2\pi/7))$（见@prop:rcc-heptagon）和二次域$\mathbb{Q}(\sqrt{-7})$（见@fig:ftgt-zeta7-preview）。

::: figure fig:ftgt-zeta7-preview {fig=a5-ftgt-zeta7-preview width=0.9}
$(\mathbb{Z}/7)^\times$的四个子群（一个阶为 6 的循环群）以及$\mathbb{Q}(\zeta)$的四个域（其中$\zeta = e^{2\pi i/7}$）。子群$\{1, 6\}$由复共轭生成，其不动域为$\mathbb{Q}(\zeta + \zeta^{-1})$，次数为 3。平方子群$\{1, 2, 4\}$对应的域为$\mathbb{Q}(\sqrt{-7})$，次数为 2。
:::

第七章对每个$n$都做同样的处理：对$\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n)^\times$，$\zeta_n$的轨道和（高斯周期）生成不变域。

::: check chk:ftgt-worked
1. 求 $\sqrt 2 + \sqrt 3$ 在 $\langle\sigma\rangle$ 作用下的轨道和，在 $\mathbb{Q}(\sqrt 2, \sqrt 3)$ 中生成哪个域？
2. 证明$\theta + \omega\theta$是$x^3 + 2$的一个根。
3. 在$\mathbb{Q}(\zeta_7)$中，哪个子群固定$\sqrt{-7}$？哪个子群固定$\cos(2\pi/7)$？
:::
