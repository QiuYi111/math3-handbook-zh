---
title: 答案与解法
---

## 自我检测

::: answer chk:dcat-opening
1. 第一个直和项的包含$P \to P' = P \oplus (\mathbb{Z} \xrightarrow{1} \mathbb{Z})$。一个复合是$1_P$。另一个复合与$1_{P'}$相差对第二个直和项的投影，而这一投影可缩。
2. 一个态射是同态$\mathbb{Z}/2 \to \mathbb{Q}/\mathbb{Z}$，使它与$2$的复合成为$0$。这样的同态有两个：$0$和包含映射。由于$I^{-1} = 0$，不存在同伦。因此在$\mathsf{K}(\mathsf{Ab})$中有两个态射。
3. 态射$X \to 0$是准同构，所以$F(X) \cong F(0) = 0$。
:::

::: answer chk:dcat-definition
1. 当$0 \to A \to B \to B/f(A) \to 0$时，余核为$B/f(A)$，这由@thm:dcat-triangulated给出。
2. 总是。复形$\tau^{\ge n+1}X$只有度数$\geq n + 1$有上同调，而$(\tau^{\le n}X)[1]$只有度数$\leq n - 1$有上同调。
3. 向量空间的无环复形可缩，因此$\mathcal{N}$由$\mathsf{K}(\mathcal{A})$的零对象构成。拟同构的锥可缩，所以它在$\mathsf{K}(\mathcal{A})$中已经是同构。因此$\mathsf{K}(\mathcal{A})$就是它自身的局部化。
:::

::: answer chk:dcat-ext
1. 若有足够多的内射对象或投射对象，这个群就是$\operatorname{Ext}^{-1}(A, B) = 0$。一般情况下，@thm:dcat-embedding的证明仍然有效：把屋顶中的$W$换成$\tau^{\le 0}W$。从它到只在度$1$有一项的$B[-1]$的态射是$0$。
2. 是态射$0$，因为对分裂扩张有$c(\xi) = 0$。
3. 它是$\operatorname{Ext}^1(\mathbb{Z}/6, \mathbb{Z}) \cong \mathbb{Z}/6$。扩展$0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$属于一个生成元，因为中间群没有挠元素。
:::

::: answer chk:dcat-injectives
1. 第2部分。复形$I$和$J$在$\mathsf{D}^+(\mathcal{A})$中同构，因为二者都与该对象同构。该函子是完全忠实的，所以它们在$\mathsf{K}(\mathcal{A})$中也同构。
2. 在@lem:resl-acyclic-maps中。同伦是逐度构造的，从$I$的最低项以下开始。
3. 不对。群 $H^0(\mathbb{Q}/\mathbb{Z}) = \mathbb{Q}/\mathbb{Z}$不是由有限个元素生成的。
:::

::: answer chk:dcat-unbounded
1. 是的。向量空间的无环复形$N$可缩，所以每个态射$P \to N$都同伦于$0$。
2. 设$x = (x_n)$非零，并设$n$是满足$x_n \neq 0$的最小指标。向量$(1 - i)(x)$在$n$处的分量是$x_n \neq 0$。
3. 这个同构（恒等态射）是从 K-投射复形 $P$ 到无环复形 $P$ 的态射。因此它同伦于 $0$。
:::

::: answer chk:dcat-hereditary
1. 由@thm:dcat-hereditary可知，它们全部如此。
2. 由@eq:dcat-hereditary-hom可知，它是$\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2)^2 \times \operatorname{Ext}^1(\mathbb{Z}/2, \mathbb{Z}/2)$，阶为$8$。最后一个因子是$\operatorname{Ext}^1(H^1(X), H^0(X))$。
3. 二、类 $e(X)$属于一个阶为 $2$的群，且 $X$由它在同构意义下唯一确定，因为 $X[1]$是 $e(X)$的锥。这两种情形分别是和与 @ex:dcat-z4-complex的复形。
:::

::: answer chk:dcat-t-structures
1. 仅针对$n = 0$，因为$H^{-n}(X[n]) = H^0(X) \neq 0$。
2. 挠群。这些是心范畴中满足$H^{-1}(X) = 0$的对象。
3. 设$A \to X \to B$和$A' \to X \to B'$是两个这样的三角形。群$\operatorname{Hom}(A, B')$和$\operatorname{Hom}(A, B'[-1])$是$0$。因此由@prop:tria-long-exact可知$\operatorname{Hom}(A, A') \to \operatorname{Hom}(A, X)$是双射，并且在$1_X$之上恰有一个态射$A \to A'$。将$A$和$A'$互换，同样的结论成立，所以存在$X$之上的$A \cong A'$。于是由@prop:tria-five可得$B \cong B'$。
:::

::: answer chk:dcat-perfect
1. 不对，它有无穷多个非零上同调群。由@thm:dcat-perfect可知它也不是紧的。
2. 那些满足$\bigoplus_i H^i(X)$为有限维的。
3. 取$X$为有界投射模复形。该群是$H^n\operatorname{Hom}^\bullet(X, Y)$，并且$\operatorname{Hom}(X^{-n}, Y)$只在有限多个$n$处非零。
:::

## 练习题

::: solution exr:dcat-vector-spaces
在这两个范畴中，零对象都是零调复形。在$\mathsf{D}(k)$中这是@prop:dcat-roofs；而在$\mathsf{K}(k)$中也成立，因为向量空间的零调复形是可缩的。群$\operatorname{Hom}(k, k[n]) = \operatorname{Ext}_k^n(k, k)$在$n = 0$时是$k$，在$0$时是【7+】。
:::

::: solution exr:dcat-order-three
它是$\operatorname{Ext}^n(\mathbb{Z}/3, \mathbb{Z}/3)$，所以当$n = 0$或$n = 1$时它阶为$3$，其他情况下为$0$。设$P$在次数$-1$和$0$处为$\mathbb{Z} \xrightarrow{3} \mathbb{Z}$。当$n = 1$时，其中的元素是屋顶$\mathbb{Z}/3 \leftarrow P \to \mathbb{Z}/3[1]$，其中第二个箭头在次数$-1$处为$x \mapsto cx$，且$c \in \mathbb{Z}/3$。当$c = 0$时，锥为$(\mathbb{Z}/3 \oplus \mathbb{Z}/3)[1]$。当$c = \pm 1$时，这个屋顶是不分裂扩张的态射，所以中间群为$\mathbb{Z}/9$。锥为$\mathbb{Z}/9[1]$。
:::

::: solution exr:dcat-resolution
逆是屋顶$A \xleftarrow{\varepsilon} P \xrightarrow{1} P$，即$Q(1_P)Q(\varepsilon)^{-1}$。若它为$Q(g)$，则由@thm:dcat-embedding可得$\varepsilon g = 1_A$，其中$g\colon A \to P^0$。所以$A$是$P^0$的直和项，从而是投射的。反之，若$A$是投射的，则$P^0 \to A$有截面$g$，且$Q(\varepsilon)Q(g) = 1$。所以条件是$A$是投射的。
:::

::: solution exr:dcat-truncation
这里$\tau^{\le 0}X = \ker f$，次数为$0$；且$\tau^{\ge 1}X = \operatorname{coker} f$，次数为$1$。该三角形是
$$ \ker f \to X \to (\operatorname{coker} f)[-1] \to (\ker f)[1] . $$
如果$f$是单射，则$X \cong (\operatorname{coker} f)[-1]$。如果$f$是满射，则$X \cong \ker f$。
:::

::: solution exr:dcat-semisimple
序列$0 \to Z^i \to X^i \to B^{i+1} \to 0$和$0 \to B^i \to Z^i \to H^i \to 0$分裂。所以$X^i \cong B^i \oplus H^i \oplus B^{i+1}$，且$d$是从$X^i$最后一个直和项到$X^{i+1}$第一个直和项的恒等态射。所以$X$是$\bigoplus_i H^i[-i]$与各复形$B^{i+1} \xrightarrow{1} B^{i+1}$的直和，而这些复形之和是可缩的。这是第一个结论。特别地，每个零调复形都是可缩的，所以$\mathsf{D}(\mathcal{A}) = \mathsf{K}(\mathcal{A})$。在微分为零的复形之间，同伦只有$0$。所以态射$\bigoplus A^i[-i] \to \bigoplus B^i[-i]$就是一族态射$A^i \to B^i$。
:::

::: solution exr:dcat-invisible
设$x$以$0$作用于$k$，设$K$为在次数$-1$和$0$处为$k[x] \xrightarrow{x} k[x]$的复形，并设$\varepsilon\colon K \to k$为该复形的分解。屋顶$k \xleftarrow{\varepsilon} K \xrightarrow{g} k[1]$中，$g$是次数$-1$处的投影$k[x] \to k$，它是$\operatorname{Ext}^1(k, k) = k$的一个生成元。所以它不是$0$。在上同调上它是$0$，因为$k$和$k[1]$的上同调出现在不同次数。它在差一个符号的意义下是扩张$k[x]/(x^2)$的类，所以它的锥是$k[x]/(x^2)[1]$。
:::

::: solution exr:dcat-k-projective-lift
在映射为$\operatorname{Hom}_{\mathsf{K}(R)}(P, X) \to \operatorname{Hom}_{\mathsf{K}(R)}(P, Y)$和$\operatorname{Hom}_{\mathsf{D}(R)}(P, X) \to \operatorname{Hom}_{\mathsf{D}(R)}(P, Y)$的方块中，竖直映射由@prop:dcat-hom可知是双射。下方映射是双射，因为$Q(s)$是同构。所以上方映射也是双射。反之，设$P$具有该性质，并设$N$是零调的。态射$N \to 0$是拟同构，所以$\operatorname{Hom}_{\mathsf{K}(R)}(P, N) = 0$。对所有$N[n]$都成立，因此$\operatorname{Hom}^\bullet(P, N)$是零调的。
:::

::: solution exr:dcat-perfect-groups
由@thm:dcat-hereditary可知$X \cong \mathbb{Z} \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/4[-3]$。将每个直和项分解。该复形在次数$-1$处为$\mathbb{Z}$，在次数$0$处为$\mathbb{Z}^2$，在次数$2$处为$\mathbb{Z}$，在次数$3$处为$\mathbb{Z}$。微分是$1 \mapsto (0, 6)$和$1 \mapsto 4$。

现在用@eq:dcat-hereditary-hom来计算$X$和$X[n]$。对于$n = 3$，只有$\operatorname{Hom}(H^0(X), H^3(X)) = \operatorname{Hom}(\mathbb{Z} \oplus \mathbb{Z}/6, \mathbb{Z}/4) \cong \mathbb{Z}/4 \oplus \mathbb{Z}/2$存在。对于$n = 4$，只有$\operatorname{Ext}^1(H^0(X), H^3(X)) = \operatorname{Ext}^1(\mathbb{Z}/6, \mathbb{Z}/4) \cong \mathbb{Z}/2$存在。
:::

::: solution exr:dcat-projectives
设$\mathsf{K}^-(\operatorname{Proj}\mathcal{A})$是上有界投射对象复形的范畴。对其中每个$P$和每个$X$，映射$\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, X) \to \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(P, X)$是双射，并且$\mathsf{K}^-(\operatorname{Proj}\mathcal{A}) \to \mathsf{D}^-(\mathcal{A})$是三角范畴的等价。第一个结论由@prop:dcat-hom与@cor:resl-complex-projective的第2部分得出。对于第二个结论，设$H^i(X) = 0$对$i > m$成立。则$\tau^{\le m}X \to X$是拟同构，且由该推论的准同构$P \to \tau^{\le m}X$。还可以把@thm:dcat-injectives应用于$\mathcal{A}^{\mathrm{op}}$。
:::

::: solution exr:dcat-extension-sign
设$P$在次数$-1$和$0$处为$\mathbb{Z} \xrightarrow{n} \mathbb{Z}$。在@thm:dcat-ext的证明中有$\lambda = 1$，而$ik = \lambda d$说明$nk = n$，所以$k = 1$。左边屋顶是$\mathbb{Z}/n \xleftarrow{\varepsilon} P \xrightarrow{k} \mathbb{Z}[1]$，其中$k = 1$在次数$-1$处。

设$I$为$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$。映射$\mu\colon \mathbb{Z} \to \mathbb{Q}$满足$\mu i = \eta$，是$\mu(e) = e/n$。所以$g\colon \mathbb{Z}/n \to \mathbb{Q}/\mathbb{Z}$是$g(1) = 1/n$，右边屋顶是$\mathbb{Z}/n \xrightarrow{g} I[1] \leftarrow \mathbb{Z}[1]$。两种记法中都有$c(\xi) = -h$。它是$-k$的类，也是$-g$的类。
:::

::: solution exr:dcat-not-abelian
假设它是阿贝尔的。则$2\colon \mathbb{Z} \to \mathbb{Z}$是满射$p\colon \mathbb{Z} \to J$与单射$j\colon J \to \mathbb{Z}$的复合。在三角范畴中，由@prop:tria-mono-splits可知$j$有左逆$r$。对偶论证给出$p$的右逆$s$。所以$jr$是$\operatorname{End}(\mathbb{Z}) = \mathbb{Z}$中的幂等元，且它是$0$或$1$。若它是$0$，则$j = jrj = 0$和$2 = 0$，这是矛盾的。所以$jr = 1$，且$j$是同构。同理$sp = 1$，且$p$是同构。于是$2 = jp$是$\mathbb{Z}$的同构，这是矛盾的。
:::

::: solution exr:dcat-one-variable
1. 环$R$是主理想整环。由@thm:dcat-hereditary可知该对象是$\bigoplus_i H^i[-i]$，且每个有限生成模都是循环模的有限直和。自由直和项是满足$f = 0$的$R/(f)$。
2. 用第一个模的分解$R \xrightarrow{x^a} R$，我们得到$x^a$在$R/(x^b)$上的核与余核。两者的维数都是$\min(a, b)$。所以当$n = 0$和$n = 1$时维数是$\min(a, b)$；对所有其他$n$，群是$0$。
3. 对态射$0$，锥是$k[1] \oplus R/(x^2)[1]$。非零态射属于一个不分裂的扩张$0 \to R/(x^2) \to E \to k \to 0$。模$E$由$1 \in k$的一个原像$u$生成，因为$xu$生成$R/(x^2)$。否则可以改变$u$使$xu = 0$。所以$E \cong R/(x^3)$，锥是$R/(x^3)[1]$。
:::

::: solution exr:dcat-standard
*性质1.* 设$X$属于第一类，$Y$属于第二类。我们可以把$Y$换成$\tau^{\ge 1}Y$，所以当$i < 1$时$Y^i = 0$。设$X \leftarrow W \to Y$是一个屋顶。那么当$i > 0$时$H^i(W) = 0$，所以$\tau^{\le 0}W \to W$是拟同构，我们可以把$W$换成$\tau^{\le 0}W$。现在$W$和$Y$没有共同的非零项次数，所以$W \to Y$是$0$。

*性质2.* 我们有$H^i(X[1]) = H^{i+1}(X)$和$H^i(Y[-1]) = H^{i-1}(Y)$，所以$X[1]$在次数$-1$以上没有上同调，而$Y[-1]$在次数$2$以下没有上同调。两者都留在各自的类中。

*性质3.* 由$n = 0$可知，这就是三角形@eq:dcat-truncation。
:::

::: solution exr:dcat-tilt
*性质1.* 设$X$和$Y$分别属于两个类。如上一解法，设当$i < 0$时$Y^i = 0$，并设屋顶为$X \leftarrow W \to Y$，其中当$i > 0$时$W^i = 0$。态射$W \to Y$只有分量$W^0 \to Y^0$。它在$B^0(W)$上是$0$，且取值在$Z^0(Y) = H^0(Y)$中。所以它由从$H^0(W) \cong H^0(X)$到$H^0(Y)$的同态给出。第一个群是挠群，第二个群是无挠的，所以该同态是$0$。

*性质2.* 如果$X$在$\mathcal{T}^{\le 0}$中，则$H^i(X[1]) = 0$对$i > -1$成立。如果$Y$在$\mathcal{T}^{\ge 1}$中，则$H^i(Y[-1]) = 0$对$i < 1$成立。在两种情况下，度数为$0$的群都是$0$。

*性质3.* 提示中$A^i$形式的复形构成一个子复形，因为$A^0$包含$B^0(X)$。对$i < 0$，我们有$H^i(A) = H^i(X)$；对$i > 0$，我们有$H^0(A) = tH^0(X)$和$H^i(A) = 0$。因此$A$在$\mathcal{T}^{\le 0}$中。在$0 \to A \to X \to X/A \to 0$的长正合序列中，映射$H^i(A) \to H^i(X)$对$i < 0$是同构，对$i = 0$是单射。因此对$i < 0$，有$H^i(X/A) = 0$；且$H^0(X/A) = H^0(X)/tH^0(X)$是无挠的。所以$X/A$在$\mathcal{T}^{\ge 1}$中。

*心*。对象 $X = Y[1]$ 及其 $Y$ ∈ $\mathcal{T}^{\ge 1}$ 满足：对$i < -1$有$H^i(X) = 0$，且其$H^{-1}(X)$无挠。在$\mathcal{T}^{\le 0}$的条件下，这正是命题中的描述。
:::

::: solution exr:dcat-reconstruction
1. 对于两个 Serre 函子 $S$ 和 $S'$，有$\operatorname{Hom}(B, SA) \cong \operatorname{Hom}(A, B)^\ast \cong \operatorname{Hom}(B, S'A)$，它对$B$和$A$自然。由 Yoneda 引理，得$S \cong S'$。设$\Phi\colon \mathcal{T} \to \mathcal{T}'$是$k$-线性等价。则$\operatorname{Hom}(\Phi B, \Phi SA) \cong \operatorname{Hom}(A, B)^\ast \cong \operatorname{Hom}(\Phi A, \Phi B)^\ast \cong \operatorname{Hom}(\Phi B, S'\Phi A)$，且每个对象都同构于某个$\Phi B$。因此$\Phi S \cong S'\Phi$。
2. 若$\operatorname{Hom}(P, P)$是域，则$P$除$0$和$1$外没有幂等元，因此它不是两个非零对象的直和。由@exr:dcat-one-variable，$P$是模$k[x]/(f)$的若干移位的和。由中国剩余定理，其中每个都是模$k[x]/(p^m)$的和。因此$P \cong k[x]/(p^m)[n]$，其中$p$不可约，且$m \geq 1$。其自同态环是$k[x]/(p^m)$，而它恰好在$m = 1$时是域。
3. 本部分是一个课题。维数为$n$的簇上一点$x$给出一个摩天大楼层$P$，满足$SP \cong P[n]$，对$i < 0$有$\operatorname{Hom}(P, P[i]) = 0$，并有域$\operatorname{Hom}(P, P)$。这些条件只用到$S$和移位。若典范类或反典范类是丰沛的，则除移位外，没有其他对象满足这些条件。在椭圆曲线上，典范类是平凡的，所以$S$是平移$1$。于是每个线丛也满足这些条件。
:::

::: solution exr:dcat-generators
1. 我们有$\operatorname{Hom}(R, X[n]) = H^n(X)$。如果这些群都是$0$，那么$X$是无环的，因此$X \cong 0$。
2. 有限生成投射模是某个$R^n$的直和项。因此这类模有限个移位的和属于$\langle R \rangle_1$。设$X$∈$\mathsf{D}^b(\mathsf{mod}_R)$。由@thm:dcat-hereditary，它是有限个模$M[i]$的和，其中$M$有限生成。每个$M$都有由有限生成投射模构成的正合序列$0 \to P_1 \to P_0 \to M \to 0$。它给出三角形$P_0 \to M \to P_1[1] \to P_0[1]$。将这些三角形的移位求和，可知$X$∈$\langle R \rangle_2$。反之，上同调有限生成的有界复形包含$R$，且对所有运算封闭。
3. 本部分是一个项目。结论是布朗型的一个定理：在光滑且紧致的代数簇上，从有界导出范畴到向量空间的有限型反变上同调函子是可表示的。这里没有使用无限直和。强生成元取而代之，因为每个对象都可以在有限步内达到。
:::

::: solution exr:dcat-two-terms
在$\mathbb{Z}/4$上，行、列运算把每个矩阵化为对角形式，对角元为$1$、$2$和$0$。对角元$1$给出一个可缩直和项。因此$X$是$s$个$\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$、$k$个$\mathbb{Z}/4$和$l$个$\mathbb{Z}/4[-1]$的和。条件是$s + k \leq 2$和$s + l \leq 2$。这些数由$H^0(X)$和$H^1(X)$的阶，以及$2H^0(X)$的阶决定。有$9$个类满足$s = 0$，$4$个满足$s = 1$，$1$个满足$s = 2$。所以共有$14$个。

如果两个秩都是$2$，则可缩部分的秩相同，所以$k = l$。剩下$s + k \leq 2$，它给出$6$个类。在`examples/A10/dcat`中的检验遍历所有$256$个大小为$2 \times 2$的矩阵，得到同样的$6$个类。
:::

::: solution exr:dcat-lean-localization
Mathlib 中的双向命题表述为 `DerivedCategory.isIso_Q_map_iff_quasiIso`。

```lean
import Mathlib

open CategoryTheory

universe w v u

example {C : Type u} [Category.{v} C] [Abelian C] [HasDerivedCategory.{w} C]
    {K L : CochainComplex C ℤ} (f : K ⟶ L) [QuasiIso f] :
    IsIso (DerivedCategory.Q.map f) := by
  rw [DerivedCategory.isIso_Q_map_iff_quasiIso]
  infer_instance
```
:::
