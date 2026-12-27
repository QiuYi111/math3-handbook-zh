---
title: 对偶模
---

## 一个模的对偶

本节中$R$是交换环。A2研究了向量空间$V^* = \operatorname{Hom}(V, F)$的对偶空间（@def:dual-space）。同样的定义在任意交换环上也成立，但对偶可能失去模的许多信息。

::: definition def:hadj-dual-module (对偶模)
设$M$是交换环$R$上的一个模。模$M$的**对偶模**是$M^* = \operatorname{Hom}_R(M, R)$。对于一个同态$f: M \to N$，其对偶映射是$f^*: N^* \to M^*$，$\varphi \mapsto \varphi f$。
:::

::: lean def:hadj-dual-module
:::

在域上，$M^*$是对偶空间，$f^*$是A2中的对偶映射（@def:dual-map）。

::: example ex:hadj-duals (对偶模)
1. $(R^n)^* \cong R^n$。与@def:dual-basis一样，满足$e_i^*(e_j) = \delta_{ij}$的形式$e_i^*$构成$(R^n)^*$的一组基，因为一个形式由它在$e_1, \dots, e_n$上的取值唯一确定（@prop:hadj-sums-products）。
2. $(\mathbb{Z}/n)^* = \operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Z}) = 0$（@ex:hadj-cyclic）。更一般地，设$R$是整环，$M$是挠模。对$m \in M$，存在$a \neq 0$使$am = 0$，所以$a\varphi(m) = 0$且$\varphi(m) = 0$。因此$M^* = 0$。
3. 在$\mathbb{Z}$上$\mathbb{Q}^* = 0$（@ex:hadj-cyclic），尽管$\mathbb{Q}$无挠。
4. 对有限生成阿贝尔群$A \cong \mathbb{Z}^r \oplus T$，若$T$有限，则$A^* \cong (\mathbb{Z}^r)^* \oplus T^* \cong \mathbb{Z}^r$。
5. 在$R = \mathbb{Z}/6$上，模$\mathbb{Z}/2$被$2$零化，但$(\mathbb{Z}/2)^* \cong \{0, 3\} \cong \mathbb{Z}/2$（@prop:hadj-cyclic-hom）。第2项要求$R$是整环。
:::

## 双重对偶

每个$m \in M$通过$m$处的求值给出$M^*$上的一个形式。求值映射是
$$ \mathrm{ev}_M: M \to M^{**}, \qquad \mathrm{ev}_M(m)(\varphi) = \varphi(m) , $$
如同@def:dual-evaluation-map。对有限维向量空间，它是同构（@thm:dual-double-dual）。在$\mathbb{Z}$上，它会丢掉挠部分。

::: proposition prop:hadj-double-dual (模的双对偶)
1. $\mathrm{ev}_M$是$R$-线性的，对于每个同态$f: M \to N$，都有$f^{**}\, \mathrm{ev}_M = \mathrm{ev}_N\, f$。
2. 如果$M$是有限生成且投射的，则$\mathrm{ev}_M$是同构。
3. 对于一个有限生成的阿贝尔群$A$，$\mathrm{ev}_A$是满射，其核是$A$的挠子群。
:::

::: proof
1. $\mathrm{ev}_M(rm)(\varphi) = \varphi(rm) = r\varphi(m)$. 对于 $\psi \in N^*$，
$$ f^{**}(\mathrm{ev}_M(m))(\psi) = \mathrm{ev}_M(m)(\psi f) = \psi(f(m)) = \mathrm{ev}_N(f(m))(\psi) . $$

2. 对于$M = R^n$，$\mathrm{ev}(e_i)(e_j^*) = \delta_{ij}$，所以$\mathrm{ev}$把基$e_i$映到$e_j^*$的对偶基，且它是同构。现在设$M$有限生成且投射，并设$F = M \oplus Q \cong R^n$（@thm:proj-equivalent）。由第1部分关于包含和投影的结论，$\mathrm{ev}_F$在$F^{**} \cong M^{**} \oplus Q^{**}$（@prop:hadj-sums-products）下是$\mathrm{ev}_M \oplus \mathrm{ev}_Q$。映射$u \oplus v$是双射，当且仅当$u$和$v$都是双射。因此$\mathrm{ev}_M$是同构。

3. 写成$A = \mathbb{Z}^r \oplus T$，其中$T$有限（@cor:snf-abelian-groups）。如第2部分所述，$\mathrm{ev}_A = \mathrm{ev}_{\mathbb{Z}^r} \oplus \mathrm{ev}_T$。第一个映射是同构，且$T^{**} = 0$，由于$T^* = 0$。因此$\mathrm{ev}_A$是满射，其核为$T$。
:::

::: lean prop:hadj-double-dual
:::

@fig:hadj-double-dual说明了$A = \mathbb{Z} \oplus \mathbb{Z}/2$的第3部分。第1部分的规则说明$\mathrm{ev}$与选择无关。有限阿贝尔群$A$与其对偶群$\operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$同构，但仅通过生成元的选择实现（@exr:hadj-pontryagin）。

::: figure fig:hadj-double-dual {fig=a6-hadj-double-dual width=0.85}
映射$\mathrm{ev}: A \to A^{**}$对应于$A = \mathbb{Z} \oplus \mathbb{Z}/2$。元素$(k, t)$满足$-2 \leq k \leq 2$，分列两行，即$t = 0$和$t = 1$。这里$A^* \cong \mathbb{Z}$由形式$(k, t) \mapsto k$张成，并且$A^{**} \cong \mathbb{Z}$。该映射把$(k, 0)$和$(k, 1)$都映到同一点$k$，所以其核是挠元素$\{(0, 0), (0, 1)\}$。
:::

## 把映射看作张量

A2 把有限维空间之间的每个线性映射$V \to W$写成$V^* \otimes W$中的张量（@thm:tp-hom）。对模也有同样的映射，当$M$有限生成且投射时，它是同构。

::: theorem thm:hadj-dual-tensor (从投射模出发的映射是张量)
设$M$和$N$是交换环$R$上的模。恰有一个$R$-线性映射
$$ \theta: M^* \otimes_R N \to \operatorname{Hom}_R(M, N), \qquad \theta(\varphi \otimes n)(m) = \varphi(m)\, n . $$
如果$M$是有限生成且投射的，则$\theta$是同构。
:::

::: proof
映射$(\varphi, n) \mapsto (m \mapsto \varphi(m)n)$是$R$-双线性的，因此由@thm:tnsm-universal可知$\theta$存在且唯一；又由@prop:tnsm-commutative可知它是$R$-线性的。对于$u: M' \to M$，$\theta_{M'}(u^*\varphi \otimes n)$和$\theta_M(\varphi \otimes n)u$都把$m'$映到$\varphi(u(m'))n$。

对于$M = R$，利用$\varphi \mapsto \varphi(1)$给出的$R^* \cong R$，$R \otimes N \cong N$（@prop:tnsm-unit），以及$h \mapsto h(1)$给出的$\operatorname{Hom}(R, N) \cong N$（@prop:modh-hom-from-r）。$\varphi \otimes n$和$\theta(\varphi \otimes n)$都映到$\varphi(1)n$，所以$\theta_R$是同构。

对于$M = M_1 \oplus M_2$，两边都分解为两个直和项（@prop:hadj-sums-products和@prop:tnsm-direct-sums）。把$u$的规则用于包含和投影，得到$\theta_M = \theta_{M_1} \oplus \theta_{M_2}$。所以对$M = R^n$有$\theta$是同构。对于$M \oplus Q \cong R^n$，$\theta_{R^n} = \theta_M \oplus \theta_Q$是同构，所以$\theta_M$也是同构。
:::

::: lean thm:hadj-dual-tensor
:::

$M$的条件是必需的。对于$\mathbb{Z}$上的$M = N = \mathbb{Z}/2$，$M^* = 0$，所以$M^* \otimes N = 0$，但$\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$。对于无限维向量空间，$\theta$的像是有限秩映射的集合（@exr:hadj-finite-rank）。对于$M = N = R^n$，$\theta(e_j^* \otimes e_i)$是矩阵单位$E_{ij}$，映射$\varphi \otimes m \mapsto \varphi(m)$把$E_{ij}$映到$\delta_{ij}$。所以它是迹，如@prop:tp-trace-contraction所示。

::: check chk:hadj-dual
1. 求该群中$(\mathbb{Z}^2 \oplus \mathbb{Z}/5)^*$的秩，以及$\mathrm{ev}$的核。
2. 把形式$\varphi(x, y) = 2x + 3y$在$\mathbb{Z}^2$上按对偶基$e_1^*, e_2^*$写出。
3. 在$R = \mathbb{Z}/4$上求$(\mathbb{Z}/2)^*$。
4. 把矩阵$\begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}$写成纯张量$t \in (\mathbb{Z}^2)^* \otimes \mathbb{Z}^2$的$\theta(t)$。
:::
