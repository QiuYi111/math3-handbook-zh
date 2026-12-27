---
title: 练习
---

::: exercise exr:mcc-set-sum {level=1}
证明$(\mathsf{Set}, +, \varnothing)$是幺半范畴，其中$A + B = (\{0\} \times A) \cup (\{1\} \times B)$。在元素上写出结合子和单位子，并在$(A + \varnothing) + B$的元素上验证三角形关系。
:::

::: exercise exr:mcc-set-monoid {level=1}
在$M = \{0, 1, 2\}$上，设$\mu(a, b) = \max(a, b)$，并设$\eta(\ast) = 0$。在$(\mathsf{Set}, \times, 1)$的元素上检验@def:mcc-monoid-object的三个方程。然后证明把$\mu(a, b) = \min(a, b)$换成$\eta(\ast) = 0$后，其中有一个方程不成立。
:::

::: exercise exr:mcc-set-hom {level=1}
在笛卡尔闭范畴$\mathsf{Set}$中，证明$B^1 \cong B$、$1^A \cong 1$和$B^{\varnothing} \cong 1$。当$|A| = 2$和$|B| = 3$时，$B^A$有多少个元素？求映射$g$在$g(0) = 2$和$g(1) = 0$下的$\operatorname{ev}(g, 1)$。
:::

::: exercise exr:mcc-discrete {level=1}
设$(M, \cdot, e)$为幺半群。证明：以$M$为对象、以$m \otimes n = m \cdot n$和$I = e$为结构的离散范畴是严格幺半范畴。证明：它上面存在辫当且仅当$M$可交换，且此时该辫唯一。
:::

::: exercise exr:mcc-set-pentagon {level=2}
在$(\mathsf{Set}, \times, 1)$中，令$\alpha$为映射$((a, b), c) \mapsto (a, (b, c))$。证明$\alpha$是自然的，并且它是从$(- \times -) \times -$到$- \times (- \times -)$的唯一自然变换。提示：找出三个单元素集合上的分量，并利用单元素集合上的映射。同样方式推导五边形。
:::

::: exercise exr:mcc-matrix-algebra {level=2}
设$M_2(K)$是$2 \times 2$矩阵的空间，基为矩阵单位$E_{ij}$。求矩阵乘法在基$E_{ij} \otimes E_{kl}$上给出的线性映射$\mu \colon M_2(K) \otimes M_2(K) \to M_2(K)$，以及映射$\eta \colon K \to M_2(K)$。在基上检验@def:mcc-monoid-object的单位律。
:::

::: exercise exr:mcc-cat-ccc {level=2}
证明$\mathsf{Cat}$是笛卡尔闭范畴，其中$\mathcal{B}^{\mathcal{A}} = [\mathcal{A}, \mathcal{B}]$。在对象上和态射上定义$\operatorname{ev} \colon [\mathcal{A}, \mathcal{B}] \times \mathcal{A} \to \mathcal{B}$，并用交换律（@thm:fnt-interchange）验证它是函子。对函子$F \colon \mathcal{X} \times \mathcal{A} \to \mathcal{B}$，定义$\hat{F}$。
:::

::: exercise exr:mcc-sign-unique {level=2}
设 $c$是 $K$中的非零元素。在带度的向量空间上，对齐次元素 $v$和 $w$，定义 $\sigma_{V, W}(v \otimes w) = c^{|v| |w|} \, w \otimes v$。证明 $\sigma$是自然同构，且当且仅当 $c^2 = 1$时，六边形成立。提示：次数模 $2$相加。
:::

::: exercise exr:mcc-zero-initial {level=2}
设$\mathcal{C}$是含有初始对象$0$的笛卡尔闭范畴。由@eq:mcc-closed直接证明：对每个$X$，$0 \times X$都是初始对象。由此推出：每个形如$f \colon X \to 0$的态射都是同构。
:::

::: exercise exr:mcc-prove-vect-closed {level=3}
对带基的有限维空间证明@thm:mcc-vect-closed。设$\dim U = m$、$\dim V = n$和$\dim W = p$。证明$h \colon U \otimes V \to W$的矩阵是$p \times m n$矩阵，$\varphi(h) \colon U \to \operatorname{Hom}(V, W)$的矩阵是$p n \times m$矩阵，并且$\varphi$把一个矩阵的各元素对应到另一个矩阵的元素。
:::

::: exercise exr:mcc-prove-set-ccc {level=3}
证明 @thm:mcc-set-ccc 由 @def:mcc-cartesian-closed 推出。对于 $f \colon X \times A \to B$，证明 $\hat{f}(x)(a) = f(x, a)$ 满足 @eq:mcc-transpose，并且它是唯一满足该条件的映射。
:::

::: exercise exr:mcc-prove-presheaf {level=3}
完成@thm:mcc-presheaf-ccc的证明。证明$G^F$是预层，$\operatorname{ev}$是自然的，$\hat{h}$和$\check{g}$是自然变换且互为逆。然后求当$\mathcal{C}$是只有一个非恒等态射的范畴$0 \to 1$时的$G^F$。
:::

::: exercise exr:mcc-prove-monads {level=3}
证明：单子对象之间的态射$\theta \colon (T, \mu, \eta) \to (T', \mu', \eta')$（在$([\mathcal{C}, \mathcal{C}], \circ, 1_{\mathcal{C}})$中）是满足$\theta_X \circ \mu_X = \mu'_X \circ T'(\theta_X) \circ \theta_{T(X)}$和$\theta_X \circ \eta_X = \eta'_X$的自然变换。对于单子$M$和$N$，证明每个同态$M \to N$都给出从$M \times -$到$N \times -$的这样的态射。
:::

::: exercise exr:mcc-prove-distributive {level=3}
用米田引理证明@prop:mcc-distributive。找出对$X$自然的双射，
$$ \mathcal{C}((A + B) \times C, X) \cong \mathcal{C}(A \times C, X) \times \mathcal{C}(B \times C, X) \cong \mathcal{C}((A \times C) + (B \times C), X) , $$
并验证它们的复合来自命题中的态射。
:::

::: exercise exr:mcc-coherence {level=4 source=maclane1963natural}
证明@thm:mcc-coherence的第一部分，且词中不含$I$。证明：从一个词到右括号词的两条只用$\alpha$的路径给出同一个态射。对某个使每一步都下降的词度量做归纳。重叠的步骤用五边形关系处理。
:::

::: exercise exr:mcc-lambek-scott {level=4 source=lambek1986}
设$\mathcal{T}$是一个范畴，对象是@sec:mcc-lambda的类型，态射$A \to B$是$x : A \vdash t : B$中的项（模去上述等式）。证明$\mathcal{T}$是笛卡尔闭范畴，其中$B^A = A \to B$。然后证明：在笛卡尔闭范畴$\mathcal{C}$中，解释$[-]$是唯一保持结构并在基本类型上取指定值的函子$\mathcal{T} \to \mathcal{C}$。
:::

::: exercise exr:mcc-compute {level=2 compute=true}
使用包`monoidal`，取随机矩阵$a$、$b$和$c$，其元素为小有理数，尺寸不超过$3 \times 3$。检验$\alpha \circ ((a \otimes b) \otimes c) = (a \otimes (b \otimes c)) \circ \alpha$的自然性，使用`Kron`、`Mul`和`Assoc`；检验交换的自然性，使用`Natural`；对随机的分次维度检验五边形和六边形关系。然后对最多包含$3$个元素的所有集合，使用`Curry`检验$|Z^{X \times Y}| = |(Z^Y)^X|$。
:::

::: exercise exr:mcc-lean {level=2 lean=true}
在 Mathlib 中，单子闭范畴有内部 hom `ihom A`，它是 `tensorLeft A` 的右伴随；$A \otimes -$ 是函子，而 `ihom.adjunction A` 是这个伴随。证明形式为 @eq:mcc-closed 的双射。

```lean
import Mathlib.CategoryTheory.Monoidal.Closed.Basic
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] [MonoidalClosed C] (A X Y : C) :
    (A ⊗ X ⟶ Y) ≃ (X ⟶ (ihom A).obj Y) := by
  sorry
```
:::

::: lean exr:mcc-lean
:::

## 谈谈它

- $\mathsf{Set}$ 的结合子“显而易见”，然而定义却要求将其作为数据给出。如果一本书将 $(A \times B) \times C$ 与 $A \times (B \times C)$ 作为集合来等同，会有什么问题？
- “单子是自函子范畴中的幺半群”这句话是一个广为人知的玩笑。向一位了解幺半群和列表单子的朋友解释它，并说明每个词的含义。
- 一个小项目：使用包`monoidal`，将三股辫$s_1 s_2 s_1$写成 $V \otimes V \otimes V$ 上辫子的乘积，以符合符号规则，并与$s_2 s_1 s_2$作比较。
