---
title: Hochschild上同调
---

## 双模

设$A$是$k$上的代数。*$A$-双模*是向量空间$M$，有$A$的左作用和右作用，使得$(am)b = a(mb)$。$k$的两个作用相同。例如，$A$是双模；对左模$M$和$N$，$\operatorname{Hom}_k(M, N)$也是双模，其作用为$(afb)(m) = a f(bm)$。置
$$ A^e = A \otimes_k A^{\mathrm{op}} , $$ {#eq:lieh-enveloping-algebra}
**结合代数的包络代数**，这里指$A$的包络代数。双模等同于左$A^e$-模，其中$(a \otimes b)m = amb$。

对于双模$M$，令$C^n(A, M) = \operatorname{Hom}_k(A^{\otimes n}, M)$为$n$-线性映射的空间，并定义
$$ \begin{aligned} (bf)(a_1, \dots, a_{n+1}) = {} & a_1 f(a_2, \dots, a_{n+1}) + \sum_{i=1}^{n} (-1)^i f(\dots, a_ia_{i+1}, \dots) \\ & + (-1)^{n+1} f(a_1, \dots, a_n)\,a_{n+1} . \end{aligned} $$ {#eq:lieh-b}

::: definition def:lieh-hochschild (Hochschild上同调) {lean="none: Mathlib has no Hochschild cohomology"}
$A$以$M$为值的**Hochschild复形**是$C^\bullet(A, M)$，微分为$b$。它的上同调是**Hochschild上同调**$HH^n(A, M)$。记$HH^n(A, A)$为$HH^n(A)$。
:::

$n = 0$的公式是$(bm)(a) = am - ma$。对于$n = 1$和$n = 2$我们有
$$ \begin{aligned} (bf)(a_1, a_2) &= a_1f(a_2) - f(a_1a_2) + f(a_1)a_2 , \\ (bf)(a_1, a_2, a_3) &= a_1f(a_2, a_3) - f(a_1a_2, a_3) + f(a_1, a_2a_3) - f(a_1, a_2)a_3 . \end{aligned} $$ {#eq:lieh-b-low}
第二行是开头条件@eq:lieh-opening-cocycle。

::: theorem thm:lieh-ext (Hochschild上同调是Ext) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
我们有$b^2 = 0$，以及对所有$n$成立的$HH^n(A, M) \cong \operatorname{Ext}^n_{A^e}(A, M)$。
:::

::: proof
设$B_n = A \otimes_k A^{\otimes n} \otimes_k A$，是自由$A^e$-模，其基为$1 \otimes \omega \otimes 1$，其中$\omega$遍历$A^{\otimes n}$的一个基。定义$B_n \to B_{n-1}$如下：
$$ b'(a_0 \otimes \dots \otimes a_{n+1}) = \sum_{i=0}^{n} (-1)^i a_0 \otimes \dots \otimes a_ia_{i+1} \otimes \dots \otimes a_{n+1} , $$ {#eq:lieh-bar}
并置$B_{-1} = A$，其中乘积为$b'\colon B_0 \to A$。这些映射在$A^e$上是线性的。设$s(\omega) = 1 \otimes \omega$。在$b's(\omega)$中，含$i = 0$的项是$\omega$，其余的是$-sb'(\omega)$。所以$b's = 1 - sb'$。因此
$$ b'^2s = b'(1 - sb') = b' - (1 - sb')b' = sb'^2 . $$
现在$b'^2 = 0$在$B_1$上，因为乘法是结合的。元素$s(\omega)$作为左$A$-模生成$B_{n+1}$，所以由归纳法，在所有次数上$b'^2 = 0$。等式$b's + sb' = 1$是一个收缩，所以$B \to A$是$A$的自由$A^e$-模分解。

$A^e$-线性映射$B_n \to M$等同于线性映射$f\colon A^{\otimes n} \to M$。它与$b'$在$1 \otimes a_1 \otimes \dots \otimes a_{n+1} \otimes 1$处的复合是@eq:lieh-b。所以$C^\bullet(A, M) = \operatorname{Hom}_{A^e}(B_\bullet, M)$不带符号，而@eq:exto-epsilon的符号$\varepsilon_n$不改变上同调。
:::

次数$0$的类是元素$m$，且对所有$a$满足$am = ma$。所以$HH^0(A)$是$A$的中心。次数$1$的上循环是**到双模的推导**，即线性映射$D\colon A \to M$，满足
$$ D(ab) = a D(b) + D(a) b . $$ {#eq:lieh-leibniz}
余边界$a \mapsto am - ma$都是内导。所以$HH^1(A, M)$是推导模去内导所得的空间，就像李代数中那样。

## 可分代数

::: definition def:lieh-separable (可分代数) {lean="none: the definition is left to a later pass, with the results that use it"}
若$A$是投射$A^e$-模，则$k$上的代数$A$是**可分离代数**。我们也称$A$是可分离的。
:::

::: theorem thm:lieh-separable (可分离代数) {lean="none: the statement uses separable algebras, which Mathlib does not have"}
下列条件是等价的。

1. $A$是可分离的。
2. 存在$A \otimes_k A$中的元素$p = \sum_i u_i \otimes v_i$，使得$\sum_i u_iv_i = 1$且对所有$a \in A$都有$ap = pa$。这里$a(u \otimes v) = au \otimes v$，$(u \otimes v)a = u \otimes va$。
3. 对所有双模$M$及所有$n \geq 1$，有$HH^n(A, M) = 0$。
4. 对所有双模$M$，有$HH^1(A, M) = 0$。
:::

::: proof
设$\mu\colon A \otimes_k A \to A$为乘法映射。它是双模的满同态，且$A \otimes_k A$作为$A^e$-模是自由的。

由@thm:lieh-ext可得：*1 推出 3*，以及 *3 推出 4*。

*4 推出 2。*设$I = \ker \mu$，它是双模。映射$D(a) = 1 \otimes a - a \otimes 1$是到$I$中的导子，因为$aD(b) + D(a)b = a \otimes b - ab \otimes 1 + 1 \otimes ab - a \otimes b$。由 4 知存在$q \in I$使$D(a) = aq - qa$。令$p = 1 \otimes 1 + q$。则$\mu(p) = 1$，$ap - pa = a \otimes 1 - 1 \otimes a + D(a) = 0$。

*2 推出 1。*映射$s\colon A \to A \otimes_k A$（其中$s(a) = ap$）是双模同态，且$\mu s = 1$。因此$A$是自由$A^e$-模的直和项。
:::

::: example ex:lieh-separable (可分离与不可分离)
1. 对$A = M_n(k)$取$p = \sum_i E_{i1} \otimes E_{1i}$。则$\sum_i E_{i1}E_{1i} = 1$，且$E_{ab}p = E_{a1} \otimes E_{1b} = pE_{ab}$。所以$M_n(k)$是可分离的。
2. 若$A$和$B$都可分离，分别对应元素$p$和$p'$，则$A \times B$可分离，对应元素$p + p'$。因此每个$M_{n_1}(k) \times \dots \times M_{n_r}(k)$都可分离。
3. 设$G$是有限群，其阶在$k$中不为$0$。则$p = |G|^{-1}\sum_g g \otimes g^{-1}$表明$k[G]$是可分离的。
4. 设$k$的特征为$p$，且$t \in k$在$k$中没有次数为$p$的根。则$K = k[x]/(x^p - t)$是一个域。求导$d/dx$把$x^p - t$映到$0$，因此它是$K$上的导子。它不是$0$，所以不是内导子。因此$K$不是可分离的。
:::

::: proposition prop:lieh-separable-semisimple (可分代数是半单的) {lean="none: the statement uses separable algebras, which Mathlib does not have"}
可分离代数是半单环。若$k$代数闭，则每个有限维半单代数都是可分离的。
:::

::: proof
设$N$是左$A$-模$L$的子模，设$r\colon L \to N$是线性映射，且对$n \in N$中的每个元素都有$r(n) = n$。取@thm:lieh-separable中的$p$，令$r'(l) = \sum_i u_i r(v_il)$。等式$ap = pa$给出$r'(al) = a r'(l)$。对$n \in N$，有$r'(n) = \sum_i u_iv_in = n$。因此作为模有$L = N \oplus \ker r'$，且$A$是半单的。第二个结论由@cor:artw-closed和@ex:lieh-separable得出。
:::

这就是马施克定理[@maschke1899]证明中的平均方法，其中$p$替代了对群的求和。第二个结论对所有完美域$k$都成立，特别是对特征为$0$的所有域及所有有限域[@weibel1994，第9章]。例子的第4部分表明，缺少这个条件时结论不成立。

::: check chk:lieh-hochschild
1. 验证 $b^2 = 0$ 对 $m \in C^0(A, M)$ 成立。
2. 证明：当$n = 0$时，$\operatorname{Ext}^n_A(M, N) \cong HH^n(A, \operatorname{Hom}_k(M, N))$。
3. 由@eq:lieh-leibniz计算$HH^1(k \times k)$。
:::
