---
title: 链接：期望作为积分
---

P1 卷用阶梯函数定义了随机变量的期望，并把一步留给了本卷。有了本章的积分，这一步现在有了简短证明。

## 测度语言中的期望 {#sec:lint-probability link=P1}

### 期望是一个积分

概率空间$(\Omega, \mathcal{F}, \mathbb{P})$上的随机变量$X$是可测函数，$\mathbb{P}$是满足$\mathbb{P}(\Omega) = 1$的测度。P1 卷把$X \ge 0$关于@def:expectation-general的期望定义为$\lim_n \mathbb{E}[\psi_n(X)]$，其中$\psi_n(x) = \min(n, 2^{-n} \lfloor 2^n x \rfloor)$。函数$\psi_n(X)$是@thm:mfn-simple-approx的阶梯函数$\varphi_n$，它的期望$\sum_v v \, \mathbb{P}(\psi_n(X) = v)$是@def:lint-simple-integral的一个简单函数的积分。阶梯函数递增趋于$X$，所以由@thm:lint-simple-increasing得
$$ \mathbb{E}[X] = \lim_{n \to \infty} \int \varphi_n \, d\mathbb{P} = \int_\Omega X \, d\mathbb{P} . $$
P1 卷称$X$可积是指$\mathbb{E}[|X|] < \infty$，并定义$\mathbb{E}[X] = \mathbb{E}[X^+] - \mathbb{E}[X^-]$。这就是关于测度$\mathbb{P}$的@def:lint-integrable和@def:lint-integral。

### P1中未完成的步骤

@thm:exp-general-agrees的第 1 部分说明：当$Y_n \ge 0$只取有限多个值并递增到$X$时，$\mathbb{E}[Y_n] \to \mathbb{E}[X]$。每个$Y_n$都是简单函数，且$\mathbb{E}[Y_n] = \int Y_n \, d\mathbb{P}$。所以第 1 部分就是取$\mu = \mathbb{P}$时的@thm:lint-simple-increasing，期望不依赖于阶梯函数的选取。P1 卷中@thm:linearity-expectation的证明就用了这一部分，所以一般可积随机变量的期望的线性性现在已经得证。它也是@thm:lint-linear。

### 分布与不等式

$X$的分布$\mu_X$是@def:mfn-image的像测度$X_*\mathbb{P}$。@prop:lint-translation的第 1 部分给出
$$ \mathbb{E}[g(X)] = \int_\Omega g(X) \, d\mathbb{P} = \int_{\mathbb{R}} g \, d\mu_X $$
对可测的$g \ge 0$，以及每个满足$\mathbb{E}[|g(X)|] < \infty$的$g$，都有此式。所以$g(X)$的期望只依赖于$X$的分布，正如 P1 卷所指出的。P1 卷的马尔可夫不等式（@thm:markov-inequality）就是取$\mu = \mathbb{P}$时的@prop:lint-markov。取值在$[-\infty, \infty]$中且满足$\mathbb{E}[|X|] < \infty$的随机变量，由@prop:lint-finite-ae几乎处处有限。

::: check chk:lint-link-p1
1. 设$X$取值$1, 2, 3$的概率为$\frac12, \frac13, \frac16$。将$\mathbb{E}[X]$表示为一个简单函数的积分。
2. 设$X$在$[0, 1]$上均匀分布，因此$\mu_X$是$[0, 1]$上的勒贝格测度。用@prop:lint-translation计算$\mathbb{E}[X^2]$。
3. 如果 $\mathbb{E}[X^2] = 0$，你能对 $X$说些什么？
:::
