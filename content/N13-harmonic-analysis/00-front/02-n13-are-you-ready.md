---
title: 你准备好了吗？
---

本测试检验本书要用到的两项内容：一是 N8《傅里叶分析》中的技能，二是 N3、N6 和 N7 中与本书直接相关部分的技能。共有15道题。请用铅笔作答，不要用电脑。大多数人需要约60分钟。答案在书末@sec:n13-answers处，每道题的答案都注明了讲授该技能的章节。

如果你答对12题或更多，就从第1章开始。如果某道题答错了，先读该题答案所注明的章节，再到本书需要用到该内容的那一章去学。第1、2、3、5题从第1章开始就要用到，第4、6、7题从第2章开始就要用到。第3章要用到第8、10、12、14题，第4章要用到第13题，第5章要用到第11题。第7章要用到第9题，第10章要用到第15题。

## 测度与$L^p$空间

1. 设$a > 0$和$f(x) = |x|^{-a}$是$\mathbb{R}^3$。对于哪些$p \ge 1$，$f$属于单位球的$L^p$，对于哪些又属于单位球补集的$L^p$？求满足：对所有$t > 0$都有$f > t$的集合的测度。
2. 设$f$在$\mathbb{R}$上可测，且满足$0 \le f \le 1$。再设对每个$t > 0$，使得$f > t$的点所组成的集合测度至多为$A/t$。证明$\int f^2 \, dx \le 2A$。
3. 设$f \in L^1(\mathbb{R}^n)$且$\alpha > 0$。设$B_1, \ldots, B_N$是一些球，使得每个球上$|f|$的平均值都大于$\alpha$。证明这些球的并集的测度至多为$\frac{3^n}{\alpha}\int |f| \, dx$。为什么不能把所有球的测度直接相加？
4. 设$1 < p < \infty$和$g \in L^p(\mathbb{R})$，且设$h(x) = \int_{x-1}^x g(y) \, dy$。证明对每个$x$有$|h(x)| \le \lVert g \rVert_{L^p}$，且有$\lVert h \rVert_{L^p} \le \lVert g \rVert_{L^p}$。
5. 设$f \in L^1(\mathbb{R})$且$A_k f(x) = k\int_x^{x + 1/k} f(y) \, dy$。对几乎每个$x$，$A_k f(x)$的极限是什么？$A_k f$在$L^1(\mathbb{R})$中收敛吗？说明理由。

## 泛函分析

6. 设$1 < p < \infty$。设$g$是$\mathbb{R}^n$上的函数，在每个球上可积。再设对每个支集包含在某个球内的有界可测函数$f$，都有$\left|\int fg \, dx\right| \le A\lVert f \rVert_{L^p}$。由此能得出关于$g$的什么结论？哪个定理说明$L^p$上的每个有界线性泛函都来自这样的函数？
7. 一个线性映射$T$定义在具有紧支集的连续函数上，并且对这些函数满足$\lVert Tf \rVert_{L^2} \le 3\lVert f \rVert_{L^2}$。证明$T$可以唯一地连续延拓到$L^2(\mathbb{R}^n)$。如果$Tf_k \to Tf$在$L^2$中收敛，那么是否对几乎每个$x$，$Tf_k(x)$都收敛？
8. 设$S_1, S_2, \ldots$是 Banach 空间$X$上的有界线性算子。如果对每个$f \in X$，$S_N f$都收敛，你能得到关于范数$\lVert S_N \rVert$的什么结论？现在设这些范数至多为$C$，并且对稠密集中的每个$f$，都有$S_N f \to f$。证明对每个$f \in X$，都有$S_N f \to f$。
9. 设$f_k$是一个序列，在$L^p(0, 1)$中满足$\lVert f_k \rVert \le 1$。如果$1 < p < \infty$，你能对它的子列说什么？用$f_k = k\,1_{(0, 1/k)}$说明当$p = 1$时结论不成立。

## 傅里叶分析

10. 使用变换 $\hat{f}(\xi) = \int f(x)\,e^{-2\pi i x\xi} \, dx$。求 $\hat{f}$，其中 $f$ 是 $[-\frac{1}{2}, \frac{1}{2}]$ 的指示函数。求 $\int |\hat{f}|^2 \, d\xi$，无需积分。为何 $\hat{f}$ 不可积？
11. 设$f$是$\mathbb{R}^n$上的 Schwartz 函数，并设$g(x) = f(2^j x)$。用$\hat{f}$表示$\hat{g}$。如果当$|\xi| > 1$时$\hat{f}(\xi) = 0$，那么$\hat{g}$可能在哪里不为零？$\lVert g \rVert_{L^p}/\lVert f \rVert_{L^p}$等于多少？
12. $L^2(\mathbb{R})$上的希尔伯特变换$H$的乘子是$-i\operatorname{sign}\xi$。证明$\lVert Hf \rVert_{L^2} = \lVert f \rVert_{L^2}$和$H(Hf) = -f$。函数$f(x) = 1/(1 + x^2)$的傅里叶变换是$\pi e^{-2\pi|\xi|}$。求$Hf$。
13. 对$\mathbb{R}^2$上的 Schwartz 函数$u$，把$\partial_1\partial_2 u$写成乘子算子$T_m$作用于$\Delta u$的形式。求乘子$m$，以及$T_m$在$L^2(\mathbb{R}^2)$上的范数。
14. 求函数$\cos 2\pi x$作为在$\mathbb{R}$上的广义函数的傅里叶变换。为何该函数在$L^1$或$L^2$意义上的傅里叶变换不存在？
15. 设$f$是$\mathbb{R}^n$上的 Schwartz 函数，$u$满足$\partial_t u = i\Delta u$和$u(x, 0) = f(x)$。求$\hat{u}(\xi, t)$。为什么$\lVert u(\cdot, t) \rVert_{L^2}$与$t$无关？估计式$|u(x, t)| \le (4\pi|t|)^{-n/2}\lVert f \rVert_{L^1}$说明，初始集中在很小区域内的波会怎样？
