---
title: 标量扩张
---

## 一个较大环上的模

要读取整数矩阵模$p$的结果，或在$\mathbb{C}$上读取实矩阵，我们给各元素应用环映射$R \to S$。张量积对每个模都这样做。

设$\varphi : R \to S$是交换环的同态。则$S$通过$r \cdot s = \varphi(r)s$成为$R$-模。对$R$-模$M$和$s' \in S$，双线性映射$(s, m) \mapsto s's \otimes m$在$S \otimes_R M$上诱导出加性映射$t \mapsto s't$（@thm:tnsm-universal）。模公理在纯张量上成立，而纯张量生成$S \otimes_R M$（@sec:tnsm-construction），所以公理处处成立。

::: definition def:tnsm-extension-of-scalars (标量扩张)
设$\varphi : R \to S$是交换环的同态，设$M$是$R$-模。带映射$s'(s \otimes m) = s's \otimes m$的$S$-模$S \otimes_R M$，称为$M$沿$\varphi$的**标量扩张**。它也称为$M$到$S$的**基变换**。对于$R$-线性映射$f : M \to N$，$f$的基变换是映射
$$ \mathrm{id}_S \otimes f : S \otimes_R M \to S \otimes_R N, \qquad s \otimes m \mapsto s \otimes f(m) . $$
:::

::: lean def:tnsm-extension-of-scalars
:::

映射$\mathrm{id}_S \otimes f$是$S$-线性的，因为它把$s's \otimes m$映到$s's \otimes f(m)$。映射$m \mapsto 1 \otimes m$不一定是一一的：对于有限阿贝尔群$M$，@prop:tnsm-q-torsion给出$\mathbb{Q} \otimes_{\mathbb{Z}} M = 0$。

## 自由模与矩阵

由@thm:tnsm-free可知，基变换将自由模映射为相同秩的自由模：
$$ S \otimes_R R^n \cong S^n, \qquad s \otimes (r_1, \dots, r_n) \mapsto (s\varphi(r_1), \dots, s\varphi(r_n)) . $$ {#eq:tnsm-base-change-free}
这个$S$-线性映射将$1 \otimes e_j$映射到$e_j$，因此$1 \otimes e_j$在$S$上构成一组基。

设$f : R^n \to R^m$的矩阵为$A = [a_{ij}]$。则
$$ (\mathrm{id}_S \otimes f)(1 \otimes e_j) = 1 \otimes \sum_i a_{ij} e_i = \sum_i \varphi(a_{ij}) (1 \otimes e_i) . $$
所以$f$的基变换的矩阵是$\varphi(A) = [\varphi(a_{ij})]$：基变换就是把$\varphi$作用于每个元素。由于$\varphi$是环同态，有$\varphi(AB) = \varphi(A)\varphi(B)$和$\det \varphi(A) = \varphi(\det A)$。

::: example ex:tnsm-base-change-matrix (模 p 的整数矩阵)
设$A = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix}$是$\mathbb{Z}$上的。它的史密斯标准形为$\operatorname{diag}(1, 5)$，所以其余核是$\mathbb{Z}^2/A\mathbb{Z}^2 \cong \mathbb{Z}/5$。由于$\det A = 5$，$A$到$\mathbb{Q}$的基变换，或到$\mathbb{F}_p$且$p \neq 5$的基变换，是可逆的。在$\mathbb{F}_5$上，核由$(1, 3)$张成，因为$2 + 3$和$1 + 9$模$5$都是$0$。

基变换保持余核（@thm:tnsm-right-exact）：由@prop:tnsm-cyclic-groups可知，$\varphi(A)$的余核是$\mathbb{F}_p \otimes \mathbb{Z}/5 \cong \mathbb{Z}/\gcd(p, 5)$。当$p = 5$时这是$\mathbb{F}_5$，否则是$0$。基变换不保持核：$A$在$\mathbb{Z}$上是一一的，但在$\mathbb{F}_5$上不是。
:::

## 复化

在域上，@def:tnsm-tensor-product与向量空间的张量积一致（@thm:tp-universal，@thm:tnsm-universal）。因此，A2 的复化$V_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} V$（@def:tp-complexification）是沿$\mathbb{R} \to \mathbb{C}$的基变换，适用@prop:tp-complex-basis的矩阵规则。例如，旋转$J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$没有实特征值，但在$\mathbb{C}$上，它有特征向量$(1, -i)$对应$i$，以及特征向量$(1, i)$对应$-i$。

## 模 p 的高斯整数

高斯整数$\mathbb{Z}[i]$构成自由$\mathbb{Z}$-模，基为$1, i$。由@thm:tnsm-quotient得
$$ \mathbb{Z}[i] \otimes_{\mathbb{Z}} \mathbb{Z}/p \cong \mathbb{Z}[i]/p\mathbb{Z}[i] . $$
由@eq:tnsm-base-change-free得，对每个素数$p$都是$\mathbb{F}_p^2$。作为环，它依赖于$p$。由于$\mathbb{Z}[i] \cong \mathbb{Z}[x]/(x^2 + 1)$（@ex:rquo-integer-adjoin），@ex:rquo-two-steps的论证给出
$$ \mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1) . $$
所以这个环取决于$x^2 + 1$在$\mathbb{F}_p$中如何分解，如@fig:tnsm-scalars所示。

::: example ex:tnsm-gaussian-mod-p (三个环在同一向量空间上)
1. 对于$p = 2$，$x^2 + 1 = (x + 1)^2$。所以$1 + i \neq 0$是一个幂零元素：$(1 + i)^2 = 2i = 0$（@ex:rquo-f2-not-field）。
2. 对于$p = 3$，$x^2 + 1$在$\mathbb{F}_3$中无根，因此$\mathbb{Z}[i]/(3) \cong \mathbb{F}_9$是域（@ex:rquo-f9）。
3. 对于$p = 5$，$x^2 + 1 = (x - 2)(x + 2)$。根据中国剩余定理（@thm:rcrt-crt），
$$ \mathbb{Z}[i]/(5) \cong \mathbb{F}_5 \times \mathbb{F}_5, \qquad a + bi \mapsto (a + 2b, \ a - 2b) , $$
其中$i$映到$-1$的平方根$2$和$-2$。幂等元$e = 3 + 4i$和$1 - e = 3 + i$分别映到$(1, 0)$和$(0, 1)$。
:::

::: figure fig:tnsm-scalars {fig=a6-tnsm-scalars width=0.9}
当$p = 2, 3, 5$时，$\mathbb{Z}[i]/(p)$的元素$a + bi$，$a$为横向，$b$为纵向；点$0$是空心的，单位是黑色的。（a）幂零元素$1 + i$。（b）八个非零元素都是单位，因为$\mathbb{Z}[i]/(3)$是域。（c）不是单位的非零元素在直线$a + 2b = 0$和$a - 2b = 0$上，即$1 - e$和$e$的倍数；其余$16 = 4 \cdot 4$个点是$\mathbb{F}_5 \times \mathbb{F}_5$的单位。
:::

@sec:tnsm-algebras解释了这个乘积，且@sec:tnsm-fields用一个域$L$替代了$\mathbb{F}_p$。

::: check chk:tnsm-scalars
1. 将$\mathbb{Z}$-模$\mathbb{Z}/6 \oplus \mathbb{Z}$变换到$\mathbb{Q}$和$\mathbb{F}_3$。
2. 对于哪些素数$p$，$\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$到$\mathbb{F}_p$的基变换是可逆的？
3. 在$\mathbb{Z}[i]/(5)$中，求$2 + i$和$2 - i$在$\mathbb{F}_5 \times \mathbb{F}_5$中的像，并解释它们的乘积为何是$0$。
:::
