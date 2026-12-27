---
title: 练习
---

::: exercise exr:tnsm-cyclic-pairs {level=1}
1. 求$\mathbb{Z}/8 \otimes \mathbb{Z}/12$、$\mathbb{Z}/9 \otimes \mathbb{Z}/10$和$\mathbb{Z}/15 \otimes \mathbb{Z}/25$。
2. 求$3 \otimes 5$在$\mathbb{Z}/8 \otimes \mathbb{Z}/12$中的阶。
3. $\mathbb{Z}/8 \otimes \mathbb{Z}/12$中的$96$个纯张量$a \otimes b$里，有多少个等于$0$？
:::

::: exercise exr:tnsm-q-qz {level=1}
1. 证明$\mathbb{Q} \otimes \mathbb{Q}/\mathbb{Z} = 0$，尽管$\mathbb{Q}/\mathbb{Z}$是无穷的。
2. 求$\mathbb{Q} \otimes (\mathbb{Z}^2 \oplus \mathbb{Z}/7)$和$\mathbb{Q}/\mathbb{Z} \otimes \mathbb{Z}/7$。
:::

::: exercise exr:tnsm-reals {level=1}
令$\mathbb{R}$通过右因子作用在$\mathbb{R} \otimes_{\mathbb{Q}} \mathbb{R}$上，即$c(a \otimes b) = a \otimes cb$。

1. 证明$\mathbb{R} \otimes_{\mathbb{Q}} \mathbb{R}$在$\mathbb{R}$上不是有限维的。利用$\mathbb{R}$在$\mathbb{Q}$上是无限维的，因为$\mathbb{Q}$可数而$\mathbb{R}$不可数。
2. 证明$\sqrt 2 \otimes 1 \neq 1 \otimes \sqrt 2$，而$2 \otimes 1 = 1 \otimes 2$。
:::

::: exercise exr:tnsm-pure-tensor {level=1}
在$\mathbb{Z}^2 \otimes \mathbb{Z}^2$中，用@thm:tnsm-free的基$e_i \otimes f_j$：

1. 把$2\, e_1 \otimes f_1 + 3\, e_1 \otimes f_2 + 4\, e_2 \otimes f_1 + 6\, e_2 \otimes f_2$写成纯张量$x \otimes y$，其中$x, y \in \mathbb{Z}^2$。
2. 证明 $e_1 \otimes f_2 + e_2 \otimes f_1$ 不是纯张量。
3. 证明$2\, e_1 \otimes f_1 + 2\, e_2 \otimes f_2$不是$\mathbb{Z}^2 \otimes \mathbb{Z}^2$中的纯张量，但它在$(\mathbb{Z}/2)^2 \otimes (\mathbb{Z}/2)^2$中的像是纯张量。
:::

::: exercise exr:tnsm-base-change-group {level=1}
设$M = \mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}^2$。求$M$分别到$\mathbb{Q}$、$\mathbb{F}_2$、$\mathbb{F}_3$和$\mathbb{F}_5$的基变换的维数。
:::

::: exercise exr:tnsm-poly-mod-n {level=2}
1. 证明作为环，$\mathbb{Z}[x] \otimes_{\mathbb{Z}} \mathbb{Z}/n \cong (\mathbb{Z}/n)[x]$。
2. 设$A = \mathbb{Z}[x]/(x^2 + x + 1)$。仿照@ex:tnsm-gaussian-mod-p，对$p = 2$、$3$和$7$描述环$A \otimes_{\mathbb{Z}} \mathbb{F}_p$。对$p = 7$，给出两个幂等元。
:::

::: exercise exr:tnsm-groups-two {level=2}
1. 使用@alg:tnsm-groups求$(\mathbb{Z}/6 \oplus \mathbb{Z}/36) \otimes (\mathbb{Z}/4 \oplus \mathbb{Z}/24)$的不变因子及其阶。
2. 设$A$和$B$是有限阿贝尔群。证明$A \otimes B = 0$当且仅当$|A|$与$|B|$互素。
3. 证明：当$A$是有限循环群时，$A \otimes A \cong A$。并找出一个有限阿贝尔群$A$，使$A \otimes A \not\cong A$。
:::

::: exercise exr:tnsm-qi-qi {level=2}
1. 证明 $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{Q}(i) \cong \mathbb{Q}(i) \times \mathbb{Q}(i)$，并用 $1 \otimes 1$ 和 $i \otimes i$ 表示两个幂等元。
2. 证明$\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt 2)$是$\mathbb{Q}$上的次数为$4$的域。
3. 求 $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{R}$ 和 $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{C}$。
:::

::: exercise exr:tnsm-compute {level=2 compute=true}
用`FieldFactors`的`examples/A6/tensor`，或自己编写遵循@alg:tnsm-fields的程序，把每个张量积写成域的乘积，并给出平移$s$和因子$h_i$。

1. 求$K = \mathbb{Q}(\sqrt[4]{2}) = \mathbb{Q}[x]/(x^4 - 2)$的$K \otimes_{\mathbb{Q}} K$。
2. 求$K = \mathbb{Q}[x]/(x^4 + 1)$的$K \otimes_{\mathbb{Q}} K$。
3. 求$\mathbb{Q}(\sqrt[3]{2}) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt{-3})$和$\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt[4]{2})$。
4. 四种情况中，哪一种的张量积是域？哪一种的张量积是某个域的若干份的乘积？
:::

::: exercise exr:tnsm-lean {level=2 lean=true}
在 Mathlib 中，`TensorProduct.lid R M : R ⊗[R] M ≃ₗ[R] M`是@prop:tnsm-unit的同构，`TensorProduct.lid_tmul`说明它把`r ⊗ₜ m`映到`r • m`。在 Mathlib 中，阿贝尔群是$\mathbb{Z}$-模，这由实例`AddCommGroup.toIntModule`给出。证明对每个阿贝尔群$M$，有$\mathbb{Z} \otimes_{\mathbb{Z}} M \cong M$，且该同构把$3 \otimes m$映到$3m$。

```lean
open scoped TensorProduct

example (M : Type*) [AddCommGroup M] : ℤ ⊗[ℤ] M ≃ₗ[ℤ] M :=
  sorry

example (M : Type*) [AddCommGroup M] (m : M) :
    TensorProduct.lid ℤ M ((3 : ℤ) ⊗ₜ m) = (3 : ℤ) • m :=
  sorry
```
:::

::: exercise exr:tnsm-quaternions {level=3}
设$\mathbb{H}$为四元数，是在$\mathbb{R}$上以$1, i, j, k$为基的代数。设$\rho : \mathbb{H} \to M_2(\mathbb{C})$是$\mathbb{R}$-线性映射，满足
$$ \rho(1) = I_2, \quad \rho(i) = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}, \quad \rho(j) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \quad \rho(k) = \rho(i)\rho(j) . $$

1. 证明$\rho$是$\mathbb{R}$-代数同态。
2. 证明存在$\mathbb{R}$-代数同态$h : \mathbb{C} \otimes_{\mathbb{R}} \mathbb{H} \to M_2(\mathbb{C})$，满足$h(z \otimes q) = z\rho(q)$。@thm:tnsm-algebra的第 3 部分不适用，因为$M_2(\mathbb{C})$不是交换的，所以直接验证乘积。
3. 证明$h$是同构，因此$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{H} \cong M_2(\mathbb{C})$。
:::

::: exercise exr:tnsm-number-fields-reals {level=3}
设$f \in \mathbb{Q}[x]$是首一的不可约多项式，次数为$n$，有$r$个实根和$2c$个非实根，且令$K = \mathbb{Q}[x]/(f)$。

1. 证明作为环，$K \otimes_{\mathbb{Q}} \mathbb{R} \cong \mathbb{R}^r \times \mathbb{C}^c$。
2. 对$x^3 - 2$、$x^4 - 2$和$x^4 + 1$，分别求$r$和$c$。
:::

::: exercise exr:tnsm-whitney1938 {level=4 source=whitney1938}
Whitney 用生成元和关系定义了两个阿贝尔群的张量积，如@def:tnsm-tensor-product所示。一个阿贝尔群若唯一的有限阶元素是$0$，就称为无挠群。

1. 设$A$和$B$是有限生成阿贝尔群，秩分别为$r$和$s$，挠部分分别为$A_t$和$B_t$。证明$A \otimes B \cong \mathbb{Z}^{rs} \oplus B_t^r \oplus A_t^s \oplus (A_t \otimes B_t)$。
2. 设$A$和$B$为任意阿贝尔群，且$x \in A \otimes B$。证明$x$是某个$x' \in A' \otimes B'$的像，其中$A' \subseteq A$和$B' \subseteq B$是有限生成的。此外，若$x'$在$A \otimes B$中映射到$0$，则它在$A'' \otimes B''$中映射到$0$，对某些有限生成的$A'' \supseteq A'$和$B'' \supseteq B'$，分别属于$A$和$B$。
3. 利用第 2 部分证明：当$A$和$B$无挠时，$A \otimes B$也无挠。
:::

::: exercise exr:tnsm-lam1999 {level=4 source=lam1999}
@sec:tnsm-right-exact的例子说明$\mathbb{Z}/2$不是平的：与之张量后，单射映射不再保持单射。本题表明$\mathbb{Q}$在$\mathbb{Z}$上是平的。

1. 证明$\mathbb{Q} \otimes N$中的每一个元素都是$\frac1n \otimes y$对于某个$n \geq 1$和$y \in N$。
2. 证明$\frac1n \otimes y = 0$在$\mathbb{Q} \otimes N$中成立，当且仅当存在某个$k \geq 1$使得$ky = 0$成立。一个方向用@prop:tnsm-q-torsion；另一个方向按构造$\mathbb{Q}$的方式，由$\mathbb{Z}$构造分数$y/n$的群$N_{\mathbb{Q}}$，并构造一个平衡映射$\mathbb{Q} \times N \to N_{\mathbb{Q}}$。
3. 设$f : M \to N$是阿贝尔群的一个单射同态。证明$1 \otimes f : \mathbb{Q} \otimes M \to \mathbb{Q} \otimes N$也是单射。
:::
