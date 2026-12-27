---
title: 答案与解法
---

## 自我检测

::: answer chk:tria-opening
1. 是的。存在线性映射$r$，满足$rf = 1$，且该等式在$\mathsf{K}(\mathsf{Vect}_k)$中也成立。若在其中$fe = 0$，则$e = rfe = 0$。
2. 设$p\colon \mathbb{Z} \to \mathbb{Z}/2$，并设$\iota\colon \mathbb{Z}/2 \to \operatorname{cone}(p)$。则在$\mathsf{K}(\mathsf{Ab})$中$\iota p = 0$。从$0$到$\iota$的同伦是满足$ps = 1$的$s\colon \mathbb{Z}/2 \to \mathbb{Z}$。但$s = 0$，所以$\iota \neq 0$。
3. 对偶数整数，条件是$n = 2s$。
:::

::: answer chk:tria-axioms
1. $X \xrightarrow{-1} X \to 0 \to X[1]$，因为 $-u[1] = 1$。
2. 由@prop:tria-five得$Q = 0$。因此$f$是同构，且$g = 0$。
3. 对所有$n$，$\operatorname{Hom}(W, Y[n]) \cong \operatorname{Hom}(W, Z[n])$，由与$v[n]$的复合得到。
:::

::: answer chk:tria-homotopy-category
1. $c(x, y) = (ax, by)$。任何其他$s$都满足$ds + sd = 0$，所以它是复形的态射$A[1] \to B'$。它把$c$改变$\iota' s \pi$。
2. 这里$f(x, y) = (x, vy)$，$g(x, z) = (x, z)$和$h(y, z) = (0, y)$。所以$R = Q$和$g = 1$。由于$P = \operatorname{cone}(1)$是可缩的，在$\mathsf{K}(\mathcal{A})$中$f = 0$和$h = 0$。
3. 对$u = m$和$v = n$，条件是$1 = ns^0 - ms^{-1}$。它有解当且仅当$m$和$n$除$\pm 1$外没有公因数。
:::

::: answer chk:tria-homological
1. $F$把这个三角形映成好三角形。若其中两个对象是$0$，则由TR2和@prop:tria-five的第3部分，第三个也是。
2. 是的，因为$\operatorname{Hom}(\mathbb{Z}^r, X) = H^0(X)^r$。群$\mathbb{Z}^{(\mathbb{N})}$不是紧对象：它的恒等映射是到$\mathbb{Z}$的若干副本直和的态射，但它不在$\operatorname{Hom}(\mathbb{Z}^{(\mathbb{N})}, \mathbb{Z})$中各群的直和中。
3. 这个类是$1 - 1 = 0$。但$P_6 \not\cong 0$，因为$H^0(P_6) = \mathbb{Z}/6$。
:::

::: answer chk:tria-fractions
1. 只有一个对象、自同态环为$\mathbb{Q}$的范畴。
2. $Q(0)$是一个同构，并且它是$0$（在加法范畴中）。所以$Q(X) = 0$。
3. 它们代表$3/2$和$5/6$。一个补全取$x = 2$、$f' = 1$，因为$3 \cdot 2 = 6 \cdot 1$。复合对应屋顶$(4, 5)$，它等于$5/4$。
:::

::: answer chk:tria-verdier
1. 当$\mathcal{N} = 0$时，类$S_{\mathcal{N}}$只含同构，所以$\mathcal{T}/\mathcal{N} = \mathcal{T}$。当$\mathcal{N} = \mathcal{T}$时，商中的所有对象都是$0$。
2. 投影$X \oplus N \to X$的第三个对象是$N[1]$，所以它在$S_{\mathcal{N}}$中。
3. $\mathbb{Z}$的自同态环变为$\mathbb{Q}$，所以$\mathbb{Z}$不是$0$。对象$P_6$在$\mathcal{N}$中，并变为$0$。
:::

::: answer chk:tria-limits
1. 第一个是$X$。在第二个中，$1 - j$是恒等映射，所以望远镜是$0$。
2. 步骤 $\operatorname{Hom}(C, \bigoplus X_n) = \bigoplus \operatorname{Hom}(C, X_n)$。
3. 该极限是$\operatorname{Hom}(\mathbb{Z}, \mathbb{Z}[1]) = 0$的极限。因此$\operatorname{Hom}(T, \mathbb{Z}[1])$是$\cdots \xrightarrow{2} \mathbb{Z} \xrightarrow{2} \mathbb{Z}$的$R^1\lim$，即$\mathbb{Z}_2/\mathbb{Z}$，涉及$2$进整数$\mathbb{Z}_2$。
:::

## 练习题

::: solution exr:tria-rotate
第三步给出$(-u[1], -v[1], -w[1])$，第四步给出$(-v[1], -w[1], u[2])$，第五步。
$$ Z[1] \xrightarrow{\ -w[1]\ } X[2] \xrightarrow{\ u[2]\ } Y[2] \xrightarrow{\ v[2]\ } Z[2] . $$
:::

::: solution exr:tria-iso
三元组$(1_X, u, 0)$是三角形$X \xrightarrow{1} X \to 0 \to X[1]$到该三角形的同构。因此适用TR1。
:::

::: solution exr:tria-k0-shift
我们知道$[X[1]] = -[X]$。把$X$换成$X[-1]$后，这成为$[X[-1]] = -[X]$，归纳可得该公式。三角形$X \to X \oplus Y \to Y \xrightarrow{0} X[1]$是$X \xrightarrow{1} X \to 0 \to X[1]$与$0 \to Y \xrightarrow{1} Y \to 0$的和，所以由@exr:tria-sum可知它是好三角形。这给出第二个公式。群中的一个元素是有限个$\pm[X_i]$之和。它是对象$X_i$与$X_i[1]$直和的类，对应符号$+$和$-$。
:::

::: solution exr:tria-sum
设$(u, v, w)$与$(u', v', w')$可区分，取一个区分三角形$X \oplus X' \xrightarrow{u \oplus u'} Y \oplus Y' \to C \to (X \oplus X')[1]$。对投影应用TR3，得到$C \to Z$和$C \to Z'$。它们合起来构成一个态射$c\colon C \to Z \oplus Z'$，而$(1, 1, c)$是到两个三角形之和的态射。函子$\operatorname{Hom}(W, -)$使两行都成为正合列。由五项引理，对每个$W$，$\operatorname{Hom}(W, c)$是双射，因此$c$是同构，TR1适用。

态射$0\colon X' \to X$是$X' \to 0$与$0 \to X$的和。它们的第三对象分别是$X'[1]$和$X$。所以答案是$X \oplus X'[1]$。
:::

::: solution exr:tria-composites
前两个对象上分别标以$1_X$和$u$的方块从$X \xrightarrow{1} X \to 0 \to X[1]$到$(u, v, w)$，且它可交换。由TR3，存在一个$c\colon 0 \to Z$满足$vu = c \circ 0 = 0$。对$(v, w, -u[1])$而言，这说明$wv = 0$；对下一次旋转而言，这说明$-u[1]w = 0$。
:::

::: solution exr:tria-mono-splits
设$u$是单射。由@prop:tria-composites平移$-1$后，得到$u \circ w[-1] = 0$。因此有$w[-1] = 0$和$w = 0$。

设$w = 0$。在@eq:tria-hom-into中取$W = X$，元素$1_X$映到$\pm w[-1] = 0$。因此它来自一个$r\colon Y \to X$，且$ru = 1$。在@eq:tria-hom-out中取$W = Z$，元素$1_Z$映到$w = 0$。因此它来自一个$s\colon Z \to Y$，且$vs = 1$。

若$ru = 1$，则$u$是单射。若$vs = 1$，则$w = wvs = 0$。
:::

::: solution exr:tria-two-of-three
@prop:tria-five的第一部分处理$a$和$b$。三元组$(b, c, a[1])$是旋转三角形之间的态射。所以若$b$和$c$是同构，则$a[1]$也是同构，$a$也是。再旋转一次可处理$c$和$a$。

对第二个问题，答案是否定的。在每个$n$下，设$V$为$\mathsf{K}(\mathsf{Vect}_k)$中可数多个$k[n]$的拷贝之和。则$V \cong V \oplus V \cong V \oplus V[1]$。第一个包含映射$V \to V \oplus V \cong V$的第三个对象也是$V$。$0\colon V \to V$的第三个对象是$V \oplus V[1] \cong V$。因此两个三角形的所有对象都同构于$V$，但第一个态射只在其中一个是$0$。
:::

::: solution exr:tria-split
由@prop:tria-mono-splits，存在$r$满足$ru = 1$。三元组$(1_X, (r, v), 1_Z)$是到分裂三角形的态射：$(r, v)u = (1, 0)$，从$(r, v)$到$Z$的投影是$v$，且两个第三态射都是$0$。分裂三角形是区分的（@exr:tria-k0-shift）。由@exr:tria-two-of-three，中间态射是同构。
:::

::: solution exr:tria-graded
在域上，每个复形$C$都是$H(C)$与一个可缩复形的和，前者微分是$0$。微分为$0$的复形的同伦态射彼此相等。因此$H$是从$\mathsf{K}(\mathsf{Vect}_k)$到$\mathcal{T}$的等价，且保持平移。

由@prop:lexh-cone-sequence，它把区分三角形映为恰好三角形。反之，设$(u, v, w)$是恰好三角形。则$Z$是由$\operatorname{coker} u$对$(\ker u)[1]$的扩张。选择它的一种分裂，则该三角形同构于$X \to Y \to \operatorname{coker} u \oplus (\ker u)[1] \to X[1]$，其中映射是到$\operatorname{coker} u$的投影和$\ker u$的包含。因此具有相同$u$的两个恰好三角形彼此同构，并且其中一个是$\operatorname{cone}(u)$的像。所以恰好三角形就是区分三角形的像，且公理从$\mathsf{K}(\mathsf{Vect}_k)$传到$\mathcal{T}$。
:::

::: solution exr:tria-kernel
由@eq:tria-homological可知，若$H$在$X$与$Y$的所有平移上都是$0$，则它在$Z$的所有平移上也是$0$。该类在平移和同构下封闭，且$H(X \oplus Y) = H(X) \oplus H(Y)$表明它是厚类。由相同的序列可知，一个态射$s$属于$S_{\mathcal{N}}$当且仅当对所有$n$，$H(s[n])$是同构。
:::

::: solution exr:tria-semisimple
设$0 \to A \xrightarrow{i} B \to C \to 0$在$\mathcal{T}$中恰好。则$i$是单射。由@prop:tria-mono-splits，存在$r$满足$ri = 1$，所以这个序列分裂。

设$f$是$\mathcal{T}$中的一个态射。它可以写成$f = ip$，其中$p$是满射，$i$是单射。由第一部分，存在$r$和$s$满足$ri = 1$和$ps = 1$。因此$f(sr)f = i(ps)(ri)p = f$。在$\mathsf{K}(\mathsf{Ab})$中取$f = 2\colon \mathbb{Z} \to \mathbb{Z}$。$\mathbb{Z}$的所有自同态$h$都是整数，而$2h2 = 2$无解。因此$\mathsf{K}(\mathsf{Ab})$不是阿贝尔的。
:::

::: solution exr:tria-cone-not-functor
用$C(a, b)$记标有$a$和$b$的方块中所选的态射。设$(u, v, w)$是$u$的所选三角形，其中$C = C(u)$。$0 \to C$的所选三角形有一个同构$v_0\colon C \to C(0 \to C)$。$C[-1] \to 0$的所选三角形有一个同构$w_0\colon C(C[-1] \to 0) \to C$。置
$$ e = v_0^{-1}C(0, v), \qquad c = C(w[-1], 0)\,w_0^{-1} . $$
这些方块可交换，因为$vu = 0$和$u \circ w[-1] = 0$。TR3中的等式表示$ev = v$和$wc = w$。复合$C(0, v)C(w[-1], 0)$属于从$C[-1] \to 0$到$0 \to C$的零态射方块。这个方块经过$0 \to 0$，其第三个对象是$0$。因此$ec = 0$。

由$w(c - 1) = 0$得到$c = 1 + vk$，其中$k\colon C \to Y$可取某个值。由$(e - 1)v = 0$得到$e = 1 + lw$，其中$l\colon X[1] \to C$可取某个值。因此
$$ 0 = ec = c + lwc = 1 + vk + lw . $$
我们在左边与$w$复合，并利用$wv = 0$。因此$w = -wlw$。

设$g\colon A \to B$为任意态射。由TR1和TR2，它是区分三角形$(u, v', g)$的第三态射，其中$B = X[1]$。由@prop:tria-five，存在同构$a\colon A \to C(u)$满足$g = wa$。对$h = -a^{-1}l$，我们得到$ghg = -wlwa = wa = g$。
:::

::: solution exr:tria-nine
简写$d = bu = u'a$。分别取区分三角形$(u, v, w)$、$(u', v', w')$、$(a, a_1, a_2)$、$(b, b_1, b_2)$、$(d, d_1, d_2)$，使它们的第三个对象是$Z$、$Z'$、$X''$、$Y''$、$D$。

$d = bu$的八面体给出$f_1\colon Z \to D$和$g_1\colon D \to Y''$，使得
$$ f_1v = d_1b, \qquad d_2f_1 = w, \qquad g_1d_1 = b_1, \qquad b_2g_1 = u[1]d_2 , $$
且$(f_1, g_1, v[1]b_2)$是区分的。$d = u'a$的八面体给出$f_2\colon X'' \to D$和$g_2\colon D \to Z'$，使得
$$ f_2a_1 = d_1u', \qquad d_2f_2 = a_2, \qquad g_2d_1 = v', \qquad w'g_2 = a[1]d_2 , $$
且$(f_2, g_2, a_1[1]w')$是区分的。置$u'' = g_1f_2\colon X'' \to Y''$和$c = g_2f_1\colon Z \to Z'$，并取区分三角形$(u'', v'', w'')$，其第三个对象为$Z''$。由TR2，$(g_1, v[1]b_2, -f_1[1])$是区分的。$u'' = g_1f_2$的八面体给出$f_3\colon Z' \to Z''$和$g_3\colon Z'' \to Z[1]$，使得
$$ f_3g_2 = v''g_1, \qquad w''f_3 = a_1[1]w', \qquad g_3v'' = v[1]b_2, \qquad -f_1[1]g_3 = f_2[1]w'' , $$
且$(f_3, g_3, -g_2[1]f_1[1]) = (f_3, g_3, -c[1])$是区分的。因此由TR2，$(c, f_3, g_3)$是区分的。这是第三列，而$(u'', v'', w'')$是第三行。

这些方块可交换：
$$ \begin{aligned} cv &= g_2d_1b = v'b, & w'c &= a[1]d_2f_1 = a[1]w, & b_1u' &= g_1f_2a_1 = u''a_1, \\ v''b_1 &= f_3g_2d_1 = f_3v', & w''f_3 &= a_1[1]w', & b_2u'' &= u[1]d_2f_2 = u[1]a_2, \\ g_3v'' &= v[1]b_2 . \end{aligned} $$
对于最后一个，$w[1]g_3 = d_2[1]f_1[1]g_3 = -d_2[1]f_2[1]w'' = -a_2[1]w''$。
:::

::: solution exr:tria-idempotent
设$X_1$是$X \xrightarrow{e} X \xrightarrow{e} \cdots$的望远镜，$X_2$是$X \xrightarrow{1-e} X \to \cdots$的望远镜。矩阵
$$ \varphi = \begin{pmatrix} e & 1 - e \\ 1 - e & e \end{pmatrix} $$
满足$\varphi^2 = 1$和$\varphi \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \varphi = \begin{pmatrix} e & 0 \\ 0 & 1 - e \end{pmatrix}$。因此在每个次数上，$\varphi$是从$X \oplus X$的序列（映射为$1 \oplus 0$）到映射为$e \oplus (1 - e)$的序列的同构。望远镜的和是和的望远镜（@exr:tria-sum）。因此$X \cong X \oplus 0 \cong X_1 \oplus X_2$。

我们来考察这个同构。设$q_n\colon X \to X_1$来自和项$n$，则$q_{n+1}e = q_n$。于是$q_ne = q_{n+1}e^2 = q_n$，且所有$q_n$都等于同一个$q$，它满足$qe = q$。同样，我们得到$q'\colon X \to X_2$满足$q'(1 - e) = q'$。这个同构是$x \mapsto \varphi(x, 0)$与$(q, q')$的复合，所以它是$\theta = (qe, q'(1 - e)) = (q, q')$。在所有和项上的映射$e\colon X \to X$与序列相容，因此存在$p\colon X_1 \to X$满足$pq = e$。同样存在$p'$满足$p'q' = 1 - e$。因此$(p, p')\theta = 1$且$(p, p') = \theta^{-1}$。所以$e = pq$是到$X_1$的投影，在$\theta$下看出这一点。
:::

::: solution exr:tria-no-model
下一个三角形是$(2, 2, -2)$，而$-2 = 2$在$\mathbb{Z}/4$中。因此TR2得到相同的三角形。

$2\colon X \to X$在$\mathsf{K}(\mathcal{A})$中的锥由元素$(x, y)$组成，它们满足$d(x, y) = (-dx, 2x + dy)$。置$H(x, y) = (y, 0)$。则
$$ (dH + Hd)(x, y) = (-dy, 2y) + (2x + dy, 0) = (2x, 2y) . $$
因此锥上$2 = 0$。

设$\Phi$是从$\mathcal{T}$到$\mathsf{K}(\mathcal{A})$的一个三角子范畴的三角范畴等价。由给定的三角形，$\Phi(\mathbb{Z}/4)$是$\Phi(\mathbb{Z}/4)$上$2$的第三个对象。因此它同构于锥，且其上$2 = 0$。但$2 \neq 0$在$\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}/4) = \mathbb{Z}/4$中。这是矛盾。该论文还证明了更多：这个范畴也不是某个稳定模型范畴的同伦范畴的三角子范畴。
:::

::: solution exr:tria-k-theory
设$\pi = p$或$\pi = x$。则$\pi^2 = 0$且$R/\pi R = \mathbb{F}_p$。环$R$是主理想整环的商环，因此每个有限生成模都是若干个$R$的拷贝与若干个$\mathbb{F}_p$之和。自由直和项在$\mathcal{T}_R$中是$0$。

一个$R$-线性映射$\mathbb{F}_p \to \mathbb{F}_p$是$\mathbb{F}_p$中的一个数。若映射从$\mathbb{F}_p$经$R^n$到$\mathbb{F}_p$，则它的第一部分映入$\pi R^n$，因为$\pi$消去源。它的第二部分消去$\pi R^n$。因此复合是$0$。所以$\mathcal{T}_R$中的态射$\mathbb{F}_p^a \to \mathbb{F}_p^b$就是$\mathbb{F}_p$上的矩阵，且$\mathcal{T}_R$等价于有限维向量空间。

$\mathcal{T}_R$只知道剩余域。它忘记了特征，一个环的特征是$p^2$，另一个环的特征是$p$，以及$R$的加法群。
:::

::: solution exr:tria-search
函数`TestSearch`在`examples/A10/tria/tria_test.go`中取$2000$对。上同调中，各映射的秩在每个度数上满足正合序列的条件。在$1126$对这些对中，映射$h$在上同调中不是$0$。它是映射$H^i(Q) \to H^{i+1}(Y) \to H^{i+1}(P)$，所以例如当$v$在上同调中是单射时，它是$0$。
:::

::: solution exr:tria-lean
```lean
import Mathlib

open CategoryTheory Limits Pretriangulated

variable {C : Type*} [Category C] [Preadditive C] [HasZeroObject C] [HasShift C ℤ]
  [∀ n : ℤ, (shiftFunctor C n).Additive] [Pretriangulated C]

theorem comp_first_two (T : Triangle C) (hT : T ∈ distinguishedTriangles) :
    T.mor₁ ≫ T.mor₂ = 0 := by
  have h := contractible_distinguished T.obj₁
  obtain ⟨c, hc, _⟩ := complete_distinguished_triangle_morphism _ _ h hT (𝟙 _) T.mor₁ rfl
  exact hc.symm.trans zero_comp
```
证明与@exr:tria-composites中的证明相同。Mathlib 将该命题记为`comp_distTriang_mor_zero₁₂`。
:::
