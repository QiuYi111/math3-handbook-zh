---
title: 整数上的计算
---

## 循环群

本节中$\otimes$表示$\otimes_{\mathbb{Z}}$，平衡映射是指对每个变量都可加的映射（@ex:tnsm-balanced的情况3）。@sec:tnsm-balanced中对$\mathbb{Z}/4 \times \mathbb{Z}/6$的论证对任意两个循环群都成立。

::: proposition prop:tnsm-cyclic-groups (循环群的张量积)
设$m, n \geq 1$，$d = \gcd(m, n)$。则由同构$a \otimes b \mapsto ab \bmod d$得$\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/d$。特别地，当$m$与$n$互素时，$\mathbb{Z}/m \otimes \mathbb{Z}/n = 0$。
:::

::: proof
映射$\mu(a, b) = ab \bmod d$是良定义的，因为$d$整除$m$和$n$，且它对每个变量都可加。所以@thm:tnsm-universal给出$\tilde\mu$，且$\tilde\mu(a \otimes b) = ab \bmod d$；而$\tilde\mu$是满射，因为$\tilde\mu(1 \otimes 1) = 1$。

每个纯张量都是$a \otimes b = ab\,(1 \otimes 1)$，所以$1 \otimes 1$生成该群。由贝祖等式，有$d = um + vn$，其中$u, v \in \mathbb{Z}$，且
$$ d\,(1 \otimes 1) = u\,(m \otimes 1) + v\,(1 \otimes n) = u\,(0 \otimes 1) + v\,(1 \otimes 0) = 0 . $$
所以该群至多有 $d$ 个元素，且满射映射 $\tilde\mu$ 是双射。
:::

::: lean prop:tnsm-cyclic-groups
:::

在$\mathbb{Z}/4 \otimes \mathbb{Z}/6$中，$d = 2$，所以纯张量$a \otimes b$在$ab$为奇数时等于$1 \otimes 1$，否则等于$0$（@fig:tnsm-cyclic）。

::: figure fig:tnsm-cyclic {fig=a6-tnsm-cyclic width=0.95}
纯张量$a \otimes b$对应$\mathbb{Z}/4 \otimes \mathbb{Z}/6$中的$24$个对$(a, b)$，其中$a$沿行变化，$b$沿列变化。每个都是$ab\,(1 \otimes 1)$，且$2\,(1 \otimes 1) = 0$，所以$a$和$b$都为奇数的六个阴影格是$1 \otimes 1$，其余$18$个格是$0$。
:::

当阶数互素时，如$\mathbb{Z}/4 \otimes \mathbb{Z}/9$，结果为$0$。又由@prop:tnsm-unit得$\mathbb{Z} \otimes \mathbb{Z}/n \cong \mathbb{Z}/n$；这正是把$\mathbb{Z}$看作$\mathbb{Z}/0$时的命题。

## 挠与有理数

在挠群中，每个元素的阶都有限（@def:modh-torsion）。

::: proposition prop:tnsm-q-torsion (有理数消去挠)
设$T$是挠阿贝尔群。则$\mathbb{Q} \otimes T = 0$。特别地，对每个$n \geq 1$都有$\mathbb{Q} \otimes \mathbb{Z}/n = 0$。
:::

::: proof
只需证明对纯张量有$q \otimes t = 0$。设$n \geq 1$，其中$nt = 0$。则
$$ q \otimes t = \Bigl(n \cdot \frac{q}{n}\Bigr) \otimes t = \frac{q}{n} \otimes nt = \frac{q}{n} \otimes 0 = 0 . $$
:::

::: lean prop:tnsm-q-torsion
:::

@fig:tnsm-torsion给出了$\frac12 \otimes 1$的链式等式。证明只用到：对每个$n \geq 1$，$\mathbb{Q}$的每个元素都是某个元素的$n$倍。所以它对任何具有此性质的群$D$都证明$D \otimes T = 0$，例如$\mathbb{R}$或$\mathbb{Q}/\mathbb{Z}$。第7章称这类群为可除群。

::: figure fig:tnsm-torsion {fig=a6-tnsm-torsion width=0.95}
为什么$\mathbb{Q} \otimes \mathbb{Z}/n = 0$。上图：在$\mathbb{Q} \otimes \mathbb{Z}/3$中，张量$\frac12 \otimes 1$经过四步变形等于$0$。下图：对$q \otimes t$且$nt = 0$作同样的变形，并标出每一步所用的规则。
:::

::: example ex:tnsm-q-q (群$\mathbb{Q} \otimes \mathbb{Q}$)
乘积$\mu(x, y) = xy$给出$\tilde\mu : \mathbb{Q} \otimes \mathbb{Q} \to \mathbb{Q}$，且$\tilde\mu(x \otimes y) = xy$。对于$y = c/e$，其中$c$和$e \geq 1$是整数，
$$ x \otimes \frac{c}{e} = \Bigl(e \cdot \frac{x}{e}\Bigr) \otimes \frac{c}{e} = \frac{x}{e} \otimes c = \frac{cx}{e} \otimes 1 = xy \otimes 1 . $$
所以每个张量都是某个$z$的$z \otimes 1$，且$\psi(z) = z \otimes 1$是满射。由于$\tilde\mu\psi(z) = z$，$\psi$是同构，其逆为$\tilde\mu$。
:::

在$\mathbb{Z} \otimes \mathbb{Z}/3 \cong \mathbb{Z}/3$中，$1 \otimes 1 \neq 0$，但在$\mathbb{Q} \otimes \mathbb{Z}/3$中，$1 \otimes 1 = 0$。所以$1 \otimes 1$是否等于$0$取决于第一个因子$1$所在的模是$\mathbb{Z}$还是$\mathbb{Q}$，而不取决于元素$1$。

::: example ex:tnsm-2z (张量$2 \otimes 1$)
在$\mathbb{Z} \otimes \mathbb{Z}/2$中，$2 \otimes 1 = 1 \otimes 2 = 1 \otimes 0 = 0$。在$2\mathbb{Z} \otimes \mathbb{Z}/2$中这不再成立，因为$1 \notin 2\mathbb{Z}$，且$2 \otimes 1 \neq 0$：$2\mathbb{Z} \times \mathbb{Z}/2$上的映射$(2k, b) \mapsto kb \bmod 2$是平衡的，并把$(2, 1)$映到$1$。
:::

所以包含映射$\iota : 2\mathbb{Z} \to \mathbb{Z}$是单射，但$\iota \otimes \mathrm{id}$把非零的$2 \otimes 1$映到$0$（@sec:tnsm-right-exact）。

## 商去一个理想

@prop:tnsm-cyclic-groups从$\mathbb{Z}/m\mathbb{Z}$推广到任意商环。设$I$是$R$的双边理想，$M$是左$R$-模，令$IM$为所有$am$（其中$a \in I$，$m \in M$）生成的子群。它是子模，因为$r(am) = (ra)m$。

::: theorem thm:tnsm-quotient (与商环作张量积)
设$R$是环，$I$是双边理想，$M$是左$R$-模。则
$$ R/I \otimes_R M \cong M/IM $$
作为左$R$-模，有同构$(r + I) \otimes m \mapsto rm + IM$。
:::

::: proof
左边由@prop:tnsm-bimodule成为左$R$-模。映射$\beta(r + I, m) = rm + IM$是良定义的，因为对$r - r' \in I$有$(r - r')m \in IM$。它是平衡的，因为$\beta((r + I)s, m) = rsm + IM = \beta(r + I, sm)$。所以@thm:tnsm-universal给出$\varphi$，且$\varphi((r + I) \otimes m) = rm + IM$，并且$\varphi$是$R$-线性的，因为对纯张量$x$有$\varphi(sx) = s\varphi(x)$。

为构造逆映射，令$\psi(m) = (1 + I) \otimes m$。对$a \in I$，$\psi(am) = (a + I) \otimes m = 0$，所以$\psi$诱导出$\bar\psi : M/IM \to R/I \otimes_R M$。于是$\varphi\bar\psi(m + IM) = m + IM$，且$\bar\psi\varphi((r + I) \otimes m) = (1 + I) \otimes rm = (r + I) \otimes m$。所以$\bar\psi\varphi$在纯张量上是恒等映射，从而处处是恒等映射。
:::

::: lean thm:tnsm-quotient
:::

对交换环的理想$I$和$J$，取$M = R/J$得$IM = (I + J)/J$，从而有$R/I \otimes_R R/J \cong R/(I + J)$（@thm:modh-isomorphism-theorems）。例如，$\mathbb{Q}[x]/(x - 1) \otimes_{\mathbb{Q}[x]} \mathbb{Q}[x]/(x + 1) = 0$，因为$(x + 1) - (x - 1) = 2$是$\mathbb{Q}[x]$中的单位。

## 有限阿贝尔群

有限阿贝尔群的形式是$A \cong \mathbb{Z}/a_1 \oplus \dots \oplus \mathbb{Z}/a_s$，其不变因子为$1 < a_1 \mid \dots \mid a_s$（@cor:snf-abelian-groups）。取$B \cong \bigoplus_j \mathbb{Z}/b_j$，再结合@prop:tnsm-cyclic-groups和@prop:tnsm-direct-sums（在@sec:tnsm-right-exact中证明），可得
$$ A \otimes B \cong \bigoplus_{i, j} \mathbb{Z}/\gcd(a_i, b_j) . $$ {#eq:tnsm-groups}

::: algorithm alg:tnsm-groups (两个有限阿贝尔群的张量积) {lean="none: this library has only the step for two cyclic groups"}
输入：$A$的不变因子$a_1 \mid \dots \mid a_s$和$B$的不变因子$b_1 \mid \dots \mid b_t$。输出：$A \otimes B$的不变因子。

1. $L \gets$所有对$(i, j)$的$\gcd(a_i, b_j)$构成的列表
2. 去掉$L$中为$1$的项。
3. 把$L$的每一项分解为素数幂$p^e$
4. 对每个素数$p$：把$p$的指数按$e_1(p) \geq e_2(p) \geq \dots$排序
5. $u \gets$同一个素数的指数的最大个数
6. 对于$k = 1, \dots, u$（即$d_{u + 1 - k} \gets \prod_p p^{e_k(p)}$），若$e_k(p) = 0$超过$p$的列表末尾，则
7. 返回 $d_1 \mid d_2 \mid \dots \mid d_u$

第4至6步是@thm:snf-elementary的第2部分。$A \otimes B$的阶是$\prod_{i, j} \gcd(a_i, b_j)$。
:::

取 $A = \mathbb{Z}/2 \oplus \mathbb{Z}/12$ 和 $B = \mathbb{Z}/4 \oplus \mathbb{Z}/18$。第一步得到 $L = (2, 2, 4, 6)$。第三步得到 $2$、$2$、$2^2$、$2$ 和 $3$。$2$ 的指数是 $2, 1, 1, 1$，$3$ 的指数是 $1$，所以 $u = 4$、$d_4 = 2^2 \cdot 3 = 12$ 和 $d_3 = d_2 = d_1 = 2$：
$$ (\mathbb{Z}/2 \oplus \mathbb{Z}/12) \otimes (\mathbb{Z}/4 \oplus \mathbb{Z}/18) \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/12, $$
阶为$2 \cdot 2 \cdot 4 \cdot 6 = 96$的群。

函数`TensorGroups`（在`examples/A6/tensor`中）把数$\gcd(a_i, b_j)$放到矩阵的对角线上，以此给出群@eq:tnsm-groups。它对`examples/A4/smith`用`StructureOf`，从 Smith 标准形中读出不变因子：

```go file=examples/A6/tensor/tensor.go region=groups
var d []int64
for _, x := range a {
    for _, y := range b {
        d = append(d, gcd(x, y))
    }
}
if len(d) == 0 {
    return nil
}
m := make([][]int64, len(d))
for i := range m {
    m[i] = make([]int64, len(d))
    m[i][i] = d[i]
}
return smith.StructureOf(m).Invariant
```

它的测试验证程序能找出上述的群。一个自由部分会添加另一个群的副本：$\mathbb{Z}^r \otimes B \cong B^r$，由@thm:tnsm-free得出。

::: check chk:tnsm-over-z
1. 求$\mathbb{Z}/6 \otimes \mathbb{Z}/15$，以及其中元素$2 \otimes 5$的阶。
2. 求 $\mathbb{Q} \otimes \mathbb{Z}$ 和 $\mathbb{Q} \otimes (\mathbb{Z} \oplus \mathbb{Z}/5)$。
3. 使用@thm:tnsm-quotient证明$\mathbb{Z}[x]/(x) \otimes_{\mathbb{Z}[x]} \mathbb{Z}[x]/(x - 2) \cong \mathbb{Z}/2$。
4. 求$(\mathbb{Z}/2 \oplus \mathbb{Z}/4) \otimes \mathbb{Z}/6$的不变因子。
:::
