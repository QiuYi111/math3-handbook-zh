---
title: 伽罗瓦扩张
---

## 伽罗瓦扩张 {#sec:tnsm-a5-link link=A5}

本节可选，内容联系伽罗瓦理论。A5 第四章和第六章通过极小多项式和自同构研究有限扩张$K/k$。@sec:tnsm-fields给出另一种看法，即通过代数$K \otimes_k K$。在@ex:tnsm-sqrt2中它是$K \times K$；在@ex:tnsm-cube-root中它是$K$倍的扩域；在@ex:tnsm-inseparable中它有非零幂零元。

交换环若唯一的幂零元是$0$，就称为约化环。

1. 有限扩张$K/k$可分离，当且仅当$K \otimes_k K$是约化环。
2. 次数为$n$的有限扩张$K/k$是伽罗瓦扩张，当且仅当作为$K$-代数，$K \otimes_k K \cong K^n$，其中$K$作用在右因子上。

第一部分：设$K/k$可分离（@def:sepn-separable）。由@thm:sepn-primitive-element，$K = k(\alpha) \cong k[x]/(f)$，其中$f$是$\alpha$的极小多项式。由于$f$没有重根，@thm:tnsm-fields使$K \otimes_k K$成为域的乘积。反过来，设$\beta \in K$不可分离，极小多项式$m_\beta$在$k$上。则$k$的特征为$p > 0$，且@prop:sepn-inseparable-form给出$m_\beta = q(x^p)$，其中$q(\beta^p) = 0$。所以$K[y]$中$y - \beta^p$整除$q(y)$，$K[x]$中$(x - \beta)^p = x^p - \beta^p$整除$m_\beta$。由@thm:tnsm-fields，$K \otimes_k k(\beta) \cong K[x]/(m_\beta)$有非零幂零元。$K$在$k$上的一组基若扩充$k(\beta)$的一组基，就使$K \otimes_k k(\beta)$成为$K \otimes_k K$的子环（@prop:tnsm-direct-sums），所以$K \otimes_k K$不约化。

第二部分：设$K/k$是伽罗瓦扩张，伽罗瓦群为$G$。则$K = k(\alpha)$，且$\alpha$的极小多项式$f$在$K$上分解为$n$个互不相同的因式$x - \sigma(\alpha)$，$\sigma \in G$。所以@thm:tnsm-fields给出
$$ K \otimes_k K \cong K[x]/(f) \cong K^n, \qquad a \otimes b \mapsto \bigl(\sigma(a)b\bigr)_{\sigma \in G} . $$
反过来，设作为$K$-代数，$K \otimes_k K \cong K^n$。一个$K$-代数映射$K^n \to K$把一个标准幂等元映到$1$，其余的映到$0$，所以这些是$n$个投影。每个都给出一个$K$-代数映射$\pi : K \otimes_k K \to K$。则$\sigma(a) = \pi(a \otimes 1)$是$k$-嵌入$K \to K$；由于$K$有限维，它是满射，且$\pi(a \otimes b) = \sigma(a)b$。所以$n$个映射$\pi$给出$n$个不同的自同构，且$|\operatorname{Aut}(K/k)| \geq n = [K : k]$。@prop:sepn-aut-equality的界$|\operatorname{Aut}(K/k)| \leq [K : k]$给出等号。由@thm:ftgt-galois-equiv的条件 (c)，$K/k$是伽罗瓦扩张。

@ex:tnsm-cube-root是中间情形：$\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$可分离但不是伽罗瓦扩张。其张量平方是若干域的乘积，其中有一个因子$K$对应其唯一的自同构。
