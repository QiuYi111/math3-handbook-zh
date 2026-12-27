---
title: 域的张量积
---

## 在更大的域上附加上一个根

@ex:tnsm-gaussian-mod-p和@prop:tnsm-cc具有以下模式。

::: theorem thm:tnsm-fields (带有附加根的张量积) {lean="none: the proof needs an isomorphism from the tensor product with a field made by adjoining a root to a quotient of a polynomial ring, a long construction that is not in Lean yet"}
设$k \subseteq L$为域，$f \in k[x]$为次数为$n \geq 1$的首一多项式，且$K = k[x]/(f)$。设$f = g_1^{e_1} \cdots g_r^{e_r}$属于$L[x]$，其$g_i$个根互异、首一且不可约。

1. 存在一个$k$-代数的同构 $K \otimes_k L \cong L[x]/(f)$ 与 $\bar x^j \otimes c \mapsto c\bar x^j$。
2. $L[x]/(f) \cong L[x]/(g_1^{e_1}) \times \dots \times L[x]/(g_r^{e_r})$.
3. $K \otimes_k L$存在非零幂零元当且仅当某个$e_i \geq 2$。若所有$e_i = 1$，则它是$r$个域$L[x]/(g_i)$的乘积，这些域的次数为$\deg g_i$，以$L$为基域。
:::

::: proof
1. 第3部分的@thm:tnsm-algebra应用于$\bar x \mapsto \bar x$以及$L$的包含关系，得到第1部分中的映射$h$。该映射是$L$-线性的，它将$K \otimes_k L$（@prop:quo-polys-mod-p，@thm:tnsm-free）的$L$-基$\bar x^j \otimes 1$、$j < n$映射到$L[x]/(f)$的基$\bar x^j$。

2. 不同的首一不可约多项式互素，因此理想$(g_i^{e_i})$两两互素（@def:rcrt-coprime），其乘积为$(f)$。应用@thm:rcrt-crt。

3. 若$e_i \geq 2$，类$g_i$是$L[x]/(g_i^{e_i})$中的非零幂零元。若所有$e_i = 1$，则$L[x]/(g_i)$均为域（@prop:rquo-irreducible-maximal），域的乘积中不含非零幂零元。
:::

## 三个例子

::: example ex:tnsm-sqrt2 (两个$\mathbb{Q}(\sqrt 2)$)
设$K = L = \mathbb{Q}(\sqrt 2)$，其中$f = x^2 - 2 = (x - \sqrt 2)(x + \sqrt 2)$在$L$上。该定理给出
$$ \mathbb{Q}(\sqrt 2) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt 2) \cong \mathbb{Q}(\sqrt 2) \times \mathbb{Q}(\sqrt 2), \qquad a \otimes b \mapsto (ab, \ \sigma(a)b) , $$
其中 $\sigma(p + q\sqrt 2) = p - q\sqrt 2$。
:::

::: example ex:tnsm-cube-root (两个$\mathbb{Q}(\sqrt[3]{2})$)
设$\alpha = \sqrt[3]{2}$和$K = L = \mathbb{Q}(\alpha)$。在$L$上，
$$ x^3 - 2 = (x - \alpha)(x^2 + \alpha x + \alpha^2) . $$
二次因式在$L \subseteq \mathbb{R}$上不可约，因为它的根$\alpha\omega$和$\alpha\omega^2$不是实数（$\omega = e^{2\pi i/3}$）。所以
$$ \mathbb{Q}(\alpha) \otimes_{\mathbb{Q}} \mathbb{Q}(\alpha) \cong \mathbb{Q}(\alpha) \times \mathbb{Q}(\alpha)[x]/(x^2 + \alpha x + \alpha^2) . $$
第二个因式在$\mathbb{Q}$上次数为$6$，包含$x^3 - 2$的根$\alpha$和$\bar x$，因此它是分裂域$\mathbb{Q}(\alpha, \alpha\omega)$。
:::

::: example ex:tnsm-inseparable (与幂零元的张量积)
设$k = \mathbb{F}_p(t)$和$K = k(u)$满足$u^p = t$。在$K$上，弗罗贝尼乌斯映射（@prop:idom-frobenius-hom）给出
$$ x^p - t = x^p - u^p = (x - u)^p . $$
$x^p - t$在$k[x]$中的一个首一因式为$0 < j < p$次的$(x - u)^j$，其系数$-ju$的$x^{j-1}$属于$k$。由于$j \neq 0$在$\mathbb{F}_p$中，$u \in k$，因此对于多项式$a$和$b$有$t = (a/b)^p$。但$\deg(t\,b^p) = 1 + p\deg b$与$\deg a^p = p \deg a$不同。所以$x^p - t$在$k$上不可约，且$K = k[x]/(x^p - t)$的次数为$p$。

这里 $r = 1$ 和 $e_1 = p$，所以 $K \otimes_k K \cong K[x]/((x - u)^p)$。然后 $\varepsilon = u \otimes 1 - 1 \otimes u$ 转到 $x - u$ 的非零类，和
$$ \varepsilon^p = u^p \otimes 1 - 1 \otimes u^p = t \otimes 1 - 1 \otimes t = 0 , $$
因为$t \in k$穿过张量符号。所以$K \otimes_k K$不是场的乘积。@fig:tnsm-inseparable显示了$\varepsilon$的幂。
:::

::: figure fig:tnsm-inseparable {fig=a6-tnsm-inseparable width=0.9}
$\varepsilon = u \otimes 1 - 1 \otimes u$的幂在$K \otimes_k K$中对于$K = \mathbb{F}_p(t)(u)$、$u^p = t$和$p = 2, 3, 5$。每条箭头表示乘以$\varepsilon$。幂$1, \varepsilon, \dots, \varepsilon^{p-1}$是$K \otimes_k K \cong K[x]/((x - u)^p)$关于$K$的一组基，下一步达到$0$。
:::

## 计算因数

对于数域，一个关于$\mathbb{Q}$的因式分解已足够。设$C(f)$和$C(g)$分别为$f$和$g$（@def:rcf-companion）的伴随矩阵，其特征多项式为$f$和$g$（@thm:rcf-cyclic-companion）。

::: lemma lem:tnsm-kronecker-sum (一个生成元为 $K \otimes L$) {lean="none: the proof needs the root formula for a resultant and a choice that makes a polynomial squarefree, a long argument that is not in Lean yet"}
设$f, g \in \mathbb{Q}[x]$为首一且不可约的多项式，次数为$m$和$n$，具有复根$\alpha_1, \dots, \alpha_m$和$\beta_1, \dots, \beta_n$。设$K = \mathbb{Q}[x]/(f)$、$L = \mathbb{Q}[y]/(g)$和$s \in \mathbb{Q}$。设$h$为$C(f) \otimes I_n + s\, I_m \otimes C(g)$的特征多项式：
$$ h(t) = \det\bigl(tI_{mn} - C(f) \otimes I_n - s\, I_m \otimes C(g)\bigr) = \prod_{i=1}^m \prod_{j=1}^n (t - \alpha_i - s\beta_j) . $$ {#eq:tnsm-kronecker-sum}
若$h$无重根，则$\mathbb{Q}[t]/(h) \cong K \otimes_{\mathbb{Q}} L$由$t \mapsto \tau = \bar x \otimes 1 + s(1 \otimes \bar y)$得出。这适用于除有限多个$s$之外的所有情况。
:::

::: proof
矩阵是有理的，所以 $h \in \mathbb{Q}[t]$。由 @prop:tp-kronecker-eigen应用于 $C(f)$ 和 $s\,C(g)$，其特征值（含重数）为 $\gamma_{ij} = \alpha_i + s\beta_j$，如 @eq:tnsm-kronecker-sum所示。

让维度为 $mn$ 的 $\theta : \mathbb{Q}[t] \to A = K \otimes_{\mathbb{Q}} L$ 将 $t$ 映射到 $\tau$。由于 $\dim A$ 是有限的，$\ker \theta = (p_0)$ 是一个首一多项式 $p_0$。@thm:tnsm-algebra 的第3部分将 $K$ 上在 $\alpha_i$ 处的取值和 $L$ 上在 $\beta_j$ 处的取值合并为 $\chi_{ij} : A \to \mathbb{C}$，伴随 $\chi_{ij}(\tau) = \gamma_{ij}$。因此，$p_0(\gamma_{ij}) = \chi_{ij}(p_0(\tau)) = 0$ 对应于 $h$ 的 $mn$ 个互异的根，且 $h$ 整除 $p_0$。但 $\mathbb{Q}[t]/(p_0)$ 蕴含于 $A$，因此 $\deg p_0 \leq mn$。于是 $p_0 = h$，且 $\theta$ 映射到 $A$。

过$\mathbb{Q}$的不可约多项式有互异的根，因为它们与自身的导数互素。所以$\gamma_{ij} = \gamma_{kl}$与$(i, j) \neq (k, l)$意味着$j \neq l$和$s = (\alpha_k - \alpha_i)/(\beta_j - \beta_l)$。这排除了有限多个$s$。
:::

所以$K \otimes_{\mathbb{Q}} L \cong \prod_i \mathbb{Q}[t]/(h_i)$对于$h$的首一不可约因式$h_i$成立。（@thm:rcrt-crt）当$f, g \in \mathbb{Z}[x]$且$s \in \mathbb{Z}$时，$h \in \mathbb{Z}[t]$。根据高斯引理（@thm:pring-gauss-lemma）的@prop:pring-irreducible-over-fraction-field形式，其在$\mathbb{Q}[t]$中的首一因式具有整数系数。因此，我们可以从近似根找出每个$h_i$并精确检验。

::: algorithm alg:tnsm-fields (张量积数域的因子) {lean="none: the proof that the method is correct rests on the tensor product of fields and the generator lemma of this chapter, which are not in Lean yet"}
首一不可约多项式$f, g \in \mathbb{Z}[x]$的次数为$m$和$n$。输出：多项式$h$的首一不可约因式分解$h_1, \dots, h_r$，具有$\mathbb{Q}[x]/(f) \otimes_{\mathbb{Q}} \mathbb{Q}[y]/(g) \cong \prod_i \mathbb{Q}[t]/(h_i)$。

1. 对于$s = 1, 2, 3, \dots$
2. | 计算 $h$，$C(f) \otimes I_n + s\, I_m \otimes C(g)$ 的特征多项式精确值
3. | 当$\gcd(h, h') = 1$时停止
4. 计算$mn$的复数根的近似值$h$
5. 对于$d = 1, 2, \dots, mn$，以及对于每组尚未使用的$d$个根组成的集合$S$
6. | 把$\prod_{\gamma \in S}(t - \gamma)$的系数舍入到整数，得到$q$
7. | 若$q$能整除$h$且商为$\mathbb{Z}[t]$，则输出$q$，将$S$中的根标记为已使用，并将$h$替换为$h/q$
8. 停止当 $h = 1$
:::

每个$q$都是不可约的，因为任何真因式都会来自一个更小的集合，且在之前已被找到。错误的$q$在第7步无法满足精确除法，因此永远不会被输出。函数`FieldFactors(f, g []int64)`在`examples/A6/tensor`中遵循这些步骤：它用`examples/A2/tensor`的克罗内克积构建第2步的矩阵，并精确计算其特征多项式。

```go file=examples/A6/tensor/tensor.go region=norm
X, Y := companion(f), companion(g)
A := a2.Kron(X, identity(len(g)-1))
B := a2.Kron(identity(len(f)-1), Y)
n := len(A)
m := make([][]*big.Rat, n)
for i := range m {
    m[i] = make([]*big.Rat, n)
    for j := range m[i] {
        m[i][j] = new(big.Rat).SetInt64(int64(A[i][j]) + s*int64(B[i][j]))
    }
}
return charPoly(m)
```

::: example ex:tnsm-field-factors (两个例子中的算法)
对于$f = g = x^2 - 2$，$s = 1$给出$h = t^2(t^2 - 8)$，有重根$0$。移位$s = 2$得到
$$ h = t^4 - 20t^2 + 36 = (t^2 - 2)(t^2 - 18) , $$
两个次数为$2$的域，如@ex:tnsm-sqrt2所示。

对于$f = g = x^3 - 2$，$s = 1$再次失败，因为$\alpha_i + \alpha_j = \alpha_j + \alpha_i$。拥有$s = 2$，
$$ h = t^9 - 54t^6 + 108t^3 - 5832 = (t^3 - 54)(t^6 + 108) . $$
@fig:tnsm-fields显示了根：$t^3 - 54$给出$\mathbb{Q}(\alpha)$，$t^6 + 108$给出@ex:tnsm-cube-root中次数为$6$的域。
:::

::: figure fig:tnsm-fields {fig=a6-tnsm-fields width=0.9}
(a)$\alpha_1 = \sqrt[3]{2}$、$\alpha_2$和$\alpha_3$是$x^3 - 2$的三个根。(b)$\alpha_i + 2\alpha_j$是$h$的九个根，其中$s = 2$。外圈的三个数$3\alpha_i$是$t^3 - 54$的根，即因子$\mathbb{Q}(\sqrt[3]{2})$的根。内圈带$i \neq j$的六个数是$t^6 + 108$的根，即次数为$6$的因子的根。
:::

::: check chk:tnsm-fields
1. 用@thm:tnsm-fields来描述$\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{R}$。
2. 为什么$\mathbb{Q}(\sqrt 2) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt 3)$除了$0$和$1$之外没有幂等元？
3. 设$f = g$的次数为$m \geq 2$。为什么平移$s = -1$从来不能得到根互异的$h$？
:::
