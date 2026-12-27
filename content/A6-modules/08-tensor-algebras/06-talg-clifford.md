---
title: 克利福德代数
---

## 等于一个二次型的平方

设$v^2$等于一个依赖于$v$的数@clifford1878。本节中，$V$是域$F$上维数为$n$的向量空间，配有一个二次型$q$（@def:form-quadratic-field），并记$B_q(u, v) = q(u + v) - q(u) - q(v)$。

::: definition def:talg-clifford-algebra (克利福德代数)
**【克利福德代数】**：设$(V, q)$为$J_q$是在$v \in V$中的元素$v \otimes v - q(v) \cdot 1$所生成的理想，则$\operatorname{Cl}(V, q) = T(V)/J_q$。于是$v^2 = q(v)$在$\operatorname{Cl}(V, q)$中。
:::

::: lean def:talg-clifford-algebra
:::

展开$(u + v)^2 = q(u + v)$，得到该法则。
$$ uv + vu = B_q(u, v) \qquad (u, v \in V) . $$ {#eq:talg-clifford-rule}
对于$q = 0$我们得到$\Lambda(V)$。对于$q \neq 0$，$J_q$的生成元不是齐次的，因此$\operatorname{Cl}(V, q)$没有按次数的分级。由@thm:talg-universal可知，满足$f(v)^2 = q(v) \cdot 1$的线性映射$f: V \to A$到$F$-代数恰好唯一地延拓为一个同态$\operatorname{Cl}(V, q) \to A$。对于$V = \mathbb{R}$和$q(x) = -x^2$，$J_q = (x^2 + 1)$在$T(\mathbb{R}) = \mathbb{R}[x]$中，所以$\operatorname{Cl}(\mathbb{R}, -x^2) \cong \mathbb{C}$（@ex:rquo-reals-mod-x2）。

## 四元数

::: proposition prop:talg-clifford-quaternions (作为克利福德代数的四元数)
在$\mathbb{R}^2$上设$q(x, y) = -x^2 - y^2$。映射$e_1 \mapsto i$、$e_2 \mapsto j$延拓为一个同构$\operatorname{Cl}(\mathbb{R}^2, q) \cong \mathbb{H}$，且$e_1 e_2 \mapsto k$。
:::

::: proof
这里$e_1^2 = e_2^2 = -1$且$B_q(e_1, e_2) = q(1, 1) + 2 = 0$，所以$e_2 e_1 = -e_1 e_2$。因此$1$、$e_1$、$e_2$、$e_1 e_2$张成，维数至多为$4$。

设 $f(a, b) = ai + bj \in \mathbb{H}$。由 @eq:rng-hamilton-rules，
$$ f(a, b)^2 = a^2 i^2 + ab(ij + ji) + b^2 j^2 = -a^2 - b^2 = q(a, b) . $$
所以$f$延拓为$\Phi: \operatorname{Cl}(\mathbb{R}^2, q) \to \mathbb{H}$，其中$\Phi(e_1 e_2) = k$。它满射到$\mathbb{H}$，且维数为$4$，因此是同构。
:::

::: lean prop:talg-clifford-quaternions
:::

@fig:talg-clifford比较这两个表格。左边的表格没有使用哈密顿规则：例如$(e_1 e_2)^2 = -e_1 e_1 e_2 e_2 = -1$。

::: figure fig:talg-clifford {fig=a6-talg-clifford width=0.95}
(a) $\operatorname{Cl}(\mathbb{R}^2, -x^2 - y^2)$中的乘积，行乘以列，其中$e_{12} = e_1 e_2$。(b) $\mathbb{H}$中的乘积。在$e_1 \mapsto i$、$e_2 \mapsto j$下它们一致。
:::

## 维数

设$e_1, \dots, e_n$为正交基，且当$i \neq j$时$B_q(e_i, e_j) = 0$，并令$a_i = q(e_i)$。对$S = \{s_1 < \dots < s_k\}$令$e_S = e_{s_1} \cdots e_{s_k}$。按@ex:talg-lambda-r3将$e_S e_T$排序；现在每个$e_i e_i$都变成$a_i$：
$$ e_S \, e_T = (-1)^{N(S, T)} \Big( \prod_{i \in S \cap T} a_i \Big) e_{S \triangle T} , $$ {#eq:talg-blade}
其中$S \triangle T$包含恰好属于$S$或$T$中的一个元素。

::: theorem thm:talg-clifford-dimension (克利福德代数的一组基)
设$e_1, \dots, e_n$是$(V, q)$的正交基。则对$\{1, \dots, n\}$的子集$S$，这$2^n$个乘积$e_S$构成$\operatorname{Cl}(V, q)$的一组基。若在$F$中$1 + 1 \neq 0$，每个$(V, q)$都有正交基，因此$\dim \operatorname{Cl}(V, q) = 2^{\dim V}$。
:::

::: proof
由@eq:talg-blade可知$e_S$张成。对于线性无关性，让代数作用于$\Lambda(V)$，以$e_S$为@thm:talg-exterior-basis的基。设$c_i$是$\Lambda(V)$上的线性映射，且
$$ c_i(e_S) = (-1)^{|\{s \in S : s < i\}|} \, b \, e_{S \triangle \{i\}} , \qquad b = a_i \text{ if } i \in S , \quad b = 1 \text{ if } i \notin S . $$
在$c_i^2$中，符号出现两次，而$a_i$出现一次，所以$c_i^2 = a_i$。对于$i < j$，$c_j$的符号在$c_i$先作用时计入$i$，而$c_i$的符号从不计入$j$，所以$c_i c_j = -c_j c_i$。因此$f(\sum_i x_i e_i) = \sum_i x_i c_i$具有
$$ f(v)^2 = \sum_i a_i x_i^2 + \sum_{i < j} x_i x_j (c_i c_j + c_j c_i) = q(v) . $$
所以$f$延拓为$\Phi: \operatorname{Cl}(V, q) \to \operatorname{End}(\Lambda(V))$。每个$c_{s_l}$作用于$e_{\{s_{l+1}, \dots, s_k\}}$时符号为$+1$，且不含$a_i$，所以$\Phi(e_S)(1) = e_S$。因此$\operatorname{Cl}(V, q)$中的关系$\sum_S \lambda_S e_S = 0$在$\Lambda(V)$中给出相同的关系，且每个$\lambda_S = 0$。若$1 + 1 \neq 0$，则@thm:form-orthogonal-basis给出正交基。
:::

::: lean thm:talg-clifford-dimension
:::

对于$\mathbb{R}^2$上的$q = x^2 + y^2$，有$e_1^2 = e_2^2 = 1$和$e_{12}^2 = -1$，以及$\operatorname{Cl}(\mathbb{R}^2, q) \cong M_2(\mathbb{R})$，其中$e_1 \mapsto \operatorname{diag}(1, -1)$和$e_2 \mapsto E_{12} + E_{21}$。

## 用并矢计算

乘积$e_S$称为并矢。

::: algorithm alg:talg-clifford (两个并矢的乘积) {lean="none: the proof needs the basis of products of generators of a Clifford algebra, which is not in Lean yet"}
输入：$a_1, \dots, a_n$以及$\{1, \dots, n\}$的两个子集$S$、$T$。输出：$\sum_i a_i x_i^2$的克利福德代数中的$c$，其中$e_S e_T = c\, e_{S \triangle T}$。

1. $c \gets 1$
2. 对每一个$i \in T$：
3. $\quad$若$S$中大于$i$的元素个数为奇数，则$c \gets -c$
4. $\quad$若 $i \in S$，则 $c \gets a_i c$
5. 返回 $c$ 和 $S \triangle T$
:::

第3步计算包含$i$的$N(S, T)$的对数，第4步对$S \cap T$求乘积。函数`BladeMul`在`examples/A6/algebras`中用位掩码存储集合，其测试检查@fig:talg-clifford和@exr:talg-clifford1878的全部$16$个单元。

```go file=examples/A6/algebras/algebras.go region=blade
c := int64(1)
for i := range q {
    if t>>uint(i)&1 == 0 {
        continue
    }
    if bits.OnesCount(s>>uint(i+1))%2 == 1 {
        c = -c // e_i moves left past an odd number of e_a with a > i
    }
    if s>>uint(i)&1 == 1 {
        c *= q[i] // e_i meets e_i, and e_i e_i = q_i
    }
}
return c, s ^ t
```

::: check chk:talg-clifford
1. 在$\operatorname{Cl}(\mathbb{R}^3, -x^2 - y^2 - z^2)$中，用@eq:talg-blade计算$e_{12} e_{23}$和$e_{123}^2$。
2. 在$\operatorname{Cl}(\mathbb{R}^2, x^2 + y^2)$中，证明$(1 + e_1)^2 = 2(1 + e_1)$。$1 + e_1$是单位吗？
3. 设$q(x, y) = xy$在$F^2$上。求$e_1^2$、$e_2^2$和$e_1 e_2 + e_2 e_1$在$\operatorname{Cl}(F^2, q)$中的值。
:::
