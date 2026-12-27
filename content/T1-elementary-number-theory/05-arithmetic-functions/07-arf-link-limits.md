---
title: 链接：平均值的极限
---

本节把@sec:arf-averages中的估计改写成极限的形式，供N1的读者阅读。后面的章节不依赖本节。

## 平均阶 {#sec:arf-limits link=N1}

@sec:arf-averages的界限对每一个$x \geq 1$都成立，且立即给出极限。将@thm:arf-divisor-sum除以$x \log x$：商$D(x)/(x \log x)$距离1不超过$1/\log x$，所以
$$
\lim_{x \to \infty} \frac{1}{x \log x} \sum_{n \leq x} \tau(n) = 1 .
$$
我们说$\tau(n)$的平均阶是$\log n$：$\tau(n)$在$n \leq x$上的平均值表现得像$\log x$，尽管对每个素数都有$\tau(n) = 2$。同样，由@prop:arf-phi-sum得到
$$
\lim_{x \to \infty} \frac{1}{x^2} \sum_{n \leq x} \varphi(n) = \frac{3}{\pi^2}, \qquad \lim_{N \to \infty} \frac{C(N)}{N^2} = \frac{6}{\pi^2} ,
$$
所以$\varphi(n)$的平均阶为$6n/\pi^2$，互素对的密度为$6/\pi^2$。

@lem:arf-harmonic的证明是调和级数的积分判别法。N1对其进行了加强：差值$H(n) - \log n$趋近于欧拉常数$\gamma = 0.5772\ldots$，且误差小于$1/n$。由此，@prop:arf-hyperbola的双曲线法给出
$$
\lim_{x \to \infty} \Big( \frac{D(x)}{x} - \log x \Big) = 2\gamma - 1 ,
$$
@fig:arf-tau-average的极限。在D1和N1的记号中，这些结果表示为$D(x) = x \log x + O(x)$，然后是$D(x) = x \log x + (2\gamma - 1)x + O(\sqrt{x})$，以及$\Phi(x) = 3x^2/\pi^2 + O(x \log x)$。本章的界明确给出了$O$中的常数。
