---
title: 低角说明了什么
---

在许多问题中，微分是未知的，但大多数地方都是$0$。此时，页的结构给出精确序列。本节包含三个这样的序列。其中两个来自精确序列。
$$ 0 \to E_\infty^{p,q} \to E_r^{p,q} \xrightarrow{\ d_r\ } E_r^{p+r,\,q-r+1} \to E_\infty^{p+r,\,q-r+1} \to 0 $$ {#eq:spsq-one-differential}
的正合序列$d_r$，前提是从第$r$页起，它两端没有其他非零微分。另一个则把它们与$H$的各层序列结合起来。

## 五个项

::: theorem thm:spsq-five-term (五项正合序列) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
设$E_2^{p,q} \Rightarrow H^{p+q}$位于第一象限。则序列
$$ 0 \to E_2^{1,0} \to H^1 \to E_2^{0,1} \xrightarrow{\ d_2\ } E_2^{2,0} \to H^2 $$ {#eq:spsq-five-term}
是精确的。除$d_2$外的其他态射是边态射。
:::

::: proof
由@prop:spsq-first-quadrant和$E_\infty^{1,0} = E_2^{1,0}$，位置$(0, 1)$和$(2, 0)$在第$3$页之后保持不变。微分$d_2\colon E_2^{0,1} \to E_2^{2,0}$是唯一与$(0, 1)$或$(2, 0)$相关、且可以非零的微分。没有微分从左侧到达$(0, 1)$，也没有微分离开$(2, 0)$。因此，@eq:spsq-one-differential对它成立。由@eq:spsq-first-quadrant-filtration可得正合列
$$ 0 \to E_\infty^{1,0} \to H^1 \to E_\infty^{0,1} \to 0 , $$
且$E_\infty^{2,0} \cong F^2H^2$是$H^2$的子对象。所以$H^1 \to E_2^{0,1}$的核是$E_2^{1,0}$，其像是$\ker d_2$。$E_2^{2,0} \to H^2$的核是$\operatorname{im} d_2$。
:::

这就是**五项正合列**。@fig:spsq-five-term显示了其左下部分。序列终止于$H^2$，因为$H^2$还有两层。@exr:spsq-seven-term又得到两项。

::: figure fig:spsq-five-term {fig=a10-spsq-five-term width=0.95}
第$2$页的左下角。总次数$1$有两个位置，$d_2$是与序列中各位置相关的唯一微分。
:::

## 两行

::: proposition prop:spsq-two-rows (两行) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
设$E_2^{p,q} \Rightarrow H^{p+q}$位于第一象限，且$s \geq 1$满足：对一切$q \notin \{0, s\}$，都有$E_2^{p,q} = 0$。则存在长正合列
$$ \cdots \to E_2^{n,0} \to H^n \to E_2^{n-s,s} \xrightarrow{\ d_{s+1}\ } E_2^{n+1,0} \to H^{n+1} \to \cdots . $$ {#eq:spsq-two-rows}
:::

::: proof
非零的$d_r$必须从第$s$行走到第$0$行，因此$s - r + 1 = 0$且$r = s + 1$。所以$E_{s+1} = E_2$且$E_{s+2} = E_\infty$，并且@eq:spsq-one-differential对$d_{s+1}\colon E_2^{n-s,s} \to E_2^{n+1,0}$成立。$H^n$的对角线上有两个位置$(n - s, s)$和$(n, 0)$。所以
$$ 0 \to E_\infty^{n,0} \to H^n \to E_\infty^{n-s,s} \to 0 $$
是正合列。将所有$n$的这些正合列接起来。$H^n \to E_2^{n-s,s}$的像是$E_\infty^{n-s,s} = \ker d_{s+1}$。$E_2^{n+1,0} \to H^{n+1}$的核就是$E_2^{n+1,0} \to E_\infty^{n+1,0}$的核，即$\operatorname{im} d_{s+1}$。$H^n \to E_2^{n-s,s}$的核是$E_\infty^{n,0}$，也就是$E_2^{n,0}$的像。
:::

@fig:spsq-two-rows展示了情况$s = 2$。

::: figure fig:spsq-two-rows {fig=a10-spsq-two-rows width=0.95}
这一页包含行$0$和$2$。只有$d_3$可以非零。彩色路径是长正合列的一部分：从$E_2^{3,0}$到$H^3$，再到$E_2^{1,2}$，再经$d_3$到$E_2^{4,0}$。
:::

::: example ex:spsq-two-rows (从页面的答案开始)
设$K$上第一象限的向量空间谱序列有两行相等，即$E_2^{p,0} \cong E_2^{p,2} \cong V^p$，其余各行均为$0$。其极限为$H^0 = K$，且对$n > 0$有$H^n = 0$。$V^p$是什么？

由@eq:spsq-two-rows结合$s = 2$，群$E_2^{n,0} = V^n$位于$E_2^{n-3,2} = V^{n-3}$与$H^n$之间。对于$n = 0$，该序列给出$V^0 \cong H^0 = K$。对于$n = 1$和$n = 2$，群$V^{n-3}$是$0$，因此$V^n$是$H^n = 0$的子空间。对于$n \geq 3$，项$H^{n-1}$和$H^n$是$0$，因此$d_3\colon V^{n-3} \to V^n$是同构。所以
$$ V^p \cong K \ \text{ for } \ p = 0, 3, 6, \dots , \qquad V^p = 0 \ \text{ for all other } p . $$
这样的谱序列存在。根据@prop:spsq-adapted证明的最后部分，一个$x \mapsto y$的直和与一个单元素组合可得它。
:::

所以，已知的极限（这里在所有正次数上都为$0$）决定了微分。

## 两列，一个计数

::: proposition prop:spsq-two-columns (两列) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
设$E_2^{p,q} \Rightarrow H^{p+q}$是谱序列，且对$p \notin \{0, 1\}$有$E_2^{p,q} = 0$。对一切$n$都有正合列
$$ 0 \to E_2^{1,n-1} \to H^n \to E_2^{0,n} \to 0 . $$ {#eq:spsq-two-columns}
:::

@exr:spsq-two-columns要求给出证明。第五章的上同调泛系数定理和Künneth定理就属于这种形式，第九章用这种方法求出它们。

若只有有限多个位置非零，且它们都是有限维向量空间，则
$$ \sum_{p,q} (-1)^{p+q} \dim E_r^{p,q} = \sum_n (-1)^n \dim H^n $$ {#eq:spsq-euler}
对每一页$r$（@exr:spsq-euler）都有该等式。因此，即使不知道任何微分，这一页也决定了极限的*欧拉示性数*。对于@sec:spsq-opening的复形，@eq:spsq-euler在每一页上给出$0$。

::: check chk:spsq-five-term
1. 在@eq:spsq-five-term中令$H^1 = H^2 = 0$。那么$E_2$会怎样？
2. 写出$s = 1$和$n = 0, 1$时的@eq:spsq-two-rows。把它与五项正合列比较。
3. 第一象限中第$2$页有$\dim E_2^{0,0} = \dim E_2^{2,1} = 1$和$\dim E_2^{0,2} = 2$，其余位置均为$0$。求所有可能情形下所有$H^n$的维数。
:::
