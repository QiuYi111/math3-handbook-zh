---
title: 随机化方法
---

由 Eckart–Young 定理（@thm:eckart-young），$m \times n$矩阵$A$的最佳秩$k$逼近来自它的奇异值分解，其 2-范数误差为$\sigma_{k + 1}$。计算完整的奇异值分解大约需要$mn^2$次运算；当$A$有数百万行，而我们只需要$k = 20$项时，这太多了。A1 已在@exr:svd-randomized中介绍过一种更快的方法。这里我们来看它为什么有效。

思路是对$A$的像空间进行采样。取一个$n \times \ell$矩阵$\Omega$，元素为独立标准正态随机变量，令$\ell = k + p$，其中超采样参数$p$取得较小，再构造$Y = A \Omega$。它的列是$A$的列的随机组合，并且更偏向于$A$拉伸最大的方向。设$Q$是一个$m \times \ell$矩阵，列正交且列空间与$Y$相同。于是$A \approx Q Q^{\mathsf T} A$，而对小矩阵$\ell \times n$的奇异值分解$B = Q^{\mathsf T} A = \tilde{U} \Sigma V^{\mathsf T}$给出$A \approx (Q \tilde{U}) \Sigma V^{\mathsf T}$。代价是两次与$A$的乘积，再加上$O((m + n) \ell^2)$次额外运算。

```go file=examples/A2/rsvd/rsvd.go region=range
n := len(a[0])
omega := make(svd.Matrix, n) // n x l, independent N(0, 1) entries
for i := range omega {
    omega[i] = make([]float64, l)
    for j := range omega[i] {
        omega[i][j] = rng.NormFloat64()
    }
}
y := orth(mul(a, omega)) // l samples of the range of a
at := svd.Transpose(a)
for step := 0; step < q; step++ { // y = orth(a a^T y)
    y = orth(mul(a, orth(mul(at, y))))
}
```

::: proposition prop:nla-range-exact (精确秩) {lean="none: the statement uses a random matrix with independent standard normal entries, and Mathlib has no theorem on the rank of such a matrix"}
若$A$的秩为$k$，且$\Omega$是$n \times k$矩阵，元素为独立标准正态随机变量，则以概率 1，$A \Omega$的列空间等于$A$的列空间，且$Q Q^{\mathsf T} A = A$。
:::

::: proof
写出降阶奇异值分解$A = U_k \Sigma_k V_k^{\mathsf T}$，其中$U_k$的尺寸为$m \times k$，$V_k$的尺寸为$n \times k$。则$A \Omega = U_k \Sigma_k (V_k^{\mathsf T} \Omega)$。$k \times k$矩阵$V_k^{\mathsf T} \Omega$的元素仍是独立标准正态随机变量，因为$V_k$的列正交。它的行列式是关于这些元素的非零多项式，因此它以概率 0 为零。所以$V_k^{\mathsf T} \Omega$可逆，$A \Omega$的列空间与$U_k$的相同，也就是$A$的列空间。于是$QQ^{\mathsf T}$是到该列空间的正交投影，且固定$A$的每一列。
:::

一个满秩但其奇异值衰减很快的矩阵，接近一个秩为$k$的矩阵，此时同样的采样也几乎可行。N. Halko、P.-G. Martinsson 和 J. Tropp 证明了 [@halko2011] 中的定理 10.6：对$p \ge 2$，关于随机$\Omega$的平均误差满足
$$ \mathbb{E} \, \lVert A - Q Q^{\mathsf T} A \rVert_2 \le \left( 1 + \sqrt{\frac{k}{p - 1}} \right) \sigma_{k + 1} + \frac{e \sqrt{k + p}}{p} \left( \sum_{j > k} \sigma_j^2 \right)^{1/2} . $$ {#eq:nla-halko}
因此，除非尾部$\sum_{j > k} \sigma_j^2$很大，多取几个样本就能使误差保持在最佳值$\sigma_{k + 1}$的一个不大倍数以内。当奇异值衰减缓慢时，$q$次幂迭代会有帮助：对$(A A^{\mathsf T})^q A$而非$A$采样。其奇异值为$\sigma_j^{2q + 1}$，所以尾部收缩得快得多。每次幂迭代要多做两次乘积，代码在迭代之间做正交化，以免小奇异值因舍入而丢失。@fig:nla-rsvd-error显示了$k = 10$时误差随$p$增大的变化。

::: figure fig:nla-rsvd-error {fig=a2-nla-rsvd-error width=0.95}
误差$\lVert A - QQ^{\mathsf T} A \rVert_2$除以$\sigma_{11}$，对象为$200 \times 150$矩阵，其中$\sigma_j = 0.85^{j - 1}$，目标秩$k = 10$，超采样参数$p$，取 20 次$\Omega$抽样的平均。点：无幂迭代。圆圈：一次幂迭代。虚线：界限@eq:nla-halko。实线：$\sigma_{k + p + 1} / \sigma_{11}$，即任意$k + p$列所能达到的最小误差。
:::

本节的方法得到的答案是以高概率正确的，而不是必然正确。事后可以廉价地估计误差：对几个额外的随机向量$\omega$计算$(I - QQ^{\mathsf T}) A \omega$的范数。这样程序就能检查自己的答案，并在需要时多取样本。

::: check chk:nla-randomized
1. 一个$10^6 \times 10^4$矩阵的秩为30。@prop:nla-range-exact需要多少个随机样本？
2. 为什么无论怎样选择有$\ell$列的$Q$，都不能使$\lVert A - QQ^{\mathsf T} A \rVert_2$小于$\sigma_{\ell + 1}$？
3. 若$A$的奇异值为$1, 0.9, 0.8$，则$(A A^{\mathsf T})^2 A$的奇异值是什么？
:::
