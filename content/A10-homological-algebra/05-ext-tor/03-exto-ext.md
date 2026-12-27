---
title: 扩展
---

## Hom的导出函子

设$\mathcal{A}$是有足够多单射对象的阿贝尔范畴，例如环$R$上的左模。对对象$M$，函子$\operatorname{Hom}(M, -)$是左正合的（@thm:abc-hom-left-exact）。

::: definition def:exto-ext (Ext函子)
次数为$i$的**Ext函子**是$\operatorname{Hom}(M, -)$的右导出函子：
$$ \operatorname{Ext}_{\mathcal{A}}^i(M, N) = R^i\operatorname{Hom}(M, -)(N) = H^i(\operatorname{Hom}(M, I)) , $$ {#eq:exto-ext}
其中$N \to I$是单射分解。对$R$-模，我们记作$\operatorname{Ext}_R^i(M, N)$。
:::

::: lean def:exto-ext
:::

所以 $\operatorname{Ext}^0(M, N) = \operatorname{Hom}(M, N)$。由 @thm:drvf-long-exact，短正合序列 $0 \to N' \to N \to N'' \to 0$ 给出
$$ 0 \to \operatorname{Hom}(M, N') \to \operatorname{Hom}(M, N) \to \operatorname{Hom}(M, N'') \xrightarrow{\ \delta\ } \operatorname{Ext}^1(M, N') \to \operatorname{Ext}^1(M, N) \to \cdots . $$ {#eq:exto-ext-long}
一个态射$M' \to M$给出$\operatorname{Hom}(M, I) \to \operatorname{Hom}(M', I)$，因此$\operatorname{Ext}^i$是$M$的反变函子。设$0 \to M' \to M \to M'' \to 0$是正合的。每个$\operatorname{Hom}(-, I^n)$都是正合的，所以$0 \to \operatorname{Hom}(M'', I) \to \operatorname{Hom}(M, I) \to \operatorname{Hom}(M', I) \to 0$是复形的正合序列。它给出第二个长正合序列
$$ 0 \to \operatorname{Hom}(M'', N) \to \operatorname{Hom}(M, N) \to \operatorname{Hom}(M', N) \xrightarrow{\ \delta\ } \operatorname{Ext}^1(M'', N) \to \operatorname{Ext}^1(M, N) \to \cdots . $$ {#eq:exto-ext-long-first}

## 平衡与符号

::: theorem thm:exto-ext-balance (Ext的平衡性) {lean="none: the proof is long and is left to a later pass"}
设$N \to I$为一个单射解析，设$P \to M$为一个投射解析。则
$$ \operatorname{Hom}(M, I) \to \operatorname{Hom}^\bullet(P, I) \leftarrow \operatorname{Hom}^\bullet(P, N) $$ {#eq:exto-ext-balance}
是拟同构。因此对所有$i$，$\operatorname{Ext}^i(M, N) \cong H^i(\operatorname{Hom}^\bullet(P, N)) = \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, N[i])$成立，且对$M$和$N$自然；这些同构与两者的态射$\delta$都相容。
:::

::: proof
由@thm:chcx-hom-cohomology，次数为$i$的上同调群就是同伦类的群
$$ \operatorname{Hom}_{\mathsf{K}}(M, I[i]) \to \operatorname{Hom}_{\mathsf{K}}(P, I[i]) \leftarrow \operatorname{Hom}_{\mathsf{K}}(P, N[i]) . $$
复形$I[i]$由单射对象组成且下方有界，而$P \to M$是拟同构。因此第一个映射是双射（@prop:resl-qis-hom）。态射$N[i] \to I[i]$是拟同构，而$P$由投射对象组成且上方有界。所以第二个映射是双射（@cor:resl-complex-projective）。

$M$和$N$的态射的提升作用于这三个复形，因此这些映射是自然的。对第一个$\delta$，选取$N'$、$N$、$N''$的单射分解，使它们构成复形的正合序列（@thm:resl-horseshoe）。对第二个，以同样的方式选取投射分解。于是@eq:exto-ext-balance成为复形短正合序列之间的态射对，而@prop:lexh-natural适用。
:::

复形$\operatorname{Hom}^\bullet(P, N)$的各项是$\operatorname{Hom}(P_n, N)$；由@eq:chcx-hom-complex，它的微分是
$$ d(f) = (-1)^{n+1} f d \qquad \text{for } f \in \operatorname{Hom}(P_n, N) . $$ {#eq:exto-ext-sign}
许多书省略符号，使用$f \mapsto fd$。上循环和上边缘相同，所以群也相同。但态射$\delta$会改变。从不带符号的复形到带符号的复形的同构是
$$ f \mapsto \varepsilon_n f, \qquad \varepsilon_n = (-1)^{n(n+1)/2} , $$ {#eq:exto-epsilon}
因为$\varepsilon_{n+1} = (-1)^{n+1}\varepsilon_n$。符号$\varepsilon_0, \varepsilon_1, \dots$是$+, -, -, +, +, -, -, \dots$。

若$\mathcal{A}$有足够多的投射对象而没有足够多的单射对象，我们定义$\operatorname{Ext}^i(M, N)$为$H^i(\operatorname{Hom}^\bullet(P, N))$。若两者都有，定理说明这两种定义一致。

::: example ex:exto-opening (开场问题)
对每个阿贝尔群$B$，$\mathbb{Z}/n$的分解$\mathbb{Z} \xrightarrow{n} \mathbb{Z}$给出
$$ \operatorname{Hom}(\mathbb{Z}/n, B) = {}_nB, \qquad \operatorname{Ext}^1(\mathbb{Z}/n, B) = B/nB, \qquad \operatorname{Ext}^i(\mathbb{Z}/n, B) = 0 \ \text{ for } i \geq 2 . $$ {#eq:exto-ext-cyclic}
所以$\operatorname{Ext}^1(\mathbb{Z}/4, \mathbb{Z}) = \mathbb{Z}/4$。在@eq:exto-ext-long中，取$M = \mathbb{Z}/4$和序列@eq:exto-opening，则$\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}/6)$的余核是$6$在$\operatorname{Ext}^1(\mathbb{Z}/4, \mathbb{Z})$上的核。这就是$\mathbb{Z}/4$中的集合$\{0, 2\}$。
:::

对$m, n \geq 1$，令$d = \gcd(m, n)$。由@prop:exto-tor-z和@eq:exto-ext-cyclic，$\mathbb{Z}/m$和$\mathbb{Z}/n$的四个群都同构于$\mathbb{Z}/d$：张量积、$\operatorname{Tor}_1$、$\operatorname{Hom}$和$\operatorname{Ext}^1$。对一切有限阿贝尔群也是如此，因为这四个函子都与有限直和相容。但对$\mathbb{Z}$不成立。

::: algorithm alg:exto-abelian (有限生成阿贝尔群的Tor与Ext)
输入：整数矩阵，其列分别为关系$A$和$B$的列。输出：$A \otimes B$、$\operatorname{Tor}_1(A, B)$、$\operatorname{Hom}(A, B)$和$\operatorname{Ext}^1(A, B)$。

1. 从 Smith 标准形中求出$A$和$n_j$的自由秩$a$、$b$，以及$B$的不变因子$m_i$。
2. 设$T$为所有$\gcd(m_i, n_j)$的列表，$S_A$为每个$m_i$重复$b$份的列表，$S_B$为每个$n_j$重复$a$份的列表。
3. 返回一个秩与一个列表的配对：$(ab,\ T \cup S_A \cup S_B)$，$(0, T)$，$(ab,\ T \cup S_B)$和$(0,\ T \cup S_A)$。
:::

```go file=examples/A10/exto/abelian.go region=abelian
// Functors returns A tensor B, Tor_1(A, B), Hom(A, B) and Ext^1(A, B).
func Functors(a, b Group) (tensor, tor, hom, ext Group) {
    var t []int64
    for _, m := range a.Torsion {
        for _, n := range b.Torsion {
            if d := gcd(m, n); d > 1 {
                t = append(t, d)
            }
        }
    }
    sa := slices.Repeat(a.Torsion, b.Rank)
    sb := slices.Repeat(b.Torsion, a.Rank)
    free := a.Rank * b.Rank
    return Group{free, slices.Concat(t, sa, sb)}, Group{0, t},
        Group{free, slices.Concat(t, sb)}, Group{0, slices.Concat(t, sa)}
}
```

这四个函子对两个变量都是可加的，因此循环群的情形证明了该算法。

## Ext 和投射维数

::: proposition prop:exto-dimension (维数与 Ext 的消失) {lean="none: this library has not stated the test with one degree yet"}
设$M$和$N$为模，且$n \geq 0$。

1. $\operatorname{pd} M \leq n$当且仅当对所有模$X$都有$\operatorname{Ext}_R^{n+1}(M, X) = 0$。此时对所有$i > n$都有$\operatorname{Ext}_R^i(M, X) = 0$。
2. $\operatorname{id} N \leq n$当且仅当对所有模$X$都有$\operatorname{Ext}_R^{n+1}(X, N) = 0$。此时对所有$i > n$都有$\operatorname{Ext}_R^i(X, N) = 0$。
:::

::: proof
$M$有长度至多为$n$的投射分解，由@thm:exto-ext-balance可知$\operatorname{Ext}_R^i(M, X) = 0$对$i > n$成立。反之，设对所有$X$都有$\operatorname{Ext}_R^{n+1}(M, X) = 0$，并设$\Omega_n$和$\Omega_{n+1}$是$M$的投射分解$P$中的合冲。函子$\operatorname{Hom}(-, X)$的维数移位（@prop:drvf-shifting）给出$\operatorname{Ext}_R^1(\Omega_n, X) \cong \operatorname{Ext}_R^{n+1}(M, X) = 0$。取$X = \Omega_{n+1}$。由@eq:exto-ext-long-first，映射$\operatorname{Hom}(P_n, \Omega_{n+1}) \to \operatorname{Hom}(\Omega_{n+1}, \Omega_{n+1})$是满射。于是$\Omega_{n+1}$的恒等映射可延拓到$P_n$，从而$0 \to \Omega_{n+1} \to P_n \to \Omega_n \to 0$分裂。因此$\Omega_n$是投射模，且由@thm:resl-syzygy得$\operatorname{pd} M \leq n$。

第二部分是对偶命题，改用$N$的单射分解。
:::

::: corollary cor:exto-pid (主理想整环上的 Ext) {lean="none: the proof is long and is left to a later pass"}
设$R$为主理想整环。则对所有$i \geq 2$和所有模都有$\operatorname{Ext}_R^i(M, N) = 0$，且投射模的每个子模都是投射模。
:::

::: proof
将$N$嵌入一个内射模$I^0$。该模是可除模，因此其商模$I^0/N$也是可除模，并由@thm:injf-pid-divisible知它是内射模。所以$\operatorname{id} N \leq 1$，由此得第一个结论。设$K$是投射模$P$的一个子模。由@eq:exto-ext-long-first，对所有$X$都有$\operatorname{Ext}_R^1(K, X) \cong \operatorname{Ext}_R^2(P/K, X) = 0$。因此$\operatorname{pd} K \leq 0$。
:::

## 一个很大的 Ext 群

对有限生成群$A$，群$\operatorname{Ext}^1(A, \mathbb{Z})$是有限群。对$\mathbb{Q}$而言，它非常庞大。

::: proposition prop:exto-ext-q-z (有理数对整数的上同调) {lean="none: the proof is long and is left to a later pass"}
存在正合列$0 \to \mathbb{Q} \to \operatorname{Hom}(\mathbb{Q}, \mathbb{Q}/\mathbb{Z}) \to \operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Q}, \mathbb{Z}) \to 0$。群$\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Q}, \mathbb{Z})$是$\mathbb{Q}$上的向量空间，其基数为连续统的基数。因此它同构于群$\mathbb{R}$。
:::

::: proof
该序列是对$\mathbb{Z}$的内射分解$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$应用@eq:exto-ext-long所得，因为$\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$且$\operatorname{Hom}(\mathbb{Q}, \mathbb{Q}) = \mathbb{Q}$。每个非零整数在$\mathbb{Q}$上的作用是同构，所以它在三个群上的作用都是同构，从而它们是$\mathbb{Q}$上的向量空间。

群$\mathbb{Q}$是群$\frac{1}{n!}\mathbb{Z}$的并。因此，同态$f\colon \mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$是满足$(n+1)x_{n+1} = x_n$的序列$x_n = f(1/n!)$。对给定的$x_n$，$x_{n+1}$有$n + 1$种选法。于是满足$x_1 = 0$的序列组成基数为连续统的集合，所有序列也是如此，因为$\mathbb{Q}/\mathbb{Z}$是可数的。对可数群$\mathbb{Q}$取商后，基数不变。

$\mathbb{Q}$上的向量空间若有基数为无限基数$\kappa$的基，就有$\kappa$个元素。因此$\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Q}, \mathbb{Z})$和$\mathbb{R}$有基数相同的基。
:::

::: check chk:exto-ext
1. 求 $\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}/12 \oplus \mathbb{Z}, \mathbb{Z}/18)$ 和 $\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}/18, \mathbb{Z}/12 \oplus \mathbb{Z})$。
2. 对所有的$i$，求$\operatorname{Ext}_{\mathbb{Z}/4}^i(\mathbb{Z}/2, \mathbb{Z}/2)$和$\operatorname{Ext}_{\mathbb{Z}/4}^i(\mathbb{Z}/2, \mathbb{Z}/4)$。
3. 为什么可除群$D$满足$\operatorname{Ext}_{\mathbb{Z}}^1(A, D) = 0$？
:::
