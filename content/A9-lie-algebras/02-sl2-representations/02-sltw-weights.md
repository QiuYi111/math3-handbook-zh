---
title: 权重与原始向量
---

## h 的特征值

设$V$是$\mathfrak{sl}_2$上的模。如同第一章所述，我们用$xv$表示$x \in \mathfrak{sl}_2$作用于$v \in V$。那么像$ef$这样的表达式意味着复合算子$v \mapsto e(fv)$，而$f^k$表示将$f$应用$k$次。

::: definition def:sltw-weight (一个模关于$\mathfrak{sl}_2$的权重)
设$V$是$\mathfrak{sl}_2$上的模，且设$\lambda \in \mathbb{C}$。定义
$$ V_\lambda = \{ v \in V : hv = \lambda v \} . $$
若$V_\lambda \ne 0$，则$\lambda$是$V$的[权重]{.idx}，而$V_\lambda$是其权重空间。
:::

::: lean def:sltw-weight
:::

一个权重是$h$的特征值，一个权重空间是相应的特征子空间。我们使用“权重”这个词，因为第六章将$h$替换为一个由可交换元素构成的子代数，而在该情形中，权重是该子代数上的线性函数。

::: proposition prop:sltw-raise-lower (升降操作)
设$V$是$\mathfrak{sl}_2$和$\lambda \in \mathbb{C}$上的模。则$eV_\lambda \subseteq V_{\lambda + 2}$和$fV_\lambda \subseteq V_{\lambda - 2}$。
:::

::: proof
设 $hv = \lambda v$。由模法则 $h(ev) - e(hv) = [h, e]v = 2ev$，得 $h(ev) = \lambda ev + 2ev = (\lambda + 2)ev$。同样地 $h(fv) = f(hv) + [h, f]v = (\lambda - 2)fv$。
:::

::: lean prop:sltw-raise-lower
:::

仅使用括号，因此该命题对任意维度的模、在任意域上均成立。向量$ev$可能为$0$。该命题并未说明$\lambda + 2$是权重。

## 向量 that e kills

::: definition def:sltw-primitive (原始向量)
$\mathfrak{sl}_2$上模$V$中权为$\lambda$的**本原向量**是指非零的$v \in V$，满足$hv = \lambda v$且$ev = 0$。
:::

::: lean def:sltw-primitive
:::

在次数为$m$的多项式模块中，单项式$x^m$是权重为$m$的原始向量。许多书籍称最高权重向量或极大向量。

::: proposition prop:sltw-primitive-exists (存在原始向量)
每一个有限维的非零模$V$关于$\mathfrak{sl}_2(\mathbb{C})$都包含一个原始向量。
:::

::: proof
由于$\mathbb{C}$是代数闭域，$h$有一个特征向量$v$，其对应的特征值为$hv = \lambda v$。由@prop:sltw-raise-lower可知，向量$v, ev, e^2v, \dots$位于$V_\lambda, V_{\lambda+2}, V_{\lambda+4}, \dots$中。数值$\lambda + 2j$互不相同。对应不同特征值的特征向量线性无关，因此向量$e^jv$中至多有$\dim V$个不是$0$的。设$j$是满足$e^jv \ne 0$的最大下标，则$e^jv$是权为$\lambda + 2j$的原始向量。
:::

::: lean prop:sltw-primitive-exists
:::

::: example ex:sltw-primitive-adjoint (两个模中的原始向量)
在$\mathfrak{sl}_2$的伴随模中，权重为$2, 0, -2$，对应的权重向量为$e, h, f$。由于$[e, e] = 0$，$[e, h] = -2e$和$[e, f] = h$，$\operatorname{ad} e$的核是$\mathbb{C}e$。因此，$e$是唯一的本原向量（至数量因子），其权重为$2$。

在$\mathbb{C}^2 \otimes \mathbb{C}^2$中，对每个因子的基写成$x, y$的形式，如@eq:sltw-on-xy所示。作用$e(v \otimes w) = ev \otimes w + v \otimes ew$产生$e(x \otimes x) = 0$和$e(x \otimes y - y \otimes x) = x \otimes x - x \otimes x = 0$。因此$x \otimes x$是权重为$2$的本原形式，$x \otimes y - y \otimes x$是权重为$1 - 1 = 0$的本原形式。
:::

## 将 e 移到 f 之外

::: lemma lem:sltw-commutation (交换法则) {lean="none: this library has only the action on a primitive vector, not the rules for the operators"}
在$\mathfrak{sl}_2$上模$V$的线性算子代数中，对每个整数$k \ge 1$，
$$ [h, f^k] = -2k f^k, \qquad [e, f^k] = k f^{k-1}(h - k + 1) . $$ {#eq:sltw-commutation}
:::

::: proof
两者都使用运算符的恒等式$[a, bc] = [a, b]c + b[a, c]$以及对$k$的归纳。对于$k = 1$，它们是$[h, f] = -2f$和$[e, f] = h$。

假设它们成立对于$k$。对于第一点，$[h, f^{k+1}] = [h, f^k]f + f^k[h, f] = -2kf^{k+1} - 2f^{k+1} = -2(k+1)f^{k+1}$。对于第二点，
$$ [e, f^{k+1}] = [e, f^k]f + f^k[e, f] = kf^{k-1}(h - k + 1)f + f^kh . $$
由于$hf = fh - 2f = f(h - 2)$，第一项是$kf^k(h - 2 - k + 1) = kf^k(h - k - 1)$。和是$f^k(kh - k(k + 1) + h) = (k + 1)f^k(h - k)$，这是$k + 1$的法则。
:::

该证明无需使用除法，因此该引理在任意域上成立。在权重为$\lambda$的原始向量$v$上，项$f^kev$为$0$，第二条规则变为
$$ e f^k v = k(\lambda - k + 1) f^{k-1} v . $$ {#eq:sltw-ef-primitive}
在$\mathbb{C}$上，系数$k(\lambda - k + 1)$是$0$，对某些$k \ge 1$成立，当且仅当$\lambda = k - 1$，这是一个至少为$0$的整数。

做题时，先取$v = x^3$和$k = 2$，再取$f^2v = 6xy^2$和$e(6xy^2) = 12x^2y$。该公式得出$2(3 - 1)f(x^3) = 4 \cdot 3x^2y = 12x^2y$。

::: check chk:sltw-weights
1. 设$v$的权重为$5$。若这些向量不是$0$，则$f^3v$和$e^2fv$的权重是多少？
2. $x^2y$是原始向量吗？$x^3 + x^2$是吗？
3. 计算$ef^4v$，其中$v$为原始向量，权重为$3$。
:::
