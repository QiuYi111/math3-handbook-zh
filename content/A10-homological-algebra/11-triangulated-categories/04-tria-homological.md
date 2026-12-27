---
title: 同调函子
---

## 两类函子

::: definition def:tria-homological (同调与三角函子)
设$\mathcal{T}$和$\mathcal{T}'$为三角范畴。

1. 从$\mathcal{T}$到阿贝尔范畴的加法函子$H$若对每个区分三角形$X \to Y \to Z \to X[1]$都有$H(X) \to H(Y) \to H(Z)$正合，则称它为**同调函子**。
2. 一个**三角函子**是具有自然同构 $\varphi_X\colon F(X[1]) \to F(X)[1]$的可加函子 $F\colon \mathcal{T} \to \mathcal{T}'$，使得每个区分三角形 $(u, v, w)$都满足 $(Fu,\ Fv,\ \varphi_X \circ Fw)$。
:::

::: lean def:tria-homological
:::

根据TR2，一个上同调函子会产生一个长正合序列
$$ \cdots \to H(X[n]) \to H(Y[n]) \to H(Z[n]) \to H(X[n+1]) \to \cdots . $$ {#eq:tria-homological}
由@prop:tria-long-exact，函子$\operatorname{Hom}(W, -)$是同调的。对阿贝尔范畴$\mathcal{A}$，若$H^0(C[n]) = H^n(C)$，则由@prop:lexh-cone-sequence，$\mathsf{K}(\mathcal{A})$上的函子$H^0$是同调的。加法函子$F\colon \mathcal{A} \to \mathcal{B}$给出三角函子$\mathsf{K}(\mathcal{A}) \to \mathsf{K}(\mathcal{B})$，其中$\varphi = 1$，因为它把锥映为锥。它不必正合。

## 伴随

在阿贝尔范畴之间，正合函子的右伴随只左正合。在三角范畴之间，不会有任何损失。

::: theorem thm:tria-adjoint (伴随函子是三角函子)
设$F\colon \mathcal{S} \to \mathcal{T}$是一个三角函子，其右伴随函子为$G$。则$G$也是一个三角函子，具有自然同构$\psi_T\colon G(T[1]) \to G(T)[1]$。对于左伴随函子同样成立。
:::

::: proof
$G$是可加的，因为伴随的双射保持和。记$h^\flat\colon S \to GT$为$h\colon FS \to T$的转置，记$\varepsilon_T\colon FGT \to T$为余单位（@def:adj-unit-counit）。

*平移。* 设$\chi_T\colon G(T)[1] \to G(T[1])$为$\varepsilon_T[1] \circ \varphi_{GT}\colon F(G(T)[1]) \to T[1]$的转置。它对$T$是自然的。对$h\colon FS \to T$，$h[1] \circ \varphi_S\colon F(S[1]) \to T[1]$的转置是$\chi_T \circ h^\flat[1]$，因为
$$ \varepsilon_T[1] \circ \varphi_{GT} \circ F(h^\flat[1]) = \bigl(\varepsilon_T \circ F(h^\flat)\bigr)[1] \circ \varphi_S = h[1] \circ \varphi_S . $$
所以与$\chi_T$的复合是双射
$$ \operatorname{Hom}(S[1], G(T)[1]) \cong \operatorname{Hom}(FS, T) \cong \operatorname{Hom}(F(S[1]), T[1]) \cong \operatorname{Hom}(S[1], G(T[1])) . $$
每一个$\mathcal{S}$都是一个$S[1]$。所以$\chi_T$是同构，我们记作$\psi_T = \chi_T^{-1}$。

*三角形。* 设$X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$在$\mathcal{T}$中区分。选取一个区分三角形
$$ GX \xrightarrow{\ Gu\ } GY \xrightarrow{\ v'\ } C \xrightarrow{\ w'\ } G(X)[1] . $$
$F$把它送到$\mathcal{T}$中的一个区分三角形。由于$\varepsilon_Y F(Gu) = u\varepsilon_X$，TR3 给出一个$c\colon FC \to Z$，满足
$$ c\,F(v') = v\varepsilon_Y, \qquad wc = \varepsilon_X[1]\,\varphi_{GX}\,F(w') . $$ {#eq:tria-adjoint}
我们取转置。第一个等式变为$c^\flat v' = Gv$。第二个等式中，左边变为$G(w)c^\flat$，右边变为$\chi_X w'$。所以$\psi_X G(w) c^\flat = w'$，且$(1, 1, c^\flat)$是三角形的态射。
$$ (Gu, v', w') \longrightarrow (Gu,\ Gv,\ \psi_X G(w)) . $$

我们证明$c^\flat$是同构。应用$\operatorname{Hom}(S, -)$。第一个三角形给出一个正合序列。由伴随关系和$\psi$，第二个三角形对$W = FS$给出序列@eq:tria-hom-out，以及三角形$(u, v, w)$。它也正合。由五项引理，对每个$S$，$\operatorname{Hom}(S, c^\flat)$是双射，所以$c^\flat$是同构。由 TR1，第二个三角形是区分的。

三角范畴的反范畴也是三角范畴，其移位运算为逆移位。因此，关于左伴随函子的结论成立。
:::

::: lean thm:tria-adjoint
:::

## 紧对象

::: definition def:tria-compact (紧对象与生成元) {lean="none: Mathlib has no compact objects of a triangulated category"}
设$\mathcal{T}$为有所有余积的三角范畴。对象$C$称为**紧对象**，如果映射
$$ \bigoplus_i \operatorname{Hom}(C, X_i) \to \operatorname{Hom}\Bigl(C, \bigoplus_i X_i\Bigr) $$
对每个家族$(X_i)$都是双射。一个对象集合$\mathcal{G}$生成$\mathcal{T}$，如果$X = 0$是唯一具有$\operatorname{Hom}(G, X[n]) = 0$的所有$G \in \mathcal{G}$和所有$n$的对象。
:::

在$\mathsf{K}(\mathsf{Ab})$中，有$\operatorname{Hom}(\mathbb{Z}, X[n]) = H^n(X)$，且上同调与直和交换。所以$\mathbb{Z}$是紧对象。它不生成$\mathsf{K}(\mathsf{Ab})$：复形$\mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2$是无圈复形，但不可缩。第12章把所有无圈复形变为零，此时$\mathbb{Z}$生成。

## 三角范畴的群

::: definition def:tria-k0 (格罗滕迪克群) {lean="none: Mathlib has no the Grothendieck group of a triangulated category"}
设$\mathcal{T}$是一个三角范畴，其同构类构成一个集合。*格罗滕迪克群*$K_0(\mathcal{T})$是阿贝尔群：每个同构类对应一个生成元$[X]$，每个区分三角形$X \to Y \to Z \to X[1]$对应一个关系$[Y] = [X] + [Z]$。
:::

$1_X$的三角形得到$[0] = 0$。$X \to 0 \to X[1] \to X[1]$的三角形得到$[X[1]] = -[X]$。

::: example ex:tria-k0 (有界自由阿贝尔群复形)
设$\mathcal{T}$为有限生成自由阿贝尔群范畴的$\mathsf{K}^b$。则由欧拉示性数$\chi(C) = \sum_i (-1)^i \operatorname{rank} C^i$知，$K_0(\mathcal{T}) \cong \mathbb{Z}$。

数$\chi(C)$也是$H^i(C)$的秩的交错和，所以它只依赖于同构类。由@eq:lexh-cone，$\chi(\operatorname{cone}(f)) = \chi(B) - \chi(A)$。所以$\chi$是一个同态$K_0(\mathcal{T}) \to \mathbb{Z}$，它把$[\mathbb{Z}]$送到$1$。还需证明$[\mathbb{Z}]$生成该群。设$n$是满足$C^n \neq 0$的最后一个次数。满足$i < n$的项$C^i$构成复形$C'$，且$C^n[-n] \to C \to C'$是逐项分裂序列。由@thm:lexh-split-cone，它给出一个区分三角形。所以$[C] = [C'] + (-1)^n [C^n]$，由归纳法得$[C] = \chi(C)[\mathbb{Z}]$。
:::

需要某种大小条件。如果$\mathcal{T}$具有可数余积，那么$X^{(\mathbb{N})} \cong X \oplus X^{(\mathbb{N})}$对每个$X$给出$[X] = 0$。

::: check chk:tria-homological
1. 设$F\colon \mathcal{T} \to \mathcal{T}'$是三角范畴上的函子。证明：若对象$X$满足$F(X) = 0$，并且包含一个三角形中的两个对象，则它们也包含该三角形的第三个对象。
2. 次数为$0$的有限生成自由阿贝尔群是$\mathsf{K}(\mathsf{Ab})$中的紧对象吗？$\mathbb{Z}^{(\mathbb{N})}$是吗？
3. 计算$P_6$在@ex:tria-k0的$K_0$中的类。是否有$P_6 \cong 0$？
:::
