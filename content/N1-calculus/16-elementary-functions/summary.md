---
title: 本章小结
---

- 指数函数是$\exp x = \sum x^n/n!$（@def:exp）。该级数对所有$x$绝对收敛。由 Cauchy 积得$\exp(x + y) = \exp x \exp y$（@thm:exp-add），逐项求导得$\exp' = \exp$（@thm:exp-derivative）。$\exp$为正且严格递增，$\exp x \ge 1 + x$，$\exp 1 = e$，且对有理数$r$有$\exp r = e^r$。
- 自然对数是$\exp : \mathbb{R} \to (0, \infty)$（@def:log）的反函数。它把乘积变成和（@prop:log-rules），$\ln' x = 1/x$，并且$\ln x = \int_1^x dt/t$（@prop:elem-log-integral）。
- 对$a > 0$，实数幂是$a^x = \exp(x \ln a)$（@def:real-power）。它满足指数运算法则（@prop:power-rules），并且对实数$r$和$x > 0$，有$(x^r)' = r x^{r-1}$。
- $\exp$的增长比每个幂函数都快，$\ln$的增长比每个正幂函数都慢（@prop:exp-dominates-polynomials，@prop:elem-log-slow）；$(1 + x/n)^n \to e^x$（@prop:elem-exp-limit）。
- 计算机按$2^k e^r$计算$e^x$，其中$|r| \le (\ln 2)/2$，并对$e^r$使用一个短级数（@alg:exp-series）；它用同样的方法，在$|r| \le \pi/4$时计算$\sin x$（@alg:sin-series）。
- 正弦和余弦分别是各自级数的和（@def:sin，@def:cos）。有$\sin' = \cos$，$\cos' = -\sin$（@thm:sin-cos-derivatives），$\sin^2 + \cos^2 = 1$（@prop:sin-sq-add-cos-sq），并且和角公式成立（@prop:elem-addition）。
- 余弦有一个最小正零点，它位于$\sqrt2$与$1.5925$之间（@thm:pi-well-defined），而$\pi$是这个零点的两倍（@def:pi）。$\sin$和$\cos$的周期为$2\pi$，它们的零点位于教材所设定的位置（@prop:elem-periodic）；$t \mapsto (\cos t, \sin t)$在$[0, 2\pi)$上绕单位圆一周（@prop:elem-circle）。
- $\tan = \sin/\cos$有$\tan' = 1 + \tan^2$（@def:tan）；它在$(-\pi/2, \pi/2)$上的逆是$\arctan$（@def:arctan），具有$\arctan' x = 1/(1 + x^2)$。有限几何级数的积分得到$\pi/4 = 1 - 1/3 + 1/5 - \cdots$（@prop:leibniz-pi），误差最多为$1/(2n + 1)$。
- $\sinh$和$\cosh$分别是$\exp$的奇部和偶部（@def:sinh，@def:cosh）。它们满足$\cosh^2 - \sinh^2 = 1$，并描出一条双曲线（@prop:elem-hyperbolic）。
- 有$\sum_{k \le n} 1/k! < e < \sum_{k \le n} 1/k! + 1/(n!\,n)$，并且$e$是无理数（@prop:e-irrational）。由$\sin x < x < \tan x$（@prop:elem-sin-x-tan）、$n \sin(\pi/n) < \pi < n \tan(\pi/n)$，以及$\pi$是无理数这一事实（@thm:pi-irrational）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\exp x$ | 指数函数，即级数$x^n/n!$的和 | @sec:elem-exp |
| $\ln x$ | 自然对数，即 exp 的反函数 | @sec:elem-log |
| $a^x$ | 对$a > 0$和实数$x$，实数幂$\exp(x \ln a)$ | @sec:elem-powers |
| $\sin x$ | 正弦，即其幂级数的和 | @sec:elem-sin-cos |
| $\cos x$ | 余弦，即其幂级数的和 | @sec:elem-sin-cos |
| $\pi$ | 数$\pi$，即$\cos$的最小正零点的两倍，约为 3.14159 | @sec:elem-pi |
| $\tan x$ | 正切，定义为$\sin x/\cos x$ | @sec:elem-tan-arctan |
| $\arctan x$ | 反正切，即$\tan$在$(-\pi/2, \pi/2)$上的反函数 | @sec:elem-tan-arctan |
| $\sinh x$ | 双曲正弦，定义为$(e^x - e^{-x})/2$ | @sec:elem-hyperbolic |
| $\cosh x$ | 双曲余弦，定义为$(e^x + e^{-x})/2$ | @sec:elem-hyperbolic |
