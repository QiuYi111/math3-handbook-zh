---
title: 维里定理
---

设$U(\theta)$为@prop:ston-dilation在$L^2(\mathbb{R}^3)$上的伸缩群，$(U(\theta) f)(x) = e^{3\theta/2} f(e^\theta x)$，并令$\psi_\theta = U(\theta) \psi$。对 Borel 函数$G$，由@prop:ston-dilation第3部分的计算，有$U(\theta) M_G U(\theta)^{-1} = M_{G(e^\theta \cdot)}$。把氢原子的归一化特征向量$\psi$按因子$s = e^\theta$压缩，其能量变为$E(s) = \langle \psi_\theta, H \psi_\theta \rangle = s^2 T + s \langle \psi, V \psi \rangle$，其中$T = \lVert \nabla \psi \rVert^2$是动能。由于$\psi$是特征向量，$E$在$s = 1$处取驻值（@fig:schr-virial）。

::: figure fig:schr-virial {fig=n12-schr-virial width=0.95}
特征向量按因子$s$伸缩后的能量$E(s)$。（a）氢的基态：$E(s) = \frac{s^2}{4} - \frac{s}{2}$，动能部分$\frac{s^2}{4}$与势能部分$-\frac s2$（虚线），最小值$-\frac14$在$s = 1$处。（b）谐振子的基态$-\frac{d^2}{dx^2} + x^2$：$E(s) = \frac{s^2}{2} + \frac{1}{2s^2}$，最小值$1$在$s = 1$处。
:::

::: theorem thm:schr-virial (维里定理)
设$V \in C^1(\mathbb{R}^3 \setminus \{0\})$为实值函数，并假设$V$和$G = x \cdot \nabla V$都属于$L^2(\mathbb{R}^3) + L^\infty(\mathbb{R}^3)$。若$\psi \in H^2(\mathbb{R}^3)$且$(-\Delta + V) \psi = \lambda \psi$，则
$$ 2 \langle \psi, -\Delta \psi \rangle = \langle \psi, (x \cdot \nabla V) \psi \rangle . $$ {#eq:schr-virial}
:::

::: proof
设$H = -\Delta + V$在$H^2(\mathbb{R}^3)$上；由@thm:krel-kato知它为自伴算子。由@prop:ston-dilation的第3部分，$H_\theta = U(\theta) H U(\theta)^{-1} = e^{-2\theta} (-\Delta) + M_{V(e^\theta \cdot)}$在$U(\theta) H^2 = H^2$上自伴，且$H_\theta \psi_\theta = \lambda \psi_\theta$。因此
$$ \langle \psi_\theta, (H_\theta - H) \psi \rangle = \langle H_\theta \psi_\theta, \psi \rangle - \langle \psi_\theta, H \psi \rangle = \lambda \langle \psi_\theta, \psi \rangle - \lambda \langle \psi_\theta, \psi \rangle = 0 . $$
这里$(H_\theta - H) \psi = (e^{-2\theta} - 1)(-\Delta \psi) + \big( V(e^\theta \cdot) - V \big) \psi$，且对$x \ne 0$，
$$ V(e^\theta x) - V(x) = \int_0^\theta \frac{d}{ds} V(e^s x) \, ds = \int_0^\theta G(e^s x) \, ds . $$
除以$\theta$，令$\theta \to 0$。第一项给出$-2 \langle \psi, -\Delta \psi \rangle$，因为$\psi_\theta \to \psi$。对于第二项，$\psi$有界（@lem:krel-sobolev-infinity），且在$L^2 + L^\infty$中$G(e^s \cdot)$的范数对$|s| \le 1$有界，因此弗比尼定理（@thm:fub-fubini）成立。
$$ \frac1\theta \big\langle \psi_\theta, \big( V(e^\theta \cdot) - V \big) \psi \big\rangle = \frac1\theta \int_0^\theta \langle \psi_\theta, G(e^s \cdot) \psi \rangle \, ds = \frac1\theta \int_0^\theta \langle \psi_{\theta - s}, G \psi_{-s} \rangle \, ds , $$
使用$M_{G(e^s \cdot)} = U(s) M_G U(-s)$。由@prop:ston-dilation的第3部分、$\Delta U(t) f = e^{2t} U(t) \Delta f$，可知$U(t) f \to f$在$H^2(\mathbb{R}^3)$中表现为$t \to 0$。将@eq:krel-kato-bound应用于$G$，得$G \psi_{-s} \to G \psi$在$L^2$中，且平均值趋近于$\langle \psi, G \psi \rangle$。所以$-2 \langle \psi, -\Delta \psi \rangle + \langle \psi, G \psi \rangle = 0$。
:::

::: corollary cor:schr-no-positive (没有非负特征值)
设 $V \in C^1(\mathbb{R}^3 \setminus \{0\})$ 为实数且关于 $-\beta$ 齐次，次数为 $V(tx) = t^{-\beta} V(x)$，对 $t > 0$ 成立，且满足 $0 < \beta < \frac32$。则 $-\Delta + V$ 的每一个特征值均为负数。对于具有动能 $T = \langle \psi, -\Delta \psi \rangle$ 的特征向量 $\psi$，
$$ \lambda \lVert \psi \rVert^2 = \Big( 1 - \frac2\beta \Big) T , \qquad \langle \psi, V \psi \rangle = -\frac2\beta \, T . $$ {#eq:schr-virial-homogeneous}
:::

::: proof
由$M = \max_{S^2} |V|$、$|V(x)| \le M |x|^{-\beta}$可知，函数在$|x| < 1$上平方可积，且满足$2\beta < 3$，并在$|x| \ge 1$上有界。对$V(tx) = t^{-\beta} V(x)$在$t = 1$处求导得$x \cdot \nabla V = -\beta V$，因此@thm:schr-virial适用并给出$2T = -\beta \langle \psi, V \psi \rangle$。随后有$\lambda \lVert \psi \rVert^2 = T + \langle \psi, V \psi \rangle = (1 - 2/\beta) T$。最后，在$\psi \ne 0$处有$T = \int 4\pi^2 |\xi|^2 |\hat\psi(\xi)|^2 \, d\xi > 0$，且$1 - 2/\beta < 0$成立。
:::

对于$\frac32 \le \beta < 2$，势项并不在$L^2 + L^\infty$中，其推论需要第七章的形式方法：Hardy不等式（@thm:krel-hardy）和KLMN定理（@thm:krel-klmn）将$-\Delta + V$定义为一个形式和。

对于氢原子，$\beta = 1$：对应本征值$E$的归一化本征矢量具有$T = -E$和$\langle \psi, V \psi \rangle = 2E$。对于$\psi_{n\ell m}$，这给出平均值$\langle 1/r \rangle = 1/(2n^2)$，无需积分。这两个恒等式构成了**量子virial定理**，它是经典轨道时间平均值的virial定理的类比。

未经缩放，有*Kato关于正特征值的定理*[@reedsimon1978, 第XIII.13节]：若一个实$V \in L^2 + L^\infty$在$\mathbb{R}^3$上连续且在$|x| V(x) \to 0$趋于$|x| \to \infty$，则$-\Delta + V$在$(0, \infty)$中无特征值。该条件无法减弱为$|V(x)| \le C/|x|$：冯·诺依曼和威格纳发现了一个这种规模的振荡势，其具有正特征值。

::: check chk:schr-virial
1. 检查 @eq:schr-virial 中的 $\psi = x_3 e^{-|x|/4}$，即 @ex:schr-hydrogen-states 的特征向量，通过在其中计算 $\langle 1/r \rangle$。
2. 为何@cor:schr-no-positive不适用于振子$-\Delta + |x|^2$？
:::
