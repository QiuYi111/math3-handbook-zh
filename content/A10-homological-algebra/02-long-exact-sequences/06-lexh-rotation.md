---
title: 旋转三角形
---

## 一个态射的三角形

一个加法范畴中复形的态射 $f\colon A \to B$ 给出序列
$$ A \xrightarrow{\ f\ } B \xrightarrow{\ \iota\ } \operatorname{cone}(f) \xrightarrow{\ \pi\ } A[1] . $$ {#eq:lexh-triangle}
我们称它为$f$的*锥三角*。在上同调上它是@eq:lexh-cone-long，其中没有任何一项是特殊的。现在我们证明这对复形本身也成立，见$\mathsf{K}(\mathcal{A})$。$\iota\colon B \to \operatorname{cone}(f)$的锥三角的第三个复形是$\operatorname{cone}(\iota)$，其中$B$出现两次。

::: theorem thm:lexh-rotation (旋转)
设$f\colon A \to B$是加法范畴中复形间的态射，且$\iota\colon B \to \operatorname{cone}(f)$如@eq:lexh-iota-pi所述。该态射
$$ \rho\colon \operatorname{cone}(\iota) \to A[1], \qquad \rho(b', a, b) = a , $$
是同伦等价，其逆为$\sigma(a) = (-fa, a, 0)$。$\operatorname{cone}(f) \to \operatorname{cone}(\iota)$与$\rho$的复合是$\pi$，$\sigma$与$\operatorname{cone}(\iota) \to B[1]$的复合是$-f[1]$。因此，$\iota$的锥三角在$\mathsf{K}(\mathcal{A})$中同构于
$$ B \xrightarrow{\ \iota\ } \operatorname{cone}(f) \xrightarrow{\ \pi\ } A[1] \xrightarrow{\ -f[1]\ } B[1] . $$ {#eq:lexh-rotated}
:::

::: proof
由@eq:lexh-cone，$\operatorname{cone}(\iota)^i = B^{i+1} \oplus A^{i+1} \oplus B^i$与
$$ d(b', a, b) = (-db',\ -da,\ b' + fa + db) . $$
所以$\rho d = -d\rho$，且$\rho$是到$A[1]$的态射。对$\sigma$，我们计算$d\sigma(a) = (dfa,\ -da,\ -fa + fa) = (fda,\ -da,\ 0) = \sigma(-da)$，所以$\sigma$是从$A[1]$出发的态射。我们有$\rho\sigma = 1$。令$h(b', a, b) = (b, 0, 0)$。于是
$$ \begin{aligned} (dh + hd)(b', a, b) &= (-db,\ 0,\ b) + (b' + fa + db,\ 0,\ 0) \\ &= (b' + fa,\ 0,\ b) = (1 - \sigma\rho)(b', a, b) . \end{aligned} $$
态射$\operatorname{cone}(f) \to \operatorname{cone}(\iota)$是$(a, b) \mapsto (0, a, b)$，而$\rho$将它映射到$a$。态射$\operatorname{cone}(\iota) \to B[1]$是$(b', a, b) \mapsto b'$，它将$\sigma(a)$映射到$-fa$。
:::

::: lean thm:lexh-rotation
:::

负号是必需的：微分中的$b'$项必须抵消$fa$。@fig:lexh-rotation展示了三次转动。

::: figure fig:lexh-rotation {fig=a10-lexh-rotation width=0.95}
锥三角的三次转动。每次转动向右移动一步。新的最后一个态射是第一个态射的平移，带负号。三次转动后，三个对象回到原处，整体平移了$1$，且三个态射都改变了符号。
:::

三次转动后，得到三角
$$ A[1] \xrightarrow{-f[1]} B[1] \xrightarrow{-\iota[1]} \operatorname{cone}(f)[1] \xrightarrow{-\pi[1]} A[2] . $$
这与直接计算一致：复形$\operatorname{cone}(-f[1])$等于$\operatorname{cone}(f)[1]$，因为两者的微分都是$(a, b) \mapsto (da,\ -fa - db)$。第11章把这些性质作为三角范畴的公理。

## 同伦类的长正合序列

由@thm:chcx-hom-cohomology，对$R$-模复形$C$有$H^n(C) = \operatorname{Hom}_{\mathsf{K}}(R, C[n])$。因此下一个结果包含@eq:lexh-cone-long，并且在每个加法范畴中都成立。

::: corollary cor:lexh-hom-sequence (同伦类与锥体)
设$f\colon A \to B$是加法范畴$\mathcal{A}$中复形间的态射，$X$是一个复形。记$[X, Y]$为$\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(X, Y)$。阿贝尔群序列
$$ \cdots \to [X, A[n]] \to [X, B[n]] \to [X, \operatorname{cone}(f)[n]] \to [X, A[n+1]] \to [X, B[n+1]] \to \cdots $$ {#eq:lexh-hom-out}
$$ \cdots \to [A[1], X[n]] \to [\operatorname{cone}(f), X[n]] \to [B, X[n]] \to [A, X[n]] \to [\operatorname{cone}(f), X[n+1]] \to \cdots $$ {#eq:lexh-hom-into}
正合。这些态射是与$f$、$\iota$和$\pi$的平移作复合，在@eq:lexh-hom-into中不计符号。
:::

::: proof
对第一个序列，我们证明$\operatorname{Hom}^\bullet(X, \operatorname{cone}(f))$是态射$f_*\colon \operatorname{Hom}^\bullet(X, A) \to \operatorname{Hom}^\bullet(X, B)$的锥。次数为$n$的元素是一对$(u, v)$，其中$u \in \operatorname{Hom}^{n+1}(X, A)$，$v \in \operatorname{Hom}^n(X, B)$。由@eq:chcx-hom-complex，它的微分是
$$ \bigl(-d_A u - (-1)^n u d_X,\ fu + d_B v - (-1)^n v d_X\bigr) = (-d(u),\ f_*u + d(v)) , $$
因为$d(u) = d_A u - (-1)^{n+1} u d_X$。这是@eq:lexh-cone。现在@prop:lexh-cone-sequence和@thm:chcx-hom-cohomology得出@eq:lexh-hom-out。

对第二个序列，与$\pi$和$\iota$作复合。复形序列
$$ 0 \to \operatorname{Hom}^\bullet(A[1], X) \to \operatorname{Hom}^\bullet(\operatorname{cone}(f), X) \to \operatorname{Hom}^\bullet(B, X) \to 0 $$
在每一维都正合，因为$\operatorname{cone}(f)^i = A^{i+1} \oplus B^i$。它的长正合序列包含连接态射$[B, X[n]] \to [A[1], X[n+1]] = [A, X[n]]$。次数为$n$的上循环$v\colon B \to X$提升为$(0, v)$，其微分在$A[1]$上的分量为$-(-1)^n vf$。所以这个态射是$v \mapsto (-1)^{n+1} vf$。
:::

::: lean cor:lexh-hom-sequence
:::

@eq:lexh-hom-into在$n = 0$时的情形有直接含义：态射$v\colon B \to X$能延拓到$\operatorname{cone}(f)$，当且仅当$vf$与$0$同伦。这些延拓就是满足$vf = ds + sd$的对$(s, v)$。

该推论把@thm:lexh-cone-contractible转化为关于所有$X$的同一个陈述。对所有的$X$和$n$，群$[X, \operatorname{cone}(f)[n]]$为$0$，当且仅当每个$[X, A[n]] \to [X, B[n]]$都是双射。由Yoneda引理，这意味着$f$在$\mathsf{K}(\mathcal{A})$中同构。

## 本章的符号 {#sec:lexh-signs}

这些行扩展了@sec:chcx-signs的表格。

| 对象 | 习惯用法 |
| --- | --- |
| 锥 | $\operatorname{cone}(f)^i = A^{i+1} \oplus B^i$ 和 $d(a, b) = (-da,\ fa + db)$；$\iota(b) = (0, b)$ 和 $\pi(a, b) = a$ |
| 长正合序列的连接态射 | 对$gb = c$和$fa = db$为$\delta[c] = [a]$，不带符号；对锥的序列为$H(f)$ |
| 短正合序列的三角 | 第三个态射是经$\varphi^{-1}$得到的$\pi$，它在上同调上为$-\delta$，当序列逐维分裂时为$-\theta$ |
| 旋转 | $(f, \iota, \pi)$ 变为 $(\iota, \pi, -f[1])$ |

Mathlib和Weibel采用了不同的符号，@sec:lexh-other-books对它们作了比较。

::: check chk:lexh-rotation
1. 将$A = 0$代入@thm:lexh-rotation。定理说明了什么？
2. 设$f\colon \mathbb{Z} \to \mathbb{Z}$为在度$0$上的$n$的乘法。写出$X = \mathbb{Z}$的精确序列@eq:lexh-hom-out。
3. 由@eq:lexh-hom-out可知$\iota f$同伦于$0$，求出该同伦。
:::
