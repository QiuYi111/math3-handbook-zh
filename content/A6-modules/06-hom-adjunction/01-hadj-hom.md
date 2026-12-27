---
title: 模之间的同态
---

## 模之间的映射

对于左模 $R$-模 $M$ 和 $N$，$\operatorname{Hom}_R(M, N)$ 是同态集合 $M \to N$（@def:modh-homomorphism）。在 $(f + g)(m) = f(m) + g(m)$ 下，它构成一个阿贝尔群。在交换环上，它也是一个 $R$-模，具有 $(rf)(m) = rf(m)$（@prop:modh-hom-module）。在非交换环上，$rf$ 不一定具有 $R$-线性性质，因为 $(rf)(sm) = rsf(m)$ 和 $s(rf)(m) = srf(m)$ 可能不同。@sec:hadj-adjunction 从双模结构中获得模结构。

模之间的映射作用在这些群上。同态$u: M' \to M$给出$u^*: \operatorname{Hom}_R(M, N) \to \operatorname{Hom}_R(M', N)$，即$h \mapsto hu$；$v: N \to N'$给出$v_*: \operatorname{Hom}_R(M, N) \to \operatorname{Hom}_R(M, N')$，即$h \mapsto vh$。两者都可加。规则$(uu')^* = u'^* u^*$、$(vv')_* = v_* v'_*$和$v_* u^* = u^* v_*$都来自结合律：例如，最后一条规则两边都把$h$送到$vhu$。

## 从循环模出发的映射

从$R/I$出发的同态由$1 + I$的像决定，且这个像必须被$I$消去。对左理想$I$和左$R$-模$N$，令
$$ N[I] = \{ n \in N : an = 0 \text{ for all } a \in I \} . $$

::: proposition prop:hadj-cyclic-hom (从循环模出发的映射)
1. 设$I$是$R$的左理想，$N$是左$R$-模。映射$\operatorname{Hom}_R(R/I, N) \to N[I]$$f \mapsto f(1 + I)$是阿贝尔群的同构。
2. 设$R$为主理想整环，设$a, b \in R$为非零元素，且$d = \gcd(a, b)$。则$\operatorname{Hom}_R(R/(a), R/(b)) \cong R/(d)$作为$R$-模同构。这些同态在$c \in R$处为$x + (a) \mapsto c\tfrac{b}{d}x + (b)$，而$c$与$c'$给出相同的映射当且仅当$c \equiv c' \pmod d$。
:::

::: proof
1. 设 $n = f(1 + I)$。对于 $a \in I$、$an = f(a + I) = f(0) = 0$，有 $n \in N[I]$。反之，对于 $n \in N[I]$，取 $f_n(r + I) = rn$。若 $r + I = r' + I$，则 $r - r' \in I$且 $(r - r')n = 0$，所以 $f_n$是良定义的，且是 $R$-线性的。由于 $f(r + I) = rf(1 + I)$，映射 $f \mapsto f(1 + I)$和 $n \mapsto f_n$互为逆映射。两者均为可加的。

2. 这里$R$是可交换的，因此$N[I]$是子模，部分1中的映射是$R$-线性的。设$N = R/(b)$和$I = (a)$。将$a = da'$和$b = db'$写成$a'$与$b'$互素的形式。对于$x \in R$，$b \mid ax$当且仅当$b' \mid a'x$，即当且仅当$b' \mid x$。所以$N[(a)]$是类$cb' + (b)$的集合。从$R$到$N[(a)]$的映射$c \mapsto cb' + (b)$的核是$\{c : db' \mid cb'\} = (d)$。由部分1可知，将$1 + (a)$映射到$cb' + (b)$的同态是$x + (a) \mapsto cb'x + (b)$。
:::

::: lean prop:hadj-cyclic-hom
:::

当$R = \mathbb{Z}$时，第2部分给出@prop:modh-hom-cyclic。当$\mathbb{Z}/4 \to \mathbb{Z}/6$时，得到$d = 2$和$b/d = 3$，所以这两个同态是$x \mapsto 0$和$x \mapsto 3x$。@fig:hadj-cyclic画的是第二个同态。当$R = k[x]$时，第2部分就是@sec:hadj-commuting的工具。

::: figure fig:hadj-cyclic {fig=a6-hadj-cyclic width=0.85}
同态$\mathbb{Z}/4 \to \mathbb{Z}/6$。(a) 两个钟表上的映射$x \mapsto 3x$：$0$和$2$都送到$0$，$1$和$3$都送到$3$。(b) $1$的像的候选：$\mathbb{Z}/6$中的元素$y$给出同态，当且仅当$4y = 0$，其中只有$y = 0$和$y = 3$符合。
:::

::: example ex:hadj-cyclic (整数上的同态群)
1. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Z}) = 0$，因为$\mathbb{Z}$中没有被$n$消去的非零元素。
2. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/n$。被$n$消去的$\mathbb{Q}/\mathbb{Z}$中的元素，是$0, \tfrac1n, \dots, \tfrac{n-1}{n}$的类。
3. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Z}) = 0$。设$f: \mathbb{Q} \to \mathbb{Z}$可加。对每个$n \geq 1$，$f(1) = nf(\tfrac1n)$，所以每个$n$都整除$f(1)$，并且$f(1) = 0$。于是$bf(\tfrac ab) = f(a) = af(1) = 0$，所以$f(\tfrac ab) = 0$。
4. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}, M) \cong M$ 对每个阿贝尔群 $M$ (@prop:modh-hom-from-r)。
:::

## 直和与积

从直和出发的映射是一组映射，每个映射对应一个分量。进入积的映射是一组坐标映射。设$\iota_i: M_i \to \bigoplus_i M_i$为包含映射，$\pi_j: \prod_j N_j \to N_j$为投影映射。

::: proposition prop:hadj-sums-products (Hom、直和与积)
设$(M_i)_{i \in I}$和$(N_j)_{j \in J}$为左$R$-模的族，设$M$和$N$为左$R$-模。

1. $\operatorname{Hom}_R\bigl(\bigoplus_i M_i, N\bigr) \cong \prod_i \operatorname{Hom}_R(M_i, N)$, $f \mapsto (f\iota_i)_i$.
2. $\operatorname{Hom}_R\bigl(M, \prod_j N_j\bigr) \cong \prod_j \operatorname{Hom}_R(M, N_j)$, $f \mapsto (\pi_j f)_j$.
3. 若$I$和$J$有限，则$\operatorname{Hom}_R\bigl(\bigoplus_i M_i, \bigoplus_j N_j\bigr)$是矩阵$[f_{ji}]$组成的群，其中$f_{ji} \in \operatorname{Hom}_R(M_i, N_j)$；复合就是矩阵乘法。
:::

::: proof
1. $\bigoplus_i M_i$的每一项都是有限和$\sum_i \iota_i(m_i)$，因此$f$在映射$f\iota_i$下保持不变。反之，对于映射$f_i: M_i \to N$，映射$f\bigl((m_i)_i\bigr) = \sum_i f_i(m_i)$是有限和，它是$R$-线性的，并且满足$f\iota_i = f_i$。该双射是可加的。

2. 映入积的映射$f$由它的坐标$\pi_j f$决定。反之，对映射$f_j: M \to N_j$，映射$m \mapsto (f_j(m))_j$是$R$-线性的，其坐标为$f_j$。

3. 对于有限的$J$，直和与积是同一个模。由第1和第2部分可知，$f$在映射$f_{ji} = \pi_j f \iota_i$下保持不变。对于$g$中的每一个$\bigoplus_j N_j$，规则$\sum_j \iota_j \pi_j = 1$给出$\pi_k g f \iota_i = \sum_j (\pi_k g \iota_j)(\pi_j f \iota_i)$。
:::

::: lean prop:hadj-sums-products
:::

第3部分需要$J$有限。对于无限的$J$，映射到$\bigoplus_j N_j$的映射可以有无穷多个非零坐标$\pi_j f$，因此$\operatorname{Hom}(M, \bigoplus_j N_j)$可能比$\bigoplus_j \operatorname{Hom}(M, N_j)$大。设$M = \bigoplus_{n \geq 1} \mathbb{Z}$和$J = \{1, 2, \dots\}$。$M$的恒等映射属于$\operatorname{Hom}(M, \bigoplus_j \mathbb{Z})$，但它的所有坐标都非零，因此不属于$\bigoplus_j \operatorname{Hom}(M, \mathbb{Z})$。同样，第1部分给出的是积而不是和：$\operatorname{Hom}_{\mathbb{Z}}\bigl(\bigoplus_{n \geq 1} \mathbb{Z}, \mathbb{Z}\bigr) \cong \prod_{n \geq 1} \mathbb{Z}$，它是不可数的。

## 有限阿贝尔群

设$A = \bigoplus_i \mathbb{Z}/a_i$和$B = \bigoplus_j \mathbb{Z}/b_j$。由@prop:hadj-sums-products和@prop:hadj-cyclic-hom，
$$ \operatorname{Hom}_{\mathbb{Z}}(A, B) \cong \bigoplus_{i, j} \mathbb{Z}/\gcd(a_i, b_j) . $$ {#eq:hadj-hom-groups}
这与@eq:tnsm-groups中$A \otimes B$的循环群列表相同。因此，有限阿贝尔群的$\operatorname{Hom}(A, B) \cong A \otimes B$由@alg:tnsm-groups的不变因子给出。同构依赖于$A$和$B$所选择的分解方式。

::: algorithm alg:hadj-hom-groups (有限阿贝尔群之间的同态) {lean="none: the proof needs the second part of the result on Hom between cyclic groups, which is not in Lean yet"}
输入：对应$A$的不变因子$a_1 \mid \dots \mid a_s$，生成元为$u_i$；对应$B$的不变因子$b_1 \mid \dots \mid b_t$，生成元为$w_j$。输出：$\operatorname{Hom}(A, B)$的不变因子，以及@eq:hadj-hom-groups每个循环直和项的生成元。

1. 每一对$(i, j)$：$g_{ij} \gets \gcd(a_i, b_j)$
2. $\varphi_{ij} \gets$映射，满足$u_i \mapsto (b_j/g_{ij})\, w_j$，且$u_k \mapsto 0$（$k \neq i$）
3. $d_1 \mid \dots \mid d_u \gets$$\bigoplus_{i, j} \mathbb{Z}/g_{ij}$的不变因子，方法是@alg:tnsm-groups的第2至第7步
4. 返回 $d_1, \dots, d_u$ 和映射 $\varphi_{ij}$

映射$\varphi_{ij}$的阶是$g_{ij}$，$\operatorname{Hom}(A, B)$的阶是$\prod_{i, j} g_{ij}$。
:::

对于$A = B = \mathbb{Z}/2 \oplus \mathbb{Z}/4$，其最大公因数为$2, 2, 2, 4$。因此环$\operatorname{End}(A)$有$32$个元素，作为群它是$(\mathbb{Z}/2)^3 \oplus \mathbb{Z}/4$。函数`HomGroups`在`examples/A6/hom`中遵循此算法，测试`TestHomGroups`验证这些数值。

::: check chk:hadj-hom
1. 求$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6, \mathbb{Z}/9)$并列出它的所有映射。
2. 求 $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/4 \oplus \mathbb{Z}, \mathbb{Q}/\mathbb{Z})$。
3. 证明 $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}/\mathbb{Z}, \mathbb{Z}) = 0$。
4. 求$\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/3 \oplus \mathbb{Z}/9)$的阶。
:::
