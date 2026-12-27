---
title: 构造
---

线性代数的构造能从已有表示生成新的表示。设$(V, \rho)$和$(W, \sigma)$是$G$在$k$上的表示。@sec:rgal-modules的直和$V \oplus W$是第一个构造。

## 对偶

::: definition def:rgal-dual (对偶表示)
**对偶表示**是$V$的对偶空间$V^{*} = \operatorname{Hom}(V, k)$，具有$(\rho^{*}(g)\alpha)(v) = \alpha(\rho(g^{-1})v)$。
:::

::: lean def:rgal-dual
:::

逆用于乘积的顺序：$\rho^{*}(g)\rho^{*}(h)\alpha$将$v$映射到$\alpha(\rho(h^{-1})\rho(g^{-1})v) = \alpha(\rho((gh)^{-1})v)$，因此$\rho^{*}(g)\rho^{*}(h) = \rho^{*}(gh)$。作为向量空间，$V^{*}$是A6的对偶模，@def:hadj-dual-module，在域$k$上。在对偶基$e_1^{*}, \dots, e_n^{*}$中，$\rho^{*}(g)$的矩阵是$\rho(g^{-1})^{\mathsf{T}}$。确实，$(\rho^{*}(g)e_j^{*})(e_i) = e_j^{*}(\rho(g^{-1})e_i)$是$\rho(g^{-1})$的第$(j, i)$个元素。

$g \mapsto \omega$ 是 $C_3$ 的表示，它的对偶表示是 $g \mapsto \omega^{-1} = \omega^2$，与它不等价（@fig:rgal-dual）。绕$120^\circ$旋转的实平面与其对偶相等，因为旋转矩阵 $R$ 满足 $(R^{-1})^{\mathsf{T}} = R$。

::: figure fig:rgal-dual {fig=a8-rgal-dual width=0.95}
$C_3$及其对偶的表示。左侧生成元作用于$\mathbb{C}$的方式为$\omega$，箭头沿$1, \omega, \omega^2$逆时针运行。右侧其作用方式为$\omega^2 = \omega^{-1}$，箭头顺时针运行。
:::

## 张量积

::: definition def:rgal-tensor (表示的张量积)
**表示的张量积** $V$ 和 $W$ 是 $V \otimes W$，其作用为 $g(v \otimes w) = \rho(g)v \otimes \sigma(g)w$。在基底下，$g$ 的矩阵是克罗内克积 $\rho(g) \otimes \sigma(g)$（A2，@def:tp-kronecker）。
:::

::: lean def:rgal-tensor
:::

它是一种表示，因为$(A \otimes B)(C \otimes D) = AC \otimes BD$。它的度是$\dim V \cdot \dim W$，在$g$处的迹是$\operatorname{tr}\rho(g) \cdot \operatorname{tr}\sigma(g)$，因为$A \otimes B$的对角块是$a_{ii}B$。例如，$S_3$的符号表示与三角形平面作张量积，得到的表示具有矩阵$\operatorname{sgn}(g)\rho(g)$。

## 线性映射

在**同态空间上的表示**$\operatorname{Hom}(V, W)$是$(gf)(v) = \sigma(g)f(\rho(g^{-1})v)$，即$gf = \sigma(g) f \rho(g)^{-1}$。它通过与对偶情况相同的计算实现，情形为$W = k$，对应平凡作用。

::: proposition prop:rgal-dual-tensor-hom (Hom 作为张量积)
映射$\Phi: V^{*} \otimes W \to \operatorname{Hom}(V, W)$带$\Phi(\alpha \otimes w)(v) = \alpha(v)w$是表示的等价。
:::

::: proof
由 A2，@thm:tp-hom，$\Phi$是线性同构。只需再证明它是缠结算子，并且在张量$\alpha \otimes w$上验证即可，因为这些张量张成$V^{*} \otimes W$。对 $v \in V$，
$$ \Phi\bigl(g(\alpha \otimes w)\bigr)(v) = \alpha(\rho(g^{-1})v)\,\sigma(g)w = \sigma(g)\bigl(\Phi(\alpha \otimes w)(\rho(g^{-1})v)\bigr) = \bigl(g\Phi(\alpha \otimes w)\bigr)(v). $$
:::

::: lean prop:rgal-dual-tensor-hom
:::

## 两个正方形

在$V \otimes V$上，交换$\tau(u \otimes v) = v \otimes u$与每一个$\rho(g) \otimes \rho(g)$可交换。因此，$\mathrm{Sym} = \ker(\tau - 1)$和$\mathrm{Alt} = \ker(\tau + 1)$是子表示，由@prop:rgal-kernel-image可知，若$1 + 1 \ne 0$属于$k$，则$V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$（A2，@prop:wedge-tensor-square，和@exr:rgal-tensor-square）。对于三角形的平面$V$，$\mathrm{Alt}$是$e_1 \otimes e_2 - e_2 \otimes e_1$的直线，且$g$作用于该直线的方式为$\det\rho(g)$。这在旋转时是$1$，在反射时是$-1$，所以$\mathrm{Alt}$是符号表示。$V \otimes V$在$1$、$r$和$s_1$上的迹分别为$4 = 3 + 1$、$1 = 0 + 1$和$0 = 1 + (-1)$，这些迹在$\mathrm{Sym}$和$\mathrm{Alt}$之间分配。

## 限制与提升

如果$H$是$G$的子群，则$\rho$在$H$上的限制是$\operatorname{Res}^G_H V$关于$H$的表示。如果$N$是正规子群，且$\bar\rho$是$G/N$的表示，则$\rho(g) = \bar\rho(gN)$是$G$的表示，它是$\bar\rho$的提升，其核包含$N$。例如，$S_4$将$\{1, 2, 3, 4\}$分成两个对的三种方式进行置换。这是一个映射到$S_3$的同态，因为$(1\ 2)$交换两种分法，而$(1\ 2\ 3)$将它们循环置换。其核包含子群$V_4 = \{1, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$，该子群的阶为$24/6 = 4$，因此它是$V_4$。三角形的平面提升为$S_4$的一个度数为$2$的表示（@exr:rgal-lift-s4）。

::: check chk:rgal-constructions
1. 写出表示 $g \mapsto \operatorname{diag}(i, -i)$ 的 $C_4$ 的对偶表示的矩阵。
2. 求三角形平面$V$中 $V \otimes V \otimes V$ 在$r$处的度数与迹。
3. 证明$V$的恒等映射是$\operatorname{Hom}(V, V)$的不变元素。
:::
