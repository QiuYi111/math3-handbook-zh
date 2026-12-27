---
title: 本章小结
---

- 压缩感知用固定测量矩阵下的基追踪，从少量线性测量中恢复一个稀疏向量。在$256$个分量中有$8$个非零分量的运行向量，可以从$64$次随机测量（@ex:cpsr-vector）中恢复出来。
- 基追踪能恢复所有$k$-稀疏向量，当且仅当矩阵具有阶数为$k$的空域性质（@def:cpsr-null-space-property，@thm:cpsr-null-space）。
- 受限等距常数$\delta_k$衡量矩阵在多大程度上保持$k$-稀疏向量的长度（@def:cpsr-isometry）。对于单位列向量，$\delta_k \le (k-1)\mu$（@prop:cpsr-coherence）。具有不相交支撑集的稀疏向量，其像几乎正交（@lem:cpsr-disjoint）。
- 若$\delta_{2k} < \frac13$，基追踪可恢复每一个$k$-稀疏向量（@thm:cpsr-exact-recovery）。若$\delta_{2k} < \sqrt2 - 1$，对所有向量，误差至多为$C_0 \frac{\sigma_k(x)_1}{\sqrt k} + C_1 \varepsilon$；对误差至多为$\varepsilon$的数据，亦成立（@thm:cpsr-stable-recovery）。
- 一个随机矩阵能以高概率保持单个向量的长度（@lem:cpsr-concentration）。再借助 ε-网与并集界，用$\frac{24}{\delta^2} \big( s \log \frac{9eN}{s} + \log \frac2\eta \big)$行即可把这一性质推广到所有$s$-稀疏向量（@lem:cpsr-net，@lem:cpsr-subspace，@thm:cpsr-gaussian）。随机符号也满足同样的条件（@prop:cpsr-signs）。
- 要让基追踪适用于所有$2k$-稀疏向量，至少需要$\frac{1}{\log 9} k \log \frac{N}{4k}$个测量值（@lem:cpsr-packing，@thm:cpsr-lower-bound）。普朗尼方法只需$2k$个精确数值，但它不稳定（@prop:cpsr-prony，@alg:cpsr-prony）。
- 傅里叶矩阵的随机行也有效（@prop:cpsr-fourier）。ADMM 以低成本步骤求解基追踪（@alg:cpsr-basis-pursuit），迭代硬阈值法在每一步将误差乘以 $2\delta_{3k}$（@alg:cpsr-hard-thresholding，@thm:cpsr-hard-thresholding）。
- 在实验中，成功会在靠近$m = k \log \frac{eN}{k}$的狭窄区域内转变为失败（@fig:cpsr-transition）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $h_S$ | 在$S$上与$h$一致，在其他位置都为 0 的向量 | @sec:cpsr-opening |
| $S^c$ | 不在$S$中的索引集合 | @sec:cpsr-opening |
| $\delta_k$ | $k$阶受限等距常数 | @sec:cpsr-isometry |
| $C_0$, $C_1$ | 稳定恢复中的常数 | @sec:cpsr-stable |
| $\lVert w \rVert_A$ | 像为$w$的向量的最小 1-范数 | @sec:cpsr-lower |
| $H_n$ | 普朗尼方法中由数$y_{i+j}$组成的矩阵 | @sec:cpsr-lower |
| $H_k(u)$ | 最大的$k$个$u$的元素，其余为0 | @sec:cpsr-algorithms |
