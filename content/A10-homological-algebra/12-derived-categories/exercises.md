---
title: 练习
---

::: exercise exr:dcat-vector-spaces {level=1}
设$k$是一个域。$\mathsf{D}(k)$中哪些向量空间复形是零对象，$\mathsf{K}(k)$中哪些是零对象？求出对所有$n$的$\operatorname{Hom}_{\mathsf{D}(k)}(k, k[n])$。
:::

::: exercise exr:dcat-order-three {level=1}
对所有$n$求$\operatorname{Hom}_{\mathsf{D}(\mathsf{Ab})}(\mathbb{Z}/3, \mathbb{Z}/3[n])$。把$n = 1$的元素写成屋顶，并求它们的锥。
:::

::: exercise exr:dcat-resolution {level=1}
设$\varepsilon\colon P \to A$是一个投射分解。把$Q(\varepsilon)$的逆写成屋顶。对哪些$A$，它作为复形态射$g\colon A \to P$为$Q(g)$？
:::

::: exercise exr:dcat-truncation {level=1}
设$X$是次数$0$和$1$上的复形$A \xrightarrow{f} B$。写出关于$n = 0$的$X$的三角@eq:dcat-truncation。若$f$是单的，则$\mathsf{D}(\mathcal{A})$中的$X$是什么？若$f$是满的呢？
:::

::: exercise exr:dcat-semisimple {level=2}
设阿贝尔范畴$\mathcal{A}$中的每个短正合序列都分裂。证明$X \cong \bigoplus_i H^i(X)[-i]$在$\mathsf{K}(\mathcal{A})$中已成立，且$X \mapsto (H^i(X))_i$是从$\mathsf{D}^b(\mathcal{A})$到对象族$(A^i)_{i \in \mathbb{Z}}$的范畴的等价，其中只有有限多个对象不为$0$。
:::

::: exercise exr:dcat-invisible {level=2}
找出$\mathsf{D}(k[x])$中一个不是$0$且在上同调上为$0$的态射。把它写成屋顶，并求其锥。
:::

::: exercise exr:dcat-k-projective-lift {level=2}
设$P$是K-投射复形，$s\colon X \to Y$是拟同构。证明：对$\mathsf{K}(R)$中的每个$f\colon P \to Y$，$\mathsf{K}(R)$中恰有一个$g\colon P \to X$使得$sg = f$。并证明：对所有$s$具有这一性质，刻画了K-投射复形。
:::

::: exercise exr:dcat-perfect-groups {level=2}
设$X$是阿贝尔群的复形，具有$H^0(X) = \mathbb{Z} \oplus \mathbb{Z}/6$、$H^3(X) = \mathbb{Z}/4$且无其他上同调。给出一个有限生成自由群的有界复形，它在$\mathsf{D}(\mathsf{Ab})$中同构于$X$。求$n = 3$和$n = 4$的$\operatorname{Hom}(X, X[n])$。
:::

::: exercise exr:dcat-projectives {level=2}
设$\mathcal{A}$有足够多的投射模。陈述@thm:dcat-injectives对$\mathsf{D}^-(\mathcal{A})$的对偶，并由该定理或直接证明它。
:::

::: exercise exr:dcat-extension-sign {level=2}
设$\xi$是扩张$0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$。把它的态射$h\colon \mathbb{Z}/n \to \mathbb{Z}[1]$写成一个带自由分解的左屋顶，以及一个带$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$的右屋顶。把两者与$c(\xi)$比较。
:::

::: exercise exr:dcat-not-abelian {level=3}
证明$\mathsf{D}(\mathsf{Ab})$不是阿贝尔范畴。（提示：在阿贝尔范畴中，态射$2\colon \mathbb{Z} \to \mathbb{Z}$是一个满射后接一个单射。使用@prop:tria-mono-splits。）
:::

::: exercise exr:dcat-one-variable {level=3}
设$k$是一个域，$R = k[x]$。

1. 证明$\mathsf{D}^b(R)$中每个上同调有限生成的对象都是循环模$R/(f)[n]$的有限直和。
2. 求$a, b \geq 1$和所有$n$的$\operatorname{Hom}(R/(x^a), R/(x^b)[n])$。
3. 求所有态射$k \to R/(x^2)[1]$的锥，其中$x$在$k$上作用为$0$。
:::

::: exercise exr:dcat-standard {level=3}
证明标准对是$\mathsf{D}(\mathcal{A})$上的t-结构。（提示：对性质1，取屋顶$X \leftarrow W \to Y$，并使用$W$和$Y$的截断。）
:::

::: exercise exr:dcat-tilt {level=3}
证明@prop:dcat-tilt。（提示：对性质3，取子复形$A \subseteq X$，对$i < 0$令$A^i = X^i$，以$tH^0(X)$在$Z^0(X)$中的原像为$A^0$，并对$i > 0$令$A^i = 0$。）
:::

::: exercise exr:dcat-reconstruction {level=4 source=bondalorlov2001}
导出范畴在什么条件下能决定空间？设$\mathcal{T}$是$k$-线性三角范畴，其态射群都是有限维的。*塞尔函子*是$S$到$\mathcal{T}$的等价，并带有自然同构$\operatorname{Hom}(A, B) \cong \operatorname{Hom}(B, SA)^\ast$。

1. 证明：Serre函子在同构意义下唯一，并且它与每个$k$-线性等价在同构意义下交换。
2. 设$\mathcal{T}$是$k[x]$上复形构成的范畴，其中总上同调有限维。$1$的平移是该范畴上的塞尔函子。证明：使$\operatorname{Hom}(P, P)$为域的$P$，正是$k[x]/(p)$的平移，其中$p$不可约。
3. 项目。邦达尔与奥洛夫证明：典范类或反典范类为丰沛的光滑射影簇，可由其凝聚层的导出范畴重构。阅读他们如何用塞尔函子找出点。为什么该方法对椭圆曲线失效？
:::

::: exercise exr:dcat-generators {level=4 source=bondalvandenbergh2003}
需要多少个锥？设$\mathcal{T}$为三角范畴。对对象$G$，令$\langle G \rangle_1$由$G$的有限个平移的直和项构成。令$\langle G \rangle_{n+1}$由区分三角形$A \to X \to B \to A[1]$中的对象$X$的直和项构成，其中$A \in \langle G \rangle_n$，$B \in \langle G \rangle_1$。若对某个$n$有$\langle G \rangle_n = \mathcal{T}$，则对象$G$是*强生成元*。

1. 兰兰证明$R$在@def:tria-compact的意义下生成$\mathsf{D}(R)$。
2. 设$R$是遗传的且是左诺特的。证明$\langle R \rangle_2 = \mathsf{D}^b(\mathsf{mod}_R)$。
3. 项目。Bondal 和 Van den Bergh 证明：光滑代数簇上凝聚层的有界导出范畴有强生成元。阅读他们关于上同调函子的结论，并与@thm:tria-brown比较。
:::

::: exercise exr:dcat-two-terms {level=2 compute=true}
考虑$\mathbb{Z}/4$上自由模构成的复形$P^0 \to P^1$，位于度数$0$和$1$，秩至多为$2$。用将每个矩阵化为标准形的程序，求它们在$\mathsf{D}(\mathbb{Z}/4)$中的同构类。共有多少个同构类？其中有多少个的$P^0$和$P^1$秩都为$2$？
:::

::: exercise exr:dcat-lean-localization {level=1 lean=true}
Mathlib 中有任意阿贝尔范畴`C`的导出范畴`DerivedCategory C`，以及从复形出发的函子`DerivedCategory.Q`。证明它把拟同构映为同构。

```lean
import Mathlib

open CategoryTheory

universe w v u

example {C : Type u} [Category.{v} C] [Abelian C] [HasDerivedCategory.{w} C]
    {K L : CochainComplex C ℤ} (f : K ⟶ L) [QuasiIso f] :
    IsIso (DerivedCategory.Q.map f) := by
  sorry
```
:::

::: lean exr:dcat-lean-localization
:::
