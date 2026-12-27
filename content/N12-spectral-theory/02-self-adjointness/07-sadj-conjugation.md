---
title: 共轭
---

计算亏指数可能很难，但通常只需知道自伴扩张存在。冯·诺依曼发现了一种对称性，可保证 $n_+ = n_-$。典型例子是 $L^2$ 上的复共轭 $u \mapsto \bar u$，它与所有实系数微分算子可交换。

::: definition def:sadj-conjugation (共轭)
$\mathcal{H}$ 上的 *共轭* 是一个映射 $C : \mathcal{H} \to \mathcal{H}$，它是共轭线性的，满足 $C(\lambda x + y) = \bar\lambda C x + C y$，对所有 $x, y \in \mathcal{H}$ 有 $C^2 = 1$ 和 $\langle C x, C y \rangle = \langle y, x \rangle$。
:::

所以$C$是一个保持范数的双射，它将一个正交归一系映射为一个正交归一系，因为$\langle C e_j, C e_k \rangle = \langle e_k, e_j \rangle$。在$L^2(X, \mu)$上，$C u = \bar u$是共轭运算，且对于满足$\phi \circ \phi = \mathrm{id}$的保测映射$\phi$，$C u(x) = \overline{u(\phi(x))}$也是共轭运算。

::: theorem thm:sadj-von-neumann-conjugation (冯·诺依曼关于共轭的定理)
设 $A$ 对称，$C$ 是 $C D(A) \subset D(A)$ 上的共轭，且对 $x \in D(A)$ 中的元素满足 $A C x = C A x$。则 $n_+ = n_-$，且 $A$ 有自伴扩张。
:::

::: proof
首先，$C$ 与 $A^*$ 按同样的意义可交换。设 $y \in D(A^*)$，$x \in D(A)$。利用 $\langle C u, C v \rangle = \langle v, u \rangle$ 和 $C^2 = 1$ 两次，
$$ \langle C y, A x \rangle = \langle C A x, y \rangle = \langle A C x, y \rangle = \overline{\langle y, A C x \rangle} = \overline{\langle A^* y, C x \rangle} = \langle C x, A^* y \rangle = \langle C A^* y, x \rangle . $$
所以 $C y \in D(A^*)$ 和 $A^* C y = C A^* y$。若 $A^* u = i u$，则 $A^* C u = C(i u) = -i C u$，因此 $C$将 $K_+$映射到 $K_-$，同样地，把 $K_-$映射到 $K_+$。由于 $C^2 = 1$，$C$把 $K_+$满射到 $K_-$，并且它把 $K_+$的一个正交归一基映射到 $K_-$的一个正交归一基。故得 $n_+ = n_-$。闭包 $\bar A$ 具有相同的缺陷子空间，因此由 @thm:sadj-extensions 可知，它有一个自伴延拓，且这是 $A$ 的一个延拓。
:::

::: example ex:sadj-real-sturm-liouville (实 Sturm–Liouville 算子)
设 $I$ 为开区间，$p > 0$ 属于类 $C^1$，且 $q$ 在 $I$ 上连续且取实值，设 $\tau u = -(p u')' + q u$ 在 $C_c^\infty(I)$ 上属于 $L^2(I)$。两次分部积分表明它具有对称性，且 $\tau \bar u = \overline{\tau u}$ 成立，因为 $p$ 和 $q$ 取实值。由 @thm:sadj-von-neumann-conjugation 与 $C u = \bar u$ 可知，无论它在 $I$ 两端的行为如何，每个此类算子都具有相等的缺陷指数，并存在自伴延拓。例如，$-\frac{d^2}{dx^2}$ 在 $C_c^\infty(0, \infty)$ 上的缺陷指数为 $(1, 1)$：在 $\infty$ 处平方可积的 $-u'' = \pm i u$ 的解是 $e^{-\omega x}$ 和 $e^{-\bar \omega x}$ 的倍数，其中 $\omega = \frac{1 - i}{\sqrt 2}$ 和 $\omega^2 = -i$。
:::

动量与 $u \mapsto \bar u$ 不可交换，因为因子 $-i$ 会改变符号。在 $(0, 1)$ 上，它与 $C u(x) = \overline{u(1 - x)}$ 可交换，该变换把 $e^{-x}$ 映射到 $e^{x - 1}$，从 $K_+$ 映到 $K_-$ 上（@ex:sadj-momentum-extensions）。在 $(0, \infty)$ 上，指标 $(1, 0)$ 表明没有与之可交换的共轭。

::: check chk:sadj-conjugation
1. 验证 $C u(x) = \overline{u(1 - x)}$ 是 $L^2(0, 1)$ 上的一个共轭变换。
2. 乘以$i$是否与$C u = \bar u$可交换？
:::
