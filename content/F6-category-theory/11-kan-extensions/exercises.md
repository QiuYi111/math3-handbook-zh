---
title: 练习
---

::: exercise exr:kan-restriction-functor {level=1}
设$K \colon \mathcal{C} \to \mathcal{D}$是一个函子。证明$K^\ast(S) = S \circ K$和$K^\ast(\beta) = \beta K$定义了函子$K^\ast \colon [\mathcal{D}, \mathcal{E}] \to [\mathcal{C}, \mathcal{E}]$，它由@def:fnt-horizontal的尾接给出。由此推出：把$G$-集限制到子群$H$上也是一个函子。
:::

::: exercise exr:kan-colimit-point {level=1}
设$\mathcal{C}$为在三个对象上的离散范畴，设$F \colon \mathcal{C} \to \mathsf{Set}$将集合分别取具有$2$、$3$和$4$个元素的集合。沿$! \colon \mathcal{C} \to \mathsf{1}$计算$\operatorname{Lan}_{!} F$和$\operatorname{Ran}_{!} F$及其大小，并给出单位和余单位。
:::

::: exercise exr:kan-trivial-induced {level=1}
让$H$平凡地作用于$X$。证明$G \times_H X \cong G/H \times X$，其中只有$G$作用于陪集上。对于$S_3$中的$H = \{e, (1\,2)\}$，当$|X| = 3$时，计算元素个数和轨道个数。
:::

::: exercise exr:kan-comma-identity {level=1}
证明$(d, 1_d)$是$(1_{\mathcal{D}} \downarrow d)$的终对象，且$(d, 1_d)$是$(d \downarrow 1_{\mathcal{D}})$的始对象。依据@eq:kan-pointwise，推出对每个$F \colon \mathcal{D} \to \mathcal{E}$都有$\operatorname{Lan}_{1} F \cong F \cong \operatorname{Ran}_{1} F$。
:::

::: exercise exr:kan-induced-orbits {level=2}
设$H \le G$，且设$X$是一个$H$-集。证明$[g, x] \mapsto H x$给出了从$G \times_H X$的$G$-轨道到$X$的$H$-轨道的一个双射。证明$[e, x]$在$G$中的稳定子就是$x$在$H$中的稳定子。由此推出$G \times_H X$是各$G$-集$G/H_x$的不交并，其中每一个对应于一个$H$-轨道$H x$；并推出@prop:kan-counts中的第一个计数。
:::

::: exercise exr:kan-coinduced {level=2}
将$H = \{e, (1\,2)\}$代入$S_3$，令$X = \{0, 1\}$，其中$(1\,2)$作为交换操作。列出$\operatorname{Hom}_H(S_3, X)$的元素，并找出$S_3$在这些元素上的轨道及其大小。
:::

::: exercise exr:kan-discrete-inclusion {level=2}
设$K$是离散范畴$\{0, 1\}$嵌入到$\mathsf{2}$的包含映射，设$F(0) = A$和$F(1) = B$。通过@eq:kan-pointwise计算$\operatorname{Lan}_K F$和$\operatorname{Ran}_K F$，并给出其在态射$0 \to 1$上的取值。给出$|A| = 2$和$|B| = 3$的大小。
:::

::: exercise exr:kan-discrete-presheaf {level=2}
设$\mathcal{C}$是一个离散范畴。证明对于$\mathcal{C}$上的每个预层$P$，$\operatorname{el}(P)$是离散的。由@thm:kan-density推出$P$是可表预层的余积，并说明其中用了多少个$\mathsf{y}(c)$。
:::

::: exercise exr:kan-end-nat-compute {level=2}
设$F, G \colon \mathsf{2} \to \mathsf{Set}$，并且令$G(u)$为恒等态射，其中$F(0) = \{0, 1\}$、$F(1) = \{0\}$和$G(0) = G(1) = \{0, 1\}$如下。把@eq:kan-end-nat的端计算为$\prod_c \operatorname{Hom}(F(c), G(c))$的子集。乘积中有多少个族？端中又有多少个族？
:::

::: exercise exr:kan-adjoint-pointwise {level=3}
设$\mathcal{C}$是小的，$\mathcal{D}$是局部小的，$\mathcal{E}$是余完备的。利用@thm:kan-pointwise构造函子$\operatorname{Lan}_K \colon [\mathcal{C}, \mathcal{E}] \to [\mathcal{D}, \mathcal{E}]$。证明它是$K^\ast$的左伴随，从而直接证明@thm:kan-adjoint的这一情形。
:::

::: exercise exr:kan-ran-pointwise {level=3}
详细叙述$\operatorname{Ran}_K F$的逐点公式，其中要写出在$(d \downarrow K)$上的锥$\rho^d$以及余单位。把@thm:kan-pointwise的证明逐步对偶化来证明它，并检查每个复合。
:::

::: exercise exr:kan-density-covariant {level=3}
设$\mathcal{C}$很小，且$F \colon \mathcal{C} \to \mathsf{Set}$是一个函子。证明$F$是函子$\operatorname{Hom}(c, -)$在$\operatorname{el}(F)^{\mathrm{op}}$上的余极限，余锥由协变杨氏引理（@cor:yon-covariant）给出。
:::

::: exercise exr:kan-yoneda-unique {level=3}
设$\mathcal{C}$小，$\mathcal{E}$局部小且余完备。通过@eq:kan-realization到$e$的余锥的描述，证明@thm:kan-yoneda-extension的第2部分。然后证明$F \mapsto \operatorname{Lan}_{\mathsf{y}} F$和$L \mapsto L \circ \mathsf{y}$给出$[\mathcal{C}, \mathcal{E}]$与保持余极限的函子$[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}] \to \mathcal{E}$所成范畴之间的等价。
:::

::: exercise exr:kan-prove-adjoints {level=3}
完成@thm:kan-adjoints的证明。证明$\beta_Y = S(\varepsilon_Y) \circ \alpha_{G(Y)}$关于$Y$自然，$\beta F \circ A \eta = \alpha$成立，且每个满足$\beta' F \circ A \eta = \alpha$的$\beta'$都等于$\beta$。
:::

::: exercise exr:kan-realization {level=4 source=kan1958}
Kan 的文章引入了如今以他名字命名的扩张。利用@thm:kan-yoneda-extension，把单纯集的几何实现描述为其元素范畴上标准单纯形的余极限。证明单纯集$\mathsf{y}([n])$的实现是标准$n$-单纯形，且几何实现是奇异复形的左伴随。
:::

::: exercise exr:kan-nerve {level=4 source=riehl2016}
设$F$把$[n]$映到范畴$\{0 < 1 < \dots < n\}$中的链。证明$R$是@thm:kan-yoneda-extension的神经，且它是全忠实的。简要描述单纯集$\operatorname{Lan}_{\mathsf{y}} F$：它是由其$1$-单纯形生成的范畴，每个$2$-单纯形对应一个关系。
:::

::: exercise exr:kan-compute {level=2 compute=true}
使用程序包`kan`，设$\mathcal{C}$为平行对$u, v \colon 0 \to 1$，$\mathcal{D}$为在@sec:kan-compute上添加锥点$2$所得的范畴。对给定的映射$F(u), F(v) \colon F(0) \to F(1)$，计算$\operatorname{Lan}_K F$和$\operatorname{Ran}_K F$。验证在$2$处的左 Kan 扩张与`finlim.Coequalizer`一致，并解释为何在$2$处的右 Kan 扩张只有一个元素。
:::

::: exercise exr:kan-lean {level=2 lean=true}
在 Mathlib 中，`L.lan`是沿`L`的左 Kan 扩张，视为函子，而`(Functor.whiskeringLeft C D H).obj L`是限制函子$L^\ast$。@thm:kan-adjoint的伴随是`Functor.lanAdjunction`。证明它以这种形式存在。

```lean
import Mathlib.CategoryTheory.Functor.KanExtension.Adjunction
open CategoryTheory

example {C D H : Type*} [Category C] [Category D] [Category H] (L : C ⥤ D)
    [∀ F : C ⥤ H, L.HasLeftKanExtension F] :
    Nonempty (L.lan ⊣ (Functor.whiskeringLeft C D H).obj L) := by
  sorry
```
:::

::: lean exr:kan-lean
:::

## 讨论一下

- “扩张”一词意味着$\operatorname{Lan}_K F$沿$K$与$F$一致。讨论它何时成立，并找出一个小例子，使$\eta$不是同构。
- 从另一卷中选取一个概念，例如集合上的自由群，试着把它写成一个 Kan 扩张。
- 小项目：使用程序包`kan`，计算$S_4$的子群所诱导的与余诱导的$G$-集，并与@prop:kan-counts比较其大小。
