---
title: 本章小结
---

- $[a] + [b]$的进位是$a$与$b$的$p$次根的多项式（@prop:lwit-carry）。当$x = \sum [x_i^{1/p^i}]p^i$时，根消失，而一个和的各分量是多项式的值。
- 对每一个$\Phi \in \mathbb{Z}[X, Y]$，都存在唯一的$\mathbb{Z}$上的多项式$\Phi_n$，满足$w_n(\Phi_0, \dots, \Phi_n) = \Phi(w_n(X), w_n(Y))$（@thm:lwit-integral）。其原因是Dwork准则（@lem:lwit-dwork）。
- 对每个环$A$，$W(A)$都是环；每个$w_n: W(A) \to A$都是同态（@thm:lwit-ring）。我们在$\mathbb{Z}$上的多项式环中证明恒等式，那里幽灵映射是单射。
- $FV = p$、$V(F(x)y) = xV(y)$和$[ab] = [a][b]$始终成立。若$pA = 0$，则$F$把各分量提升到$p$次幂，且$VF = p$（@prop:lwit-frobenius）。
- 对于特征为$p$的完美环$A$，$W(A)$是唯一以$A$为剩余域的严格$p$环，且映射可唯一提升（@thm:lwit-perfect，@thm:lwit-universal）。特别地，$W(\mathbb{F}_p) = \mathbb{Z}_p$（@cor:lwit-unramified）。对于完美域$k$，$W(k)$是完备离散赋值环，其一致化元为$p$（@cor:lwit-dvr）。
- 在剩余域$k$为完美域的混合特征情形中，有$\mathcal{O}_K = W(k)[\Pi]$，其中$\Pi$是次数为$e_K$的艾森斯坦多项式的根（@thm:lwit-mixed）。
- $S_n$的项数增长很快。对有限域，@alg:lwit-add用Teichmüller数字计算和。
- 特征为$p$、次数$p^n$的循环扩张来自$F(y) - y = a$，其中$a_0 \notin \wp(K)$（@thm:lwit-artin-schreier）。
- $\mathbb{C}_p$中的$p$次根序列构成特征为$p$的完美环$R$（@prop:lwit-tilt），且$W(R)$满射到$\mathbb{C}_p$的赋值环。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $w_n$ | 第$n$个Witt多项式，以及Witt向量的第$n$个幽灵分量 | @sec:lwit-polynomials |
| $S_n$ | 和的第$n$个分量的多项式 | @sec:lwit-polynomials |
| $P_n$ | 乘积的第$n$个分量的多项式 | @sec:lwit-polynomials |
| $I_n$ | 负元的第$n$个分量的多项式 | @sec:lwit-polynomials |
| $W(A)$ | 环$A$上的Witt向量环 | @sec:lwit-ring |
| $W_n(A)$ | 长度为$n$的截断Witt向量环 | @sec:lwit-ring |
| $V$ | 移位，把各分量向右移动 | @sec:lwit-frobenius |
| $F$ | Witt向量环的Frobenius | @sec:lwit-frobenius |
| $[a]$ | 分量为$a$、0、0、……的Witt向量 | @sec:lwit-frobenius |
| $\wp$ | Witt向量上的映射$y \mapsto F(y) - y$ | @sec:lwit-artin-schreier |
| $\theta$ | Fontaine映射，从$W(R)$到$\mathbb{C}_p$的赋值环 | @sec:lwit-view |
| $K^\flat$ | 完全体域$K$的倾斜 | @sec:lwit-view |
