---
title: 模
---

本章中，$R$是一个交换环，且$1$。大多数定义对非交换环也适用，只是需要注意$R$从哪一侧作用。本章末尾的注记说明在哪里需要这种注意。

## 定义

::: definition def:modh-module (模（Module）)
设$R$为交换环。环$R$上的**模**，或称$R$-模，是一个阿贝尔群$(M, +)$，带有一个乘法运算$R \times M \to M$，记作$(r, m) \mapsto rm$，使得对所有$r, s \in R$和$m, n \in M$都有：

1. $r(m + n) = rm + rn$;
2. $(r + s)m = rm + sm$;
3. $(rs)m = r(sm)$;
4. $1m = m$.
:::

::: lean def:modh-module
:::

这些是关于向量空间的公理，其中域被替换为环。$R$中的元素称为*标量*。符号法则由公理推导得出，与向量空间的情况相同。

::: proposition prop:modh-signs (符号法则)
在$R$-模$M$中，对所有$r \in R$和$m \in M$：$0m = 0$，$r0 = 0$，$(-r)m = -(rm)$和$(-1)m = -m$。
:::

::: proof
由公理2，$0m = (0 + 0)m = 0m + 0m$；两边加上$-(0m)$，得$0m = 0$。同理，由公理1得$r0 = r0 + r0$，所以$r0 = 0$。然后由$rm + (-r)m = (r + (-r))m = 0m = 0$得$(-r)m = -(rm)$。取$r = 1$，再用公理4得$(-1)m = -m$。
:::

::: lean prop:modh-signs
:::

## 例

::: example ex:modh-examples (处处可见的模)
1. 一个域$F$上的向量空间是一个$F$-模，而一个$F$-模是向量空间。这两个定义是相同的。
2. 环$R$是一个$R$-模，标量乘法就是$R$的乘法。同样，$R^n$（即所有列向量$(r_1, \dots, r_n)$组成的集合）也是，加法和标量乘法都按分量进行。
3. $R$的理想$I$是一个$R$-模：它对加法封闭，并且对$r \in R$中的任何$a \in I$都有$ra \in I$。商环$R/I$是一个$R$-模，其中$r(a + I) = ra + I$。
4. 如果$\varphi: R \to S$是环同态，则每个$S$-模$M$都是$R$-模，其中$rm = \varphi(r) m$。因此，一个$S$-模也是$S$的任一子环上的模；$R/I$上的模也是$R$上的模。
5. 从集合$X$到$R$的所有函数组成的集合是一个$R$-模，其中$(f + g)(x) = f(x) + g(x)$，$(rf)(x) = r f(x)$。
:::

第二类例子来自阿贝尔群。设$A$是加法记作$+$的阿贝尔群。对整数$n$和$a \in A$，当$n > 0$时令$na = a + \dots + a$（共$n$项），并令$0a = 0$；当$n < 0$时，令$na = -((-n)a)$。这些就是A3中$a^n$用加法记号写成的形式。

::: proposition prop:modh-abelian-z (阿贝尔群是整数环上的模。)
每个阿贝尔群$A$都是$\mathbb{Z}$-模，其中的乘法是上面定义的$na$。而且这是使$A$成为$\mathbb{Z}$-模的唯一乘法$\mathbb{Z} \times A \to A$。
:::

::: proof
四个公理就是倍数的运算法则：$n(a + b) = na + nb$因为$A$是阿贝尔群；以及$(n + k)a = na + ka$、$(nk)a = n(ka)$和$1a = a$。关于唯一性，假设$(n, a) \mapsto n * a$是另一种这样的乘法。公理4和公理2给出$1 * a = a$和$(n + 1) * a = n * a + a$，所以由归纳法，对所有$n \geq 0$有$n * a = na$。由@prop:modh-signs得$(-n) * a = -(n * a) = -(na)$，所以对所有$n$有$n * a = na$。
:::

::: lean prop:modh-abelian-z
:::

所以，$\mathbb{Z}$上的模不过是阿贝尔群。本章关于模证明的一切结论对阿贝尔群都成立；A3第9章正是第8章中$R = \mathbb{Z}$的情形。

第三类例子来自 A2 第7章。设$T$是域$F$上向量空间$V$上的线性算子。对多项式$f \in F[x]$，规定$f \cdot v = f(T) v$。这样就把$V$看作$F[x]$-模，记作$V_T$（@def:rcf-module-of-operator）。模的公理成立，因为$(fg)(T) = f(T) g(T)$和$(f + g)(T) = f(T) + g(T)$。常数作为标量作用，$x$的作用相当于$T$。

::: example ex:modh-rotation (旋转作为模)
设$T$是$\mathbb{R}^2$绕$T(a, b) = (-b, a)$旋转直角所得的旋转。在$V_T$中，变量$x$通过$x \cdot v = Tv$作用，因此对任意$v$都有$x^2 \cdot v = T^2 v = -v$和$(x^2 + 1) \cdot v = 0$。例如$(x + 2) \cdot (1, 0) = T(1, 0) + 2(1, 0) = (2, 1)$。@fig:modh-operator绘制了$x$在若干向量上的作用。
:::

::: figure fig:modh-operator {fig=a4-modh-operator width=0.6}
平面作为模块 $V_T$ 对 $\mathbb{R}[x]$，关于直角旋转 $T$。每条箭头从向量 $v$ 指向 $x \cdot v = Tv$。四步使每个向量恢复原状，而 $x^2 + 1$ 将每个向量映射到 $0$。
:::

模$V_T$比向量空间$V$有更多的结构。向量空间$V$的子空间只有在$T$把它映射到自身时，才是模$V_T$的子模，正如下一节将说明的。旋转不固定任何过$0$的直线，所以$V_T$只有两个子模：$0$和$V$。

## 同态

::: definition def:modh-homomorphism (模同态)
设$M$和$N$是$R$-模。**模同态**$\varphi: M \to N$，或称$R$-线性映射，是一个满足以下条件的映射：
$$ \varphi(m + m') = \varphi(m) + \varphi(m') \quad\text{and}\quad \varphi(rm) = r \varphi(m) $$
对所有$m, m' \in M$和$r \in R$。若同态是双射，则称它为*同构*；$M \cong N$表示存在一个同构。
:::

::: lean def:modh-homomorphism
:::

一个同构的逆是一个同态，其证明与线性映射的情形相同。同态的复合仍是同态。

::: example ex:modh-homomorphisms (三个家族中的同态)
1. 在域$F$上，同态就是 A1 中的线性映射。
2. 在$\mathbb{Z}$上，同态就是阿贝尔群的同态。每个群同态$\varphi$都满足$\varphi(na) = n\varphi(a)$，因为$\varphi$保持和与负元。所以第二个条件自动成立。
3. 在$F[x]$上，同态$L: V_T \to W_S$是满足$L(x \cdot v) = x \cdot L(v)$的线性映射，即$LT = SL$。于是对任意多项式$f$，都有$L f(T) = f(S) L$。因此，存在可逆线性映射$L$使得$V_T \cong W_S$，当且仅当$S = LTL^{-1}$。对于方阵，这就是说：$V_A \cong V_B$当且仅当$A$与$B$相似。
4. 对于$r \in R$，映射$m \mapsto rm$是同态$M \to M$。这里我们需要$R$可交换：$r(sm) = (rs)m = (sr)m = s(rm)$。
:::

例3是A2第7章的由来。把算子按相似分类，就是把$F[x]$-模$V_T$按同构分类。第10章用第9章的理论来做这件事。

::: check chk:modh-modules
1. $\mathbb{Z}$能看作$\mathbb{Q}$上的模吗，以$\mathbb{Q}$的乘法为标量乘法？$\mathbb{Q}$能看作$\mathbb{Z}$上的模吗？
2. 在$\mathbb{Z}/6$中作为$\mathbb{Z}$-模，计算$4 \cdot 5$和$(-2) \cdot 3$。
3. 设 $T(a, b) = (b, 0)$ 在 $\mathbb{R}^2$ 上。在 $V_T$ 中，计算 $(x^2 + 3x + 1) \cdot (1, 2)$。
4. 这个映射$\mathbb{Z} \to \mathbb{Z}$、$n \mapsto n + 1$是同态吗？$n \mapsto 3n$呢？
:::
