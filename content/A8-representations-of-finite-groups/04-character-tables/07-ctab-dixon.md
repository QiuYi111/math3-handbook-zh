---
title: 计算表格
---

## Burnside 方法

类常数通过线性代数还原出表格。对每个类$C_i$，记$M_i$为$r \times r$矩阵，其元素为$(M_i)_{jk} = a_{ijk}$。对$\chi \in \operatorname{Irr}(G)$，记$w^\chi$为向量，其元素为$w^\chi_k = \omega_\chi(z_k) = |C_k|\chi(g_k)/\chi(1)$，于是$w^\chi_1 = 1$。

1. 矩阵$M_i$两两可交换。$M_i$的转置是在基$z_1, \dots, z_r$下表示映射$u \mapsto z_iu$的矩阵，该映射作用在$\mathbb{C}[G]$的中心上。这些映射两两可交换，因为$z_i$两两可交换。
2. 每个$w^\chi$都是每个$M_i$的特征向量，特征值为$w^\chi_i$。把$\omega_\chi$作用于$z_iz_j = \sum_k a_{ijk}z_k$，得到$w^\chi_iw^\chi_j = \sum_k a_{ijk}w^\chi_k = (M_iw^\chi)_j$。
3. 向量$w^\chi$线性无关。以$w^\chi$为行的矩阵是$D_1^{-1}XD$，其中$X$是表格，$D$是由类大小组成的对角矩阵，$D_1$是由度数组成的对角矩阵，且$X$可逆（第4.2节）。

因此，各$M_i$有共同的特征向量基。一个共同特征空间由所有满足$M_iv = \lambda_iv$的$v$组成，其中$i$取遍所有指标，$\lambda$是一个固定的列表。把$v$写在基$w^\chi$下。那么只有对所有$i$都满足$w^\chi_i = \lambda_i$的那些$w^\chi$才能出现，即$w^\chi = \lambda$。所以每个共同特征空间都是一条直线。Burnside 用这种方法计算表格：把$\mathbb{C}^r$按$M_2$的特征空间分解，再把每个特征空间按$M_3$分解，如此继续。最后得到$r$条直线，每条对应一个$\chi$。

从$\chi$所在的直线出发，缩放$w$使$w_1 = 1$。于是$\chi(g_k) = \chi(1)w_k/|C_k|$，度数由范数得出。设$k^*$为$g_k^{-1}$所在的类。则$w_{k^*} = |C_k|\overline{\chi(g_k)}/\chi(1)$，于是$\langle \chi, \chi \rangle = 1$变为
$$ \chi(1)^2 = |G| \Big/ \sum_{k=1}^{r}\frac{w_kw_{k^*}}{|C_k|} . $$
@fig:ctab-dixon对$S_4$做了这件事。在那里，对换所在的类的矩阵有五个不同的特征值，因此它自己就把$\mathbb{C}^5$分解成了直线。

::: figure fig:ctab-dixon {fig=a8-ctab-dixon width=0.95}
左：$M$是$S_4$中对换所在类的矩阵，在由$1$、$(1\ 2)$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$、$(1\ 2\ 3\ 4)$各共轭类的类和组成的基下。右：它的特征值$6, -6, 0, 2, -2$，满足$w_1 = 1$的特征向量，以及表格的各行$\chi(1)w_k/|C_k|$。
:::

对$S_3$，取第4.6节中的类$1$、$t$、$c$，类常数给出
$$ M_t = \begin{pmatrix} 0 & 1 & 0 \\ 3 & 0 & 3 \\ 0 & 2 & 0 \end{pmatrix} . $$
特征向量$(1, w_t, w_c)$对应特征值$\lambda$，满足$w_t = \lambda$、$3 + 3w_c = \lambda^2$和$2\lambda = \lambda w_c$。当$\lambda \ne 0$时，这给出$w_c = 2$和$\lambda = \pm 3$。当$\lambda = 0$时，它给出$w = (1, 0, -1)$。向量$(1, 3, 2)$和$(1, -3, 2)$给出$s = \sum_k w_kw_{k^*}/|C_k| = 6$，所以$\chi(1) = 1$，对应行$1, 1, 1$和$1, -1, 1$。向量$(1, 0, -1)$给出$s = 1 + 0 + \frac{1}{2} = \frac{3}{2}$，所以$\chi(1)^2 = 4$，对应行$2, 0, -1$。

## Dixon 方法

特征值是代数数，对它们做精确计算很慢。1967年，Dixon 把同样的步骤在模素数$p$下进行，从而给出了**Burnside-Dixon 算法**。设$e$为$G$的指数。每个$\chi(g)$都是$e$次单位根之和，因此它属于$\mathbb{Z}[\zeta_e]$，其中$\zeta_e = e^{2\pi i/e}$。选取素数$p \equiv 1 \pmod{e}$，使$p^2 > 4|G|$成立。$|G|$的每个素因子都整除$e$，所以$p$不整除$|G|$。

群 $\mathbb{F}_p^\times$是阶为 $p - 1$的循环群，因此它有一个阶为 $e$的元素 $z$。于是 $z$是分圆多项式 $\Phi_e$在 $\mathbb{F}_p$上的一个根。多项式 $\Phi_e$不可约（A5，第7章），所以 $\mathbb{Z}[\zeta_e] \cong \mathbb{Z}[x]/(\Phi_e)$，且存在一个环同态 $\theta: \mathbb{Z}[\zeta_e] \to \mathbb{F}_p$满足 $\theta(\zeta_e) = z$。它可扩张为分数 $a/b$上的环同态，其中 $p \nmid b$。对上述所有内容应用 $\theta$。

- 每个$\chi(1)$都小于$p/2$，因为$\chi(1)^2 \le |G| < p^2/4$。每个$|C_k|$都整除$|G|$。所以$p$对两者都不能整除，$\theta(w^\chi)$有定义。它们是矩阵$M_i$在模$p$意义下的公共特征向量。
- 它们在$\mathbb{F}_p$上线性无关。行关系$XDX^* = |G|I$给出$\det X \cdot \overline{\det X} \cdot \prod_k|C_k| = |G|^r$，而右边模$p$不等于$0$。所以$\theta(\det X) \ne 0$。
- 与在$\mathbb{C}$上相同，模$p$的每个公共特征空间都是一条直线。

由这条直线得到：$d = \chi(1)$是$d^2 = |G|/s$在$\mathbb{F}_p$中的根，且$d < p/2$，然后得到$x_k = \theta(\chi(g_k)) = dw_k/|C_k|$。最后一步将$x_k$提升回$\mathbb{Z}[\zeta_e]$。设$g = g_k$，设$m_t$为$\rho(g)$的特征值$\zeta_e^t$的个数，因此有$\chi(g) = \sum_t m_t\zeta_e^t$。对等比级数求和得
$$ m_t = \frac{1}{e}\sum_{l=0}^{e-1}\chi(g^l)\zeta_e^{-tl} . $$
应用$\theta$。由于$0 \le m_t \le \chi(1) < p$，$m_t$的剩余类确定了$m_t$。值$\chi(g^l)$需要幂映射：对每个$k$和$l$，求$g_k^l$的类。

::: algorithm alg:ctab-dixon (伯恩赛德与迪克森算法)
输入：由乘法表给出的有限群$G$。输出：$G$的特征标表，其值在$\mathbb{Z}[\zeta_e]$中。

1. 计算各共轭类，其中$1$的类排第一，并计算类常数$a_{ijk}$、指数$e$、幂映射，以及满足$p^2 > 4|G|$的最小素数$p \equiv 1 \pmod e$。
2. 从$\mathbb{F}_p^r$这个非零空间组成的列表开始。对$i = 2, \dots, r$，将每个维数大于$1$的空间替换为它关于$M_i$模$p$的特征空间。若剩余的不是$r$条直线，则失败。
3. 对每条直线，选择 $w$ 与 $w_1 = 1$。计算 $s = \sum_k w_kw_{k^*}/|C_k|$ 和 $d < p/2$，即 $d^2 = |G|/s$ 模 $p$ 的根。
4. 令 $x_k = dw_k/|C_k|$。对每个类$k$和每个$t < e$，模$p$计算$m_t = \frac{1}{e}\sum_l x_{k,l}z^{-tl}$，其中$x_{k,l}$是$x$在$g_k^l$的类上的值。返回$\chi(g_k) = \sum_t m_t\zeta_e^t$。
:::

程序包 `examples/A8/chartab` 按以下步骤进行。它在乘法表上统计$a_{ijk}$的配对数。第2步是以下循环，其中`eigenspace`返回$M_i$关于$\lambda$在`B`张成空间内的特征空间的一组基。

```go file=examples/A8/chartab/chartab.go region=dixon
start := make([][]int64, r)
for k := range start {
    start[k] = make([]int64, r)
    start[k][k] = 1
}
spaces := [][][]int64{start}
for i := 1; i < r; i++ {
    var next [][][]int64
    for _, B := range spaces {
        if len(B) == 1 {
            next = append(next, B)
            continue
        }
        for lambda := int64(0); lambda < p; lambda++ {
            if E := eigenspace(a[i], B, lambda, p); len(E) > 0 {
                next = append(next, E)
            }
        }
    }
    spaces = next
}
```

第3步和第4步对一个向量`w`的内容如下。这里`z`模$p$的阶为$e$，`pow[k][l]`是$g_k^l$的类，其值以$\zeta_e$的多项式形式存储，如第3章所述。

```go file=examples/A8/chartab/chartab.go region=values
s := int64(0)
for k := range w {
    s = mod(s+w[k]*w[inv[k]]%p*inverse(int64(cl.Size[k]), p), p)
}
d2 := order % p * inverse(s, p) % p
d := int64(1)
for d < p && d*d%p != d2 {
    d++
}
x := make([]int64, r) // chi(Rep[k]) modulo p
for k := range x {
    x[k] = d * w[k] % p * inverse(int64(cl.Size[k]), p) % p
}
for k := range x {
    v := characters.Int(e, 0)
    for t := 0; t < e; t++ {
        m := int64(0)
        for l := 0; l < e; l++ {
            m = mod(m+x[pow[k][l]]*power(z, int64((e-t)*l%e), p), p)
        }
        m = m * inverse(int64(e), p) % p
        v.C[t].SetInt64(m)
    }
    T[n] = append(T[n], v)
}
```

使用表格前应进行检查。第二个算法将表格与第三章和第四章的事实进行对比检验。

::: algorithm alg:ctab-check (检查一张表格)
输入：$G$的类和一个取值于$\mathbb{Q}(\zeta_m)$的表$T$。输出：成功，或第一个未通过的检验。

1. 检验行是否正交归一，使用@alg:chor-inner。
2. 检验$\sum_\chi \chi(g_c)\overline{\chi(g_d)} = \delta_{cd}|G|/|C_c|$对所有类$c$和$d$都成立。
3. 检验每个次数是否为正整数且能整除$|G|$，并且所有次数的平方之和等于$|G|$。
:::

```go file=examples/A8/chartab/chartab.go region=check
for i := range T {
    for j := range T {
        want := characters.Int(m, 0)
        if i == j {
            want = characters.Int(m, 1)
        }
        if !characters.Equal(characters.Inner(cl, T[i], T[j]), want) {
            return fmt.Errorf("the rows %d and %d are not orthonormal", i, j)
        }
    }
}
for c := range r {
    for d := range r {
        s, want := characters.Int(m, 0), characters.Int(m, 0)
        for _, chi := range T {
            s = s.Add(chi[c].Mul(chi[d].Conj()))
        }
        if c == d {
            want = characters.Int(m, int64(n/cl.Size[c]))
        }
        if !characters.Equal(s, want) {
            return fmt.Errorf("the columns %d and %d fail column orthogonality", c, d)
        }
    }
}
sum := int64(0)
for _, chi := range T {
    q, ok := chi[cl.Of[0]].Rational()
    if !ok || !q.IsInt() || q.Sign() <= 0 || int64(n)%q.Num().Int64() != 0 {
        return fmt.Errorf("the degree %v does not divide %d", chi[cl.Of[0]].C, n)
    }
    sum += q.Num().Int64() * q.Num().Int64()
}
if sum != int64(n) {
    return fmt.Errorf("the squares of the degrees add up to %d, not %d", sum, n)
}
```

第3步中的整除性是第7章的一个定理，这里它又作为一个检验。这些检验对本书中的群运行该算法，并检查每个结果。所用的素数是：$7$用于$S_3$，$13$用于$S_4$和$\mathrm{SL}_2(\mathbb{F}_3)$，$31$用于$A_5$，$61$用于$S_5$，$73$用于$\mathrm{GL}_2(\mathbb{F}_3)$。$S_4$的表是第4.1节的表。对于$A_5$，程序求得$\varphi$为$1 + \zeta_{30}^6 + \zeta_{30}^{24}$，并检验$\varphi^2 = \varphi + 1$。次数分别是：$S_5$的为$1, 1, 4, 4, 5, 5, 6$，$\mathrm{SL}_2(\mathbb{F}_3)$的为$1, 1, 1, 2, 2, 2, 3$，$\mathrm{GL}_2(\mathbb{F}_3)$的为$1, 1, 2, 2, 2, 3, 3, 4$。检验还确认$D_4$和$Q_8$给出同一个表。

::: check chk:ctab-dixon
1. 为什么$M_i$在$w^\chi$上的特征值等于元素$w^\chi_i$？
2. 对于$A_5$，求$e$，并验证$p = 31$满足两个条件。
3. 在@fig:ctab-dixon中，从特征向量$(1, 2, -1, 0, -2)$计算$\chi(1)$。
:::
