---
title: M. 里斯的定理
---

对于$f \in L^2$，变换$\frac12 (f + iHf)^{\wedge}$在$(0, \infty)$上等于$\hat f$，在$(-\infty, 0)$上等于$0$。所以$F = f + iHf$只有正频率。平方$F^2$也只有正频率，因为乘积的变换是卷积。在这类函数上，$H$就是乘以$-i$。对实数$f$，我们比较$H(F^2) = -iF^2$的实部和虚部，得到关于$(Hf)^2$的一个恒等式。

## 平方的恒等式

::: lemma lem:hht-square (希尔伯特变换的平方) {lean="none: Mathlib has no Hilbert transform"}
设 $f \in L^2(\mathbb{R}) \cap L^\infty(\mathbb{R})$。则 $f \, Hf \in L^2(\mathbb{R})$，所以 $H(f \, Hf)$有定义，且
$$ (Hf)^2 = f^2 + 2 H(f \, Hf) \qquad \text{almost everywhere.} $$ {#eq:hht-square}
特别地，$(Hf)^2 \in L^2(\mathbb{R})$，且$Hf \in L^4(\mathbb{R})$。
:::

@exr:hht-square要求用符号来证明，这一证明也适用于复的$f$。乘积$f \, Hf$属于$L^2$，因为$f$有界且$Hf \in L^2$。@fig:hht-square展示了三角形对应的三个函数。

对于$f = \frac{1}{1 + x^2}$，我们有$(Hf)^2 - f^2 = \frac{x^2 - 1}{(1 + x^2)^2}$。所以该引理给出新的一对：变换的$\frac{x}{(1 + x^2)^2}$是$\frac{x^2 - 1}{2 (1 + x^2)^2}$。

::: figure fig:hht-square {fig=n13-hht-square width=0.95}
左图：三角形$f(x) = \max(0, 1 - |x|)$和它的变换$Hf$。右图：$f \, Hf$及其变换$H(f \, Hf)$。图中的点是$\frac12 ((Hf)^2 - f^2)$的值，由左图计算得到。这些点落在$H(f \, Hf)$的曲线上。
:::

这个恒等式把$L^p$上的界转化为$L^{2p}$上的界。假设$\lVert Hg \rVert_p \le c \lVert g \rVert_p$。$(Hf)^2$在$L^p$中的范数是$\lVert Hf \rVert_{2p}^2$，并且由霍尔德不等式有$\lVert f \, Hf \rVert_p \le \lVert f \rVert_{2p} \lVert Hf \rVert_{2p}$。因此，取$X = \lVert Hf \rVert_{2p} / \lVert f \rVert_{2p}$时
$$ X^2 \le 1 + 2cX , \qquad \text{that is,} \qquad X \le c + \sqrt{c^2 + 1} . $$ {#eq:hht-doubling}
我们从$p = 2$开始，此时$c = 1 = \cot \frac\pi4$。若$c = \cot \gamma$，其中$0 < \gamma < \frac\pi2$，则$c + \sqrt{c^2 + 1} = \frac{\cos\gamma + 1}{\sin\gamma} = \cot \frac\gamma2$。所以每一步都把角度减半。

## 界

::: theorem thm:hht-riesz (M. 里斯) {lean="none: new; Mathlib has no bound for the Hilbert transform on Lp"}
设 $1 < p < \infty$。存在常数 $C$，使得对所有$f \in L^2(\mathbb{R}) \cap L^p(\mathbb{R})$都有$\lVert Hf \rVert_p \le C \lVert f \rVert_p$。设$N_p$为满足此条件的最小常数。

1. 对$p = 2, 4, 8, \dots$，$N_p \le \cot \frac{\pi}{2p}$成立；$N_{p'} = N_p$；并且对所有$p$，$N_p \le \frac4\pi \max(p, p')$成立。
2. $H$从$L^2 \cap L^p$到$L^p(\mathbb{R})$上有界算子的延拓是唯一的。我们仍把它记作$H$。其范数是$N_p$；对两个不同的指数，其延拓在同时属于两空间的函数上一致。
3. $H^2 = -I$在$L^p(\mathbb{R})$上成立，且对$f \in L^p(\mathbb{R})$和$g \in L^{p'}(\mathbb{R})$，@eq:hht-transpose成立。
:::

这就是**M. 里斯定理**。

::: proof
*第一步：$2$的幂。* 设 $c_p = \cot \frac{\pi}{2p}$。我们用归纳法证明：对$p = 2, 4, 8, \dots$，对所有$f \in L^2 \cap L^\infty$，$\lVert Hf \rVert_p \le c_p \lVert f \rVert_p$成立。当$p = 2$时，该式成立，且$c_2 = 1$。假设它对$p$成立，设$f \in L^2 \cap L^\infty$，其中$f \ne 0$。则$f \in L^p$，所以$Hf \in L^p$。函数$f \, Hf$属于$L^2$，也属于$L^p$。为了对它应用这个界，需要函数有界，所以令$h_k = f \, Hf \, 1_{\{|Hf| \le k\}}$。则$h_k \to f \, Hf$在$L^2$中，也在$L^p$中，并且$H h_k \to H(f \, Hf)$在$L^2$中。存在一个子列几乎处处收敛，由法图引理得到$\lVert H(f \, Hf) \rVert_p \le c_p \lVert f \, Hf \rVert_p < \infty$。由@eq:hht-square可知$(Hf)^2$属于$L^p$，所以$\lVert Hf \rVert_{2p}$有限。因此@eq:hht-doubling成立，其中$c = c_p$，并且$X \le \cot \frac{\pi}{4p} = c_{2p}$。

*第二步：$p \ge 2$。* 设$2^k \le p \le 2^{k+1}$，其中$k \ge 1$。第一步给出了$S(\mathbb{R})$上两端的界。由@thm:hip-riesz-thorin和@rem:hip-extension，该界在$S(\mathbb{R})$上对$p$成立，常数至多为两者中较大的，即$c_{2^{k+1}}$。由于在$(0, \frac\pi2)$上有$\cot t \le \frac1t$，所以$c_{2^{k+1}} \le \frac{2}{\pi} 2^{k+1} \le \frac4\pi p$。对于$f \in L^2 \cap L^p$，存在$s_n \in S(\mathbb{R})$，它们在$L^2$和$L^p$中都收敛到$f$。于是$H s_n \to Hf$在$L^2$中成立，对子列应用法图引理就得到$f$的界。如果$p$是$2$的幂，就不需要插值。第一步给出了$S(\mathbb{R})$上的界，常数为$c_p$，同样的极限过程给出它对$f$成立。所以$N_p \le c_p$。

*第三步：$1 < p < 2$。* 设$f \in L^2 \cap L^p$和$g \in S(\mathbb{R})$。由@eq:hht-transpose及霍尔德不等式
$$ \Big| \int (Hf) \, g \, dx \Big| = \Big| \int f \, (Hg) \, dx \Big| \le N_{p'} \lVert f \rVert_p \lVert g \rVert_{p'} , $$
所以由@lem:hip-converse得$\lVert Hf \rVert_p \le N_{p'} \lVert f \rVert_p$。因此$N_p \le N_{p'}$，且@exr:hht-dual-norm给出等号。

*第四步：延拓。* $L^2 \cap L^p$在$L^p$中稠密，且$L^p$完备，所以由@thm:cmpl-extension得到延拓。若$f \in L^p \cap L^r$，则第二步中的函数$s_n$在两种范数下都收敛到$f$。所以$H s_n$的一个子列几乎处处收敛到两个延拓，二者一致。$H^2 f = -f$的两边在$L^p$上连续，并在稠密子空间$S(\mathbb{R})$上相等，因为对$s \in S(\mathbb{R})$有$Hs \in L^2 \cap L^p$。@exr:hht-transpose是最后一个结论。
:::

::: example ex:hht-constants (常数)
对于$p = 2, 4, 8, 16$，界$\cot \frac{\pi}{2p}$的值分别为$1$、$2.4142$、$5.0273$和$10.1532$。第二个值是$1 + \sqrt2$。这些界按$\frac2\pi p$的速度增长。所以当$p \to \infty$时它们不再有界，这与块区域一致。函数$f = \frac{1}{1 + x^2}$远小于这个界：$\int f^4 = \frac{5\pi}{16}$且$\int (Hf)^4 = \frac{\pi}{16}$，所以$\lVert Hf \rVert_4 = 5^{-1/4} \lVert f \rVert_4 = 0.6687 \, \lVert f \rVert_4$。
:::

::: remark rem:hht-best-constant (最佳常数)
皮科里德斯证明了$N_p = \cot \frac{\pi}{2p}$对所有$p \ge 2$和$N_p = \tan \frac{\pi}{2p}$成立，且$1 < p \le 2$成立@pichorides1972。我们在此不给出完整证明。@exr:hht-best-constants表明不存在更小的常数。因此，第1部分中关于$p = 2, 4, 8, \dots$的界就是精确范数。@fig:hht-constants表明，对于$\frac1p$，$N_p$成立。
:::

::: figure fig:hht-constants {fig=n13-hht-constants width=0.75}
$H$在$L^p$上相对于$\frac1p$的范数。$p = 2, 4, 8$的点来自平方恒等式，$p = \frac43, \frac87$的点来自对偶性。该曲线是皮科里德斯的最佳常数。它关于$\frac1p = \frac12$对称，并在两端趋近于$\infty$。
:::

当$p$很大时，估计$\frac{4}{\pi} p$的大小给出了在$p = \infty$处的陈述。

::: corollary cor:hht-exponential (指数可积性) {lean="none: Mathlib has no Hilbert transform"}
设$f$有界，且$0$在有限测度的集合$E$外成立。若$0 \le c \lVert f \rVert_\infty < \frac{\pi}{4e}$，则$e^{c |Hf|}$在每个有界集合上可积。
:::

::: proof
设 $a = \lVert f \rVert_\infty$，设 $B$ 为有界集合。对于 $k \ge 2$，$\int |Hf|^k \, dx \le \big( \frac{4k}{\pi} \big)^k a^k |E|$。我们展开指数函数，并使用 $k^k \le e^k k!$：
$$ \int_B e^{c|Hf|} \, dx \le |B| + c \int_B |Hf| \, dx + |E| \sum_{k \ge 2} \Big( \frac{4e \, c a}{\pi} \Big)^k . $$
第二项是有限的，因为$Hf \in L^2$，级数收敛。
:::

对于靠近 $1$ 的块 $e^{\pi |H1_{[0,1]}|} = \frac{|x|}{|x - 1|}$，它是不可积的。因此，并不能对所有 $c$ 做出这样的陈述。@sec:hht-stein-weiss 表明，对于指示函数，每个 $c < \pi$ 都是被允许的。

::: check chk:hht-riesz
1. $p = 4$处的界是$1 + \sqrt 2$。在$p = \frac43$和$p = 8$处我们得到怎样的界？
2. 为什么@eq:hht-doubling必须先知道$\lVert Hf \rVert_{2p}$是有限的？
3. 设 $f \in L^p(\mathbb{R})$ 与 $1 < p < \infty$。证明 $\lVert f \rVert_p \le N_p \lVert Hf \rVert_p$。
:::
