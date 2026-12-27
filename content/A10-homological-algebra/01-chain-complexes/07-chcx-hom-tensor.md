---
title: Hom 复形与张量积
---

## Hom 复形

态射与同伦有同一个归属。一族态射 $A^i \to B^{i+n}$ 是次数为 $n$ 的映射：当 $n = 0$ 时，它可以是复形的态射；当 $n = -1$ 时，它可以是同伦。

::: definition def:chcx-hom-complex (Hom 复形)
设 $A$ 和 $B$ 是加法范畴中的复形。**Hom 复形** $\operatorname{Hom}^\bullet(A, B)$ 是以阿贝尔群为项的复形，其中
$$ \operatorname{Hom}^n(A, B) = \prod_{i \in \mathbb{Z}} \operatorname{Hom}(A^i, B^{i+n}), \qquad d(f) = d_B f - (-1)^n f d_A \ \text{ for } f \in \operatorname{Hom}^n(A, B) . $$ {#eq:chcx-hom-complex}
:::

::: lean def:chcx-hom-complex
:::

符号使 $d^2 = 0$ 成立：在 $d(d(f))$ 中，两项 $d_B f d_A$ 的符号相反（@exr:chcx-signs）。它遵循*符号法则*：当一个次数为 $p$ 的符号越过一个次数为 $q$ 的符号时，会出现符号 $(-1)^{pq}$。微分的次数为 $1$。用元素来写，@eq:chcx-hom-complex 表示
$$ d(f(a)) = (df)(a) + (-1)^n f(da) . $$ {#eq:chcx-leibniz-hom}

::: theorem thm:chcx-hom-cohomology (Hom 复形的上同调) {lean="none: Mathlib has the Hom complex, but not the identification of its cohomology with morphisms in the homotopy category in this form"}
对于加法范畴中的任意复形 $A$ 和 $B$ 以及任意 $n$，
$$ Z^n \operatorname{Hom}^\bullet(A, B) = \operatorname{Hom}_{\mathsf{Ch}(\mathcal{A})}(A, B[n]), \qquad H^n \operatorname{Hom}^\bullet(A, B) = \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(A, B[n]) . $$
:::

::: proof
次数为 $n$ 的元素 $f$ 是一族态射 $A^i \to B^{i+n} = B[n]^i$。当 $d_B f = (-1)^n f d_A$ 时，它是余闭链（cocycle），即当 $(-1)^n d_B f = f d_A$ 时。由于 $d_{B[n]} = (-1)^n d_B$，这说明 $f\colon A \to B[n]$ 是复形的态射。

设$g$的次数为$n - 1$，因此$g$是一族态射$A^i \to B[n]^{i-1}$。定义$s = (-1)^n g$。则
$$ d(g) = d_B g + (-1)^n g d_A = d_{B[n]} s + s d_A . $$
因此，次数为 $n$ 的余边界正是那些同伦于 $0$ 的态射 $A \to B[n]$。
:::

::: example ex:chcx-hom-small (二阶同伦类)
设 $C$ 在次数 $0$ 和 $1$ 上为 $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$。则 $\operatorname{Hom}^\bullet(C, C)$ 在次数 $-1, 0, 1$ 上为 $\mathbb{Z} \to \mathbb{Z}^2 \to \mathbb{Z}$，其中 $d(s) = (2s, 2s)$，$d(a, b) = 2a - 2b$。因此 $H^{-1} = 0$，$H^0 = \mathbb{Z}/2$，$H^1 = \mathbb{Z}/2$。$H^0$ 的值是 @ex:chcx-contractions。
:::

对于次数为 $0$ 的对象 $M$，复形 $\operatorname{Hom}^\bullet(M, B)$ 是带微分 $d_B f$ 的 $\operatorname{Hom}(M, B^\bullet)$。复形 $\operatorname{Hom}^\bullet(A, M)$ 在次数 $n$ 上具有群 $\operatorname{Hom}(A^{-n}, M)$，其微分是 $f \mapsto (-1)^{n+1} f d_A$。G5 及许多其他书籍省略了这个符号。这既不改变余闭链，也不改变余边界。

## 张量积

::: definition def:chcx-tensor-complex (复形的张量积) {lean="none: Mathlib has no the tensor product of complexes"}
设 $R$ 为环，$A$ 是右 $R$-模的复形，$B$ 是左 $R$-模的复形。**复形的张量积** $A \otimes_R B$ 是以阿贝尔群为项的复形，其中
$$ (A \otimes_R B)^n = \bigoplus_{i + j = n} A^i \otimes_R B^j, \qquad d(a \otimes b) = da \otimes b + (-1)^i a \otimes db \ \text{ for } a \in A^i . $$ {#eq:chcx-tensor}
:::

微分经过 $a$ 到达 $b$，因此符号为 $(-1)^i$。若 $A$ 是 $(S, R)$-双模的复形，则 $A \otimes_R B$ 是左 $S$-模的复形。右侧对 $B$ 也有同样的结论。对于交换的 $R$，两种顺序只相差一个符号：$a \otimes b \mapsto (-1)^{ij} b \otimes a$ 是同构 $A \otimes_R B \cong B \otimes_R A$（@exr:chcx-swap）。

::: theorem thm:chcx-adjunction (复形的张量-Hom 伴随) {lean="none: the statement uses the tensor product of complexes, which Mathlib does not have"}
设$R$和$S$为环。

1. 设$A$为右$R$-模的复流形，$B$为$(R, S)$-双模的复流形，$C$为右$S$-模的复流形。则
$$ \Psi\colon \operatorname{Hom}^\bullet_S(A \otimes_R B, C) \to \operatorname{Hom}^\bullet_R(A, \operatorname{Hom}^\bullet_S(B, C)), \qquad \Psi(f)(a)(b) = f(a \otimes b), $$
是复形的同构。
2. 设 $M$ 为 $(S, R)$-双模的复形，$N$ 为左 $R$-模的复形，$P$ 为左 $S$-模的复形。则
$$ \Phi\colon \operatorname{Hom}^\bullet_S(M \otimes_R N, P) \to \operatorname{Hom}^\bullet_R(N, \operatorname{Hom}^\bullet_S(M, P)), \qquad \Phi(f)(y)(m) = (-1)^{|m||y|} f(m \otimes y), $$
是复形的同构。这里 $|m|$ 和 $|y|$ 分别是 $m$ 在 $M$ 中的次数和 $y$ 在 $N$ 中的次数。
:::

::: proof
对于第1部分，固定 $f$ 的次数 $n$。左边的群是所有 $i$ 和 $j$ 上的 $\operatorname{Hom}_S(A^i \otimes_R B^j, C^{i+j+n})$ 的乘积。右边的群是 $\operatorname{Hom}_R(A^i, \operatorname{Hom}_S(B^j, C^{i+j+n}))$ 的乘积。在每个因子中，$\Psi$ 是模的伴随，因此是群的同构。对于微分，设 $a \in A^i$。则 $\Psi(f)(a)$ 的次数为 $n + i$，且
$$ \begin{aligned} (d\Psi(f))(a)(b) &= \bigl(d(\Psi(f)(a))\bigr)(b) - (-1)^n \Psi(f)(da)(b) \\ &= d f(a \otimes b) - (-1)^{n+i} f(a \otimes db) - (-1)^n f(da \otimes b) \\ &= d f(a \otimes b) - (-1)^n f(d(a \otimes b)) = \Psi(df)(a)(b) . \end{aligned} $$

第二部分中，将左模视为相反环上的右模。映射$y \otimes m \mapsto (-1)^{|m||y|} m \otimes y$是复形$N \otimes_{R^{\mathrm{op}}} M$到$M \otimes_R N$的同构，由@exr:chcx-swap的计算得出。将$f$与之复合，并对$N$、$M$和$P$应用第一部分的结果。
:::

第1部分没有符号，因为 $f$、$a$ 和 $b$ 在两边顺序相同。在第2部分中，也就是 A6（@thm:hadj-adjunction）的形式，$m$ 和 $y$ 交换位置。由 @thm:chcx-hom-cohomology 在次数 $0$ 上的结论，两部分也是同伦范畴上函子的伴随关系。

## 两种构造中的平移

::: proposition prop:chcx-shift-signs (Hom 复形与张量积的平移) {lean="none: the statement uses the tensor product of complexes, which Mathlib does not have"}
复形之间存在自然同构。

1. $\operatorname{Hom}^\bullet(A, B[1]) = \operatorname{Hom}^\bullet(A, B)[1]$，无符号；
2. $A[1] \otimes_R B = (A \otimes_R B)[1]$，无符号；
3. $\operatorname{Hom}^\bullet(A[1], B) \cong \operatorname{Hom}^\bullet(A, B)[-1]$，由次数 $n$ 的 $(-1)^n$ 给出；
4. $A \otimes_R B[1] \cong (A \otimes_R B)[1]$，由 $A^i \otimes_R B[1]^j$ 上的 $(-1)^i$ 给出。
:::

::: proof
两边在每个次数上的群相同，所以我们比较微分。在第1部分中，左边次数为 $n$ 的 $f$ 满足 $d_{B[1]}f - (-1)^n f d_A = -(d_B f - (-1)^{n+1} f d_A)$，这正是 $\operatorname{Hom}^\bullet(A, B)[1]$ 的微分。在第2部分中，$a \in A^{i+1}$ 在 $A[1]$ 中的次数为 $i$，且 $-da \otimes b + (-1)^i a \otimes db = -\bigl(da \otimes b + (-1)^{i+1} a \otimes db\bigr)$。

在第3部分中，左边的微分是 $d_B f + (-1)^n f d_A$，右边的是 $-(d_B f + (-1)^n f d_A)$。所以两个微分方向相反，而 $(-1)^n$ 把它们互换。在第4部分中，左边的微分是 $da \otimes b - (-1)^i a \otimes db$，右边的是 $-da \otimes b - (-1)^i a \otimes db$。第一项把 $i$ 改变 $1$，第二项则不变。所以 $(-1)^i$ 把其中一个微分变为另一个。
:::

3 和 4 中的符号遵循如下规则：平移经过 $f$，或者经过 $a$。

::: check chk:chcx-hom-tensor
1. 设 $A$ 和 $B$ 是复形，并设 $f \in \operatorname{Hom}^0(A, B)$。什么时候 $f$ 是复形的态射？什么时候它与 $0$ 同伦？
2. 设 $C$ 是 @ex:chcx-hom-small 中的复形。写出 $C \otimes_{\mathbb{Z}} C$ 在 $C^1 \otimes C^0$ 上和 $C^0 \otimes C^1$ 上的微分。
3. 设$\mathbb{Z}[1]$为度数为$-1$的群$\mathbb{Z}$。为何$\mathbb{Z}[1] \otimes_{\mathbb{Z}} C = C[1]$带有移位的符号？
:::
