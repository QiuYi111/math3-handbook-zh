---
title: 张量-Hom 伴随
---

## 双线性映射作为映到映射的映射

设$\beta: V \times W \to U$是向量空间之间的双线性映射。对每个$w$，映射$\beta(-, w): V \to U$是线性的，而$w \mapsto \beta(-, w)$是线性映射$W \to \operatorname{Hom}(V, U)$。反之，线性映射$g: W \to \operatorname{Hom}(V, U)$给出双线性映射$(v, w) \mapsto g(w)(v)$。由@def:tp-tensor-product的泛性质，线性映射$V \otimes W \to U$正是线性映射$W \to \operatorname{Hom}(V, U)$。维数也相符：两者都是$(\dim V \dim W) \dim U$。

例如，$k^m \times k^n$上的双线性形式$\beta(x, y) = x^{\mathsf T} B y$给出从$k^n$到$(k^m)^*$的映射$y \mapsto (x \mapsto x^{\mathsf T} B y)$。在对偶基下，它的矩阵是$B$。

在$\mathbb{Z}$上也成立同样的规则，并保留第五章的全部挠部分。取$M = \mathbb{Z}/4$、$N = \mathbb{Z}/6$和$P = \mathbb{Q}/\mathbb{Z}$。由@prop:tnsm-cyclic-groups和@ex:hadj-cyclic，
$$ \operatorname{Hom}(\mathbb{Z}/4 \otimes \mathbb{Z}/6, \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2 , $$
并由@prop:hadj-cyclic-hom可知，
$$ \operatorname{Hom}(\mathbb{Z}/6, \operatorname{Hom}(\mathbb{Z}/4, \mathbb{Q}/\mathbb{Z})) \cong \operatorname{Hom}(\mathbb{Z}/6, \mathbb{Z}/4) \cong \mathbb{Z}/2 . $$
@fig:hadj-currying展示了非零元素如何对应。

::: figure fig:hadj-currying {fig=a6-hadj-currying width=0.9}
把双线性映射看作映到映射的映射。网格给出$\mathbb{Q}/\mathbb{Z}$中的$\beta(a, b) = ab/2$，其中$a \in \mathbb{Z}/4$对应行，$b \in \mathbb{Z}/6$对应列。每一列是一个同态$\mathbb{Z}/4 \to \mathbb{Q}/\mathbb{Z}$。偶数列是零映射，奇数列是映射$a \mapsto a/2$。所以$b \mapsto \beta(-, b)$是非零同态$\mathbb{Z}/6 \to \operatorname{Hom}(\mathbb{Z}/4, \mathbb{Q}/\mathbb{Z})$。
:::

## 伴随

对于非交换环，$\operatorname{Hom}$需要双模才能成为模。设$M$是$(S, R)$-双模（@def:lmod-bimodule）。那么对每个左$R$-模$N$，$M \otimes_R N$都是左$S$-模（@prop:tnsm-bimodule）。

::: theorem thm:hadj-adjunction (张量-Hom 伴随)
设$R$和$S$是环，$M$是$(S, R)$-双模，$N$是左$R$-模，$P$是左$S$-模。

1. $\operatorname{Hom}_S(M, P)$是左$R$-模，其作用是$(rg)(m) = g(mr)$。
2. 该映射
$$ \Phi: \operatorname{Hom}_S(M \otimes_R N, P) \to \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P)), \qquad \Phi(f)(n)(m) = f(m \otimes n) , $$
是阿贝尔群的同构。它的逆把$g$映到满足$m \otimes n \mapsto g(n)(m)$的映射。
3. 对于$u: N' \to N$和$v: P \to P'$，$\Phi\bigl(v f (1 \otimes u)\bigr) = v_* \Phi(f) u$。
:::

::: proof
1. 映射$rg$是$S$-线性的，因为$g(smr) = sg(mr)$。它对$r$和$g$都是加性的，并且$(r(r'g))(m) = (r'g)(mr) = g(mrr') = ((rr')g)(m)$。其余模的规则以同样的方式成立。

2. 设$f \in \operatorname{Hom}_S(M \otimes_R N, P)$。映射$\Phi(f)(n)$是$S$-线性的，因为$f$是$S$-线性的且$s(m \otimes n) = sm \otimes n$。映射$\Phi(f)$是$R$-线性的，因为
$$ \Phi(f)(rn)(m) = f(m \otimes rn) = f(mr \otimes n) = \Phi(f)(n)(mr) = \bigl(r\, \Phi(f)(n)\bigr)(m) . $$
反之，设$g \in \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P))$和$\beta(m, n) = g(n)(m)$。那么$\beta$对每个变量都是加性的，并且
$$ \beta(mr, n) = g(n)(mr) = (rg(n))(m) = g(rn)(m) = \beta(m, rn) . $$
所以$\beta$是平衡的（@def:tnsm-balanced-map），而@thm:tnsm-universal给出加性映射$\Psi(g)$，满足$\Psi(g)(m \otimes n) = g(n)(m)$。它是$S$-线性的，因为$\Psi(g)(sm \otimes n) = g(n)(sm) = s\, g(n)(m)$，且纯张量生成$M \otimes_R N$。现在由定义有$\Phi(\Psi(g)) = g$，且$\Psi(\Phi(f))$在纯张量上与$f$一致，所以它是$f$。最后，$\Phi$是加性的。

3. 两边都把$n' \in N'$映到映射$m \mapsto v\bigl(f(m \otimes u(n'))\bigr)$。
:::

::: lean thm:hadj-adjunction
:::

同构$\Phi$就是 **张量-Hom 伴随**。第3部分说明$\Phi$与$N$和$P$中的映射相容。@sec:hadj-functors用它来比较正合列。当$R$是交换环且$S = R$时，每个$R$-模$M$都是$(R, R)$-双模，带有$mr = rm$。于是该定理可表述为
$$ \operatorname{Hom}_R(M \otimes_R N, P) \cong \operatorname{Hom}_R(N, \operatorname{Hom}_R(M, P)) , $$
两边都是$R$-双线性映射$M \times N \to P$的集合。这里$\Phi$是$R$-模的同构。

::: example ex:hadj-cyclic-adjunction (循环群)
对于$m, n, k \geq 1$，该定理以及@prop:tnsm-cyclic-groups和@prop:hadj-cyclic-hom给出
$$ \operatorname{Hom}(\mathbb{Z}/m \otimes \mathbb{Z}/n, \mathbb{Z}/k) \cong \operatorname{Hom}(\mathbb{Z}/\gcd(m, n), \mathbb{Z}/k) \cong \mathbb{Z}/\gcd(m, n, k) , $$
$$ \operatorname{Hom}(\mathbb{Z}/n, \operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/k)) \cong \operatorname{Hom}(\mathbb{Z}/n, \mathbb{Z}/\gcd(m, k)) \cong \mathbb{Z}/\gcd(m, n, k) . $$
两个计算的结果一致，正如定理所说。测试`TestAdjunction`针对`examples/A6/hom`检查了所有$m, n, k \leq 12$的阶。
:::

伴随还能在不构造张量积的情况下求出从张量积出发的映射群。对每个阿贝尔群$N$，都有$\operatorname{Hom}(\mathbb{Q} \otimes N, \mathbb{Z}) \cong \operatorname{Hom}(N, \operatorname{Hom}(\mathbb{Q}, \mathbb{Z})) = 0$，因为$\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$（@ex:hadj-cyclic）。

::: check chk:hadj-adjunction
1. 利用@ex:hadj-cyclic-adjunction求$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6 \otimes \mathbb{Z}/10, \mathbb{Z}/4)$。
2. 设$\beta(x, y) = x_1 y_2 - x_2 y_1$定义在$\mathbb{Z}^2 \times \mathbb{Z}^2$上。求$\Phi(\beta): \mathbb{Z}^2 \to (\mathbb{Z}^2)^*$在基$e_1^*, e_2^*$下的矩阵。
3. 对于阿贝尔群$N$、$P$和$n \geq 1$，证明$\operatorname{Hom}(\mathbb{Z}/n \otimes N, P) \cong \operatorname{Hom}(N, P[n])$，其中$P[n] = \{y \in P : ny = 0\}$。
:::
