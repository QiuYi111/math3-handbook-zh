---
title: 对称算子与自伴算子
---

对于有界算子，$\langle y, A x \rangle = \langle A y, x \rangle$对所有$x, y$成立，等价于$A = A^*$。考虑定义域时，两个条件有所不同，这种差异正是本章的主题。

::: definition def:sadj-symmetric (对称算子)
一个定义在稠密集上的算子$A$称为**对称算子**，如果$\langle y, A x \rangle = \langle A y, x \rangle$对所有$x, y \in D(A)$成立，即$A \subset A^*$。
:::

::: definition def:sadj-self-adjoint (自伴算子)
稠密定义的算子$A$是自伴的，如果$A = A^*$，即$A$对称且$D(A^*) = D(A)$。
:::

自伴算子是闭的，因为$A^*$是闭的（@prop:sadj-adjoint-graph）。对称算子$A$有稠密定义域$D(A^*) \supset D(A)$，所以由@thm:sadj-closable它可闭，且$\bar A = A^{**} \subset A^*$，因为$A \subset A^*$给出$A^{**} \subset A^*$。利用$(\bar A)^* = A^*$，这可以写成
$$ A \subset \bar A \subset A^* = (\bar A)^* , $$ {#eq:sadj-symmetric-chain}
所以$\bar A$也是对称的。真正有意思的算子介于$\bar A$与$A^*$之间。

::: definition def:sadj-essentially-self-adjoint (本质自伴性)
对称算子$A$称为**本质自伴的**，如果它的闭包$\bar A$自伴。
:::

根据海林格与托普利茨定理（@thm:omap-hellinger-toeplitz），具有$D(A) = \mathcal{H}$的对称算子是有界的。因此，无界自伴算子总是具有更小的定义域，而定义域的选择是问题的一部分。对称算子不能任意扩大，而自伴算子则无法扩大。

::: proposition prop:sadj-maximal (自伴算子是极大的)
设$A$为自伴算子，$B$为对称算子且满足$A \subset B$。则$A = B$。
:::

证明是@exr:sadj-maximal：@sec:sadj-adjoint的第一条规则将$B$夹在$A$与$A^*$之间。

::: example ex:sadj-momentum-theta (具有相位条件的动量)
设$A_\theta$为@eq:sadj-momentum-theta上的$-i \frac{d}{dx}$。则$A_\theta$自伴。由$A_c \subset A_\theta \subset A_{\max}$和@ex:sadj-momentum-adjoint得$A_\theta^* \subset A_c^* = A_{\max}$。所以每个$v \in D(A_\theta^*)$都属于$H^1(0, 1)$，且$A_\theta^* v = -i v'$，而对$u \in D(A_\theta)$，分部积分给出
$$ 0 = \langle v, A_\theta u \rangle - \langle -i v', u \rangle = -i \big( \overline{v(1)} u(1) - \overline{v(0)} u(0) \big) = -i \, u(0) \big( \overline{v(1)} e^{i\theta} - \overline{v(0)} \big) . $$
函数$u(x) = 1 + (e^{i\theta} - 1) x$属于$D(A_\theta)$，且$u(0) = 1$。因此$\overline{v(1)} e^{i\theta} = \overline{v(0)}$，即$v(1) = e^{i\theta} v(0)$，且$v \in D(A_\theta)$。最小算子$A_c$是对称的，但不是本质自伴的。它的闭包包含于每个$A_\theta$中，因为$A_\theta$是闭的。如果$\bar A_c$自伴，@prop:sadj-maximal就会对每个$\theta$给出$\bar A_c = A_\theta$，但算子$A_\theta$的特征值各不相同。
:::

## 基本判据

自伴性判据比较$A$与数$\pm i$。它基于一个恒等式。设$A$对称，$x \in D(A)$且$z = a + i b$，其中$a, b$为实数。数$t = \langle x, (A - a) x \rangle$是实数，因此$\lVert (A - a) x - i b x \rVert^2$中的交叉项为$-i b \, \bar t + i b \, t = 0$。
$$ \lVert (A - z) x \rVert^2 = \lVert (A - a) x \rVert^2 + b^2 \lVert x \rVert^2 \ge b^2 \lVert x \rVert^2 . $$ {#eq:sadj-norm-identity}
对$z = \pm i$，这就是$\lVert (A \pm i) x \rVert^2 = \lVert A x \rVert^2 + \lVert x \rVert^2$。由此得到两个结论：对$b \ne 0$，算子$A - z$是单射；如果$A$是闭的，则$\operatorname{ran}(A - z)$是闭的。事实上，如果$(A - z) x_n \to y$，则由@eq:sadj-norm-identity知$(x_n)$是柯西序列，所以$(A x_n)$也是，又因$A$是闭的，极限$x$属于$D(A)$，且$(A - z) x = y$。

::: theorem thm:sadj-basic-criterion (基本判据)
设$A$为对称的。下列条件等价。

1. $A$是自伴的。
2. $A$是闭的，且$\ker(A^* - i) = \ker(A^* + i) = 0$。
3. $\operatorname{ran}(A + i) = \operatorname{ran}(A - i) = \mathcal{H}$.
:::

::: proof
1 推出 2。$A = A^*$是闭合的。如果$A^* y = i y$，则$y \in D(A)$和$i \lVert y \rVert^2 = \langle y, A y \rangle$，这是因为$A$是对称的。所以$y = 0$，同样地，$\ker(A^* + i) = 0$也成立。

2 推出 3。由@prop:sadj-sum-product得$(A - i)^* = A^* + i$；由@prop:sadj-kernel-range得$\operatorname{ran}(A - i)^\perp = \ker(A^* + i) = 0$。所以$\operatorname{ran}(A - i)$稠密，且由@eq:sadj-norm-identity知它闭，因为$A$是闭的。因此$\operatorname{ran}(A - i) = \mathcal{H}$，同样地$\operatorname{ran}(A + i) = \mathcal{H}$。

3 推出 1。由于$A \subset A^*$，只需证明$D(A^*) \subset D(A)$。设$y \in D(A^*)$。因为$\operatorname{ran}(A - i) = \mathcal{H}$，存在$x \in D(A)$使$(A - i) x = (A^* - i) y$。由于$A^* x = A x$，这给出$(A^* - i)(y - x) = 0$。但$\ker(A^* - i) = \operatorname{ran}(A + i)^\perp = 0$，所以$y = x \in D(A)$。
:::

从 3 到 1 这一步只用到$A$的对称性。@fig:sadj-criterion说明了问题出在哪里：对闭的对称算子$A$，$A \pm i$的值域是闭子空间，它们的正交补是$A^* \mp i$的核。

::: figure fig:sadj-criterion {fig=n12-sadj-criterion width=0.85}
设$A$是闭对称算子。则$A + i$和$A - i$的值域都是$\mathcal{H}$的闭子空间。它们的正交补分别是$\ker(A^* - i)$和$\ker(A^* + i)$。该算子自伴，当且仅当这两个正交补都等于$0$。
:::

::: corollary cor:sadj-essential-criterion (本质自伴性的判据)
设$A$对称。则$A$本质自伴，当且仅当$\ker(A^* - i) = \ker(A^* + i) = 0$，也当且仅当$\operatorname{ran}(A + i)$和$\operatorname{ran}(A - i)$都稠密。本质自伴算子恰有一个自伴扩张，即它的闭包。
:::

::: proof
把@thm:sadj-basic-criterion用于闭对称算子$\bar A$；由@thm:sadj-closable知，它的伴随是$A^*$。对$x \in D(\bar A)$，取$x_n \in D(A)$，使$x_n \to x$，且$A x_n \to \bar A x$。则$(A \pm i) x_n \to (\bar A \pm i) x$。所以$\operatorname{ran}(\bar A \pm i)$属于$\operatorname{ran}(A \pm i)$的闭包；这个闭包是闭的，并包含$\operatorname{ran}(A \pm i)$。因此$\operatorname{ran}(\bar A \pm i)$是$\operatorname{ran}(A \pm i)$的闭包，再由@prop:sadj-kernel-range得到核。

如果$B$是$A$的自伴扩张，那么$B$是闭的，所以$\bar A \subset B$；再由@prop:sadj-maximal得$B = \bar A$。
:::

所以，要证明一个算子本质自伴，只需证明方程$A^* u = \pm i u$没有解$u \ne 0$。对$(0, 1)$上的$A_c$，两个方程在$L^2(0, 1)$中都有解（@ex:sadj-momentum-indices），这就是$A_c$有许多扩张的原因。

## 自伴算子的谱

::: proposition prop:sadj-resolvent-bound (谱是实数)
设$A$为自伴算子。则$\sigma(A) \subset \mathbb{R}$，且对$z = a + i b$，当$b \ne 0$时，有$\lVert R(z) \rVert \le \frac{1}{|b|} = \frac{1}{|\operatorname{Im} z|}$。
:::

::: proof
由@prop:sadj-sum-product，算子$A' = b^{-1}(A - a)$是自伴的。由@thm:sadj-basic-criterion知$\operatorname{ran}(A' \mp i) = \mathcal{H}$，所以$A - z = b (A' - i)$把$D(A)$映满$\mathcal{H}$。由@eq:sadj-norm-identity知它是单射的；由同一恒等式，它的逆的范数至多为$\frac{1}{|b|}$。所以$z \in \rho(A)$（@def:ubd-spectrum），并且$R(z) = -(A - z)^{-1}$满足所述的上界。
:::

这个上界是最优的：对$L^2(\mathbb{R})$上的$M_x$，$R(z)$是乘以$\frac{1}{z - x}$的乘法算子，其绝对值的上确界为$\frac{1}{|b|}$，在$x = a$处取得。

::: check chk:sadj-symmetric
1. 证明：对对称算子$A$和$x \in D(A)$，有$\lVert (A + i) x \rVert = \lVert (A - i) x \rVert$。
2. 利用@sec:sadj-opening的特征基，在$\theta = 0$和$z = \pi + i$时求$A_\theta$的$\lVert R(z) \rVert$。再与@prop:sadj-resolvent-bound给出的上界比较。
:::
