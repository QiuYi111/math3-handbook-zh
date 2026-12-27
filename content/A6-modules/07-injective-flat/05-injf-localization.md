---
title: 模的局部化
---

## 分子为模元素的分式

在本节和下一节中，$R$是交换环。A4 构造了整环的分式环$S^{-1}R$。现在我们让分子是模的元素。取$M = \mathbb{Z}/12$，并让分母是奇整数。分式是$m/s$，其中$m \in \mathbb{Z}/12$且$s$为奇数。由于$3$是分母，它应当成为单位。但$3 \cdot 4 = 0$在$\mathbb{Z}/12$中，所以$4/1$必须是$0$。A4 的规则：当$s'm = sm'$时$m/s = m'/s'$。它不能使$4/1$等于$0/1$，而且在这里甚至不是传递的。确实，$4/1 \sim 0/3$，因为$3 \cdot 4 = 0 = 1 \cdot 0$在$\mathbb{Z}/12$中，且$0/3 \sim 0/1$。但$1 \cdot 4 \neq 1 \cdot 0$。从分母中乘上一个额外的因子$u$可以修正这一点。

::: definition def:injf-localized-module (局部化模)
设$R$是交换环，$S$是$R$的乘法集，$M$是$R$-模。在$M \times S$上规定：当存在$u \in S$使得$u(s'm - sm') = 0$时，$(m, s) \sim (m', s')$。**局部化模**$S^{-1}M$是由这些等价类$m/s$组成的集合，并带有
$$ \frac{m}{s} + \frac{m'}{s'} = \frac{s'm + sm'}{ss'}, \qquad \frac{r}{t} \cdot \frac{m}{s} = \frac{rm}{ts} . $$ {#eq:injf-operations}
设$\mathfrak{p}$是$R$的素理想。取$S = R \setminus \mathfrak{p}$时，$M_{\mathfrak{p}}$记作$S^{-1}M$。当$R = \mathbb{Z}$且$p$是素数时，记$M_{(p)}$为$M_{p\mathbb{Z}}$。
:::

::: lean def:injf-localized-module
:::

这个关系是传递的。如果 $u(s'm - sm') = 0$ 和 $v(s''m' - s'm'') = 0$，那么
$$ uvs'(s''m - sm'') = vs'' \cdot u(s'm - sm') + us \cdot v(s''m' - s'm'') = 0 , $$
于是 $uvs' \in S$成立。验证运算 @eq:injf-operations 是良定义的并满足模的规则，也是同类的检查。当$M = R$时，它们给出环$S^{-1}R$，而$S^{-1}M$是$S^{-1}R$-模。若$R$是整环且$0 \notin S$，则因子$u$可以约去，于是$S^{-1}R$是@def:idom-ring-of-fractions的分式环。因此$\mathbb{Z}_{(p)}$是由分母为$p \nmid b$的分式$a/b$组成的环（@ex:idom-rings-of-fractions）。

映射$\lambda: M \to S^{-1}M$，定义为$\lambda(m) = m/1$，是$R$-线性的。它的核由这样的$m$组成：对某个$u \in S$有$um = 0$。若$0 \in S$，则$S^{-1}M = 0$。

::: example ex:injf-z12 (模 12 的整数的局部化)
设$M = \mathbb{Z}/12$。在素数$2$处，奇数$3$消去$4$和$8$，而没有奇数消去其余元素，因此$\ker \lambda = \{0, 4, 8\}$。对奇数$s$，选取$t$使$st \equiv 1 \pmod 4$成立。则$m/s = tm/1$，因为在$\mathbb{Z}/12$中$3(m - stm) = 3(1 - st)m = 0$。所以$\lambda$是满射的，且$M_{(2)} \cong M/\{0, 4, 8\} \cong \mathbb{Z}/4$（@fig:injf-localization）。同样，$4$消去$\{0, 3, 6, 9\}$，且$M_{(3)} \cong \mathbb{Z}/3$。对素数$p \geq 5$，数$12$属于$S = \mathbb{Z} \setminus p\mathbb{Z}$并消去$M$，所以$M_{(p)} = 0$。
:::

::: figure fig:injf-localization {fig=a6-injf-localization width=0.9}
映射 $\lambda$从$\mathbb{Z}/12$到它的局部化。(a) $\lambda: \mathbb{Z}/12 \to (\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$。(b) $\lambda: \mathbb{Z}/12 \to (\mathbb{Z}/12)_{(3)} \cong \mathbb{Z}/3$。每个元素都映到它模 $4$ 或模 $3$ 的余数。核$\{0, 4, 8\}$和$\{0, 3, 6, 9\}$分别是被$3$和$4$消去的元素，而这些数是单位。
:::

## 局部化作为张量积

::: theorem thm:injf-localization-tensor (局部化是一个张量积)
设$R$是交换环，$S$是乘法集，$M$是$R$-模。则存在$S^{-1}R$-模同构
$$ S^{-1}R \otimes_R M \cong S^{-1}M, \qquad \frac{r}{s} \otimes m \mapsto \frac{rm}{s} , $$
其逆映射为$m/s \mapsto (1/s) \otimes m$。
:::

::: proof
映射$\beta(r/s, m) = rm/s$是良定义的：若$u(s'r - sr') = 0$，则$u(s'rm - sr'm) = 0$，所以$rm/s = r'm/s'$。它对每个变量都是可加的，并且对$a \in R$有$\beta((r/s)a, m) = \beta(r/s, am)$。由@thm:tnsm-universal可知，它给出一个同态$\varphi$，满足$\varphi((r/s) \otimes m) = rm/s$。

定义$\psi(m/s) = (1/s) \otimes m$。若$u(s'm - sm') = 0$，则
$$ \frac1s \otimes m = \frac{us'}{uss'} \otimes m = \frac{1}{uss'} \otimes us'm = \frac{1}{uss'} \otimes usm' = \frac{1}{s'} \otimes m' , $$
所以$\psi$是良定义的。它是可加的，因为$(1/ss') \otimes (s'm + sm') = (1/s) \otimes m + (1/s') \otimes m'$。现在$\varphi\psi(m/s) = m/s$，且$\psi\varphi((r/s) \otimes m) = (1/s) \otimes rm = (r/s) \otimes m$。纯张量生成$S^{-1}R \otimes_R M$，所以$\psi\varphi$是恒等映射。由@eq:injf-operations可知，$\varphi$是$S^{-1}R$-线性的。
:::

::: lean thm:injf-localization-tensor
:::

所以$\mathbb{Q} \otimes M \cong S^{-1}M$，其中$S = \mathbb{Z} \setminus \{0\}$，这消去了$M$的挠，正如@prop:tnsm-q-torsion所发现的。令$n = p^e m$，其中$p \nmid m$。由@prop:snf-crt-split得$\mathbb{Z}/n \cong \mathbb{Z}/p^e \oplus \mathbb{Z}/m$。数$m$属于$S = \mathbb{Z} \setminus p\mathbb{Z}$并消去$\mathbb{Z}/m$，所以$(\mathbb{Z}/m)_{(p)} = 0$。每个$s \in S$模$p^e$都是单位，所以$\lambda: \mathbb{Z}/p^e \to (\mathbb{Z}/p^e)_{(p)}$是单射，且它是满射，因为$x/s = s^{-1}x/1$。由@prop:tnsm-direct-sums，局部化保持直和，所以
$$ \mathbb{Z}_{(p)} \otimes \mathbb{Z}/n \cong (\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e . $$ {#eq:injf-zp-zn}
这给出了每个有限阿贝尔群由其不变因子所确定的局部化。

::: algorithm alg:injf-localize (有限阿贝尔群的局部化) {lean="none: the proof needs the localization of a finite cyclic group at a prime and the bookkeeping of invariant factors, which Mathlib does not have"}
输入：有限阿贝尔群$A$的不变因子$d_1 \mid d_2 \mid \dots \mid d_k$，以及素数$p$。输出：$A_{(p)}$的不变因子。

1. 对每个$i$：$e_i \gets$$p$在$d_i$中的指数
2. 按顺序返回满足$e_i > 0$的数$p^{e_i}$
:::

因为$d_i$整除$d_{i+1}$，所以$e_i \leq e_{i+1}$，因此输出仍是不变因子链。对于$A = \mathbb{Z}/6 \oplus \mathbb{Z}/60$，局部化为：$2$处的$\mathbb{Z}/2 \oplus \mathbb{Z}/4$，$3$处的$\mathbb{Z}/3 \oplus \mathbb{Z}/3$，$5$处的$\mathbb{Z}/5$。它们的阶分别是$8$、$9$和$5$，乘积为$360 = 6 \cdot 60$。一般地，$A \cong \bigoplus_p A_{(p)}$，这是对每个不变因子应用@prop:snf-crt-split得到的。函数`Localize`在`examples/A6/injflat`中实现了该算法，而`TestLocalize`检验了这个例子。

```go file=examples/A6/injflat/injflat.go region=localize
var out []int64
for _, di := range d {
    q := int64(1)
    for di%p == 0 {
        q, di = q*p, di/p
    }
    if q > 1 {
        out = append(out, q)
    }
}
```

## 局部化是正合的

::: proposition prop:injf-localization-exact (局部化是正合的)
设$R$是交换环，$S$是乘法集。对线性映射$f: A \to B$，定义$S^{-1}f(a/s) = f(a)/s$。

1. 若$A \xrightarrow{f} B \xrightarrow{g} C$在$B$处精确成立，则$S^{-1}A \xrightarrow{S^{-1}f} S^{-1}B \xrightarrow{S^{-1}g} S^{-1}C$在$S^{-1}B$处精确成立。
2. $S^{-1}R$是平坦的$R$-模。
:::

::: proof
1. 由于 $gf = 0$，$S^{-1}g\, S^{-1}f = 0$。将 $g(b)/s = 0$ 代入 $S^{-1}C$。则 $u\,g(b) = 0$ 对某个 $u \in S$ 成立，因此 $g(ub) = 0$ 和 $ub = f(a)$ 对某个 $a \in A$ 成立。故得 $b/s = ub/(us) = S^{-1}f(a/(us))$。

2. 设$f: A \to B$为单射。由@thm:injf-localization-tensor及从$A \otimes S^{-1}R$到$S^{-1}R \otimes A$的同构$a \otimes x \mapsto x \otimes a$，映射$f \otimes 1$变为$S^{-1}f$。由第1部分，结合精确序列$0 \to A \to B$，映射$S^{-1}f$是单射。
:::

::: lean prop:injf-localization-exact
:::

所以$\mathbb{Z}_{(p)}$、$\mathbb{Z}[1/2]$和$\mathbb{Q}$是平坦$\mathbb{Z}$-模，且它们都不是投射模（@prop:injf-q-not-projective、@exr:injf-zp-not-projective）。这给出了一个不依赖@lem:injf-finite的$\mathbb{Q}$是平坦模的第二种证明。

::: check chk:injf-localization
1. 求$\lambda: \mathbb{Z}/18 \to (\mathbb{Z}/18)_{(3)}$的核，以及群$(\mathbb{Z}/18)_{(3)}$。
2. 求 $(\mathbb{Z}/2 \oplus \mathbb{Z}/36)_{(2)}$ 和 $(\mathbb{Z}/2 \oplus \mathbb{Z}/36)_{(3)}$。
3. 证明 $\mathbb{Z}[1/2] \otimes \mathbb{Z}/6 \cong \mathbb{Z}/3$，其中 $\mathbb{Z}[1/2] = S^{-1}\mathbb{Z}$ 对于 $S = \{1, 2, 4, 8, \dots\}$。
:::
