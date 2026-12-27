---
title: 练习
---

::: exercise exr:cody-constant {level=1}
设$\mathcal{C}$是小范畴，设$D \colon \mathcal{C} \to \mathcal{E}$是到有极限和余极限的范畴的函子。令$T(c', c) = D(c)$，这是一个不依赖于第一个变量的函子。证明$\int^c T(c, c) = \operatorname{colim} D$和$\int_c T(c, c) = \lim D$。
:::

::: exercise exr:cody-end-hom {level=1}
取只有一个态射$f \colon 0 \to 1$的范畴，以及@sec:cody-co-yoneda中的函子$F$。设$G(0) = \{1, 2, 3\}$和$G(1) = \{m, n\}$，其中$f 1 = f 2 = m$和$f 3 = n$。描述端$\int_c \mathsf{Set}(F(c), G(c))$并计算它的元素个数。
:::

::: exercise exr:cody-cauchy-product {level=1}
1. 两个有限集序列的大小分别为$(1, 2, 1)$和$(1, 1, 0, 3)$，其后都是空集。计算它们的乘积@eq:cody-cauchy-product的大小。
2. 哪些对$(i, j)$会给出次数为$3$的元素？
:::

::: exercise exr:cody-idempotents {level=1}
设$M$为集合$\{1, 2\}$到自身的所有映射构成的幺半群。求它的幂等元。在等价意义下，描述只有一个对象且自同态为$M$的范畴的 Karoubi 包络。
:::

::: exercise exr:cody-ring-tensor {level=2}
设$R$为环，视为只有一个对象$\ast$的范畴。设$M$为右模，$N$为左模。令$T(\ast, \ast) = M \otimes_{\mathbb{Z}} N$，其中$r \in R$在第一个变量上按$m \otimes n \mapsto m r \otimes n$作用，在第二个变量上按$m \otimes n \mapsto m \otimes r n$作用。证明$T$在阿贝尔群中的余端是$M \otimes_R N$。
:::

::: exercise exr:cody-loops-group {level=2}
设$G$是群，$\mathcal{C} = \mathsf{B}G$，且$F$是左$G$-集$X$的函子。

1. 证明 $\int^x F(x) \times \mathcal{C}(x, x)$ 是$G$在$X \times G$上按作用$f \cdot (s, k) = (f s, f k f^{-1})$的轨道集合。
2. 如果$X$只有一个点，结果是什么？对$G = S_3$计算它。
3. 数一数它在交换$X = \{1, 2, 3\}$中$1$和$2$的二元素群下的情形。
:::

::: exercise exr:cody-matrices {level=2}
设$A$和$B$是集合，视为只有恒等态射的范畴。用集合的矩阵描述从$A$到$B$的预函子及其复合。其中哪些有右伴随？
:::

::: exercise exr:cody-projective {level=2}
设$R$为环，设$\mathcal{C}$为由右模$R^n$、$n \ge 0$构成的范畴。证明$(R^n, e) \mapsto e(R^n)$是从$\operatorname{Kar}(\mathcal{C})$到有限生成投射右模范畴的等价。
:::

::: exercise exr:cody-double-dual {level=2}
对$K$-向量空间，记$V^* = \operatorname{Hom}_K(V, K)$。利用双射$\operatorname{Hom}_K(V, \operatorname{Hom}_K(U, K)) \cong \operatorname{Hom}_K(U, \operatorname{Hom}_K(V, K))$和演算证明：自然变换$V \to V^{**}$构成的集合与$K$双射。哪一个对应于$1 \in K$？
:::

::: exercise exr:cody-unit {level=2}
证明$J * F \cong F$，使用@sec:cody-co-yoneda中的规则，并说明每一步用了哪条规则。让元素$1_I * x$沿你的推导链走一遍。
:::

::: exercise exr:cody-compute {level=2 compute=true}
编写一个程序，对有限范畴$\mathcal{C}$和有限集合计算$W \otimes_{\mathcal{C}} F$：从所有对开始，合并$(w f, x)$与$(w, f x)$的等价类。在@sec:cody-opening和@sec:cody-co-yoneda的例子中测试它。然后让$S_4$作用在$X$上，即$\{1, 2, 3, 4\}$的所有二元素子集构成的集合，并令$x g = g^{-1} x$为右作用。$X \times_{S_4} X$有多少个元素？它们是什么意思？
:::

::: exercise exr:cody-lean {level=2 lean=true}
在 Lean 中证明@thm:cody-co-yoneda的第1部分，采用楔合（cowedges）的形式。

```lean
import Mathlib.CategoryTheory.Types.Basic
open CategoryTheory

example {C : Type*} [Category C] (F : C ⥤ Type*) (a : C) {Z : Type*}
    (v : ∀ x, (x ⟶ a) → F.obj x → Z)
    (hv : ∀ x y (g : x ⟶ y) (h : y ⟶ a) (s : F.obj x),
      v x (g ≫ h) s = v y h (F.map g s)) :
    ∃! u : F.obj a → Z, ∀ x (h : x ⟶ a) (s : F.obj x),
      u (F.map h s) = v x h s := by
  sorry
```
:::

::: exercise exr:cody-rooted-trees {level=3}
有限集$U$上的*有根树*是顶点集为$U$的树，并选定一个顶点作为根。设$T(U)$是$U$上的有根树集合，设$E(T)(U)$是*森林*的集合：即$U$的划分，每个块上有一棵有根树。当$|U| = 1$时，令$X(U)$有一个元素，否则为空集。

1. 证明 $T \cong X * E(T)$。
2. 设$t_n$和$f_n$分别是$n$个点上的有根树和森林的数目。由$t_1, \ldots, t_n$和$f_0, \ldots, f_{n - 1}$求出$f_n$的公式。计算$t_1, \ldots, t_4$。
:::

::: exercise exr:cody-morita {level=3}
设$R$和$S$为环，设$\Phi$是从右$R$-模到右$S$-模的等价，其逆为$\Psi$。两者都是可加的。证明存在双模$P$和$Q$，满足$\Phi \cong - \otimes_R P$、$\Psi \cong - \otimes_S Q$、$P \otimes_S Q \cong R$和$Q \otimes_R P \cong S$。（参见@thm:mrt-morita。）
:::

::: exercise exr:cody-graded-hom {level=3}
设$G$为群。对$G$-分次空间，令$(V * W)_c = \bigoplus_{a b = c} V_a \otimes W_b$。

1. 找出一个分次空间$[W, Z]$，使$\operatorname{Hom}(V * W, Z) \cong \operatorname{Hom}(V, [W, Z])$成立且对$V$自然。也找出另一侧的内 Hom。
2. 设$G$有限，且所有$W_b$的维数都有限。证明$[W, Z] \cong Z * W^{\vee}$，其中$(W^{\vee})_a = (W_{a^{-1}})^*$。
:::

::: exercise exr:cody-monoidal-adjunction {level=4 source=imkelly1986}
在第1部分中@thm:cody-day-universal的情形下，设$N(Z) = \mathcal{E}(F(-), Z)$是$\mathcal{A}$上的预层。证明$N$是松弛幺半函子，$\widehat{F}$是$N$的左伴随，且单位和余单位都是幺半变换。用公式给出$N$的结构映射。
:::

## 谈一谈

- *讲给别人听。* 向朋友解释为什么 $M \otimes_R N$、函子的余极限以及两个关系的复合都是同一种构造的特例。
- $\int^c$与求和的比较在哪里结束？
- 项目：把循环的物种加入包 `species`，并在至多六个点的集合上检验$\operatorname{Per} \cong E(\operatorname{Cyc})$，即把排列分解为循环。
