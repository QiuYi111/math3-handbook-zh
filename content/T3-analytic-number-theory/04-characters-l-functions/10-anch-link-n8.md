---
title: 链接：有限阿贝尔群的特征标
---

本节供使用 N8 Fourier Analysis 的读者阅读。后面的章节都不需要它。

## 有限阿贝尔群的特征标 {#sec:anch-n8-link link=N8}

N8 第 9 章把有限阿贝尔群$G$的特征标定义为函数$\chi \colon G \to \mathbb{C}$，满足$|\chi| = 1$，并把$G$的运算变成乘法（@def:fagr-character）。对于$G = (\mathbb{Z}/q\mathbb{Z})^\times$，延拓$0$后，这些就是@def:anch-character的函数（@def:fagr-dirichlet-character）。

| 这里 | 在N8 |
|---|---|
| $\varphi(q)$个模$q$的特征标（@thm:anch-count） | $\hat G$的元素个数等于$G$的元素个数（@thm:fagr-dual-size） |
| 对互素模数的乘积 | $G \times H$的特征标（@prop:fagr-product） |
| 关系 @eq:anch-orthogonality-n | @thm:fagr-orthogonality |
| 一个剩余类作为平均值（@eq:anch-class-sum） | @prop:fagr-progression |

波$n \mapsto e(\frac{an}{q})$是加法群$\mathbb{Z}/q\mathbb{Z}$的特征标（@prop:fagr-cyclic-characters）。用该群的@def:fagr-fourier记号，本原特征标$\chi$在第$a$号波处的变换为
$$ \hat\chi(a) = \frac1q \sum_{n \bmod q} \chi(n) \, e\Big( \frac{-an}{q} \Big) = \frac{\chi(-1) \, g(\chi)}{q} \, \overline{\chi(a)} , $$
依据@eq:anch-gauss-shift。反演公式@thm:fagr-inversion是@eq:anch-chi-expansion。普朗歇尔恒等式（@thm:fagr-plancherel）表明$\frac{\varphi(q)}{q} = \varphi(q) \frac{|g(\chi)|^2}{q^2}$，而这是因为$|g(\chi)| = \sqrt q$。

在@eq:anch-index-form的指数记号下，对所有$\chi$求和$\sum_a c_a \chi(a)$就是循环群乘积上的傅里叶变换，因此快速傅里叶变换（@thm:fagr-fft）可以一次求出它们全部。

N8 把狄利克雷定理证明到一点为止：当$\chi \neq \chi_0$时$L(1, \chi) \neq 0$。本书第 5 章给出了证明。
