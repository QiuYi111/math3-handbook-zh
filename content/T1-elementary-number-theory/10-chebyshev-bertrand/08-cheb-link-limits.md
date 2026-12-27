---
title: 链：极限的语言
---

本节以极限的形式重述了本章的结果，供N1层次的读者阅读。后续章节并不依赖于此部分内容。

## 渐近陈述 {#sec:cheb-limits link=N1}

两个正函数$f$和$g$称为渐近的，记作$f(x) \sim g(x)$，意思是当$x \to \infty$时，按极限的意义，$f(x)/g(x)$趋于1。素数定理表述为$\pi(x) \sim x/\log x$。切比雪夫的界说明的较少：比值$\pi(x)/(x/\log x)$始终介于两个正常数之间，但可能振荡。用N1和D1的记号，$\pi(x) = O(x/\log x)$和$x/\log x = O(\pi(x))$。

比$x/\log x$更好的近似是@rem:cheb-pnt的对数积分，它是高斯密度函数的黎曼积分：
$$
\operatorname{li}(x) = \int_2^x \frac{dt}{\log t} .
$$
分部积分得到$\operatorname{li}(x) = x/\log x + \int_2^x dt/\log^2 t - 2/\log 2$，最后一个积分与$x/\log x$相比很小。因此$\operatorname{li}(x) \sim x/\log x$成立，素数定理可写作$\pi(x) \sim \operatorname{li}(x)$。当$x = 10^9$时，$x/\log x$约为$4.8 \cdot 10^7$，而$\pi(x) = 50847534$和$\operatorname{li}(x)$约为$5.0849 \cdot 10^7$，误差在0.004%以内。

@prop:cheb-reciprocals的证明将一个和与调和级数比较，调和级数的部分和增长像$\log x$。和$\sum 1/p$发散的速度像$\log \log x$，梅滕斯定理说明$\sum_{p \leq x} 1/p - \log \log x$趋于极限$M$，因此它沿$x = 1, 2, 3, \dots$是一个收敛的序列。用同样的语言，勒让德公式给出$v_p(n!) / n \to 1/(p - 1)$，@prop:cheb-gaps给出$\limsup p_{k + 1}/p_k \leq 2$。素数定理将其改进为$p_{k + 1}/p_k \to 1$。
