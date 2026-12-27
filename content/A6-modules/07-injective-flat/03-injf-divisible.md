---
title: 可除群
---

## 普吕弗群

把$\mathbb{Q}/\mathbb{Z}$看作圆$\mathbb{R}/\mathbb{Z}$上的有理点，因此$x \mapsto e^{2\pi i x}$将它映射到$\mathbb{C}$中的单位根群。元素$a/b + \mathbb{Z}$，其中$a/b$为最简形式，其阶为$b$。当无歧义时，我们记$a/b$为$a/b + \mathbb{Z}$。阶为$1$、$2$、$4$和$8$的元素分别是$0$、$1/2$、$1/4$、$3/4$、$1/8$、$3/8$、$5/8$和$7/8$。二倍运算使$3/8$变为$3/4$，再变为$1/2$，然后变为$0$（@fig:injf-prufer）。

::: definition def:injf-prufer-group (普吕弗群)
设$p$是素数。**普吕弗群**$\mathbb{Z}(p^\infty)$是$\mathbb{Q}/\mathbb{Z}$的子群，由所有阶为$p$的幂的元素组成：
$$ \mathbb{Z}(p^\infty) = \{ a/p^k + \mathbb{Z} : a \in \mathbb{Z},\ k \geq 0 \} . $$
对$k \geq 0$，设$H_k$为由$1/p^k$生成的子群。
:::

::: lean def:injf-prufer-group
:::

::: proposition prop:injf-prufer (普吕弗群) {lean="none: this library has stated only that the group is divisible, not the list of its subgroups"}
设$p$是一个素数。

1. $\mathbb{Z}(p^\infty)$是可除群，因此它是单射的$\mathbb{Z}$-模。
2. $H_k \cong \mathbb{Z}/p^k$，并且$\mathbb{Z}(p^\infty)$中不同于$\mathbb{Z}(p^\infty)$的子群正是各个$H_k$。它们构成一条链$0 = H_0 \subset H_1 \subset H_2 \subset \cdots$。
3. $\mathbb{Q}/\mathbb{Z} = \bigoplus_p \mathbb{Z}(p^\infty)$，其中和式取遍所有素数$p$。
:::

::: proof
1. 设$x = a/p^k$，$n = p^j m$，且$p \nmid m$。由于$m$与$p^{k+j}$互素，存在$m'$使得$mm' \equiv 1 \pmod{p^{k+j}}$。令$y = m'a/p^{k+j}$。则$ny = mm'a/p^k$，且$ny - x = (mm' - 1)a/p^k$是整数，因为$p^{k+j}$整除$mm' - 1$。所以$ny = x$在$\mathbb{Q}/\mathbb{Z}$中成立，而@thm:injf-pid-divisible说明了单射性。

2. 元素$1/p^k$的阶是$p^k$，所以$H_k \cong \mathbb{Z}/p^k$。设$H$是一个子群，并设$a/p^k \in H$且$p \nmid a$。选取$b$使得$ab \equiv 1 \pmod{p^k}$。则在$\mathbb{Q}/\mathbb{Z}$中$b \cdot a/p^k = 1/p^k$，所以$H_k \subseteq H$。$H$的每个非零元素都可写成某个$k$的形式。因此$H$是它所包含的各个$H_k$的并。如果这些$k$有最大值$K$，则$H = H_K$。如果没有，则$H = \mathbb{Z}(p^\infty)$。

3. 设$x = a/n$，$n = p_1^{e_1} \cdots p_s^{e_s}$。数$n/p_i^{e_i}$的最大公因数是$1$，所以存在整数$c_i$，使得$\sum_i c_i n/p_i^{e_i} = 1$。于是$a/n = \sum_i c_i a/p_i^{e_i}$是群$\mathbb{Z}(p_i^\infty)$中元素的和。因此这些群生成$\mathbb{Q}/\mathbb{Z}$。设$x_1 + \dots + x_s = 0$，其中$x_i \in \mathbb{Z}(p_i^\infty)$的阶为$p_i^{f_i}$，且$p_i$互不相同。乘以$N = p_2^{f_2} \cdots p_s^{f_s}$，得到$N x_1 = 0$。$x_1$的阶同时整除$N$和$p_1^{f_1}$，所以其阶为$1$，从而$x_1 = 0$。同理，每个$x_i = 0$，所以这个和是直和。
:::

::: figure fig:injf-prufer {fig=a6-injf-prufer width=0.75}
圆$\mathbb{R}/\mathbb{Z}$上的普吕弗群$\mathbb{Z}(2^\infty)$。阶整除$2$、$4$和$8$的点分别属于$H_1$、$H_2$和$H_3$，它们画在三个圆上，最外面的圆对应$H_3$。乘以2把$H_{k+1}$映射到$H_k$上，两个点对应一个点。箭头沿着$3/8 \mapsto 3/4 \mapsto 1/2 \mapsto 0$所指的方向。
:::

所以$\mathbb{Z}(p^\infty)$是@fig:injf-prufer中循环群链$\mathbb{Z}/p \subset \mathbb{Z}/p^2 \subset \cdots$的并。它不是有限生成的，因为有限个元素都落在某个$H_k$中。第1部分的证明是一个算法。

::: algorithm alg:injf-prufer (普吕弗群中的除法) {lean="none: the proof needs the subgroups of the Prüfer group, which are not in Lean yet"}
输入：质数$p$，$\mathbb{Z}(p^\infty)$中的元素$x = a/p^k$，以及$n \geq 1$。输出：所有满足$ny = x$的$y \in \mathbb{Z}(p^\infty)$。

1. 写出$n = p^j m$，其中$p \nmid m$。
2. $m' \gets$$m$模$p^{k+j}$的逆元
3. $y_0 \gets m'a/p^{k+j}$
4. 对$i = 0, 1, \dots, p^j - 1$返回$y_0 + i/p^j$，每项都对$1$取模。
:::

第1部分的证明表明$ny_0 = x$。其他解与$y_0$之差是$\mathbb{Z}(p^\infty)$中$ny = 0$的解。阶为$p^l$的元素满足$ny = 0$，当且仅当$p^l$整除$n$，即$l \leq j$。因此这些解是$H_j$中阶为$p^j$的元素。对于$\mathbb{Z}(2^\infty)$中的$4y = 1/2$，$j = 2$且$m = 1$，解为$1/8$、$3/8$、$5/8$和$7/8$（@fig:injf-divisible）。对于$6y = 1/4$，$j = 1$，$m = 3$且$m' = 3$，因为$9 \equiv 1 \pmod 8$。解为$3/8$和$7/8$。在$\mathbb{Q}/\mathbb{Z}$中，同一方程有六个解$t = 0, \dots, 5$（$(1 + 4t)/24$），其中$3/8$和$7/8$是阶为$2$的幂的两个解。函数`Divide`在`examples/A6/injflat`中按该算法运行，测试`TestDivide`检验这些解。

```go file=examples/A6/injflat/injflat.go region=divide
j, m := int64(0), n
for m%p == 0 {
    j, m = j+1, m/p
}
pk, pj := power(p, k), power(p, j)
mod := pk * pj
y0 := inverse(m, mod) * (a % mod) % mod
var ys []Frac
for i := int64(0); i < pj; i++ {
    ys = append(ys, NewFrac(y0+i*pk, mod))
}
```

::: figure fig:injf-divisible {fig=a6-injf-divisible width=0.6}
在$\mathbb{Q}/\mathbb{Z}$中除以$4$。方程$4y = 1/2$有四个解$1/8$、$3/8$、$5/8$和$7/8$，彼此相差四分之一圈。乘以$4$使每个解绕圆周转四倍的距离，每个都落在$1/2$上。
:::

每个可除群都是若干个$\mathbb{Q}$与普吕弗群的直和，每种拷贝的个数由群唯一确定[@rotman1995, 第10章]。我们不使用这个结论，@exr:injf-baer1940证明了它。

## 每个模都包含在一个单射模中

由$1 \mapsto 1/n$，群$\mathbb{Z}/n$包含在可除群$\mathbb{Q}/\mathbb{Z}$中，而$\mathbb{Z}$包含在$\mathbb{Q}$中。所以每个有限生成阿贝尔群都包含在一个群$\mathbb{Q}^r \oplus (\mathbb{Q}/\mathbb{Z})^s$中，它是可除的，因而是单射的。到$\mathbb{Q}/\mathbb{Z}$的映射对每个模都做到这一点。

::: definition def:injf-character-module (特征模)
设$R$为一个环，$M$为左$R$-模。$M$的**特征模**是阿贝尔群
$$ M^+ = \operatorname{Hom}_{\mathbb{Z}}(M, \mathbb{Q}/\mathbb{Z}) , $$
这是一个右$R$-模，作用由$(\varphi r)(m) = \varphi(rm)$给出。对于线性映射$u: M \to N$，映射$u^+: N^+ \to M^+$是$\varphi \mapsto \varphi u$。右$R$-模的特征模以同样的方式成为左$R$-模。
:::

::: lean def:injf-character-module
:::

对于有限阿贝尔群$A$，$A^+ \cong A$（@exr:hadj-pontryagin），且$\mathbb{Z}^+ \cong \mathbb{Q}/\mathbb{Z}$，映射由$\varphi \mapsto \varphi(1)$给出。

::: proposition prop:injf-character (特征区分元素)
设$M$是左$R$-模。

1. 对于每一个非零$m \in M$，存在$\varphi \in M^+$使得$\varphi(m) \neq 0$成立。
2. 一个线性映射$u: M \to N$是单射当且仅当$u^+: N^+ \to M^+$是满射。
:::

::: proof
1. 子群$\mathbb{Z}m$同构于$\mathbb{Z}$，或同构于$\mathbb{Z}/n$，其中$n \geq 2$。第一种情形取$\varphi_0(km) = k/2$，第二种情形取$\varphi_0(km) = k/n$。这是一个良定义的同态$\mathbb{Z}m \to \mathbb{Q}/\mathbb{Z}$，且$\varphi_0(m) \neq 0$。由于$\mathbb{Q}/\mathbb{Z}$是单射，$\varphi_0$可延拓为$\varphi: M \to \mathbb{Q}/\mathbb{Z}$。

2. 若$u$是单射，则每个$\varphi: M \to \mathbb{Q}/\mathbb{Z}$都等于某个$\psi$的$\psi u$，因为$\mathbb{Q}/\mathbb{Z}$是单射。所以$u^+$是满射。若$u(m) = 0$且$m \neq 0$，取第1部分中的$\varphi$。每个$\psi u$在$m$处为$0$，所以$\varphi$不是$\psi u$的形式。
:::

::: lean prop:injf-character
:::

::: theorem thm:injf-enough-injectives (足够多的单射模)
设$R$是一个环。

1. 对于每个可除群$D$，群$\operatorname{Hom}_{\mathbb{Z}}(R, D)$是单射左$R$-模，且$(rg)(s) = g(sr)$。
2. 每个左$R$-模$M$都是某个单射左$R$-模的子模。
:::

::: proof
1. 设$i: A \to B$是单射的，$f: A \to \operatorname{Hom}_{\mathbb{Z}}(R, D)$是线性的。映射$f_0(a) = f(a)(1)$是同态$A \to D$。由于$D$是单射$\mathbb{Z}$-模，存在同态$g_0: B \to D$使得$f_0 = g_0 i$。令$g(b)(s) = g_0(sb)$。则$g(rb)(s) = g_0(srb) = g(b)(sr) = (r\,g(b))(s)$，所以$g$是线性的。对$a \in A$，$g(i(a))(s) = g_0(i(sa)) = f(sa)(1) = (s f(a))(1) = f(a)(s)$，所以$gi = f$。

2. 令$D = \prod_{\varphi \in M^+} \mathbb{Q}/\mathbb{Z}$，它是$\mathbb{Q}/\mathbb{Z}$的若干个副本的乘积，$M$的每个特征对应一个副本。它是可除的，因为每个坐标都可以做除法。同态$j: M \to D$，由$j(m) = (\varphi(m))_\varphi$给出，根据@prop:injf-character第1部分是单射的。设$J(m)$是$\operatorname{Hom}_{\mathbb{Z}}(R, D)$中的映射$s \mapsto j(sm)$。则$J(rm)(s) = j(srm) = (r J(m))(s)$，所以$J$是线性的，并且$J$是单射，因为$J(m)(1) = j(m)$。由第1部分，$J$将$M$放入一个单射模中。
:::

::: lean thm:injf-enough-injectives
:::

第1部分是@thm:hadj-adjunction的伴随，其中$R$作为$(\mathbb{Z}, R)$-双模：映射$A \to \operatorname{Hom}_{\mathbb{Z}}(R, D)$与映射$R \otimes_R A \cong A \to D$对应，证明是对后一种情形的推广。对于$D = \mathbb{Q}/\mathbb{Z}$，模$\operatorname{Hom}_{\mathbb{Z}}(R, D)$是$R$作为右$R$-模的特征模。对于$R = \mathbb{Z}$，$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}, D) \cong D$，证明将$M$放入若干个$\mathbb{Q}/\mathbb{Z}$的副本的乘积中。对于$M = \mathbb{Z}/n$，一个特征就够了：映射$1 \mapsto 1/n$是单射。

::: check chk:injf-divisible
1. 按$\mathbb{Z}(3^\infty)$的顺序列出$H_2$的元素，并在$\mathbb{Z}(3^\infty)$中解$3y = 1/3$。
2. 将$1/12$表示为$\mathbb{Z}(2^\infty)$中的一个元素与$\mathbb{Z}(3^\infty)$中的一个元素的和。
3. 求$\mathbb{Z} \oplus \mathbb{Z}/6$的一个特征$\varphi$，使得$\varphi(0, 3) \neq 0$。
:::
