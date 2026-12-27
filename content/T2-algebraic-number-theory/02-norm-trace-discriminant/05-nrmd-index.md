---
title: 顺序与指数
---

像$\mathbb{Z}[\sqrt[3]{10}]$这样的环是$\mathcal{O}_K$的良好近似：它具有有限基且能张成域。本节为这类环命名，并证明它们的判别式与$d_K$之间的关系。

## 顺序

::: definition def:nrmd-order (顺序)
设$K$是次数为$n$的数域。数域$K$的一个**序**$R$是$K$的一个子环，它作为阿贝尔群是有限生成的，并且包含$K$在$\mathbb{Q}$上的一组基。
:::

::: lean def:nrmd-order
:::

序$R$中的每个元素$b$都是$K$中的整数，因为$\mathbb{Z}[b] \subseteq R$，且$R$是有限生成群（A7，@thm:intx-integral-criteria）。所以$R \subseteq \mathcal{O}_K$。环$\mathcal{O}_K$本身就是一个序，并且包含所有其他序。因此，它也被称为$K$的**最大序**。如果$a$是$K$中的整数，且$K = \mathbb{Q}(a)$，那么$\mathbb{Z}[a]$是一个序，其基为$1, a, \dots, a^{n-1}$。

序$R$是$\mathcal{O}_K \cong \mathbb{Z}^n$的子群，其中包含$n$个线性无关的元素。所以它是秩为$n$的自由群，并且群的指数$[\mathcal{O}_K : R]$是有限的（A4，@cor:snf-quotient-of-stacked）。

::: definition def:nrmd-index (整数的指数)
设$a$是$K$中的整数，且$K = \mathbb{Q}(a)$。$a$的*指数*是群$\mathbb{Z}[a]$在群$\mathcal{O}_K$中的指数$[\mathcal{O}_K : \mathbb{Z}[a]]$。换句话说，这个数是**K 中整数的指数**。
:::

::: lean def:nrmd-index
:::

指数为$1$当且仅当$1, a, \dots, a^{n-1}$构成一组整基。

::: example ex:nrmd-quadratic-orders (二次域中的序)
设$K$为二次域，其判别式为$\mathcal{O}_K = \mathbb{Z} + \mathbb{Z}\omega$。对每个$m \ge 1$，群$R_m = \mathbb{Z} + \mathbb{Z}m\omega$都是指数为$m$的序。不存在其他这样的序。设$R$为指数是$m$的序。它包含$1$，所以$R/\mathbb{Z}$是$\mathcal{O}_K/\mathbb{Z}$中指数为$m$的子群。最后这个群是无限循环群，生成元为$\omega$，所以$R/\mathbb{Z}$由$m\omega$生成。

由A7，@prop:intx-discriminant，$R_m$的判别式为$m^2 d_K$。在$\mathbb{Q}(i)$中，指数为3的序是$\mathbb{Z}[3i]$，其判别式为$9 \cdot (-4) = -36$。在@fig:nrmd-index中，$\mathbb{Z}[3i]$的三个陪集填满格$\mathbb{Z}[i]$。
:::

::: figure fig:nrmd-index {fig=t2-nrmd-index width=0.6}
$\mathbb{Z}[i]$中指数为3的序$\mathbb{Z}[3i]$（实心点）及其另外两个陪集，即$i$的陪集（空心点）和$2i$的陪集（方块）。$1, 3i$的框面积是$1, i$的框面积的三倍。
:::

## 指数定理

对于二次域，该因子是指数的平方。下一个定理表明，对每个域和每个满秩格（无论是不是环），这一点都成立。

::: theorem thm:nrmd-index (判别式与指数)
设$K$为数域，$w_1, \dots, w_n$为由$K$中整数构成的$K$的基。设$\Lambda$为$\mathcal{O}_K$的子群$\mathbb{Z}w_1 + \dots + \mathbb{Z}w_n$。则指数$[\mathcal{O}_K : \Lambda]$有限，且
$$ \operatorname{disc}(w_1, \dots, w_n) = [\mathcal{O}_K : \Lambda]^2 \, d_K . $$ {#eq:nrmd-index}
特别地，若$K = \mathbb{Q}(a)$，其中$a \in \mathcal{O}_K$，则$\operatorname{disc}\mathbb{Z}[a] = [\mathcal{O}_K : \mathbb{Z}[a]]^2\, d_K$。
:::

::: proof
群$\mathcal{O}_K$是秩为$n$的自由群（@thm:nfld-integral-basis），且$\Lambda$是其子群。根据堆叠基的存在性（A4，@prop:snf-stacked），存在$\mathcal{O}_K$的基$v_1, \dots, v_n$和正整数$e_1, \dots, e_r$，使$e_1v_1, \dots, e_rv_r$是$\Lambda$的基。$w_i$在$\mathbb{Q}$上线性无关，因此$\Lambda$的秩为$n$，且$r = n$。

商群$\mathcal{O}_K/\Lambda$是群$\mathbb{Z}/e_i\mathbb{Z}$@cor:snf-quotient-of-stacked的直和（A4）。因此，指数是有限数$m = e_1 e_2 \cdots e_n$。

现在比较判别式。基$w_1, \dots, w_n$和$e_1v_1, \dots, e_nv_n$张成同一个群$\Lambda$，所以它们的判别式相同（@prop:nrmd-change）。从$v_i$到$e_iv_i$的变换是对角矩阵，行列式为$m$。因此
$$ \operatorname{disc}(w_1, \dots, w_n) = \operatorname{disc}(e_1v_1, \dots, e_nv_n) = m^2 \operatorname{disc}(v_1, \dots, v_n) = m^2 d_K , $$
由于$v_1, \dots, v_n$是整数基。最后一句取$w_i = a^{i-1}$即得。
:::

::: lean thm:nrmd-index
:::

::: corollary cor:nrmd-squarefree (无平方因子判别式)
设$w_1, \dots, w_n$为$K$的基，由$K$中的整数构成。若$\operatorname{disc}(w_1, \dots, w_n)$无平方因子，则$w_1, \dots, w_n$是整数基。更一般地，其格的指数的平方整除$\operatorname{disc}(w_1, \dots, w_n)$。
:::

::: proof
第二个结论是@eq:nrmd-index。若判别式无平方因子，它唯一的平方因子是$1$，所以指数是$1$。
:::

::: lean cor:nrmd-squarefree
:::

::: example ex:nrmd-squarefree (两个完备的环)
对$x^3 - x - 1$的根$a$，判别式$-23$无平方因子。因此$1, a, a^2$是$\mathbb{Q}(a)$的整数基，且$d_K = -23$。对$x^5 - x - 1$的根$a$，判别式为$2869 = 19 \cdot 151$。因此$\mathcal{O}_K = \mathbb{Z}[a]$，且$d_K = 2869$。没有检验任何整数。

该条件是充分的，但不是必要的。$\mathbb{Z}[i]$的判别式$-4$不是平方自由的，且$\mathbb{Z}[i]$是$\mathbb{Q}(i)$的整数环。
:::

定理限定了哪些因子可以缺失。对$\mathbb{Z}[\sqrt[3]{10}]$，有$2700 = 2^2 \cdot 3^3 \cdot 5^2$，所以指数整除$2 \cdot 3 \cdot 5 = 30$。整数$b$表明它是$3$的倍数。下一节排除素数$2$和$5$。

::: pitfall pit:nrmd-index-field (平方因子什么也证明不了)
整除$\operatorname{disc}\mathbb{Z}[a]$的平方只说明可能存在更大的环。$\mathbb{Z}[\sqrt[3]{2}]$的判别式是$-108 = -3 \cdot 6^2$，但指数是$1$。该因子可能来自$d_K$本身。
:::

::: check chk:nrmd-index
1. 求$2\sqrt 2$在$\mathbb{Q}(\sqrt 2)$中的指数，以及$\mathbb{Z}[2\sqrt 2]$的判别式。
2. 域$K$有整数$w_1, \dots, w_4$，满足$\operatorname{disc}(w_1, \dots, w_4) = 1125$，它们构成$K$的基。由@cor:nrmd-squarefree，$d_K$可以取哪些值？
3. $\{a + bi : a, b \in \mathbb{Z},\ b \text{ even}\}$是$\mathbb{Q}(i)$中的序吗？那么满足$a$为偶数的集合呢？
4. 设$a$是三次域$K$中的整数，且$K = \mathbb{Q}(a)$。$2a$的指数如何依赖于$a$的指数？
:::
