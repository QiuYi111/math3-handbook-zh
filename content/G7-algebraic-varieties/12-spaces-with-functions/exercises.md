---
title: 练习
---

和本书其他地方一样，$k$是代数闭域。

::: exercise exr:vspc-two-origins {level=1}
设$X$为具有两个原点的直线。求$\mathcal{O}_X(X)$。用@prop:vspc-affine-test证明$X$不是仿射的。
:::

::: exercise exr:vspc-o-two {level=1}
写出$\mathcal{O}(2)$在$\mathbb{P}^1$上的过渡函数，以及它在两页上的截面的一组基。求恰好在$t = 0$和$t = \infty$处为零的截面。
:::

::: exercise exr:vspc-swap {level=1}
二元群通过$(x, y) \mapsto (y, x)$作用于$\mathbb{A}^2$。证明在任意特征下不变量都是$k[x + y, xy]$。商簇是哪一个？
:::

::: exercise exr:vspc-not-prevariety {level=1}
设$X$是带离散拓扑的无限集，并规定每个子集上的每个函数都是正则的。证明$X$是一个带函数的空间，但不是预代数簇。再找一个例子，其中开集只有空集和余集有限的集合。
:::

::: exercise exr:vspc-affine-intersection {level=2}
设$X$为代数簇，$U$和$V$为仿射开子集。证明$U \cap V$是仿射的。证明$k[U \cap V]$中的每个元素都是有限个乘积$f|_{U \cap V} \cdot g|_{U \cap V}$之和，其中$f \in k[U]$，$g \in k[V]$。
:::

::: exercise exr:vspc-plane-two-origins {level=2}
把两个$\mathbb{A}^2$的副本沿开集$\mathbb{A}^2 \setminus \{ (0, 0) \}$按恒等映射粘合。证明所得空间有两个仿射开集，其交集不是仿射的。@exr:vspc-affine-intersection的哪个条件不成立？
:::

::: exercise exr:vspc-same-morphisms {level=2}
证明 @prop:vspc-same-morphisms。
:::

::: exercise exr:vspc-ufd {level=2}
1. 设$X$为一个不可约仿射簇，且$k[X]$是唯一分解整环。证明$X$是正规的。
2. 证明逆命题不成立：正规簇$V(xz - y^2)$的坐标环不是唯一分解整环。
:::

::: exercise exr:vspc-quartic {level=2}
求曲线$y^2 = x^3(x + 1)$在所有特征下的正规化。它是否同构于$\mathbb{A}^1$？原点上方有多少个点？
:::

::: exercise exr:vspc-products {level=3}
完成@prop:vspc-products的证明：构造两个预代数簇的乘积，并证明：若两个因子都不可约，则乘积不可约。
:::

::: exercise exr:vspc-cyclic-three {level=3}
设$\operatorname{char} k \ne 3$，并设$\omega \ne 1$满足$\omega^3 = 1$。阶为$3$的群通过$(x, y) \mapsto (\omega x, \omega^2y)$作用于$\mathbb{A}^2$。证明商空间是$\mathbb{A}^3$中的曲面$uv = w^3$。求它的奇点，并证明它是正规的。
:::

::: exercise exr:vspc-picard-pn {level=3}
设$n \ge 1$。证明$d \mapsto \mathcal{O}(d)$是同构$\mathbb{Z} \to \operatorname{Pic}(\mathbb{P}^n)$。提示：对不可约形式$P$，计算$P$整除有理函数$g_{i1}$的次数。
:::

::: exercise exr:vspc-line-quotient {level=3}
有限群$G$通过自同构作用于$\mathbb{P}^1$。证明$\mathbb{P}^1/G$同构于$\mathbb{P}^1$。可以用@exr:vspc-orbit-space来得到商存在。给出群$t \mapsto \omega t$的商映射，其中$\omega$是$1$的一个本原$n$次根，且$\operatorname{char} k \nmid n$。
:::

::: exercise exr:vspc-bijective {level=3}
设$\operatorname{char} k = 0$，并设$\varphi : X \to Y$是不可约代数簇之间的有限双射态射，且$Y$正规。证明$\varphi$是同构。举例说明：仅假设$X$正规是不够的；并且在特征$p$下，该命题不成立。
:::

::: exercise exr:vspc-hironaka {level=4 source=hironaka1962}
在$\mathbb{P}^3$中，坐标设为$x, y, z, w$，设$c_1$、$c_2$、$c_3$分别是直线$x = w = 0$、$y = w = 0$、$z = w = 0$。其中任意两条都交于一点。我们构造一个完备光滑簇$X$，并给出到$\mathbb{P}^3$的态射，证明它不是射影的。

*直线的吹起。* 设$B \subseteq \mathbb{A}^3 \times \mathbb{P}^1$为满足$a_1u_2 = a_2u_1$的所有$((a_1, a_2, a_3), [u_1 : u_2])$的集合，并带上到$\mathbb{A}^3$的投影$\beta$。该直线是$a_1 = a_2 = 0$，而$B$是这条直线在$\mathbb{A}^3$中的吹起。

1. 证明$B$由两个$\mathbb{A}^3$的副本粘合而成，$\beta$在直线外是同构，且直线上的每个点的纤维都是$\mathbb{P}^1$。
2. 设$V_3$为页面$z \ne 0$。它包含$c_1$和$c_2$的部分，且二者相交于点$q_3$。在$V_3$中吹起$c_1$，再吹起$c_2 \setminus \{ q_3 \}$的原像的闭包。在页面$V_1 = \{ x \ne 0 \}$、$V_2 = \{ y \ne 0 \}$上同样做；在$V_1$上先吹起$c_2$，再吹起$c_3$；在$V_2$上先吹起$c_3$，再吹起$c_1$。证明所得结果和页面$w \ne 0$能粘合成一个完备光滑簇$X$。
3. 设$l_i$为$X$在$c_i$上某个不在其他直线上的点处的纤维。证明$q_3$处的纤维由两条同构于$\mathbb{P}^1$的曲线$m$和$l_1^0$组成。证明$m$是曲线$l_2$的极限，而$m$和$l_1^0$合起来是曲线$l_1$的极限。
4. 设$\mathcal{L}$是$X$上的线丛。对曲线$l \subseteq X$，若$l \cong \mathbb{P}^1$，令$\deg(\mathcal{L}|_l)$是满足$\mathcal{L}|_l \cong \mathcal{O}(d)$的数$d$。证明$\deg(\mathcal{L}|_{l_1})$与$c_1$上的点无关，且$\deg(\mathcal{L}|_{l_1}) = \deg(\mathcal{L}|_{l_1^0}) + \deg(\mathcal{L}|_{l_2})$。
5. 推出$X$不是投射模。
:::

::: exercise exr:vspc-orbit-space {level=4 source=serre1959}
设有限群$G$通过自同构作用在拟射影簇$X$上。证明轨道构成的集合$X/G$，配以商拓扑，并规定在$X$上成为正则函数的函数为结构函数，构成一个簇，且满足@thm:vspc-quotient的第4部分。首先证明：每个轨道都包含在一个$G$不变且为仿射开集的集合中。
:::

::: exercise exr:vspc-sign-invariants {level=2 compute=true}
设 $\operatorname{char} k \ne 2$。群 $(\mathbb{Z}/2)^2$通过改变偶数个坐标的符号作用在 $\mathbb{A}^3$上。用 @alg:vspc-invariants求不变量的生成元。它们满足什么关系？为什么没有其他关系？与所有符号变化构成的群比较。
:::

::: exercise exr:vspc-lean {level=2 lean=true}
设有限群$G$通过自同构作用在交换环$B$上。证明每个$b \in B$都是某个多项式的零点，该多项式的首项系数为$1$，且其系数在$G$作用下不变。然后用 Lean 证明。

```lean
import Mathlib.RingTheory.Invariant.Basic

example {G B : Type*} [Group G] [Finite G] [CommRing B] [MulSemiringAction G B] (b : B) :
    ∃ f : Polynomial (FixedPoints.subring B G), f.Monic ∧ Polynomial.aeval b f = 0 := by
  sorry
```
:::

## 谈谈它

- 向朋友解释：两张平面页如何拼成一条射影直线，而同样两张页又如何拼成一条有两个原点的直线。
- 与小组讨论：一个程序知道一个簇的环，却不知道它的点。它还能发现什么？书中哪些问题会变得困难？
- 用自己的话讲清主要思想：为什么一个整分式能修复奇异的曲线，而曲面上可能仍留下什么样的奇点？
- 项目：选一个有限复矩阵群，矩阵大小为$2$，例如由$(x, y) \mapsto (y, x)$和$(x, y) \mapsto (-x, y)$生成的群。通过在群上平均单项式，找出低次不变量，猜测生成元与关系。向他人展示商空间的图像。
